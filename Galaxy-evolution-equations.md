# Galaxy Formation and Evolution — Main Equations

A reference to the principal equations of galaxy formation and evolution, from cosmological structure growth and dark matter halos to the baryon cycle, the interstellar medium, stellar feedback, active galactic nuclei, galaxy interactions and population statistics. Each entry gives the equation and its physical interpretation in plain English.

## Conventions

- SI units are assumed unless explicitly stated. Astronomical masses, sizes and times are also commonly given in solar masses ($M_{\odot}$), parsecs (pc), kiloparsecs (kpc), megaparsecs (Mpc) and years (yr).
- $G$ is the gravitational constant, $c$ the speed of light, $k_B$ the Boltzmann constant and $m_p$ the proton mass.
- $M_h$ is halo mass, $M_g$ is a specified gas mass, $M_{\star}$ is surviving stellar mass including remnants unless stated otherwise, and $\psi$ is the stellar birth mass formed per unit time (SFR).
- $Z$ is metallicity, $\mathcal{R}$ is the stellar mass return fraction, and $\eta$ is the outflow mass-loading factor, unless locally defined differently.
- Physical densities and radii are used unless identified as comoving. Cosmic mass functions and population densities are generally per comoving volume.
- Several symbols have chapter-specific meanings, especially $\lambda$, $\sigma$, $\Phi$, $\alpha$, $\epsilon$, $R$ and $\mu$.
- Distinguish exact conservation laws and definitions from approximations, analytic idealizations and empirically calibrated prescriptions. Numerical coefficients in empirical relations are not universal laws. Galaxy evolution combines processes across scales, many of which remain uncertain.

## Contents

1. Cosmological framework and large-scale structure
2. Dark matter halos and galaxy assembly
3. Gravitational dynamics of galaxies
4. Galactic disks, bulges and structural evolution
5. Gas hydrodynamics, cooling and accretion
6. Interstellar medium and star formation
7. Galaxy baryon cycle and star formation histories
8. Chemical evolution, metals and dust
9. Stellar feedback, winds and quenching
10. Supermassive black holes and active galactic nuclei
11. Mergers, tidal interactions and galaxy environments
12. Stellar populations, radiation and observable galaxy properties
13. Galaxy populations, scaling relations and cosmic evolution
14. Galaxy evolution simulations and numerical models

## 1. Cosmological framework and large-scale structure

### 1.1. Cosmological redshift

$$
1+z=\frac{a(t_0)}{a(t_{\mathrm{em}})}
$$

The present scale factor is conventionally normalized to one.

**In plain language:** Light emitted when the Universe was smaller stretches as space expands. Redshift determines the scale factor at the time of emission.

### 1.2. Expansion rate

$$
H=\frac{\dot a}{a}
$$

$$
H^2(z)=H_0^2[\Omega_{r,0}(1+z)^4+\Omega_{m,0}(1+z)^3+\Omega_{k,0}(1+z)^2+\Omega_{\Lambda,0}]
$$

**In plain language:** In a Lambda-CDM cosmology, the expansion rate depends on radiation, matter, spatial curvature and the cosmological constant. This sets the time available for galaxies to grow.

### 1.3. Cosmic time and lookback time

$$
\frac{dt}{dz}=-\frac{1}{(1+z)H(z)}
$$

$$
t_{\mathrm{lookback}}(z)=\int_0^z\frac{dz'}{(1+z')H(z')}
$$

**In plain language:** Redshift can be converted into a cosmic time interval once the expansion history is known.

### 1.4. Critical density and mean matter density

$$
\rho_{\mathrm{crit}}(z)=\frac{3H^2(z)}{8\pi G}
$$

$$
\bar\rho_m(z)=\Omega_{m,0}\rho_{\mathrm{crit},0}(1+z)^3
$$

**In plain language:** The critical density supplies a reference density for defining dark matter halos. The cosmic mean matter density decreases as the Universe expands.

### 1.5. Cosmic baryon fraction

$$
f_b=\frac{\Omega_{b,0}}{\Omega_{m,0}}
$$

$$
M_{b,\mathrm{cosmic}}=f_bM_h
$$

**In plain language:** The baryon fraction specifies the average amount of ordinary matter associated with a given total matter mass. Individual halos may retain less or more than this benchmark.

### 1.6. Matter overdensity

$$
\delta(\mathbf{x},t)=\frac{\rho_m(\mathbf{x},t)-\bar\rho_m(t)}{\bar\rho_m(t)}
$$

**In plain language:** Galaxies form in sufficiently overdense regions of the cosmic matter distribution.

### 1.7. Linear growth of density perturbations

For pressureless matter well inside the horizon in standard gravity, with other components smooth on the relevant scale and growth factor normalized to one at the reference time t_0:

$$
\ddot D+2H\dot D-4\pi G\bar\rho_mD=0
$$

$$
\delta(\mathbf{x},t)=D(t)\delta(\mathbf{x},t_0)
$$

**In plain language:** Gravity amplifies initially small overdensities while cosmic expansion opposes their growth. The growth factor describes the linear regime before nonlinear halo collapse.

### 1.8. Growth rate

$$
f=\frac{d\ln D}{d\ln a}
$$

$$
f\simeq\Omega_m(a)^{0.55}
$$

**In plain language:** The logarithmic growth rate describes how rapidly structure develops relative to expansion. The displayed approximation is useful for standard Lambda-CDM at late times.

### 1.9. Matter power spectrum

Using Fourier convention delta(k) = integral delta(x) exp(-ik dot x) d^3x:

$$
\langle\delta(\mathbf{k})\delta^{\ast}(\mathbf{k}')\rangle=(2\pi)^3\delta_D^{(3)}(\mathbf{k}-\mathbf{k}')P(k)
$$

$$
\Delta^2(k)=\frac{k^3P(k)}{2\pi^2}
$$

**In plain language:** The power spectrum quantifies matter fluctuations on different spatial scales. The dimensionless version gives the variance contributed per logarithmic wave-number interval.

### 1.10. Smoothed mass variance

$$
\sigma^2(M,z)=\int_0^{\infty}\frac{dk}{k}\Delta^2(k,z)|W(kR)|^2
$$

$$
R=(\frac{3M}{4\pi\bar\rho_{m,0}})^{1/3}
$$

$$
W(x)=3\frac{\sin x-x\cos x}{x^3}
$$

**In plain language:** Smoothing the density field over a comoving sphere gives the typical fluctuation associated with a mass scale. Larger masses generally correspond to rarer peaks at early times.

### 1.11. Spherical collapse

For a pressureless spherical perturbation of fixed mass in a matter plus cosmological-constant background:

$$
\ddot r=-\frac{GM}{r^2}+\frac{\Lambda c^2}{3}r
$$

$$
\delta_c\simeq1.686
$$

$$
\Delta_{\mathrm{vir}}\simeq18\pi^2
$$

**In plain language:** An overdense spherical region can stop expanding and collapse gravitationally. The numerical collapse threshold and virial overdensity are the Einstein-de Sitter results; the latter changes in a Lambda-CDM cosmology.

### 1.12. Press-Schechter collapsed fraction

Define nu using the linearly evolved variance at the epoch of interest:

$$
\nu(M,z)=\frac{\delta_c(z)}{\sigma(M,z)}
$$

$$
F(>M,z)=\mathrm{erfc}(\nu/\sqrt{2})
$$

**In plain language:** This approximate statistical theory predicts what fraction of matter has collapsed into halos above a given mass.

### 1.13. Press-Schechter halo mass function

$$
\frac{dn_h}{dM}=\sqrt{\frac{2}{\pi}}\frac{\bar\rho_{m,0}}{M^2}\nu\left|\frac{d\ln\sigma}{d\ln M}\right|e^{-\nu^2/2}
$$

**In plain language:** The mass function predicts the comoving number density of halos per unit mass. Massive halos are exponentially rare at epochs when their founding peaks are rare.

### 1.14. Sheth-Tormen halo mass function

Empirical ellipsoidal-collapse modification, with a commonly used parameter convention:

$$
\frac{dn_h}{d\ln M}=\frac{\bar\rho_{m,0}}{M}f_{\mathrm{ST}}(\nu)\left|\frac{d\ln\nu}{d\ln M}\right|
$$

$$
f_{\mathrm{ST}}(\nu)=A\sqrt{\frac{2a}{\pi}}\nu[1+(a\nu^2)^{-p}]e^{-a\nu^2/2}
$$

Classic parameters are a = 0.707, p = 0.3 and A approximately 0.322.

**In plain language:** The modification improves agreement with numerical halo abundances by accounting approximately for nonspherical collapse. More recent simulation-calibrated fits depend on halo definitions and cosmology.

## 2. Dark matter halos and galaxy assembly

### 2.1. Spherical-overdensity halo mass

$$
M_{\Delta}=\frac{4\pi}{3}\Delta\rho_{\mathrm{ref}}(z)R_{\Delta}^3
$$

**In plain language:** A halo can be defined by the mass enclosed within a radius whose mean density exceeds a reference density by a factor Delta. The reference may be the critical or mean matter density and must be specified.

### 2.2. Halo circular velocity

$$
V_{\Delta}=\sqrt{\frac{GM_{\Delta}}{R_{\Delta}}}
$$

**In plain language:** The halo's characteristic circular velocity measures the depth of its gravitational potential at the chosen boundary.

### 2.3. Halo dynamical time

$$
t_{\mathrm{dyn}}=\frac{R_{\Delta}}{V_{\Delta}}=\sqrt{\frac{3}{4\pi G\Delta\rho_{\mathrm{ref}}}}
$$

For Delta = 200 relative to critical density:

$$
t_{200}=\frac{1}{10H(z)}
$$

**In plain language:** A halo crossing time is controlled by its mean density. Denser halos evolve dynamically faster.

### 2.4. Virial temperature

$$
k_BT_{\mathrm{vir}}=\frac{\mu m_pV_{\Delta}^2}{2}
$$

**In plain language:** Gas falling into a halo can convert gravitational energy into thermal energy. Virial temperature estimates the temperature scale of pressure-supported halo gas, with mean molecular weight mu.

### 2.5. Virial scaling relations

For a fixed Delta relative to critical density:

$$
R_{\Delta}\propto M_{\Delta}^{1/3}H^{-2/3}
$$

$$
V_{\Delta}\propto M_{\Delta}^{1/3}H^{1/3}
$$

$$
T_{\mathrm{vir}}\propto M_{\Delta}^{2/3}H^{2/3}
$$

**In plain language:** At fixed halo mass, halos defined at earlier, denser epochs are smaller and have higher characteristic velocities and temperatures.

### 2.6. NFW density profile

$$
x=\frac{r}{r_s}
$$

$$
\rho_{\mathrm{NFW}}(r)=\frac{\rho_s}{x(1+x)^2}
$$

$$
c_{\Delta}=\frac{R_{\Delta}}{r_s}
$$

**In plain language:** The Navarro-Frenk-White profile models collisionless dark matter halos with an inner density cusp and a steeper outer decline. Concentration measures how centrally packed the halo is.

### 2.7. NFW enclosed mass

$$
g(x)=\ln(1+x)-\frac{x}{1+x}
$$

$$
M(\lt r)=4\pi\rho_sr_s^3g(x)
$$

$$
\rho_s=\frac{\Delta\rho_{\mathrm{ref}}}{3}\frac{c_{\Delta}^3}{g(c_{\Delta})}
$$

**In plain language:** Integrating the NFW density gives the mass enclosed at each radius. The halo mass and concentration determine the characteristic density.

### 2.8. NFW circular velocity and potential

For an untruncated spherical NFW profile, potential zero at infinity:

$$
V_c^2(r)=\frac{GM(\lt r)}{r}
$$

$$
\frac{V_c^2(r)}{V_{\Delta}^2}=\frac{g(c_{\Delta}u)}{u\,g(c_{\Delta})},\qquad u=r/R_{\Delta}
$$

$$
\Phi(r)=-4\pi G\rho_sr_s^2\frac{\ln(1+x)}{x}
$$

**In plain language:** The halo profile determines the gravitational potential and the orbital speeds of stars and gas. Real galaxy rotation curves also include baryonic contributions.

### 2.9. Cored halo profile

Burkert profile, an empirical alternative:

$$
\rho(r)=\frac{\rho_0}{(1+r/r_c)(1+(r/r_c)^2)}
$$

**In plain language:** Some galaxy rotation curves are better represented by a central dark matter core than by a sharp cusp. The Burkert profile provides a finite-density central model without specifying the cause of the core.

### 2.10. Halo concentration relation

$$
c_{\Delta}=c_0(\frac{M_{\Delta}}{M_0})^{-\alpha}(1+z)^{-\beta}
$$

**In plain language:** A mass- and redshift-dependent power law can approximate halo concentrations over a restricted range. Its parameters depend on cosmology, mass definition, redshift range and simulation calibration.

### 2.11. Peebles and Bullock spin parameters

$$
\lambda_P=\frac{J|E|^{1/2}}{GM_h^{5/2}}
$$

$$
\lambda_B=\frac{J}{\sqrt{2}M_hV_{\Delta}R_{\Delta}}
$$

**In plain language:** The spin parameter quantifies a halo's angular momentum relative to its gravitational mass and energy scales. The two definitions are related but are not generally identical.

### 2.12. Tidal torque theory

At leading order in Lagrangian perturbation theory, using the initial tidal tensor T and inertia tensor I:

$$
J_i\propto a^2\dot D\,\varepsilon_{ijk}T_{jl}I_{lk}
$$

**In plain language:** The misalignment of a protohalo's shape and the surrounding gravitational tidal field generates angular momentum before collapse.

### 2.13. Halo mass accretion history

Example of a phenomenological exponential-in-redshift mass history:

$$
M_h(z)=M_{h,0}e^{-\alpha z}
$$

$$
\dot M_h=\alpha(1+z)H(z)M_h
$$

**In plain language:** Halos build mass over time through mergers and smoother accretion. This simple fit illustrates how a specified assembly history determines its instantaneous growth rate.

### 2.14. Mean halo accretion rate

Fakhouri, Ma and Boylan-Kolchin (2010), Millennium-simulation fit for their cosmology and halo definitions:

$$
\dot M_h=46.1\frac{M_{\odot}}{\mathrm{yr}}(\frac{M_h}{10^{12}M_{\odot}})^{1.1}(1+1.11z)\sqrt{\Omega_{m,0}(1+z)^3+\Omega_{\Lambda,0}}
$$

**In plain language:** On average, more massive halos accrete more matter per unit time and grow more rapidly at higher redshift. This is a simulation fit, not a universal individual halo trajectory.

### 2.15. Baryon accretion rate

$$
\dot M_{b,\mathrm{in}}=f_b\,f_{\mathrm{acc}}\dot M_h
$$

**In plain language:** The gas reaching a halo can be approximated as a fraction of its cosmological mass growth. The factor f_acc accounts for processes suppressing or modifying baryon infall; halo mass growth by pseudo-evolution is not actual gas accretion.

### 2.16. Halo baryon retention and stellar conversion efficiency

$$
f_{\mathrm{ret}}=\frac{M_{b,h}}{f_bM_h}
$$

$$
\epsilon_{\mathrm{star}}=\frac{M_{\star}}{f_bM_h}
$$

**In plain language:** Comparing halo baryons or stellar mass to the cosmological baryon budget quantifies gas retention and the cumulative efficiency of turning the available baryons into surviving stars.

## 3. Gravitational dynamics of galaxies

### 3.1. Newtonian potential and Poisson equation

$$
\nabla^2\Phi=4\pi G\rho_{\mathrm{tot}}
$$

$$
\mathbf{a}=-\nabla\Phi
$$

$$
\rho_{\mathrm{tot}}=\rho_{\mathrm{DM}}+\rho_{\star}+\rho_g+\rho_{\mathrm{BH}}
$$

**In plain language:** The combined mass of stars, gas, dark matter and compact objects generates the gravitational potential that governs galactic motion.

### 3.2. Circular velocity

In the equatorial plane of an axisymmetric potential:

$$
V_c^2(R)=R\frac{\partial\Phi}{\partial R}
$$

For spherical symmetry only:

$$
V_c^2(r)=\frac{GM(\lt r)}{r}
$$

**In plain language:** The circular speed is set by the gravitational force required for a circular orbit. Inferring enclosed mass directly from speed requires spherical symmetry.

### 3.3. Rotation-curve decomposition

$$
V_c^2(R)=V_{\mathrm{disk}}^2(R)+V_{\mathrm{bulge}}^2(R)+V_{\mathrm{gas}}^2(R)+V_{\mathrm{halo}}^2(R)+V_{\mathrm{BH}}^2(R)
$$

**In plain language:** Because gravitational potentials add, their contributions to squared circular speed add. Rotation curves constrain how visible and unseen mass are distributed.

### 3.4. Escape velocity

In a stationary potential with zero at infinity:

$$
V_{\mathrm{esc}}(r)=\sqrt{-2\Phi(r)}
$$

**In plain language:** The escape speed is the minimum launch speed for an unbound ballistic orbit in the specified potential, neglecting drag and additional forces.

### 3.5. Collisionless Boltzmann equation

$$
\frac{\partial f}{\partial t}+\mathbf{v}\cdot\nabla_{\mathbf{x}}f-\nabla_{\mathbf{x}}\Phi\cdot\nabla_{\mathbf{v}}f=0
$$

$$
\rho(\mathbf{x},t)=\int f(\mathbf{x},\mathbf{v},t)d^3v
$$

**In plain language:** The distribution of collisionless stars or dark matter evolves as particles move through the gravitational potential. Here f is a mass distribution in phase space.

### 3.6. Liouville theorem

$$
\frac{df}{dt}=0
$$

**In plain language:** Fine-grained phase-space density is conserved along collisionless trajectories. Coarse-grained distributions may evolve through phase mixing.

### 3.7. Scalar virial theorem

For an isolated gravitational system, neglecting surface terms:

$$
\frac{1}{2}\frac{d^2I}{dt^2}=2K+W
$$

$$
I=\int\rho r^2d^3r
$$

$$
2\langle K\rangle+\langle W\rangle=0
$$

**In plain language:** In a bound equilibrium system, kinetic energy balances gravitational potential energy in a time-averaged sense. Surface-pressure or tidal terms modify the relation when isolation assumptions fail.

### 3.8. Dynamical mass estimator

Approximate dispersion-supported mass estimator:

$$
M_{\mathrm{dyn}}\simeq k_v\frac{R_e\sigma_{\mathrm{los}}^2}{G}
$$

**In plain language:** A galaxy's size and stellar velocity dispersion can estimate its dynamical mass. The structural factor k_v depends on aperture, density profile, anisotropy, dark matter and the mass being estimated.

### 3.9. Spherical Jeans equation

A nonrotating, steady, spherical tracer population with number density nu:

$$
\frac{d(\nu\sigma_r^2)}{dr}+\frac{2\beta_{\mathrm{ani}}\nu\sigma_r^2}{r}=-\nu\frac{GM(\lt r)}{r^2}
$$

$$
\beta_{\mathrm{ani}}=1-\frac{\sigma_{\theta}^2+\sigma_{\phi}^2}{2\sigma_r^2}
$$

**In plain language:** Stellar velocity dispersions respond to the galactic gravitational potential. The anisotropy parameter describes the balance between radial and tangential random motions.

### 3.10. Projected Jeans dispersion

$$
I(R)=2\int_R^{\infty}\frac{\nu(r)r\,dr}{\sqrt{r^2-R^2}}
$$

$$
I(R)\sigma_{\mathrm{los}}^2(R)=2\int_R^{\infty}(1-\beta_{\mathrm{ani}}\frac{R^2}{r^2})\frac{\nu(r)\sigma_r^2(r)r\,dr}{\sqrt{r^2-R^2}}
$$

**In plain language:** Observed line-of-sight velocities combine stars at different distances along the line of sight. Mass and orbital anisotropy can produce similar projected dispersions.

### 3.11. Half-light dynamical mass estimator

For approximately spherical, equilibrium dispersion-supported galaxies with a sufficiently flat radial dispersion profile:

$$
M(r_{1/2})\simeq\frac{3r_{1/2}\langle\sigma_{\mathrm{los}}^2\rangle}{G}\simeq\frac{4R_e\langle\sigma_{\mathrm{los}}^2\rangle}{G}
$$

**In plain language:** The mass enclosed within the three-dimensional half-light radius is relatively insensitive to unknown velocity anisotropy under these conditions. The projected radius approximation is profile dependent.

### 3.12. Orbital and epicyclic frequencies

$$
\Omega(R)=\frac{V_c(R)}{R}
$$

$$
\kappa^2(R)=4\Omega^2+R\frac{d\Omega^2}{dR}
$$

$$
t_{\mathrm{orb}}=\frac{2\pi}{\Omega}
$$

**In plain language:** Disk rotation defines an orbital frequency, while the epicyclic frequency describes small radial oscillations about a circular orbit in an axisymmetric potential.

### 3.13. Specific angular momentum

$$
\mathbf{j}=\mathbf{r}\times\mathbf{v}
$$

$$
\mathbf{J}=\int\rho\,(\mathbf{r}\times\mathbf{v})\,d^3r
$$

$$
j_{\mathrm{circ}}=RV_c
$$

**In plain language:** Angular momentum determines orbital structure and the centrifugal support of disks. Torques and mass flows can redistribute it during galaxy evolution.

### 3.14. Axisymmetric asymmetric drift

Steady axisymmetric stellar disk, negligible mean radial motion:

$$
V_c^2-\bar v_{\phi}^2=\sigma_{\phi}^2-\sigma_R^2-\frac{R}{\nu}\frac{\partial(\nu\sigma_R^2)}{\partial R}-\frac{R}{\nu}\frac{\partial(\nu\overline{v_Rv_z})}{\partial z}
$$

**In plain language:** Pressure support from random stellar motion generally makes mean rotation slower than the circular speed. Recovering the mass distribution requires accounting for this effect.

### 3.15. Two-body relaxation time

Order-of-magnitude estimate for an approximately virialized system of N comparable masses:

$$
t_{\mathrm{relax}}\sim\frac{0.1N}{\ln N}t_{\mathrm{cross}}
$$

**In plain language:** Individual gravitational encounters gradually modify stellar velocities, but in ordinary large galaxies this timescale is usually much longer than their age, supporting a collisionless description.

### 3.16. Chandrasekhar dynamical friction

Massive object M moving at speed v through an infinite, homogeneous, isotropic Maxwellian background of density rho and one-dimensional dispersion sigma:

$$
X=\frac{v}{\sqrt{2}\sigma}
$$

$$
\frac{d\mathbf{v}}{dt}=-\frac{4\pi G^2M\rho\ln\Lambda_C}{v^3}[\mathrm{erf}(X)-\frac{2X}{\sqrt{\pi}}e^{-X^2}]\mathbf{v}
$$

**In plain language:** A massive satellite or compact object creates a gravitational wake that removes orbital energy and angular momentum. The formula is an idealization of the surrounding galaxy.

## 4. Galactic disks, bulges and structural evolution

### 4.1. Exponential disk

$$
\Sigma(R)=\Sigma_0e^{-R/R_d}
$$

$$
M_d=2\pi\Sigma_0R_d^2
$$

$$
M_d(\lt R)=M_d[1-(1+R/R_d)e^{-R/R_d}]
$$

**In plain language:** Many galactic disks have roughly exponential surface-density profiles. Their total mass and enclosed mass are determined by central density and scale length.

### 4.2. Exponential-disk half-mass radius

$$
R_{1/2}\simeq1.678R_d
$$

**In plain language:** For an infinitely extended exponential disk, half its mass lies within about 1.68 scale lengths. Light follows the same relation only if mass-to-light ratio is constant.

### 4.3. Exponential disk rotation curve

Razor-thin exponential disk, with Bessel functions I_n and K_n:

$$
y=\frac{R}{2R_d}
$$

$$
V_d^2(R)=4\pi G\Sigma_0R_dy^2[I_0(y)K_0(y)-I_1(y)K_1(y)]
$$

**In plain language:** A disk's own flattened mass distribution produces a characteristic rotation curve different from the spherical enclosed-mass formula.

### 4.4. Disk angular momentum

Exponential disk with a flat rotation curve and negligible pressure support:

$$
j_d=\frac{2\pi}{M_d}\int_0^{\infty}\Sigma(R)R^2V_c\,dR=2R_dV_c
$$

**In plain language:** At fixed rotation speed, a larger exponential disk has more angular momentum per unit mass.

### 4.5. Disk formation from halo spin

Simplified angular-momentum-conserving disk with a flat circular speed equal to the halo boundary speed, using the Bullock spin convention:

$$
m_d=\frac{M_d}{M_h},\qquad j_d^{\mathrm{frac}}=\frac{J_d}{J_h}
$$

$$
R_d\simeq\frac{\lambda_B}{\sqrt{2}}\frac{j_d^{\mathrm{frac}}}{m_d}R_{\Delta}
$$

**In plain language:** Gas that cools without losing much specific angular momentum settles into a rotating disk. Halo spin and the retained angular momentum influence disk size. Real halo profiles, baryonic gravity and angular momentum exchange add corrections.

### 4.6. Vertical hydrostatic equilibrium

$$
\frac{dP}{dz}=-\rho\frac{\partial\Phi}{\partial z}
$$

**In plain language:** Gas pressure balances vertical gravity and determines the thickness of a galactic gas disk.

### 4.7. Self-gravitating isothermal sheet

For a single infinite plane-parallel isothermal component with constant vertical dispersion:

$$
\rho(z)=\rho_0\,\mathrm{sech}^2(z/z_0)
$$

$$
z_0=\frac{\sigma_z^2}{\pi G\Sigma}
$$

$$
\Sigma=2\rho_0z_0
$$

**In plain language:** A self-gravitating disk is thicker if its vertical random motions are larger and thinner if its surface density is higher. Additional stellar or dark matter gravity modifies the result.

### 4.8. Sersic surface-brightness profile

$$
I(R)=I_e\exp[-b_n((R/R_e)^{1/n}-1)]
$$

$$
\gamma(2n,b_n)=\frac{1}{2}\Gamma(2n)
$$

**In plain language:** The Sersic profile describes the radial light distribution of many galaxies. The index controls central concentration, and the constant b_n makes R_e the projected half-light radius.

### 4.9. Sersic total luminosity

For a profile with constant projected axis ratio q, where R is the elliptical semi-major-axis radius:

$$
L=2\pi q\,n\,I_eR_e^2e^{b_n}\frac{\Gamma(2n)}{b_n^{2n}}
$$

**In plain language:** Integrating a Sersic profile over projected area yields the total luminosity. Extrapolation beyond the measured region can introduce substantial uncertainty.

### 4.10. Hernquist spheroid

$$
\rho(r)=\frac{Ma}{2\pi r(r+a)^3}
$$

$$
M(\lt r)=M\frac{r^2}{(r+a)^2}
$$

$$
\Phi(r)=-\frac{GM}{r+a}
$$

**In plain language:** The Hernquist model provides an analytic spherical approximation to a centrally concentrated stellar bulge or elliptical galaxy.

### 4.11. Bulge-to-total ratio

$$
B/T=\frac{M_{\mathrm{bulge}}}{M_{\mathrm{bulge}}+M_{\mathrm{disk}}}
$$

**In plain language:** This ratio measures how much stellar mass belongs to the central spheroid rather than the disk. Observational luminosity-based versions need not equal mass-based values.

### 4.12. Rotational support

$$
\frac{V}{\sigma}=\frac{\mathrm{ordered\ rotation}}{\mathrm{random\ velocity\ dispersion}}
$$

$$
\lambda_R=\frac{\sum_iF_iR_i|V_i|}{\sum_iF_iR_i\sqrt{V_i^2+\sigma_i^2}}
$$

**In plain language:** These observable quantities distinguish systems dominated by ordered rotation from those supported primarily by random stellar motion. The projected lambda_R proxy depends on inclination and aperture.

### 4.13. Toomre gas stability parameter

For a thin, differentially rotating, single-component gas disk:

$$
Q_g=\frac{\kappa c_s}{\pi G\Sigma_g}
$$

$$
Q_g\geq1
$$

**In plain language:** Under local axisymmetric assumptions, a gas disk with Q at least one is stable against infinitesimal gravitational fragmentation. Cooling, turbulence, finite thickness and nonaxisymmetric modes complicate the threshold.

### 4.14. Toomre stellar stability parameter

For a thin collisionless stellar disk with the usual epicyclic distribution:

$$
Q_{\star}=\frac{\kappa\sigma_R}{3.36G\Sigma_{\star}}
$$

**In plain language:** Stellar random motion and differential rotation resist self-gravitational collapse. Local axisymmetric stellar stability requires approximately Q_star at least one under the stated assumptions.

### 4.15. Two-component disk instability

Approximate thin-disk combination of gas and stellar Toomre parameters:

$$
W=\frac{2\sigma_{\star}\sigma_g}{\sigma_{\star}^2+\sigma_g^2}
$$

$$
Q_{\mathrm{eff}}^{-1}\simeq Q_g^{-1}+WQ_{\star}^{-1}\qquad(Q_g\leq Q_{\star})
$$

$$
Q_{\mathrm{eff}}^{-1}\simeq WQ_g^{-1}+Q_{\star}^{-1}\qquad(Q_{\star}\leq Q_g)
$$

**In plain language:** Gas and stars contribute jointly to gravitational instability. A disk can be unstable through their coupling even if each component appears moderately stable in isolation.

### 4.16. Disk density-wave dispersion relation

Local tightly wound axisymmetric perturbations in a razor-thin barotropic gas disk:

$$
\omega^2=\kappa^2+c_s^2k^2-2\pi G\Sigma_g|k|
$$

**In plain language:** Differential rotation and pressure stabilize waves, whereas disk self-gravity amplifies them. Negative squared frequency corresponds to exponential growth.

### 4.17. Spiral and bar resonances

$$
m[\Omega(R)-\Omega_p]=\pm\kappa(R)
$$

$$
\Omega(R_{\mathrm{CR}})=\Omega_p
$$

**In plain language:** Density waves or bars interact strongly with stellar orbits at Lindblad resonances and corotation. These resonances can redistribute angular momentum and drive secular evolution.

### 4.18. Bar-instability criterion

$$
\epsilon_m=\frac{V_{\mathrm{max}}}{\sqrt{GM_d/R_d}}
$$

**In plain language:** A sufficiently self-gravitating disk relative to its rotation speed can develop a bar. A threshold near 1.1 was found for specific simulated stellar disk models, but the criterion is empirical and not universal.

## 5. Gas hydrodynamics, cooling and accretion

### 5.1. Gas continuity equation

$$
\frac{\partial\rho_g}{\partial t}+\nabla\cdot(\rho_g\mathbf{v})=S_{\rho}
$$

**In plain language:** Gas density changes as matter flows into or out of a region and as local sources or sinks add or remove gas. Star formation and stellar mass return can contribute to the source term.

### 5.2. Euler momentum equation

Inviscid, nonmagnetized gas:

$$
\rho_g(\frac{\partial\mathbf{v}}{\partial t}+(\mathbf{v}\cdot\nabla)\mathbf{v})=-\nabla P-\rho_g\nabla\Phi+\mathbf{S}_p
$$

**In plain language:** Gas motion responds to pressure gradients, gravity and any additional momentum injection per unit volume. Feedback and companion galaxies can accelerate gas.

### 5.3. Gas internal energy equation

For specific internal energy u, neglecting explicit viscous and conductive terms:

$$
\rho_g\frac{Du}{Dt}=-P\nabla\cdot\mathbf{v}+\mathcal{H}-\mathcal{C}
$$

$$
\frac{D}{Dt}=\frac{\partial}{\partial t}+\mathbf{v}\cdot\nabla
$$

**In plain language:** Compression heats gas, expansion cools it, and radiative or mechanical processes can inject or remove energy through volumetric heating and cooling rates.

### 5.4. Ideal gas equation of state

$$
P=\frac{\rho_gk_BT}{\mu m_p}
$$

$$
P=(\gamma-1)\rho_gu
$$

$$
c_s=\sqrt{\frac{\gamma P}{\rho_g}}
$$

**In plain language:** The pressure and adiabatic sound speed depend on gas temperature and composition. The adiabatic index connects pressure with internal energy.

### 5.5. Hydrostatic halo atmosphere

For spherical, quasi-static gas:

$$
\frac{dP}{dr}=-\rho_g(r)\frac{GM(\lt r)}{r^2}
$$

$$
M(\lt r)=-\frac{k_BT(r)r}{G\mu m_p}(\frac{d\ln\rho_g}{d\ln r}+\frac{d\ln T}{d\ln r})
$$

**In plain language:** Hot gas can be held in a halo by gravity balanced against pressure. Its density and temperature profiles can infer enclosed mass, provided nonthermal pressure and bulk motions are negligible.

### 5.6. Shock Mach number

$$
\mathcal{M}=\frac{v_{\mathrm{up}}}{c_{s,\mathrm{up}}}
$$

**In plain language:** The Mach number determines how strongly gas is compressed and heated at a shock. Halo accretion, winds and mergers can create supersonic flows.

### 5.7. Rankine-Hugoniot shock jump

Steady normal shock in a nonradiating ideal gas:

$$
\frac{\rho_2}{\rho_1}=\frac{(\gamma+1)\mathcal{M}_1^2}{(\gamma-1)\mathcal{M}_1^2+2}
$$

$$
\frac{P_2}{P_1}=\frac{2\gamma\mathcal{M}_1^2-(\gamma-1)}{\gamma+1}
$$

$$
\frac{T_2}{T_1}=\frac{P_2/P_1}{\rho_2/\rho_1}
$$

**In plain language:** Across a shock, conservation of mass, momentum and energy fixes the changes in density, pressure and temperature.

### 5.8. Strong-shock temperature

For a cold upstream monatomic ideal gas, with the shock speed measured in the upstream rest frame:

$$
\frac{\rho_2}{\rho_1}\to4
$$

$$
k_BT_2\simeq\frac{3}{16}\mu m_pv_{\mathrm{sh}}^2
$$

**In plain language:** A strong adiabatic shock can compress gas by about four and convert the incoming bulk kinetic energy into heat.

### 5.9. Radiative cooling

Optically thin, collisionally ionized gas:

$$
\mathcal{C}=n_en_H\Lambda(T,Z)
$$

**In plain language:** Gas loses thermal energy through processes such as line emission, recombination and bremsstrahlung. The cooling function depends on temperature, metallicity and ionization assumptions.

### 5.10. Cooling time

Isochoric monatomic ideal gas, excluding heating:

$$
t_{\mathrm{cool}}=\frac{3nk_BT}{2n_en_H\Lambda(T,Z)}
$$

**In plain language:** Cooling time is the thermal energy density divided by the radiative energy-loss rate. Dense gas generally cools more quickly, and metal lines can enhance cooling at appropriate temperatures.

### 5.11. Net cooling time

$$
t_{\mathrm{net}}=\frac{(3/2)nk_BT}{\mathcal{C}-\mathcal{H}}\qquad(\mathcal{C}>\mathcal{H})
$$

**In plain language:** Heating can offset radiative losses. Gas cools only when losses exceed energy supplied by radiation, feedback or other sources.

### 5.12. Local free-fall time in a halo

A characteristic gravity timescale based on the local acceleration g(r), not the exact orbit travel time:

$$
t_{\mathrm{ff,loc}}=\sqrt{\frac{2r}{g(r)}}=\sqrt{\frac{2r^3}{GM(\lt r)}}
$$

**In plain language:** The local free-fall timescale characterizes how quickly gas may move under gravity if thermal or other supporting forces are removed.

### 5.13. Cooling radius model

$$
t_{\mathrm{cool}}(r_{\mathrm{cool}})=t_{\mathrm{avail}}
$$

$$
\dot M_{\mathrm{cool}}=4\pi r_{\mathrm{cool}}^2\rho_g(r_{\mathrm{cool}})\dot r_{\mathrm{cool}}
$$

**In plain language:** In a fixed-profile cooling-flow approximation, progressively larger shells become able to cool over an available time. The mass passing the cooling radius gives a simplified cooling supply rate.

### 5.14. Classical cooling-flow luminosity

Isobaric cooling of monatomic gas from temperature T to a much lower temperature:

$$
L_{\mathrm{cool}}\simeq\frac{5k_BT}{2\mu m_p}\dot M_{\mathrm{cool}}
$$

**In plain language:** Radiative luminosity can be converted into a nominal mass cooling rate when thermal enthalpy is lost. Feedback and multiphase gas can make actual condensation rates much lower than this estimate.

### 5.15. Halo shock stability and condensation criterion

$$
\chi_{\mathrm{sh}}=\frac{t_{\mathrm{cool}}}{t_{\mathrm{comp}}}
$$

$$
\chi_{\mathrm{precip}}=\frac{t_{\mathrm{cool}}}{t_{\mathrm{ff,loc}}}
$$

**In plain language:** Post-shock gas must retain pressure long enough to support a stable virial shock. In hot atmospheres, low cooling-to-free-fall ratios may favor condensation. Critical ratios are model dependent; they are not universal thresholds.

### 5.16. Mass flux through a spherical surface

$$
\dot M_{\mathrm{net,in}}(r)=-\int_{S_r}\rho_gv_r\,dA
$$

For a spherical inflow with constant density and radial velocity at the chosen surface:

$$
\dot M_{\mathrm{in}}=-4\pi r^2\rho_gv_r
$$

**In plain language:** The inward mass flux measures accretion and the outward flux measures winds. Net flux can conceal simultaneously large in- and outflow rates, which should be measured separately.

### 5.17. Entropy proxy of halo gas

$$
K=k_BTn_e^{-2/3}
$$

**In plain language:** This commonly used X-ray entropy proxy remains constant along adiabatic motion of a gas of fixed composition and increases through shocks or heating. Cooling lowers it.

### 5.18. Column density

$$
N_i=\int n_i\,dl
$$

**In plain language:** Absorption and emission along a line of sight constrain the integrated abundance of a gas species, helping quantify the circumgalactic medium and its metal content.

### 5.19. Circumgalactic covering fraction

$$
f_{\mathrm{cov}}(>N_0)=\frac{A(N_i>N_0)}{A_{\mathrm{survey}}}
$$

**In plain language:** The covering fraction measures the fraction of a defined projected region in which absorption exceeds a column-density threshold. It probes how gas is distributed around galaxies.

## 6. Interstellar medium and star formation

### 6.1. Jeans dispersion relation

Uniform infinite gas, neglecting cosmic expansion, rotation, magnetic fields and turbulence:

$$
\omega^2=c_s^2k^2-4\pi G\rho
$$

**In plain language:** Pressure stabilizes sufficiently short-wavelength perturbations, while gravity causes long-wavelength density fluctuations to grow.

### 6.2. Jeans length and mass

$$
\lambda_J=c_s\sqrt{\frac{\pi}{G\rho}}
$$

$$
M_J=\frac{\pi^{5/2}}{6}\frac{c_s^3}{G^{3/2}\rho^{1/2}}
$$

**In plain language:** Dense, cold regions have smaller characteristic gravitational fragmentation scales. The Jeans mass estimates the mass inside a sphere of radius half the Jeans length.

### 6.3. Free-fall time of a uniform cloud

$$
t_{\mathrm{ff}}=\sqrt{\frac{3\pi}{32G\rho}}
$$

**In plain language:** The free-fall time is the collapse time of an initially static, pressureless uniform sphere. It is often used as a characteristic star formation timescale.

### 6.4. Volumetric star formation law

$$
\dot\rho_{\star,\mathrm{form}}=\epsilon_{\mathrm{ff}}\frac{\rho_g}{t_{\mathrm{ff}}}
$$

$$
\dot\rho_{\star,\mathrm{form}}=\epsilon_{\mathrm{ff}}\sqrt{\frac{32G}{3\pi}}\rho_g^{3/2}
$$

**In plain language:** Star formation is modeled as converting a fraction of eligible gas into stars per local free-fall time. The efficiency depends on unresolved cloud physics, turbulence and feedback.

### 6.5. Kennicutt-Schmidt law

Empirical disk-averaged relation:

$$
\Sigma_{\mathrm{SFR}}=A\Sigma_g^N
$$

$$
\Sigma_{\mathrm{SFR}}\simeq2.5\times10^{-4}(\frac{\Sigma_g}{M_{\odot}\,\mathrm{pc}^{-2}})^{1.4}M_{\odot}\,\mathrm{yr}^{-1}\,\mathrm{kpc}^{-2}
$$

**In plain language:** The rate of star formation per unit area tends to rise faster than the total gas surface density. The numerical fit is the classic Kennicutt (1998) value for its gas-mass and stellar IMF assumptions.

### 6.6. Molecular star formation law

$$
\Sigma_{\mathrm{SFR}}=\frac{\Sigma_{\mathrm{mol}}}{t_{\mathrm{dep,mol}}}
$$

**In plain language:** Within many star-forming disks, the surface density of molecular gas is approximately proportional to the star formation rate. The molecular depletion time varies across environments, redshift and measurement scales.

### 6.7. Molecular fraction

$$
f_{\mathrm{mol}}=\frac{M_{\mathrm{mol}}}{M_{\mathrm{atom}}+M_{\mathrm{mol}}}
$$

$$
R_{\mathrm{mol}}=\frac{\Sigma_{\mathrm{mol}}}{\Sigma_{\mathrm{atom}}}
$$

$$
f_{\mathrm{mol}}=\frac{R_{\mathrm{mol}}}{1+R_{\mathrm{mol}}}
$$

**In plain language:** The fraction of neutral gas in molecular form influences the supply of star-forming material. The final relation applies locally when the fraction is defined from the two surface densities, or globally when the ratio is defined from the two integrated masses. Atomic and molecular mass conventions must treat helium consistently.

### 6.8. Pressure-based molecular fraction

Empirical Blitz-Rosolowsky-type parametrization:

$$
R_{\mathrm{mol}}=(\frac{P_{\mathrm{mid}}}{P_0})^{\alpha}
$$

**In plain language:** Higher midplane pressure is often associated with a larger molecular gas fraction. The normalization and slope are fitted and this relation is not a universal chemical law.

### 6.9. Midplane pressure estimate

Approximate thin gas and stellar disk, neglecting an explicit halo term:

$$
P_{\mathrm{mid}}\simeq\frac{\pi G}{2}\Sigma_g(\Sigma_g+\frac{\sigma_g}{\sigma_{\star,z}}\Sigma_{\star})
$$

**In plain language:** Gas must support its own weight and the gravity of the stellar disk. Vertical velocity dispersions determine how the stellar component contributes to the gas pressure.

### 6.10. Orbital star formation law

$$
\Sigma_{\mathrm{SFR}}=\epsilon_{\mathrm{orb}}\frac{\Sigma_g}{t_{\mathrm{orb}}}
$$

**In plain language:** An alternative empirical prescription relates star formation to the amount of gas processed per galactic orbital period.

### 6.11. Gas depletion time

$$
t_{\mathrm{dep}}=\frac{M_g}{\psi}
$$

$$
\mathrm{SFE}=\frac{\psi}{M_g}
$$

**In plain language:** The depletion time is how long the specified gas reservoir would last at its current star formation rate without replenishment or stellar mass return. The instantaneous star formation efficiency per unit time is its inverse.

### 6.12. Specific star formation rate

$$
\mathrm{sSFR}=\frac{\psi}{M_{\star}}
$$

$$
t_{\mathrm{grow}}=\frac{1}{(1-\mathcal{R})\,\mathrm{sSFR}}
$$

**In plain language:** The specific rate compares current star formation with existing stellar mass. With instantaneous recycling and constant sSFR, the inverse net growth rate is the stellar-mass e-folding timescale.

### 6.13. Star-forming main sequence

$$
\log_{10}(\frac{\psi}{M_{\odot}\,\mathrm{yr}^{-1}})=a(z)\log_{10}(\frac{M_{\star}}{M_0})+b(z)
$$

**In plain language:** Most actively star-forming galaxies occupy a statistical relation between stellar mass and star formation rate. Its slope, normalization and scatter evolve and depend on selection and calibration.

### 6.14. Cloud virial parameter

For a uniform sphere with one-dimensional isotropic velocity dispersion:

$$
\alpha_{\mathrm{vir}}=\frac{5\sigma^2R}{GM}=\frac{2K}{|W|}
$$

**In plain language:** The virial parameter compares internal kinetic energy with gravitational binding. Magnetic fields, external pressure, geometry and time dependence complicate interpretations of cloud boundedness.

### 6.15. Turbulent Mach number and density statistics

Approximate isothermal hydrodynamic turbulence with logarithmic density s:

$$
\mathcal{M}_{\mathrm{turb}}=\frac{\sigma_{\mathrm{3D}}}{c_s}
$$

$$
s=\ln(\rho/\bar\rho)
$$

$$
\sigma_s^2\simeq\ln(1+b^2\mathcal{M}_{\mathrm{turb}}^2)
$$

**In plain language:** Supersonic turbulence creates a broad density distribution. The parameter b depends on the mixture of compressive and solenoidal forcing. Self-gravity and magnetic fields can change the distribution.

### 6.16. Stellar initial mass function

$$
\xi(m)=\frac{dN}{dm}
$$

$$
\int_{m_{\mathrm{min}}}^{m_{\mathrm{max}}}m\phi(m)\,dm=1
$$

**In plain language:** The IMF describes the birth masses of stars. Here phi is the distribution normalized per unit total stellar birth mass, enabling conversion between a star formation rate and stellar populations.

### 6.17. Salpeter IMF

Classic power-law form over a specified stellar mass interval:

$$
\xi(m)\propto m^{-2.35}
$$

**In plain language:** Low-mass stars are much more numerous than high-mass stars in the Salpeter model. More modern IMFs usually flatten at low masses and produce different inferred stellar masses and formation rates.

### 6.18. Core-collapse supernova rate

For a slowly varying star formation rate and a fixed IMF, neglecting failed explosions and other complications:

$$
\dot N_{\mathrm{CC}}\simeq\eta_{\mathrm{CC}}\psi
$$

$$
\eta_{\mathrm{CC}}=\int_{m_{\mathrm{CC,min}}}^{m_{\mathrm{max}}}\phi(m)\,dm
$$

**In plain language:** The rate of massive-star explosions follows recent star formation with a delay set by stellar lifetimes. The IMF determines the number of progenitors formed per unit stellar birth mass.

## 7. Galaxy baryon cycle and star formation histories

### 7.1. Gas reservoir equation

One-zone model with instantaneous recycling, a specified inflow rate and a well-defined star-forming gas reservoir:

$$
\dot M_g=\dot M_{\mathrm{in}}-(1-\mathcal{R})\psi-\dot M_{\mathrm{out}}
$$

$$
\dot M_{\star}=(1-\mathcal{R})\psi
$$

**In plain language:** Gas is supplied by accretion, removed by star formation and expelled by winds. A fraction R of stellar birth mass is assumed immediately returned to the gas. The second equation tracks in-situ surviving stellar mass only.

### 7.2. Mass-loading factor

$$
\eta=\frac{\dot M_{\mathrm{out}}}{\psi}
$$

$$
\dot M_g=\dot M_{\mathrm{in}}-(1-\mathcal{R}+\eta)\psi
$$

**In plain language:** Mass loading measures how much gas is expelled compared with the amount of stellar mass formed. High mass loading can strongly reduce stellar growth.

### 7.3. Gas-regulator star formation law

$$
\psi=\epsilon M_g
$$

$$
\epsilon=t_{\mathrm{dep}}^{-1}
$$

**In plain language:** In the simplest regulator model, star formation is proportional to the available star-forming gas reservoir, with a characteristic depletion time.

### 7.4. Gas-regulator equilibrium

For constant inflow, recycling fraction, efficiency and mass loading:

$$
\dot M_g=0
$$

$$
\psi_{\mathrm{eq}}=\frac{\dot M_{\mathrm{in}}}{1-\mathcal{R}+\eta}
$$

$$
M_{g,\mathrm{eq}}=\frac{\dot M_{\mathrm{in}}}{\epsilon(1-\mathcal{R}+\eta)}
$$

**In plain language:** When gas inflow balances stellar consumption and winds, star formation adjusts to the sustained supply of material entering the reservoir.

### 7.5. Regulator equilibration timescale

$$
\tau_{\mathrm{eq}}=\frac{1}{\epsilon(1-\mathcal{R}+\eta)}
$$

$$
M_g(t)=M_{g,\mathrm{eq}}+[M_g(0)-M_{g,\mathrm{eq}}]e^{-t/\tau_{\mathrm{eq}}}
$$

**In plain language:** With constant model parameters, the reservoir approaches equilibrium exponentially. Efficient star formation and strong outflows shorten the response time.

### 7.6. Delayed stellar mass return

$$
\dot M_{\mathrm{return}}(t)=\int_0^t\psi(t-\tau)r(\tau,Z(t-\tau))\,d\tau
$$

$$
\dot M_{\star,\mathrm{in\ situ}}=\psi-\dot M_{\mathrm{return}}
$$

**In plain language:** Real stellar populations return gas over their lifetimes rather than instantaneously. The return kernel r gives the rate of mass loss per unit stellar birth mass at each stellar age and metallicity.

### 7.7. Integrated stellar mass

$$
M_{\star}(t)=M_{\star}(0)+\int_0^t[(1-\mathcal{R})\psi(t')+\dot M_{\star,\mathrm{ex\ situ}}-\dot M_{\star,\mathrm{strip}}]\,dt'
$$

**In plain language:** Stellar mass grows through in-situ star formation and accretion of already formed stars, and decreases through stripping. This expression uses instantaneous recycling.

### 7.8. Cold, hot and ejected gas reservoirs

One example of an internally mass-conserving semi-analytic bookkeeping model, without mergers or black hole sinks:

$$
\dot M_{\mathrm{hot}}=\dot M_{b,\mathrm{in}}-\dot M_{\mathrm{cool}}+\dot M_{\mathrm{reinc}}
$$

$$
\dot M_{\mathrm{cold}}=\dot M_{\mathrm{cool}}-(1-\mathcal{R})\psi-\dot M_{\mathrm{wind}}
$$

$$
\dot M_{\mathrm{ej}}=\dot M_{\mathrm{wind}}-\dot M_{\mathrm{reinc}}
$$

$$
\dot M_{\mathrm{reinc}}=\frac{M_{\mathrm{ej}}}{t_{\mathrm{reinc}}}
$$

**In plain language:** Galaxies exchange material with their hot halos and external reservoirs. Gas ejected by feedback may later return to the halo and cool again.

### 7.9. Gas fraction

$$
f_g=\frac{M_g}{M_g+M_{\star}}
$$

If psi = M_g/t_dep:

$$
\frac{f_g}{1-f_g}=t_{\mathrm{dep}}\,\mathrm{sSFR}
$$

**In plain language:** Gas-rich galaxies have more raw material for future star formation relative to their existing stars. The precise value depends on which gas phases are counted.

### 7.10. Exponentially declining star formation history

For constant tau_SF and time measured from the beginning of star formation:

$$
\psi(t)=\psi_0e^{-t/\tau_{\mathrm{SF}}}
$$

$$
M_{\mathrm{formed}}(t)=\psi_0\tau_{\mathrm{SF}}(1-e^{-t/\tau_{\mathrm{SF}}})
$$

**In plain language:** An exponentially declining history provides a simple model for a galaxy that forms stars rapidly and then gradually exhausts or loses its fuel.

### 7.11. Delayed exponential star formation history

$$
\psi(t)=Ate^{-t/\tau_{\mathrm{SF}}}
$$

**In plain language:** This phenomenological history rises initially, peaks at t equal to tau_SF and falls afterward. Real galaxies can have multiple bursts, rejuvenation and irregular histories.

### 7.12. Gas starvation timescale

With no inflow, psi = epsilon M_g and constant outflow and recycling parameters:

$$
\psi(t)=\psi(0)e^{-\epsilon(1-\mathcal{R}+\eta)t}
$$

**In plain language:** Cutting off gas replenishment causes star formation to decline as existing fuel is consumed or expelled. This provides a simple model of starvation-driven quenching.

### 7.13. Stellar mass assembly fractions

$$
f_{\mathrm{ex\ situ}}=\frac{M_{\star,\mathrm{ex\ situ}}}{M_{\star}}
$$

$$
f_{\mathrm{in\ situ}}=1-f_{\mathrm{ex\ situ}}
$$

**In plain language:** The ex-situ fraction measures how much of a galaxy's surviving stellar mass formed in other galaxies before being accreted. The complementary part formed within the main progenitor according to the adopted merger-tree definition.

## 8. Chemical evolution, metals and dust

### 8.1. Metallicity

$$
Z=\frac{M_Z}{M_g}
$$

$$
Z=\sum_{i>\mathrm{He}}X_i
$$

**In plain language:** Metallicity measures the mass fraction of elements heavier than helium. Gas-phase measurements and stellar metallicities trace different reservoirs and may use different observational conventions.

### 8.2. Logarithmic abundances

$$
[X/Y]=\log_{10}(\frac{N_X}{N_Y})-\log_{10}(\frac{N_X}{N_Y})_{\odot}
$$

$$
A(\mathrm{O})=12+\log_{10}(N_{\mathrm{O}}/N_{\mathrm{H}})
$$

**In plain language:** Abundances are often expressed relative to solar composition or on a hydrogen-based logarithmic scale. Oxygen abundance is not identical to total metal mass fraction.

### 8.3. Stellar returned mass fraction and yield

IMF phi normalized per unit mass formed; p_Z(m) is the newly synthesized metal mass ejected by a star:

$$
\mathcal{R}=\int[m-m_{\mathrm{rem}}(m)]\phi(m)\,dm
$$

$$
y_Z=\frac{\int p_Z(m)\phi(m)\,dm}{1-\mathcal{R}}
$$

**In plain language:** The return fraction is the fraction of stellar birth mass returned to gas by the stars included in the chosen evolutionary range; for unevolved stars use their surviving mass in place of remnant mass. The net yield is new metals produced per unit mass permanently locked in stars and remnants in the instantaneous-recycling approximation.

### 8.4. General one-zone metal conservation

Homogeneously mixed gas, instantaneous recycling and net yield per locked stellar mass:

$$
\frac{d(M_gZ)}{dt}=Z_{\mathrm{in}}\dot M_{\mathrm{in}}+y_Z(1-\mathcal{R})\psi-Z(1-\mathcal{R})\psi-Z_{\mathrm{out}}\dot M_{\mathrm{out}}
$$

**In plain language:** Metals are added by stellar nucleosynthesis and inflowing enriched gas, then removed from the gas by stellar mass locking and winds. Preferentially enriched outflows may have metallicity different from the ambient gas.

### 8.5. Metallicity evolution equation

$$
M_g\dot Z=(Z_{\mathrm{in}}-Z)\dot M_{\mathrm{in}}+y_Z(1-\mathcal{R})\psi-(Z_{\mathrm{out}}-Z)\dot M_{\mathrm{out}}
$$

**In plain language:** Chemical enrichment competes with dilution by incoming gas and preferential loss of metals. Well-mixed winds affect metallicity indirectly through mass balance and star formation.

### 8.6. Closed-box chemical evolution

Constant yield, no inflows or outflows, instantaneous recycling and initially gas-only system:

$$
\mu_g=\frac{M_g}{M_g+M_{\star}}
$$

$$
Z=Z_0+y_Z\ln(1/\mu_g)
$$

**In plain language:** As a closed galaxy converts gas into stars, the remaining gas becomes enriched. The gas metallicity is proportional to the logarithm of the inverse gas fraction.

### 8.7. Closed-box stellar metallicity distribution

Initial metallicity Z_0, normalize to the stellar mass formed by the final gas fraction mu_f:

$$
\frac{dM_{\star}}{dZ}=\frac{M_0}{y_Z}e^{-(Z-Z_0)/y_Z}
$$

$$
Z_f=Z_0+y_Z\ln(1/\mu_f)
$$

**In plain language:** A simple closed-box model predicts how much locked stellar mass forms at each metallicity between initial and final gas metallicity. Many observed populations require flows and more complex enrichment histories.

### 8.8. Leaky-box chemical evolution

No inflow, homogeneous outflow, constant mass loading and yield:

$$
y_{\mathrm{eff}}=\frac{y_Z(1-\mathcal{R})}{1-\mathcal{R}+\eta}
$$

$$
Z=Z_0+y_{\mathrm{eff}}\ln(M_{g,0}/M_g)
$$

**In plain language:** Outflows lower the metal enrichment achieved for a given decline in gas mass. In an open system this logarithmic gas-mass ratio is not generally the same as the observed gas fraction.

### 8.9. Equilibrium gas metallicity

Constant gas mass and metallicity, well-mixed outflow with Z_out = Z:

$$
Z_{\mathrm{eq}}=Z_{\mathrm{in}}+\frac{y_Z(1-\mathcal{R})}{1-\mathcal{R}+\eta}
$$

**In plain language:** In a steady gas regulator, metallicity depends on inflow composition, stellar production of metals and the strength of gas removal. Metal-rich winds would modify the expression.

### 8.10. Observational effective yield

When the closed-box formula is used as a diagnostic rather than an assumed model:

$$
y_{\mathrm{eff,obs}}=\frac{Z-Z_0}{\ln(1/f_g)}
$$

**In plain language:** Comparing observed metallicity and gas fraction to a closed-box prediction helps diagnose inflow, outflow and other departures from isolated chemical evolution.

### 8.11. Time-delayed elemental enrichment

$$
\dot M_{i,\mathrm{ej}}(t)=\int_0^t\psi(t-\tau)e_i(\tau,Z(t-\tau))\,d\tau
$$

**In plain language:** Different elements are ejected on different stellar timescales. The ejection kernel gives the total rate of return of element i per unit birth mass, including both existing and newly made material as defined.

### 8.12. Type Ia supernova delay-time distribution

$$
\dot N_{\mathrm{Ia}}(t)=\int_{\tau_{\mathrm{min}}}^t\psi(t-\tau)D_{\mathrm{Ia}}(\tau)d\tau
$$

$$
D_{\mathrm{Ia}}(\tau)\propto\tau^{-1}
$$

**In plain language:** Type Ia supernovae occur after a range of delays from stellar birth. A roughly inverse-time delay distribution is often used over a limited delay interval, with an empirically calibrated normalization and cutoffs.

### 8.13. Alpha-to-iron abundances

$$
[\alpha/\mathrm{Fe}]=\log_{10}(N_{\alpha}/N_{\mathrm{Fe}})-\log_{10}(N_{\alpha}/N_{\mathrm{Fe}})_{\odot}
$$

**In plain language:** Alpha elements are supplied substantially by short-lived massive stars, while delayed Type Ia explosions contribute substantial iron. The ratio can constrain formation timescales, but yields, IMF and gas flows also matter.

### 8.14. Mass-metallicity relation

$$
Z_{\mathrm{gas}}=Z_0[1-\exp(-(M_{\star}/M_0)^{\gamma})]
$$

**In plain language:** An empirical saturating relation can represent the tendency of more massive galaxies to have higher gas-phase metallicity. Parameters depend on redshift, abundance calibration and sample; here Z is a linear metal abundance.

### 8.15. Radial metallicity gradient

$$
\nabla_Z=\frac{d[12+\log_{10}(\mathrm{O/H})]}{dR}
$$

**In plain language:** Metallicity gradients record enrichment, inflow, transport and mixing across a galaxy. Their units are commonly dex per kiloparsec.

### 8.16. Metal diffusion and advection

$$
\frac{\partial(\rho_gZ)}{\partial t}+\nabla\cdot(\rho_gZ\mathbf{v})=\nabla\cdot(\rho_gD_Z\nabla Z)+S_Z
$$

**In plain language:** Metals are carried by gas flows, mixed by an effective diffusion process and added or removed by sources and sinks. Numerical models often use subgrid diffusion to represent unresolved turbulent mixing.

### 8.17. Dust mass evolution

$$
\dot M_d=\dot M_{d,\mathrm{stars}}+\dot M_{d,\mathrm{grow}}-\dot M_{d,\mathrm{dest}}-\dot M_{d,\mathrm{astr}}+\dot M_{d,\mathrm{in}}-\dot M_{d,\mathrm{out}}
$$

$$
\dot M_{d,\mathrm{grow}}\simeq\frac{M_d}{\tau_{\mathrm{grow}}}(1-\frac{M_d}{M_Z})
$$

$$
\dot M_{d,\mathrm{dest}}\simeq\frac{M_d}{\tau_{\mathrm{dest}}}
$$

**In plain language:** Dust grains are produced by stars, grow by accreting metals in the gas, are destroyed by shocks or other processes, are incorporated into stars, and circulate through galactic flows. Here M_Z includes gas-phase and dust-phase metals in the modeled reservoir.

## 9. Stellar feedback, winds and quenching

### 9.1. Supernova energy injection

$$
\dot E_{\mathrm{SN}}=\epsilon_{\mathrm{SN}}E_{\mathrm{SN}}\dot N_{\mathrm{CC}}
$$

$$
\dot E_{\mathrm{SN}}\simeq\epsilon_{\mathrm{SN}}E_{\mathrm{SN}}\eta_{\mathrm{CC}}\psi
$$

**In plain language:** Core-collapse supernovae inject energy into the interstellar medium. Only some fraction couples effectively to the modeled gas; a typical explosion energy is of order 10 to the 51 ergs, with significant variation.

### 9.2. Sedov-Taylor blast wave

Energy-conserving spherical explosion in a uniform medium:

$$
R_{\mathrm{sh}}=\xi(\frac{Et^2}{\rho_0})^{1/5}
$$

$$
V_{\mathrm{sh}}=\frac{2R_{\mathrm{sh}}}{5t}
$$

**In plain language:** A supernova remnant expands more slowly as it sweeps up gas. This similarity solution applies after swept-up material dominates and before radiative losses become important.

### 9.3. Momentum injection by supernovae

$$
\dot p_{\mathrm{SN}}=p_{\mathrm{SN,term}}\dot N_{\mathrm{CC}}
$$

**In plain language:** After a supernova remnant becomes radiative, its terminal radial momentum offers a useful feedback prescription. The effective value depends on density, metallicity and overlapping remnants.

### 9.4. Energy-driven wind

If a fraction of stellar mechanical energy e_w per unit stellar birth mass becomes bulk wind kinetic energy:

$$
\frac{1}{2}\dot M_{\mathrm{out}}v_w^2=\epsilon_w e_w\psi
$$

$$
\eta=\frac{2\epsilon_we_w}{v_w^2}
$$

**In plain language:** At fixed available energy per formed stellar mass, a faster wind can expel less gas. If launch speed scales with halo velocity, mass loading scales roughly as inverse velocity squared.

### 9.5. Momentum-driven wind

For momentum p_w per unit stellar birth mass supplied to the wind:

$$
\dot M_{\mathrm{out}}v_w=\epsilon_pp_w\psi
$$

$$
\eta=\frac{\epsilon_pp_w}{v_w}
$$

**In plain language:** At fixed available momentum per formed stellar mass, wind mass loading varies inversely with wind speed. This scaling is an idealized limiting case.

### 9.6. Radiative momentum deposition

$$
\dot p_{\mathrm{rad}}\simeq\frac{L}{c}(1-e^{-\tau_{\mathrm{UV}}}+\tau_{\mathrm{IR}})
$$

**In plain language:** Absorbed stellar radiation can transfer momentum to dusty gas. The infrared term represents an idealized trapped-radiation contribution; actual trapping depends on geometry, porosity and radiative transfer.

### 9.7. Radiation acceleration

$$
a_{\mathrm{rad}}=\frac{\kappa_FF}{c}
$$

**In plain language:** An outward radiation flux transfers momentum to matter with flux-weighted opacity kappa_F. Whether it launches a wind depends on gravity and other forces.

### 9.8. Wind mechanical luminosity and momentum flux

$$
\dot E_{\mathrm{kin}}=\frac{1}{2}\dot M_{\mathrm{out}}v_w^2
$$

$$
\dot p_{\mathrm{wind}}=\dot M_{\mathrm{out}}v_w
$$

**In plain language:** Measurements of outflow mass flux and speed estimate kinetic energy and momentum carried by winds, excluding thermal, magnetic and other components.

### 9.9. Gas binding energy

Order-of-magnitude estimate for gas within a halo:

$$
E_{\mathrm{bind},g}\sim\frac{GM_hM_g}{R_h}
$$

$$
E_{\mathrm{esc}}\sim\frac{1}{2}M_gV_{\mathrm{esc}}^2
$$

**In plain language:** Removing gas demands energy comparable to its gravitational binding energy. Actual requirements vary with gas distribution, radiative losses and the wind's interaction with the halo.

### 9.10. Feedback energy balance

$$
\dot E_g=\dot E_{\mathrm{heat}}-\dot E_{\mathrm{rad}}-\dot E_{\mathrm{work}}-\dot E_{\mathrm{adv}}
$$

**In plain language:** Gas energy changes through feedback heating, radiative losses, work and the transport of energy across boundaries. Terms must be defined consistently for the chosen control volume.

### 9.11. Self-regulation by vertical momentum balance

Schematic equilibrium, with effective feedback momentum per stellar mass p_star/m_star and geometry/coupling factor f_p:

$$
P_{\mathrm{mid}}\sim f_p\frac{p_{\star}}{m_{\star}}\Sigma_{\mathrm{SFR}}
$$

**In plain language:** In feedback-regulated disks, stellar energy and momentum maintain turbulent or other pressure that supports the gas against its weight. The proportionality factor depends on geometry and feedback coupling.

### 9.12. Preventive and ejective feedback

Illustrative parametrization of halo gas delivery and removal:

$$
\dot M_{\mathrm{in}}=f_{\mathrm{prevent}}f_b\dot M_h+\dot M_{\mathrm{recycle}}
$$

$$
\dot M_{\mathrm{out}}=\eta\psi
$$

**In plain language:** Preventive feedback reduces delivery of gas to the star-forming reservoir. Ejective feedback removes gas already present, and some removed gas may later return.

### 9.13. Morphological stabilization of gas

$$
Q_g=\frac{\kappa\sigma_g}{\pi G\Sigma_g}
$$

**In plain language:** A central bulge can raise orbital frequencies and help stabilize a gas disk against fragmentation. This proposed quenching pathway is not inevitable: gas can accumulate or be disturbed, and feedback remains important.

## 10. Supermassive black holes and active galactic nuclei

### 10.1. Eddington luminosity

Spherical electron-scattering balance in fully ionized hydrogen:

$$
L_{\mathrm{Edd}}=\frac{4\pi GM_{\mathrm{BH}}m_pc}{\sigma_T}
$$

**In plain language:** The Eddington luminosity is the radiation level at which outward electron-scattering force balances gravity in the idealized spherical model.

### 10.2. Accretion luminosity and black hole growth

$$
L_{\mathrm{bol}}=\epsilon_r\dot M_{\mathrm{acc}}c^2
$$

$$
\dot M_{\mathrm{BH}}=(1-\epsilon_r)\dot M_{\mathrm{acc}}
$$

$$
\lambda_{\mathrm{Edd}}=\frac{L_{\mathrm{bol}}}{L_{\mathrm{Edd}}}
$$

**In plain language:** Accretion onto a black hole converts part of the supplied rest-mass energy into radiation. Here epsilon_r is the radiative mass-energy efficiency, and mechanical or other energy losses are neglected in the growth relation.

### 10.3. Eddington-limited growth

Constant radiative efficiency and Eddington ratio, ignoring mergers:

$$
\tau_{\mathrm{Sal}}=\frac{\epsilon_r}{1-\epsilon_r}\frac{\sigma_Tc}{4\pi Gm_p\lambda_{\mathrm{Edd}}}
$$

$$
M_{\mathrm{BH}}(t)=M_{\mathrm{seed}}e^{t/\tau_{\mathrm{Sal}}}
$$

**In plain language:** A black hole accreting at a fixed fraction of its Eddington luminosity grows exponentially because the allowed luminosity increases with mass.

### 10.4. Bondi-Hoyle-Lyttleton accretion prescription

$$
\dot M_{\mathrm{BHL}}=\frac{4\pi\lambda_B G^2M_{\mathrm{BH}}^2\rho_{\infty}}{(c_s^2+v_{\mathrm{rel}}^2)^{3/2}}
$$

**In plain language:** An idealized massive object accretes more gas when its mass and surrounding density are larger or when gas is colder and relative motion slower. The dimensionless coefficient here is not the halo spin parameter; the interpolation is approximate and angular momentum may invalidate it.

### 10.5. Eddington accretion cap

$$
\dot M_{\mathrm{Edd}}=\frac{L_{\mathrm{Edd}}}{\epsilon_rc^2}
$$

$$
\dot M_{\mathrm{acc}}=\min(\dot M_{\mathrm{model}},\dot M_{\mathrm{Edd}})
$$

**In plain language:** Many simulations cap an uncertain gas accretion prescription at a conventional Eddington rate. Super-Eddington accretion can occur physically, so this is a modeling choice.

### 10.6. Black hole sphere of influence

$$
r_{\mathrm{infl}}=\frac{GM_{\mathrm{BH}}}{\sigma_{\star}^2}
$$

**In plain language:** A central black hole dominates stellar motions near the radius where its gravitational potential becomes comparable to the characteristic stellar velocity dispersion.

### 10.7. AGN feedback power

$$
\dot E_{\mathrm{AGN}}=\epsilon_f\epsilon_r\dot M_{\mathrm{acc}}c^2=\epsilon_fL_{\mathrm{bol}}
$$

**In plain language:** A fraction of the accretion luminosity can heat, accelerate or otherwise alter the surrounding gas. Mechanical jets may require a separate efficiency parametrization.

### 10.8. AGN wind energetics

$$
\dot p_{\mathrm{AGN}}=\dot M_wv_w
$$

$$
\dot E_{\mathrm{AGN,kin}}=\frac{1}{2}\dot M_wv_w^2
$$

$$
\zeta_p=\frac{\dot p_{\mathrm{AGN}}}{L_{\mathrm{bol}}/c}
$$

**In plain language:** Winds from active galactic nuclei carry energy and momentum. Comparing momentum flux with the direct radiation momentum rate constrains wind coupling, geometry and driving mechanisms.

### 10.9. Energy-regulated black hole growth

Simplified energy balance over the growth episode, ignoring mergers and additional losses:

$$
\frac{\epsilon_f\epsilon_r}{1-\epsilon_r}\Delta M_{\mathrm{BH}}c^2\sim E_{\mathrm{bind},g}
$$

**In plain language:** If black hole growth stops once its coupled energy is comparable to the binding energy of the gas, the surrounding galaxy helps determine how massive the black hole becomes. This is a toy model, not a universal mass law.

### 10.10. Momentum-regulated black hole mass scale

Idealized spherical isothermal bulge with gas fraction f_g and electron-scattering opacity kappa_es:

$$
M_{\sigma}\simeq\frac{f_g\kappa_{\mathrm{es}}}{\pi G^2}\sigma_{\star}^4
$$

**In plain language:** In a momentum-balanced shell model, an Eddington-driven wind can overcome the weight of surrounding gas above a black hole mass scaling as the fourth power of the bulge velocity dispersion.

### 10.11. Black hole-host galaxy scaling relations

$$
\log_{10}(\frac{M_{\mathrm{BH}}}{M_{\odot}})=a+b\log_{10}(\frac{\sigma_{\star}}{\sigma_0})
$$

$$
\log_{10}(\frac{M_{\mathrm{BH}}}{M_{\odot}})=a'+b'\log_{10}(\frac{M_{\mathrm{bulge}}}{M_0})
$$

**In plain language:** Central black hole masses correlate statistically with bulge velocity dispersion and bulge mass. These empirical relations have intrinsic scatter and selection-dependent fits.

### 10.12. AGN jet cavity power

For a pressure-equilibrated relativistic bubble:

$$
E_{\mathrm{cav}}=\frac{\gamma}{\gamma-1}PV=4PV\qquad(\gamma=4/3)
$$

$$
P_{\mathrm{cav}}\simeq\frac{4PV}{t_{\mathrm{age}}}
$$

**In plain language:** X-ray cavities excavated by AGN jets contain enthalpy. Their size, surrounding pressure and estimated age provide an approximate mechanical power.

### 10.13. Maintenance feedback criterion

$$
\langle P_{\mathrm{AGN,coupled}}\rangle\sim L_{\mathrm{cool}}
$$

**In plain language:** Repeated AGN activity may offset cooling in massive halos, preventing gas from condensing and reducing star formation. Time-averaged power balance is only part of the regulation problem.

### 10.14. Soltan argument

Let the bolometric AGN luminosity function per unit luminosity be Phi(L,t), with constant radiative efficiency and negligible merger losses:

$$
\rho_{\mathrm{BH,acc}}(t)=\frac{1-\epsilon_r}{\epsilon_rc^2}\int_0^tdt'\int_0^{\infty}L\Phi(L,t')\,dL
$$

**In plain language:** The integrated light emitted by active nuclei provides an estimate of the cosmic black hole mass density accumulated through radiatively efficient accretion, corrected for obscuration and uncertainties in luminosities and efficiency.

## 11. Mergers, tidal interactions and galaxy environments

### 11.1. Galaxy merger mass ratio

$$
\mu_{\mathrm{merger}}=\frac{M_2}{M_1}\qquad(M_2\leq M_1)
$$

**In plain language:** The ratio distinguishes more equal-mass mergers from smaller accretion events. Thresholds for major and minor mergers are conventional and depend on which mass and epoch are used.

### 11.2. Orbital decay timescale

Approximate circular orbit in a singular isothermal halo, constant satellite mass:

$$
t_{\mathrm{df}}\simeq\frac{1.17V_cr_i^2}{GM_{\mathrm{sat}}\ln\Lambda_C}
$$

**In plain language:** Dynamical friction causes satellites to lose orbital energy. Massive satellites sink faster under these assumptions; mass stripping, orbital eccentricity and halo structure can materially change the time.

### 11.3. Tidal radius

Low-mass satellite on a circular orbit in a spherical host:

$$
r_t^3\simeq\frac{Gm(\lt r_t)}{\Omega^2-\Phi_h''(R)}
$$

$$
r_t\simeq R[\frac{m(\lt r_t)}{(3-d\ln M_h/d\ln R)M_h(\lt R)}]^{1/3}
$$

**In plain language:** A satellite retains material where its own gravity can resist the host's differential gravity. The tidal radius shrinks as the satellite loses mass or moves deeper into the host, in appropriate host profiles.

### 11.4. Tidal disruption density criterion

Order-of-magnitude estimate using the same circular-orbit approximation:

$$
\bar\rho_{\mathrm{sat}}(\lt r_t)\simeq(3-\frac{d\ln M_h}{d\ln R})\bar\rho_h(\lt R)
$$

**In plain language:** A satellite's outer low-density material is vulnerable to stripping when the host tidal field is strong relative to its internal gravity.

### 11.5. Tidal heating in the impulse approximation

Distant, rapid encounter with a point-mass perturber M_p, impact parameter b, speed V and an isotropic target:

$$
\Delta E(r)/m\simeq\frac{4G^2M_p^2r^2}{3b^4V^2}
$$

**In plain language:** A rapid flyby gives differential velocity kicks to stars, depositing more energy in the outskirts. Slow encounters require adiabatic corrections.

### 11.6. Differential tidal acceleration

Linearized about the center of a satellite:

$$
\Delta a_i=-\sum_j\frac{\partial^2\Phi_h}{\partial x_i\partial x_j}r_j
$$

**In plain language:** The tidal tensor describes how gravity varies across an extended object. It stretches or compresses directions and can create streams, distort disks and remove material.

### 11.7. Ram pressure

$$
P_{\mathrm{ram}}=\rho_{\mathrm{ICM}}v_{\mathrm{rel}}^2
$$

**In plain language:** A galaxy moving through surrounding hot gas experiences pressure that can remove or compress its interstellar medium, especially in clusters.

### 11.8. Gunn-Gott stripping criterion

Thin disk dominated by the stellar vertical restoring force, with approximately face-on wind:

$$
\rho_{\mathrm{ICM}}v_{\mathrm{rel}}^2\gtrsim2\pi G\Sigma_{\star}(R)\Sigma_g(R)
$$

**In plain language:** Gas is susceptible to stripping where ram pressure exceeds the approximate gravitational restoring force per area. Orientation, gas gravity and multiphase structure modify the criterion.

### 11.9. Stripping radius for exponential gas and stellar disks

Under the previous Gunn-Gott assumptions:

$$
R_{\mathrm{strip}}=\frac{\ln(2\pi G\Sigma_{\star,0}\Sigma_{g,0}/P_{\mathrm{ram}})}{R_{\star,d}^{-1}+R_{g,d}^{-1}}
$$

**In plain language:** The estimated stripping boundary moves inward as external gas pressure increases. A nonpositive radius indicates pressure above the model's central restoring threshold.

### 11.10. Orbital-energy conservation in a dry merger

Simplified virialized homologous systems with binding energy proportional to minus GM squared over radius:

$$
C_f\frac{G(M_1+M_2)^2}{R_f}=C_1\frac{GM_1^2}{R_1}+C_2\frac{GM_2^2}{R_2}-E_{\mathrm{orb}}
$$

**In plain language:** In an idealized dissipationless merger without mass loss, final size follows from initial binding energies and orbital energy. The structural coefficients encode the internal mass profiles.

### 11.11. Size growth by minor mergers

Homologous collisionless systems on a parabolic orbit, no energy or mass losses, with xi=M2/M1 and epsilon=(sigma2/sigma1)^2:

$$
\frac{R_f}{R_1}\simeq\frac{(1+\xi)^2}{1+\xi\epsilon}
$$

$$
\frac{\sigma_f^2}{\sigma_1^2}\simeq\frac{1+\xi\epsilon}{1+\xi}
$$

**In plain language:** Accreting low-dispersion satellites can increase galaxy size faster than mass by depositing stars at larger radii. Real mergers can transfer energy to dark matter and lose material.

### 11.12. Merger-induced starburst prescription

$$
\Delta M_{\star,\mathrm{formed}}=e_{\mathrm{burst}}(M_{g,1}+M_{g,2})
$$

$$
e_{\mathrm{burst}}=A\mu_{\mathrm{merger}}^{\gamma}
$$

**In plain language:** Mergers can trigger rapid gas inflows and bursts of star formation. Many semi-analytic models describe the fraction consumed with an empirically calibrated mass-ratio dependence.

### 11.13. Pair-based merger rate

$$
\mathcal{R}_{\mathrm{merger}}\simeq\frac{C_{\mathrm{merge}}f_{\mathrm{pair}}}{t_{\mathrm{obs}}}
$$

**In plain language:** An observed close-pair fraction can be converted into a merger rate using the probability that a pair merges and the time it remains observable. Selection and mass-ratio conventions affect the conversion.

### 11.14. Environmental quenching efficiency

$$
\epsilon_{\mathrm{env}}=\frac{f_{q,\mathrm{dense}}-f_{q,\mathrm{ref}}}{1-f_{q,\mathrm{ref}}}
$$

**In plain language:** At fixed stellar mass and other controlled variables, this statistic measures the excess fraction of quenched galaxies in a denser environment relative to a reference population. It does not by itself establish the cause of quenching.

### 11.15. Projected environmental density

$$
\Sigma_N=\frac{N}{\pi d_N^2}
$$

**In plain language:** The distance to the Nth selected projected neighbor estimates local galaxy density. Velocity cuts, survey boundaries and tracer completeness affect the measurement.

## 12. Stellar populations, radiation and observable galaxy properties

### 12.1. Stellar population synthesis

$$
L_{\lambda}(t)=\int_0^t\psi(t')\ell_{\lambda}(t-t',Z(t'))dt'
$$

**In plain language:** A galaxy spectrum is the sum of light from stellar populations formed at different times and metallicities. The single-age population spectrum ell is normalized per unit stellar birth mass.

### 12.2. Surviving stellar mass from population synthesis

$$
M_{\star}(t)=\int_0^t\psi(t')[1-\mathcal{R}(t-t',Z(t'))]dt'
$$

**In plain language:** The observed surviving stellar mass differs from the total stellar birth mass because aging stars return material to gas. This assumes only in-situ formation.

### 12.3. Mass-to-light ratio

$$
\Upsilon_{\lambda}=\frac{M_{\star}}{L_{\lambda}}
$$

**In plain language:** The ratio converts light to stellar mass. It depends on age, metallicity, IMF, dust treatment and the wavelength band.

### 12.4. Absolute magnitude and color

$$
M_{\lambda}-M_{\lambda,\odot}=-2.5\log_{10}(L_{\lambda}/L_{\lambda,\odot})
$$

$$
m_1-m_2=-2.5\log_{10}(F_1/F_2)+C_{12}
$$

**In plain language:** Magnitudes describe logarithmic brightness, and colors compare flux in different bands. The zero-point term depends on the photometric system and properly defined band fluxes.

### 12.5. Dust extinction and attenuation

For a simple absorbing screen:

$$
F_{\lambda,\mathrm{obs}}=F_{\lambda,\mathrm{int}}e^{-\tau_{\lambda}}
$$

$$
A_{\lambda}=1.086\tau_{\lambda}
$$

$$
\tau_{\lambda}=\int\kappa_{\lambda}\rho_d\,dl
$$

**In plain language:** Dust reduces transmitted light along the line of sight. In real galaxies, scattering and mixed star-dust geometries make effective attenuation more complex than a uniform screen.

### 12.6. Infrared energy balance

If absorbed radiation is entirely reradiated thermally by dust:

$$
L_{\mathrm{IR}}\simeq\int[L_{\lambda,\mathrm{int}}-L_{\lambda,\mathrm{esc}}]\,d\lambda
$$

**In plain language:** Dust re-emits absorbed energy in the infrared. The escaping luminosity must include radiation leaving in all directions, and heating by older stars or AGN must be considered when estimating star formation.

### 12.7. Modified blackbody dust emission

Optically thin, single-temperature model:

$$
\kappa_{\nu}=\kappa_0(\nu/\nu_0)^{\beta_d}
$$

$$
L_{\nu}=4\pi M_d\kappa_{\nu}B_{\nu}(T_d)
$$

$$
B_{\nu}(T)=\frac{2h\nu^3}{c^2}\frac{1}{e^{h\nu/(k_BT)}-1}
$$

**In plain language:** Dust emits approximately thermal radiation modified by its frequency-dependent opacity. Infrared spectra can estimate dust temperature and mass, subject to degeneracies and temperature mixtures.

### 12.8. Star formation rate indicators

$$
\psi=C_{\mathrm{UV}}L_{\nu,\mathrm{UV}}
$$

$$
\psi=C_{\mathrm{H}\alpha}L_{\mathrm{H}\alpha}
$$

$$
\psi=C_{\mathrm{IR}}L_{\mathrm{IR}}
$$

**In plain language:** Ultraviolet light, hydrogen recombination lines and infrared emission trace star formation over different timescales. Conversion coefficients depend on IMF, extinction, metallicity, star formation history and calibration; not every contribution is due to young stars.

### 12.9. Hydrogen recombination luminosity

Ionization equilibrium, case-B recombination:

$$
L_{\mathrm{H}\alpha}=h\nu_{\mathrm{H}\alpha}\frac{\alpha_{\mathrm{H}\alpha}^{\mathrm{eff}}}{\alpha_B}Q_{\mathrm{H,abs}}
$$

**In plain language:** H-alpha luminosity tracks ionizing photons absorbed by hydrogen gas. Photon escape, absorption by dust or alternative ionization sources alter its relation to star formation.

### 12.10. Neutral atomic hydrogen mass from 21-centimeter flux

Optically thin line, observed integrated flux in Jy km/s and luminosity distance in Mpc:

$$
\frac{M_{\mathrm{HI}}}{M_{\odot}}=\frac{2.356\times10^5}{1+z}(\frac{D_L}{\mathrm{Mpc}})^2\frac{\int S_{\nu}dv}{\mathrm{Jy\,km\,s^{-1}}}
$$

**In plain language:** The integrated 21-centimeter emission line measures neutral atomic hydrogen mass when self-absorption is negligible.

### 12.11. Molecular gas mass from CO

$$
M_{\mathrm{mol}}=\alpha_{\mathrm{CO}}L'_{\mathrm{CO}(1-0)}
$$

$$
L'_{\mathrm{CO}}=3.25\times10^7\frac{S_{\mathrm{CO}}\Delta v\,D_L^2}{(1+z)^3\nu_{\mathrm{obs}}^2}
$$

**In plain language:** CO rotational emission provides an indirect molecular gas tracer. The numerical expression assumes Jy km/s, Mpc and GHz, giving brightness-temperature luminosity in K km/s pc squared. The conversion factor depends on metallicity, excitation and whether helium is included.

### 12.12. Nebular ionization parameter

For a central ionizing source and hydrogen density n_H at radius r:

$$
U=\frac{Q_H}{4\pi r^2n_Hc}
$$

**In plain language:** The ionization parameter compares the density of hydrogen-ionizing photons with the gas density and influences emission-line ratios.

### 12.13. Strong-line metallicity diagnostic

$$
R_{23}=\frac{I([\mathrm{O\,II}])+I([\mathrm{O\,III}])}{I(\mathrm{H}\beta)}
$$

$$
O_{32}=\frac{I([\mathrm{O\,III}])}{I([\mathrm{O\,II}])}
$$

**In plain language:** Oxygen and hydrogen line ratios help infer gas metallicity and ionization. The conventional R23 oxygen line set includes the 3726+3729 and 4959+5007 doublets. R23 is double-valued in metallicity and requires calibrated interpretation.

### 12.14. Surface brightness dimming

Bolometric surface brightness for a resolved source:

$$
I_{\mathrm{obs}}=\frac{I_{\mathrm{em}}}{(1+z)^4}
$$

**In plain language:** Cosmic expansion strongly reduces observed surface brightness. Monochromatic and finite-band measurements require the corresponding spectral or K corrections.

### 12.15. Luminosity and angular-diameter distances

$$
F=\frac{L}{4\pi D_L^2}
$$

$$
R=\theta D_A
$$

$$
D_L=(1+z)^2D_A
$$

**In plain language:** Observed flux and angular size determine intrinsic luminosity and physical size using cosmological distances. The distance relation assumes metric gravity, photon conservation and standard light propagation.

### 12.16. Equivalent width

Rest-frame emission line, with approximately constant continuum across the line:

$$
W_{\lambda}=\int\frac{F_{\lambda}-F_{\lambda,\mathrm{cont}}}{F_{\lambda,\mathrm{cont}}}\,d\lambda
$$

$$
W_{\mathrm{obs}}=(1+z)W_{\mathrm{rest}}
$$

**In plain language:** Equivalent width compares line emission with the underlying continuum and can trace recent star formation relative to older stars. Here the sign convention is positive for emission.

### 12.17. Gravitational lensing convergence

For a single thin lens:

$$
\kappa(R)=\frac{\Sigma(R)}{\Sigma_{\mathrm{crit}}}
$$

$$
\Sigma_{\mathrm{crit}}=\frac{c^2}{4\pi G}\frac{D_s}{D_lD_{ls}}
$$

**In plain language:** The gravitational lensing strength of a foreground galaxy depends on its projected mass density and on the distances between observer, lens and background source. The distances here are angular-diameter distances.

### 12.18. Galaxy-galaxy weak lensing

For azimuthally averaged lensing by a foreground population, with a circularly averaged projected mass density:

$$
\Delta\Sigma(R)=\bar\Sigma(\lt R)-\Sigma(R)
$$

$$
\gamma_t(R)=\frac{\Delta\Sigma(R)}{\Sigma_{\mathrm{crit}}}
$$

**In plain language:** Tangential distortions of background galaxies constrain the difference between average enclosed projected mass density and local projected density. This allows average galaxy halo masses to be estimated statistically. Observed reduced shear requires a correction when convergence is not negligible.

## 13. Galaxy populations, scaling relations and cosmic evolution

### 13.1. Schechter luminosity function

$$
\phi(L)dL=\phi_0(L/L_0)^{\alpha}e^{-L/L_0}\frac{dL}{L_0}
$$

**In plain language:** The luminosity function describes galaxy abundance at different luminosities. It combines a power-law faint end with a rapid decline above a characteristic luminosity.

### 13.2. Schechter stellar mass function

$$
\phi(M_{\star})dM_{\star}=\phi_0(M_{\star}/M_0)^{\alpha}e^{-M_{\star}/M_0}\frac{dM_{\star}}{M_0}
$$

$$
\frac{dn}{d\log_{10}M_{\star}}=\ln(10)\,\phi_0(M_{\star}/M_0)^{\alpha+1}e^{-M_{\star}/M_0}
$$

**In plain language:** The stellar mass function counts galaxies by their stellar mass. The slope changes by one when expressed per logarithmic mass interval instead of per unit mass.

### 13.3. Integrated number and luminosity density

For an ideal Schechter function integrated from zero to infinity:

$$
n_g=\phi_0\Gamma(\alpha+1)\qquad(\alpha>-1)
$$

$$
j_L=\phi_0L_0\Gamma(\alpha+2)\qquad(\alpha>-2)
$$

**In plain language:** Integrating the luminosity function gives galaxy number density or total luminosity density if the faint-end slope permits convergence. Otherwise a physical or sample lower limit is essential.

### 13.4. Galaxy stellar mass density

$$
\rho_{\star}(z)=\int_0^{\infty}M_{\star}\phi(M_{\star},z)dM_{\star}
$$

**In plain language:** The cosmic stellar mass density sums the surviving stellar mass of the galaxy population per comoving volume. Treatment of diffuse intrahalo light and completeness must be consistent.

### 13.5. Cosmic star formation rate density

$$
\rho_{\mathrm{SFR}}(z)=\int_0^{\infty}\psi(M_{\star},z)\phi(M_{\star},z)dM_{\star}
$$

Historical Madau-Dickinson (2014) fit, for their Salpeter-IMF calibration and redshift range:

$$
\rho_{\mathrm{SFR}}(z)\simeq\frac{0.015(1+z)^{2.7}}{1+[(1+z)/2.9]^{5.6}}M_{\odot}\,\mathrm{yr}^{-1}\,\mathrm{Mpc}^{-3}
$$

**In plain language:** The total comoving star formation rate rose early in cosmic history, reached a maximum near redshift two in this classic fit, and subsequently declined. More recent observational calibrations and high-redshift samples can revise the fit.

### 13.6. Integrated cosmic stellar mass growth

Instantaneous recycling, counting all surviving stars and remnants including stripped stars:

$$
\rho_{\star}(z)=(1-\mathcal{R})\int_z^{\infty}\frac{\rho_{\mathrm{SFR}}(z')}{(1+z')H(z')}\,dz'
$$

**In plain language:** Integrating the cosmic star formation history gives the cumulative surviving stellar density, after accounting for material returned to gas.

### 13.7. Stellar mass-function continuity equation

$$
\frac{\partial\phi}{\partial t}+\frac{\partial(\dot M_{\star}\phi)}{\partial M_{\star}}=S_{\mathrm{merge}}+S_{\mathrm{other}}
$$

**In plain language:** Galaxies move through stellar-mass bins as they form stars or accrete mass. Sources and sinks represent changes in abundance, for example from coalescence; merger mass growth must not be double counted across the transport and source terms.

### 13.8. Quenched fraction

$$
f_q(M_{\star},z)=\frac{n_q(M_{\star},z)}{n_q(M_{\star},z)+n_{\mathrm{SF}}(M_{\star},z)}
$$

**In plain language:** The quenched fraction tracks the growth of the population with little ongoing star formation. Its value depends on the adopted specific-star-formation-rate or color criterion.

### 13.9. Stellar-to-halo mass relation

Common double-power-law empirical parametrization:

$$
\frac{M_{\star}}{M_h}=\frac{2N}{(M_h/M_1)^{-\beta}+(M_h/M_1)^{\gamma}}
$$

**In plain language:** Stellar conversion efficiency varies with halo mass, usually peaking at intermediate masses. Stellar feedback at low masses and other inefficiencies at high masses contribute to the trend.

### 13.10. Abundance matching

Simplest monotonic, scatter-free one-galaxy-per-halo or subhalo model:

$$
n_g(>M_{\star})=n_{h+\mathrm{sub}}(>M_h)
$$

**In plain language:** Matching cumulative galaxy and halo abundances estimates a statistical mapping between stellar and halo mass. Satellite histories, scatter, halo mass definitions and selection require more sophisticated implementations.

### 13.11. Halo occupation distribution

$$
\langle N_g(M_h)\rangle=\langle N_{\mathrm{cen}}(M_h)\rangle+\langle N_{\mathrm{sat}}(M_h)\rangle
$$

$$
n_g=\int dM_h\frac{dn_h}{dM_h}\langle N_g(M_h)\rangle
$$

**In plain language:** Halo occupation models describe the expected number of central and satellite galaxies meeting a selection criterion within halos of different masses.

### 13.12. Galaxy correlation function and bias

$$
dP=n_g^2[1+\xi_{gg}(r)]dV_1dV_2
$$

$$
\xi_{gg}(r)\simeq b_g^2\xi_{mm}(r)
$$

**In plain language:** Galaxy clustering measures the excess probability of finding galaxy pairs at a given separation. On sufficiently large scales, galaxy bias relates their clustering to matter clustering.

### 13.13. Baryonic Tully-Fisher relation

$$
M_b=A_{\mathrm{TF}}V_f^{\alpha_{\mathrm{TF}}}
$$

**In plain language:** Rotationally supported galaxies obey an empirical relation between total disk baryonic mass and outer rotation speed, often with a slope close to four. The relation constrains the coupling between baryons and gravitational potential.

### 13.14. Faber-Jackson relation

$$
L\propto\sigma_{\star}^{\gamma}
$$

**In plain language:** More luminous early-type galaxies generally have higher stellar velocity dispersions. The classical slope near four is not universal and depends on sample, luminosity and band.

### 13.15. Fundamental plane

$$
\log R_e=a\log\sigma_{\star}+b\log\langle I\rangle_e+c_0
$$

$$
R_e\propto\sigma_{\star}^2/(\langle I\rangle_e\Upsilon)
$$

**In plain language:** Early-type galaxies occupy a relation among size, dispersion and mean surface brightness. The second expression is the homologous virial expectation; changes in mass-to-light ratio, structure and dark matter tilt the observed plane.

### 13.16. Mass-size relation

$$
R_e=R_0(M_{\star}/M_0)^{\alpha}(1+z)^{\beta}
$$

**In plain language:** Galaxies at a given stellar mass may have different characteristic sizes depending on their star formation state and cosmic epoch. The exponents summarize empirical trends, not individual growth paths.

### 13.17. Galaxy specific angular momentum relation

$$
j_{\star}=j_0(M_{\star}/M_0)^{\alpha_j}
$$

**In plain language:** Stellar angular momentum scales with stellar mass, with rotating disks and spheroids occupying different statistical relations. The exponent and normalization depend on the sample and measurement method.

### 13.18. Hydrogen reionization balance

One-zone volume filling-factor model:

$$
\frac{dQ_{\mathrm{HII}}}{dt}=\frac{\dot n_{\mathrm{ion,esc}}}{\bar n_{H,0}}-\frac{Q_{\mathrm{HII}}}{t_{\mathrm{rec}}}
$$

$$
\dot n_{\mathrm{ion,esc}}=f_{\mathrm{esc}}\xi_{\mathrm{ion}}\rho_{\mathrm{UV}}
$$

$$
t_{\mathrm{rec}}^{-1}\simeq C_{\mathrm{HII}}\alpha_B(T)\bar n_{H,0}(1+z)^3
$$

**In plain language:** Escaping ionizing radiation from early galaxies and other sources competes with hydrogen recombinations. The photon-production efficiency and escape fraction connect galaxy light to reionization. The displayed recombination approximation neglects the extra electrons from helium.

### 13.19. Comoving survey volume

For a homogeneous, isotropic cosmology:

$$
\frac{dV_c}{dz\,d\Omega}=\frac{cD_M^2(z)}{H(z)}
$$

**In plain language:** The volume probed by a survey in a given redshift and angular interval is determined by the expansion rate and transverse comoving distance. This converts observed counts into comoving densities.

### 13.20. Galaxy luminosity-function estimation

For a simple flux-limited sample, within a luminosity bin of width Delta L:

$$
\phi(L)\simeq\frac{1}{\Delta L}\sum_{i\in\mathrm{bin}}\frac{1}{V_{\mathrm{max},i}}
$$

**In plain language:** Each detected galaxy is weighted by the inverse volume over which it could have been detected. This corrects a simple flux-limited selection, assuming negligible evolution and a reliable survey selection function; density fluctuations can still bias the estimator.

## 14. Galaxy evolution simulations and numerical models

### 14.1. Cosmological particle trajectories

Comoving positions x and peculiar gravitational potential phi in Newtonian gravity on subhorizon scales:

$$
\ddot{\mathbf{x}}+2H\dot{\mathbf{x}}=-\frac{1}{a^2}\nabla_{\mathbf{x}}\phi
$$

$$
\nabla_{\mathbf{x}}^2\phi=4\pi Ga^2(\rho-\bar\rho)
$$

**In plain language:** Expanding-universe N-body simulations follow gravitational motions relative to the Hubble flow, using density fluctuations as sources of the peculiar potential.

### 14.2. Gravitational softening

Example of Plummer softening for a simulation particle of mass m:

$$
\Phi_{\epsilon}(r)=-\frac{Gm}{\sqrt{r^2+\epsilon^2}}
$$

$$
\mathbf{a}_{\epsilon}=-\frac{Gm\mathbf{r}}{(r^2+\epsilon^2)^{3/2}}
$$

**In plain language:** Numerical simulations often soften the force below a chosen spatial scale to reduce artificial close-encounter scattering. The softening length must balance accuracy and numerical stability.

### 14.3. Ideal magnetohydrodynamics

SI units, ideal conductivity and negligible viscosity:

$$
\rho\frac{D\mathbf{v}}{Dt}=-\nabla P-\rho\nabla\Phi+\frac{(\nabla\times\mathbf{B})\times\mathbf{B}}{\mu_0}
$$

$$
\frac{\partial\mathbf{B}}{\partial t}=\nabla\times(\mathbf{v}\times\mathbf{B})
$$

$$
\nabla\cdot\mathbf{B}=0
$$

**In plain language:** Magnetic fields can support gas, transmit stresses and influence feedback and transport. Ideal MHD evolves them with the conducting flow while preserving the divergence-free magnetic constraint.

### 14.4. Smoothed-particle hydrodynamics density

$$
\rho_i=\sum_jm_jW(|\mathbf{r}_i-\mathbf{r}_j|,h_i)
$$

**In plain language:** Particle-based hydrodynamics estimates gas density by smoothing nearby particle masses with a normalized kernel of characteristic length h_i.

### 14.5. Finite-volume conservation

Generic conservation law on a fixed grid:

$$
\frac{\partial\mathbf{U}}{\partial t}+\nabla\cdot\mathbf{F}=\mathbf{S}
$$

$$
\mathbf{U}_i^{n+1}=\mathbf{U}_i^n-\frac{\Delta t}{V_i}\sum_{f}A_f\mathbf{F}_f+\Delta t\,\mathbf{S}_i
$$

**In plain language:** Grid and moving-mesh hydrodynamics update cell-averaged conserved quantities from fluxes across their faces plus source terms. Moving meshes need corresponding moving-face fluxes.

### 14.6. Courant timestep criterion

$$
\Delta t\leq C_{\mathrm{CFL}}\frac{\Delta x}{|\mathbf{v}|+c_s}
$$

**In plain language:** Hydrodynamic timesteps must resolve the propagation of information across cells. More complete schemes consider magnetic waves, mesh motion, accelerations and cooling times.

### 14.7. Jeans resolution criterion

$$
\lambda_J\geq N_J\Delta x
$$

**In plain language:** A simulation must resolve gravitational instability by several spatial elements to avoid artificial fragmentation. The required number depends on the numerical method and the physics being studied.

### 14.8. Stochastic star particle formation

Constant local gas consumption rate per unit mass over a short timestep, with the whole gas element converted probabilistically:

$$
p_{\mathrm{form}}=1-e^{-\epsilon_{\mathrm{ff}}\Delta t/t_{\mathrm{ff}}}
$$

**In plain language:** If actual individual stars and clouds cannot be resolved, simulations can represent star formation by probabilistically converting eligible gas into stellar population particles. This prescription reproduces the specified average consumption law.

### 14.9. Resolution and model convergence

$$
Q_{\mathrm{sim}}(\Delta x,m_{\mathrm{res}})\longrightarrow Q_{\mathrm{phys}}\qquad(\Delta x,m_{\mathrm{res}}\to0)
$$

**In plain language:** Reliable predictions should be tested for sensitivity to numerical resolution and model choices. A phenomenological subgrid model may not have a simple resolution-independent limit; strong and weak convergence tests distinguish whether it is held fixed or recalibrated.

## References and further reading

- Houjun Mo, Frank van den Bosch and Simon White, [Galaxy Formation and Evolution](https://pages.astro.umd.edu/~rmushotz/ASTRO620/MBW_Book_Galaxy.pdf), Cambridge University Press.
- Jo Bovy, [Dynamics and Astrophysics of Galaxies](https://galaxiesbook.org/).
- Rachel Somerville and Romeel Davé, [Physical Models of Galaxy Formation in a Cosmological Framework](https://arxiv.org/abs/1412.2712).
- Onsi Fakhouri, Chung-Pei Ma and Michael Boylan-Kolchin, [The Merger Rates and Mass Assembly Histories of Dark Matter Haloes in the Two Millennium Simulations](https://arxiv.org/abs/1001.2304).
- Robert Kennicutt, [The Global Schmidt Law in Star Forming Galaxies](https://arxiv.org/abs/astro-ph/9712213).
- Simon Lilly and collaborators, [Gas-regulation of galaxies](https://arxiv.org/abs/1303.5059).
- Piero Madau and Mark Dickinson, [Cosmic Star Formation History](https://arxiv.org/abs/1403.0007).

The reference is a broad selection, not an exhaustive catalog of specialized galactic dynamics, stellar evolution, astrochemistry, radiative transfer, cosmology, or simulations. Empirical parameters should be rechecked against the appropriate source, sample, and calibration before quantitative application.
