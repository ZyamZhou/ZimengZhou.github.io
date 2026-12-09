# FMCW Radar Fundamentals

*Zimeng Zhou · TI mmWave radar tutorials, Episode 1*

I play with TI mmWave radars. I wrote these notes so that a page of equations or a hardware setup question wouldn’t stop someone from trying radar. A dot on the screen has a range and a direction. If the object moves, it also has a radial velocity. All three estimates come from the same recording. What changes is the axis along which we compare samples.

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

The TI IWR6843AOP has three transmitters and four receivers. Their transmitter–receiver pairs sample the virtual planar array in Figure 1. A distant reflector sends almost the same wave to all the selected elements, but the paths to those elements have slightly different lengths.

![Figure 1. The virtual planar array of the TI IWR6843AOP radar.](figures/virtual-array.png)

![Figure 2. The signal from a reflector at O reaches antenna positions A, B and C along different paths.](figures/phase-difference.png)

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

**Azimuth FFT.** Select the horizontal elements in the fourth row of Figure 1, following the element order shown. For four elements at half-wavelength spacing the samples are

$$
S_a=A_tA_r e^{j\Phi}\left[1,e^{j\pi\sin\theta},e^{j2\pi\sin\theta},e^{j3\pi\sin\theta}\right]. \qquad (10)
$$

The $k$th entry has the factor $\exp\!\left[j2\pi(k-1)\frac{\sin\theta}{2}\right]$. The phase progresses along the array just as a complex sinusoid progresses in time. A spatial FFT estimates the frequency $\frac{\sin\theta}{2}$ in cycles per element, from which we can recover the angle.

**Elevation FFT.** Apply the same idea to the first column of Figure 1, using the vertical element coordinates and phase convention of (9).

$$
S_e=A_tA_r e^{j\Phi}\left[1,e^{j\pi\sin\phi},e^{j2\pi\sin\phi},e^{j3\pi\sin\phi}\right]. \qquad (11)
$$

The spatial FFT along this column estimates $\frac{\sin\phi}{2}$ in cycles per element. For either axis, keep the signed frequency bins and the array order consistent when converting the FFT peak to an angle.

### 4.3 MVDR

The angle FFT compares the array measurements with fixed steering directions. Minimum variance distortionless response (MVDR), also called Capon beamforming, asks how small the output power can be if a wave from one chosen direction must pass with unit gain. If a strong signal arrives from that direction, the beamformer must pass it, producing a peak in the angular spectrum.

**Build a spatial snapshot.** Fix a range bin. Stack the complex samples from $M$ selected channels into a column $\mathbf{x}_\ell\in\mathbb{C}^M$ at slow-time index $\ell$. For one far-field arrival, $\mathbf{x}_\ell=\mathbf{a}(\theta)s_\ell+\mathbf{n}_\ell$, where $s_\ell$ is the complex return at the reference element and $\mathbf{n}_\ell$ collects other returns and receiver noise. For a horizontal row at zero elevation, with the positive phase convention of (8), the steering vector is

$$
a_m(\theta)=\exp\!\left(j\,2\pi\frac{m d\sin\theta}{\lambda}\right)=\exp\!\left(j\pi m\sin\theta\right),\qquad m=0,\ldots,M-1. \qquad (12)
$$

For a planar array, replace $md\sin\theta$ with $\mathbf{r}_m^T\mathbf{u}(\theta,\phi)$. Here $\mathbf{r}_m$ is the virtual element’s position relative to the reference element, and $\mathbf{u}$ points toward the trial direction in that same coordinate frame.

**Estimate the spatial covariance.** Gather $L$ snapshots from the same range bin with the same channel ordering. The off-diagonal entries retain the relative phases between channels. With $H$ denoting conjugate transpose, the sample covariance and its diagonally loaded form are

$$
\mathbf{R}_{\mathrm{s}}=\frac{1}{L}\sum_{\ell=1}^{L}\mathbf{x}_\ell\mathbf{x}_\ell^H,\qquad
\mathbf{R}_\delta=\mathbf{R}_{\mathrm{s}}+\delta\mathbf{I}_M. \qquad (13)
$$

Use a short enough interval that the directions and ranges of the dominant returns change little. The sample matrix is singular when $L<M$ and can be poorly conditioned even with more snapshots. For a bin with nonzero power, $\delta=0.01\,\frac{\mathrm{tr}(\mathbf{R}_{\mathrm{s}})}{M}$ is one starting value to test. Larger loads generally reduce the array’s ability to suppress competing arrivals.

**Scan and read the peaks.** The output at one trial angle is $y_\ell=\mathbf{w}^H\mathbf{x}_\ell$. Minimize $\mathbf{w}^H\mathbf{R}_\delta\mathbf{w}$ subject to $\mathbf{w}^H\mathbf{a}(\theta)=1$. The constraint preserves the amplitude and phase of a wave from that direction. The optimum weights and their minimum output power are

$$
\mathbf{w}_{\mathrm{MVDR}}(\theta)=
\frac{\mathbf{R}_\delta^{-1}\mathbf{a}(\theta)}
{\mathbf{a}^H(\theta)\mathbf{R}_\delta^{-1}\mathbf{a}(\theta)}. \qquad (14)
$$

$$
P_{\mathrm{MVDR}}(\theta)=\frac{1}
{\mathbf{a}^H(\theta)\mathbf{R}_\delta^{-1}\mathbf{a}(\theta)}. \qquad (15)
$$

Factor $\mathbf{R}_\delta$ once per range bin. For each angle solve $\mathbf{R}_\delta\mathbf{z}=\mathbf{a}(\theta)$, then evaluate $\frac{1}{\operatorname{Re}\{\mathbf{a}^H(\theta)\mathbf{z}\}}$. Peaks give candidate arrival directions at that range. A quick sign check uses a four-element row and a source at $+30^\circ$. Its steering vector is $[1,j,-1,-j]^T$, and its spectrum should peak at $+30^\circ$.

**On a TI board.** Use complex per-antenna range-bin data. Once the board has reduced a measurement to a point in its output cloud, the channel phases needed for this calculation are gone. Check virtual-channel order and phase calibration for the chosen chirp configuration. With time-division multiplexed transmitters, compensate the Doppler phase accumulated by a moving reflector between transmit slots before combining the channels. A stationary reflector at a known angle is a useful first check. [TI’s people-tracking reference design](https://www.ti.com/lit/ug/tidue71d/tidue71d.pdf)

For the TI IWR6843AOP evaluation board, use a demo built for that board and its matching configuration. Once the visualizer is receiving frames, walk towards the board and then step sideways. In the first pass, look for decreasing range. In the second, look for a change in angle. A USB point cloud is enough for this check. For your own angle estimator you need complex per-antenna measurements, which you can obtain from a raw ADC capture with the DCA1000EVM. [TI’s board guide and capture options](https://www.ti.com/tool/IWR6843AOPEVM)

## Try the four-antenna example

A synthetic source at $+30^\circ$ has unit power. Each of the four channels has independent noise of power 0.1. The plotted spectrum is normalized to its peak.

![MVDR scan for the four-element example, with a peak at +30 degrees.](../assets/mvdr-angle-scan.png)

```python
import numpy as np

angles = np.linspace(-75, 75, 601)
m = np.arange(4)[:, None]
A = np.exp(1j * np.pi * m * np.sin(np.deg2rad(angles)))
a = np.array([1, 1j, -1, -1j])[:, None]
R = a @ a.conj().T + 0.1 * np.eye(4)
load = 0.01 * R.trace().real / 4
Z = np.linalg.solve(R + load * np.eye(4), A)
power = 1 / (A.conj() * Z).sum(axis=0).real
power_db = 10 * np.log10(power / power.max())
print(angles[power.argmax()])  # 30.0 degrees
```

## References

J. Capon, “High-resolution frequency-wavenumber spectrum analysis,” *Proceedings of the IEEE*, vol. 57, no. 8, pp. 1408–1418, 1969. [DOI](https://doi.org/10.1109/PROC.1969.7278)

M. Alizadeh, *[Remote vital signs monitoring using a mm-wave FMCW radar](https://uwspace.uwaterloo.ca/items/bb4b0d76-2730-47e5-a8ca-44fe740c2b26)*, master’s thesis, University of Waterloo, 2019.
