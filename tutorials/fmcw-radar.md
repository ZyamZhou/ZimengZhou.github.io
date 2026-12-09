# FMCW Radar Fundamentals

*Zimeng Zhou · TI mmWave radar tutorials, Episode 1*

I find frequency-modulated continuous-wave (FMCW) radar easier to picture when I follow a single echo. The radar sends out a chirp whose frequency rises steadily. By the time the echo comes back, the radar is already transmitting at a higher frequency. Mixing the two signals gives us a beat frequency we can use to estimate range. That same echo has a little more to tell us. We can estimate radial velocity by comparing its phase from one chirp to the next, and angle of arrival by comparing its phase across receive antennas.

## 1. Notation

| Symbol | Meaning |
| --- | --- |
| $c$ | Speed of light |
| $T_r$ | Chirp period; the fast-time samples used below fall within the active ramp |
| $t_f$ | Fast time within a chirp |
| $t_s$ | Slow time across chirps |
| $t_d$ | Round-trip delay, $\frac{2R(t_s)}{c}$ |
| $A_t$, $A_r$ | Transmitted and received signal amplitudes in the complex signal model |
| $K$ | Chirp slope, in $\frac{\mathrm{Hz}}{\mathrm{s}}$ |
| $f_{\min}$ | Start frequency of the chirp |
| $T_a$, $T_s$ | Time between ADC samples, and between successive observations from the same transmitter, respectively |
| $\lambda_{\max}$ | Wavelength at the start frequency, $\frac{c}{f_{\min}}$ |

## 2. Signals

**Transmit signal.** A linear FMCW chirp starts at $f_{\min}$ and sweeps at slope $K$. Its phase contains a quadratic term because frequency is the time derivative of phase divided by $2\pi$. Write $\Phi_n$ for oscillator phase noise.

$$
s(t_f)=A_t\exp\!\left[j\left(2\pi f_{\min}t_f+\pi Kt_f^2+\Phi_n(t_f)\right)\right]. \qquad (1)
$$

**Echo signal.** A reflector at range $R(t_s)$ returns a delayed copy of that chirp. Treat its range as effectively constant during one ramp.

$$
r(t_f,t_s)=A_r\exp\!\left[j\left(2\pi f_{\min}(t_f-t_d)+\pi K(t_f-t_d)^2+\Phi_n(t_f-t_d)\right)\right]. \qquad (2)
$$

**Baseband signal.** Mix the transmitted chirp with the complex conjugate of the echo. Let $R_0$ be the reference range and $x(t_s)$ the radial displacement from it. For small displacements, neglecting the quadratic delay term and range–Doppler coupling, the baseband signal is approximately

$$
\begin{aligned}
y(t_f,t_s)&=s(t_f)\,r^*(t_f,t_s)\\
&\approx A_t A_r\exp\!\left[j\left(2\pi f_b t_f+\frac{4\pi}{\lambda_{\max}}x(t_s)+\theta_0+\Delta\Phi(t_f,t_s)\right)\right].
\end{aligned} \qquad (3)
$$

Here $f_b=\frac{2K R_0}{c}$ is the beat frequency, $\theta_0=\frac{4\pi R_0}{\lambda_{\max}}$ is the reference phase, and $\Delta\Phi$ is the phase-noise difference introduced by mixing. The beat tone encodes range; the change in phase across chirps carries information about motion.

## 3. Range and Doppler estimation

Let $n$ index the ADC samples within a chirp and $m$ index successive chirps from the same transmitter. The fast and slow times are $t_f=nT_a$ and $t_s=mT_s$. Writing the sampling intervals explicitly gives

$$
y[n,m]\approx A_t A_r\exp\!\left[j\left(2\pi f_b nT_a+\frac{4\pi}{\lambda_{\max}}x(mT_s)+\theta_0+\Delta\Phi[n,m]\right)\right]. \qquad (4)
$$

### 3.1 Range FFT

For a fixed chirp, take an FFT along $n$. A peak at beat frequency $f_b$ gives range $R_0=\frac{cf_b}{2K}$. Select that range bin and follow its complex value from chirp to chirp. Up to a constant FFT gain and phase, this sequence has the form

$$
y[m]\propto A_t A_r\exp\!\left[j\left(\frac{4\pi}{\lambda_{\max}}x(mT_s)+\theta_0+\Delta\Phi[0,m]\right)\right]. \qquad (5)
$$

### 3.2 Doppler FFT

For approximately constant radial velocity $v$, $R(t_s)=R_0+vt_s$, so $x(mT_s)=vmT_s$. Consecutive chirps differ in phase by a constant amount. In radians per slow-time sample, that increment and the corresponding velocity are

$$
\omega=\frac{4\pi vT_s}{\lambda_{\max}},\qquad v=\frac{\omega\lambda_{\max}}{4\pi T_s}. \qquad (6)
$$

Take a second FFT, now along $m$, to estimate $\omega$. In hertz, $f_D=\frac{\omega}{2\pi T_s}$ and $v=\frac{\lambda_{\max} f_D}{2}$. The velocity sign follows the mixing convention in (3). With time-division multiplexed transmitters, use the interval between observations by the **same** transmitter.

## 4. Angle estimation

### 4.1 The virtual array and the phase between antennas

The TI IWR6843AOP has three transmitters and four receivers. Pairing each transmitter with each receiver gives 12 distinct virtual elements. In the orientation shown in Figure 1, the top two rows each have two elements on the right, and the bottom two rows each have four. A distant reflector sends almost the same wave to all the selected elements, but the paths to those elements have slightly different lengths.

![Figure 1. Virtual antenna positions of the TI IWR6843AOP. Each circle represents one TX–RX pair. The spacing d between adjacent elements is half a wavelength.](figures/virtual-array.png)

[TI IWR6843AOP datasheet, Fig. 7-4](https://www.ti.com/lit/ds/symlink/iwr6843aop.pdf#page=37).

![Figure 2. Paths from reflector O to antennas A, B and C in a right-handed radar coordinate system. The azimuth and elevation angles are marked θ and φ.](figures/phase-difference.png)

**Signal formulation.** Use the first of $M$ selected elements as the phase reference. If $\Phi$ is its common starting phase and $\omega_i$ is element $i$’s additional spatial phase, the array samples form the row vector

$$
S=A_tA_r e^{j\Phi}\left[1,e^{j\omega_1},\ldots,e^{j\omega_{M-1}}\right]. \qquad (7)
$$

**Azimuth.** In the horizontal plane, measure $\theta$ from broadside. In Figure 2 the extra path is $AD=AB\sin\theta$. For $AB=d=\frac{\lambda}{2}$, the phase difference between adjacent elements is

$$
\Delta\omega_a=2\pi f_c\Delta t=2\pi f_c\frac{AD}{c}=\pi\sin\theta. \qquad (8)
$$

**Elevation.** Take the vertical baseline between B and C. With the elevation angle $\phi$ and the same half-wavelength spacing, the projected path difference is $CE=d\sin\phi$, which gives

$$
\Delta\omega_e=2\pi f_c\Delta t=2\pi f_c\frac{CE}{c}=\pi\sin\phi. \qquad (9)
$$

Here $f_c$ denotes the carrier frequency and $\lambda=\frac{c}{f_c}$ for the array model. The one-dimensional examples treat the corresponding principal planes. A joint azimuth/elevation scan uses the full arrival direction and actual element coordinates.

### 4.2 Angle FFT

**Azimuth FFT.** Read the four elements in the bottom row of Figure 1 from left to right. For four elements at half-wavelength spacing the samples are

$$
S_a=A_tA_r e^{j\Phi}\left[1,e^{j\pi\sin\theta},e^{j2\pi\sin\theta},e^{j3\pi\sin\theta}\right]. \qquad (10)
$$

The $k$th entry has the factor $\exp\!\left[j2\pi(k-1)\frac{\sin\theta}{2}\right]$. The phase progresses along the array just as a complex sinusoid progresses in time. A spatial FFT estimates the frequency $\frac{\sin\theta}{2}$ in cycles per element, from which we can recover the angle.

**Elevation FFT.** Read the four elements in the rightmost column of Figure 1 from bottom to top, using the phase convention of (9).

$$
S_e=A_tA_r e^{j\Phi}\left[1,e^{j\pi\sin\phi},e^{j2\pi\sin\phi},e^{j3\pi\sin\phi}\right]. \qquad (11)
$$

The spatial FFT along this column estimates $\frac{\sin\phi}{2}$ in cycles per element. For either axis, keep the signed frequency bins and the array order consistent when converting the FFT peak to an angle.

## References

M. Alizadeh, *[Remote vital signs monitoring using a mm-wave FMCW radar](https://uwspace.uwaterloo.ca/items/bb4b0d76-2730-47e5-a8ca-44fe740c2b26)*, master’s thesis, University of Waterloo, 2019.
