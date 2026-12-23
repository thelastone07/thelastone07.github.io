---
title: "Rust vs Python"
date: 2026-12-23
categories : ['rust', 'python']
layout: post
excerpt : 'Rust and Python are not really competitors. A look at where each one earns its place, and why I end up using both.'
---

Recently, I have been reading more about inference engine systems. I had already written a very naive inference engine with CUDA kernels and [python](https://github.com/thelastone07/qwen-infer) and also had looked into [nano-vllm](https://github.com/thelastone07/qwen-infer). Then, I started looking into [sglang](https://github.com/sgl-project/sglang) -- the obvious next step. Some parts were in Rust and python, so I started wondering why inference engine are porting to [Rust](https://www.thesoftwarefrontier.com/p/how-rust-moved-into-the-inference); some, not all.

![AGI will be built with Python — Rust](/assets/rust_vs_python/agi-python-rust-tweet.png)

To comment briefly on why python code is moving to Rust, Rust is significantly faster than python for the same logic in the inference system -- frontend processes : tokenize, detokenize and streaming to client. GPUs are getting faster and faster but CPU aren't. Decode time falls and time taken to tokenize-detokenize is greater than decode and GPU stalls. 

## I wonder how CPU handles Rust and Python processes differently

#### What is a process?

A process is something that runs on some CPU with help of threads. Each process has memory associated with it. For any process to run, it has to work on some CPU chip. 

#### How does the same code work on different chips? 

In order to run any compute, any code has to be compiled to some ISA, which would be different for different chip family. For a given chip, a language has to define the map to this ISA. I got to know about LLVM. Defining the map for LLVM IR, and LLVM handles the cross-mappings. Crazy!

#### Python is an interpreted language

Rust or cpp gets compiled to machine code and we run it. A python code gets converted to bytecode instead. A compiled C program takes this byte code, looks the mapping and run these operations sequentially. This one difference is enough for the slowdown. LLVM based machine code are highly optimized -- several operations merged into one, uses registers, branch predictions etc. The byte code acts as sequential data for the compiled C program, essentially giving up the speedup opportunity. 

#### Why have Python? 

The design decisions leave room for features that would be not possible for languages like Cpp or Rust. It trades speed with something else. 

#### How do 2 processes talk?

I was viewing this problem as passing pointer, sending a pre approved data format and size of this data. Answering this an abstraction step above is pretty simple -- ports and sockets.

If there are 3 functions of process A talking with 3 functions of process B, this is what I had imagined. 

![Three functions of process A talking directly to three functions of process B](/assets/rust_vs_python/process-communication-direct.png)


And with the help of [protocol buffer](https://en.wikipedia.org/wiki/Protocol_Buffers). Pretty cool! (This is just indicative how protocols are shared, not data)

![Both processes talking through a shared protocol buffer format](/assets/rust_vs_python/process-communication-shared-memory.png)