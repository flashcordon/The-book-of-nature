# The main equations of condensed matter physics

Condensed matter physics studies the collective behavior of matter, including crystalline solids, liquids, magnetic materials, semiconductors, superconductors, superfluids and soft matter. Unlike classical electromagnetism, it is not governed by a single small set of universal equations: different effective theories describe different phases, length scales and physical regimes.

The following reference presents major equations and models, with plain-language explanations and their principal conditions of validity. SI units are used throughout, except for dimensionless quantities and explicitly defined conventions. The elementary charge $e$ is positive, so an electron has charge $-e$.

## 1. Quantum-mechanical and statistical foundations

### 1.1. Schrödinger equation

**Time-dependent form:**

$$
i\hbar\frac{\partial}{\partial t}|\Psi(t)\rangle
=\hat H|\Psi(t)\rangle
$$

**Time-independent form:**

$$
\hat H|\Psi_n\rangle=E_n|\Psi_n\rangle
$$

**In plain language:** The Hamiltonian determines how the quantum state of a material evolves and which energies are accessible to it.

### 1.2. Microscopic Hamiltonian of electrons and nuclei

**In the nonrelativistic Coulomb approximation:**

$$
\begin{aligned}
\hat H={}&-\sum_i\frac{\hbar^2}{2m_e}\nabla_i^2
-\sum_I\frac{\hbar^2}{2M_I}\nabla_I^2\\
&+\frac{e^2}{4\pi\varepsilon_0}
\left[
\sum_{i<j}\frac{1}{\lvert\mathbf r_i-\mathbf r_j\rvert}
+\sum_{I<J}\frac{Z_IZ_J}{\lvert\mathbf R_I-\mathbf R_J\rvert}
-\sum_{i,I}\frac{Z_I}{\lvert\mathbf r_i-\mathbf R_I\rvert}
\right]
\end{aligned}
$$

**In plain language:** The microscopic energy of matter consists of the kinetic energies of electrons and nuclei, the repulsion between particles of like charge, and the attraction between electrons and nuclei. This is a starting point for understanding chemical bonding and material properties. The electronic wave function must also obey fermionic antisymmetry. Relativistic corrections, external fields and other effects are not included here.

### 1.3. Born–Oppenheimer approximation

$$
\Psi(\{\mathbf r_i\},\{\mathbf R_I\})
\simeq
\psi_e(\{\mathbf r_i\};\{\mathbf R_I\})\chi_N(\{\mathbf R_I\})
$$

**In plain language:** Because nuclei are much heavier than electrons, electronic motion can often be calculated with the nuclei held fixed. The resulting electronic energy then determines an effective potential for nuclear motion. The approximation can fail near electronic degeneracies or when nuclear and electronic dynamics are strongly coupled.

### 1.4. Fermi–Dirac distribution

$$
f_{\mathrm{FD}}(E)=
\frac{1}{e^{(E-\mu)/(k_BT)}+1}
$$

**In plain language:** Fermions, including electrons, obey the Pauli exclusion principle: each single-particle quantum state can be occupied by at most one identical fermion. At zero temperature, the states below the Fermi energy are filled and those above it are empty in an ideal Fermi gas.

### 1.5. Bose–Einstein distribution

$$
f_{\mathrm{BE}}(E)=
\frac{1}{e^{(E-\mu)/(k_BT)}-1}
$$

**In plain language:** Bosons can occupy the same quantum state in arbitrarily large numbers. Their average occupation depends on energy, temperature and chemical potential, which can lead to collective quantum phenomena such as Bose–Einstein condensation. The formula applies to noninteracting bosons in thermal equilibrium, with the appropriate chemical potential.

### 1.6. Partition function and free energy

**In the canonical ensemble:**

$$
Z=\operatorname{Tr}\left(e^{-\hat H/(k_BT)}\right)
$$

$$
F=-k_BT\ln Z
$$

**In plain language:** The partition function sums the statistical weights of quantum states. The Helmholtz free energy obtained from it determines equilibrium thermodynamic properties, including which phases are favored at a given temperature and volume.

## 2. Crystal structure and diffraction

### 2.1. Bravais lattice

$$
\mathbf R=n_1\mathbf a_1+n_2\mathbf a_2+n_3\mathbf a_3,
\qquad n_i\in\mathbb Z
$$

**In plain language:** A periodic crystal can be described by repeating a set of primitive lattice vectors throughout space. A crystal structure is formed by attaching an atomic basis to each lattice point.

### 2.2. Reciprocal lattice

$$
\mathbf a_i\cdot\mathbf b_j=2\pi\delta_{ij}
$$

$$
\mathbf G=h\mathbf b_1+k\mathbf b_2+l\mathbf b_3,
\qquad h,k,l\in\mathbb Z
$$

**In plain language:** The reciprocal lattice describes crystal periodicity in wave-vector space rather than physical space. It is particularly useful for diffraction, electronic band structure and phonon dispersion.

### 2.3. Bragg's law

$$
2d\sin\theta=m\lambda
$$

**In plain language:** Waves scattered by successive crystal planes interfere constructively when the difference in their travel distances equals an integer multiple of their wavelength. This allows crystallographic plane spacings to be measured with X-rays, neutrons or electrons. The angle $\theta$ is measured relative to the reflecting planes.

### 2.4. Laue diffraction condition

$$
\mathbf k_{\mathrm{out}}-\mathbf k_{\mathrm{in}}=\mathbf G
$$

**In plain language:** In elastic diffraction from a periodic crystal, constructive interference occurs when the change in wave vector equals a reciprocal lattice vector.

### 2.5. Crystal structure factor

**In the kinematic approximation for diffraction from a unit cell:**

$$
F(\mathbf G)=\sum_{j=1}^{N_b}
f_j(\mathbf G)e^{i\mathbf G\cdot\mathbf r_j}
$$

$$
I(\mathbf G)\propto |F(\mathbf G)|^2
$$

**In plain language:** Waves scattered by atoms within a unit cell can reinforce or cancel one another. The structure factor determines their combined scattering amplitude and, after accounting for experimental factors, the intensity of a diffraction reflection.

## 3. Lattice vibrations and elasticity

### 3.1. Harmonic lattice Hamiltonian

$$
H_{\mathrm{lat}}=
\sum_{\mathbf R,\alpha}\frac{p_{\mathbf R\alpha}^2}{2M_{\mathbf R}}
+\frac12\sum_{\mathbf R,\mathbf R',\alpha,\beta}
\Phi_{\alpha\beta}(\mathbf R,\mathbf R')
u_{\mathbf R\alpha}u_{\mathbf R'\beta}
$$

**In plain language:** Small displacements of atoms from their equilibrium positions can be treated as coupled harmonic oscillators. The mass of each atom and the restoring forces between atoms determine the allowed vibration modes. The notation shown assumes each equilibrium position labels an atom.

### 3.2. Phonon dispersion in a monatomic chain

**For a one-dimensional chain of identical atoms of mass $M$, lattice spacing $a$, and nearest-neighbor spring constant $K_s$:**

$$
\omega(k)=2\sqrt{\frac{K_s}{M}}
\left|\sin\left(\frac{ka}{2}\right)\right|
$$

**In plain language:** Vibrations of a crystal have frequencies that depend on wavelength. This relationship, called a dispersion relation, shows that long-wavelength vibrations behave like sound waves while short-wavelength vibrations are influenced by the discrete atomic lattice.

### 3.3. Quantized lattice vibrations

$$
\hat H_{\mathrm{ph}}=\sum_{\mathbf q,s}
\hbar\omega_{\mathbf q s}
\left(\hat b^\dagger_{\mathbf q s}\hat b_{\mathbf q s}+\frac12\right)
$$

**In plain language:** Each normal mode of a harmonic crystal can be quantized. A phonon is one quantum of lattice vibrational energy, with energy $\hbar\omega$. Even an unexcited mode retains zero-point energy.

### 3.4. Phonon group velocity

$$
\mathbf v_g=\nabla_{\mathbf q}\omega(\mathbf q)
$$

**In plain language:** The group velocity describes how a lattice vibration wave packet, and the energy associated with it, propagates through the crystal.

### 3.5. Debye model of lattice heat capacity

**For a three-dimensional solid in the Debye approximation:**

$$
C_V=9Nk_B\left(\frac{T}{\Theta_D}\right)^3
\int_0^{\Theta_D/T}
\frac{x^4e^x}{(e^x-1)^2}\,dx
$$

**Low-temperature limit:**

$$
C_V\simeq\frac{12\pi^4}{5}Nk_B
\left(\frac{T}{\Theta_D}\right)^3
\qquad (T\ll\Theta_D)
$$

**High-temperature limit (Dulong–Petit law):**

$$
C_V\simeq 3Nk_B
\qquad (T\gg\Theta_D)
$$

**In plain language:** The Debye model approximates the vibrational spectrum of a solid. At low temperatures, relatively few phonon modes are thermally excited and lattice heat capacity grows as the cube of temperature. At high temperatures, the lattice heat capacity approaches three times Boltzmann's constant per atom in the classical harmonic limit.

### 3.6. Strain tensor

**For small displacements:**

$$
\epsilon_{ij}=\frac12
\left(\frac{\partial u_i}{\partial x_j}
+\frac{\partial u_j}{\partial x_i}\right)
$$

**In plain language:** The strain tensor measures local stretching, compression and shear in a material, independently of infinitesimal rigid rotations.

### 3.7. Generalized Hooke's law

**For linear elasticity:**

$$
\sigma_{ij}=\sum_{k,l}C_{ijkl}\epsilon_{kl}
$$

$$
u_{\mathrm{el}}=\frac12\sum_{i,j,k,l}
C_{ijkl}\epsilon_{ij}\epsilon_{kl}
$$

**In plain language:** In the small-deformation regime, stress is proportional to strain through the elastic stiffness tensor. The second equation gives the elastic energy stored per unit volume.

### 3.8. Elastic wave speeds

**For a homogeneous isotropic elastic solid:**

$$
v_L=\sqrt{\frac{K+\frac43G_s}{\rho_m}}
$$

$$
v_T=\sqrt{\frac{G_s}{\rho_m}}
$$

**In plain language:** Longitudinal waves involve compression and shear resistance, whereas transverse waves depend on shear resistance alone. A stiffer material generally transmits elastic disturbances faster at the same density.

## 4. Electronic structure and energy bands

### 4.1. Bloch's theorem

**For electrons in a periodic potential:**

$$
\psi_{n\mathbf k}(\mathbf r)=
e^{i\mathbf k\cdot\mathbf r}u_{n\mathbf k}(\mathbf r),
\qquad
u_{n\mathbf k}(\mathbf r+\mathbf R)=u_{n\mathbf k}(\mathbf r)
$$

**In plain language:** An electron in a perfect periodic crystal can be described by a plane wave modulated by a function that has the same periodicity as the lattice. The electron states are organized into energy bands labeled by a band index and wave vector.

### 4.2. Free-electron dispersion relation

$$
E(\mathbf k)=\frac{\hbar^2|\mathbf k|^2}{2m_e}
$$

**In plain language:** A free nonrelativistic electron has kinetic energy proportional to the square of its wave vector. This is a useful starting approximation for conduction electrons in some metals.

### 4.3. Fermi wave vector and Fermi energy

**For a three-dimensional noninteracting electron gas at zero temperature with two spin states:**

$$
k_F=(3\pi^2n_e)^{1/3}
$$

$$
E_F=\frac{\hbar^2k_F^2}{2m_e}
$$

**In plain language:** Because electrons cannot all occupy the same quantum state, they fill a sphere of available states in wave-vector space up to a maximum wave vector. The corresponding highest occupied energy at zero temperature is the Fermi energy.

### 4.4. Density of electronic states

**For a three-dimensional free electron gas, including both spin states, per unit volume:**

$$
D(E)=\frac{1}{2\pi^2}
\left(\frac{2m_e}{\hbar^2}\right)^{3/2}\sqrt{E}
\qquad(E>0)
$$

$$
n_e=\int_0^\infty D(E)f_{\mathrm{FD}}(E)\,dE
$$

**In plain language:** The density of states measures how many electron states are available within each energy interval. Multiplying it by the occupation probability and integrating gives the electron concentration.

### 4.5. Tight-binding model

**For a one-dimensional lattice with one orbital per site and nearest-neighbor hopping $t_h$:**

$$
\hat H=-t_h\sum_{j,s}
(\hat c^\dagger_{j+1,s}\hat c_{j,s}
+\hat c^\dagger_{j,s}\hat c_{j+1,s})
+\epsilon_0\sum_{j,s}\hat n_{j,s}
$$

$$
E(k)=\epsilon_0-2t_h\cos(ka)
$$

**In plain language:** Electrons that are mainly associated with atomic orbitals can tunnel or hop between neighboring atoms. The overlap between orbitals turns discrete atomic energy levels into a continuous band in the infinite-crystal limit.

### 4.6. Electron velocity in an energy band

$$
\mathbf v_n(\mathbf k)=
\frac{1}{\hbar}\nabla_{\mathbf k}E_n(\mathbf k)
$$

**In plain language:** The velocity of an electron wave packet in a band depends on the slope of the energy band, not simply on the electron's wave vector.

### 4.7. Effective mass tensor

$$
(m^{*-1})_{ij}=
\frac{1}{\hbar^2}
\frac{\partial^2E_n(\mathbf k)}
{\partial k_i\,\partial k_j}
$$

**In plain language:** The curvature of an energy band determines how a charge carrier accelerates in response to an applied force. Near a parabolic band extremum, the carrier behaves approximately like a free particle with an effective mass that can differ from its actual mass.

### 4.8. Electronic heat capacity of a degenerate Fermi gas

**At temperatures much smaller than the Fermi temperature, using the density of states per unit volume:**

$$
\frac{C_{V,e}}{\mathcal V}
\simeq\frac{\pi^2}{3}D(E_F)k_B^2T
$$

**In plain language:** At low temperatures, only electrons close to the Fermi energy can be thermally excited. Their contribution to the heat capacity of a normal noninteracting metal is therefore approximately proportional to temperature.

### 4.9. Kohn–Sham density functional theory

$$
\left[
-\frac{\hbar^2}{2m_e}\nabla^2
+V_{\mathrm{ext}}(\mathbf r)
+V_H(\mathbf r)
+V_{\mathrm{xc}}(\mathbf r)
\right]\phi_i(\mathbf r)=\epsilon_i\phi_i(\mathbf r)
$$

$$
n_e(\mathbf r)=\sum_i f_i|\phi_i(\mathbf r)|^2
$$

**In plain language:** Density functional theory replaces the interacting-electron ground-state problem with an auxiliary system of noninteracting particles that reproduces the electron density. The effective potentials account for external fields, classical electron repulsion and quantum exchange and correlation. In practice, the exchange-correlation functional is approximated; the auxiliary orbital energies are not generally exact excitation energies.

## 5. Electrical, thermal and optical transport

### 5.1. Semiclassical electron motion

**For an isolated band, neglecting Berry-curvature corrections:**

$$
\dot{\mathbf r}=\frac{1}{\hbar}\nabla_{\mathbf k}E_n(\mathbf k)
$$

$$
\hbar\dot{\mathbf k}=q
(\mathbf E+\dot{\mathbf r}\times\mathbf B)
$$

**In plain language:** An electron wave packet moves according to its band dispersion, while applied electric and magnetic fields change its crystal momentum. Here $q=-e$ for electrons.

### 5.2. Drude conductivity

**For a homogeneous isotropic conductor with a single carrier type and relaxation time $\tau$:**

$$
\mathbf J=\sigma_{\mathrm{dc}}\mathbf E
$$

$$
\sigma_{\mathrm{dc}}=\frac{n_e e^2\tau}{m^*}
$$

$$
\rho_{\mathrm{el}}=\frac{1}{\sigma_{\mathrm{dc}}}
$$

**In plain language:** Electrical conductivity increases when there are more mobile charge carriers, when they experience fewer momentum-relaxing collisions, or when their effective mass is smaller. Resistivity is the inverse of conductivity.

### 5.3. Carrier mobility

$$
\mu_{\mathrm{mob}}=\frac{|q|\tau}{m^*}
$$

**In plain language:** Mobility measures how quickly charge carriers acquire a drift velocity under an applied electric field. It depends on their effective mass and the rate at which they lose momentum through scattering.

### 5.4. Ordinary Hall effect

**In a simple single-carrier conductor with a signed charge $q$:**

$$
R_H=\frac{1}{nq}
$$

$$
E_y=R_HJ_xB_z
$$

**In plain language:** A perpendicular magnetic field deflects moving carriers and produces a transverse electric field. In the simple one-carrier model, the sign of the Hall coefficient reveals the carrier charge and its magnitude gives the carrier concentration.

### 5.5. Boltzmann transport equation

**In the relaxation-time approximation:**

$$
\frac{\partial f}{\partial t}
+\dot{\mathbf r}\cdot\nabla_{\mathbf r}f
+\dot{\mathbf k}\cdot\nabla_{\mathbf k}f
=-\frac{f-f_0}{\tau}
$$

**In plain language:** The distribution of charge carriers changes because particles move, forces change their momentum, and collisions tend to restore local equilibrium. This equation provides a semiclassical model for transport in solids.

### 5.6. Diffusion and Fick's law

**For a constant scalar diffusion coefficient:**

$$
\mathbf j_N=-D\nabla n
$$

$$
\frac{\partial n}{\partial t}=D\nabla^2n
$$

**In plain language:** Particles diffuse down concentration gradients, from regions of higher concentration toward regions of lower concentration. The diffusion equation describes how concentration becomes more uniform over time.

### 5.7. Einstein relation

**For dilute nondegenerate charge carriers near thermal equilibrium:**

$$
D=\mu_{\mathrm{mob}}\frac{k_BT}{|q|}
$$

**In plain language:** The ability of particles to diffuse because of thermal motion is related to their ability to drift under an electric field. Temperature sets the ratio between diffusion and electrical mobility.

### 5.8. Fourier's law of heat conduction

**For an isotropic medium:**

$$
\mathbf j_Q=-\kappa_{\mathrm{th}}\nabla T
$$

**In plain language:** Heat flows toward colder regions at a rate proportional to the temperature gradient. Thermal conductivity depends on the carriers of energy, which may include electrons, phonons or other excitations.

### 5.9. Kinetic estimate of phonon thermal conductivity

**For a three-dimensional isotropic phonon gas with representative speed and mean free path:**

$$
\kappa_{\mathrm{ph}}\simeq\frac13 c_{V,\mathrm{ph}}v_g\ell
$$

**In plain language:** Lattice heat conduction depends on how much vibrational energy can be stored, how quickly phonons travel and how far they travel before being scattered. Here $c_{V,\mathrm{ph}}$ is the heat capacity per unit volume.

### 5.10. Wiedemann–Franz law

**For a degenerate normal metal dominated by elastic scattering near the Fermi energy:**

$$
\frac{\kappa_e}{\sigma_{\mathrm{dc}}T}
\simeq L_0=\frac{\pi^2k_B^2}{3e^2}
$$

**In plain language:** The same electrons often carry both electric charge and heat in a normal metal. Under suitable conditions, the ratio of electronic thermal conductivity to electrical conductivity is proportional to temperature.

### 5.11. Plasma frequency and optical Drude response

**For a single free-carrier component with a frequency dependence proportional to $e^{-i\omega t}$:**

$$
\omega_p=\sqrt{\frac{n_e e^2}{\varepsilon_0m^*}}
$$

$$
\sigma(\omega)=\frac{\sigma_{\mathrm{dc}}}{1-i\omega\tau}
$$

$$
\varepsilon_r(\omega)=\varepsilon_\infty
-\frac{\omega_p^2}{\omega(\omega+i/\tau)}
$$

**In plain language:** Mobile electrons in a material can oscillate collectively, producing a characteristic plasma frequency. Their ability to follow an alternating electric field depends on the driving frequency and scattering rate, which helps explain the optical properties of metals and other conducting materials.

## 6. Semiconductors and dielectric materials

### 6.1. Semiconductor band gap

$$
E_g=E_c-E_v
$$

**In plain language:** In a semiconductor or band insulator, the band gap is the energy difference between the bottom of the conduction band and the top of the valence band. Electrons must gain sufficient energy to reach the conduction band, leaving holes behind.

### 6.2. Electron and hole concentrations

**For a nondegenerate semiconductor in thermal equilibrium:**

$$
n=N_c\exp\left(-\frac{E_c-\mu}{k_BT}\right)
$$

$$
p=N_v\exp\left(-\frac{\mu-E_v}{k_BT}\right)
$$

**In plain language:** The number of thermally excited electrons and holes depends on the positions of the band edges relative to the chemical potential, as well as on temperature and the available electronic states.

### 6.3. Intrinsic carrier density and mass-action law

**For a nondegenerate semiconductor in thermal equilibrium:**

$$
np=n_i^2=N_cN_v\exp\left(-\frac{E_g}{k_BT}\right)
$$

**In plain language:** In an intrinsic semiconductor, thermal excitation creates equal numbers of conduction electrons and holes. In a doped semiconductor at equilibrium, the electron and hole concentrations adjust so that their product remains equal to the square of the intrinsic carrier concentration.

### 6.4. Semiconductor conductivity

$$
\sigma_{\mathrm{dc}}=e(n\mu_n+p\mu_p)
$$

**In plain language:** Both conduction electrons and positively charged holes contribute to electrical conduction. Conductivity depends on the concentration and mobility of each type of carrier.

### 6.5. Semiconductor charge neutrality

**For an electrically neutral bulk semiconductor:**

$$
p+N_D^+=n+N_A^-
$$

**In plain language:** The total concentration of positive charges, including holes and ionized donors, must balance the concentration of negative charges, including electrons and ionized acceptors, within a neutral bulk region.

### 6.6. Shockley diode equation

**For a diode in a regime where the exponential current model is appropriate:**

$$
I=I_s\left[
\exp\left(\frac{eV_b}{n_{\mathrm{id}}k_BT}\right)-1
\right]
$$

**In plain language:** Forward bias across a p–n junction can increase current exponentially because it reduces the barrier to carrier injection. Reverse bias ordinarily produces a much smaller current before breakdown. Real devices deviate from this model at high currents, reverse breakdown and other nonideal conditions.

### 6.7. Dielectric polarization

**For a linear isotropic dielectric:**

$$
\mathbf P=\varepsilon_0\chi_e\mathbf E
$$

$$
\mathbf D=\varepsilon_0\mathbf E+\mathbf P
=\varepsilon_0\varepsilon_r\mathbf E,
\qquad \varepsilon_r=1+\chi_e
$$

**In plain language:** An electric field displaces or reorients electric charges within a dielectric, producing polarization. Electric susceptibility measures the strength of the response, and relative permittivity describes how polarization modifies the electric displacement field.

## 7. Magnetism and spin systems

### 7.1. Electronic spin magnetic moment

$$
\boldsymbol\mu_s=-g_s\mu_B\frac{\hat{\mathbf S}}{\hbar}
$$

$$
\mu_B=\frac{e\hbar}{2m_e}
$$

**In plain language:** An electron's spin angular momentum is associated with a magnetic dipole moment that tends to point opposite to its spin. The Bohr magneton sets the characteristic scale of electronic magnetic moments.

### 7.2. Zeeman energy

$$
\hat H_Z=-\boldsymbol\mu\cdot\mathbf B
$$

**In plain language:** A magnetic moment interacting with a magnetic field has lower energy when aligned with the field. In a quantum system, the field can split previously degenerate energy levels.

### 7.3. Magnetic susceptibility

**For a linear isotropic magnetic material in SI units:**

$$
\mathbf M=\chi_m\mathbf H
$$

$$
\mathbf B=\mu_0(\mathbf H+\mathbf M)
=\mu_0(1+\chi_m)\mathbf H
$$

**In plain language:** Magnetic susceptibility measures the magnetization induced by an applied magnetic excitation field. Positive susceptibility corresponds to a magnetization along the field and negative susceptibility to a magnetization opposing it.

### 7.4. Curie's law

**For dilute noninteracting paramagnetic moments in the weak-field or high-temperature limit:**

$$
\chi_m=\frac{C_{\mathrm{Curie}}}{T}
$$

$$
C_{\mathrm{Curie}}=
\frac{\mu_0n_m(g_J\mu_B)^2J(J+1)}{3k_B}
$$

**In plain language:** A magnetic field tends to align paramagnetic moments, whereas thermal agitation randomizes them. Consequently, susceptibility increases as temperature decreases in the regime described by Curie's law.

### 7.5. Curie–Weiss law

**In the appropriate paramagnetic temperature range:**

$$
\chi_m=\frac{C_{\mathrm{Curie}}}{T-\Theta_{\mathrm{CW}}}
$$

**In plain language:** Interactions between magnetic moments modify the inverse-temperature dependence of susceptibility. A positive Curie–Weiss temperature usually indicates predominantly ferromagnetic interactions, and a negative one predominantly antiferromagnetic interactions, within this model.

### 7.6. Ising model

$$
H_{\mathrm{Ising}}=-J_{\mathrm{ex}}\sum_{\langle i,j\rangle}s_is_j
-\mu B\sum_i s_i,\qquad s_i=\pm1
$$

**In plain language:** The Ising model represents each local magnetic moment as pointing in one of two directions. Neighboring moments prefer to align when the exchange coupling is positive and anti-align when it is negative. The model captures collective ordering and phase transitions in suitable dimensions and parameter regimes.

### 7.7. Heisenberg model

**Using dimensionless spin operators $\hat{\mathbf s}_i=\hat{\mathbf S}_i/\hbar$ and $\langle i,j\rangle$ counting each coupled pair once:**

$$
\hat H_{\mathrm{Heis}}
=-J_{\mathrm{ex}}\sum_{\langle i,j\rangle}
\hat{\mathbf s}_i\cdot\hat{\mathbf s}_j
$$

**In plain language:** The Heisenberg model generalizes the Ising model by allowing magnetic spins to have three quantum-mechanical components rather than a single two-valued orientation. Their exchange interaction favors parallel spin correlations for positive coupling and antiparallel spin correlations for negative coupling.

### 7.8. Landau–Lifshitz–Gilbert equation

**For classical magnetization dynamics, using dimensionless magnetization direction $\mathbf m$ and positive gyromagnetic-ratio magnitude $\gamma_m$:**

$$
\frac{d\mathbf m}{dt}
=-\gamma_m\mathbf m\times\mathbf B_{\mathrm{eff}}
+\alpha_G\mathbf m\times\frac{d\mathbf m}{dt}
$$

**In plain language:** A magnetization direction precesses around its effective magnetic field while damping causes it to relax toward a lower-energy configuration.

## 8. Phase transitions and critical phenomena

### 8.1. Landau free energy

**For a scalar order parameter $\phi$ with inversion symmetry at zero conjugate field:**

$$
f(\phi,T)=f_0+
\frac{a_L}{2}(T-T_c)\phi^2+
\frac{b_L}{4}\phi^4-h_\phi\phi
$$

**In plain language:** Landau theory describes a phase transition by expanding the free energy around an order parameter, such as magnetization. The equilibrium state is the value of the order parameter that minimizes the free energy. The displayed form assumes a positive quartic coefficient and is a mean-field model for a continuous transition.

### 8.2. Spontaneous symmetry breaking

**In the preceding mean-field model with $a_L,b_L>0$ and $h_\phi=0$:**

$$
\phi_{\mathrm{eq}}=
\begin{cases}
0,&T\geq T_c,\\[4pt]
\displaystyle\pm\sqrt{\frac{a_L(T_c-T)}{b_L}},&T<T_c
\end{cases}
$$

**In plain language:** Above the critical temperature, the equilibrium order parameter vanishes. Below it, two symmetry-related ordered states become possible. A material can spontaneously choose one of them even though the underlying free energy treats both equally.

### 8.3. Critical scaling laws

**Near a continuous phase transition, with reduced temperature $t_r=(T-T_c)/T_c$:**

$$
|\phi|\propto(-t_r)^{\beta_{\mathrm{crit}}}
\quad(t_r<0,\ h_\phi=0)
$$

$$
\chi_\phi\propto |t_r|^{-\gamma_{\mathrm{crit}}},
\qquad
\xi\propto |t_r|^{-\nu_{\mathrm{crit}}}
$$

**In plain language:** Close to a continuous phase transition, the order parameter, susceptibility and correlation length follow characteristic power laws. Their critical exponents describe the collective behavior and may be shared by very different materials within the same universality class.

### 8.4. Landau–Ginzburg free-energy functional

$$
\mathcal F[\phi]=\int d^dr
\left[f(\phi,T)+\frac{K_\phi}{2}|\nabla\phi|^2\right]
$$

**In plain language:** When an order parameter varies across space, neighboring regions can resist being different from one another. The gradient term assigns an energy cost to these spatial variations and allows phenomena such as interfaces and domain walls to be described.

### 8.5. Equilibrium field equation

**For the preceding scalar Landau–Ginzburg functional, with constant $K_\phi$:**

$$
-K_\phi\nabla^2\phi+\frac{\partial f}{\partial\phi}=0
$$

**In plain language:** An equilibrium spatial configuration balances the local preference for a particular phase against the energetic cost of spatial variations.

### 8.6. Fluctuation–dissipation relation

**For a classical equilibrium observable $M$ coupled to an external field through the energy term $-hM$, when the observable does not itself depend explicitly on $h$:**

$$
\frac{\partial\langle M\rangle}{\partial h}
=\frac{\langle M^2\rangle-\langle M\rangle^2}{k_BT}
$$

**In plain language:** The response of a system to a weak external field is related to the size of its spontaneous equilibrium fluctuations. Large fluctuations can produce a large susceptibility near a critical point.

## 9. Superconductivity

### 9.1. BCS quasiparticle energy

**For a conventional uniform isotropic BCS superconductor:**

$$
E_{\mathbf k}=
\sqrt{\xi_{\mathbf k}^2+|\Delta|^2},
\qquad
\xi_{\mathbf k}=\epsilon_{\mathbf k}-\mu
$$

**In plain language:** In a conventional superconductor, electrons form correlated Cooper pairs. The resulting excitation spectrum has an energy gap, so creating a quasiparticle near the Fermi surface requires a nonzero amount of energy.

### 9.2. BCS gap equation

**For a constant attractive pairing interaction of magnitude $V_0$ in a Debye energy window and a constant single-spin density of states $N_0$ per unit volume:**

$$
1=N_0V_0\int_0^{\hbar\omega_D}
\frac{\tanh\left(\frac{\sqrt{\xi^2+|\Delta|^2}}{2k_BT}\right)}
{\sqrt{\xi^2+|\Delta|^2}}\,d\xi
$$

**In plain language:** The superconducting energy gap is determined self-consistently by the attractive interaction between electrons, their available states and thermal excitations. In this simplified BCS model, the gap disappears at the superconducting transition temperature.

### 9.3. Weak-coupling BCS gap and transition temperature

$$
k_BT_c\simeq1.13\,\hbar\omega_D
e^{-1/(N_0V_0)}
$$

$$
\frac{2\Delta(0)}{k_BT_c}\simeq3.53
$$

**In plain language:** In weak-coupling isotropic BCS superconductivity, stronger effective attraction and a larger density of electronic states can raise the critical temperature. The zero-temperature gap has a characteristic ratio to the transition temperature. Strong-coupling and unconventional superconductors may have different ratios.

### 9.4. London equations

**In a simple homogeneous superconductor with constant superconducting carrier density $n_s$, charge $q_s$ and effective mass $m_s$:**

$$
\frac{\partial\mathbf J_s}{\partial t}
=\frac{n_sq_s^2}{m_s}\mathbf E
$$

$$
\nabla\times\mathbf J_s
=-\frac{n_sq_s^2}{m_s}\mathbf B
$$

**In plain language:** An electric field accelerates the superconducting current without the ordinary resistive relaxation term. The second London equation describes the magnetic screening currents responsible for expelling magnetic fields from the superconducting bulk in the Meissner state.

### 9.5. London penetration depth

$$
\lambda_L=\sqrt{\frac{m_s}{\mu_0n_sq_s^2}}
$$

**For a planar surface with a field parallel to the surface in the Meissner state:**

$$
B(x)=B(0)e^{-x/\lambda_L}
$$

**In plain language:** Magnetic fields penetrate a superconductor only over a characteristic distance in the Meissner state. The larger the superconducting carrier density, the shorter the penetration depth, other things being equal.

### 9.6. Ginzburg–Landau free energy

**For a single-component conventional superconductor near its critical temperature, using pair charge $q_s=-2e$:**

$$
\mathcal F[\psi,\mathbf A]=\int d^3r
\left[
f_n+a_{\mathrm{GL}}|\psi|^2
+\frac{b_{\mathrm{GL}}}{2}|\psi|^4
+\frac{|(-i\hbar\nabla-q_s\mathbf A)\psi|^2}{2m_s}
+\frac{|\mathbf B|^2}{2\mu_0}
\right]
$$

$$
\mathbf B=\nabla\times\mathbf A
$$

**In plain language:** Ginzburg–Landau theory describes a superconductor through a complex order parameter representing the collective condensate. Its free energy includes the energetic preference for superconductivity, spatial variations, interaction with the magnetic vector potential and the energy of the magnetic field.

### 9.7. Coherence length and superconducting classification

**Within the single-component Ginzburg–Landau model below the critical temperature:**

$$
\xi_{\mathrm{GL}}=\sqrt{\frac{\hbar^2}{2m_s|a_{\mathrm{GL}}|}}
$$

$$
\kappa_{\mathrm{GL}}=\frac{\lambda}{\xi_{\mathrm{GL}}}
$$

$$
\begin{cases}
\kappa_{\mathrm{GL}}<1/\sqrt2 &: \text{type I},\\
\kappa_{\mathrm{GL}}>1/\sqrt2 &: \text{type II}.
\end{cases}
$$

**In plain language:** The coherence length describes the characteristic scale over which the superconducting order parameter varies in Ginzburg–Landau theory. Its ratio to the penetration depth distinguishes type-I superconductors from type-II superconductors, which can support quantized magnetic vortices over a range of applied fields.

### 9.8. Magnetic flux quantization

$$
\Phi_0=\frac{h}{2e}
$$

**For a closed path in a uniform London superconductor, with the winding sign defined consistently with the path orientation and pair charge:**

$$
\Phi+\mu_0\lambda_L^2\oint_C\mathbf J_s\cdot d\boldsymbol\ell=m\Phi_0
$$

$$
\Phi\simeq m\Phi_0,\qquad m\in\mathbb Z
$$

**In plain language:** The magnetic flux associated with a singly quantized vortex is one flux quantum because the superconducting order parameter is associated with paired electrons. More generally, fluxoid quantization is exact; magnetic flux alone approaches integer quantization when screening-current contributions to the fluxoid are negligible, such as along a path deep within a sufficiently thick superconducting ring.

### 9.9. Josephson equations

**For an ideal Josephson junction, with the voltage polarity chosen consistently with the phase difference $\delta$:**

$$
I=I_c\sin\delta
$$

$$
\frac{d\delta}{dt}=\frac{2eV_b}{\hbar}
$$

**In plain language:** A supercurrent can flow between two superconductors separated by a thin barrier without a voltage drop. An applied voltage causes their relative quantum phase to evolve, producing an alternating superconducting current.

## 10. Superfluidity and Bose–Einstein condensation

### 10.1. Bose–Einstein condensation temperature

**For a homogeneous three-dimensional ideal Bose gas:**

$$
T_{\mathrm{BEC}}=\frac{2\pi\hbar^2}{mk_B}
\left(\frac{n}{\zeta(3/2)}\right)^{2/3}
$$

**In plain language:** Below a characteristic temperature, a macroscopic fraction of bosons in an ideal three-dimensional gas occupies the same lowest-energy quantum state. The transition temperature depends on particle mass and density.

### 10.2. Condensate fraction

**For the same ideal Bose gas in the thermodynamic limit:**

$$
\frac{N_0}{N}=1-
\left(\frac{T}{T_{\mathrm{BEC}}}\right)^{3/2}
\qquad (T<T_{\mathrm{BEC}})
$$

**In plain language:** As temperature decreases below the condensation temperature, an increasing fraction of particles occupies the condensate. At zero temperature, all particles in an ideal gas occupy the ground state.

### 10.3. Gross–Pitaevskii equation

**For a dilute, weakly interacting three-dimensional Bose condensate, with condensate density $|\psi|^2$:**

$$
i\hbar\frac{\partial\psi}{\partial t}=
\left[-\frac{\hbar^2}{2m}\nabla^2
+V_{\mathrm{ext}}+g_b|\psi|^2\right]\psi
$$

$$
g_b=\frac{4\pi\hbar^2a_s}{m}
$$

**In plain language:** The Gross–Pitaevskii equation describes the collective quantum wave function of a dilute condensate. Its evolution depends on particle motion, external confinement and effective interactions between particles. The scattering length determines the interaction strength.

### 10.4. Quantized superfluid circulation

**For a neutral superfluid with order-parameter phase $\theta$ and condensed particle mass $m$:**

$$
\mathbf v_s=\frac{\hbar}{m}\nabla\theta
$$

$$
\oint_C\mathbf v_s\cdot d\boldsymbol\ell
=m_w\frac{h}{m},\qquad m_w\in\mathbb Z
$$

**In plain language:** The flow velocity of a superfluid depends on its macroscopic quantum phase. Because that phase must return to the same value modulo $2\pi$ around a closed path, circulation is quantized in discrete units.

### 10.5. Landau critical velocity

**For a uniform superfluid with an excitation energy spectrum $\varepsilon(p)$:**

$$
v_L=\min_{p>0}\frac{\varepsilon(p)}{p}
$$

**In plain language:** Below the Landau critical velocity, a moving perturbation cannot create excitations in the idealized uniform superfluid while conserving energy and momentum. Actual critical velocities may be smaller because of vortex formation, boundaries or other processes.

## 11. Strongly correlated and topological matter

### 11.1. Hubbard model

**For one electronic orbital per lattice site:**

$$
\hat H=-t_h\sum_{\langle i,j\rangle,s}
(\hat c^\dagger_{i,s}\hat c_{j,s}
+\hat c^\dagger_{j,s}\hat c_{i,s})
+U_{\mathrm{Hub}}\sum_i\hat n_{i,\uparrow}\hat n_{i,\downarrow}
$$

**In plain language:** The Hubbard model captures the competition between electron hopping, which favors delocalization, and repulsion between electrons occupying the same site, which favors avoiding double occupation. It is a central model for strongly correlated electrons and can describe interaction-driven insulating and magnetic behavior.

### 11.2. Superexchange in the Hubbard model

**At half filling and for strong on-site repulsion $U_{\mathrm{Hub}}\gg|t_h|$, the low-energy spin coupling of the nearest-neighbor model is:**

$$
J_{\mathrm{AF}}\simeq\frac{4t_h^2}{U_{\mathrm{Hub}}}
$$

$$
\hat H_{\mathrm{spin}}\simeq
J_{\mathrm{AF}}\sum_{\langle i,j\rangle}
\hat{\mathbf s}_i\cdot\hat{\mathbf s}_j+\mathrm{constant}
$$

**In plain language:** Even when electrons are largely localized by strong repulsion, virtual hopping processes can favor antiparallel spin correlations. This mechanism is called antiferromagnetic superexchange. The positive coupling here uses the opposite Hamiltonian sign convention from the Heisenberg model in Section 7.

### 11.3. Landau Fermi-liquid energy functional

**For small occupation changes near the equilibrium Fermi surface:**

$$
\delta E=\sum_{\mathbf k,s}\epsilon^*_{\mathbf k,s}\delta n_{\mathbf k,s}
+\frac{1}{2\mathcal V}
\sum_{\mathbf k,s,\mathbf k',s'}
f^{\mathrm L}_{\mathbf k s,\mathbf k's'}
\delta n_{\mathbf k,s}\delta n_{\mathbf k',s'}
$$

**In plain language:** Many interacting fermion systems at low temperature can be described using long-lived quasiparticles. Changes in their energy depend on both their individual excitation energies and effective interactions with other quasiparticles. Not all interacting metals form Fermi liquids.

### 11.4. Landau levels

**For a two-dimensional nonrelativistic electron gas in a uniform perpendicular magnetic field, neglecting spin splitting:**

$$
\omega_c=\frac{e|B|}{m^*}
$$

$$
E_j=\hbar\omega_c\left(j+\frac12\right),
\qquad j=0,1,2,\ldots
$$

**In plain language:** A magnetic field quantizes the orbital motion of electrons into discrete energy levels. The spacing between Landau levels increases with magnetic field strength.

### 11.5. Integer quantum Hall effect

**In a two-dimensional electronic system on an integer Hall plateau:**

$$
|\sigma_{xy}|=\nu_H\frac{e^2}{h},
\qquad \nu_H\in\mathbb N
$$

$$
\sigma_{xx}\simeq 0
$$

**In plain language:** At sufficiently low temperature and suitable magnetic fields or band topology, the transverse electrical conductance per square takes quantized values while longitudinal dissipation is strongly suppressed. The sign of the Hall response depends on the charge and orientation conventions.

### 11.6. Berry connection and Berry curvature

**For a normalized nondegenerate Bloch band, where $|u_{n\mathbf k}\rangle$ is the periodic part of the Bloch state:**

$$
\boldsymbol{\mathcal A}_n(\mathbf k)
=i\langle u_{n\mathbf k}|\nabla_{\mathbf k}u_{n\mathbf k}\rangle
$$

$$
\boldsymbol\Omega_n(\mathbf k)
=\nabla_{\mathbf k}\times\boldsymbol{\mathcal A}_n(\mathbf k)
$$

**In plain language:** As a Bloch state changes across momentum space, its quantum phase has a geometric structure. Berry curvature measures this local geometry, is invariant under smooth phase changes of the state, and can affect electron motion and material transport.

### 11.7. Chern number of a two-dimensional band

**For an isolated band separated by energy gaps throughout the Brillouin zone:**

$$
C_n=\frac{1}{2\pi}\int_{\mathrm{BZ}}
\Omega_{n,z}(\mathbf k)\,d^2k
\in\mathbb Z
$$

**For a two-dimensional noninteracting insulator with fully occupied bands at zero temperature:**

$$
|\sigma_{xy}|=\frac{e^2}{h}
\left|\sum_{n\in\mathrm{occ}}C_n\right|
$$

**In plain language:** The Chern number is an integer characterizing the global topology of an electronic band. Its value cannot change under smooth deformations that preserve the relevant energy gap. For filled bands in a two-dimensional Chern insulator, the total Chern number determines the quantized Hall response.

## 12. Liquids and soft condensed matter

### 12.1. Radial distribution function

**For a homogeneous isotropic liquid with particle number density $n$:**

$$
dN(r)=4\pi r^2n\,g(r)\,dr
$$

**In plain language:** The radial distribution function measures how the probability of finding another particle at a given distance from a reference particle differs from that in an uncorrelated uniform distribution. It reveals short-range order even when long-range crystalline order is absent.

### 12.2. Static structure factor

**For a homogeneous fluid, away from the coherent forward-scattering contribution:**

$$
S(\mathbf q)=1+n\int
[g(\mathbf r)-1]e^{-i\mathbf q\cdot\mathbf r}\,d^3r
$$

**In plain language:** The static structure factor is the Fourier-space description of spatial density correlations. Scattering experiments can measure it and reveal the characteristic distances over which particle positions are correlated.

### 12.3. Compressibility sum rule

**For a homogeneous classical equilibrium fluid in the thermodynamic limit:**

$$
\lim_{q\to0}S(q)=nk_BT\kappa_T
$$

**In plain language:** Long-wavelength density fluctuations are related to the isothermal compressibility of a fluid. More compressible fluids can exhibit larger density fluctuations.

### 12.4. Mass conservation in a fluid

$$
\frac{\partial\rho_m}{\partial t}
+\nabla\cdot(\rho_m\mathbf v)=0
$$

**In plain language:** Mass cannot disappear locally in an ordinary fluid. A change in the mass stored in a region is determined by mass flowing across its boundary.

### 12.5. Navier–Stokes equation

**For an incompressible Newtonian fluid with constant density and viscosity:**

$$
\rho_m\left(\frac{\partial\mathbf v}{\partial t}
+(\mathbf v\cdot\nabla)\mathbf v\right)
=-\nabla P+\eta_{\mathrm{visc}}\nabla^2\mathbf v+\mathbf f
$$

$$
\nabla\cdot\mathbf v=0
$$

**In plain language:** Fluid motion results from the balance of inertia, pressure forces, viscous resistance and external force per unit volume. In an incompressible fluid, the flow preserves local volume.

### 12.6. Newtonian law of viscosity

**For simple shear flow:**

$$
\tau_{xy}=\eta_{\mathrm{visc}}\frac{dv_x}{dy}
$$

**In plain language:** Layers of a Newtonian fluid sliding at different velocities exert a shear stress on one another. The viscosity measures resistance to this relative motion.

### 12.7. Stokes–Einstein relation

**For a spherical Brownian particle of hydrodynamic radius $R_h$ in a dilute suspension in a Newtonian fluid, with no-slip boundary conditions:**

$$
D=\frac{k_BT}{6\pi\eta_{\mathrm{visc}}R_h}
$$

**In plain language:** Thermal motion causes small suspended particles to diffuse. Diffusion is faster at higher temperatures and slower for larger particles or in more viscous liquids.

### 12.8. Mean squared displacement under diffusion

**For normal isotropic diffusion in $d$ spatial dimensions:**

$$
\left\langle|\mathbf r(t)-\mathbf r(0)|^2\right\rangle=2dDt
$$

**In plain language:** The average squared distance traveled by a freely diffusing particle grows linearly with time. This provides a way to measure a diffusion coefficient from particle trajectories in the diffusive regime.

### 12.9. Young–Laplace equation

**For a curved static interface with uniform surface tension, using the convention in which both principal radii are positive for a spherical droplet:**

$$
P_{\mathrm{inside}}-P_{\mathrm{outside}}
=\gamma_s\left(\frac1{R_1}+\frac1{R_2}\right)
$$

**For a spherical droplet:**

$$
\Delta P=\frac{2\gamma_s}{R}
$$

**In plain language:** Surface tension produces a pressure difference across a curved interface. Smaller spherical droplets have a larger internal pressure relative to their surroundings.

### 12.10. Ideal polymer chain

**For a long freely jointed chain with $N_{\mathrm{seg}}$ independent segments of length $b$:**

$$
\langle R_{\mathrm{ee}}^2\rangle=N_{\mathrm{seg}}b^2
$$

$$
R_g^2\simeq\frac{N_{\mathrm{seg}}b^2}{6}
$$

**In plain language:** A flexible ideal polymer behaves approximately like a random walk. Its typical end-to-end distance and radius of gyration grow with the square root of the number of segments, rather than in proportion to its total contour length. Real polymers can deviate because of excluded volume, stiffness and interactions.

### 12.11. Nematic liquid-crystal order parameter

**For a uniaxial nematic phase:**

$$
S_{\mathrm{nem}}=
\frac12\left\langle3\cos^2\theta-1\right\rangle
$$

**In plain language:** A nematic liquid crystal can have molecular orientational order without crystalline positional order. The order parameter is zero for an isotropic distribution and approaches one when the molecular axes align perfectly with the preferred direction.

## 13. Disorder, localization and glassy matter

### 13.1. Anderson model

**For a noninteracting disordered lattice with one orbital per site:**

$$
\hat H=-t_h\sum_{\langle i,j\rangle}
(\hat c_i^\dagger\hat c_j+\hat c_j^\dagger\hat c_i)
+\sum_i\epsilon_i\hat c_i^\dagger\hat c_i
$$

**In plain language:** Random variations in the local energy of lattice sites cause electron waves to scatter. Quantum interference between different scattering paths can localize electronic states, preventing ordinary diffusion even without electron–electron interactions.

### 13.2. Exponential localization

**For an exponentially localized state with center $\mathbf r_0$:**

$$
|\psi(\mathbf r)|\sim
\exp\left(-\frac{|\mathbf r-\mathbf r_0|}{\xi_{\mathrm{loc}}}\right)
$$

**In plain language:** A localized quantum state is concentrated in a limited region of a material and its amplitude decreases exponentially with distance from that region. The localization length describes how far the state extends.

### 13.3. Inverse participation ratio

**For a normalized single-particle state on a lattice with $N_{\mathrm{site}}$ sites:**

$$
\mathrm{IPR}=\sum_i|\psi_i|^4,
\qquad \sum_i|\psi_i|^2=1
$$

**In plain language:** The inverse participation ratio measures how concentrated a quantum state is across the lattice. It is of order $1/N_{\mathrm{site}}$ for a uniformly extended state and can remain finite for a localized state as the system grows.

### 13.4. Arrhenius law for thermally activated processes

**For a process with an approximately constant activation energy:**

$$
\Gamma(T)=\Gamma_0e^{-E_a/(k_BT)}
$$

**In plain language:** A thermally activated microscopic process, such as hopping of an impurity or reorientation of a local structure, becomes slower as temperature decreases because thermal fluctuations are less likely to overcome the energy barrier.

### 13.5. Vogel–Fulcher–Tammann equation

**An empirical description of relaxation in many supercooled liquids over a finite temperature range:**

$$
\tau_{\mathrm{rel}}=\tau_0
\exp\left(\frac{A_{\mathrm{VFT}}}{T-T_0}\right)
\qquad (T>T_0)
$$

**In plain language:** As certain liquids are cooled toward their glass-transition region, their structural rearrangements can slow more rapidly than predicted by a simple Arrhenius law. This empirical equation describes that slowdown; its extrapolated divergence is not evidence by itself of a genuine thermodynamic singularity.

## Glossary of frequently used symbols

Symbols can have different meanings in different branches of condensed matter physics. Meanings specific to a model are also defined alongside its equations.

| Symbol | Meaning |
| --- | --- |
| $\hbar=h/(2\pi)$ | Reduced Planck constant |
| $h$ | Planck constant |
| $k_B$ | Boltzmann constant |
| $e$ | Elementary positive charge |
| $m_e$ | Electron mass |
| $\varepsilon_0,\mu_0$ | Vacuum permittivity and permeability |
| $\mathbf r,\mathbf R$ | Position; lattice or nuclear position, as specified |
| $\mathbf k,\mathbf q$ | Wave vectors |
| $\mathbf a_i,\mathbf b_i$ | Direct and reciprocal primitive lattice vectors |
| $\mathbf G$ | Reciprocal lattice vector |
| $\hat H$ | Hamiltonian operator |
| $\Psi,\psi,\phi$ | Wave function or order parameter, as specified |
| $E,\epsilon$ | Energy or single-particle energy |
| $\mu$ | Chemical potential in statistical and electronic equations; magnetic moment magnitude in the Ising model |
| $T,T_c$ | Absolute temperature and critical temperature |
| $Z$ | Partition function; nuclear atomic number when indexed as $Z_I$ |
| $F,\mathcal F$ | Helmholtz free energy or free-energy functional |
| $N,n,\mathcal V$ | Particle number, number density and volume (unless specified otherwise) |
| $n_e,n,p$ | Electron density, semiconductor electron density and hole density, as specified |
| $D(E)$ | Density of electronic states |
| $k_F,E_F$ | Fermi wave vector and Fermi energy |
| $\omega$ | Angular frequency |
| $\Theta_D$ | Debye temperature |
| $\hat b,\hat b^\dagger$ | Bosonic annihilation and creation operators |
| $\hat c,\hat c^\dagger$ | Fermionic annihilation and creation operators |
| $\hat n_{i,s}$ | Fermion occupation-number operator |
| $t_h$ | Electronic hopping energy |
| $m^*$ | Effective charge-carrier mass |
| $\mathbf E,\mathbf B$ | Electric field and magnetic flux density |
| $\mathbf P,\mathbf D$ | Electric polarization and displacement field |
| $\mathbf H,\mathbf M$ | Magnetic excitation field and magnetization |
| $\sigma_{\mathrm{dc}},\rho_{\mathrm{el}}$ | Electrical conductivity and resistivity |
| $\tau,\ell$ | Relaxation time and mean free path |
| $\mu_{\mathrm{mob}}$ | Carrier mobility |
| $D$ | Particle diffusion coefficient |
| $\mathbf J,\mathbf j_N,\mathbf j_Q$ | Charge, particle and heat flux densities |
| $\kappa_{\mathrm{th}}$ | Thermal conductivity |
| $E_g,E_c,E_v$ | Band gap, conduction-band minimum and valence-band maximum |
| $\chi_e,\chi_m$ | Electric and magnetic susceptibility |
| $\mu_B$ | Bohr magneton |
| $J_{\mathrm{ex}},J_{\mathrm{AF}}$ | Exchange and antiferromagnetic superexchange coupling energies |
| $\phi$ | Scalar order parameter in Landau theory |
| $\xi$ | Correlation or coherence length; electronic energy relative to chemical potential in the BCS equations |
| $\Delta$ | Superconducting energy gap |
| $\lambda_L$ | London penetration depth |
| $\Phi_0$ | Superconducting flux quantum |
| $U_{\mathrm{Hub}}$ | On-site Hubbard repulsion |
| $\boldsymbol\Omega_n$ | Berry curvature of band $n$ |
| $C_n$ | Chern number of band $n$ |
| $\rho_m$ | Mass density |
| $\epsilon_{ij},\sigma_{ij}$ | Strain and stress tensors |
| $K,G_s,C_{ijkl}$ | Bulk modulus, shear modulus and elastic stiffness tensor |
| $\kappa_T$ | Isothermal compressibility |
| $\eta_{\mathrm{visc}}$ | Dynamic viscosity |
| $\gamma_s$ | Surface tension |
| $g(r)$ | Radial distribution function |
| $S(\mathbf q)$ | Static structure factor |
| $S_{\mathrm{nem}}$ | Nematic orientational order parameter |
| $\xi_{\mathrm{loc}}$ | Localization length |
| $E_a$ | Activation energy |
| $\tau_{\mathrm{rel}}$ | Structural relaxation time |

**Key takeaway:** Condensed matter physics connects the microscopic quantum laws of particles to macroscopic material properties. Crystal symmetry, particle statistics, interactions and collective ordering determine which effective model is appropriate. The equations above provide a reference framework rather than an exhaustive catalog of the field.
