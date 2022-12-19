A simple simulated servo motor allows for software verification and trajectory validation without running a motor. The simulated servo motor functionality can be used on a USB Servo Platform Device or a standard Raspberry Pi Pico.

The dynamics of a real servo motor are simulated per the differential equation:

$$J\ddot{\theta} = ki - b\dot{\theta}-\tau_fsign(\dot{\theta}),\ \ \ \ \ i = \frac{V_{fwd} - V_{bemf}}{R},\ \ \ \ \ V_{bemf} = k\dot{\theta}$$

$\theta$- Angular Position $(rad)$

$\dot{\theta}$- Angular Velocity $(rad/sec)$

$\ddot{\theta}$- Angular Acceleration $(rad/sec^2)$

$J$- Rotational Inertia $(kg m^2)$

$k$- Motor Torque and Back EMF Constant $(Nm/ampere$ & $V/(rad/s)$

$b$- Damping Drag Coefficient $(Nm/(rad/s))$

$\tau_f$- Kinetic Friction Torque $(Nm)$

$i$- Motor Winding Current $(amperes)$

$V_{fwd}$- Forward Voltage from the Motor Driver $(volts)$

$V_{bemf}$- Backward Voltage from the Motor's Angular Velocity $(volts)$

$R$- Motor Winding Resistance $(ohms)$

This is a very standard model of a real servo motor. Notably, we ignore static friction (stiction) and we do not consider the electrical dynamics of the motor (we assume that the time response of the motor windings is orders of magnitude faster than the time response of the mechanical system). With a few simplifications, the equations can be made quick to solve in real time:

$$J\ddot{\theta} = k(\frac{V_{fwd} - V_{bemf}}{R}) - b\dot{\theta}-\tau_fsign(\dot{\theta})$$

$$J\ddot{\theta} = k(\frac{V_{fwd} - k\dot{\theta}}{R}) - b\dot{\theta}-\tau_fsign(\dot{\theta})$$

$$J\ddot{\theta} = k\frac{V_{fwd}}{R}- k^2\frac{\dot{\theta}}{R} - b\dot{\theta}-\tau_fsign(\dot{\theta})$$

$$\ddot{\theta} = (\frac{k}{JR})V_{fwd} - (\frac{k^2}{JR} + \frac{b}{J})\dot{\theta}-(\frac{\tau_f}{J})sign\dot{\theta}$$

If this differential equation were solved using forward propagation and with fixed time step $\delta t_s$, the change in velocity from the current step to the next is given by:

$$\Delta\dot{\theta} = ((\frac{k}{JR})V_{fwd} - (\frac{k^2}{JR} + \frac{b}{J})\dot{\theta}-(\frac{\tau_f}{J})sign(\dot{\theta}))(\delta t_s)$$

$$\Delta\dot{\theta} = (\frac{k\delta t_s}{JR})V_{fwd} - (\frac{k^2}{JR} + \frac{b}{J})\delta t_s\ \dot{\theta}-(\frac{\tau_f\delta t_s}{J})sign(\dot{\theta})$$

Note that only the input $V_{fwd}$ and state variable $\dot{\theta}$ change during the solution of the differential equation, the rest are constants. Therefore the coefficients to the input and state variables can be precomputed:

$$\Delta\dot{\theta} = \underbrace{(\frac{k\delta t_s}{JR})}_{A}\ V_{fwd} - \underbrace{(\frac{k^2}{JR} + \frac{b}{J})\delta t_s}_{B}\ \dot{\theta}-\underbrace{(\frac{\tau_f\delta t_s}{J})}_{C}sign(\dot{\theta})$$

$A$- Forward Constant

$B$- Damping Constant

$C$- Friction Constant

$$\Delta\dot{\theta} = A V_{fwd} - B\dot{\theta}-Csign(\dot{\theta})$$

The change in position for the simulated servo motor is forward integrated per:

$$\Delta{\theta} = \dot{\theta}\delta t_s$$

This is compactly represented by the state space equation:

$$\bar{\theta}_{t_s+\delta t_s} = \begin{bmatrix}
\theta \\
\dot{\theta} \\
\end{bmatrix}_{t_s+\delta t_s} = \begin{bmatrix}
1 & \delta t_s & \\
0 & (1-B) \\
\end{bmatrix}\begin{bmatrix}
\theta \\
\dot{\theta} \\
\end{bmatrix}_{t_s} + \begin{bmatrix}
0 \\
A
\end{bmatrix}V_{fwd}-\begin{bmatrix}
0 \\
C
\end{bmatrix}sign(\dot{\theta})$$
