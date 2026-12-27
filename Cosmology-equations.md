# The main equations of cosmology

Cosmology studies the large-scale geometry, expansion, composition, thermal history and evolution of the Universe. Its mathematical foundation combines general relativity, thermodynamics, gravitational dynamics and statistical physics.

This reference presents the main equations of modern physical cosmology, with a plain-language explanation of each. It distinguishes exact relations within the homogeneous and isotropic cosmological model from approximations used to describe perturbations, inflation and observations.

**Conventions:** Except where explicitly stated, SI units are used, with $c$ the speed of light and $G$ Newton's gravitational constant. The spacetime signature is $(-,+,+,+)$. Cosmic time is $t$, the present epoch is $t_0$, and the scale factor is dimensionless, with $a(t_0)=1$. The density $\rho$ is mass-equivalent energy density, measured in kg per cubic metre (physical energy density is $\rho c^2$); pressure $p$ is measured in pascals. Spatial curvature $K$ has units of inverse length squared, is positive for closed spatial geometry, zero for flat spatial geometry, and negative for open spatial geometry. Overdots indicate derivatives with respect to cosmic time.

## 1. General relativity and the geometry of the Universe

### 1.1. Spacetime metric

$$
ds^2=g_{\mu\nu}\,dx^\mu dx^\nu
$$

**In plain language:** The metric describes the geometry of spacetime. It determines the spacetime interval between neighboring events, as well as how clocks, rulers and freely moving objects behave.

### 1.2. Einstein field equations

$$
R_{\mu\nu}-\frac12Rg_{\mu\nu}+\Lambda g_{\mu\nu}
=\frac{8\pi G}{c^4}T_{\mu\nu}
$$

**In plain language:** Matter, radiation, pressure and other forms of energy determine the curvature of spacetime. The cosmological constant is an additional contribution to the gravitational field equations. The geometry of spacetime, in turn, determines how matter and light propagate.

### 1.3. Conservation of energy and momentum

$$
\nabla_\mu T^{\mu\nu}=0
$$

**In plain language:** Energy and momentum are locally conserved in curved spacetime. The covariant derivative accounts for the geometry through which matter and energy move.

### 1.4. Geodesic equation

$$
\frac{d^2x^\mu}{d\lambda^2}
+\Gamma^\mu_{\alpha\beta}
\frac{dx^\alpha}{d\lambda}
\frac{dx^\beta}{d\lambda}=0
$$

**In plain language:** In general relativity, freely falling particles and light follow geodesics: trajectories determined by the curvature of spacetime. The parameter $\lambda$ is an affine parameter along the trajectory.

### 1.5. Friedmann–Lemaître–Robertson–Walker (FLRW) metric

$$
ds^2=-c^2dt^2+a^2(t)
\left[
\frac{dr^2}{1-Kr^2}+r^2d\Omega^2
\right]
$$

$$
d\Omega^2=d\theta^2+\sin^2\theta\,d\varphi^2
$$

**In plain language:** The FLRW metric describes a Universe that is homogeneous and isotropic on large scales. Its geometry can be spatially flat, positively curved or negatively curved, while the scale factor describes how distances between comoving locations change over time.

### 1.6. Perfect-fluid stress-energy tensor

$$
T^{\mu\nu}=
\left(\rho+\frac{p}{c^2}\right)u^\mu u^\nu
+p\,g^{\mu\nu}
$$

$$
g_{\mu\nu}u^\mu u^\nu=-c^2
$$

**In plain language:** On sufficiently large scales, the contents of the Universe can be approximated as a perfect fluid. Its gravitational influence is determined by its energy density, pressure and four-velocity, rather than by mass density alone.

## 2. Expansion and the Friedmann equations

In this section, $\rho$ and $p$ include the material and radiation components, but exclude the cosmological constant, which is written explicitly. If vacuum energy is included in $\rho$ and $p$ instead, the explicit cosmological-constant terms must be omitted to avoid double counting.

### 2.1. Hubble parameter

$$
H(t)=\frac{\dot a(t)}{a(t)}
$$

$$
H_0=H(t_0)
$$

**In plain language:** The Hubble parameter measures the fractional rate at which the Universe expands at a given moment. The Hubble constant is its value today.

### 2.2. Proper distance and Hubble–Lemaître law

**For a galaxy following the cosmological expansion at a fixed radial comoving separation $\chi$:**

$$
D_{\mathrm{proper}}(t)=a(t)\chi
$$

$$
v_{\mathrm{rec}}=\frac{dD_{\mathrm{proper}}}{dt}
=H(t)D_{\mathrm{proper}}
$$

**In plain language:** Distances between locations that follow the large-scale expansion grow in proportion to the scale factor. At a given cosmic time, more distant comoving galaxies have greater recession velocities. The recession rate defined through cosmic distances is not a local velocity measured in a single inertial frame, and it may exceed the speed of light without violating special relativity.

### 2.3. First Friedmann equation

$$
H^2=\frac{8\pi G}{3}\rho
-\frac{Kc^2}{a^2}+\frac{\Lambda c^2}{3}
$$

**In plain language:** The expansion rate of a homogeneous and isotropic Universe is determined by its energy density, spatial curvature and cosmological constant.

### 2.4. Second Friedmann equation (acceleration equation)

$$
\frac{\ddot a}{a}
=-\frac{4\pi G}{3}
\left(\rho+\frac{3p}{c^2}\right)
+\frac{\Lambda c^2}{3}
$$

**In plain language:** Matter and ordinary positive pressure contribute to gravitational deceleration. A positive cosmological constant or sufficiently negative pressure can instead produce accelerated cosmic expansion.

### 2.5. Time evolution of the Hubble parameter

$$
\dot H=-4\pi G
\left(\rho+\frac{p}{c^2}\right)
+\frac{Kc^2}{a^2}
$$

**In plain language:** The way the expansion rate changes over time depends on the density and pressure of material components and on spatial curvature. This equation follows from the Friedmann equations.

### 2.6. Cosmological continuity equation

$$
\dot\rho+3H\left(\rho+\frac{p}{c^2}\right)=0
$$

**Equivalent form:**

$$
d(\rho c^2a^3)=-p\,d(a^3)
$$

**In plain language:** The energy in a fixed comoving region changes because its physical volume expands and its contents perform pressure–volume work. This equation expresses local energy conservation for a homogeneous cosmic fluid. It applies to each component separately only when that component does not exchange energy with others.

### 2.7. Deceleration parameter

$$
q=-\frac{a\ddot a}{\dot a^2}
=-1-\frac{\dot H}{H^2}
$$

**In plain language:** The deceleration parameter measures the acceleration of cosmic expansion relative to its expansion rate. A negative value indicates accelerated expansion; a positive value indicates decelerated expansion when the Universe is expanding.

## 3. Cosmic composition and the standard cosmological model

### 3.1. Equation-of-state parameter

$$
w=\frac{p}{\rho c^2}
$$

**In plain language:** The equation-of-state parameter describes the pressure of a cosmic component relative to its energy density. Nonrelativistic matter has approximately $w=0$, radiation has $w=1/3$, and a cosmological constant has $w=-1$.

### 3.2. Evolution of cosmic energy density

**For a separately conserved component with constant $w$:**

$$
\rho(a)=\rho_0a^{-3(1+w)}
$$

**Equivalently, in terms of cosmological redshift:**

$$
\rho(z)=\rho_0(1+z)^{3(1+w)}
$$

**In plain language:** Different cosmic components dilute at different rates as space expands. Their density evolution depends on their pressure.

### 3.3. Matter, radiation and vacuum energy

$$
\rho_m(a)=\rho_{m,0}a^{-3}
$$

$$
\rho_r(a)=\rho_{r,0}a^{-4}
$$

$$
\rho_\Lambda(a)=\rho_{\Lambda,0}
$$

**In plain language:** The density of nonrelativistic matter decreases as the physical volume increases. Radiation loses energy through both volume expansion and cosmological redshift. Vacuum energy density remains constant in the cosmological-constant model.

### 3.4. Cosmological constant as vacuum energy

$$
\rho_\Lambda=\frac{\Lambda c^2}{8\pi G}
$$

$$
p_\Lambda=-\rho_\Lambda c^2
$$

**In plain language:** The cosmological constant can be represented as a uniform vacuum energy density with negative pressure equal in magnitude to its energy density. When it dominates, a positive cosmological constant drives accelerated expansion.

### 3.5. Critical density

$$
\rho_{\mathrm{crit}}(t)=\frac{3H^2(t)}{8\pi G}
$$

**In plain language:** The critical density is the total mass-equivalent energy density, including vacuum energy if present, needed to make spatial curvature zero at a given expansion rate.

### 3.6. Density parameters and curvature parameter

$$
\Omega_i(a)=\frac{\rho_i(a)}{\rho_{\mathrm{crit}}(a)}
$$

$$
\Omega_K(a)=-\frac{Kc^2}{a^2H^2(a)}
$$

$$
\sum_i\Omega_i(a)+\Omega_K(a)=1
$$

**In plain language:** Density parameters measure the contribution of each cosmic component to the critical density. The curvature parameter accounts for the geometrical contribution. Spatial flatness corresponds to the physical density parameters summing to one.

### 3.7. Expansion history in the Lambda-CDM model

**For radiation, nonrelativistic matter, spatial curvature and a cosmological constant:**

$$
H(a)=H_0\sqrt{
\Omega_{r,0}a^{-4}
+\Omega_{m,0}a^{-3}
+\Omega_{K,0}a^{-2}
+\Omega_{\Lambda,0}}
$$

$$
H(z)=H_0\sqrt{
\Omega_{r,0}(1+z)^4
+\Omega_{m,0}(1+z)^3
+\Omega_{K,0}(1+z)^2
+\Omega_{\Lambda,0}}
$$

**In plain language:** The standard cosmological model predicts the expansion rate by combining the contributions of radiation, matter, curvature and dark energy represented by a cosmological constant. Matter includes baryons and cold dark matter, as well as other species in their nonrelativistic regime. Species transitioning between relativistic and nonrelativistic behavior, such as massive neutrinos, need their full density evolution for precise calculations.

### 3.8. Acceleration and cosmic composition

**For constant or instantaneous component equation-of-state parameters, with vacuum energy now included as a component:**

$$
q(a)=\frac12\sum_i\Omega_i(a)(1+3w_i(a))
$$

$$
q(a)=\Omega_r(a)+\frac12\Omega_m(a)-\Omega_\Lambda(a)
$$

**In plain language:** Radiation and matter contribute to deceleration, while vacuum energy contributes to acceleration. Spatial curvature influences the expansion history but does not behave as a physical component sourcing acceleration.

### 3.9. Matter–radiation equality

**When the simple matter and radiation scaling laws apply:**

$$
\rho_m(a_{\mathrm{eq}})=\rho_r(a_{\mathrm{eq}})
$$

$$
a_{\mathrm{eq}}=\frac{\Omega_{r,0}}{\Omega_{m,0}},
\qquad
1+z_{\mathrm{eq}}=\frac{\Omega_{m,0}}{\Omega_{r,0}}
$$

**In plain language:** Matter–radiation equality is the epoch at which matter overtakes radiation in density. It is an important turning point in the growth of gravitational structures.

### 3.10. Dark energy with an evolving equation of state

**For a separately conserved dark-energy component:**

$$
\rho_{\mathrm{DE}}(a)=\rho_{\mathrm{DE},0}
\exp\left[-3\int_1^a
(1+w(a'))\frac{da'}{a'}\right]
$$

**Common two-parameter model (CPL parametrization):**

$$
w(a)=w_0+w_a(1-a)
$$

$$
\rho_{\mathrm{DE}}(a)=\rho_{\mathrm{DE},0}
a^{-3(1+w_0+w_a)}e^{3w_a(a-1)}
$$

**In plain language:** If dark energy is not a cosmological constant, its pressure may change over time. Its density evolution would then differ from that of constant vacuum energy. The CPL parametrization is a phenomenological model rather than a fundamental theory.

## 4. Analytic solutions and cosmological horizons

### 4.1. Radiation-dominated expansion

**For a spatially flat Universe dominated by radiation, with the time origin at the idealized Big Bang:**

$$
a(t)\propto t^{1/2},
\qquad
H(t)=\frac{1}{2t}
$$

**In plain language:** During an ideal radiation-dominated epoch, the scale factor grows with the square root of cosmic time. The expansion decelerates.

### 4.2. Matter-dominated expansion

**For a spatially flat, pressureless matter-only Universe (Einstein–de Sitter model):**

$$
a(t)\propto t^{2/3},
\qquad
H(t)=\frac{2}{3t}
$$

**In plain language:** In an ideal matter-dominated Universe, the scale factor grows as time to the power of two-thirds. Matter's gravitational attraction causes the expansion to decelerate.

### 4.3. Vacuum-dominated expansion (de Sitter solution)

**For a spatially flat Universe dominated by a positive cosmological constant:**

$$
H_\Lambda=\sqrt{\frac{\Lambda c^2}{3}}
$$

$$
a(t)=a(t_i)e^{H_\Lambda(t-t_i)}
$$

**In plain language:** A positive constant vacuum energy produces exponential expansion in the spatially flat vacuum-dominated limit. The fractional expansion rate remains constant while the scale factor grows increasingly rapidly.

### 4.4. Cosmic age and lookback time

$$
t_0-t(z)=\int_0^z
\frac{dz'}{(1+z')H(z')}
$$

**For a model with a finite-age Big Bang and redshift extending to infinity at its initial boundary:**

$$
t_0=\int_0^\infty\frac{dz}{(1+z)H(z)}
$$

**In plain language:** The light from distant objects was emitted when the Universe was younger. Integrating the inverse expansion history gives the elapsed time since emission and, when the model allows, the age of the Universe.

### 4.5. Conformal time

$$
d\eta=\frac{dt}{a(t)}
$$

$$
d\chi=\pm c\,d\eta
$$

**In plain language:** Conformal time is a time coordinate scaled by the cosmic expansion. In radial comoving coordinates, light travels at constant coordinate speed in conformal time, making light paths and causal horizons easier to analyze.

### 4.6. Hubble radius

$$
R_H(t)=\frac{c}{H(t)}
$$

$$
r_H(t)=\frac{c}{a(t)H(t)}
$$

**In plain language:** The physical Hubble radius is the distance at which cosmological recession reaches the speed of light at a particular cosmic time. The comoving Hubble radius expresses this scale in coordinates that expand with the Universe. The Hubble radius is not generally a causal horizon.

### 4.7. Particle horizon

$$
\chi_{\mathrm{ph}}(t)=c\int_{t_i}^t\frac{dt'}{a(t')}
$$

$$
D_{\mathrm{ph}}(t)=a(t)\chi_{\mathrm{ph}}(t)
$$

**In plain language:** The particle horizon is the maximum comoving distance from which a light signal could have reached an observer since the beginning of the modeled cosmic history. It is a measure of how much of the Universe can have been in causal contact with the observer.

### 4.8. Cosmological event horizon

**When the future integral converges:**

$$
\chi_{\mathrm{eh}}(t)=c\int_t^\infty\frac{dt'}{a(t')}
$$

$$
D_{\mathrm{eh}}(t)=a(t)\chi_{\mathrm{eh}}(t)
$$

**In plain language:** The event horizon limits the distance from which a signal emitted at a given cosmic time can ever reach an observer, provided the Universe expands into the infinite future as specified by the model. Unlike the particle horizon, it depends on future expansion.

## 5. Cosmological redshift and astronomical distances

### 5.1. Cosmological redshift

**For comoving emission and observation, neglecting peculiar velocities and local gravitational redshifts:**

$$
1+z=\frac{\lambda_{\mathrm{obs}}}{\lambda_{\mathrm{em}}}
=\frac{a(t_{\mathrm{obs}})}{a(t_{\mathrm{em}})}
$$

$$
a(t_{\mathrm{em}})=\frac{1}{1+z}
\qquad (a(t_{\mathrm{obs}})=1)
$$

**In plain language:** Light traveling through the expanding Universe has its wavelength stretched in proportion to the change in scale factor. Higher cosmological redshift means the light was emitted when the Universe was smaller.

### 5.2. Low-redshift Hubble relation

**For small cosmological redshift and negligible peculiar motion:**

$$
cz\simeq H_0D
$$

**In plain language:** For nearby galaxies, the redshift is approximately proportional to distance. This is the observational low-redshift form of the Hubble–Lemaître law, not an exact velocity–redshift relation at large redshift.

### 5.3. Line-of-sight comoving distance

$$
D_C(z)=\chi(z)=c\int_0^z\frac{dz'}{H(z')}
$$

**In plain language:** Comoving distance measures separation with cosmic expansion factored out. It is obtained by integrating the path traveled by light using the Universe's expansion history.

### 5.4. Transverse comoving distance and spatial curvature

$$
D_M(z)=S_K(D_C(z))
$$

**For positive curvature:**

$$
S_K(\chi)=\frac{\sin(\sqrt{K}\chi)}{\sqrt K}
$$

**For zero curvature:**

$$
S_0(\chi)=\chi
$$

**For negative curvature:**

$$
S_K(\chi)=\frac{\sinh(\sqrt{-K}\chi)}{\sqrt{-K}}
$$

**In plain language:** Spatial curvature changes the relationship between radial distance and transverse separation. In flat space the radial and transverse comoving distances are identical; curved space changes how angles correspond to transverse distances.

### 5.5. Angular diameter distance

$$
D_A(z)=\frac{D_M(z)}{1+z}
$$

$$
\theta=\frac{\ell_\perp}{D_A}
$$

**In plain language:** Angular diameter distance relates the observed angular size of an object to its physical transverse size at emission. Because the Universe was smaller in the past, this distance does not necessarily increase monotonically with redshift.

### 5.6. Luminosity distance and distance duality

$$
F_{\mathrm{obs}}=\frac{L}{4\pi D_L^2}
$$

$$
D_L(z)=(1+z)D_M(z)=(1+z)^2D_A(z)
$$

**In plain language:** Luminosity distance relates an object's intrinsic luminosity to its observed flux. Cosmic expansion reduces photon energies and arrival rates. The distance-duality relation holds for metric light propagation with photon number conservation along the beam and no unaccounted attenuation.

### 5.7. Distance modulus

$$
m-M=5\log_{10}
\left(\frac{D_L}{10\,\mathrm{pc}}\right)
$$

**In plain language:** The difference between apparent and absolute magnitude determines luminosity distance when the source's intrinsic brightness is known and relevant observational corrections have been made. This is why standardized supernovae can measure cosmic expansion.

### 5.8. Comoving volume element

$$
\frac{dV_C}{dz\,d\Omega}
=\frac{cD_M^2(z)}{H(z)}
$$

**In plain language:** This equation gives the comoving volume corresponding to a redshift interval and a solid angle on the sky. It is useful for converting galaxy counts into cosmic number densities.

### 5.9. Cosmological redshift drift

**For a comoving source observed at successive times:**

$$
\frac{dz}{dt_0}=(1+z)H_0-H(z)
$$

**In plain language:** The redshift of a distant comoving source changes slightly as an observer's time advances, because the expansion rate evolves. Measuring this change would probe cosmic expansion directly over time rather than through distances alone.

## 6. Thermal history and the early Universe

### 6.1. Temperature of freely propagating thermal radiation

**For a blackbody photon distribution redshifting without entropy injection:**

$$
T_\gamma(a)=\frac{T_{\gamma,0}}{a},
\qquad
T_\gamma(z)=T_{\gamma,0}(1+z)
$$

**In plain language:** As the Universe expands, photon wavelengths grow and the temperature of the radiation decreases. Looking farther into the past therefore corresponds to a hotter cosmic radiation background. During epochs of entropy transfer between particle species, the temperature of an interacting plasma requires a more general treatment.

### 6.2. Energy density of blackbody radiation

$$
u_\gamma=\frac{\pi^2}{15}
\frac{(k_BT_\gamma)^4}{\hbar^3c^3}
$$

$$
\rho_\gamma=\frac{u_\gamma}{c^2},
\qquad
p_\gamma=\frac{u_\gamma}{3}
$$

**In plain language:** The energy stored in a thermal photon gas is proportional to the fourth power of its temperature. Its pressure is one-third of its energy density.

### 6.3. Relativistic energy density and expansion rate

**For relativistic species characterized by effective energy degrees of freedom $g_*(T)$:**

$$
u_r(T)=\frac{\pi^2}{30}g_*(T)
\frac{(k_BT)^4}{\hbar^3c^3}
$$

**For radiation domination and negligible curvature:**

$$
H(T)=
\sqrt{\frac{8\pi G}{3c^2}u_r(T)}
$$

**In plain language:** In the hot early Universe, the total energy density depends on how many particle species can be thermally excited. A larger relativistic energy density causes faster cosmic expansion.

### 6.4. Entropy conservation in an expanding plasma

**For an adiabatically expanding, nearly equilibrated relativistic plasma without net entropy production:**

$$
s=\frac{2\pi^2}{45}g_{*s}(T)k_B
\left(\frac{k_BT}{\hbar c}\right)^3
$$

$$
s\,a^3=\mathrm{constant}
$$

$$
aTg_{*s}^{1/3}(T)=\mathrm{constant}
$$

**In plain language:** During adiabatic expansion, the entropy in a comoving volume remains constant. When particle species become nonrelativistic and transfer entropy to other particles, the simple inverse-scale-factor temperature law is modified.

### 6.5. Thermal relic decoupling and freeze-out

$$
\Gamma=n\langle\sigma v\rangle
$$

$$
\Gamma(T_f)\sim H(T_f)
$$

**In plain language:** Particle reactions maintain thermal equilibrium when they occur much faster than the Universe expands. If the reaction rate drops below the expansion rate, the species can decouple or freeze out. Equating the characteristic rates provides an estimate of the freeze-out temperature, not an exact transition criterion.

### 6.6. Boltzmann equation for annihilating thermal relics

**For a self-annihilating species interacting with a thermal bath, under the usual kinetic-equilibrium and detailed-balance assumptions:**

$$
\dot n+3Hn
=-\langle\sigma v\rangle
(n^2-n_{\mathrm{eq}}^2)
$$

**In plain language:** The particle density decreases through expansion and changes through annihilation and inverse production reactions. This equation can predict the surviving abundance of a thermal relic, such as a hypothetical particle dark matter species.

### 6.7. Effective number of relativistic neutrino species

**After electron–positron annihilation, while the relevant neutrino-like species are relativistic:**

$$
u_r=u_\gamma
\left[
1+\frac78\left(\frac4{11}\right)^{4/3}N_{\mathrm{eff}}
\right]
$$

**In plain language:** Relativistic neutrinos and any other radiation-like species contribute to the total radiation density in addition to photons. The effective number of relativistic species parametrizes their contribution, including departures from the simplest instantaneous-decoupling approximation.

### 6.8. Neutron-to-proton equilibrium ratio

**At high temperature, when weak reactions maintain chemical equilibrium and the relevant chemical potentials are negligible:**

$$
\frac{n_n}{n_p}\simeq
\exp\left[-\frac{(m_n-m_p)c^2}{k_BT}\right]
$$

**In plain language:** In the early Universe, weak interactions interconvert neutrons and protons. Because neutrons are heavier, cooling favors protons. Once these reactions freeze out, neutron decay and residual reactions further modify the ratio.

### 6.9. Primordial helium abundance

**If nearly all surviving neutrons are incorporated into helium-4, neglecting small mass differences:**

$$
Y_p\simeq\frac{2(n_n/n_p)}{1+n_n/n_p}
$$

**In plain language:** Since a helium-4 nucleus contains two neutrons and two protons, the surviving neutron-to-proton ratio at nucleosynthesis approximately determines the primordial helium mass fraction. Precise predictions require a nuclear reaction network.

### 6.10. Baryon-to-photon ratio

$$
\eta_b=\frac{n_b}{n_\gamma}
$$

**In plain language:** The baryon-to-photon ratio measures the abundance of ordinary matter relative to cosmic photons. It determines reaction rates during primordial nucleosynthesis and affects the properties of the cosmic microwave background. It remains constant in epochs of conserved baryon number and photon number per comoving volume.

## 7. Recombination, cosmic microwave background and baryon acoustic oscillations

### 7.1. Planck blackbody spectrum

**Spectral radiance per unit frequency:**

$$
B_\nu(T)=\frac{2h\nu^3}{c^2}
\frac{1}{e^{h\nu/(k_BT)}-1}
$$

**In plain language:** Thermal radiation has a characteristic distribution of intensity over frequency that depends on temperature. The average cosmic microwave background spectrum is very close to a blackbody curve.

### 7.2. Saha ionization equation

**For a pure hydrogen gas in thermodynamic equilibrium, neglecting excited atomic states and using the usual ground-state degeneracy factors:**

$$
\frac{n_en_p}{n_{\mathrm{H^0}}}
=\left(\frac{m_ek_BT}{2\pi\hbar^2}\right)^{3/2}
e^{-E_{\mathrm{ion}}/(k_BT)}
$$

**With hydrogen ionization fraction $x_e=n_e/n_{\mathrm H}$ and $n_e=n_p$:**

$$
\frac{x_e^2}{1-x_e}
=\frac{1}{n_{\mathrm H}}
\left(\frac{m_ek_BT}{2\pi\hbar^2}\right)^{3/2}
e^{-E_{\mathrm{ion}}/(k_BT)}
$$

**In plain language:** At high temperature, hydrogen remains predominantly ionized. As the Universe cools, electrons and protons increasingly combine into neutral atoms. This equation estimates the ionization fraction in equilibrium; actual cosmological recombination requires nonequilibrium atomic kinetics.

### 7.3. Photon scattering rate and mean free path

**For Thomson scattering by free electrons:**

$$
\Gamma_\gamma=n_e\sigma_Tc
$$

$$
\ell_\gamma=\frac{1}{n_e\sigma_T}
$$

**In plain language:** Before recombination, photons repeatedly scatter from free electrons and cannot travel very far without interacting. As the free-electron density falls, the photon mean free path increases and the Universe becomes transparent to radiation.

### 7.4. Thomson optical depth

**From the present to redshift $z$:**

$$
\tau(z)=c\sigma_T\int_0^z
\frac{n_e(z')}{(1+z')H(z')}\,dz'
$$

$$
P_{\mathrm{unscattered}}=e^{-\tau(z)}
$$

**In plain language:** Optical depth measures the accumulated probability of scattering along a photon's path. The factor $e^{-\tau}$ gives the probability that a photon travels through that interval without Thomson scattering.

### 7.5. Visibility function

**Using conformal time $\eta$, with optical depth measured from $\eta$ to the present:**

$$
g_{\mathrm{vis}}(\eta)
=-\frac{d\tau}{d\eta}e^{-\tau(\eta)}
$$

**In plain language:** The visibility function gives the probability distribution of the conformal time at which a photon last scattered before reaching the observer. Its main peak corresponds to the epoch of last scattering, which is not an infinitely thin or instantaneous event.

### 7.6. Sound speed of the photon–baryon fluid

**In the tight-coupling approximation before photon decoupling:**

$$
R_b(a)=\frac{3\rho_b(a)}{4\rho_\gamma(a)}
$$

$$
c_s(a)=\frac{c}{\sqrt{3(1+R_b(a))}}
$$

**In plain language:** Photons and baryons behave approximately as a coupled fluid in the early Universe. Radiation provides pressure while baryons add inertia. A larger baryon contribution therefore reduces the sound speed.

### 7.7. Comoving sound horizon

$$
r_s(z)=\int_z^\infty\frac{c_s(z')}{H(z')}\,dz'
$$

**In plain language:** The sound horizon is the maximum comoving distance an acoustic wave could have traveled in the early photon–baryon fluid by a given epoch, assuming the integral begins at the modeled hot Big Bang. At photon last scattering it sets an important CMB scale; at baryon drag it sets the characteristic baryon acoustic oscillation scale.

### 7.8. Angular size of the acoustic horizon

$$
\theta_{\ast}=\frac{r_s(z_{\ast})}{D_M(z_{\ast})}
$$

$$
\ell_A=\frac{\pi}{\theta_*}
$$

**In plain language:** The angular size of the sound horizon at last scattering depends on both its physical history and the distance to the emitting plasma. The corresponding angular multipole scale helps determine the spacing of the CMB acoustic peaks. Individual peak positions also depend on detailed plasma physics.

### 7.9. Baryon acoustic oscillation (BAO) distance measures

**With $r_d=r_s(z_d)$, the comoving sound horizon at the baryon drag epoch:**

$$
\theta_{\mathrm{BAO}}\simeq\frac{r_d}{D_M(z)}
$$

$$
\Delta z_{\mathrm{BAO}}\simeq\frac{H(z)r_d}{c}
$$

$$
D_V(z)=
\left[D_M^2(z)\frac{cz}{H(z)}\right]^{1/3}
$$

**In plain language:** Acoustic waves in the early plasma left a characteristic comoving separation in the distribution of matter. By measuring this preferred separation across the sky and along the line of sight, astronomers can constrain cosmic distances and the expansion rate. The volume-averaged distance $D_V$ is useful for approximately isotropic BAO measurements.

### 7.10. CMB temperature anisotropies and angular power spectrum

$$
\frac{\Delta T(\hat{\mathbf n})}{\bar T}
=\sum_{\ell=0}^\infty\sum_{m=-\ell}^{\ell}
a_{\ell m}Y_{\ell m}(\hat{\mathbf n})
$$

$$
C_\ell=\frac{1}{2\ell+1}
\sum_{m=-\ell}^{\ell}\langle|a_{\ell m}|^2\rangle
$$

**In plain language:** Temperature variations across the microwave sky can be decomposed into angular patterns of different sizes. The angular power spectrum measures their average strength at each angular scale. Low multipoles describe broad patterns and high multipoles describe smaller patterns.

### 7.11. Cosmic variance

**For an ideal full-sky measurement of a Gaussian statistically isotropic field without instrumental noise:**

$$
\frac{\Delta C_\ell}{C_\ell}
=\sqrt{\frac{2}{2\ell+1}}
$$

**In plain language:** We observe only one realization of the Universe, so even a perfect measurement of the entire sky has statistical uncertainty. This uncertainty is largest on the largest angular scales, where there are few independent modes.

### 7.12. Ordinary Sachs–Wolfe effect

**In the large-scale, adiabatic, matter-dominated limit at last scattering, with negligible anisotropic stress and Newtonian potential $\Phi$:**

$$
\left(\frac{\Delta T}{T}\right)_{\mathrm{SW}}
\simeq\frac{\Phi_*}{3c^2}
$$

**In plain language:** On sufficiently large scales, gravitational potential fluctuations alter the radiation temperature observed today. The ordinary Sachs–Wolfe contribution combines the gravitational redshift of photons with the intrinsic temperature perturbation at emission. Other effects must be included for a full description of CMB anisotropies.

## 8. Inflation and primordial perturbations

Inflation is a proposed framework for a period of accelerated expansion in the early Universe. The following equations describe conventional single-field inflation with a canonical scalar field in general relativity. They are model-dependent rather than established laws applying to every possible early-Universe scenario.

**Unit convention for this section only:** Natural units are used, with $c=\hbar=1$. Here energy densities (not SI mass-equivalent densities) are denoted by $\rho_\phi$, and the reduced Planck mass is $M_{\mathrm{Pl}}=1/\sqrt{8\pi G}$.

### 8.1. Energy density and pressure of a homogeneous scalar field

$$
\rho_\phi=\frac12\dot\phi^2+V(\phi)
$$

$$
p_\phi=\frac12\dot\phi^2-V(\phi)
$$

**In plain language:** A homogeneous scalar field has kinetic and potential energy. If its potential energy dominates, it has a large negative pressure that can drive accelerated cosmic expansion.

### 8.2. Scalar-field equation of motion

$$
\ddot\phi+3H\dot\phi+\frac{dV}{d\phi}=0
$$

**In plain language:** The inflaton evolves under the slope of its potential while cosmic expansion introduces a damping term proportional to the Hubble parameter.

### 8.3. Friedmann equation during scalar-field inflation

**For a spatially flat Universe dominated by the scalar field:**

$$
H^2=\frac{1}{3M_{\mathrm{Pl}}^2}
\left(\frac12\dot\phi^2+V(\phi)\right)
$$

$$
\dot H=-\frac{\dot\phi^2}{2M_{\mathrm{Pl}}^2}
$$

**In plain language:** The energy of the scalar field determines the expansion rate, while its kinetic energy determines how quickly that rate decreases in this inflationary model.

### 8.4. Condition for inflation

**During expansion, $H>0$:**

$$
\epsilon_H=-\frac{\dot H}{H^2}
$$

$$
\epsilon_H\lt 1
\quad\Longleftrightarrow\quad
\ddot a>0
$$

**When the scalar field dominates a spatially flat Universe:**

$$
\dot\phi^2\lt V(\phi)
$$

**In plain language:** Inflation occurs when the expansion accelerates, which is equivalent to a shrinking comoving Hubble radius during expansion. In the canonical scalar-field model, this requires potential energy to dominate sufficiently over kinetic energy.

### 8.5. Slow-roll parameters

$$
\epsilon_V=\frac{M_{\mathrm{Pl}}^2}{2}
\left(\frac{V_{,\phi}}{V}\right)^2
$$

$$
\eta_V=M_{\mathrm{Pl}}^2\frac{V_{,\phi\phi}}{V}
$$

**In plain language:** The slow-roll parameters measure the steepness and curvature of the inflationary potential. When both are small in magnitude and the field is on the slow-roll attractor, the scalar field evolves slowly and its potential energy can sustain accelerated expansion.

### 8.6. Slow-roll equations

**In the slow-roll approximation:**

$$
3H\dot\phi\simeq-V_{,\phi}
$$

$$
H^2\simeq\frac{V}{3M_{\mathrm{Pl}}^2}
$$

**In plain language:** If the field acceleration and kinetic energy are sufficiently small, cosmic damping approximately balances the potential slope, and the expansion rate is determined mainly by the potential energy.

### 8.7. Number of inflationary e-folds

$$
N=\ln\left(\frac{a_f}{a_i}\right)
=\int_{t_i}^{t_f}H(t)\,dt
$$

**For monotonic slow roll:**

$$
N\simeq\frac{1}{M_{\mathrm{Pl}}^2}
\int_{\phi_f}^{\phi_i}\frac{V}{V_{,\phi}}\,d\phi
$$

**In plain language:** The number of e-folds measures how much the scale factor multiplies during inflation: each e-fold multiplies it by the mathematical constant $e$. Its value depends on the inflationary potential and the evolution of the field.

### 8.8. Primordial curvature power spectrum

**In the leading-order canonical single-field slow-roll approximation, evaluated near horizon exit for the mode $k=aH$:**

$$
\mathcal P_{\mathcal R}(k)
\simeq\frac{H^2}{8\pi^2M_{\mathrm{Pl}}^2\epsilon_H}
\simeq\frac{V}{24\pi^2M_{\mathrm{Pl}}^4\epsilon_V}
$$

**Phenomenological power-law form:**

$$
\mathcal P_{\mathcal R}(k)
=A_s\left(\frac{k}{k_*}\right)^{n_s-1}
$$

**In plain language:** Quantum fluctuations of an inflationary field can generate primordial curvature perturbations. Their spectrum is described by an amplitude and a spectral index, which characterize the initial fluctuations from which later cosmic structures may grow.

### 8.9. Scalar spectral index

$$
n_s-1=\frac{d\ln\mathcal P_{\mathcal R}}{d\ln k}
$$

**At leading slow-roll order:**

$$
n_s-1\simeq-6\epsilon_V+2\eta_V
$$

**In plain language:** The spectral index measures how the strength of primordial curvature fluctuations depends on wavelength. A value of one corresponds to a scale-invariant dimensionless curvature spectrum.

### 8.10. Primordial gravitational waves and tensor-to-scalar ratio

**For canonical single-field slow-roll inflation:**

$$
\mathcal P_t(k)\simeq
\frac{2H^2}{\pi^2M_{\mathrm{Pl}}^2}
$$

$$
r=\frac{\mathcal P_t}{\mathcal P_{\mathcal R}}
\simeq16\epsilon_V
$$

$$
n_t\simeq-2\epsilon_H\simeq-\frac r8
$$

**In plain language:** Inflation can also generate fluctuations of spacetime itself, called primordial tensor perturbations or gravitational waves. The tensor-to-scalar ratio measures their strength relative to primordial curvature perturbations. The last relation is a leading-order consistency relation specific to conventional single-field slow-roll inflation.

## 9. Gravitational perturbations and large-scale structure

The following equations describe how initially small departures from homogeneity evolve. SI units are used again. The Newtonian fluid equations apply on scales well inside the Hubble radius where peculiar velocities are nonrelativistic and gravitational potentials are weak. General relativistic perturbation theory is required on sufficiently large scales.

### 9.1. Density contrast

$$
\delta(\mathbf x,t)=
\frac{\rho(\mathbf x,t)-\bar\rho(t)}{\bar\rho(t)}
$$

**In plain language:** The density contrast measures how much denser or less dense a region is than the cosmic mean. Positive values identify overdense regions and negative values identify underdense regions.

### 9.2. Scalar perturbations of the FLRW metric

**In the spatially flat background and Newtonian gauge:**

$$
ds^2=
-\left(1+\frac{2\Psi}{c^2}\right)c^2dt^2
+a^2(t)\left(1-\frac{2\Phi}{c^2}\right)d\mathbf x^2
$$

**When scalar anisotropic stress is negligible in general relativity:**

$$
\Phi=\Psi
$$

**In plain language:** Departures from homogeneous cosmic geometry can be represented by perturbations of the temporal and spatial parts of the metric. These gravitational potentials affect the motion of matter, light propagation and the microwave background. They are equal when anisotropic stress can be neglected under the stated assumptions.

### 9.3. Cosmological continuity equation for matter

**For a nonrelativistic fluid with peculiar physical velocity $\mathbf v$, using comoving spatial coordinates:**

$$
\dot\delta+\frac1a
\nabla_{\mathbf x}\cdot[(1+\delta)\mathbf v]=0
$$

**Linearized form:**

$$
\dot\delta+\frac1a\nabla_{\mathbf x}\cdot\mathbf v=0
$$

**In plain language:** Matter density increases where peculiar flows converge and decreases where they diverge. The scale factor converts between comoving coordinate gradients and physical distances.

### 9.4. Cosmological Euler equation

**For a perfect, nonrelativistic fluid:**

$$
\dot{\mathbf v}+H\mathbf v
+\frac1a(\mathbf v\cdot\nabla_{\mathbf x})\mathbf v
=-\frac1a\nabla_{\mathbf x}\Psi
-\frac{\nabla_{\mathbf x}p}{a\rho}
$$

**In plain language:** Peculiar velocities evolve under gravity, pressure gradients and nonlinear flow. Cosmic expansion damps peculiar motion. In the cold pressureless limit, the pressure-gradient term can be neglected.

### 9.5. Cosmological Poisson equation

**In the weak-field subhorizon approximation:**

$$
\nabla_{\mathbf x}^2\Psi
=4\pi Ga^2\bar\rho_m\delta_m
$$

**In plain language:** Deviations from the average matter density generate gravitational potential fluctuations that attract matter toward overdense regions and help form cosmic structures.

### 9.6. Linear density perturbation equation

**For a self-gravitating nonrelativistic fluid dominating the clustering density, with linear pressure perturbation $\delta p=c_s^2\bar\rho\,\delta$:**

$$
\ddot\delta_k+2H\dot\delta_k
+\left(\frac{c_s^2k^2}{a^2}-4\pi G\bar\rho\right)
\delta_k=0
$$

**In plain language:** The growth of a density perturbation is a competition between gravitational attraction, pressure support and cosmic expansion. Pressure opposes compression, while gravity amplifies overdensities.

### 9.7. Jeans instability

**Instantaneous comoving Jeans wave number in the same fluid approximation:**

$$
k_J=\frac{a\sqrt{4\pi G\bar\rho}}{c_s}
$$

$$
\lambda_{J,\mathrm{phys}}=\frac{2\pi a}{k_J}
=c_s\sqrt{\frac{\pi}{G\bar\rho}}
$$

**In plain language:** The Jeans scale separates wavelengths for which pressure can resist self-gravity from those for which gravity can overcome pressure in this model. Expansion also affects the growth rate. The criterion requires a fluid sound speed and does not directly describe all collisionless species.

### 9.8. Linear growth factor of pressureless matter

**In general relativity on subhorizon scales, with other components effectively smooth and negligible pressure:**

$$
\delta_m(\mathbf k,a)=D(a)\delta_{\mathrm{ini}}(\mathbf k)
$$

$$
\ddot D+2H\dot D-4\pi G\bar\rho_mD=0
$$

**Equivalently, writing derivatives explicitly with respect to $a$:**

$$
\frac{d^2D}{da^2}
+\left(\frac3a+\frac{1}{H}\frac{dH}{da}\right)
\frac{dD}{da}
-\frac{3\Omega_m(a)}{2a^2}D=0
$$

**In plain language:** When growth is scale independent, the growth factor describes how the amplitude of matter density perturbations changes over time. Gravity amplifies overdensities, while the expansion rate limits their growth.

### 9.9. Matter growth rate

$$
f(a)=\frac{d\ln D}{d\ln a}
$$

**For a spatially flat cold-dark-matter plus cosmological-constant model over commonly used late-time regimes:**

$$
f(a)\simeq\Omega_m(a)^{0.55}
$$

**In plain language:** The growth rate measures the fractional increase in density fluctuations per fractional increase in the scale factor. The power-law approximation is useful in standard late-time cosmology but is not exact or universal.

### 9.10. Matter power spectrum

**For a statistically homogeneous and isotropic density contrast, with Fourier convention $\delta(\mathbf k)=\int d^3x\,e^{-i\mathbf k\cdot\mathbf x}\delta(\mathbf x)$:**

$$
\langle\delta(\mathbf k)\delta^*(\mathbf k')\rangle
=(2\pi)^3\delta_D^{(3)}(\mathbf k-\mathbf k')P_m(k)
$$

$$
\Delta_m^2(k)=\frac{k^3P_m(k)}{2\pi^2}
$$

**In plain language:** The matter power spectrum measures the statistical strength of density fluctuations at different spatial wavelengths. The dimensionless spectrum gives the contribution to density variance per logarithmic interval in wave number.

### 9.11. Transfer function and linear evolution

**With scale-independent growth and a suitably defined primordial matter-density spectrum:**

$$
P_m(k,a)=D^2(a)T_m^2(k)P_{\mathrm{ini}}(k)
$$

**In plain language:** Initially generated fluctuations are modified by physical processes such as the radiation-to-matter transition, horizon entry and acoustic oscillations. The transfer function describes this scale-dependent processing, while the growth factor describes subsequent scale-independent evolution. The normalization of the initial spectrum and transfer function must be defined consistently.

### 9.12. Two-point matter correlation function

$$
\xi_m(r)=
\langle\delta(\mathbf x)\delta(\mathbf x+\mathbf r)\rangle
$$

**For an isotropic three-dimensional field:**

$$
\xi_m(r)=\frac{1}{2\pi^2}\int_0^\infty
k^2P_m(k)\frac{\sin(kr)}{kr}\,dk
$$

**In plain language:** The correlation function measures whether matter densities at two locations separated by a given distance tend to be similar. It contains the same two-point statistical information as the power spectrum.

### 9.13. Smoothed matter variance and sigma-eight

**Using a spherical top-hat filter of comoving radius $R$:**

$$
W(x)=3\frac{\sin x-x\cos x}{x^3}
$$

$$
\sigma_R^2(a)=\frac{1}{2\pi^2}
\int_0^\infty k^2P_m(k,a)|W(kR)|^2\,dk
$$

$$
\sigma_8(a)=\sigma_R(a),\qquad R=8h^{-1}\,\mathrm{Mpc}
$$

$$
H_0=100h\,\mathrm{km\,s^{-1}\,Mpc^{-1}}
$$

**In plain language:** Smoothed variance measures the typical strength of matter density fluctuations within a specified scale. Sigma-eight refers to the root-mean-square linear matter contrast in spheres of comoving radius eight inverse-$h$ megaparsecs.

### 9.14. Redshift-space distortions (Kaiser approximation)

**For linear scales, a galaxy bias $b_g$, and cosine $\mu_k$ of the angle to the line of sight:**

$$
P_g^{(s)}(k,\mu_k)
=(b_g+f\mu_k^2)^2P_m(k)
$$

**In plain language:** Galaxies' peculiar velocities affect their observed redshifts and distort the apparent clustering pattern along the line of sight. These anisotropies can be used to measure the growth of gravitational structures, commonly through the combination $f\sigma_8$.

## 10. Dark matter halos and nonlinear structure formation

### 10.1. Collisionless Boltzmann equation and cosmological particle dynamics

**For collisionless particles of mass $m$ in the Newtonian subhorizon limit, with canonical momentum $\mathbf p_c=ma^2\dot{\mathbf x}$:**

$$
\dot{\mathbf x}=\frac{\mathbf p_c}{ma^2}
$$

$$
\dot{\mathbf p}_c=-m\nabla_{\mathbf x}\Psi
$$

$$
\frac{\partial f}{\partial t}
+\frac{\mathbf p_c}{ma^2}\cdot\nabla_{\mathbf x}f
-m\nabla_{\mathbf x}\Psi\cdot\nabla_{\mathbf p_c}f=0
$$

**In plain language:** Collisionless dark matter moves under its self-consistent gravitational potential. Its phase-space distribution evolves through gravitational motion without ordinary particle collisions. Coupling this equation to the Poisson equation is a starting point for numerical structure formation simulations.

### 10.2. Circular orbital velocity

**In a spherically symmetric Newtonian mass distribution:**

$$
v_c(r)=\sqrt{\frac{GM(\lt r)}{r}}
$$

**In plain language:** The speed needed to maintain a circular orbit depends on the total enclosed mass and orbital radius. Galaxy rotation curves can therefore provide evidence for mass that is not directly traced by luminous matter.

### 10.3. Virial theorem

**For a stationary or suitably time-averaged isolated gravitationally bound system with negligible surface terms:**

$$
2\langle K_{\mathrm{kin}}\rangle
+\langle W_{\mathrm{grav}}\rangle=0
$$

**In plain language:** In a gravitationally bound system in virial equilibrium, the average kinetic energy is half the magnitude of the gravitational potential energy. This helps estimate masses of galaxy clusters and dark matter halos.

### 10.4. Spherical-collapse threshold

**For the idealized Einstein–de Sitter spherical-collapse model:**

$$
\delta_c=\frac{3}{20}(12\pi)^{2/3}\simeq1.686
$$

**In plain language:** An exactly spherical pressureless overdensity collapses when its linearly extrapolated density contrast reaches a characteristic value. This threshold is widely used as an approximation in analytical models of halo formation, with corrections for other cosmologies and nonspherical collapse.

### 10.5. Spherical-overdensity halo mass

$$
M_\Delta=\frac{4\pi}{3}\Delta
\rho_{\mathrm{ref}}(z)R_\Delta^3
$$

**In plain language:** A halo radius can be defined as the radius within which its mean density is a specified multiple of a reference density, such as the critical or mean matter density. The corresponding mass depends on the chosen convention.

### 10.6. Navarro–Frenk–White (NFW) density profile

$$
\rho_{\mathrm{NFW}}(r)=
\frac{\rho_s}{(r/r_s)(1+r/r_s)^2}
$$

$$
M(\lt r)=4\pi\rho_s r_s^3
\left[\ln(1+x)-\frac{x}{1+x}\right],
\qquad x=\frac r{r_s}
$$

**In plain language:** The NFW profile is a widely used empirical description of dark matter halos in cold-dark-matter simulations. It has a relatively shallow inner density cusp and declines more steeply at large radii. Real halos can differ because of baryonic processes, alternative dark matter physics and departures from spherical symmetry.

### 10.7. Halo concentration

$$
c_\Delta=\frac{R_\Delta}{r_s}
$$

**In plain language:** The concentration parameter compares a halo's outer reference radius with its characteristic inner scale radius. It describes how centrally concentrated the halo is under the adopted profile and mass definition.

## 11. Gravitational lensing and gravitational waves

### 11.1. Weak-field gravitational deflection by a point mass

**For a light ray passing a point mass at impact parameter $b$, in the weak-deflection limit:**

$$
\hat\alpha=\frac{4GM}{c^2b}
$$

**In plain language:** Gravity bends light. The deflection becomes stronger for a larger mass or for a light ray passing closer to it.

### 11.2. Thin-lens equation

$$
\boldsymbol\beta=\boldsymbol\theta-
\frac{D_{ls}}{D_s}\hat{\boldsymbol\alpha}(\boldsymbol\theta)
$$

**In plain language:** Gravitational lensing shifts the apparent position of a source relative to its true unlensed direction. The shift depends on the deflection angle and the angular diameter distances between observer, lens and source.

### 11.3. Einstein angular radius

**For a point-mass lens with perfect source–lens alignment:**

$$
\theta_E=\sqrt{\frac{4GM}{c^2}
\frac{D_{ls}}{D_lD_s}}
$$

**In plain language:** A perfectly aligned point-mass lens can stretch the image of a background source into an Einstein ring. Its angular radius depends on the lens mass and the observer–lens–source geometry.

### 11.4. Critical surface density and lensing convergence

**For one thin lens plane:**

$$
\Sigma_{\mathrm{crit}}=\frac{c^2}{4\pi G}
\frac{D_s}{D_lD_{ls}}
$$

$$
\kappa_{\mathrm{lens}}=\frac{\Sigma}{\Sigma_{\mathrm{crit}}}
$$

**In plain language:** Lensing convergence measures the projected mass density relative to the critical surface density determined by the lensing geometry. It describes gravitational focusing and contributes to image magnification.

### 11.5. Weak cosmological lensing convergence

**For a spatially flat Universe, a source at comoving distance $\chi_s$, and the weak-lensing Born and subhorizon approximations:**

$$
\kappa_{\mathrm{lens}}(\hat{\mathbf n})
=\frac{3H_0^2\Omega_{m,0}}{2c^2}
\int_0^{\chi_s}
\frac{\chi(\chi_s-\chi)}{\chi_sa(\chi)}
\delta_m(\chi\hat{\mathbf n},\chi)\,d\chi
$$

**In plain language:** The observed shapes and brightnesses of distant galaxies are affected by matter distributed along the entire light path. Weak lensing can therefore map cosmic matter, including dark matter, statistically through gravitational distortions.

### 11.6. Cosmological gravitational-wave equation

**For source-free tensor perturbations in a spatially flat FLRW background in general relativity, with negligible anisotropic stress:**

$$
\ddot h_k+3H\dot h_k+\frac{c^2k^2}{a^2}h_k=0
$$

**In plain language:** Gravitational waves propagate through expanding spacetime at the speed of light in general relativity. The expansion redshifts their wavelengths and affects their amplitudes. Both independent tensor polarizations obey this equation in the stated limit.

### 11.7. Cosmological redshift of gravitational waves

$$
f_{\mathrm{obs}}=\frac{f_{\mathrm{em}}}{1+z}
$$

**In plain language:** Like electromagnetic waves, gravitational waves are stretched by cosmic expansion. Their observed frequency is lower than the emitted frequency by a factor of one plus the cosmological redshift.

## Glossary of frequently used symbols

Symbols reused in different contexts are defined locally. In particular, $r$ may denote a radial coordinate or a tensor-to-scalar ratio, and $\eta$ denotes conformal time unless specified otherwise. The symbol $h$ denotes Planck’s constant in quantum equations and the dimensionless Hubble parameter in the unit $h^{-1}$ Mpc.

| Symbol | Meaning |
| --- | --- |
| $c$ | Speed of light |
| $G$ | Newtonian gravitational constant |
| $g_{\mu\nu}$ | Spacetime metric tensor |
| $R_{\mu\nu},R$ | Ricci tensor and Ricci scalar |
| $T_{\mu\nu}$ | Stress-energy tensor |
| $\Lambda$ | Cosmological constant |
| $\Gamma^\mu_{\alpha\beta}$ | Christoffel symbols |
| $a(t)$ | Cosmic scale factor |
| $t,t_0$ | Cosmic time and present cosmic time |
| $H,H_0$ | Hubble parameter and present Hubble constant |
| $K$ | Spatial curvature parameter, inverse length squared |
| $\rho,p$ | Mass-equivalent energy density and pressure (SI convention) |
| $w$ | Equation-of-state parameter |
| $q$ | Deceleration parameter |
| $\rho_{\mathrm{crit}}$ | Critical mass-equivalent density |
| $\Omega_i,\Omega_K$ | Component density parameters and curvature parameter |
| $z$ | Cosmological redshift |
| $\chi$ | Radial comoving distance |
| $\eta$ | Conformal time |
| $D_C,D_M,D_A,D_L$ | Line-of-sight comoving, transverse comoving, angular diameter and luminosity distances |
| $R_H,r_H$ | Physical and comoving Hubble radii |
| $\lambda$ | Wavelength, or affine geodesic parameter where specified |
| $L,F_{\mathrm{obs}}$ | Intrinsic luminosity and observed flux |
| $m,M$ | Apparent and absolute magnitude where specified |
| $k_B,h,\hbar$ | Boltzmann constant, Planck constant, reduced Planck constant |
| $g_*,g_{*s}$ | Effective relativistic energy and entropy degrees of freedom |
| $T_\gamma$ | Photon temperature |
| $n_b,n_\gamma,n_e$ | Baryon, photon and free-electron number densities |
| $\sigma_T$ | Thomson scattering cross section |
| $\Gamma$ | Reaction or scattering rate |
| $\tau$ | Optical depth |
| $c_s$ | Physical sound speed |
| $r_s,r_d$ | Comoving sound horizon and sound horizon at baryon drag |
| $z_*,z_d$ | Last-scattering redshift and baryon-drag redshift |
| $C_\ell$ | Angular power spectrum |
| $\phi,V(\phi)$ | Inflationary scalar field and potential |
| $M_{\mathrm{Pl}}$ | Reduced Planck mass (in natural units) |
| $\epsilon_H,\epsilon_V,\eta_V$ | Inflationary evolution and slow-roll parameters |
| $N$ | Number of e-folds |
| $\mathcal P_{\mathcal R},\mathcal P_t$ | Dimensionless primordial scalar and tensor power spectra |
| $A_s,n_s,n_t,r$ | Scalar amplitude, scalar tilt, tensor tilt, tensor-to-scalar ratio |
| $\delta,\delta_m$ | Density contrast and matter density contrast |
| $\Phi,\Psi$ | Scalar gravitational potentials |
| $\mathbf v$ | Peculiar physical velocity |
| $k$ | Comoving wave number |
| $D(a),f(a)$ | Linear growth factor and logarithmic growth rate |
| $P_m(k)$ | Matter power spectrum |
| $\xi_m$ | Matter correlation function |
| $\sigma_8$ | Linear root-mean-square matter fluctuation amplitude on the specified scale |
| $R_\Delta,M_\Delta,c_\Delta$ | Halo reference radius, mass and concentration |
| $\Sigma,\Sigma_{\mathrm{crit}}$ | Projected mass density and critical lensing surface density |
| $\kappa_{\mathrm{lens}}$ | Gravitational lensing convergence |
| $h_k$ | Gravitational-wave tensor mode amplitude |

## References for further study

- Particle Data Group, [Big-Bang Cosmology](https://pdg.lbl.gov/2024/reviews/rpp2024-rev-bbang-cosmology.pdf), Review of Particle Physics (2024). Background cosmology and the thermal history of the Universe.
- Particle Data Group, [Inflation](https://pdg.lbl.gov/2024/reviews/rpp2024-rev-inflation.pdf), Review of Particle Physics (2024). Scalar-field inflation and primordial perturbations.
- Particle Data Group, [Big Bang Nucleosynthesis](https://pdg.lbl.gov/2024/reviews/rpp2024-rev-bbang-nucleosynthesis.pdf), Review of Particle Physics (2024). Primordial element abundances and early-Universe particle processes.
- Particle Data Group, [Cosmological Parameters](https://pdg.lbl.gov/2024/reviews/rpp2024-rev-cosmological-parameters.pdf), Review of Particle Physics (2024). Standard cosmology and observational parameters.
- Particle Data Group, [Cosmic Microwave Background](https://pdg.lbl.gov/2024/reviews/rpp2024-rev-cosmic-microwave-background.pdf), Review of Particle Physics (2024). CMB spectra, anisotropies and cosmological observables.
- David W. Hogg, [Distance Measures in Cosmology](https://arxiv.org/abs/astro-ph/9905116) (1999, revised 2000). Cosmological distance conventions and relationships.
- David Tong, [Lectures on Cosmology](https://www.davidtong.org/teaching/cosmology/). Expansion, thermal history and structure formation.
- J. F. Navarro, C. S. Frenk and S. D. M. White, [A Universal Density Profile from Hierarchical Clustering](https://arxiv.org/abs/astro-ph/9611107) (1997). Dark matter halo density profiles.
- M. Bartelmann and P. Schneider, [Weak Gravitational Lensing](https://arxiv.org/abs/astro-ph/9912508) (2001). Cosmological lensing theory and applications.

**Key takeaway:** The Einstein and Friedmann equations, together with the continuity equation and equations of state, govern the homogeneous cosmological background. Perturbation theory, statistical descriptions of fluctuations, and radiation and matter dynamics extend this framework to the observable Universe, from the cosmic microwave background to galaxies and large-scale structure.
