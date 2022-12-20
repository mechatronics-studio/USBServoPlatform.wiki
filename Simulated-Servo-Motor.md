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

The current rotational units are in terms of radians, whereas we would prefer to be working directly in encoder counts units as these are the units of the position instrumentation. This is done by introducing the conversion factor $G$, which corresponds to the counts per revolution of the simulated servo motor:

$$\theta_{counts} = \theta_c = G(\theta)(\frac{1}{2\pi}) (\frac{counts}{revolution})(radians)(\frac{revolution}{radians})$$

$$\theta = \frac{2 \pi \theta_c}{G}$$

Substituting in:

$$\ddot{\theta_c}\frac{2\pi}{G} = (\frac{k}{JR})V_{fwd} - (\frac{k^2}{JR} + \frac{b}{J})\dot{\theta_c}\frac{2\pi}{G}-(\frac{\tau_f}{J})sign(\dot{\theta_c}\frac{2\pi}{G})$$

$$\ddot{\theta_c}\frac{2\pi}{G} = (\frac{k}{JR})V_{fwd} - (\frac{k^2}{JR} + \frac{b}{J})\dot{\theta_c}\frac{2\pi}{G}-(\frac{\tau_f}{J})sign(\dot{\theta_c})$$

$$\ddot{\theta_c} = (\frac{kG}{2\pi JR})V_{fwd} - (\frac{k^2}{JR} + \frac{b}{J})\dot{\theta_c}-(\frac{G\tau_f}{2\pi J})sign(\dot{\theta_c})$$

If this differential equation were solved using forward propagation and with fixed time step $\delta t_s$, the change in velocity from the current step to the next is given by:

$$\Delta\dot{\theta_c} = ((\frac{kG}{2\pi JR})V_{fwd} - (\frac{k^2}{JR} + \frac{b}{J})\dot{\theta_c}-(\frac{G\tau_f}{2\pi J})sign(\dot{\theta_c}))(\delta t_s)$$

$$\Delta\dot{\theta_c} = (\frac{kG\delta t_s}{2\pi JR})V_{fwd} - (\frac{k^2}{JR} + \frac{b}{J})\delta t_s\ \dot{\theta_c}-(\frac{G\tau_f\delta t_s}{2\pi J})sign(\dot{\theta_c})$$

Note that only the input $V_{fwd}$ and state variable $\dot{\theta_c}$ change during the solution of the differential equation, the rest are constants. Therefore the coefficients to the input and state variables can be precomputed:

$$\Delta\dot{\theta_c} = \underbrace{(\frac{kG\delta t_s}{2\pi JR})}_{A}\ V_{fwd} - \underbrace{(\frac{k^2}{JR} + \frac{b}{J})\delta t_s}_{B}\ \dot{\theta_c}-\underbrace{(\frac{G\tau_f\delta t_s}{2\pi J})}_{C}sign(\dot{\theta_c})$$

$A$- Forward Constant

$B$- Damping Constant

$C$- Friction Constant

$$\Delta\dot{\theta_c} = A V_{fwd} - B\dot{\theta_c}-Csign(\dot{\theta_c})$$

The change in position for the simulated servo motor is forward integrated per:

$$\Delta{\theta_c} = \dot{\theta_c}\delta t_s$$

This is compactly represented by the state space equation:

$$\bar{\theta}_{c, t_s+\delta t_s} = \begin{bmatrix}
\theta_c \\
\dot{\theta_c} \\
\end{bmatrix}_{t_s+\delta t_s} = \begin{bmatrix}
1 & \delta t_s & \\
0 & (1-B) \\
\end{bmatrix}\begin{bmatrix}
\theta \\
\dot{\theta_c} \\
\end{bmatrix}_{t_s} + \begin{bmatrix}
0 \\
A
\end{bmatrix}V_{fwd}-\begin{bmatrix}
0 \\
C
\end{bmatrix}sign(\dot{\theta_c})$$
