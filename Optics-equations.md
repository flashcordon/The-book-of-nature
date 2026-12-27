# The main equations of optics

Optics studies light, its propagation, its interaction with matter and the formation of images. Geometrical optics describes light through rays; wave optics describes interference and diffraction; electromagnetic optics includes polarization and material response; quantum optics describes light through photons and quantum states.

This reference presents the main equations of these domains, together with laser, fiber, nonlinear, instrumental and astronomical optics. Each equation is accompanied by a plain-language explanation in English and the principal assumptions that determine its validity.

**Conventions:** SI units are used unless stated otherwise. The speed of light in vacuum is $c$, the vacuum wavelength is $\lambda_0$, the optical frequency is $\nu$, and angular frequency is $\omega=2\pi\nu$. Unless otherwise specified, monochromatic electromagnetic fields have time dependence $e^{-i\omega t}$; a wave traveling in the positive $z$ direction therefore has spatial phase $e^{ikz}$. The symbol $n$ denotes the phase refractive index. In ordinary transparent nonmagnetic media, $n$ is real and positive.

## 1. Electromagnetic foundations and wave propagation

### 1.1. Maxwell's equations in a source-free vacuum

$$
\nabla\cdot\mathbf E=0
$$

$$
\nabla\cdot\mathbf B=0
$$

$$
\nabla\times\mathbf E=-\frac{\partial\mathbf B}{\partial t}
$$

$$
\nabla\times\mathbf B=
\frac1{c^2}\frac{\partial\mathbf E}{\partial t}
$$

**In plain language:** Electric and magnetic fields can vary and propagate even where no electric charge or current is present. Their coupled evolution is the foundation of electromagnetic light propagation.

### 1.2. Electromagnetic wave equations

**In a homogeneous source-free vacuum:**

$$
\nabla^2\mathbf E-
\frac1{c^2}\frac{\partial^2\mathbf E}{\partial t^2}=0
$$

$$
\nabla^2\mathbf B-
\frac1{c^2}\frac{\partial^2\mathbf B}{\partial t^2}=0
$$

**In plain language:** Electric and magnetic disturbances propagate through vacuum as waves at the speed of light.

### 1.3. Speed of light and material refractive index

$$
c=\frac1{\sqrt{\varepsilon_0\mu_0}}
$$

$$
n=\sqrt{\varepsilon_r\mu_r}
$$

$$
v_p=\frac cn
$$

**In plain language:** The vacuum speed of light is determined by the vacuum permittivity and permeability. In a homogeneous isotropic transparent medium, the phase velocity depends on its electric and magnetic response. For ordinary optical dielectrics, the relative magnetic permeability is approximately one.

### 1.4. Frequency, wavelength and wave number

$$
\omega=2\pi\nu,\qquad
k_0=\frac{2\pi}{\lambda_0}=\frac{\omega}{c}
$$

$$
\lambda_0=\frac c\nu,\qquad
\lambda=\frac{\lambda_0}{n},\qquad
k=nk_0
$$

**In plain language:** Wavelength and frequency characterize the spatial and temporal repetition of a light wave. When light enters a stationary transparent medium, its frequency remains unchanged but its phase velocity and wavelength change.

### 1.5. Monochromatic plane wave

$$
\mathbf{E}(\mathbf{r},t)=
\mathrm{Re}\left(
\mathbf{E}_0 e^{i(\mathbf{k}\cdot\mathbf{r}-\omega t)}
\right)
$$

**In plain language:** An ideal plane wave has planar surfaces of constant phase. Its wave vector determines the propagation direction and wavelength, its frequency determines how rapidly the field oscillates, and its complex amplitude specifies amplitude and polarization.

### 1.6. Transverse electromagnetic fields

**For a plane wave in a homogeneous isotropic lossless medium:**

$$
\mathbf k\cdot\mathbf E_0=0,
\qquad
\mathbf k\cdot\mathbf B_0=0
$$

$$
\mathbf B_0=\frac{\mathbf k\times\mathbf E_0}{\omega}
$$

**In plain language:** In an ordinary isotropic medium, the electric and magnetic fields of a plane wave are perpendicular to its propagation direction and to each other.

### 1.7. Helmholtz equation

**For a monochromatic field in a homogeneous source-free medium:**

$$
\nabla^2U+k^2U=0
$$

**In plain language:** Separating out the time oscillation from the wave equation leaves a spatial equation for the complex optical amplitude. The Helmholtz equation determines monochromatic wave propagation and, under a scalar approximation, provides a basis for diffraction and imaging theory.

### 1.8. Spherical wave

**For an outgoing scalar monochromatic wave outside a point source in a homogeneous three-dimensional medium:**

$$
U(r)=A\frac{e^{ikr}}r
$$

**In plain language:** The phase of an outgoing spherical wave advances radially and its amplitude decreases as the inverse of distance. Its intensity decreases with the inverse square of distance as energy spreads over larger spherical surfaces.

### 1.9. Poynting vector and irradiance

$$
\mathbf S=\mathbf E\times\mathbf H
$$

**For harmonic phasors in a lossless nonmagnetic medium:**

$$
\langle\mathbf S\rangle=
\frac12\mathrm{Re}(\mathbf E_0\times\overline{\mathbf H_0})
$$

$$
I=\frac12n\varepsilon_0c|\mathbf E_0|^2
$$

**In plain language:** The Poynting vector describes the direction and rate of electromagnetic energy flow per unit area. For a plane wave in the stated medium, the time-averaged irradiance is proportional to the squared electric-field amplitude.

## 2. Geometrical optics and ray propagation

Geometrical optics applies when relevant structures and variations in refractive index are large compared with the wavelength, apart from interfaces where wave boundary conditions may also be necessary.

### 2.1. Optical path length

$$
\mathrm{OPL}=\int_A^B n(\mathbf r)\,ds
$$

$$
\phi=k_0\,\mathrm{OPL}
$$

**In plain language:** Optical path length measures how much phase light accumulates along a path. Traveling a given geometrical distance through a medium with higher refractive index adds more optical phase.

### 2.2. Fermat's principle

$$
\delta\int_A^B n(\mathbf r)\,ds=0
$$

**In plain language:** A geometrical light ray follows a path whose optical path length is stationary under small variations with fixed endpoints. This is not necessarily the shortest path; it can also be another stationary path.

### 2.3. Eikonal equation

**For a slowly varying isotropic refractive index, writing a scalar field locally as $U=Ae^{ik_0S_e}$:**

$$
|\nabla S_e|^2=n^2(\mathbf r)
$$

**In plain language:** The eikonal describes wavefront geometry in the short-wavelength limit. Its gradient points along the local propagation direction and its magnitude is the refractive index.

### 2.4. Ray equation in a graded-index medium

$$
\frac d{ds}
\left(n\frac{d\mathbf r}{ds}\right)=\nabla n
$$

**In plain language:** Light rays bend continuously in media with spatially varying refractive index. Such gradients can guide light or produce effects such as atmospheric refraction and mirages.

### 2.5. Law of reflection

$$
\theta_r=\theta_i
$$

**In plain language:** The angle of reflection equals the angle of incidence, both measured from the surface normal. The incident ray, reflected ray and surface normal lie in the same plane for a planar isotropic interface.

### 2.6. Snell's law

$$
n_1\sin\theta_i=n_2\sin\theta_t
$$

**In plain language:** Light changes direction when it crosses an interface between media with different refractive indices. It generally bends toward the normal when entering a medium of higher phase refractive index and away from the normal when entering a lower-index medium.

### 2.7. Total internal reflection and critical angle

**When $n_1>n_2$:**

$$
\theta_c=\arcsin\left(\frac{n_2}{n_1}\right)
$$

**In plain language:** Above the critical angle for incidence from the higher-index transparent medium, no propagating transmitted ray exists in the lower-index medium. Light is totally reflected, although an evanescent electromagnetic field extends into the second medium.

### 2.8. Deviation by a prism

**For a prism of apex angle $A_p$ surrounded by air, at minimum deviation:**

$$
n=\frac{\sin[(A_p+\delta_{\min})/2]}{\sin(A_p/2)}
$$

**Thin-prism approximation for small apex and deviation angles:**

$$
\delta\simeq(n-1)A_p
$$

**In plain language:** A prism changes the propagation direction of light by refraction at two faces. Because refractive index generally depends on wavelength, the deviation differs for different colors, allowing a prism to disperse white light.

### 2.9. Spherical mirror equation

**In the paraxial real-is-positive convention, with positive object and image distances for real objects and real images and positive focal length for a concave mirror:**

$$
\frac1{s_o}+\frac1{s_i}=\frac1f
$$

$$
f=\frac{R_{\mathrm{mir}}}{2}
$$

**In plain language:** A spherical mirror forms an image at a location determined by object distance and focal length. For paraxial rays, the focal length is half the signed radius of curvature; the formula does not account for spherical aberration at large aperture.

### 2.10. Refraction at a spherical interface

**With light traveling left to right, $s_o$ positive for a real object to the left, $s_i$ positive for a real image to the right, and $R_c$ positive when the center of curvature lies to the right:**

$$
\frac{n_1}{s_o}+\frac{n_2}{s_i}
=\frac{n_2-n_1}{R_c}
$$

**In plain language:** A curved refracting interface can converge or diverge light depending on its curvature and the refractive index change. The image location follows from the optical power of that surface in the paraxial approximation.

### 2.11. Thin-lens equation and magnification

**For a thin lens surrounded by the same medium on both sides, using the real-is-positive distance convention:**

$$
\frac1f=\frac1{s_o}+\frac1{s_i}
$$

$$
m_t=\frac{h_i}{h_o}=-\frac{s_i}{s_o}
$$

**In plain language:** A thin lens forms an image at a distance determined by its focal length and the object's distance. The transverse magnification determines the relative image size and orientation; negative magnification corresponds to an inverted image.

### 2.12. Lensmaker's equation

**For a thin lens of index $n_\ell$ in a surrounding medium of index $n_m$:**

$$
\frac1f=
\left(\frac{n_\ell}{n_m}-1\right)
\left(\frac1{R_1}-\frac1{R_2}\right)
$$

**For a thick lens in air, with axial thickness $d$, its effective focal length is:**

$$
\frac1f=
(n_\ell-1)
\left[
\frac1{R_1}-\frac1{R_2}
+\frac{(n_\ell-1)d}{n_\ell R_1R_2}
\right]
$$

**In plain language:** The focusing power of a lens depends on its refractive index relative to its surroundings, the curvature of its two surfaces, and, for a thick lens, its thickness. The radii are signed positive when the respective center of curvature lies to the right in a left-to-right propagation convention.

### 2.13. Optical power and separated lenses

**For a lens in air:**

$$
\mathcal P=\frac1f
$$

**For two thin lenses separated by distance $d$ in air:**

$$
\mathcal P_{\mathrm{eq}}=
\mathcal P_1+\mathcal P_2-d\mathcal P_1\mathcal P_2
$$

**In plain language:** Optical power measures how strongly a lens converges or diverges rays, in inverse meters or diopters. Two lenses in contact have powers that add; separating them introduces a correction and shifts the principal planes.

### 2.14. ABCD ray-transfer matrices

**In paraxial optics, using ray vector $(y,\theta)$ within a uniform medium:**

$$
\begin{pmatrix}y_2\cr\theta_2\end{pmatrix}=\begin{pmatrix}A&B\cr C&D\end{pmatrix}\begin{pmatrix}y_1\cr\theta_1\end{pmatrix}
$$

**Free propagation through distance $d$:**

$$
M_{\mathrm{prop}}=\begin{pmatrix}1&d\cr 0&1\end{pmatrix}
$$

**Thin lens of focal length $f$:**

$$
M_{\mathrm{lens}}=\begin{pmatrix}1&0\cr -1/f&1\end{pmatrix}
$$

**Plane refraction from index $n_1$ to $n_2$:**

$$
M_{\mathrm{interface}}=\begin{pmatrix}1&0\cr 0&n_1/n_2\end{pmatrix}
$$


**In plain language:** An optical system can be represented as a product of matrices acting on ray height and paraxial slope. Each propagation, lens or interface changes these quantities in a defined way. Matrices multiply in the order experienced by the light, with the first element acting on the right.

### 2.15. Lagrange optical invariant

**For two paraxial rays passing through an ideal centered optical system:**

$$
H_{\mathrm{opt}}=n(y_1\theta_2-y_2\theta_1)
=\mathrm{constant}
$$

**In plain language:** An optical system trades beam or image size against angular spread. The paraxial invariant expresses a fundamental constraint on this transformation and is related to the conservation of optical étendue.

### 2.16. Longitudinal chromatic aberration of a thin lens

**For a thin lens in air with fixed curvature and a small wavelength-dependent change in refractive index:**

$$
\frac{\Delta f}{f}\simeq-\frac{\Delta n}{n-1}
$$

**In plain language:** A lens made from a dispersive material brings different wavelengths to different focal positions. Changes in its refractive index change its focal length. Combining materials with different dispersions is one way to reduce this chromatic aberration.

## 3. Electromagnetic interfaces, reflection and transmission

### 3.1. Electromagnetic boundary conditions

**At an interface without free surface charge or free surface current:**

$$
\hat{\mathbf n}\times(\mathbf E_2-\mathbf E_1)=0
$$

$$
\hat{\mathbf n}\times(\mathbf H_2-\mathbf H_1)=0
$$

$$
\hat{\mathbf n}\cdot(\mathbf D_2-\mathbf D_1)=0
$$

$$
\hat{\mathbf n}\cdot(\mathbf B_2-\mathbf B_1)=0
$$

**In plain language:** Maxwell's equations require specific components of electromagnetic fields to match at a material boundary. These conditions determine reflected and transmitted waves, including their amplitudes and polarization.

### 3.2. Fresnel amplitude coefficients

**For nonmagnetic transparent isotropic media, with $\theta_i,\theta_t$ related by Snell's law and customary incident/reflected/transmitted s and p polarization bases:**

$$
r_s=\frac{n_1\cos\theta_i-n_2\cos\theta_t}
{n_1\cos\theta_i+n_2\cos\theta_t}
$$

$$
t_s=\frac{2n_1\cos\theta_i}
{n_1\cos\theta_i+n_2\cos\theta_t}
$$

$$
r_p=\frac{n_2\cos\theta_i-n_1\cos\theta_t}
{n_2\cos\theta_i+n_1\cos\theta_t}
$$

$$
t_p=\frac{2n_1\cos\theta_i}
{n_2\cos\theta_i+n_1\cos\theta_t}
$$

**In plain language:** At an interface, some field amplitude is reflected and some transmitted. The proportions and phase changes depend on refractive indices, incidence angle and polarization. The sign of the p-polarized reflection amplitude depends on the reflected polarization basis; measurable power is unaffected by changing that basis.

### 3.3. Fresnel power coefficients

**For a propagating transmitted wave in lossless nonmagnetic media:**

$$
\mathcal R_{s,p}=|r_{s,p}|^2
$$

$$
\mathcal T_{s,p}=
\frac{n_2\cos\theta_t}{n_1\cos\theta_i}|t_{s,p}|^2
$$

$$
\mathcal R_{s,p}+\mathcal T_{s,p}=1
$$

**In plain language:** Reflectance and transmittance describe the fractions of incoming optical power that are reflected and transmitted. The extra factor in transmittance accounts for the changed wave impedance and the angle at which energy crosses the interface. In the absence of absorption or other channels, the two fractions sum to one.

### 3.4. Normal-incidence reflectance

**At a single lossless dielectric interface at normal incidence:**

$$
\mathcal R_0=
\left(\frac{n_1-n_2}{n_1+n_2}\right)^2
$$

**In plain language:** Even at normal incidence, an abrupt refractive-index mismatch reflects light. Larger index contrasts generally produce greater reflectance.

### 3.5. Brewster angle

**For two lossless nonmagnetic dielectrics:**

$$
\tan\theta_B=\frac{n_2}{n_1}
$$

$$
r_p(\theta_B)=0
$$

**In plain language:** At the Brewster angle, p-polarized light is not reflected by the ideal interface. Reflection therefore preferentially selects s-polarization, which is the basis of polarization by reflection.

### 3.6. Evanescent-field penetration depth

**For total internal reflection at a planar boundary, with depth $z$ measured into the lower-index medium:**

$$
\gamma_{\mathrm{ev}}=
k_0\sqrt{n_1^2\sin^2\theta_i-n_2^2}
$$

$$
E(z)\propto e^{-\gamma_{\mathrm{ev}}z}
$$

$$
d_{\mathrm{ev,amp}}=\frac1{\gamma_{\mathrm{ev}}}
$$

**In plain language:** During total internal reflection, the electric field penetrates a short distance into the lower-index medium and decays exponentially. The amplitude penetration depth is not the same as the intensity penetration depth, which is half as large. This near field enables effects such as frustrated total internal reflection.

### 3.7. Quarter-wave antireflection coating

**For a single lossless transparent layer at normal incidence, designed for a vacuum wavelength $\lambda_0$:**

$$
n_f=\sqrt{n_0n_s}
$$

$$
d=\frac{\lambda_0}{4n_f}
$$

**In plain language:** A thin coating can cause reflections from its front and rear surfaces to interfere destructively. When its refractive index and optical thickness satisfy the matching conditions, reflection ideally vanishes at the design wavelength. The cancellation is generally wavelength and angle dependent.

### 3.8. Bragg reflector

**For alternating quarter-wave layers at normal incidence:**

$$
n_Hd_H=n_Ld_L=\frac{\lambda_B}{4}
$$

**In plain language:** Alternating high- and low-index layers can make reflected waves add coherently. A dielectric Bragg mirror can achieve high reflectance near a chosen design wavelength, with performance depending on index contrast, number of layers and termination.

## 4. Interference and interferometry

### 4.1. Principle of superposition

**In a linear optical medium:**

$$
U_{\mathrm{tot}}=\sum_jU_j
$$

$$
I\propto |U_{\mathrm{tot}}|^2
$$

**In plain language:** Optical fields add as amplitudes, not directly as intensities. When the combined amplitude is squared, cross terms appear that can produce constructive or destructive interference.

### 4.2. Two-beam interference

**For mutually coherent, equally polarized beams at the same frequency:**

$$
I=I_1+I_2+2\sqrt{I_1I_2}\cos\Delta\phi
$$

**In plain language:** Two light beams reinforce or partially cancel one another depending on their relative phase. Complete cancellation requires equal amplitudes and an appropriate relative phase.

### 4.3. Optical phase difference

$$
\Delta\phi=\frac{2\pi}{\lambda_0}\Delta\mathrm{OPL}
+\Delta\phi_0
$$

**In plain language:** A difference in optical path creates a difference in phase, as can reflection, transmission or an initial phase offset. Interference therefore provides a sensitive way to measure changes in distance or refractive index.

### 4.4. Constructive and destructive interference

**For no additional phase offset:**

$$
\Delta\mathrm{OPL}=m\lambda_0
\qquad\text{(constructive)}
$$

$$
\Delta\mathrm{OPL}=\left(m+\frac12\right)\lambda_0
\qquad\text{(destructive)}
$$

**In plain language:** Waves arrive in phase when their optical path difference equals an integer number of wavelengths. They arrive in opposite phase when the difference equals a half-integer number of wavelengths. For equal amplitudes, these conditions produce maximum or zero interference intensity, respectively.

### 4.5. Young double-slit interference

**For narrow slits separated by distance $d$, with small observation angles on a screen at distance $L_s$ in a uniform medium of wavelength $\lambda$:**

$$
d\sin\theta_m=m\lambda
$$

$$
y_m\simeq\frac{m\lambda L_s}{d}
$$

$$
\Delta y\simeq\frac{\lambda L_s}{d}
$$

**In plain language:** Light passing through two separated slits forms a pattern of bright and dark fringes. The fringe spacing increases with wavelength and screen distance, and decreases with slit separation.

### 4.6. Thin-film interference

**For a film of refractive index $n_f$, thickness $d$ and internal refraction angle $\theta_f$:**

$$
\Delta\phi=
\frac{4\pi n_fd\cos\theta_f}{\lambda_0}
+\Delta\phi_{\mathrm{refl}}
$$

**In plain language:** Reflections from the front and back faces of a film acquire different optical phases. The film thickness, refractive index, incidence angle and reflection phase shifts determine which wavelengths are enhanced or suppressed.

### 4.7. Michelson interferometer

**For a mirror displacement $\Delta x$ along its arm in vacuum:**

$$
\Delta\mathrm{OPL}=2\Delta x
$$

$$
\Delta\phi=\frac{4\pi\Delta x}{\lambda_0}
$$

$$
N_{\mathrm{fringes}}=\frac{2\Delta x}{\lambda_0}
$$

**In plain language:** The light traverses the moving arm twice, so moving a mirror by half a wavelength shifts the interference pattern through one full fringe. Michelson interferometers can measure tiny displacement or optical path variations.

### 4.8. Mach–Zehnder interferometer

**For an ideal lossless balanced interferometer with phase convention chosen so that one output is bright at zero differential phase:**

$$
I_1=\frac{I_{\mathrm{in}}}{2}(1+\cos\Delta\phi)
$$

$$
I_2=\frac{I_{\mathrm{in}}}{2}(1-\cos\Delta\phi)
$$

**In plain language:** Two beam splitters divide and recombine light along separate paths. A phase change transfers power between complementary outputs while total output power remains constant.

### 4.9. Fabry–Pérot transmission

**For a lossless cavity of thickness $L_c$ with constant mirror reflection phases absorbed into the resonance convention and two identical mirrors of power reflectance $\mathcal R_m$:**

$$
\delta_{\mathrm{rt}}=\frac{4\pi nL_c\cos\theta}{\lambda_0}
$$

$$
\mathcal T_{\mathrm{FP}}=
\frac1{1+F_A\sin^2(\delta_{\mathrm{rt}}/2)}
$$

$$
F_A=\frac{4\mathcal R_m}{(1-\mathcal R_m)^2}
$$

**In plain language:** Light reflected repeatedly inside a Fabry–Pérot cavity interferes with itself. Transmission becomes large at resonant round-trip phases and small between them. The coefficient $F_A$ controls the sharpness of the peaks and is not the finesse itself.

### 4.10. Free spectral range and finesse

**For a plane-parallel cavity at normal incidence with negligible mirror-phase dispersion:**

$$
\Delta\nu_{\mathrm{FSR}}\simeq\frac{c}{2n_gL_c}
$$

$$
\mathcal F=
\frac{\Delta\nu_{\mathrm{FSR}}}{\Delta\nu_{\mathrm{FWHM}}}
\simeq\frac{\pi\sqrt{\mathcal R_m}}{1-\mathcal R_m}
$$

**In plain language:** The free spectral range is the frequency separation between neighboring resonances. Finesse compares that separation with each resonance's linewidth. High-reflectivity mirrors yield narrow transmission peaks in the high-finesse, lossless symmetric limit.

## 5. Diffraction and spatial propagation

### 5.1. Fresnel number

$$
N_F=\frac{a_{\mathrm{ap}}^2}{\lambda z}
$$

**In plain language:** The Fresnel number compares aperture size squared with the product of propagation distance and wavelength. A small Fresnel number corresponds to far-field diffraction, whereas larger values require near-field diffraction analysis. The exact numerical boundary depends on aperture geometry and the desired accuracy.

### 5.2. Paraxial wave equation

**For a scalar field $U(\mathbf r)=u(x,y,z)e^{ikz}$ whose envelope varies slowly along the propagation direction:**

$$
2ik\frac{\partial u}{\partial z}
+\nabla_\perp^2u=0
$$

**In plain language:** A slowly varying optical beam propagates and diffracts because its transverse profile contains spatial variations. The paraxial approximation neglects the second longitudinal derivative of the slowly varying envelope.

### 5.3. Fresnel diffraction integral

**For a monochromatic scalar field $U_0(x',y')$ in a uniform medium, propagated through distance $z$ in the paraxial approximation:**

$$
\begin{aligned}
U(x,y,z)={}&\frac{e^{ikz}}{i\lambda z}
\iint U_0(x',y')\\
&\times
\exp\left[
\frac{ik}{2z}
((x-x')^2+(y-y')^2)
\right]dx'\,dy'
\end{aligned}
$$

**In plain language:** Every point of the initial wavefront contributes to the field at the observation plane. The quadratic phase factor accounts for different propagation distances and determines how these contributions interfere in the near field.

### 5.4. Fraunhofer diffraction integral

**For far-field propagation, with phase variation across the aperture from its quadratic term negligible:**

$$
\begin{aligned}
U(x,y,z)\simeq{}&
\frac{e^{ikz}}{i\lambda z}
e^{ik(x^2+y^2)/(2z)}\\
&\times\iint U_0(x',y')
e^{-i2\pi(xx'+yy')/(\lambda z)}dx'\,dy'
\end{aligned}
$$

**In plain language:** Far-field diffraction is proportional to the Fourier transform of the illuminated aperture, apart from phase and scale factors. Smaller apertures generally produce more broadly spread diffraction patterns.

### 5.5. Angular-spectrum propagation

**Using transverse spatial frequencies $f_x,f_y$ in cycles per unit length:**

$$
\widetilde U(f_x,f_y,z)=
\widetilde U(f_x,f_y,0)e^{ik_zz}
$$

$$
k_z=2\pi\sqrt{\lambda^{-2}-f_x^2-f_y^2}
$$

**In plain language:** A general scalar optical field can be decomposed into plane waves traveling in different directions. Each component accumulates phase according to its longitudinal wave number. Spatial frequencies beyond the propagating range have imaginary longitudinal wave number and decay evanescently, using the outgoing or decaying branch.

### 5.6. Single-slit diffraction

**For a uniformly illuminated slit of width $a_{\mathrm{slit}}$ in the far field:**

$$
I(\theta)=I_0
\left(\frac{\sin\beta}{\beta}\right)^2
$$

$$
\beta=\frac{\pi a_{\mathrm{slit}}\sin\theta}{\lambda}
$$

**In plain language:** A single slit produces a broad central maximum and weaker side maxima. The first dark minima occur when $a_{\mathrm{slit}}\sin\theta=\pm\lambda$. A narrower slit creates a wider diffraction pattern.

### 5.7. Finite-width double-slit diffraction

**For two identical uniformly illuminated slits of width $a_{\mathrm{slit}}$ and center spacing $d$:**

$$
I(\theta)=I_0
\left(\frac{\sin\beta}{\beta}\right)^2
\cos^2\left(\frac{\pi d\sin\theta}{\lambda}\right)
$$

**In plain language:** The two-slit interference fringes are modulated by the broader diffraction envelope of each individual slit. Both the slit separation and the slit width determine the complete pattern.

### 5.8. Diffraction grating equation

**For a transmission grating in a uniform medium, with signed incidence and diffraction angles measured consistently relative to the normal:**

$$
d(\sin\theta_m-\sin\theta_i)=m\lambda
$$

**In plain language:** A periodic grating sends different wavelengths into different diffraction angles. The grating spacing and integer diffraction order determine the angular positions of the maxima.

### 5.9. Grating angular dispersion and resolving power

**At fixed incidence angle in a nondispersive surrounding medium:**

$$
\frac{d\theta_m}{d\lambda}=
\frac{m}{d\cos\theta_m}
$$

**For an ideal grating with $N_g$ uniformly illuminated periods and diffraction order $m$:**

$$
\mathcal R_{\mathrm{spec}}=
\frac{\lambda}{\Delta\lambda}
\simeq|m|N_g
$$

**In plain language:** Angular dispersion measures how rapidly diffraction angle changes with wavelength. An ideal grating with many illuminated grooves and a large diffraction order can distinguish closely spaced wavelengths, subject to instrumental broadening and overlapping orders.

### 5.10. Circular aperture and Airy pattern

**For a uniformly illuminated circular aperture of diameter $D_{\mathrm{ap}}$, in the scalar far field:**

$$
I(\theta)=I_0\left[\frac{2J_1(v)}v\right]^2
$$

$$
v=\frac{\pi D_{\mathrm{ap}}\sin\theta}{\lambda}
$$

**In plain language:** A circular aperture produces a central bright Airy disk surrounded by weaker diffraction rings. The Bessel function describes the distribution of light intensity.

### 5.11. Rayleigh criterion

**For two equally bright incoherent point sources imaged by an ideal circular aperture in the small-angle regime:**

$$
\theta_R\simeq1.22\frac{\lambda}{D_{\mathrm{ap}}}
$$

**In plain language:** Two point sources reach the conventional Rayleigh separation when one diffraction maximum coincides with the first minimum of the other. A larger aperture or shorter wavelength improves angular resolution. Rayleigh's criterion is a particular resolution benchmark, not an absolute information-theoretic limit.

## 6. Fourier optics and imaging theory

### 6.1. Two-dimensional Fourier transform

**Using spatial frequencies in cycles per unit length:**

$$
\widetilde U(f_x,f_y)=
\iint U(x,y)e^{-i2\pi(f_xx+f_yy)}\,dx\,dy
$$

$$
U(x,y)=\iint\widetilde U(f_x,f_y)
e^{i2\pi(f_xx+f_yy)}\,df_x\,df_y
$$

**In plain language:** An optical field can be decomposed into spatial frequencies. Gradual variations have low spatial frequencies and fine structural details have high spatial frequencies. Optical systems can transmit, suppress or shift these components.

### 6.2. Fourier transformation by a lens

**For an ideal thin lens with input field in its front focal plane and output field in its rear focal plane in a uniform medium:**

$$
U_f(x_f,y_f)\propto
\widetilde U_{\mathrm{in}}
\left(\frac{x_f}{\lambda f},\frac{y_f}{\lambda f}\right)
$$

**In plain language:** A lens maps spatial-frequency components of an input optical field to different positions in its Fourier plane. Placing a mask there allows selected spatial frequencies to be modified or removed.

### 6.3. Optical convolution and point spread function

**For a linear shift-invariant coherent imaging system:**

$$
U_i(\mathbf r)=
\int h_c(\mathbf r-\mathbf r')U_o(\mathbf r')\,d^2r'
$$

**For spatially incoherent imaging, in consistently scaled image coordinates:**

$$
I_i(\mathbf r)=
\int h_I(\mathbf r-\mathbf r')I_o(\mathbf r')\,d^2r'
$$

$$
h_I(\mathbf r)\propto|h_c(\mathbf r)|^2
$$

**In plain language:** An optical system spreads light from a point into a finite pattern. In coherent imaging, complex field amplitudes are combined; in incoherent imaging, the corresponding intensity patterns are combined. The intensity pattern from a point object is called the point spread function.

### 6.4. Coherent transfer function

$$
\widetilde U_i(\mathbf f)=H_c(\mathbf f)\widetilde U_o(\mathbf f)
$$

**In plain language:** A coherent optical system changes the amplitude and phase of each spatial-frequency component according to its transfer function. For an ideal aberration-free system, the pupil determines the spatial frequencies that are transmitted.

### 6.5. Optical transfer function and modulation transfer function

**For a spatially incoherent shift-invariant system, with normalized intensity point spread function:**

$$
\mathrm{OTF}(\mathbf f)=
\frac{\widetilde h_I(\mathbf f)}{\widetilde h_I(0)}
$$

$$
\mathrm{MTF}(\mathbf f)=|\mathrm{OTF}(\mathbf f)|
$$

**In plain language:** The optical transfer function specifies how an imaging system changes spatial intensity patterns in frequency space. Its magnitude, the modulation transfer function, measures how much contrast survives at each spatial frequency.

### 6.6. Circular-pupil modulation transfer function

**For ideal incoherent imaging through an aberration-free circular pupil, with normalized radial spatial frequency $\rho_f=f_{\mathrm{sp}}/f_{\mathrm{cut}}$ between zero and one:**

$$
\mathrm{MTF}(\rho_f)=\frac2\pi
\left[
\arccos\rho_f-\rho_f\sqrt{1-\rho_f^2}
\right]
$$

**The ideal MTF is zero beyond the cutoff.**

**In plain language:** An ideal circular optical aperture progressively reduces contrast at finer spatial scales and transmits no ordinary incoherent-image spatial frequency above its cutoff.

### 6.7. Numerical aperture and spatial-frequency cutoffs

$$
\mathrm{NA}=n\sin\theta_{\max}
$$

**Object-space cutoffs for ideal diffraction-limited scalar imaging with a clear pupil:**

$$
f_{\mathrm{cut,coh}}=\frac{\mathrm{NA}}{\lambda_0}
$$

$$
f_{\mathrm{cut,incoh}}=\frac{2\mathrm{NA}}{\lambda_0}
$$

**In plain language:** Numerical aperture measures the angular range of light that an optical system can collect. It sets characteristic spatial-frequency limits, which differ for coherent and incoherent imaging.

### 6.8. Diffraction-limited lateral resolution

**For conventional ideal incoherent imaging, using the circular-pupil Rayleigh criterion:**

$$
d_{\mathrm{Rayleigh}}\simeq
0.61\frac{\lambda_0}{\mathrm{NA}}
$$

**Characteristic Abbe lateral resolution scale under standard diffraction-limited imaging conditions:**

$$
d_{\mathrm{Abbe}}\simeq\frac{\lambda_0}{2\mathrm{NA}}
$$

**In plain language:** Imaging fine detail requires a sufficiently large numerical aperture or short wavelength. Different resolution criteria describe different target patterns and contrast thresholds, so their numerical coefficients need not be identical.

### 6.9. Strehl ratio and wavefront error

$$
S_{\mathrm{Strehl}}=
\frac{I_{\mathrm{peak,aberrated}}}
{I_{\mathrm{peak,ideal}}}
$$

**Maréchal approximation for small root-mean-square optical path error $\sigma_W$:**

$$
S_{\mathrm{Strehl}}\simeq
\exp\left[-\left(\frac{2\pi\sigma_W}{\lambda_0}\right)^2\right]
$$

**In plain language:** The Strehl ratio compares the focused central peak with that of an ideal diffraction-limited system of equal pupil amplitude and throughput. Wavefront aberrations redistribute light away from the peak. The exponential approximation is most useful for relatively small aberrations.

### 6.10. Sampling and Nyquist criterion

**For a band-limited image sampled with regular pixel spacing $p_{\mathrm{pix}}$:**

$$
f_{\mathrm{Nyq}}=\frac1{2p_{\mathrm{pix}}}
$$

$$
p_{\mathrm{pix}}\leq\frac1{2f_{\max}}
$$

**In plain language:** A detector must sample an image sufficiently finely to retain its highest spatial-frequency content without aliasing. Small detector pixels alone do not overcome an optical system's diffraction limit.

### 6.11. Aberrated pupil function

**For a scalar pupil transmission amplitude $A_p(x,y)$ and optical path error $W(x,y)$:**

$$
P_{\mathrm{pup}}(x,y)=A_p(x,y)
e^{i2\pi W(x,y)/\lambda_0}
$$

**In plain language:** Aberrations introduce phase variations across the optical pupil, changing the focused image. The pupil function combines both amplitude transmission and wavefront phase error. Its Fourier transform determines the coherent focal pattern in the usual paraxial approximation.

### 6.12. Diffraction-limited depth of focus

**Illustrative paraxial quarter-wave edge-to-center defocus criterion, using local image-space numerical aperture and surrounding refractive index $n$:**

$$
|W_{\mathrm{edge}}|\simeq
\frac{|\Delta z|\mathrm{NA}^2}{2n}
$$

$$
|\Delta z|\lesssim\frac{n\lambda_0}{2\mathrm{NA}^2}
$$

**In plain language:** Moving the image plane away from best focus introduces a spatially varying optical path error. Larger numerical aperture improves lateral resolution but reduces the range of acceptable focus positions. The quoted one-sided tolerance is a specific quarter-wave benchmark, not a universal definition of depth of field or depth of focus.

## 7. Polarization and anisotropic optics

### 7.1. Jones vector

**For fully polarized monochromatic light in a fixed transverse basis:**

$$
\mathbf{J}=\begin{pmatrix}E_{0x}\cr E_{0y}\end{pmatrix}=\begin{pmatrix}A_x e^{i\phi_x}\cr A_y e^{i\phi_y}\end{pmatrix}
$$

$$
\delta=\phi_y-\phi_x
$$

**In plain language:** Polarization is determined by the relative amplitudes and phase of the two perpendicular components of the electric field. Depending on these quantities, the field can trace a line, circle or ellipse in its transverse plane.

### 7.2. Linear and circular polarization states

**A normalized linear polarization at angle $\theta$:**

$$
\mathbf J_{\mathrm{lin}}=
\begin{pmatrix}\cos\theta\\\sin\theta\end{pmatrix}
$$

**Two orthogonal circular polarization states:**

$$
\mathbf J_{\pm}=
\frac1{\sqrt2}
\begin{pmatrix}1\\\pm i\end{pmatrix}
$$

**In plain language:** In linear polarization, the electric field oscillates along a fixed line. In circular polarization, equal-amplitude perpendicular components with a quarter-cycle phase difference cause the field direction to rotate. Naming the two circular handednesses requires specifying the propagation and viewing conventions.

### 7.3. Ideal linear polarizer and Malus's law

$$
J_{\mathrm{pol}}(\theta)=
\begin{pmatrix}
\cos^2\theta&\cos\theta\sin\theta\\
\cos\theta\sin\theta&\sin^2\theta
\end{pmatrix}
$$

$$
I_{\mathrm{out}}=I_{\mathrm{in}}\cos^2(\theta-\theta_0)
$$

**In plain language:** A linear polarizer transmits the component of the electric field parallel to its transmission axis. The transmitted intensity of linearly polarized input light follows Malus's law. An ideal polarizer transmits half the intensity of unpolarized input.

### 7.4. Birefringence and retardance

**For a plate of thickness $d$ with refractive indices $n_{\mathrm{slow}}$ and $n_{\mathrm{fast}}$ along its principal polarization axes:**

$$
\delta=\frac{2\pi d}{\lambda_0}
(n_{\mathrm{slow}}-n_{\mathrm{fast}})
$$

**In plain language:** Different polarization components propagate with different phase velocities through a birefringent medium. The resulting phase delay can change the polarization state.

### 7.5. Jones matrix of an ideal waveplate

$$
J_{\mathrm{ret}}=
\begin{pmatrix}1&0\\0&e^{i\delta}\end{pmatrix}
$$

**For a plate whose principal axes are rotated by $\theta$ in the laboratory:**

$$
J_{\mathrm{ret}}(\theta)=
R(\theta)J_{\mathrm{ret}}R(-\theta)
$$

$$
R(\theta)=
\begin{pmatrix}
\cos\theta&-\sin\theta\\
\sin\theta&\cos\theta
\end{pmatrix}
$$

**In plain language:** A waveplate preserves the amplitudes along its principal axes while changing their relative phase. Rotating the plate changes which components of the input polarization experience the delay.

### 7.6. Quarter-wave and half-wave plates

**Minimum-order retardances and thicknesses, with $\Delta n=n_{\mathrm{slow}}-n_{\mathrm{fast}}>0$:**

$$
\delta_{\mathrm{QWP}}=\frac\pi2,
\qquad d_{\mathrm{QWP}}=\frac{\lambda_0}{4\Delta n}
$$

$$
\delta_{\mathrm{HWP}}=\pi,
\qquad d_{\mathrm{HWP}}=\frac{\lambda_0}{2\Delta n}
$$

**In plain language:** A quarter-wave plate can convert appropriately oriented linear polarization into circular polarization, or the reverse. A half-wave plate changes the orientation of linear polarization according to the angle between the input polarization and its axes.

### 7.7. Stokes parameters

**For transverse field components $E_x,E_y$ with statistical averaging as necessary, using the convention $S_3=2\mathrm{Im}\langle\overline E_xE_y\rangle$:**

$$
S_0=\langle|E_x|^2+|E_y|^2\rangle
$$

$$
S_1=\langle|E_x|^2-|E_y|^2\rangle
$$

$$
S_2=2\mathrm{Re}\langle\overline E_xE_y\rangle
$$

$$
S_3=2\mathrm{Im}\langle\overline E_xE_y\rangle
$$

**In plain language:** Stokes parameters describe the total intensity and the relative strengths of linear and circular polarization components. Unlike a single Jones vector, they can characterize partially polarized light.

### 7.8. Degree of polarization

$$
p_{\mathrm{pol}}=
\frac{\sqrt{S_1^2+S_2^2+S_3^2}}{S_0}
$$

**In plain language:** The degree of polarization describes the fraction of light represented by a fully polarized component. It ranges from zero for unpolarized light to one for fully polarized light, provided the total intensity is nonzero.

### 7.9. Mueller matrix

$$
\begin{pmatrix}S_0'\\S_1'\\S_2'\\S_3'\end{pmatrix}
=
M_{\mathrm{Mueller}}
\begin{pmatrix}S_0\\S_1\\S_2\\S_3\end{pmatrix}
$$

**In plain language:** A Mueller matrix describes how an optical element or system changes the Stokes parameters. It can model effects such as polarization-dependent attenuation and depolarization, which cannot all be captured by a single deterministic Jones matrix.

### 7.10. Faraday rotation

**For a magneto-optic material in the linear regime:**

$$
\theta_F=V_{\mathrm{Verdet}}\int B_\parallel\,dl
$$

**In plain language:** A magnetic field along the propagation path can rotate the plane of linear polarization. The Verdet constant depends on the material and wavelength. Faraday rotation is nonreciprocal, so its effect under reversal differs from that of reciprocal optical activity.

### 7.11. Optical activity

**In a transparent chiral medium at a specified wavelength, using the appropriate signed convention:**

$$
\theta_{\mathrm{rot}}=
\frac{\pi L}{\lambda_0}(n_R-n_L)
$$

**In plain language:** Left- and right-circular polarization components can acquire different phases in a chiral medium, causing linear polarization to rotate. The magnitude depends on propagation distance and circular birefringence.

## 8. Gaussian beams and laser beam propagation

### 8.1. Gaussian irradiance profile

**For a cylindrically symmetric fundamental Gaussian beam of total power $P$:**

$$
I(r,z)=\frac{2P}{\pi w^2(z)}
e^{-2r^2/w^2(z)}
$$

**In plain language:** The irradiance of an ideal Gaussian beam is greatest at its center and decreases exponentially with the square of transverse distance. The beam radius $w$ is defined where irradiance falls to $e^{-2}$ of its on-axis value.

### 8.2. Rayleigh range and beam radius

**In a uniform transparent medium with wavelength $\lambda$:**

$$
z_R=\frac{\pi w_0^2}{\lambda}
$$

$$
w(z)=w_0\sqrt{1+\left(\frac z{z_R}\right)^2}
$$

**In plain language:** The waist is the narrowest part of the Gaussian beam. At one Rayleigh range from the waist, the beam radius has increased by a factor of the square root of two. A tightly focused beam has a shorter Rayleigh range.

### 8.3. Gaussian divergence and beam quality

**For an ideal fundamental Gaussian beam in the paraxial far field:**

$$
\theta_{\mathrm{div}}=\frac{\lambda}{\pi w_0}
$$

**Using consistent second-moment beam widths and angular spreads for a real beam:**

$$
w_0\theta_{\mathrm{div}}=M^2\frac{\lambda}{\pi}
$$

**In plain language:** A smaller beam waist necessarily produces a larger angular spread. The beam quality factor $M^2$ measures how much the beam's waist–divergence product exceeds that of an ideal diffraction-limited Gaussian beam.

### 8.4. Wavefront curvature and Gouy phase

$$
R_w(z)=z\left[1+\left(\frac{z_R}{z}\right)^2\right]
$$

$$
\psi_G(z)=\arctan\left(\frac z{z_R}\right)
$$

**In plain language:** Gaussian beam wavefronts are curved away from the waist and become locally planar at the waist. The Gouy phase is an extra phase shift acquired as a focused beam passes through its waist.

### 8.5. Gaussian beam field

**With waist at $z=0$, a positive longitudinal carrier phase and the adopted time convention:**

$$
U(r,z)=U_0\frac{w_0}{w(z)}
\exp\left[-\frac{r^2}{w^2(z)}\right]
e^{i[kz+kr^2/(2R_w(z))-\psi_G(z)]}
$$

**In plain language:** A Gaussian beam evolves through changes in amplitude, transverse width, wavefront curvature and an additional focusing-related phase. This expression describes an ideal paraxial fundamental mode.

### 8.6. Complex Gaussian beam parameter

$$
q=z+iz_R
$$

$$
\frac1q=\frac1{R_w}-i\frac{\lambda}{\pi w^2}
$$

**For an ABCD system between planes in the same medium, using consistent ray conventions:**

$$
q_2=\frac{Aq_1+B}{Cq_1+D}
$$

**In plain language:** The complex beam parameter combines the beam radius and curvature into one mathematical quantity. It transforms through ideal first-order optical systems according to a fractional-linear rule, simplifying Gaussian beam design. With other field-sign conventions, the definition can involve complex conjugation.

### 8.7. Focusing a collimated Gaussian beam

**For an ideal lens in the same medium, with a large, approximately collimated input beam of radius $w_{\mathrm{in}}$ and negligible clipping and aberrations:**

$$
w_{\mathrm{focus}}\simeq\frac{\lambda f}{\pi w_{\mathrm{in}}}
$$

**In plain language:** A wider beam incident on a lens, a shorter focal length or a shorter wavelength allows an ideal Gaussian beam to focus to a smaller waist. Finite apertures, aberrations and imperfect beam quality can limit the attainable spot size.

## 9. Optical coherence and statistical optics

### 9.1. Mutual coherence function

$$
\Gamma^{(1)}(\mathbf r_1,\mathbf r_2,\tau)=
\left\langle
\overline U(\mathbf r_1,t)
U(\mathbf r_2,t+\tau)
\right\rangle
$$

$$
g^{(1)}=
\frac{\Gamma^{(1)}(\mathbf r_1,\mathbf r_2,\tau)}
{\sqrt{\Gamma^{(1)}(\mathbf r_1,\mathbf r_1,0)
\Gamma^{(1)}(\mathbf r_2,\mathbf r_2,0)}}
$$

**In plain language:** Coherence measures how strongly optical fields at different positions or times are correlated. High coherence allows stable interference fringes; low coherence causes interference to wash out when averaged.

### 9.2. Fringe visibility

$$
\mathcal V=
\frac{I_{\max}-I_{\min}}{I_{\max}+I_{\min}}
$$

**For two equally polarized partially coherent beams:**

$$
\mathcal V=
\frac{2\sqrt{I_1I_2}}{I_1+I_2}|g^{(1)}|
$$

**In plain language:** Fringe visibility measures the contrast of an interference pattern. For balanced beams it directly measures the magnitude of the first-order degree of coherence.

### 9.3. Wiener–Khinchin theorem for temporal coherence

**For a stationary complex optical field and its power spectral density $S_\nu$:**

$$
g^{(1)}(\tau)=
\frac{\displaystyle\int S_\nu(\nu)e^{-i2\pi\nu\tau}\,d\nu}
{\displaystyle\int S_\nu(\nu)\,d\nu}
$$

**In plain language:** The temporal coherence function is the normalized Fourier transform of the optical spectrum under the adopted convention. Narrowband light maintains phase correlations over longer time delays than broadband light.

### 9.4. Coherence time and coherence length

**Order-of-magnitude scaling for spectral bandwidth $\Delta\nu$:**

$$
\tau_c\sim\frac1{\Delta\nu}
$$

$$
\ell_{c,0}\sim c\tau_c\sim\frac{\lambda_0^2}{\Delta\lambda_0}
$$

**In plain language:** Coherence time describes how long a light field retains phase correlation. Coherence length describes the corresponding optical path difference in vacuum. Exact numerical factors depend on the spectral line shape and the definition of coherence time or length; in a dispersive medium the physical propagation distance also depends on group velocity.

### 9.5. Transform-limited pulse time–bandwidth product

**For an unchirped Gaussian pulse, with temporal intensity and spectral intensity full widths at half maximum:**

$$
\Delta t\,\Delta\nu=\frac{2\ln2}{\pi}\simeq0.441
$$

**In plain language:** A short optical pulse requires a broad frequency spectrum. The transform-limited Gaussian has the smallest time–bandwidth product for that spectral shape with flat spectral phase; additional spectral phase modulation generally broadens the pulse.

### 9.6. van Cittert–Zernike theorem

**For a distant spatially incoherent quasi-monochromatic source in the small-field approximation, with angular brightness distribution $I(\boldsymbol\theta)$ and projected baseline $\mathbf b$:**

$$
V(\mathbf b)=
\frac{\int I(\boldsymbol\theta)
e^{-i2\pi\mathbf b\cdot\boldsymbol\theta/\lambda_0}
\,d^2\theta}
{\int I(\boldsymbol\theta)\,d^2\theta}
$$

**In plain language:** The complex visibility measured by a spatial interferometer is the normalized Fourier transform of the source's angular brightness distribution. Measuring visibilities across many baselines makes it possible to reconstruct features smaller than the diffraction limit of an individual telescope.

## 10. Optical materials, dispersion, absorption and scattering

### 10.1. Electric susceptibility and permittivity

**For a linear isotropic medium in the frequency domain:**

$$
\mathbf P(\omega)=
\varepsilon_0\chi_e(\omega)\mathbf E(\omega)
$$

$$
\varepsilon_r(\omega)=1+\chi_e(\omega)
$$

**In plain language:** Light polarizes a material by displacing or reorienting charges. The frequency-dependent susceptibility determines how strongly the material responds, and its permittivity determines important propagation properties.

### 10.2. Complex refractive index

**Using the time convention $e^{-i\omega t}$ and a passive isotropic nonmagnetic medium:**

$$
\widetilde n=n+i\kappa_n
$$

$$
\widetilde n^2=\varepsilon_r
$$

**In plain language:** The real part of refractive index determines optical phase accumulation, and the imaginary part determines attenuation. A positive extinction coefficient produces decay for waves traveling in the positive propagation direction.

### 10.3. Beer–Lambert law

$$
I(z)=I_0e^{-\alpha_{\mathrm{abs}}z}
$$

$$
\alpha_{\mathrm{abs}}=
\frac{4\pi\kappa_n}{\lambda_0}
$$

**In plain language:** Light intensity decreases exponentially as it propagates through a homogeneous absorbing material. The absorption coefficient is determined by the imaginary part of its refractive index in this plane-wave model.

### 10.4. Absorbance and concentration

**For dilute solutions or other systems in the linear concentration regime:**

$$
A_{10}=-\log_{10}\left(\frac I{I_0}\right)
$$

$$
A_{10}=\varepsilon_{\mathrm{mol}}C_{\mathrm{mol}}L
$$

**In plain language:** Spectroscopic absorbance is proportional to optical path length and the concentration of an absorbing species when the Beer–Lambert assumptions hold. The molar absorptivity depends on wavelength and must use units consistent with concentration and length.

### 10.5. Lorentz oscillator model

**For independent bound electrons of number density $N_b$, resonance frequency $\omega_0$ and damping rate $\gamma_L$:**

$$
\chi_e(\omega)=
\frac{N_be^2}{\varepsilon_0m_e}
\frac1{\omega_0^2-\omega^2-i\gamma_L\omega}
$$

**In plain language:** Bound electrons respond to oscillating electric fields approximately like driven damped oscillators. Their resonances create both absorption and variations of refractive index with optical frequency.

### 10.6. Optical Drude model

**For free carriers of effective mass $m_c$ and scattering rate $\gamma_D$:**

$$
\omega_p^2=\frac{n_ce^2}{\varepsilon_0m_c}
$$

$$
\varepsilon_r(\omega)=
\varepsilon_\infty-\frac{\omega_p^2}
{\omega(\omega+i\gamma_D)}
$$

**In plain language:** Free electrons move in response to an optical electric field and can oscillate collectively. This model helps explain the reflection, absorption and frequency-dependent optical properties of metals and conducting materials.

### 10.7. Sellmeier dispersion equation

**For a transparent medium away from strong absorption resonances:**

$$
n^2(\lambda_0)=1+
\sum_j\frac{B_j\lambda_0^2}{\lambda_0^2-C_j}
$$

**In plain language:** The Sellmeier equation uses fitted resonance-like terms to describe how a material's refractive index varies across a transparent wavelength range. Coefficients and wavelength units are material specific.

### 10.8. Kramers–Kronig relations

**For a causal linear susceptibility with suitable high-frequency decay:**

$$
\mathrm{Re}\chi(\omega)=
\frac2\pi\,\mathcal P
\int_0^\infty
\frac{\omega'\,\mathrm{Im}\chi(\omega')}
{\omega'^2-\omega^2}\,d\omega'
$$

**In plain language:** The real and imaginary parts of a causal optical response are not independent. Frequency-dependent absorption is linked to frequency-dependent phase response. The integral is evaluated as a Cauchy principal value; an appropriate constant or subtraction is required if the susceptibility does not decay as assumed.

### 10.9. Phase and group velocity

**In a homogeneous transparent dispersive medium:**

$$
k(\omega)=\frac{n(\omega)\omega}{c}
$$

$$
v_p=\frac{\omega}{k}=\frac cn
$$

$$
v_g=\left(\frac{dk}{d\omega}\right)^{-1}
=\frac{c}{n_g}
$$

$$
n_g=n+\omega\frac{dn}{d\omega}
=n-\lambda_0\frac{dn}{d\lambda_0}
$$

**In plain language:** Phase velocity describes the motion of the wave's phase, while group velocity describes the motion of a narrowband pulse envelope under suitable dispersion and absorption conditions. In a dispersive medium, they generally differ. An unusual group velocity does not in itself permit information to travel faster than light in vacuum.

### 10.10. Group-velocity dispersion

$$
\beta_2=\frac{d^2k}{d\omega^2}
$$

$$
\beta_1=\left(\frac{dk}{d\omega}\right)_{\omega_0}=\frac1{v_g(\omega_0)}
$$

**The usual second-order expansion about the carrier frequency is:**

$$
k(\omega)\simeq
k(\omega_0)+\beta_1(\omega-\omega_0)
+\frac12\beta_2(\omega-\omega_0)^2
$$

**In plain language:** Group-velocity dispersion describes how the propagation delay varies across the frequencies of a pulse. Different spectral components arrive at different times, producing pulse broadening or, with suitable input chirp, pulse compression.

### 10.11. Pulse broadening by second-order dispersion

**For an initially unchirped Gaussian field envelope proportional to $e^{-T^2/(2T_0^2)}$, in a lossless medium with constant $\beta_2$ and negligible higher-order dispersion:**

$$
T(L)=T_0\sqrt{1+
\left(\frac{\beta_2L}{T_0^2}\right)^2}
$$

**In plain language:** A transform-limited Gaussian pulse broadens as it propagates through a medium with group-velocity dispersion. Shorter initial pulses are more sensitive to a given accumulated dispersion.

### 10.12. Rayleigh scattering cross section

**For a nonabsorbing or weakly absorbing small spherical particle of radius $a_p$, with relative refractive index $m_{\mathrm{rel}}$ in a nonabsorbing surrounding medium, under the small-particle approximation:**

$$
\sigma_{\mathrm{sca}}=
\frac{8\pi}{3}k^4a_p^6
\left|
\frac{m_{\mathrm{rel}}^2-1}{m_{\mathrm{rel}}^2+2}
\right|^2
$$

**In plain language:** Particles much smaller than the wavelength scatter light very efficiently at shorter wavelengths. In the ideal Rayleigh regime with negligible dispersion, scattering scales with the inverse fourth power of wavelength.

### 10.13. Mie size parameter and extinction

$$
x=\frac{2\pi a_p}{\lambda}
$$

$$
\sigma_{\mathrm{ext}}=
\sigma_{\mathrm{sca}}+\sigma_{\mathrm{abs}}
$$

$$
Q_{\mathrm{ext}}=
\frac{\sigma_{\mathrm{ext}}}{\pi a_p^2}
$$

**In plain language:** When particle size becomes comparable to wavelength, simple Rayleigh scaling is insufficient and electromagnetic scattering by a sphere is described by Mie theory. Extinction combines scattered and absorbed optical power, expressed relative to the particle's geometrical cross section.

## 11. Radiometry, photometry, detectors and optical instruments

### 11.1. Radiant flux and photon rate

$$
P=\frac{dE_{\mathrm{rad}}}{dt}
$$

**For monochromatic light:**

$$
\dot N_\gamma=\frac{P}{h\nu}
$$

**In plain language:** Radiant power measures optical energy per unit time. Dividing by the energy of one photon gives the mean rate at which photons carry that power.

### 11.2. Irradiance and radiant intensity

$$
E_e=\frac{dP}{dA}
$$

$$
I_e=\frac{dP}{d\Omega}
$$

**In plain language:** Irradiance measures power incident per unit area, while radiant intensity measures emitted power per unit solid angle. They describe different geometrical aspects of radiation and have different units.

### 11.3. Inverse-square law and cosine projection

**For a point emitter with directional radiant intensity $I_e$ and a small planar receiver at distance $r$ making angle $\theta$ with the incoming ray:**

$$
E_e=\frac{I_e\cos\theta}{r^2}
$$

**For an isotropic point source and normal incidence:**

$$
E_e=\frac P{4\pi r^2}
$$

**In plain language:** Light spreads out with distance, reducing the power received per unit area. Tilting the receiver reduces its projected area and therefore the incident irradiance.

### 11.4. Radiance and Lambertian emission

$$
L_e=\frac{d^2P}{dA\cos\theta\,d\Omega}
$$

**For a Lambertian emitter into a hemisphere:**

$$
M_e=\pi L_e
$$

**In plain language:** Radiance describes optical power emitted per projected source area and per solid angle. An ideal Lambertian surface has direction-independent radiance, while its emitted power per unit solid angle changes with the cosine of viewing angle.

### 11.5. Étendue and radiance conservation

**Differential optical étendue:**

$$
d\mathcal G=n^2\cos\theta\,dA\,d\Omega
$$

**For an ideal lossless geometrical optical system:**

$$
\mathcal G=\mathrm{constant}
$$

$$
\frac{L_e}{n^2}=\mathrm{constant}
$$

**In plain language:** Passive ideal optics can trade beam area against angular spread but cannot reduce occupied optical phase-space volume or arbitrarily increase source brightness. Losses, clipping, scattering and active amplification change the applicable energy or phase-space bookkeeping.

### 11.6. Photometric luminous flux

**For photopic vision using the standard luminous efficiency function $V(\lambda_0)$:**

$$
\Phi_v=K_m\int V(\lambda_0)
\frac{dP}{d\lambda_0}\,d\lambda_0
$$

$$
K_m\simeq683\,\mathrm{lm\,W^{-1}}
$$

**In plain language:** Photometry weights radiated optical power according to the average human daylight visual response. Equal optical power at different wavelengths does not necessarily produce equal perceived luminous flux.

### 11.7. Optical detector responsivity and quantum efficiency

**For a detector with external quantum efficiency $\eta_q$ and no internal gain, illuminated by monochromatic power $P$:**

$$
I_{\mathrm{photo}}=
\eta_qe\frac{P}{h\nu}
$$

$$
\mathcal R_{\mathrm{det}}=
\frac{I_{\mathrm{photo}}}{P}
=\frac{\eta_qe\lambda_0}{hc}
$$

**In plain language:** A photodetector converts incident photons into measurable electrical charge. Quantum efficiency measures how many detected charge carriers are produced per incident photon, while responsivity measures current per unit optical power.

### 11.8. Shot noise and detector signal-to-noise ratio

**For ideal independent Poisson detection events, with mean detected signal count $N_s$:**

$$
\sigma_{\mathrm{shot}}=\sqrt{N_s}
$$

$$
\mathrm{SNR}_{\mathrm{shot}}=\sqrt{N_s}
$$

**Representative CCD or CMOS signal-to-noise model for one measurement aperture:**

$$
\mathrm{SNR}=
\frac{N_s}
{\sqrt{N_s+N_b+n_{\mathrm{pix}}
(N_d+\sigma_{\mathrm{read}}^2)}}
$$

**In plain language:** Discrete photon detection introduces unavoidable counting fluctuations. Background photons, dark current and detector read noise further reduce signal-to-noise. Here $N_b$ is total background count in the aperture, $N_d$ is mean dark count per pixel, and $\sigma_{\mathrm{read}}$ is read noise in electrons per pixel; the expression assumes independent noise terms.

### 11.9. Telescope collecting area and angular magnification

**For an unobstructed circular aperture:**

$$
A_{\mathrm{tel}}=\frac{\pi D_{\mathrm{tel}}^2}{4}
$$

**For an ideal afocal Keplerian telescope:**

$$
m_\theta=-\frac{f_{\mathrm{obj}}}{f_{\mathrm{eye}}}
$$

**In plain language:** A larger telescope aperture collects more light and can achieve finer diffraction-limited angular resolution. Its angular magnification depends on the ratio of objective and eyepiece focal lengths and has a negative sign for the inverted image of a Keplerian telescope.

### 11.10. Focal ratio and Airy disk at the focal plane

**For an ideal circular aperture and small numerical aperture in air:**

$$
N_f=\frac f{D_{\mathrm{ap}}}
$$

$$
r_{\mathrm{Airy}}\simeq1.22\lambda_0N_f
$$

**In plain language:** The focal ratio describes how fast a converging optical system is. A smaller focal ratio creates a smaller diffraction-limited Airy first-zero radius in the focal plane for the same wavelength.

### 11.11. Astronomical image plate scale

**For small angles in a focal plane:**

$$
y\simeq f\theta
$$

$$
\frac{d\theta}{dy}\simeq\frac1f
$$

$$
s_{\mathrm{pix}}\simeq
206265\,\frac{p_{\mathrm{pix}}}{f}
\quad\mathrm{arcsec/pixel}
$$

**In plain language:** A telescope maps a small angular separation on the sky into a physical separation at its focal plane. Pixel size and focal length determine how much of the sky one pixel samples; both lengths must be expressed in the same units.

### 11.12. Microscope angular magnification

**For a conventional finite-tube-length compound microscope, with objective and eyepiece operated in the usual small-angle approximations and relaxed viewing:**

$$
|m_{\mathrm{mic}}|\simeq
\frac{L_{\mathrm{tube}}}{f_{\mathrm{obj}}}
\frac{D_{\mathrm{near}}}{f_{\mathrm{eye}}}
$$

**In plain language:** A microscope magnifies an image in two stages through its objective and eyepiece. The total nominal magnification does not by itself determine spatial resolution, which is limited by the objective's numerical aperture, wavelength and imaging method. Infinity-corrected systems use a different focal-length relationship.

### 11.13. Atmospheric seeing and Fried parameter

**For Kolmogorov turbulence and a plane wave passing through the atmosphere at zenith:**

$$
r_0=
\left[
0.423 k_0^2
\int C_n^2(h)\,dh
\right]^{-3/5}
$$

$$
\theta_{\mathrm{seeing}}\simeq
0.98\frac{\lambda_0}{r_0}
$$

**In plain language:** Atmospheric turbulence introduces random wavefront distortions and blurs astronomical images. The Fried parameter measures the characteristic transverse scale of atmospheric phase coherence. Without correction, a telescope much larger than this scale can be limited by atmospheric seeing rather than aperture diffraction.

### 11.14. Astronomical interferometer angular scale

$$
\theta_{\mathrm{fringe}}\simeq\frac{\lambda_0}{B_{\mathrm{proj}}}
$$

**In plain language:** An interferometer with projected baseline $B_{\mathrm{proj}}$ resolves angular structure at scales of order wavelength divided by baseline. The detailed synthesized beam, practical resolution and reconstructed image depend on the baseline coverage, calibration and adopted criterion.

### 11.15. Spectral Doppler shift

**For nonrelativistic radial recession speed $v_r$, taken positive away from the observer:**

$$
\frac{\Delta\lambda_0}{\lambda_0}
\simeq\frac{v_r}{c}
$$

**Exact special-relativistic longitudinal Doppler relation for recession:**

$$
\frac{\lambda_{\mathrm{obs}}}{\lambda_{\mathrm{em}}}
=\sqrt{\frac{1+\beta}{1-\beta}},
\qquad \beta=\frac{v_r}{c}
$$

**In plain language:** Motion away from an observer shifts spectral lines to longer wavelengths, while motion toward the observer shifts them to shorter wavelengths. Spectroscopy uses these shifts to infer radial motion. Cosmological and gravitational frequency shifts require additional interpretation.

## 12. Optical waveguides and fibers

### 12.1. Waveguide mode propagation

$$
U_m(x,y,z)=u_m(x,y)e^{i\beta_mz}
$$

$$
n_{\mathrm{eff},m}=\frac{\beta_m}{k_0}
$$

**In plain language:** An optical waveguide supports allowed field profiles called modes. Each mode propagates with its own longitudinal wave number and effective refractive index.

### 12.2. Step-index guided-mode condition

**For an ideal transparent step-index dielectric fiber with higher-index core $n_1$ and lower-index cladding $n_2$:**

$$
n_2k_0\lt\beta_m\lt n_1k_0
$$

**In plain language:** A guided mode has an effective index between the cladding and core indices. It propagates along the core while its field decays away into the cladding. The inequality describes bound guided modes in the stated isotropic step-index model.

### 12.3. Fiber numerical aperture and acceptance angle

**For a simple meridional ray entering a step-index fiber from a surrounding medium of index $n_0$:**

$$
\mathrm{NA}_{\mathrm{fiber}}=\sqrt{n_1^2-n_2^2}
$$

$$
n_0\sin\theta_{\max}=\mathrm{NA}_{\mathrm{fiber}}
$$

**In plain language:** A fiber can accept light within a characteristic cone of directions. A larger core–cladding refractive-index difference generally permits a larger acceptance angle, within the physical range of angles.

### 12.4. Normalized fiber frequency (V-number)

**For a circular step-index fiber of core radius $a_f$:**

$$
V_f=k_0a_f\sqrt{n_1^2-n_2^2}
=\frac{2\pi a_f}{\lambda_0}\mathrm{NA}_{\mathrm{fiber}}
$$

**Weakly guiding step-index single-mode condition:**

$$
V_f\lt2.405
$$

**In plain language:** The normalized frequency determines which waveguide modes can be supported. A sufficiently small core, lower index contrast or longer wavelength favors single-spatial-mode propagation. The value 2.405 is the approximate cutoff of the next mode group in the conventional weak-guidance model.

### 12.5. Approximate number of guided fiber modes

**For a weakly guiding multimode step-index fiber with large $V_f$, counting polarization degeneracy:**

$$
N_{\mathrm{modes}}\simeq\frac{V_f^2}{2}
$$

**In plain language:** A larger normalized frequency supports more guided optical modes. Different modes can have different propagation delays and interfere, producing modal dispersion and complex output patterns.

### 12.6. Fiber attenuation

$$
P(z)=P_0e^{-\alpha_fz}
$$

$$
A_{\mathrm{dB}}=10\log_{10}
\left(\frac{P_0}{P(z)}\right)
=\frac{10}{\ln10}\alpha_fz
$$

**In plain language:** Fiber power generally decreases with propagation distance because of material absorption, scattering, bending and other losses. Telecommunications commonly express attenuation logarithmically in decibels per unit length.

### 12.7. Fiber chromatic dispersion parameter

**For a guided mode, with $\beta_2=d^2\beta/d\omega^2$:**

$$
D_\lambda=\frac{d}{d\lambda_0}
\left(\frac{d\beta}{d\omega}\right)
=-\frac{2\pi c}{\lambda_0^2}\beta_2
$$

$$
\Delta\tau\simeq |D_\lambda|L\Delta\lambda_0
$$

**In plain language:** Different optical wavelengths travel with different group delays through a dispersive fiber. Over a long link this can broaden an optical pulse and limit communication bandwidth. The delay-spread estimate assumes a narrow enough wavelength interval that the dispersion parameter is approximately constant.

### 12.8. Effective mode area

**For a scalar guided-mode transverse field profile $u(x,y)$:**

$$
A_{\mathrm{eff}}=
\frac{
\left(\iint|u|^2\,dx\,dy\right)^2
}{
\iint|u|^4\,dx\,dy
}
$$

**In plain language:** The effective mode area measures how tightly light is concentrated in a fiber or waveguide. A smaller effective area increases nonlinear interactions for a given guided power.

## 13. Laser physics and optical resonators

### 13.1. Photon energy and transition resonance

$$
E_\gamma=h\nu=\hbar\omega
$$

$$
E_2-E_1=h\nu_{21}
$$

**In plain language:** Atoms and other quantum systems absorb or emit photons when they undergo transitions between energy levels. A laser operates by amplifying light near an allowed transition frequency or gain band.

### 13.2. Einstein coefficients for radiative transitions

**Using spectral radiation energy density $u_\nu$ per unit frequency and line-shape-averaged resonant coupling:**

$$
R_{\mathrm{abs}}=B_{12}u_\nu N_1
$$

$$
R_{\mathrm{stim}}=B_{21}u_\nu N_2
$$

$$
R_{\mathrm{sp}}=A_{21}N_2
$$

$$
g_1B_{12}=g_2B_{21}
$$

$$
\frac{A_{21}}{B_{21}}=\frac{8\pi h\nu_{21}^3}{c^3}
$$

**In plain language:** Light can be absorbed, induce emission from an excited system, or be emitted spontaneously. Einstein coefficients describe these processes. Their relations follow from quantum transition symmetry and thermal equilibrium with a Planck radiation field, using the specified spectral energy density convention.

### 13.3. Optical gain and population inversion

**For a simple homogeneous two-level transition with populations per unit volume $N_1,N_2$:**

$$
g_{\mathrm{opt}}(\nu)=
\sigma_{\mathrm{em}}(\nu)N_2-\sigma_{\mathrm{abs}}(\nu)N_1
$$

**For equal emission and absorption cross sections:**

$$
g_{\mathrm{opt}}=\sigma(\nu)(N_2-N_1)
$$

**In plain language:** Optical amplification occurs when stimulated emission exceeds absorption. A laser requires sufficient inversion or another mechanism producing positive net gain. In the equal-cross-section model, this requires a greater population of the upper level than the lower level.

### 13.4. Gain and loss during propagation

**For small-signal propagation without gain saturation:**

$$
\frac{dI}{dz}=(g_{\mathrm{opt}}-\alpha_{\mathrm{loss}})I
$$

$$
I(L)=I(0)e^{(g_{\mathrm{opt}}-\alpha_{\mathrm{loss}})L}
$$

**In plain language:** Optical intensity grows exponentially if gain exceeds loss, and decays if loss exceeds gain. At sufficiently high intensity, real optical gain can saturate as the inversion is depleted.

### 13.5. Laser threshold condition

**For a linear cavity of gain-medium length $L_g$, total one-way distributed logarithmic power loss $\alpha_{\mathrm{loss}}L_c$, and mirror power reflectances $\mathcal R_1,\mathcal R_2$:**

$$
\mathcal R_1\mathcal R_2
e^{2g_{\mathrm{th}}L_g-2\alpha_{\mathrm{loss}}L_c}=1
$$

$$
g_{\mathrm{th}}=
\frac{\alpha_{\mathrm{loss}}L_c}{L_g}
+\frac1{2L_g}\ln\left(\frac1{\mathcal R_1\mathcal R_2}\right)
$$

**In plain language:** Laser oscillation becomes possible when round-trip optical amplification balances round-trip losses, including imperfect mirror reflection. The formula assumes the selected mode fully overlaps the gain medium; partial overlap changes the effective modal gain.

### 13.6. Longitudinal cavity resonances

**For a uniform plane-parallel cavity, neglecting mirror reflection-phase shifts:**

$$
2n(\nu_m)L_c=m\lambda_{0,m}
$$

**For negligible material dispersion:**

$$
\nu_m=\frac{mc}{2nL_c}
$$

**In plain language:** A resonator favors frequencies whose round-trip optical phase is an integer multiple of a full cycle. These longitudinal cavity modes are the frequencies at which repeated waves reinforce coherently.

### 13.7. Cavity quality factor and photon lifetime

**For a narrow isolated resonance with energy decay $U(t)=U_0e^{-t/\tau_{\mathrm{ph}}}$:**

$$
Q_c=\frac{\nu_0}{\Delta\nu_{\mathrm{FWHM}}}
=\omega_0\tau_{\mathrm{ph}}
$$

**In plain language:** The quality factor measures how narrow a resonance is relative to its center frequency, and the photon or energy lifetime measures how long the cavity retains stored light. High-quality resonators store energy for many optical cycles.

### 13.8. Stability of a two-mirror optical resonator

**For mirror radii $R_1,R_2$ defined positive for inward-facing concave mirrors and separation $L_c$:**

$$
g_i=1-\frac{L_c}{R_i}
$$

**Interior stability range:**

$$
0\lt g_1g_2\lt1
$$

**In plain language:** A geometrically stable resonator can repeatedly confine a paraxial beam rather than allowing it to spread without bound. At the conventional boundaries of the stability diagram, limiting or degenerate cases require separate analysis; an exactly confocal ideal cavity is an important degenerate case.

### 13.9. Simplified laser rate equations

**For an effective four-level laser with negligible lower-level occupation, excited-state population density $N$ and intracavity photon number density $S$:**

$$
\frac{dN}{dt}
=R_p-\frac N{\tau_u}-v_g\sigma_gNS
$$

$$
\frac{dS}{dt}
=\Gamma_gv_g\sigma_gNS-\frac S{\tau_{\mathrm{ph}}}
+\Gamma_g\beta_{\mathrm{sp}}\frac N{\tau_u}
$$

**In plain language:** Pumping creates excited emitters, spontaneous decay removes excitation, and stimulated emission converts excitation into photons. Cavity losses remove photons. The gain-overlap factor, spontaneous-emission fraction and lifetime conventions must use a consistent active-volume and mode-volume normalization; these equations assume the photon density is defined as representative within the active region.

### 13.10. Gain saturation

**One common steady-state homogeneous small-detuning model for a saturable gain transition:**

$$
g(I)=\frac{g_0}{1+I/I_{\mathrm{sat}}}
$$

**In plain language:** Increasing optical intensity depletes the population inversion, reducing gain. Saturation prevents unbounded exponential growth and helps determine the operating power of a laser. Detailed saturation laws depend on pumping, relaxation, linewidth and material system.

### 13.11. Mode locking and pulse repetition rate

$$
\Delta\nu_{\mathrm{FSR}}\simeq\frac1{T_{\mathrm{rt}}}
$$

$$
f_{\mathrm{rep}}\simeq\frac1{T_{\mathrm{rt}}}
$$

**For a fundamental ideal frequency comb:**

$$
\nu_m=f_{\mathrm{CEO}}+mf_{\mathrm{rep}}
$$

**In plain language:** Locking the phases of many longitudinal resonator modes produces a train of short optical pulses, typically one pulse per round trip in fundamental mode locking. In frequency space the output is a regularly spaced comb, with a possible carrier-envelope offset frequency.

## 14. Nonlinear optics

Nonlinear optics describes the interaction of optical fields with matter when the material response is no longer proportional to electric field alone.

### 14.1. Nonlinear polarization expansion

**In a scalar notation for a chosen field polarization and a local instantaneous response:**

$$
P_{\mathrm{mat}}=\varepsilon_0
\left(\chi^{(1)}E+\chi^{(2)}E^2
+\chi^{(3)}E^3+\cdots\right)
$$

**In tensor form, for the second- and third-order terms:**

$$
P_i^{(2)}=\varepsilon_0\sum_{j,k}
\chi_{ijk}^{(2)}E_jE_k
$$

$$
P_i^{(3)}=\varepsilon_0\sum_{j,k,l}
\chi_{ijkl}^{(3)}E_jE_kE_l
$$

**In plain language:** At large field amplitudes, the induced polarization contains higher powers of the electric field. These terms mix optical frequencies, change refractive index with intensity and enable new optical effects. In dispersive materials the susceptibilities depend on the participating frequencies and time convolutions replace the instantaneous model.

### 14.2. Second-harmonic generation

$$
\omega_2=2\omega_1
$$

$$
\lambda_{0,2}=\frac{\lambda_{0,1}}2
$$

**In plain language:** A second-order nonlinear medium can convert two photons at one optical frequency into a photon at twice that frequency. For bulk electric-dipole processes, the second-order susceptibility vanishes in centrosymmetric media.

### 14.3. Sum- and difference-frequency generation

$$
\omega_3=\omega_1+\omega_2
$$

$$
\omega_d=|\omega_1-\omega_2|
$$

**In plain language:** Nonlinear interactions can generate light at the sum or difference of two input frequencies. These relations reflect conservation of energy in ideal frequency-mixing processes.

### 14.4. Phase matching and coherence length

**For collinear second-harmonic generation:**

$$
\Delta k=k(2\omega)-2k(\omega)
$$

$$
\Delta k=0
\qquad\text{(perfect phase matching)}
$$

$$
L_{\mathrm{coh}}=\frac{\pi}{|\Delta k|}
$$

**In plain language:** Light produced at different positions in a nonlinear material must maintain the proper relative phase to build up coherently. If the generated and driving wave vectors are mismatched, contributions eventually interfere destructively. Perfect phase matching allows efficient growth over longer lengths.

### 14.5. Second-harmonic conversion scaling

**For plane waves, fixed polarization, weak conversion, negligible loss and an undepleted fundamental:**

$$
I_{2\omega}\propto
d_{\mathrm{eff}}^2I_\omega^2L^2
\left[\frac{\sin(\Delta k L/2)}{\Delta k L/2}\right]^2
$$

**In plain language:** Second-harmonic intensity initially grows with the square of fundamental intensity and interaction length when phase matching is good. Phase mismatch suppresses conversion. Pump depletion, focusing, absorption and temporal walk-off require more complete models.

### 14.6. Quasi-phase matching

**For a longitudinally modulated second-order nonlinearity of period $\Lambda_{\mathrm{QPM}}$:**

$$
\Delta k_{\mathrm{eff}}=
k(2\omega)-2k(\omega)
-\frac{2\pi m}{\Lambda_{\mathrm{QPM}}}
$$

$$
\Delta k_{\mathrm{eff}}\simeq0
$$

**In plain language:** Periodically reversing or modulating the nonlinear response can compensate accumulated phase mismatch. This allows efficient frequency conversion even when ordinary material birefringence cannot provide perfect phase matching.

### 14.7. Optical Kerr effect

$$
n(I)=n_0+n_{2,\mathrm{Kerr}}I
$$

**In plain language:** In a medium with a third-order refractive nonlinearity, the refractive index can depend on optical intensity. A nonuniform beam therefore creates its own refractive-index profile and can focus, defocus or change phase.

### 14.8. Self-phase modulation

**For a guided optical field of local power $P(z,T)$ and Kerr coefficient $n_{2,\mathrm{Kerr}}$:**

$$
\gamma_{\mathrm{NL}}=
\frac{n_{2,\mathrm{Kerr}}\omega_0}{cA_{\mathrm{eff}}}
$$

$$
\phi_{\mathrm{NL}}(T)=
\int_0^L\gamma_{\mathrm{NL}}P(z,T)\,dz
$$

**In plain language:** The intensity of a pulse modifies its own optical phase through the Kerr effect. The time variation of this nonlinear phase changes instantaneous frequency and can broaden the pulse spectrum.

### 14.9. Nonlinear Schrödinger equation for a fiber pulse

**For a single-mode slowly varying envelope $A(z,T)$ normalized so that $|A|^2$ is power, in retarded time $T=t-z/v_g$, with second-order dispersion, Kerr nonlinearity and linear power attenuation:**

$$
\frac{\partial A}{\partial z}
+\frac{\alpha_f}{2}A
+i\frac{\beta_2}{2}\frac{\partial^2A}{\partial T^2}
=i\gamma_{\mathrm{NL}}|A|^2A
$$

**In plain language:** Optical pulses in a fiber evolve through dispersion, attenuation and intensity-dependent phase shifts. This equation describes the competition between dispersive spreading and nonlinear self-action in the basic single-mode Kerr model.

### 14.10. Dispersion length, nonlinear length and soliton order

**For an input pulse with characteristic duration $T_0$ and peak power $P_0$:**

$$
L_D=\frac{T_0^2}{|\beta_2|}
$$

$$
L_{\mathrm{NL}}=\frac1{\gamma_{\mathrm{NL}}P_0}
\qquad(\gamma_{\mathrm{NL}}>0)
$$

$$
N_{\mathrm{sol}}^2=\frac{L_D}{L_{\mathrm{NL}}}
$$

**In plain language:** The dispersion length measures where chromatic dispersion significantly changes the pulse, and the nonlinear length measures where Kerr phase changes become important. For a lossless anomalously dispersive fiber with positive Kerr nonlinearity and an appropriate hyperbolic-secant pulse, a soliton of order one balances these effects and preserves its shape.

### 14.11. Stimulated Raman scattering

**For Stokes scattering involving a material vibrational mode of angular frequency $\Omega_R$:**

$$
\omega_{\mathrm S}=\omega_p-\Omega_R
$$

**In plain language:** Light can exchange energy with material vibrations. A Stokes photon has lower frequency than the pump because energy has been transferred to a vibrational excitation. Stimulated Raman scattering can amplify the shifted light and provides information about material composition.

### 14.12. Parametric down-conversion

$$
\omega_p=\omega_s+\omega_i
$$

$$
\mathbf k_p=\mathbf k_s+\mathbf k_i
$$

**In plain language:** In a suitable second-order nonlinear medium, a pump photon can convert into a pair of lower-frequency photons called signal and idler. Energy is conserved, and efficient generation requires phase matching, potentially including a quasi-phase-matching grating vector. In spontaneous parametric down-conversion, the photon pair can exhibit quantum entanglement.

## 15. Quantum optics and light–matter interaction

### 15.1. Photon energy and momentum

**For a photon in vacuum:**

$$
E_\gamma=\hbar\omega=h\nu
$$

$$
p_\gamma=\hbar k_0=\frac h{\lambda_0}
=\frac{E_\gamma}{c}
$$

**In plain language:** Light exchanges energy and momentum in discrete quanta called photons. Individual higher-frequency photons carry more energy and, in vacuum, more momentum. Photon momentum inside matter requires additional care because the electromagnetic field and material can exchange momentum.

### 15.2. Radiation pressure

**For normally incident light in vacuum:**

$$
P_{\mathrm{rad,abs}}=\frac Ic
$$

$$
P_{\mathrm{rad,refl}}=\frac{2I}{c}
$$

**In plain language:** Photons carrying momentum exert a force when they are absorbed or reflected. A perfectly reflecting surface at normal incidence receives twice as much momentum transfer as a perfectly absorbing one with the same incident irradiance.

### 15.3. Quantized electromagnetic field mode

**For one ideal electromagnetic mode of angular frequency $\omega$:**

$$
\hat H=\hbar\omega
\left(\hat a^\dagger\hat a+\frac12\right)
$$

$$
[\hat a,\hat a^\dagger]=1
$$

$$
\hat n=\hat a^\dagger\hat a
$$

**In plain language:** A quantum mode of light behaves mathematically like a quantum harmonic oscillator. Creation and annihilation operators increase and decrease its photon number, while the number operator measures the number of photons in the mode.

### 15.4. Quantized electric field

**For a single polarized traveling-wave mode in an ideal vacuum quantization volume $\mathcal V_q$:**

$$
\hat{\mathbf E}(\mathbf r,t)=
i\sqrt{\frac{\hbar\omega}{2\varepsilon_0\mathcal V_q}}
\left[
\mathbf e_\lambda\hat a\,e^{i(\mathbf k\cdot\mathbf r-\omega t)}
-\overline{\mathbf e_\lambda}\hat a^\dagger
e^{-i(\mathbf k\cdot\mathbf r-\omega t)}
\right]
$$

**In plain language:** The electric field becomes an operator in quantum optics rather than a deterministic classical quantity. Its positive- and negative-frequency parts are associated with annihilation and creation of field quanta. Other geometries require appropriate mode functions and normalization.

### 15.5. Photon number states

$$
\hat n|n\rangle=n|n\rangle
$$

$$
\hat a|n\rangle=\sqrt n\,|n-1\rangle
$$

$$
\hat a^\dagger|n\rangle=\sqrt{n+1}\,|n+1\rangle
$$

**In plain language:** A number state has a definite photon count. Destroying or creating a photon changes that count by one, with quantum amplitudes determined by the square-root factors.

### 15.6. Coherent states and Poisson statistics

$$
\hat a|\alpha\rangle=\alpha|\alpha\rangle
$$

$$
|\alpha\rangle=e^{-|\alpha|^2/2}
\sum_{n=0}^\infty\frac{\alpha^n}{\sqrt{n!}}|n\rangle
$$

$$
P(n)=e^{-\bar n}\frac{\bar n^n}{n!},
\qquad \bar n=|\alpha|^2
$$

$$
\mathrm{Var}(n)=\bar n
$$

**In plain language:** An ideal coherent state is a superposition of many photon numbers with a well-defined complex field amplitude in the quantum-optical sense. Its photon counts have Poisson statistics, so their variance equals the mean. It is an important approximation for ideal laser light.

### 15.7. Thermal light statistics

**For one optical mode in thermal equilibrium at temperature $T$:**

$$
\bar n=\frac1{e^{\hbar\omega/(k_BT)}-1}
$$

$$
P_{\mathrm{th}}(n)=
\frac{\bar n^n}{(1+\bar n)^{n+1}}
$$

$$
\mathrm{Var}(n)=\bar n(1+\bar n)
$$

**In plain language:** Thermal light has Bose–Einstein occupation statistics. Photon fluctuations are larger than those of coherent light with the same mean occupation. The full statistical behavior of multimode thermal light depends on the number of detected modes.

### 15.8. Optical quadratures and uncertainty

**For dimensionless quadratures:**

$$
\hat X=\frac{\hat a+\hat a^\dagger}{\sqrt2}
$$

$$
\hat P=\frac{\hat a-\hat a^\dagger}{i\sqrt2}
$$

$$
[\hat X,\hat P]=i
$$

$$
\Delta X\Delta P\geq\frac12
$$

**In plain language:** The two quadratures are quantum analogues of two perpendicular components of optical field amplitude. Their fluctuations obey an uncertainty principle. Vacuum and coherent states have equal quadrature variances of one-half in this convention.

### 15.9. Squeezed light

**For an ideal single-mode squeezed vacuum in its principal quadrature basis, with squeezing parameter $r_s$:**

$$
(\Delta X)^2=\frac12e^{-2r_s}
$$

$$
(\Delta P)^2=\frac12e^{2r_s}
$$

**In plain language:** Squeezed light can have reduced uncertainty in one optical quadrature below the vacuum level, at the cost of increased uncertainty in the conjugate quadrature. This can improve phase or amplitude measurements when the reduced-noise quadrature is chosen appropriately.

### 15.10. Second-order coherence and photon correlations

**For a stationary single detected optical mode:**

$$
g^{(2)}(\tau)=
\frac{
\langle\hat a^\dagger(t)\hat a^\dagger(t+\tau)
\hat a(t+\tau)\hat a(t)\rangle
}{
\langle\hat a^\dagger\hat a\rangle^2
}
$$

$$
g^{(2)}(0)=
\frac{\langle\hat n(\hat n-1)\rangle}
{\langle\hat n\rangle^2}
$$

**Ideal examples:**

$$
g_{\mathrm{coh}}^{(2)}(0)=1
$$

$$
g_{\mathrm{th}}^{(2)}(0)=2
$$

$$
g_{|n\rangle}^{(2)}(0)=1-\frac1n
\qquad(n\geq1)
$$

**In plain language:** The second-order coherence function measures correlations between photon detection events. Ideal coherent light gives uncorrelated Poisson counts, single-mode thermal light exhibits photon bunching, and a single-photon state has zero probability of supplying two photons in a simultaneous ideal coincidence measurement.

### 15.11. Fano factor and photon-count fluctuations

$$
F_N=\frac{\mathrm{Var}(n)}{\bar n}
$$

$$
g^{(2)}(0)=1+\frac{F_N-1}{\bar n}
$$

**In plain language:** The Fano factor compares number fluctuations with Poisson statistics. A value of one is Poissonian; values below one indicate sub-Poissonian photon-number statistics and constitute a nonclassical signature in the stated single-mode counting context.

### 15.12. Quantum beam splitter

**For a lossless balanced two-port beam splitter, using one consistent scattering-phase convention:**

$$
\begin{pmatrix}
\hat b_1\\\hat b_2
\end{pmatrix}
=
\frac1{\sqrt2}
\begin{pmatrix}
1&i\\i&1
\end{pmatrix}
\begin{pmatrix}
\hat a_1\\\hat a_2
\end{pmatrix}
$$

**In plain language:** A quantum beam splitter transforms input mode operators into superpositions of output modes while preserving their commutation relations and the total photon number. The amplitude phases are essential for predicting interference between different quantum paths.

### 15.13. Hong–Ou–Mandel interference

**For one photon incident in each input port of an ideal balanced beam splitter, with normalized internal-mode states $|\psi_1\rangle$ and $|\psi_2\rangle$:**

$$
P_{\mathrm{coin}}=
\frac12\left(1-
|\langle\psi_1|\psi_2\rangle|^2\right)
$$

**In plain language:** Two indistinguishable photons interfere at a balanced beam splitter and leave together through one output rather than one through each. Coincidence probability increases when the photons become distinguishable through differences in arrival time, spectrum or polarization.

### 15.14. Polarization-entangled photon pair

**Example of a maximally entangled polarization state:**

$$
|\Phi^+\rangle=
\frac1{\sqrt2}
\left(|H\rangle_1|H\rangle_2+
|V\rangle_1|V\rangle_2\right)
$$

**In plain language:** Two photons can share a joint polarization state that cannot be expressed as independent states for each photon. Measuring one photon yields correlations with the other, while individual local outcomes remain random for the ideal maximally entangled state.

### 15.15. Bell–CHSH correlation bound

**For binary outcomes with two measurement settings on each side, define:**

$$
S_{\mathrm{CHSH}}=
E(a,b)+E(a,b')+E(a',b)-E(a',b')
$$

**Local hidden-variable bound under the CHSH assumptions:**

$$
|S_{\mathrm{CHSH}}|\leq2
$$

**Quantum bound:**

$$
|S_{\mathrm{CHSH}}|\leq2\sqrt2
$$

**In plain language:** Polarization-entangled photons can exhibit correlations that exceed the maximum allowed by local hidden-variable models satisfying the Bell–CHSH assumptions. Quantum mechanics permits up to the stated quantum bound. These correlations do not allow controllable faster-than-light signaling.

### 15.16. Electric dipole interaction

**In the electric dipole approximation:**

$$
\hat H_{\mathrm{int}}=
-\hat{\mathbf d}\cdot\hat{\mathbf E}
$$

**In plain language:** Light interacts with atoms and other quantum systems by coupling its electric field to their electric dipole moment. The dipole matrix element determines whether and how strongly a transition can be driven.

### 15.17. Rabi frequency and coherent population oscillations

**For an ideal resonantly driven two-level system, with real peak drive field amplitude $E_0$ and relevant dipole matrix element $d_{eg}$:**

$$
\Omega_R=\frac{|d_{eg}|E_0}{\hbar}
$$

**Starting in the ground state, neglecting damping and using the rotating-wave approximation:**

$$
P_e(t)=\sin^2\left(\frac{\Omega_Rt}{2}\right)
$$

**In plain language:** A resonant coherent optical field can repeatedly transfer population between two quantum energy levels. The rate of these oscillations depends on the electric-field amplitude and transition dipole moment.

### 15.18. Spontaneous emission rate

**For an allowed electric dipole transition in free space, summing emission over directions and polarizations:**

$$
\Gamma_{\mathrm{sp}}=
\frac{\omega_{eg}^3|\mathbf d_{eg}|^2}
{3\pi\varepsilon_0\hbar c^3}
$$

$$
\tau_{\mathrm{sp}}=\frac1{\Gamma_{\mathrm{sp}}}
$$

**In plain language:** An excited quantum system can spontaneously emit a photon even without an applied classical light field. Its decay rate depends on transition frequency and dipole strength. A cavity or structured electromagnetic environment can modify this rate.

### 15.19. Purcell effect

**For a weakly coupled resonant dipole optimally located and polarized in a single high-quality cavity mode of effective mode volume $V_{\mathrm{mode}}$ in a dielectric, relative to the appropriate homogeneous-medium emission rate:**

$$
F_P\simeq\frac3{4\pi^2}
\left(\frac{\lambda_0}{n}\right)^3
\frac{Q_c}{V_{\mathrm{mode}}}
$$

**In plain language:** An optical cavity can increase spontaneous emission into a selected field mode by enhancing the local density of electromagnetic states. The enhancement is larger for high quality factor and small mode volume, and is reduced by unfavorable dipole orientation, position or frequency detuning. The formula is a resonant weak-coupling approximation.

### 15.20. Jaynes–Cummings model

**For one ideal two-level emitter coupled to a single quantized cavity mode, in the rotating-wave approximation and choosing a real coupling $g_c$:**

$$
\hat H_{\mathrm{JC}}=
\hbar\omega_c\hat a^\dagger\hat a
+\frac{\hbar\omega_{eg}}2\hat\sigma_z
+\hbar g_c
(\hat a\hat\sigma_++\hat a^\dagger\hat\sigma_-)
$$

**In plain language:** An atom or other two-level quantum emitter can exchange excitations coherently with a quantized optical cavity mode. The model describes effects such as vacuum Rabi oscillations and the coupling-dependent splitting of resonant energy levels.

## Glossary of frequently used symbols

Symbols reused in different optical contexts are defined where they occur. In particular, $\lambda$ is the wavelength in the medium, while $\lambda_0$ is the vacuum wavelength; $\mathcal R$ may denote reflectance or resolving power where specified; and $r_s$ may denote an s-polarized reflection amplitude or the local squeezing parameter.

| Symbol | Meaning |
| --- | --- |
| $c,h,\hbar,k_B$ | Speed of light, Planck constant, reduced Planck constant, Boltzmann constant |
| $\varepsilon_0,\mu_0$ | Vacuum permittivity and vacuum permeability |
| $\mathbf E,\mathbf B$ | Electric field and magnetic flux density |
| $\mathbf D,\mathbf H$ | Electric displacement and magnetic excitation fields |
| $\mathbf P,P_{\mathrm{mat}}$ | Electric polarization of a material |
| $U,u$ | Scalar optical field or slowly varying envelope |
| $\nu,\omega$ | Optical frequency and angular frequency |
| $\lambda_0,\lambda$ | Vacuum and in-medium wavelengths |
| $k_0,k,\mathbf k$ | Vacuum wave number, in-medium wave number and wave vector |
| $n,n_g,\widetilde n$ | Phase, group and complex refractive index |
| $v_p,v_g$ | Phase velocity and group velocity |
| $I,P$ | Irradiance and optical power, unless specified otherwise |
| $\theta_i,\theta_r,\theta_t$ | Incidence, reflection and transmission angles |
| $r_s,r_p,t_s,t_p$ | Fresnel amplitude reflection and transmission coefficients |
| $\mathcal R_{s,p},\mathcal T_{s,p}$ | Reflectance and transmittance for s and p polarization |
| $f,s_o,s_i$ | Focal length, object distance and image distance |
| $R_c,R_1,R_2$ | Signed optical surface radii of curvature |
| $m_t,m_\theta$ | Transverse and angular magnification |
| $\mathrm{OPL},\Delta\phi$ | Optical path length and phase difference |
| $L_c$ | Optical cavity length |
| $\Delta\nu_{\mathrm{FSR}},\mathcal F$ | Free spectral range and cavity finesse |
| $D_{\mathrm{ap}}$ | Aperture diameter |
| $\mathrm{NA}$ | Numerical aperture |
| $f_x,f_y$ | Transverse spatial frequencies |
| $h_c,h_I$ | Coherent impulse response and incoherent intensity point spread function |
| $\mathrm{OTF},\mathrm{MTF}$ | Optical transfer and modulation transfer functions |
| $\sigma_W,S_{\mathrm{Strehl}}$ | RMS wavefront error and Strehl ratio |
| $\mathbf J$ | Jones polarization vector |
| $S_0,S_1,S_2,S_3$ | Stokes parameters |
| $\Delta n$ | Birefringence |
| $w(z),w_0,z_R$ | Gaussian beam radius, waist radius and Rayleigh range |
| $R_w,\psi_G$ | Wavefront curvature radius and Gouy phase |
| $M^2,q$ | Beam quality factor and complex Gaussian beam parameter |
| $g^{(1)},g^{(2)}$ | First- and second-order coherence functions |
| $\tau_c,\ell_{c,0}$ | Coherence time and vacuum coherence length |
| $\chi_e,\chi^{(j)}$ | Linear electric and j-th order optical susceptibilities |
| $\kappa_n,\alpha_{\mathrm{abs}}$ | Extinction coefficient and intensity absorption coefficient |
| $\beta_1,\beta_2$ | Group delay per length and group-velocity dispersion |
| $\sigma_{\mathrm{sca}},\sigma_{\mathrm{abs}},\sigma_{\mathrm{ext}}$ | Scattering, absorption and extinction cross sections |
| $E_e,I_e,L_e$ | Irradiance, radiant intensity and radiance in radiometric equations |
| $\mathcal G$ | Optical étendue |
| $\eta_q,\mathcal R_{\mathrm{det}}$ | Detector quantum efficiency and responsivity |
| $r_0$ | Atmospheric Fried coherence length |
| $\beta_m,V_f$ | Guided-mode propagation constant and normalized fiber frequency |
| $A_{\mathrm{eff}},\alpha_f$ | Effective mode area and fiber power attenuation coefficient |
| $D_\lambda$ | Chromatic dispersion parameter |
| $g_{\mathrm{opt}},g_{\mathrm{th}}$ | Optical gain and laser threshold gain |
| $Q_c,\tau_{\mathrm{ph}}$ | Cavity quality factor and photon lifetime |
| $N,S$ | Upper-state population density and photon density in simplified laser rate equations |
| $d_{\mathrm{eff}},\Delta k$ | Effective second-order nonlinear coefficient and phase mismatch |
| $n_{2,\mathrm{Kerr}},\gamma_{\mathrm{NL}}$ | Kerr nonlinear index coefficient and fiber nonlinear coefficient |
| $\hat a,\hat a^\dagger,\hat n$ | Photon annihilation, creation and number operators |
| $\alpha,\bar n$ | Coherent-state amplitude and mean photon number, in quantum optics |
| $\hat X,\hat P$ | Dimensionless field quadratures |
| $\hat{\mathbf d},\Omega_R$ | Electric dipole operator and Rabi frequency |
| $\Gamma_{\mathrm{sp}},F_P$ | Spontaneous decay rate and Purcell enhancement factor |

## References for further study

- Massachusetts Institute of Technology, *[2.71 Optics: Lecture Notes](https://ocw.mit.edu/courses/2-71-optics-spring-2014/pages/lecture-notes/)* (2014). Geometrical optics, diffraction, Fourier optics, polarization and optical imaging.
- Massachusetts Institute of Technology, *[2.717J Optical Engineering: Lecture Notes](https://ocw.mit.edu/courses/2-717j-optical-engineering-spring-2002/pages/lecture-notes/)* (2002). Statistical optics, coherence and imaging.
- Robert W. Boyd, *[Nonlinear Optics](https://www.educate.elsevier.com/book/details/9780121216825)*, 2nd edition (2003). Nonlinear susceptibilities, frequency conversion, parametric interactions and self-action.
- Rüdiger Paschotta, [Chromatic Dispersion](https://www.rp-photonics.com/chromatic_dispersion.html) and [Phase-matching Bandwidth](https://www.rp-photonics.com/phase_matching_bandwidth.html), RP Photonics Encyclopedia. Dispersion and nonlinear optical phase matching.
- Massachusetts Institute of Technology, *[22.51 Quantum Theory of Radiation Interactions: Course Notes](https://live.ocw.mit.edu/courses/22-51-quantum-theory-of-radiation-interactions-fall-2012/693972cea9cf9da5e4e9e86fbc72c9e7_MIT22_51F12_Notes.pdf)* (2012). Quantized electromagnetic fields, photon statistics and interactions with matter.
- Massachusetts Institute of Technology, *[6.453 Quantum Optical Communication, Reading 6](https://ocw.mit.edu/courses/6-453-quantum-optical-communication-fall-2016/057d19c0c5b197cf5db60222c1efff3c_MIT6_453F16_Lect6_Notes.pdf)* (2016). Coherent states and quantum optical measurement characteristics.

**Key takeaway:** Maxwell's equations govern classical light propagation; geometrical optics emerges in the short-wavelength limit, and wave optics explains interference, diffraction and coherence. Optical imaging and instruments manipulate wavefronts and their spatial frequencies, while nonlinear and quantum optics describe additional material responses and the discrete quantum nature of radiation.
