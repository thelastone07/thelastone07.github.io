---
title: "Aerospace for dummies (not big ones) - unfinished"
date: 2026-10-27
categories : ['aerospace', 'physics']
layout: post
excerpt : 'Notes on how an airplane flies, starting from flow quantities, the atmosphere and the basic equations of aerodynamics'
---

We are looking at how to make an airplane fly. Imagine a spacecraft in vacuum of arbitrary shape. Propulsion can direct and accelerate the craft. Introduce air and gravity. Now, this craft is being pulled by gravity and there is flowing air around the plane. They too do something. We need accurate information about what all of these factors do, so we can create a safe and working flight.

## John Anderson

### Flow quantities

We start by defining the various state and properties of the system that we are going to study.

- Pressure : Force / Area exerted by molecules on the surface.
    
    $p = \lim_{dA \to 0} \frac{dF}{dA}$ 
    
- Density : Mass / Volume
- Temperature : measure of average molecular Kinetic Energy
- Velocity of a fluid element at a point.
- Specific Density : 1 / Density.
    
    $v = \frac{1}{\rho}$
    
- For gases, $p = \rho R T$

In a dynamic or static state of our system, we require to note and study the types of forces acting on it. All aerodynamic force on our body comes from : a) pressure distribution (that acts normal to the surface)  and b) shear stress (that acts tangential).

### Atmosphere

- $ha = hG + R_e$, where $ha$ is the absolute altitude, $hG$ is the geometric altitude, measured from sea level and $R_e$ is the radius of the Earth.
- Force balance on a thin piece of air due to its weight gives us the hydrostatic equation (static = stationary)
    
    $dp = - \rho gdhG$
    
- This relation along with the ideal gas equation, gives us a table for $T$ vs altitude. $hG$ is replaced by $h$ (geopotential altitude, $g$ = constant to keep computation simple). Other relations between $P$, $\rho$ and $h$ are also computed using hydrostatic and ideal gas equation.

![](/assets/aerospace_for_dummies/image-0.png)

Recording the various temperature and pressure in a static environment. These values can be further used to calculate values in a dynamic environment. 

### Basic Aerodynamics

We will cover these one by one and on doing so, we will study the various types of forces that can act on a body due to a fluid. 

![](/assets/aerospace_for_dummies/image-1.png)

- Let's start with conservation of mass, implies rate of flow in = flow out. 
    
    $\boxed{\rho_1A_1V_1 = \rho_2A_2V_2}$ This is the *continuity* equation. $\rho$ and $V$ are assumed to be constant across the cross section and independent of time.
    

    ![](/assets/aerospace_for_dummies/image-2.png)

- Assuming $\rho$ to be constant implies *incompressible* flow. All real life flows are indeed compressible. "Engineering is making idealized assumptions about real physical systems to make it easier to analyze".
- Now, let's calculate the forces on a fluid element. We are ignoring the shear forces and gravity for now. 
    
    ![](/assets/aerospace_for_dummies/image-3.png)
    
    Force in x direction 
    
    $$\begin{aligned}  F &= p\,dy\,dz - \left(p + \frac{dp}{dx}\,dx\right)dy\,dz     = -\frac{dp}{dx}\,(dx\,dy\,dz)  \\[6pt]  a &= \frac{dV}{dt} = \frac{dV}{dx}\frac{dx}{dt} = V\frac{dV}{dx}   \end{aligned}$$
    
    $F = ma \;\Longrightarrow\; -\frac{dp}{dx}\,(dx\,dy\,dz) = \rho\,(dx\,dy\,dz)\,V\frac{dV}{dx}$
    
    $\boxed{dp = -\rho V\,dV}$
    
    This is *Euler’s equation* or Momentum equation because it relates change of momentum to force. This is just Newton's Second Law applied to fluid element. 

    $dp + \rho V\,dV = 0$

    $\int_{p_1}^{p_2} dp + \rho \int_{V_1}^{V_2} V\,dV = 0$

    $p_2 + \rho\frac{V_2^2}{2} = p_1 + \rho\frac{V_1^2}{2} \Longrightarrow\; \boxed {p + \frac{V^2}{2} = constant}$
    
    This form of the equation is called as *Bernoulli's equation*. The points 1 and 2 are along a stream line in an incompressible and *inviscid* (frictionless) flow. 
    
- For the energy equation, we need to recap a little of thermodynamics. 

    First law — heat + work = change in energy ($\delta q + \delta w = de$).

    Using $\delta w = -p\,dV$, and defining the enthalpy $h = e + pv$ along with the specific heats

    $$C_v = \left(\frac{\delta q}{dT}\right)_{v=\text{constant}}, \qquad C_p = \left(\frac{\delta q}{dT}\right)_{p=\text{constant}},$$

    we get

    $$e = C_v T, \qquad h = C_p T.$$

    Adiabatic flow — no heat is removed or added to a fluid element. Temperature may still change due to change in energy that comes from work being done. Flows over an aerodynamic surface are generally considered to be adiabatic, because there is no heat source. 

    Setting $dq = 0$ for isentropic flow and defining $\frac{C_p}{C_v} = \gamma $, we have a relation between $P$ with other state quantities like $T, \rho$.

    $$\boxed{\frac{p_2}{p_1} = \left(\frac{\rho_2}{\rho_1}\right)^{\gamma} = \left(\frac{T_2}{T_1}\right)^{\gamma/(\gamma-1)}}$$


    The flow can still have friction. This would mean an adiabatic but irreversible system because of some energy lost due to friction into the internal energy . A reversible and adiabatic is called isentropic.

    Again, for an adiabatic process, $dq = 0$ and using first law and definition of enthalpy and Euler's equation, we get $\boxed{ h + \frac{V^2}{2} = constant} $ across a streamline. 

    > A system has some internal energy ($U$) which is the measure of the kinetic energy of the molecules (rotational, vibrational), the potential energy (due to attraction forces between molecules) and the chemical energy (of the bonds). Apart from this, the bulk of the system can have some potential energy (gravitational or elastic) and kinetic energy. Adding all these up gives us total energy ($E$). Work done or adding heat to a system can bring about change in the total energy. This process can either be reversible or irreversible depending on the dissipating forces in or interacting with the system. Dissipating forces increases entropy of the universe[1].

- Speed of sound is also a property of the flow. Sounds very unintuitive but speed of sound depends on the property of molecules and the temperature. 

    Let's look at how the flow changes when a sound wave passes. The sound wave passes through the medium and in brings some change in the pressure, density and temperature. 
    ![alt text](/assets/aerospace_for_dummies/image-4.png)
    If we change the point of reference to the sound wave. Now, it seems that the wave is moving from the left to right and there are some difference in state left and right of the wave. 
    ![alt text](/assets/aerospace_for_dummies/image-5.png)

    Using continuity across the boundary and the euler-momentum equation:

    $ \rho \,VA = (\rho + d\rho)\,(V + dV)\,A \Longrightarrow \rho dV + V d\rho = 0 \Longrightarrow V^2d\rho = dp$

    $\boxed{ a = \sqrt{\left(\frac{\partial p}{\partial \rho}\right)_{isentropic}}}$ 

    There are negligible frictional forces and no heat transfer when a sound wave passes, therefore, the process is isentropic. We can therefore use isentropic relation between $p$ and $\rho$ to get the value of $\sqrt{\left(\frac{\partial p}{\partial \rho}\right)}$. We get $ a = \sqrt{\gamma\frac{ P}{\rho}} = \sqrt{\gamma R T}$ 

    Mach number ($M$) is defined as $\frac{V}{a}$. This number defines the flow regime, whether it is subsonic ($M < 1$), sonic ($M = 1$) or hypersonic ($M > 1$). 

    
    

## Notes

[1] I found this interesting that irrespective of where you draw the system boundary, a process could be irreversible still. When a reversible process occurs, the changes in entropy are equal and opposite for the system and surrounding in the same amount. Entropy can be seen as the disorder in the system. More heat, more disorder. More volume or thermal energy means more possibility of arrangements for the molecules. 

