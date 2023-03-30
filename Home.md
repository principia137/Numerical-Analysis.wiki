Welcome to the Numerical-Analysis wiki!<br/>
How to we solve the complicated equations without boring hand writing calculation? especially differential equation.<br/>
Here is some solution!<br/>
This wiki based on professor Ha's lecture note for computational physics class at Chung ang University.

    Computer is just a tool.. we are learning physics!

## 1. Runge Kunta method
Think about Simple Harmonic Oscillations.<br/>
$\ddot{x}+w^2x=0  \mapsto \frac{v_f-v_i}{\Delta{t}}+w^2x=0  \mapsto v_f=v_i - x w^2\times\Delta{t}$<br/>
$G \equiv -x w^2$<br/>
we define G as above. then we can write the equation like this.<br/>
$v_f=v_i+ G\times\Delta{t}$<br/>
$x_f=x_i+v_i\times \Delta{t}$<br/>
G is a slope! if we find what the G is then we can find velocity after $\Delta{t}$. Repeat this process.<br/>


> 1st order Runge Kunta method<br/>

Here is the example of 1st order. We can briefly write down a python code.<br/>

```python
import matplotlib.pyplot as plt
import numpy as np
from math import *

#setting
delta_t=0.001
t_min=0
t_max=30
time=np.arange(t_min,t_max,delta_t)
sol_x=[] #array of solution of positon
sol_v=[] #array of solution of velocity

#initial condition
f=0.0
m=2.0
k=1.0
c=0.0
x=1.0
v=0.0
omega=sqrt(k/m)

#update with time interval delta t
for t in time:
    #define slope
    G=-x*omega*omega
    #equation of motion
    v=v+G*delta_t
    x=x+v*delta_t
    #store each value
    sol_x.append(x)

#plot graph
plt.plot(time,sol_x,'r',label="position")
plt.legend()
plt.grid(True)
plt.show()
```

There is another example for driving oscillations.<br/>
$m\ddot{x} + c\dot{x} + kx = F(t)$<br/>

$y=\begin{pmatrix} \dot{x} \\ x \end{pmatrix}=
\begin{pmatrix}
m & 0 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
\ddot{x} \\ \dot{x}
\end{pmatrix}
+
\begin{pmatrix}
c & k \\
-1 & 0 \\
\end{pmatrix}
\begin{pmatrix}
\dot{x} \\ x
\end{pmatrix}
=
\begin{pmatrix}
F(t) \\ 0
\end{pmatrix}$<br/>

$A\dot{y}+By=F$<br/>
$y_f=y_i+A^{-1}(F-By_i)\Delta{t}$<br/>
$G\equiv A^{-1}(F-By_i)$<br/>
And then, we can write the equations like this.<br/>
$y_f=y_i+G\times\Delta{t}$<br/>

image

```python
import matplotlib.pyplot as plt
import numpy as np
from math import *

#setting
delta_t=0.001
t_min=0
t_max=30
time=np.arange(t_min,t_max,delta_t)
sol_x=[] #array of solution of positon
sol_v=[] #array of solution of velocity

#initial condition
f=0.0
m=2.0
k=1.0
c=0.0
x=1.0
v=0.0
omega=sqrt(k/m)
#1st order Runge Kunta method for Driven oscillation
A=np.array([[m,0],[0,1]])
B=np.array([[c,k],[-1,0]])
F=np.array([f,0])
y=np.array([v,x])

#print(A)

for t in time:
    G=np.matmul(np.linalg.inv(A),(F-np.matmul(B,y)))
    y=y+G*delta_t
    sol_x.append(y[1])
    sol_v.append(y[0])

name="Driven Oscillation"
Force=f
#label=f'Force:{Force}'

plt.plot(time, sol_x,'r',label="position")
plt.grid(True)
plt.legend()
plt.title(name)
plt.show()
```

> 4th order Runge Kunta method
