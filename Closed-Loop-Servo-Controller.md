USB Servo Platform Devices are equipped with a Proportional Integral Derivative (PID) controller with input ceiling detection. At an interval separated by period $\delta t_c$, the controller pops off the desired position (in counts), $\theta_{dc}$ from the motion queue for the current time step (if no additional positions are present in the motion queue, the previous desired position is retained) and calculates the error:

$$e_{t_c} = \theta_{dc} - \theta_{c}$$

The derivative of the error is computed by a simple backward difference approximation:

$$\dot{e_{t_c}} = \frac{e_{t_c} - e_{(t_c-\delta t_c)}}{\delta t_c}$$

The integral of the error is computed by a simple sum:

$$I_{t_c} = I_{(t_c-\delta t_c)} + e_{t_c}$$

The proportional compensator generates a response proportional to the error:

$$V_p = k_pe_{t_c}$$

$k_e$- Controller Proportional Gain

The derivative compensator generates a response proportional to the derivative of the error:

$$V_d = k_d\dot{e_{t_c}}$$

$k_d$- Controller Derivative Gain

The integral compensator generates a response proportional to the integral of the error:

$$V_i = k_i I_{t_c}$$

The controller's commanded voltage response is then given by:

$$V_{cmd} = \begin{bmatrix} k_p &  k_d & k_i \end{bmatrix} \begin{bmatrix}
e \\
\dot{e} \\
I
\end{bmatrix}_{t_c}$$

The necessary states $e$ and $I$ evolve per the state space equation:

$$\bar{c}_{t_c} = \begin{bmatrix}
e \\
\dot{e} \\
I
\end{bmatrix}_{t_c} = \begin{bmatrix}
0 & 0 \\
-1 & 0 \\
0 & 1
\end{bmatrix}

\begin{bmatrix}
e \\
I
\end{bmatrix}_{t_c-\delta t_c}

+\begin{bmatrix}
1 & -1 \\
1 & -1 \\
1 & -1
\end{bmatrix}

\begin{bmatrix}
\theta_{dc} \\
\theta_c
\end{bmatrix}$$

Due to the reality of the power supply, it may not be possible to apply $V_{cmd}$ to the motor and therefore it must be trimmed to a maximum of $\pm V_{mps}$ to yield the actual forward voltage $V_{fwd}$.

$$V_{fwd} = \begin{cases} 
V_{mps},\ V_{cmd} > V_{mps} \\
-V_{mps},\ V_{cmd} < V_{mps} \\
V_{cmd},\ otherwise
\end{cases}$$

Note that the input to the motor driver is a pulse width fraction (between $0$ and $65,536$ for the RP2040) that causes a portion of the motor power supply voltage $V_{mps}$ to be applied to the motor. After trimming, the pulse width fraction is calculated:

$$F_{pw} = \frac{V_{fwd}}{V_{mps}}(65,536)$$

All the necessary prerequisites are in place to implement computed torque control (feed forward) but these features are not yet implemented.

## Servo Error Out

If the servo voltage exceeds the value specified by *error_voltage_limit* or if the error exceeds *error_counts_limit* (in position mode) or *error_counts_velocity_limit* (in velocity mode), the servo loop will halt and the error will be transmitted to core0 via the telemetry queue. 
