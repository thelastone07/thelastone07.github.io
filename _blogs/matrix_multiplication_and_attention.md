---
title: "Matrix Multiplication and Attention"
date: 2026-12-18
categories : ['cuda', 'systems']
layout: post
excerpt : ''
---

When I look into the skeleton of a modern LLMs, I find an operation that is very dominant. Other operations may look different but I can easily rewrite those in terms of this operation — matrix multiplication. Linear layers are basically matrix multiplication from one feature space to another. Apart from that, attention although it seemed different at first, after breaking it down, it is just some cleaver tricks and 2 step matrix multiplication. With this, I want to see even without utilizing the full extent of optimizations available through better memory transfer and tensor cores, the optimizations that I can do with knowledge of how a GPU and CUDA works. 

## Matrix Multiplication

I will work with this following structure

$$\underbrace{A}_{m \times n} \times \underbrace{B}_{n \times k} = \underbrace{C}_{m \times k}$$

If I want compute this in my GPU, I need to break these $A$ and $B$ down to smaller chunks suitable for each block and check whether $f(\{\text{broken chunks}\})$ would result in $C$. 

$$A[i_1 : i_1 + d_1,\; j_1 : j_1 + d_2] \times B[i_2 : i_2 + d_4,\; j_2 : j_2 + d_3] = C[i_1 : i_1 + d_1,\; j_2 : j_2 + d_3]$$

(partial sum over $[j_1, j_1+d_2]$ columns or $[i_2, i_2+d_4]$ rows)

First, I can observe that $j_1$ must be equal to $i_2$ and $d_2 = d_4$ for the statement to be true. Or, the columns covered by $A$ must be equal to rows covered by $B$. 

Next, I can get $C[i_1 : i_1 + d_1,\; j_2 : j_2 + d_3]$ by summation over $n$ in steps of $d_2$. 

$$C[i_1 : i_1 + d_1,\; j_2 : j_2 + d_3] = \sum_{s=0}^{n/d_2 - 1} A[i_1 : i_1 + d_1,\; s d_2 : (s+1) d_2] \times B[s d_2 : (s+1) d_2,\; j_2 : j_2 + d_3]$$

Q : What is a good choice of $d_1$, $d_2$ and $d_3$? 

Let me consider some edge cases and check how these extremes would work. 

For a chunk of $(d_1, d_3)$ we need to utilize these resources: 

| Resource | $d_2$ (general) | $d_2 = n$ |
|---|---|---|
| LD/ST calls from kernels | $\dfrac{d_1 d_3 \, n}{d_2}$ calls | $d_1 d_3$ calls |
| LD (elements) | $(d_1 d_2 + d_2 d_3) \dfrac{n}{d_2}$ | $d_1 n + n d_3$ |
| FMA (FLOPs) | $2 \, (d_2 d_1 d_3) \dfrac{n}{d_2}$ | $2 \, (n d_1 d_3)$ |

I would have more kernels performing same task and I would be left with more overhead because of LD/ST calls. The overhead is very small around 0.2% of the cost to bring the data. I would bring down occupancy if I were to choose $d_2$ as $n$. Considering practical values of LLM, the embedding dimension is around 10k even for a 500B parameters model. I would not be hurting occupancy as $m$ would be large as well. Another thing that I had wondered while choosing between an arbitrary d2 and n is whether LD/ST calls from different kernels within the same SM somehow bunch these together? It doesn't. 

Now, checking for $(d_1, d_3)$. $d_2 = n$. 

When, $d_1 = 1$ and $d_3 = 1$. fp32 elements. 

$A$ has $1 \times n$ elements, $B$ has $n \times 1$ elements in a block. 

$$\begin{aligned}
\text{LD/ST} &= 2 \times n \times 4 + 1 \text{ bytes} \\
\text{FMA} &= 2n \text{ FLOPs} \\
\text{FLOPs/byte} &= 0.25
\end{aligned}$$

![d1 = 1, d3 = 1: one row of A, one column of B, one element of C](/assets/matrix_multiplication_and_attention/matmul-1x1.png)

When $d_1 = k$ and $d_3 = 1$. The result would be be equivalent for $d_1 = 1$ and $d_3 = k$ due to symmetry.

![d1 = k: k rows of A, one column of B, k elements of C](/assets/matrix_multiplication_and_attention/matmul-kx1.png)

$$\begin{aligned}
\text{LD/ST} &= 4n + 4kn \text{ bytes} \\
\text{FMA} &= 2nk \text{ FLOPs} \\
\text{FLOPs/byte} &= \frac{k}{2 + 2k} = \frac{1}{2} - \frac{1}{2k + 2}
\end{aligned}$$

Upper limit is $0.5$ having ignored the store call for $4k$ bytes. 

When $d_1 = k_1$ and $d_3 = k_2$. 

![d1 = k1, d3 = k2: k1 rows of A, k2 columns of B, a k1 x k2 chunk of C](/assets/matrix_multiplication_and_attention/matmul-k1xk2.png)

$$\begin{aligned}
\text{LD/ST} &= 4 (k_1 + k_2) \, n \\
\text{FMA} &= 2 n k_1 k_2 \\
\text{FLOPs/byte} &= \frac{k_1 k_2}{2 (k_1 + k_2)}
\end{aligned}$$

This grows with $k_1$ and $k_2$. 

The choice of $(k_1, k_2)$ would be affected by what tensor core mode we want to utilize. Any rectangle or square looking chunk of $(k_1 \times k_2)$ is what I would always start my matrix multiplication kernel. 

## Attention

$$O = \text{softmax}(Q K^T) V, \qquad \underbrace{O}_{m \times d} = \text{softmax}\big(\underbrace{Q}_{m \times d} \underbrace{K^T}_{d \times n}\big) \underbrace{V}_{n \times d}$$

$m$ is the size of query, $n$ is the size of kv-cache and $d$ is the dimension. I am aware of GQA and MHA techniques. What it does is ties down the $d$ value to around 128. Unlike other operations where the path irrespective of prefill or decode we are performing same compute, for decode $m = 1$ and in prefill it is somewhat larger. 

I am going to look at how should I slice this operation across blocks. 

One query that I want to get cleared up before I proceed is, when do I mask the indices of kv-cache that are not needed for a particular query q? Mask before sending to the kernel or within the kernel? If I am going to choose $q = 1$ for each block, then surely masking helps. Otherwise, I need to do it within the block. Sending $q = 1$ reduces operations but I am getting deprived of using tensor cores. So, this is a question of lesser operations vs more FLOPs which I can't answer without profiling. 


One thing to note is $n$ can be up to 128k in modern LLMs or even more ~ 70Gib. Impossible to store in registers or compute it in a single pass.

![Q times K gives one score per row of K](/assets/matrix_multiplication_and_attention/qk-single-score.png)

![Each score multiplies its row of V; the partial sums accumulate into o'](/assets/matrix_multiplication_and_attention/qk-full-flow.png)

$$Q[1,:] \times K^T[:, j] = \text{score}[1,j], \qquad j \in [1, n]$$

I need to perform softmax over score and need to multiply with $V$. I am going to use online softmax technique and then discuss how much beneficial it is than doing these 2 separately. 

$$\begin{aligned}
p[1,j] &= e^{\text{score}[1,j] - \max} \\
p[1,j] \times V[j,k] &= o'[1,k], \qquad k \in [1, d] \\
o[1,k] &= o[1,k] \cdot \text{correction} + o'[1,k]
\end{aligned}$$

At last, update $o$ based on running sum and maximum. 

Doing this, I am confident that I can slice across the query dimension and compute each query separately. Online softmax spares us from storing score ($4n$ bytes). Kernel call for summing scores, computing the softmax and then another kernel call for computing p x v. None of this would be compute bound and entire waste of our resources. 

Very obvious shortcomings that I can see when I use just a single query per block are 1) I am loading around 70Gib of cache in worst case for a single kernel. 2) I am not using any of the previous observation in matrix multiplication. 3) No structure that tensor cores can use. 

Now, I need to compute constraints when I want to use $q$ queries. It makes sense to me to use lesser warps per block to not affect occupancy. Other constraints will be due to registers and SMEM. 

$$Q[:, :] \times K^T[:, i_1 : i_1 + n'] = \text{score}[:, i_1 : i_1 + n']$$

$p[:, i_1 : i_1 + n']$ computed over different $\text{score}[j, i_1 : i_1 + n']$ where $j \in [1, m]$

$$p[:, i_1 : i_1 + n'] \times V[i_1 : i_1 + n', :] = o'[:, :]$$

The matrix multiplication can be performed using tensor cores. The only thing that is left to answer is $q$. 

To know the value of $q$, I need to check register space, SMEM space that I am using as a function of $q$. 

Check this old solution where I use wmma for reference : https://github.com/thelastone07/leetgpu-solution/blob/main/flash-attention/softmax-attention-6.cu

I am using this old solution to get estimates of how much memory I use

$$\begin{aligned}
Q &= 2 \text{ bytes} \times q \text{ per warp} \times 8 \text{ warps} \times 128 \text{ dimension} = 2048q \text{ bytes} \\
\text{score (fp32)} &= 4 \text{ bytes} \times 8 \text{ warps} \times q \text{ rows per warp} \times 16 \text{ column per row } (n') = 512q \text{ bytes} \\
P \text{ (fp16)} &= 256q \text{ bytes (half bytes that of score)} \\
K + V \text{ tiles} &= 8 \text{ KB} \\
\text{Total} &= 2.75q + 8 \text{ KB}
\end{aligned}$$

The number of registers that I am using is around 110. 

For a H100 GPU, SMEM per block is 227kb(and lesser with more concurrent blocks) and 255 per thread. 

$q$ per warp = 32 fits with $q = 48$, register space exceeds. 

One more thing we want is to have our kernel compute bound. So, 

$$t_{\text{compute}} \geq t_{\text{memory transfer}} \implies \frac{\text{FLOPs}}{\text{Peak FLOP/s}} \geq \frac{\text{bytes transferred}}{\text{peak bandwidth}}$$

We can hope for more compute only in prefill. In decode, $q$ is always set to 1. 













