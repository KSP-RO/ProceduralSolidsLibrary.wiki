## SRB performance
### derivation
Based on [Vernacchia 2017](https://dspace.mit.edu/handle/1721.1/112515)

Vielle's law:

burn rate: $r(p_c) = a \space p_c^n$

Mass flow:

$$\dot m_{out} = \frac{p_c \space A_t}{c^*}$$

$$\dot m_{in} = A_b \space \rho_s \space r(p_c)$$

Equilibrium is achieved when these are the same, $\frac{p_c \space A_t}{c^*} = A_b \space \rho_s \space r(p_c)$

This gives the pressure as $p_c = A_b/A_t \space \rho_s \space r(p_c) \space c^∗$


### Used expressions
Specific impulse $I_{sp} = C_F \space c^* / g_0$

thrust $F = g_0 \space I_{sp} \space \dot m$

mass flow $\dot m = p_c \space A_t / c^*$

throat area $A_t = \frac{A_b \space \rho_s \space a \space c^*}{p_c^{1-n}}$

## Casing
the casing is assumed to be a pill, where the internal volume is also a pill, with the same cylinder height, but smaller diameter

<img src="https://user-images.githubusercontent.com/62522391/189064593-7384d953-b53a-4010-bb22-a9fcb5a41257.png" alt="pill" width="100"/>

casing volume, $V_C$, is thus the outer pill shape minus the inner pill shape:

$$ V_C = \pi D^2 (D/6 + a/4) - \pi d^2 (d/6 + a/4) $$

where $D$ is the outer diameter, $d$ is the inner diameter and $a$ is the height of the cylinder.
This volume is used with the density of the casing material to get the dry mass of the pressure vessel; $m_C = V_C \space \rho_C$

Casing thickness is calculated from the max pressure it is designed to handle:
$$t = \frac{p \space \frac{d}{2} \space s_f}{t_s \space w_e}$$