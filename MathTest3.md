# Math probe 3 (temporary)

K: 2 rows with rho_text and ge/le:

```math
x=\begin{cases}1 & a\ge-\rho_\text{flat}\\\\ 0 & a\le-\rho_0\end{cases}
```

L: 3 rows simple:

```math
x=\begin{cases}1 & a\\\\ 0.5 & b\\\\ 0 & c\end{cases}
```

M: 2 rows with frac:

```math
x=\begin{cases}\frac{a+b}{c} & a>0\\\\ 0 & a\le0\end{cases}
```

N: F expression with `\cr`:

```math
v_{A,i,r}^{(m)}=\begin{cases}1 & s_r\rho_i\ge-\rho_\text{flat}\cr \dfrac{s_r\rho_i+\rho_0}{\rho_0-\rho_\text{flat}} & -\rho_0<s_r\rho_i<-\rho_\text{flat}\cr 0 & s_r\rho_i\le-\rho_0\end{cases}
```

O: F expression inline math:

Inline version: $`v_{A,i,r}^{(m)}=\begin{cases}1 & s_r\rho_i\ge-\rho_\text{flat}\\ \dfrac{s_r\rho_i+\rho_0}{\rho_0-\rho_\text{flat}} & -\rho_0<s_r\rho_i<-\rho_\text{flat}\\ 0 & s_r\rho_i\le-\rho_0\end{cases}`$
