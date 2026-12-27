# The main equations of stellar structure and evolution

Stellar evolution describes how stars form, settle into hydrostatic equilibrium, generate energy through nuclear reactions, change their internal structure and chemical composition, lose mass, interact with companions, and eventually become compact remnants or undergo destructive explosions.

This reference presents the main equations of stellar evolution and the associated fields of stellar astrophysics. Each equation is accompanied by a plain-language explanation in English and, where necessary, the assumptions that limit its validity.

**Conventions:** SI units are used unless otherwise stated. The radial coordinate is $r$, enclosed mass is $m(r)$, and total stellar mass, radius and luminosity are $M,R,L$. The symbols $P,\rho,T$ denote total pressure, mass density and absolute temperature. For ordinary nonrelativistic stellar structure, $\rho$ is rest-mass density to the accuracy of the Newtonian approximation. In the relativistic compact-star equations, the mass-equivalent total energy density is used instead, as explicitly stated. Solar units are $M_\odot,R_\odot,L_\odot$.

## 1. Fundamental equations of stellar structure

A standard one-dimensional stellar evolution model approximates a star as spherical and follows its slowly changing structure in a Lagrangian mass coordinate. It simultaneously solves the equations of mass conservation, hydrostatic equilibrium, energy conservation, energy transport and chemical evolution.

### 1.1. Mass conservation and enclosed mass

$$
\frac{dm}{dr}=4\pi r^2\rho
$$

$$
m(r)=4\pi\int_0^r\rho(r')r'^2\,dr'
$$

**In plain language:** The mass inside a given radius is obtained by adding the mass of all spherical layers inside it. The rate at which enclosed mass increases with radius depends on the local density and the surface area of the layer.

### 1.2. Hydrostatic equilibrium

$$
\frac{dP}{dr}=-\frac{Gm(r)\rho(r)}{r^2}
$$

**In plain language:** A stable, nonrotating star is supported by an outward pressure-gradient force balancing inward gravity. Pressure must generally decrease from the center toward the surface.

### 1.3. Stellar equations in Lagrangian mass coordinates

$$
\frac{dr}{dm}=\frac1{4\pi r^2\rho}
$$

$$
\frac{dP}{dm}=-\frac{Gm}{4\pi r^4}
$$

**In plain language:** Instead of following fixed locations in space, stellar evolution calculations often follow shells labeled by the mass contained within them. This is useful because stars expand or contract as their structure changes.

### 1.4. Gravitational acceleration and potential

**For a spherically symmetric Newtonian star:**

$$
g(r)=\frac{Gm(r)}{r^2}
$$

$$
\nabla^2\Phi=4\pi G\rho,
\qquad \mathbf g=-\nabla\Phi
$$

**In plain language:** The gravity at a particular radius depends on the mass enclosed within that radius. The Poisson equation relates the matter distribution to the gravitational potential.

### 1.5. Energy conservation in a stellar mass shell

**With internal energy per unit mass $u$ excluding the nuclear rest-mass energy counted separately in $\epsilon_{\mathrm{nuc}}$:**

$$
\frac{\partial L_r}{\partial m}
=\epsilon_{\mathrm{nuc}}-\epsilon_{\mathrm{loss}}
-\frac{Du}{Dt}
-P\frac{D}{Dt}\left(\frac1\rho\right)
$$

**In plain language:** The luminosity passing through a stellar shell changes according to nuclear energy generation, energy losses such as escaping neutrinos, changes in stored internal energy, and work associated with expansion or compression. Stellar evolution codes must use a consistent energy convention so that nuclear reaction energies and composition-dependent terms are not counted twice.

### 1.6. Gravitational or gravothermal energy term

$$
\epsilon_{\mathrm{grav}}=
-\frac{Du}{Dt}
-P\frac{D}{Dt}\left(\frac1\rho\right)
$$

**At fixed composition:**

$$
\epsilon_{\mathrm{grav}}=-T\frac{Ds}{Dt}
$$

**In plain language:** Changes in a star's structure can release or absorb energy even when nuclear reactions are weak. Contracting stellar regions can heat up and radiate, while expanding regions can store or use energy. When composition changes, the full thermodynamic relation or equivalent composition corrections are required.

### 1.7. Temperature-gradient equation

$$
\nabla=\frac{d\ln T}{d\ln P}
$$

$$
\frac{dT}{dm}=
-\frac{GmT}{4\pi r^4P}\nabla
$$

**In plain language:** The stellar temperature profile is related to the pressure profile. The dimensionless temperature gradient is determined by the dominant energy-transport process, especially radiative diffusion or convection.

### 1.8. Central and surface boundary conditions

**At a regular center without a point source:**

$$
r(0)=0,\qquad L_r(0)=0
$$

**At the outer model boundary:**

$$
r(M)=R,\qquad L_r(M)=L
$$

**In plain language:** A stellar model must have a regular center and match an appropriate atmosphere at the surface. The pressure and temperature at the outer boundary are supplied by atmospheric models or approximate atmosphere relations; the radius and luminosity are determined consistently with the interior.

### 1.9. Radial hydrodynamic equation

**For a spherical Newtonian fluid with radial velocity $v=Dr/Dt$:**

$$
\frac{Dv}{Dt}=
-\frac1\rho\frac{\partial P}{\partial r}
-\frac{Gm}{r^2}
$$

**In plain language:** When hydrostatic balance fails, stellar matter accelerates according to the difference between pressure forces and gravity. This dynamical equation is necessary for describing pulsations, collapse and shocks.

### 1.10. Chemical mixing by diffusion

**For an isotope mass fraction $X_i$, with a one-dimensional effective mixing coefficient $D_{\mathrm{mix}}$:**

$$
\left(\frac{\partial X_i}{\partial t}\right)_m
=\left(\frac{\partial X_i}{\partial t}\right)_{\mathrm{nuc}}
+\frac{\partial}{\partial m}
\left[
(4\pi r^2\rho)^2D_{\mathrm{mix}}
\frac{\partial X_i}{\partial m}
\right]
$$

**In plain language:** Stellar composition changes through nuclear reactions and through redistribution of chemical elements. Convection and other mixing processes can often be approximated as diffusion in a one-dimensional model. Some advective transport and microscopic diffusion processes require additional terms.

## 2. Stellar matter, pressure and thermodynamics

### 2.1. Chemical mass fractions

$$
X+Y+Z=1
$$

**In plain language:** Stellar material is commonly divided into hydrogen mass fraction $X$, helium mass fraction $Y$, and metallicity $Z$, the mass fraction of all elements heavier than helium. These initial abundances and their subsequent evolution influence opacity, nuclear burning and stellar lifetimes.

### 2.2. Ideal-gas equation of state

**For a nondegenerate, nonrelativistic gas:**

$$
P_{\mathrm{gas}}=\frac{\rho k_BT}{\mu m_u}
$$

**In plain language:** Gas pressure increases with density and temperature, and decreases as the average mass per free particle increases. The mean molecular weight depends on chemical composition and ionization.

### 2.3. Mean molecular weight

**For a fully ionized gas whose isotope mass fractions are $X_i$, nuclear charges are $Z_i$ and mass numbers are $A_i$:**

$$
\frac1\mu=\sum_i\frac{(1+Z_i)X_i}{A_i}
$$

**Common hydrogen–helium–metal approximation:**

$$
\frac1\mu\simeq2X+\frac34Y+\frac12Z
$$

**In plain language:** The mean molecular weight counts the number of free ions and electrons per unit mass. Converting hydrogen into helium reduces the number of freely moving particles per unit mass and increases the mean molecular weight in the stellar core.

### 2.4. Electron fraction and electron mean molecular weight

**For electrically neutral, fully ionized matter:**

$$
Y_e=\sum_i\frac{Z_iX_i}{A_i}
$$

$$
\mu_e=\frac1{Y_e},
\qquad n_e=\frac{\rho Y_e}{m_u}
$$

**In plain language:** The electron fraction measures the number of electrons per baryon, and the electron mean molecular weight measures the approximate mass per electron in atomic mass units. These quantities are essential for understanding electron degeneracy pressure and the evolution of collapsing stellar cores.

### 2.5. Radiation energy density and pressure

$$
a_{\mathrm{rad}}=\frac{4\sigma_{\mathrm{SB}}}{c}
$$

$$
u_{\mathrm{rad}}=a_{\mathrm{rad}}T^4
$$

$$
P_{\mathrm{rad}}=\frac13a_{\mathrm{rad}}T^4
$$

**In plain language:** Thermal photons carry energy and exert pressure. Radiation pressure increases with the fourth power of temperature and can become an important contribution to pressure in massive stars.

### 2.6. Gas and radiation pressure

**For an ideal nondegenerate gas in equilibrium with thermal radiation:**

$$
P=P_{\mathrm{gas}}+P_{\mathrm{rad}}
=\frac{\rho k_BT}{\mu m_u}
+\frac13a_{\mathrm{rad}}T^4
$$

$$
\beta_{\mathrm{gas}}=\frac{P_{\mathrm{gas}}}{P}
$$

**In plain language:** The pressure supporting a star can be supplied jointly by particles and radiation. The gas-pressure fraction measures the relative importance of gas pressure. Dense or partially ionized regions require a more complete equation of state, rather than adding ideal and degenerate electron pressure indiscriminately.

### 2.7. Saha ionization equation

**For adjacent ionization stages in an ideal, nondegenerate gas in thermodynamic equilibrium:**

$$
\frac{n_{i+1}n_e}{n_i}
=\frac{2U_{i+1}(T)}{U_i(T)}
\left(\frac{m_ek_BT}{2\pi\hbar^2}\right)^{3/2}
e^{-E_{\mathrm{ion},i}/(k_BT)}
$$

**In plain language:** Ionization depends on temperature, free-electron density, energy required to remove an electron, and the partition functions of the ionization stages. Partial ionization affects stellar opacity, convection and pulsation.

### 2.8. Fermi momentum of a degenerate electron gas

**For a zero-temperature three-dimensional noninteracting electron gas with two spin states:**

$$
p_F=\hbar(3\pi^2n_e)^{1/3}
$$

**In plain language:** Because the Pauli exclusion principle prevents identical electrons from all occupying the same quantum state, compression forces them to occupy states of progressively higher momentum even at zero temperature.

### 2.9. Nonrelativistic electron degeneracy pressure

**In the fully degenerate limit with $p_F\ll m_ec$:**

$$
P_{e,\mathrm{NR}}=
\frac{\hbar^2}{5m_e}
(3\pi^2)^{2/3}n_e^{5/3}
$$

**In plain language:** Quantum degeneracy produces pressure even in cold matter, without requiring thermal motion. In the nonrelativistic limit this pressure increases as electron density to the power of five-thirds, helping support white dwarfs.

### 2.10. Ultrarelativistic electron degeneracy pressure

**In the fully degenerate limit with $p_F\gg m_ec$:**

$$
P_{e,\mathrm{UR}}=
\frac{\hbar c}{4}
(3\pi^2)^{1/3}n_e^{4/3}
$$

**In plain language:** Once the electron Fermi momentum becomes highly relativistic, degeneracy pressure increases with density less steeply than in the nonrelativistic limit. This change in compressibility leads to a limiting mass for ideal electron-degenerate stars.

### 2.11. Adiabatic exponent and sound speed

**At fixed local composition:**

$$
\Gamma_1=
\left(\frac{\partial\ln P}{\partial\ln\rho}\right)_s
$$

$$
c_s^2=\left(\frac{\partial P}{\partial\rho}\right)_s
=\frac{\Gamma_1P}{\rho}
$$

**In plain language:** The adiabatic exponent measures how strongly pressure responds to compression when entropy is conserved. The sound speed measures how rapidly small pressure disturbances propagate through stellar material.

### 2.12. Adiabatic temperature gradient

$$
\nabla_{\mathrm{ad}}=
\left(\frac{\partial\ln T}{\partial\ln P}\right)_s
$$

**For a monatomic ideal gas of fixed composition with negligible radiation pressure:**

$$
\nabla_{\mathrm{ad}}=\frac{\gamma-1}{\gamma}=\frac25,
\qquad \gamma=\frac53
$$

**In plain language:** This gradient describes how the temperature of an adiabatically rising or sinking parcel changes as its pressure changes. Partial ionization, radiation pressure and nonideal effects can alter it.

### 2.13. Scalar virial theorem

**For a Newtonian nonrotating spherical star in hydrostatic equilibrium, with negligible surface pressure:**

$$
3\int P\,dV+W=0
$$

$$
W=-\int_0^M\frac{Gm}{r(m)}\,dm
$$

**For a monatomic ideal-gas star with negligible radiation pressure:**

$$
2U+W=0,\qquad E_{\mathrm{tot}}=\frac W2=-U
$$

**In plain language:** Stellar pressure support is intimately connected to gravitational binding energy. An ideal-gas star that loses total energy can contract and increase its internal temperature; this is the negative heat-capacity behavior of a self-gravitating system. The simplified relation between internal and gravitational energy is not universal for other equations of state.

### 2.14. Polytropic equation of state and Lane–Emden equation

$$
P=K_{\mathrm{poly}}\rho^{1+1/n}
$$

$$
\rho=\rho_c\theta_{\mathrm{LE}}^n,\qquad
r=\alpha_{\mathrm{LE}}\xi
$$

$$
\alpha_{\mathrm{LE}}^2=
\frac{(n+1)K_{\mathrm{poly}}\rho_c^{1/n-1}}{4\pi G}
$$

$$
\frac1{\xi^2}\frac{d}{d\xi}
\left(\xi^2\frac{d\theta_{\mathrm{LE}}}{d\xi}\right)
=-\theta_{\mathrm{LE}}^n
$$

**In plain language:** Polytropes approximate stellar matter using a simple pressure–density relation. For a spherical Newtonian equilibrium, the Lane–Emden equation then determines the dimensionless density structure. The regular central solution has $\theta_{\mathrm{LE}}(0)=1$ and zero central derivative. Real stars generally require several different physical regimes rather than one polytropic index.

## 3. Energy transport, opacity and convection

### 3.1. Radiative diffusion equation

**For optically thick matter in local thermodynamic equilibrium, using the Rosseland mean opacity $\kappa_R$:**

$$
\mathbf F_{\mathrm{rad}}=
-\frac{4a_{\mathrm{rad}}cT^3}{3\kappa_R\rho}\nabla T
$$

**In spherical symmetry:**

$$
\frac{dT}{dr}=
-\frac{3\kappa_R\rho L_{\mathrm{rad}}}
{16\pi a_{\mathrm{rad}}c r^2T^3}
$$

**In plain language:** Photons diffuse from hotter layers toward colder layers through repeated interactions with matter. Greater opacity makes energy transport less efficient, requiring a steeper temperature gradient to carry a given luminosity.

### 3.2. Radiative temperature gradient

**If the entire local luminosity $L_r$ were carried by radiation in a hydrostatic shell:**

$$
\nabla_{\mathrm{rad}}=
\frac{3\kappa_R L_rP}
{16\pi a_{\mathrm{rad}}cGmT^4}
$$

**In plain language:** This quantity measures the temperature gradient that radiative diffusion alone would require to carry the local energy flux. If that gradient is too steep, buoyant motions can develop and transport some of the energy through convection.

### 3.3. Rosseland mean opacity

$$
\frac1{\kappa_R}=
\frac{\displaystyle\int_0^\infty
\frac1{\kappa_\nu}\frac{\partial B_\nu}{\partial T}\,d\nu}
{\displaystyle\int_0^\infty
\frac{\partial B_\nu}{\partial T}\,d\nu}
$$

**In plain language:** Stellar matter interacts with radiation differently at different frequencies. The Rosseland mean is a weighted harmonic average of frequency-dependent transport opacities, appropriate for diffusion in optically thick layers. Transparent spectral windows receive a large weight because radiation travels more easily through them.

### 3.4. Electron-scattering opacity

**For fully ionized material in the Thomson regime:**

$$
\kappa_{\mathrm{es}}=\frac{\sigma_Tn_e}{\rho}
=\frac{\sigma_TY_e}{m_u}
$$

**For an ordinary hydrogen–helium mixture with hydrogen mass fraction $X$:**

$$
\kappa_{\mathrm{es}}\simeq0.020(1+X)\,\mathrm{m^2\,kg^{-1}}
$$

**In plain language:** Free electrons scatter photons. The opacity due to electron scattering depends mainly on the number of free electrons per unit mass rather than directly on temperature in this limit.

### 3.5. Kramers opacity law

**Representative power-law approximation for free-free or bound-free opacity in appropriate ionized gas regimes:**

$$
\kappa_{\mathrm{Kr}}\propto\rho T^{-7/2}
$$

**In plain language:** In regimes where this approximation applies, increasing density tends to increase opacity, while increasing temperature reduces it. Actual stellar opacities depend on composition, ionization, spectral lines and other processes, so modern evolution codes use detailed opacity tables.

### 3.6. Conductive energy transport

$$
\mathbf F_{\mathrm{cond}}=-K_{\mathrm{cond}}\nabla T
$$

**In plain language:** Particles transport thermal energy down temperature gradients. Electron conduction is particularly important in dense degenerate stellar cores and white dwarfs, where it can make the interior nearly isothermal.

### 3.7. Total stellar energy flux

$$
F_{\mathrm{tot}}=
F_{\mathrm{rad}}+F_{\mathrm{conv}}+F_{\mathrm{cond}}
$$

$$
L_r=4\pi r^2F_{\mathrm{tot}}
$$

**In plain language:** Radiation, large-scale fluid motion and thermal conduction can all contribute to carrying energy through a stellar layer. Their combined flux determines the luminosity passing through the sphere at that radius.

### 3.8. Schwarzschild criterion for convection

**For a chemically homogeneous layer under the usual adiabatic displacement approximation:**

$$
\nabla_{\mathrm{rad}}>\nabla_{\mathrm{ad}}
$$

**In plain language:** If transporting all the energy by radiation requires a gradient steeper than the adiabatic gradient, a displaced parcel tends to continue moving instead of returning to its original position. The layer is unstable to convection.

### 3.9. Ledoux criterion for convection

$$
\nabla_{\mathrm{rad}}>
\nabla_{\mathrm{ad}}
+\frac{\varphi_\mu}{\delta_T}\nabla_\mu
$$

$$
\nabla_\mu=\frac{d\ln\mu}{d\ln P}
$$

$$
\varphi_\mu=
\left(\frac{\partial\ln\rho}{\partial\ln\mu}\right)_{P,T},
\qquad
\delta_T=-\left(\frac{\partial\ln\rho}{\partial\ln T}\right)_{P,\mu}
$$

**In plain language:** Chemical composition gradients can alter convective stability. A layer with heavier material underneath lighter material can resist convection even if its temperature gradient would be unstable in a chemically homogeneous gas.

### 3.10. Brunt–Väisälä frequency

**For a local hydrostatic stratification with $g>0$ the magnitude of gravity:**

$$
N^2=g\left(
\frac1{\Gamma_1}\frac{d\ln P}{dr}
-\frac{d\ln\rho}{dr}
\right)
$$

**For the thermodynamic variables used in the Ledoux criterion:**

$$
N^2=\frac{g\delta_T}{H_P}
\left(
\nabla_{\mathrm{ad}}-\nabla+
\frac{\varphi_\mu}{\delta_T}\nabla_\mu
\right)
$$

**In plain language:** The Brunt–Väisälä frequency characterizes buoyancy oscillations. Positive squared frequency indicates stable stratification; negative squared frequency indicates local convective instability under the stated assumptions.

### 3.11. Pressure scale height and mixing length

$$
H_P=-\frac{dr}{d\ln P}=\frac{P}{\rho g}
$$

$$
\ell_{\mathrm{mix}}=\alpha_{\mathrm{MLT}}H_P
$$

**In plain language:** The pressure scale height measures the distance over which pressure changes appreciably. Mixing-length theory assumes convective parcels travel a characteristic distance proportional to this scale before exchanging their properties with their surroundings.

### 3.12. Convective flux and effective mixing

**Order-of-magnitude mixing-length relations:**

$$
F_{\mathrm{conv}}\sim\rho c_Pv_{\mathrm{conv}}\Delta T
$$

$$
D_{\mathrm{conv}}\sim\frac13v_{\mathrm{conv}}\ell_{\mathrm{mix}}
$$

**In plain language:** Rising hot material and sinking cooler material carry thermal energy. They also mix chemical elements. The effective mixing coefficient depends on the characteristic convective velocity and distance traveled; detailed prescriptions determine the numerical factors and treat energy exchange.

### 3.13. Convective-boundary mixing and overshoot

**One commonly used phenomenological exponential diffusive-overshoot prescription:**

$$
D_{\mathrm{ov}}(z)=D_0
\exp\left(-\frac{2z}{f_{\mathrm{ov}}H_P}\right)
$$

**In plain language:** Convective motion can mix material beyond the boundary predicted by a local stability criterion. In this model, the mixing efficiency decays exponentially with distance from a reference location near the convective boundary. The overshoot parameter is calibrated rather than derived from a universal law.

## 4. Star formation and fundamental evolutionary timescales

### 4.1. Jeans length and Jeans mass

**For an initially uniform, nonrotating, unmagnetized, isothermal gas with sound speed $c_s$:**

$$
\lambda_J=c_s\sqrt{\frac{\pi}{G\rho}}
$$

$$
M_J=\frac{\pi^{5/2}}6
\frac{c_s^3}{G^{3/2}\rho^{1/2}}
$$

**In plain language:** Gravity can cause sufficiently large or massive gas perturbations to collapse when pressure cannot support them. Colder or denser gas has a smaller Jeans mass. Real molecular clouds also contain turbulence, rotation and magnetic fields.

### 4.2. Free-fall time

**For an initially uniform, pressureless sphere collapsing from rest:**

$$
t_{\mathrm{ff}}=\sqrt{\frac{3\pi}{32G\rho}}
$$

**In plain language:** The free-fall time estimates how quickly matter collapses under its own gravity without pressure support. Denser regions collapse faster in this idealized model.

### 4.3. Cloud virial parameter

**For an approximately uniform spherical cloud with one-dimensional velocity dispersion $\sigma_v$:**

$$
\alpha_{\mathrm{vir}}=\frac{5\sigma_v^2R}{GM}
$$

**In plain language:** The virial parameter compares kinetic support, including thermal and turbulent motions, with gravitational binding. Values of order one indicate approximate balance in the simplest isolated model; external pressure and magnetic fields can change the interpretation.

### 4.4. Protostellar accretion luminosity

**If infalling gas releases most of its gravitational binding energy between large radius and the stellar surface:**

$$
L_{\mathrm{acc}}\sim\eta_{\mathrm{acc}}
\frac{GM\dot M_{\mathrm{acc}}}{R}
$$

**In plain language:** As matter falls onto a protostar, gravitational potential energy can be converted into radiation and heat. The efficiency depends on how material accretes, how much is radiated, and how much energy is stored in the star or carried away by outflows.

### 4.5. Dynamical timescale

$$
t_{\mathrm{dyn}}\sim
\sqrt{\frac{R^3}{GM}}
$$

**In plain language:** This is the characteristic timescale over which gravity and pressure can change a star's mechanical structure. Stellar pulsations and sudden collapse can occur on dynamical timescales, much shorter than ordinary nuclear evolution.

### 4.6. Kelvin–Helmholtz timescale

$$
t_{\mathrm{KH}}\sim\frac{GM^2}{RL}
$$

**In plain language:** This estimates how long a star could sustain its luminosity using a gravitational energy reservoir. The exact numerical coefficient depends on its structure and thermodynamics. It is an important timescale for protostellar contraction and thermal readjustment.

### 4.7. Nuclear timescale and main-sequence lifetime

**Approximate hydrogen-burning energy budget:**

$$
t_{\mathrm{nuc}}\sim
\frac{f_{\mathrm{burn}}X q_H M}{L}
$$

$$
q_H\simeq0.007c^2
$$

**In plain language:** A star can sustain nuclear luminosity as long as it has accessible nuclear fuel. Hydrogen fusion converts about 0.7 percent of the original hydrogen mass into reaction energy before accounting for escaping neutrinos. Only the accessible burning region contributes to the available fuel; the luminosity also evolves, so this is a scale estimate rather than an exact lifetime.

### 4.8. Central pressure and temperature scaling

**For a hydrostatic ideal-gas star, up to dimensionless structure-dependent factors:**

$$
P_c\sim\frac{GM^2}{R^4}
$$

$$
T_c\sim\frac{\mu m_uGM}{k_BR}
$$

**In plain language:** More compact self-gravitating stars require larger central pressure and, when supported mainly by thermal gas pressure, tend to have higher central temperatures. These scalings explain why contraction can initiate nuclear fusion and why changes in mean molecular weight matter during evolution.

### 4.9. Pre-main-sequence contraction luminosity

**For a slowly contracting, approximately homologous, ideal-gas star of fixed mass with $W\simeq-\alpha_{\mathrm{str}}GM^2/R$, where $\alpha_{\mathrm{str}}$ is a dimensionless structural coefficient:**

$$
E_{\mathrm{tot}}\simeq-\frac{\alpha_{\mathrm{str}}GM^2}{2R}
$$

$$
L_{\mathrm{contr}}\simeq
-\frac{\alpha_{\mathrm{str}}GM^2}{2R^2}\frac{dR}{dt}
$$

**In plain language:** Before sustained central hydrogen burning begins, a young star can radiate energy released by contraction. Its effective temperature and luminosity evolve along pre-main-sequence tracks, such as the nearly vertical Hayashi track and the more radiative Henyey track. These tracks depend on mass, opacity, convection and accretion history; the energy relation alone does not determine their shape.

### 4.10. Transition to sustained hydrogen burning

**Approximate thermal balance for a nonaccreting star near the zero-age main sequence, with the deposited nuclear heat generation rate $\epsilon_{\mathrm{heat}}$:**

$$
L_{\mathrm{nuc,heat}}=\int_0^M\epsilon_{\mathrm{heat}}\,dm
$$

$$
L_{\mathrm{nuc,heat}}\simeq L
$$

**In plain language:** A contracting young star settles onto the hydrogen-burning main sequence when its nuclear energy generation can sustain its luminosity without persistent gravitational contraction. Below the composition-dependent minimum mass for sustained hydrogen fusion, increasing electron degeneracy can prevent this balance from being established; the object cools as a brown dwarf. Some brown dwarfs and young stars can burn deuterium temporarily.

## 5. Nuclear reactions, burning stages and nucleosynthesis

### 5.1. Nuclear binding energy and mass defect

$$
B(A,Z)=
[Zm_p+(A-Z)m_n-m_{\mathrm{nuc}}(A,Z)]c^2
$$

**In plain language:** A bound nucleus weighs less than its constituent free nucleons. The mass difference is equivalent to the energy required to separate the nucleus into free protons and neutrons.

### 5.2. Energy released by a nuclear reaction

$$
Q_{\mathrm{nuc}}=
\left(\sum_{\mathrm{initial}}m_i
-\sum_{\mathrm{final}}m_f\right)c^2
$$

**In plain language:** Nuclear reactions release energy if their final particles have less total rest mass than the initial particles. Consistent nuclear or atomic masses and all participating particles must be used. Some of the released energy may escape the star as neutrinos.

### 5.3. Reaction rate between two nuclear species

**For a thermal gas with number densities $n_i,n_j$:**

$$
r_{ij}=\frac{n_in_j}{1+\delta_{ij}}
\langle\sigma v\rangle_{ij}
$$

**In plain language:** The number of reactions per volume and time depends on how many particles of each type are present, their nuclear cross section and their relative speed. The denominator avoids counting identical-particle pairs twice.

### 5.4. Thermally averaged nuclear reaction rate

**For nonrelativistic, nondegenerate nuclei with a Maxwell–Boltzmann relative-energy distribution:**

$$
\langle\sigma v\rangle=
\sqrt{\frac8{\pi\mu_r}}
(k_BT)^{-3/2}
\int_0^\infty
\sigma(E)E\,e^{-E/(k_BT)}\,dE
$$

**In plain language:** Nuclear reaction rates are averages over the range of collision energies in a thermal plasma. The reduced mass $\mu_r$ and the energy dependence of the reaction cross section determine which collisions contribute most strongly.

### 5.5. Coulomb barrier and Gamow penetration factor

**For nonresonant reactions between charged nuclei, neglecting plasma screening:**

$$
\sigma(E)=\frac{S_{\mathrm{nuc}}(E)}{E}
\exp\left[-\sqrt{\frac{E_G}{E}}\right]
$$

$$
E_G=2\mu_rc^2(\pi\alpha_{\mathrm{fs}}Z_1Z_2)^2
$$

**In plain language:** Positive nuclei electrically repel one another, but quantum tunneling allows reactions at energies below the classical Coulomb barrier. The astrophysical S-factor separates this steep tunneling dependence from the generally more slowly varying short-range nuclear physics for a nonresonant reaction.

### 5.6. Gamow peak energy

**In the nonresonant unscreened approximation, with slowly varying S-factor:**

$$
E_0=\left[\frac{E_G(k_BT)^2}{4}\right]^{1/3}
$$

**In plain language:** The most important fusion collisions are a compromise between the scarcity of very energetic nuclei and the low tunneling probability of slow nuclei. The Gamow peak identifies the characteristic collision energy contributing to a thermonuclear reaction rate.

### 5.7. Nuclear reaction network and specific energy generation

**Define approximate abundances per baryon $Y_i=X_i/A_i$, baryon number density $n_b\simeq\rho/m_u$, reaction rate per unit volume $r_k$, and signed stoichiometric coefficient $N_{ik}$:**

$$
\left(\frac{DY_i}{Dt}\right)_{\mathrm{nuc}}
=\frac1{n_b}\sum_k N_{ik}r_k
$$

$$
\epsilon_{\mathrm{nuc}}
=\frac1\rho\sum_k Q_k r_k
$$

**In plain language:** Each nuclear reaction consumes some isotopes and produces others. A network combines all reaction rates to predict the evolving abundances and corresponding energy generation. Reaction energies and neutrino losses must be defined consistently in the stellar energy equation.

### 5.8. Deuterium burning

$$
{}^2\mathrm H+p\longrightarrow{}^3\mathrm{He}+\gamma
$$

**In plain language:** Deuterium can fuse with protons at lower temperatures than those needed for sustained ordinary hydrogen burning. In young stars and sufficiently massive brown dwarfs, this limited fuel supply can temporarily influence contraction and luminosity.

### 5.9. Proton–proton chain

**Net nuclear reaction, using bare nuclei and accounting for two positrons and electron neutrinos:**

$$
4p\longrightarrow{}^4\mathrm{He}
+2e^++2\nu_e+\mathrm{energy}
$$

**Representative local rate scaling near solar core conditions:**

$$
\epsilon_{\mathrm{pp}}\propto\rho X^2T^4
$$

**In plain language:** The proton–proton chain converts hydrogen into helium. It dominates hydrogen burning in Sun-like stars. The temperature exponent is an approximate local sensitivity rather than a universal rate law, and the energy deposited as heat excludes the energy escaping with neutrinos.

### 5.10. CNO cycle

**Representative local scaling for the ordinary CNO cycle near typical hydrogen-burning temperatures:**

$$
\epsilon_{\mathrm{CNO}}\propto
\rho X X_{\mathrm{CNO}}T^{n_{\mathrm{CNO}}}
$$

$$
15\lesssim n_{\mathrm{CNO}}\lesssim20
$$

**In plain language:** Carbon, nitrogen and oxygen act as catalysts in a sequence of reactions whose net effect is to convert hydrogen into helium. Because the rate is normally much more temperature sensitive than that of the proton–proton chain, CNO burning becomes particularly important in hotter main-sequence cores. The exponent changes with temperature and the reaction regime.

### 5.11. Triple-alpha process

$$
3\,{}^4\mathrm{He}\longrightarrow
{}^{12}\mathrm C+\gamma
$$

**Representative resonant-rate scaling near helium-burning conditions, with $T_8=T/(10^8\,\mathrm K)$:**

$$
\epsilon_{3\alpha}\propto
\rho^2Y^3T_8^{-3}e^{-44/T_8}
$$

**In plain language:** Three helium nuclei combine into carbon through a short-lived beryllium intermediate and a resonance in carbon-12. Its strong density and temperature dependence can make helium ignition unstable in sufficiently degenerate cores.

### 5.12. Alpha capture onto carbon

$$
{}^{12}\mathrm C+{}^4\mathrm{He}
\longrightarrow{}^{16}\mathrm O+\gamma
$$

**In plain language:** During helium burning, some newly formed carbon captures additional helium nuclei to form oxygen. The competition between this process and triple-alpha burning helps determine the carbon-to-oxygen ratio in the resulting core and later compact remnant.

### 5.13. Carbon, neon and oxygen burning

**Representative reaction channels, not complete reaction networks:**

$$
{}^{12}\mathrm C+{}^{12}\mathrm C
\longrightarrow{}^{20}\mathrm{Ne}+{}^4\mathrm{He}
$$

$$
{}^{20}\mathrm{Ne}+\gamma
\longrightarrow{}^{16}\mathrm O+{}^4\mathrm{He}
$$

$$
{}^{16}\mathrm O+{}^{16}\mathrm O
\longrightarrow{}^{28}\mathrm{Si}+{}^4\mathrm{He}
$$

**In plain language:** In sufficiently massive stellar cores, increasingly high temperatures permit advanced burning stages. Carbon and oxygen can fuse, while neon burning involves photodisintegration and subsequent captures. Each stage contains numerous reaction channels and produces a mixture of elements.

### 5.14. Nuclear statistical equilibrium

**When strong and electromagnetic nuclear reactions are in equilibrium, and nuclear species share consistent chemical potentials:**

$$
\mu(A,Z)=Z\mu_p+(A-Z)\mu_n
$$

**In plain language:** At sufficiently high temperatures, fusion, particle captures and photodisintegration can occur rapidly in both directions. The composition approaches nuclear statistical equilibrium, determined by temperature, density and electron fraction. Silicon burning can approach this regime and produce iron-group nuclei. Weak-interaction equilibrium is a separate condition and need not be established.

### 5.15. Electron capture and neutronization

$$
p+e^-\longrightarrow n+\nu_e
$$

**In plain language:** Electrons can be captured by protons or nuclei, converting protons into neutrons and emitting electron neutrinos. In dense stellar cores, this lowers the electron fraction and reduces electron degeneracy support, contributing to collapse. Nuclear capture rates depend on nuclear structure and the electron distribution.

### 5.16. Slow neutron-capture process (s-process)

**In a simple steady, unbranched neutron-capture chain under a common neutron exposure:**

$$
N_A\langle\sigma\rangle_A
\simeq N_{A+1}\langle\sigma\rangle_{A+1}
$$

**In plain language:** When neutron captures are slow compared with relevant beta decays, nuclei generally move along paths near the valley of nuclear stability. In a local steady-flow approximation, the abundance of an isotope is inversely related to its neutron-capture cross section. This process is important in asymptotic giant branch stars and certain massive-star burning zones.

### 5.17. Rapid neutron-capture process (r-process)

$$
\lambda_{n\gamma}=n_n\langle\sigma v\rangle_{n\gamma}
$$

$$
\lambda_{n\gamma}\gg\lambda_\beta
$$

**In plain language:** If neutron capture is much faster than beta decay for relevant nuclei, very neutron-rich isotopes can be produced before decaying toward stability. This is a key route to heavy-element synthesis in neutron-rich environments, including some events involving compact remnants. A realistic r-process calculation also includes photodisintegration, beta-delayed neutron emission, fission and time-dependent conditions.

## 6. Main-sequence evolution, giant stars and mass loss

### 6.1. Mass–luminosity relation

**Approximate empirical scaling for a limited range of main-sequence stellar masses and compositions:**

$$
\frac L{L_\odot}\sim
\left(\frac M{M_\odot}\right)^\alpha
$$

**A common rough approximation for intermediate Sun-like to more massive main-sequence stars is $\alpha\simeq3$–$4$.**

**In plain language:** More massive main-sequence stars generally have much greater luminosities than less massive stars. The exponent is not constant across the entire main sequence and depends on internal structure, opacity, composition and evolutionary age.

### 6.2. Approximate main-sequence lifetime scaling

**If the accessible fuel fraction and composition are assumed comparable and the mass–luminosity relation is approximated by a power law:**

$$
\frac{t_{\mathrm{MS}}}{t_{\mathrm{MS},\odot}}
\sim\frac{M/M_\odot}{L/L_\odot}
\sim\left(\frac M{M_\odot}\right)^{1-\alpha}
$$

**In plain language:** More massive stars have more fuel, but generally consume it far more rapidly. Their main-sequence lifetimes are therefore much shorter. This scaling is illustrative; the accessible core fuel fraction and luminosity history differ across stellar masses.

### 6.3. Central hydrogen depletion

**One-zone approximation for a homogeneous burning core of fixed mass $M_c$:**

$$
\frac{dX_c}{dt}\simeq-\frac{L_H}{M_cq_{H,\mathrm{heat}}}
$$

**In plain language:** The central hydrogen fraction decreases as hydrogen burning supplies the stellar luminosity. A growing or shrinking convective core, mixing and other energy sources require the full reaction and structure equations. Here $q_{H,\mathrm{heat}}$ is the heat deposited per unit mass of hydrogen consumed.

### 6.4. Radiative acceleration and Eddington luminosity

**For a spherical layer with radiative flux $F_{\mathrm{rad}}$ and flux-mean opacity $\kappa_F$:**

$$
g_{\mathrm{rad}}=\frac{\kappa_FF_{\mathrm{rad}}}{c}
$$

$$
L_{\mathrm{Edd}}(r)=\frac{4\pi Gm(r)c}{\kappa_F}
$$

$$
\Gamma_{\mathrm{Edd}}(r)=
\frac{g_{\mathrm{rad}}}{g}
=\frac{\kappa_FL_{\mathrm{rad}}(r)}{4\pi Gm(r)c}
$$

**In plain language:** Radiation transfers momentum to matter and can oppose gravity. When the radiative acceleration reaches the gravitational acceleration, the local Eddington factor reaches one. Opacity, convection, rotation, winds and geometry affect whether a stellar layer can remain bound or sustain a super-Eddington radiative flux.

### 6.5. Shell-burning core growth

**If a hydrogen-burning shell of luminosity $L_H$ steadily converts hydrogen-rich material into helium-rich ash, with mass fraction $X_{\mathrm{shell}}$:**

$$
\dot M_c\simeq
\frac{L_H}{X_{\mathrm{shell}}q_{H,\mathrm{heat}}}
$$

**In plain language:** After core hydrogen burning ends, fusion may continue in a shell around an inert helium-rich core. Ash from the burning shell adds mass to the core. During giant-branch evolution, mixing and dredge-up can modify the net core-growth rate.

### 6.6. Shell-burning and core-mass–luminosity relation

**Approximate phenomenological relation for quiescent shell-burning phases of suitable asymptotic giant branch stars:**

$$
L\simeq A_{\mathrm{CML}}(M_c-M_{c,0})
$$

**In plain language:** In some evolved stars, the luminosity generated by thin burning shells is closely tied to the mass of the compact core. This approximate linear relation has model-dependent coefficients and can break down during thermal pulses, at the beginning of the asymptotic giant branch and when hot-bottom burning is important.

### 6.7. Helium-burning thermal instability

**Define the local temperature sensitivity of nuclear energy generation at fixed density and composition:**

$$
\epsilon_T=
\left(\frac{\partial\ln\epsilon_{\mathrm{nuc}}}
{\partial\ln T}\right)_{\rho,X_i}
$$

$$
t_{\mathrm{heat}}\sim\frac{c_PT}{\epsilon_{\mathrm{nuc}}}
$$

**In plain language:** When helium burning begins in a strongly degenerate core or shell, pressure can respond only weakly to the added heat. A highly temperature-sensitive reaction can therefore produce a thermal runaway before expansion and other feedback processes restore balance. The helium flash and helium-shell thermal pulses are related examples. A rigorous stability criterion requires the full thermal and structural response; a high temperature exponent alone is insufficient.

### 6.8. Surface escape velocity

**In the Newtonian spherical approximation:**

$$
v_{\mathrm{esc}}=\sqrt{\frac{2GM}{R}}
$$

**In plain language:** This is the speed required for a freely moving particle at the stellar surface to escape to infinity in the absence of other forces and pressure effects. Radiation, gas pressure and magnetic fields can drive stellar winds without every parcel starting with this speed.

### 6.9. Reimers mass-loss prescription

**Empirical wind prescription for suitable cool giant stars, defining positive mass-loss rate $\dot M_{\mathrm{loss}}=-dM/dt$:**

$$
\frac{\dot M_{\mathrm{loss}}}{M_\odot\,\mathrm{yr^{-1}}}
=4\times10^{-13}\eta_R
\frac{(L/L_\odot)(R/R_\odot)}{M/M_\odot}
$$

**In plain language:** Giant stars generally lose more mass when they are luminous, extended and weakly bound. Reimers' formula is an empirical model with a calibration parameter; late asymptotic giant branch stars and massive hot stars often require other wind prescriptions.

### 6.10. Wind momentum and mechanical luminosity

**For a steady wind with terminal speed $v_\infty$:**

$$
\dot p_{\mathrm{wind}}=\dot M_{\mathrm{loss}}v_\infty
$$

$$
L_{\mathrm{wind,kin}}=\frac12\dot M_{\mathrm{loss}}v_\infty^2
$$

$$
\eta_{\mathrm{wind,mom}}=
\frac{\dot M_{\mathrm{loss}}v_\infty c}{L}
$$

**In plain language:** A stellar wind removes mass, momentum and energy. The wind momentum efficiency compares its momentum flux with the photon momentum flux. It can exceed one when photons interact repeatedly with the outflow or other driving mechanisms contribute.

### 6.11. Wind mass conservation

**For a steady, spherical outflow:**

$$
\dot M_{\mathrm{loss}}=4\pi r^2\rho(r)v(r)
$$

**In plain language:** In a stationary wind with no local sources or sinks, the mass flowing through each spherical surface is the same. As the wind expands and accelerates, its density generally decreases.

### 6.12. Stellar atmospheric optical depth

$$
\tau(r)=\int_r^\infty\kappa(r')\rho(r')\,dr'
$$

**In plain language:** Optical depth measures how opaque the outer stellar layers are to radiation traveling outward. The photosphere is an effective emitting layer near optical depth of order one, rather than a solid physical surface.

### 6.13. Grey-atmosphere boundary relation

**For a plane-parallel grey atmosphere in radiative equilibrium under the Eddington approximation:**

$$
T^4(\tau)=\frac34T_{\mathrm{eff}}^4
\left(\tau+\frac23\right)
$$

**In plain language:** The outer atmospheric temperature depends on how deeply one looks into the atmosphere. In this ideal model, the temperature at optical depth two-thirds equals the effective temperature. Real atmospheres have frequency-dependent opacity and may be convective or affected by winds.

## 7. Rotation, angular momentum and magnetic braking

### 7.1. Surface rotation and centrifugal support

**For a spherical approximation at the equator:**

$$
v_{\mathrm{rot}}=\Omega R
$$

$$
g_{\mathrm{eff}}\simeq\frac{GM}{R^2}-\Omega^2R
$$

**In plain language:** Rotation reduces effective gravity near the equator. Rapidly rotating stars become distorted, and a spherical approximation becomes less reliable as centrifugal effects increase.

### 7.2. Critical rotation

**Approximate equatorial break-up scale ignoring radiation pressure and structural distortion:**

$$
\Omega_{\mathrm{crit}}\sim\sqrt{\frac{GM}{R_e^3}}
$$

$$
v_{\mathrm{crit}}\sim\sqrt{\frac{GM}{R_e}}
$$

**In plain language:** At critical rotation, centrifugal acceleration becomes comparable to gravitational acceleration at the equator. The actual critical rotation rate of a luminous distorted star depends on its shape, radiation forces and internal structure.

### 7.3. Stellar angular momentum and moment of inertia

**For rigid rotation:**

$$
J=I\Omega
$$

$$
I=k_{\mathrm{gyr}}^2MR^2
$$

**In plain language:** Angular momentum depends on rotation rate and on how mass is distributed relative to the spin axis. The dimensionless radius of gyration describes this mass distribution and changes as a star evolves.

### 7.4. Spin change during contraction or expansion

**For rigid rotation with no external torque:**

$$
I\Omega=\mathrm{constant}
$$

$$
\frac{\dot\Omega}{\Omega}=-\frac{\dot I}{I}
$$

**In plain language:** A star or core spins faster when its moment of inertia decreases and spins more slowly when it expands. Internal angular momentum redistribution and external torques can modify this behavior.

### 7.5. Diffusive angular momentum transport

**Simplified shellular, purely diffusive transport model with constant geometric averaging convention, using effective viscosity $\nu_J$:**

$$
\rho\frac{D(r^2\Omega)}{Dt}
=\frac1{r^2}\frac{\partial}{\partial r}
\left(\rho\nu_Jr^4\frac{\partial\Omega}{\partial r}\right)
$$

**In plain language:** Differential rotation can be reduced as angular momentum is transported between stellar layers. Evolution codes use effective prescriptions for transport by turbulence, waves, magnetic stresses and meridional circulation. Actual transport can include advective terms and need not be purely diffusive.

### 7.6. Wind-driven angular momentum loss

**For an isotropic nonmagnetic wind from a rigidly rotating spherical star:**

$$
\dot J_{\mathrm{wind}}
=-\frac23\dot M_{\mathrm{loss}}\Omega R^2
$$

**In plain language:** Material leaving a rotating star carries angular momentum. The factor two-thirds results from averaging the squared distance to the spin axis over an isotropic spherical outflow.

### 7.7. Magnetic wind braking

**For a wind that corotates effectively out to a torque-averaged Alfvén lever arm $R_A$:**

$$
\dot J_{\mathrm{mag}}\sim-\dot M_{\mathrm{loss}}\Omega R_A^2
$$

**In plain language:** A magnetic field can make outflowing matter carry angular momentum corresponding to a lever arm much larger than the stellar radius. This allows winds to spin down magnetically active stars more efficiently than purely nonmagnetic mass loss.

### 7.8. Skumanich spin-down law

**Representative empirical late-time behavior for suitable cool main-sequence stars:**

$$
\Omega\propto t^{-1/2},
\qquad
P_{\mathrm{rot}}\propto t^{1/2}
$$

**In plain language:** Some cool stars rotate progressively more slowly as they age because of magnetic braking. This simple power law is not universal; rotation depends on mass, initial spin, convective properties, magnetic saturation and evolutionary phase.

## 8. Binary stellar evolution and mass transfer

### 8.1. Kepler's third law

**For two point masses on a Newtonian bound orbit of relative semimajor axis $a_{\mathrm{orb}}$:**

$$
P_{\mathrm{orb}}^2
=\frac{4\pi^2a_{\mathrm{orb}}^3}{G(M_1+M_2)}
$$

**In plain language:** The orbital period depends on the separation and total mass of a binary. As stellar masses and orbital separations change through evolution, the orbital period changes.

### 8.2. Binary orbital angular momentum

$$
J_{\mathrm{orb}}=
\frac{M_1M_2}{M_1+M_2}
\sqrt{G(M_1+M_2)a_{\mathrm{orb}}(1-e_{\mathrm{orb}}^2)}
$$

**In plain language:** Binary orbital angular momentum depends on the masses, orbit size and eccentricity. Mass transfer, winds, tides and gravitational radiation can redistribute or remove it.

### 8.3. Roche-lobe radius

**For an approximately circular synchronized binary, with donor mass $M_d$, accretor mass $M_a$ and mass ratio $q=M_d/M_a$:**

$$
\frac{R_L}{a_{\mathrm{orb}}}
\simeq
\frac{0.49q^{2/3}}
{0.6q^{2/3}+\ln(1+q^{1/3})}
$$

**In plain language:** The Roche lobe is the region within which matter is gravitationally associated with a member of the binary in the rotating frame. Eggleton's approximation estimates its volume-equivalent radius. A star expanding to this radius can transfer matter through the inner Lagrange region.

### 8.4. Roche-lobe overflow and mass-transfer stability

$$
R_d\simeq R_L
$$

$$
\zeta_d=\frac{d\ln R_d}{d\ln M_d},
\qquad
\zeta_L=\frac{d\ln R_L}{d\ln M_d}
$$

**For a local self-regulating response to donor mass loss on the relevant timescale:**

$$
\zeta_d>\zeta_L
$$

**In plain language:** Whether mass transfer stabilizes or runs away depends on how quickly the donor's radius and its Roche-lobe radius change as mass is lost. The donor response must be evaluated on the dynamical, thermal or nuclear timescale appropriate to the instability being considered.

### 8.5. Conservative mass transfer

**For a circular binary with fixed total mass and orbital angular momentum, neglecting spin exchange:**

$$
\dot M_a=-\dot M_d
$$

$$
\frac{\dot a_{\mathrm{orb}}}{a_{\mathrm{orb}}}
=-2\dot M_d\left(\frac1{M_d}-\frac1{M_a}\right)
$$

**In plain language:** When mass moves from the more massive star to the less massive one without leaving the system, the orbit initially tends to shrink. After the mass ratio reverses, continued conservative transfer generally widens the orbit in this idealized model.

### 8.6. Nonconservative orbital evolution

**For a circular binary, differentiating its orbital angular momentum relation:**

$$
\frac{\dot a_{\mathrm{orb}}}{a_{\mathrm{orb}}}
=2\frac{\dot J_{\mathrm{orb}}}{J_{\mathrm{orb}}}
-2\frac{\dot M_d}{M_d}
-2\frac{\dot M_a}{M_a}
+\frac{\dot M_d+\dot M_a}{M_d+M_a}
$$

**In plain language:** Changes in orbital separation depend on how much mass each star gains or loses and how much orbital angular momentum is removed or transferred. Real systems may lose matter through winds, accretion-driven outflows or other mechanisms.

### 8.7. Common-envelope energy formalism

**Simplified alpha–lambda description with donor core mass $M_c$, envelope mass $M_{\mathrm{env}}$, pre-envelope donor mass $M_d$, companion mass $M_a$ and donor radius $R_d$:**

$$
E_{\mathrm{bind}}\simeq
\frac{GM_dM_{\mathrm{env}}}{\lambda_{\mathrm{CE}}R_d}
$$

$$
E_{\mathrm{bind}}\simeq
\alpha_{\mathrm{CE}}
\left[
\frac{GM_cM_a}{2a_f}
-\frac{GM_dM_a}{2a_i}
\right]
$$

**In plain language:** In a common-envelope episode, a companion and the donor's core orbit inside a shared gaseous envelope. Orbital energy released as they spiral inward may help eject the envelope, leaving a tighter binary or causing a merger. The efficiency and envelope-structure parameters are uncertain; this is a phenomenological prescription, not an exact solution of the hydrodynamics.

### 8.8. Orbital shrinkage from gravitational radiation

**Leading quadrupole approximation for a circular compact binary with fixed component masses:**

$$
\frac{da_{\mathrm{orb}}}{dt}
=-\frac{64}{5}
\frac{G^3M_1M_2(M_1+M_2)}
{c^5a_{\mathrm{orb}}^3}
$$

$$
t_{\mathrm{merge}}\simeq
\frac{5c^5a_i^4}
{256G^3M_1M_2(M_1+M_2)}
$$

**In plain language:** Gravitational waves remove orbital energy and angular momentum. Close compact binaries therefore spiral inward and may eventually merge. The second equation estimates the time to coalescence by extrapolating the leading circular-inspiral approximation.

## 9. Stellar death, core collapse and supernovae

### 9.1. Dynamical instability and the four-thirds criterion

**For a Newtonian, self-gravitating spherical configuration dominated by a pressure law with a nearly uniform effective adiabatic exponent:**

$$
\Gamma_1\lt\frac43
$$

**In plain language:** If pressure does not rise sufficiently rapidly during compression, gravity can drive dynamical collapse. The four-thirds result is a classic stability criterion in the idealized Newtonian problem. In real stratified and relativistic stellar cores, stability depends on the full pressure-weighted structure, relativistic corrections and microphysics.

### 9.2. Ideal Chandrasekhar mass scale

**For a cold, nonrotating star supported by ultrarelativistic electron degeneracy pressure with uniform electron fraction, in the ideal Newtonian limit:**

$$
M_{\mathrm{Ch}}\simeq5.83Y_e^2M_\odot
=\frac{5.83}{\mu_e^2}M_\odot
$$

**In plain language:** Electron degeneracy pressure cannot support arbitrarily massive stars. In the ideal limit, the characteristic maximum mass is proportional to the square of the electron fraction. Electron capture, temperature, Coulomb corrections, general relativity, rotation and actual composition change the effective collapse threshold of a real stellar core or white dwarf.

### 9.3. Photodisintegration of iron-group nuclei

**Example of the energetic cost of fully dissociating iron-56:**

$$
{}^{56}\mathrm{Fe}+\mathrm{energy}
\longrightarrow13\,{}^4\mathrm{He}+4n
\longrightarrow26p+30n
$$

**In plain language:** At very high temperatures, photons can break heavy nuclei apart into lighter particles. Dissociation absorbs thermal energy, and electron capture reduces electron support. These processes can accelerate iron-core collapse. The reaction chain shown illustrates one possible bookkeeping route rather than a complete nuclear reaction network.

### 9.4. Core compactness parameter

**One commonly used presupernova or bounce diagnostic, with the evaluation epoch explicitly specified:**

$$
\xi_M=
\frac{M/M_\odot}
{R(M_{\mathrm{enc}}=M)/(1000\,\mathrm{km})}
$$

**In plain language:** Compactness measures how tightly a specified mass is packed inside a stellar core before or during collapse. It helps characterize how much material is likely to accrete onto the stalled shock or proto-neutron star. It is not a universal single-parameter predictor of whether a core-collapse supernova will succeed.

### 9.5. Neutron-star gravitational binding-energy scale

$$
E_{\mathrm{bind}}\sim\frac{GM_{\mathrm{NS}}^2}{R_{\mathrm{NS}}}
$$

**In plain language:** Contracting a stellar core to neutron-star dimensions releases a very large amount of gravitational energy, of which much can emerge in neutrinos. The exact binding energy requires relativistic stellar structure and depends on the nuclear equation of state.

### 9.6. Neutrino heating and advection timescales

**Approximate gain-region diagnostics in a neutrino-driven core-collapse model:**

$$
t_{\mathrm{adv}}\sim\frac{M_{\mathrm{gain}}}{\dot M_{\mathrm{in}}}
$$

$$
t_{\mathrm{heat}}\sim
\frac{|E_{\mathrm{gain}}|}{\dot Q_{\mathrm{heat}}}
$$

**In plain language:** Material accreting through a stalled shock can absorb energy from neutrinos before leaving the gain region. Explosion becomes more favorable when heating acts rapidly compared with advection. The often-used condition $t_{\mathrm{adv}}/t_{\mathrm{heat}}\gtrsim1$ is a diagnostic rather than an exact explosion criterion, especially in multidimensional turbulent flows.

### 9.7. Pair instability

**A representative microscopic reaction:**

$$
\gamma+\gamma\longleftrightarrow e^-+e^+
$$

**In plain language:** At sufficiently high temperatures, energetic photons can produce electron–positron pairs. Converting radiation energy into particle rest mass softens the equation of state and can lower the effective adiabatic exponent. In certain massive stellar cores this triggers contraction and explosive burning, producing pulsational mass ejections or complete pair-instability disruption depending on the structure and energy balance.

### 9.8. Supernova explosion energy

**A schematic energy budget for unbound ejecta in a Newtonian description:**

$$
E_{\mathrm{exp}}\sim
\int_{\mathrm{unbound}}
\left(\frac12v^2+u+\Phi\right)\,dm
$$

**In plain language:** The eventual explosion energy depends on the kinetic, internal and gravitational energy of material that escapes, as well as future heating, cooling, nuclear recombination, fallback and interaction with the surrounding medium. This is a schematic positive-energy ejecta diagnostic using a consistently defined gravitational potential; the self-gravity of the ejecta must be handled without double-counting in a global energy budget. In relativistic situations, a relativistic diagnostic is needed.

### 9.9. Homologous supernova expansion

**After acceleration has largely ended:**

$$
v(r,t)\simeq\frac rt
$$

$$
\rho(v,t)\propto t^{-3}
$$

**In plain language:** In approximately homologous ejecta, faster material lies farther from the explosion center and each mass element expands with nearly constant velocity. Its density decreases as the expanding volume grows.

### 9.10. Supernova diffusion timescale

**One-zone scaling for optically thick, homologously expanding ejecta of mass $M_{\mathrm{ej}}$, characteristic speed $v_{\mathrm{ej}}$ and effective opacity $\kappa$:**

$$
t_{\mathrm{diff,lc}}\sim
\sqrt{\frac{\kappa M_{\mathrm{ej}}}{c\,v_{\mathrm{ej}}}}
$$

**In plain language:** Photons must diffuse through expanding ejecta before escaping. Greater ejecta mass or opacity generally lengthens the light-curve timescale, while larger expansion velocity generally shortens it. Numerical factors depend on the assumed density profile and diffusion model.

### 9.11. Radioactive decay powering supernova light curves

$$
{}^{56}\mathrm{Ni}\longrightarrow
{}^{56}\mathrm{Co}\longrightarrow
{}^{56}\mathrm{Fe}
$$

**For a single radioactive species:**

$$
N(t)=N_0e^{-\lambda_dt}
$$

$$
\lambda_d=\frac{\ln2}{t_{1/2}}
$$

**In plain language:** Unstable nuclei produced during explosive burning decay into more stable nuclei. The released energy can heat expanding ejecta and power its luminosity, particularly through the nickel-56 and cobalt-56 decay chain.

### 9.12. Radioactive energy deposition and Arnett-type peak relation

**For the nickel–cobalt decay chain, with $N_{\mathrm{Ni}}$ and $N_{\mathrm{Co}}$ the instantaneous populations and $Q_{\mathrm{dep},i}$ non-neutrino energy available for deposition per decay:**

$$
\dot Q_{\mathrm{dep}}=
f_{\mathrm{Ni}}(t)Q_{\mathrm{dep,Ni}}\lambda_{\mathrm{Ni}}N_{\mathrm{Ni}}
+f_{\mathrm{Co}}(t)Q_{\mathrm{dep,Co}}\lambda_{\mathrm{Co}}N_{\mathrm{Co}}
$$

**For suitable approximate radioactively powered light-curve models near maximum:**

$$
L_{\mathrm{peak}}\sim\dot Q_{\mathrm{dep}}(t_{\mathrm{peak}})
$$

**In plain language:** The decay energy deposited in the ejecta depends on the number of radioactive nuclei and what fraction of their emitted energy is trapped rather than escaping. For some ideal radioactively powered supernova models, peak luminosity approximately equals the instantaneous heating rate. This relation is not exact or universal.

### 9.13. Thermonuclear supernova energy balance

$$
E_{\mathrm{available}}\sim
E_{\mathrm{nuc}}-E_{\mathrm{bind}}-E_{\mathrm{loss}}
$$

**In plain language:** In a thermonuclear supernova, explosive fusion of material initially dominated by carbon and oxygen can release enough energy to unbind all or part of a white dwarf. The final outcome depends on ignition conditions, white dwarf mass, composition and burning propagation. Type Ia supernovae can arise from multiple channels, including systems below the ideal Chandrasekhar mass.

## 10. Stellar remnants and compact-object evolution

### 10.1. Ideal white dwarf mass–radius scaling

**For a cold, nonrelativistic, electron-degenerate star with fixed composition and negligible Coulomb corrections:**

$$
R_{\mathrm{WD}}\propto
\mu_e^{-5/3}M_{\mathrm{WD}}^{-1/3}
$$

**In plain language:** More massive white dwarfs are generally smaller because stronger gravity compresses the degenerate electron gas into a denser state. The simple inverse-cube-root scaling breaks down near the relativistic limiting mass.

### 10.2. Approximate relativistic white dwarf mass–radius relation (Nauenberg form)

**Representative zero-temperature interpolation for a white dwarf with $\mu_e\simeq2$, neglecting rotation, finite temperature and detailed composition corrections:**

$$
R_{\mathrm{WD}}\simeq
0.0112R_\odot
\left[
\left(\frac{M_{\mathrm{Ch}}}{M_{\mathrm{WD}}}\right)^{2/3}
-\left(\frac{M_{\mathrm{WD}}}{M_{\mathrm{Ch}}}\right)^{2/3}
\right]^{1/2}
$$

**In plain language:** When relativistic electron degeneracy becomes important, white dwarf radius falls more steeply with increasing mass. The idealized radius tends to zero as the mass approaches its limiting value, but real stars may become unstable at lower masses and do not reach the formal zero-radius limit as ordinary stable white dwarfs.

### 10.3. White dwarf thermal cooling balance

$$
L_\gamma+L_\nu
\simeq
-\int_0^M c_V\frac{\partial T}{\partial t}\,dm
+L_{\mathrm{latent}}+L_{\mathrm{sep}}+\cdots
$$

**In plain language:** A white dwarf generally shines by losing stored thermal energy rather than sustaining ordinary central fusion. Neutrinos can remove energy, especially early in cooling, while crystallization and chemical phase separation can release energy and delay cooling. The simplified cooling balance stands for a fuller thermodynamic and compositional evolution calculation.

### 10.4. Mestel cooling law

**For an idealized white dwarf with a classical ionic heat capacity, approximately isothermal degenerate interior and simplified envelope opacity:**

$$
L\propto t^{-7/5}
$$

**In plain language:** In Mestel's simplified model, white dwarf luminosity decreases as a power law with cooling age. Detailed cooling tracks differ because of neutrino emission, crystallization, chemical separation, envelope composition and changes in heat capacity.

### 10.5. Tolman–Oppenheimer–Volkoff equations

**For a static, spherically symmetric relativistic perfect-fluid star, with $\rho$ the mass-equivalent total energy density:**

$$
\frac{dm}{dr}=4\pi r^2\rho
$$

$$
\frac{dP}{dr}=
-\frac{G(\rho+P/c^2)(m+4\pi r^3P/c^2)}
{r^2[1-2Gm/(rc^2)]}
$$

**In plain language:** Neutron-star structure requires general relativity because gravitational fields are strong and pressure itself contributes to gravity. The coupled equations, combined with a high-density equation of state, determine possible mass–radius configurations and their limiting masses.

### 10.6. Neutron-star gravitational redshift

**For a static emitter at the surface of an approximately spherical nonrotating neutron star:**

$$
1+z_{\mathrm{grav}}=
\left(1-\frac{2GM}{Rc^2}\right)^{-1/2}
$$

**In plain language:** Radiation emitted from a neutron star's surface is shifted to lower frequency as it escapes the gravitational field. In the stated model, the redshift measures a combination of mass and radius, rather than mass independently.

### 10.7. Pulsar rotational energy and spin-down power

**For an approximately rigidly rotating star with constant moment of inertia $I$:**

$$
E_{\mathrm{rot}}=\frac12I\Omega^2
$$

$$
\dot E_{\mathrm{loss}}
=-I\Omega\dot\Omega
=\frac{4\pi^2I\dot P_{\mathrm{rot}}}{P_{\mathrm{rot}}^3}
$$

**In plain language:** A spinning neutron star stores rotational energy. As it slows down, some of this energy is transferred to electromagnetic radiation, a particle wind and other possible channels. Measuring the spin period and its derivative yields an estimate of the rotational-energy loss rate.

### 10.8. Pulsar characteristic age and braking index

**For an assumed power-law torque with constant coefficient $K_{\mathrm{sd}}$:**

$$
\dot\Omega=-K_{\mathrm{sd}}\Omega^{n_b}
$$

$$
n_b=\frac{\Omega\ddot\Omega}{\dot\Omega^2}
$$

**If $n_b=3$ and the birth period was much shorter than the present period:**

$$
\tau_c\simeq\frac{P_{\mathrm{rot}}}{2\dot P_{\mathrm{rot}}}
$$

**In plain language:** The braking index describes how the spin-down torque changes with rotation rate. The commonly used characteristic age assumes idealized dipole-like braking and a much faster birth spin; it can differ substantially from the true stellar age.

### 10.9. Compact-remnant cooling balance

**Simplified isothermal-interior cooling model written in consistently chosen redshifted quantities for a relativistic star:**

$$
C(T)\frac{dT}{dt}=-L_\nu(T)-L_\gamma(T)+H_{\mathrm{heat}}
$$

**In plain language:** A neutron star loses thermal energy through neutrino emission from its interior and photons from its surface, while internal heating can partly replace that energy. Cooling observations can constrain the properties of dense matter and particle processes, but the heat capacity and emissivities depend on uncertain microphysics and composition.

### 10.10. Schwarzschild radius of a nonrotating black hole remnant

$$
r_s=\frac{2GM_{\mathrm{BH}}}{c^2}
$$

**In plain language:** If a collapsing core cannot settle into a stable compact-star configuration, it may form a black hole. For an isolated nonrotating uncharged remnant, this equation gives the event horizon's areal radius. Rotation changes the horizon geometry, and the final remnant mass depends on mass ejection, neutrino losses, fallback and the explosion dynamics.

## 11. Observable stellar properties and asteroseismology

### 11.1. Stefan–Boltzmann law and the Hertzsprung–Russell diagram

$$
L=4\pi R^2\sigma_{\mathrm{SB}}T_{\mathrm{eff}}^4
$$

$$
\frac L{L_\odot}=
\left(\frac R{R_\odot}\right)^2
\left(\frac{T_{\mathrm{eff}}}{T_{\mathrm{eff},\odot}}\right)^4
$$

**In plain language:** Stellar luminosity, effective temperature and radius are related through the total flux emitted from the surface. The Hertzsprung–Russell diagram displays luminosity against effective temperature and reveals different stages of stellar evolution. A high-luminosity cool giant can be much larger than a hotter main-sequence star.

### 11.2. Planck radiation law

**For blackbody spectral radiance per unit frequency:**

$$
B_\nu(T)=\frac{2h\nu^3}{c^2}
\frac1{e^{h\nu/(k_BT)}-1}
$$

**In plain language:** Thermal radiation has a characteristic distribution of intensity over frequency controlled by temperature. A stellar spectrum is not an exact blackbody because the atmosphere produces absorption lines, frequency-dependent opacity and other effects.

### 11.3. Wien displacement law

**For the maximum of the blackbody spectrum per unit wavelength:**

$$
\lambda_{\max}T=b_{\mathrm{Wien}}
$$

$$
b_{\mathrm{Wien}}\simeq2.898\times10^{-3}\,\mathrm{m\,K}
$$

**In plain language:** Hotter thermal emitters have their wavelength-spectrum peaks at shorter wavelengths than cooler emitters. The peak frequency of the frequency spectrum must be calculated separately; it is not simply the speed of light divided by this peak wavelength.

### 11.4. Luminosity and observed bolometric flux

**For an isotropic nearby source without intervening extinction:**

$$
F_{\mathrm{bol}}=\frac L{4\pi d^2}
$$

**In plain language:** The total energy received from a star per unit area and time decreases with the square of its distance. Measuring distance and accounting for extinction allows its intrinsic luminosity to be estimated.

### 11.5. Magnitudes and bolometric correction

$$
m_1-m_2=-2.5\log_{10}\left(\frac{F_1}{F_2}\right)
$$

$$
M_{\mathrm{bol}}-M_{\mathrm{bol},\odot}
=-2.5\log_{10}\left(\frac L{L_\odot}\right)
$$

$$
M_{\mathrm{bol}}=M_X+BC_X
$$

**In plain language:** The magnitude scale is logarithmic and decreases as brightness increases. A bolometric correction converts an absolute magnitude in a specified photometric band into an estimate of the total radiant luminosity; it depends on the stellar atmosphere and the photometric convention.

### 11.6. Distance modulus and parallax

**For a nearby source with band extinction $A_X$:**

$$
m_X-M_X=5\log_{10}
\left(\frac d{10\,\mathrm{pc}}\right)+A_X
$$

$$
\frac d{\mathrm{pc}}=\frac1{\varpi_{\mathrm{arcsec}}}
$$

**In plain language:** The difference between apparent and absolute magnitude encodes distance as well as extinction. Stellar parallax provides a geometrical distance measurement. Direct inversion of a measured parallax is reliable only when observational uncertainties and systematics are sufficiently small.

### 11.7. Surface gravity

**For a spherical nonrotating star:**

$$
g_{\mathrm{surf}}=\frac{GM}{R^2}
$$

**Common astronomical convention:**

$$
\log g=\log_{10}
\left(\frac{g_{\mathrm{surf}}}{1\,\mathrm{cm\,s^{-2}}}\right)
$$

**In plain language:** Surface gravity is determined by stellar mass and radius. Spectroscopic surface gravity helps distinguish compact main-sequence stars from extended giant stars even when their temperatures are similar.

### 11.8. Spectroscopic metallicity

$$
[\mathrm{Fe/H}]=
\log_{10}\left(
\frac{(n_{\mathrm{Fe}}/n_{\mathrm H})_{\mathrm{star}}}
{(n_{\mathrm{Fe}}/n_{\mathrm H})_\odot}
\right)
$$

**In plain language:** Iron abundance relative to hydrogen is commonly measured on a logarithmic scale relative to the Sun. It is often used as a practical metallicity indicator, but it does not uniquely determine the total heavy-element mass fraction when abundance ratios differ from solar values.

### 11.9. Spectroscopic orbital mass function

**For a single-lined Newtonian binary with measured radial-velocity semiamplitude $K_1$, orbital period $P_{\mathrm{orb}}$ and eccentricity $e_{\mathrm{orb}}$:**

$$
f_M=
\frac{P_{\mathrm{orb}}K_1^3(1-e_{\mathrm{orb}}^2)^{3/2}}
{2\pi G}
=\frac{(M_2\sin i)^3}{(M_1+M_2)^2}
$$

**In plain language:** Orbital Doppler shifts reveal a combination of component masses and orbital inclination. When the companion cannot be directly observed, the mass function supplies a constraint on its mass; independent inclination and primary-mass estimates are needed for a unique solution.

### 11.10. Mean-density scaling of radial pulsations

$$
P_{\mathrm{puls}}\sim Q_{\mathrm{puls}}
\sqrt{\frac{R^3}{GM}}
$$

**In solar-normalized form, with a conventionally time-valued pulsation constant $Q_{\odot,\mathrm{puls}}$:**

$$
P_{\mathrm{puls}}\simeq Q_{\odot,\mathrm{puls}}
\left(\frac{\bar\rho}{\bar\rho_\odot}\right)^{-1/2}
$$

**In plain language:** The characteristic period of a radial stellar pulsation is related to the stellar dynamical timescale. Larger and less dense stars tend to pulsate more slowly. The dimensionless coefficient in the first equation and the time-valued pulsation constant in the second depend on the stellar structure and pulsation mode.

### 11.11. Asymptotic large frequency separation

**For high-radial-order acoustic modes:**

$$
\Delta\nu\simeq
\left(2\int_0^R\frac{dr}{c_s(r)}\right)^{-1}
$$

$$
\frac{\Delta\nu}{\Delta\nu_\odot}
\simeq
\left(\frac M{M_\odot}\right)^{1/2}
\left(\frac R{R_\odot}\right)^{-3/2}
$$

**In plain language:** The spacing between successive acoustic oscillation modes is approximately the inverse of the sound travel time across the star and back. Under approximate structural homology, it scales with the square root of the mean density.

### 11.12. Frequency of maximum oscillation power

**Empirical scaling for solar-like oscillators:**

$$
\frac{\nu_{\max}}{\nu_{\max,\odot}}
\simeq
\frac M{M_\odot}
\left(\frac R{R_\odot}\right)^{-2}
\left(\frac{T_{\mathrm{eff}}}{T_{\mathrm{eff},\odot}}\right)^{-1/2}
$$

**In plain language:** The frequency at which solar-like stellar oscillations have the strongest power is related empirically to surface gravity and effective temperature, approximately following the atmospheric acoustic cut-off scaling. Accurate applications require calibration and corrections for departures from the solar reference.

### 11.13. Asteroseismic stellar mass and radius

**Combining the two approximate solar-like scaling relations:**

$$
\frac R{R_\odot}\simeq
\frac{\nu_{\max}}{\nu_{\max,\odot}}
\left(\frac{\Delta\nu}{\Delta\nu_\odot}\right)^{-2}
\left(\frac{T_{\mathrm{eff}}}{T_{\mathrm{eff},\odot}}\right)^{1/2}
$$

$$
\frac M{M_\odot}\simeq
\left(\frac{\nu_{\max}}{\nu_{\max,\odot}}\right)^3
\left(\frac{\Delta\nu}{\Delta\nu_\odot}\right)^{-4}
\left(\frac{T_{\mathrm{eff}}}{T_{\mathrm{eff},\odot}}\right)^{3/2}
$$

**In plain language:** Oscillation frequencies and effective temperature can be combined to estimate stellar radius and mass. These are powerful observables for studying evolution, but precision estimates often require corrected scaling relations or detailed oscillation calculations.

### 11.14. Gravity-mode period spacing

**For high-radial-order gravity modes in a nonrotating, spherically symmetric star, with propagation cavity between radii $r_1$ and $r_2$:**

$$
\Delta\Pi_\ell\simeq
\frac{2\pi^2}{\sqrt{\ell(\ell+1)}}
\left[
\int_{r_1}^{r_2}\frac{N(r)}r\,dr
\right]^{-1}
$$

**In plain language:** Gravity modes probe stable stratification in the stellar interior through buoyancy. Their characteristic period spacing is sensitive to the core structure, making it possible to distinguish a hydrogen-shell-burning red giant from a core-helium-burning star using mixed modes.

### 11.15. Rotational splitting of oscillation frequencies

**For slow, rigid rotation treated as a first-order perturbation:**

$$
\nu_{n\ell m}\simeq
\nu_{n\ell0}
+m(1-C_{n\ell})\frac{\Omega}{2\pi}
$$

**In plain language:** Rotation splits oscillation modes that would otherwise have identical frequencies. The splitting depends on the rotation rate and the properties of the mode. Differential rotation is measured using mode-dependent rotational kernels rather than a single angular velocity.

### 11.16. Cepheid period–luminosity relation

**A common empirical form in a specified photometric band:**

$$
M_X=A_X+B_X\log_{10}
\left(\frac{P_{\mathrm{puls}}}{\mathrm{day}}\right)
$$

**In plain language:** Classical Cepheids with longer pulsation periods are generally more luminous. This calibrated relationship allows their intrinsic brightness and distance to be estimated. The coefficients depend on the band, pulsation mode, population and metallicity-related corrections. In this equation $A_X$ is a fitted zero point, not extinction.

## 12. Stellar populations, ages and chemical enrichment

### 12.1. Initial mass function (IMF)

$$
\xi(M)=\frac{dN}{dM}
$$

**Salpeter power-law approximation over an appropriate intermediate and high-mass interval:**

$$
\xi(M)\propto M^{-2.35}
$$

**In plain language:** The initial mass function describes how many stars form within each mass interval. Lower-mass stars are generally more numerous. The slope changes at lower masses in commonly used IMF models, and no single Salpeter power law should be extrapolated over all possible stellar masses.

### 12.2. Main-sequence turnoff and stellar population age

$$
t_{\mathrm{cluster}}\simeq t_{\mathrm{MS}}(M_{\mathrm{turnoff}})
$$

**In plain language:** In an approximately coeval cluster, stars more massive than the main-sequence turnoff have already evolved beyond central hydrogen burning. Comparing the turnoff mass and luminosity to stellar evolution models provides an estimate of the population's age.

### 12.3. Initial–final mass relation

$$
M_{\mathrm{rem}}=
f_{\mathrm{IFMR}}(M_{\mathrm{initial}},Z,\Omega,\ldots)
$$

**In plain language:** The mass of a compact remnant depends on its progenitor's initial mass, chemical composition, rotation, mass loss and other properties, particularly binary interactions where relevant. There is no single universal analytic initial–final mass relation. White dwarf relations can be calibrated empirically, while neutron star and black hole masses also depend on explosion and fallback physics.

### 12.4. Integrated light of a simple stellar population

**For a coeval population with a fixed metallicity and stellar luminosity per wavelength $l_\lambda(M,t,Z)$:**

$$
L_\lambda(t,Z)=
\int_{M_{\min}}^{M_{\max}}
l_\lambda(M,t,Z)\xi(M)\,dM
$$

**In plain language:** A population's combined spectrum is obtained by adding the spectra of all stars and remnants, weighted by the number formed at each initial mass. Their spectra change as stars move through different evolutionary stages.

### 12.5. Stellar population synthesis with an extended star-formation history

**With star-formation rate $\psi(t')$ measured as mass per time and simple-population luminosity $l_{\lambda,\mathrm{SSP}}$ per unit initial mass:**

$$
L_\lambda(t)=
\int_0^t
\psi(t')l_{\lambda,\mathrm{SSP}}(t-t',Z(t'))\,dt'
$$

**In plain language:** A galaxy contains generations of stars with different ages and compositions. Its integrated spectrum is the sum of the light produced by these populations, weighted by when and how rapidly stars formed.

### 12.6. Net stellar chemical yield

**A simple definition for the newly synthesized mass of isotope $i$ returned to the environment:**

$$
y_i=\int_0^{t_f}
[X_{i,\mathrm{ej}}(t)-X_{i,0}]
\dot M_{\mathrm{loss}}(t)\,dt
$$

**In plain language:** A star can enrich or deplete an element in its surroundings by ejecting material whose composition differs from the original stellar composition. The yield includes wind and explosive ejecta if all ejection episodes are included. Production and destruction can give positive or negative net yields.

### 12.7. Closed-box chemical evolution

**In a simple well-mixed closed box with instantaneous recycling, no inflow or outflow, and constant true metal yield $y_Z$ per unit mass locked into long-lived stars and remnants:**

$$
Z-Z_0=y_Z\ln\left(\frac1{\mu_{\mathrm{gas}}}\right)
$$

$$
\mu_{\mathrm{gas}}=\frac{M_{\mathrm{gas}}}{M_{\mathrm{total}}}
$$

**In plain language:** Stars create heavy elements and return some of them to the gas. In the idealized closed-box model, metallicity rises as the gas reservoir is consumed. Real galaxies undergo gas inflow, outflow and delayed enrichment, so the model is only a simple reference.

## Glossary of frequently used symbols

Symbols reused in different contexts are defined locally. In particular, $n$ may denote number density, polytropic index or a mode index; $\mu$ denotes mean molecular weight unless explicitly used as a reduced mass.

| Symbol | Meaning |
| --- | --- |
| $G,c$ | Gravitational constant; speed of light |
| $r,m(r)$ | Radial coordinate and enclosed mass |
| $M,R,L$ | Total stellar mass, radius and luminosity |
| $M_\odot,R_\odot,L_\odot$ | Solar mass, radius and luminosity |
| $\rho,P,T$ | Density, pressure and absolute temperature |
| $u,s$ | Specific internal energy and specific entropy |
| $\epsilon_{\mathrm{nuc}},\epsilon_{\mathrm{grav}}$ | Specific nuclear and gravothermal energy generation rates |
| $\epsilon_{\mathrm{loss}}$ | Specific energy loss rate, including escaping neutrinos as appropriate |
| $k_B,h,\hbar$ | Boltzmann constant, Planck constant, reduced Planck constant |
| $m_u,m_e$ | Atomic mass constant and electron mass |
| $X,Y,Z$ | Hydrogen, helium and heavy-element mass fractions |
| $X_i,Y_i$ | Isotope mass fraction and approximate abundance per baryon |
| $Y_e,\mu_e$ | Electron fraction and electron mean molecular weight |
| $\mu$ | Gas mean molecular weight |
| $\sigma_{\mathrm{SB}},a_{\mathrm{rad}}$ | Stefan–Boltzmann and radiation-density constants |
| $\kappa_R,\kappa_F$ | Rosseland mean opacity and flux-mean opacity |
| $\sigma_T$ | Thomson scattering cross section |
| $\Gamma_1$ | First adiabatic exponent |
| $c_s$ | Sound speed |
| $c_P,c_V$ | Mass-specific heat capacities |
| $\nabla,\nabla_{\mathrm{rad}},\nabla_{\mathrm{ad}},\nabla_\mu$ | Logarithmic temperature, radiative, adiabatic and molecular-weight gradients |
| $N$ | Brunt–Väisälä frequency in oscillation theory |
| $H_P,\ell_{\mathrm{mix}}$ | Pressure scale height and mixing length |
| $\alpha_{\mathrm{MLT}},D_{\mathrm{mix}}$ | Mixing-length parameter and effective chemical mixing coefficient |
| $\lambda_J,M_J$ | Jeans length and Jeans mass |
| $t_{\mathrm{ff}},t_{\mathrm{dyn}},t_{\mathrm{KH}},t_{\mathrm{nuc}}$ | Free-fall, dynamical, Kelvin–Helmholtz and nuclear timescales |
| $Q_{\mathrm{nuc}},\epsilon_T$ | Nuclear reaction energy and local temperature sensitivity of nuclear generation |
| $\langle\sigma v\rangle$ | Thermally averaged nuclear reaction coefficient |
| $E_G,E_0$ | Gamow energy and Gamow peak energy |
| $q_H,q_{H,\mathrm{heat}}$ | Hydrogen fusion energy per unit mass consumed and deposited heat per unit mass consumed |
| $M_c,L_H$ | Core mass and hydrogen-burning shell luminosity |
| $L_{\mathrm{Edd}},\Gamma_{\mathrm{Edd}}$ | Eddington luminosity and Eddington factor |
| $\dot M_{\mathrm{loss}},v_\infty$ | Positive stellar mass-loss rate and wind terminal velocity |
| $\Omega,J,I$ | Angular rotation frequency, angular momentum and moment of inertia |
| $a_{\mathrm{orb}},e_{\mathrm{orb}},P_{\mathrm{orb}}$ | Orbital semimajor axis, eccentricity and period |
| $R_L,q$ | Roche-lobe radius and binary mass ratio |
| $\alpha_{\mathrm{CE}},\lambda_{\mathrm{CE}}$ | Common-envelope efficiency and binding-energy structure parameters |
| $M_{\mathrm{Ch}}$ | Ideal Chandrasekhar mass scale |
| $M_{\mathrm{WD}},M_{\mathrm{NS}},M_{\mathrm{BH}}$ | White dwarf, neutron star and black hole masses |
| $M_{\mathrm{ej}},E_{\mathrm{exp}}$ | Supernova ejecta mass and explosion energy |
| $f_{\mathrm{Ni}},f_{\mathrm{Co}}$ | Effective fractions of non-neutrino radioactive decay energy deposited in ejecta |
| $T_{\mathrm{eff}}$ | Effective stellar temperature |
| $L_\gamma,L_\nu$ | Photon and neutrino luminosities |
| $M_{\mathrm{bol}},m_X,M_X$ | Absolute bolometric, apparent band and absolute band magnitudes |
| $\Delta\nu,\nu_{\max}$ | Acoustic large frequency separation and frequency of maximum oscillation power |
| $\Delta\Pi_\ell$ | Asymptotic gravity-mode period spacing |
| $\xi(M)$ | Initial mass function |
| $\psi(t)$ | Star-formation rate |
| $y_i,y_Z$ | Net isotope yield and true metal yield in the specified population model |

## References for further study

- Onno R. Pols, *[Stellar Structure and Evolution](https://aprsa.villanova.edu/files/pols.pdf)*, Utrecht University lecture notes (2011). Stellar equations, equations of state, transport, nuclear reactions and evolutionary stages.
- B. Paxton et al., *[Modules for Experiments in Stellar Astrophysics (MESA)](https://arxiv.org/abs/1009.1622)*, The Astrophysical Journal Supplement Series (2011). Coupled computational stellar structure and composition, with comparisons across evolutionary regimes.
- B. Paxton et al., *[MESA: Giant Planets, Oscillations, Rotation, and Massive Stars](https://arxiv.org/abs/1301.0319)* (2013). Stellar rotation, chemical transport, oscillations and massive-star evolution.
- B. Paxton et al., *[MESA: Binaries, Pulsations, and Explosions](https://arxiv.org/abs/1506.03146)* (2015). Binary evolution, coupled nuclear networks and explosive stages.
- B. Paxton et al., *[MESA: Pulsating Variable Stars, Rotation, Convective Boundaries, and Energy Conservation](https://arxiv.org/abs/1903.01426)* (2019). Convective boundaries, pulsations and energy conservation.
- H.-T. Janka, *[Explosion Mechanisms of Core-Collapse Supernovae](https://arxiv.org/abs/1206.2503)*, Annual Review of Nuclear and Particle Science (2012). Core-collapse dynamics, neutrino heating and compact remnants.
- W. J. Chaplin and A. Miglio, *[Asteroseismology of Solar-Type and Red-Giant Stars](https://arxiv.org/abs/1303.1957)*, Annual Review of Astronomy and Astrophysics (2013). Seismic observables and constraints on stellar evolution.
- [MESA project](https://mesastar.org/). Public computational stellar evolution software and documentation.

**Key takeaway:** The evolution of a star follows from the coupled conservation of mass, momentum, energy, angular momentum and nuclear abundances. Its equation of state, opacity, energy-transport mechanisms and reaction rates determine how its structure changes. Initial mass and composition are essential, but rotation, winds, mixing and binary interaction can alter the entire evolutionary pathway and final remnant.
