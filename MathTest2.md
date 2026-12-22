# Math syntax test 2 (temporary)

F: exact current expression (with `\\\\`):

```math
v_{A,i,r}^{(m)}=\begin{cases}1 & s_r\rho_i\ge-\rho_\text{flat}\\\\ \dfrac{s_r\rho_i+\rho_0}{\rho_0-\rho_\text{flat}} & -\rho_0<s_r\rho_i<-\rho_\text{flat}\\\\ 0 & s_r\rho_i\le-\rho_0\end{cases}
```

G: same with `\frac` instead of `\dfrac`:

```math
v_{A,i,r}^{(m)}=\begin{cases}1 & s_r\rho_i\ge-\rho_\text{flat}\\\\ \frac{s_r\rho_i+\rho_0}{\rho_0-\rho_\text{flat}} & -\rho_0<s_r\rho_i<-\rho_\text{flat}\\\\ 0 & s_r\rho_i\le-\rho_0\end{cases}
```

H: operatorname:

```math
v=\operatorname{wmedian}_{e}(q_e,w_e).
```

I: operatorname*:

```math
m_i^*=\operatorname*{arg\,max}_{m}v_i.
```

J: mathop argmax display:

```math
m_i^*=\mathop{\mathrm{arg\,max}}_{m\in C_i}v_i^{(m)}.
```
