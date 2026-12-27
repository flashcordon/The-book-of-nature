# Quantum Physics — Main Equations

A reference to the principal equations of quantum mechanics, quantum information and introductory quantum field theory. Each entry gives the equation, its domain of validity when relevant, and its physical meaning in plain English.

Unless stated otherwise, SI units are used, with $h$ the Planck constant, $\hbar=h/(2\pi)$, $c$ the speed of light, $k_B$ the Boltzmann constant and $i$ the imaginary unit. Hats denote operators, a dagger denotes the adjoint, and an overline or superscript $\ast$ denotes complex conjugation. States are assumed normalized unless specified.

## 1. Quantum states and fundamental postulates

### 1.1. Quantum of energy — Planck–Einstein relation

$$
E=h\nu=\hbar\omega
$$

**In plain language:** The energy of a photon is proportional to the frequency of its electromagnetic wave. Higher-frequency photons carry more energy.

### 1.2. De Broglie wavelength

$$
\lambda=\frac{h}{p}
$$

$$
\mathbf{p}=\hbar\mathbf{k}
$$

**In plain language:** A particle with momentum has an associated wavelength. Greater momentum corresponds to a shorter wavelength.

### 1.3. Quantum state in Hilbert space

$$
|\psi\rangle\in\mathcal{H}
$$

$$
\langle\psi|\psi\rangle=1
$$

**In plain language:** A pure quantum state is represented by a normalized vector in a complex Hilbert space. Vectors that differ only by a global phase represent the same physical state.

### 1.4. Superposition principle

For a complete orthonormal discrete basis:

$$
|\psi\rangle=\sum_n c_n|n\rangle
$$

$$
c_n=\langle n|\psi\rangle
$$

$$
\sum_n|c_n|^2=1
$$

**In plain language:** A quantum system can be described as a weighted combination of basis states. The coefficients are complex probability amplitudes.

### 1.5. Wave function

$$
\psi(\mathbf{r},t)=\langle\mathbf{r}|\psi(t)\rangle
$$

$$
\int_{\mathbb{R}^3}|\psi(\mathbf{r},t)|^2\,d^3r=1
$$

**In plain language:** The wave function expresses the state in the position representation. Its squared magnitude integrates to one for a normalized single-particle state.

### 1.6. Born rule — position

$$
P(\mathbf{r}\in\Omega)=\int_{\Omega}|\psi(\mathbf{r},t)|^2\,d^3r
$$

**In plain language:** The probability of detecting the particle inside a spatial region is the integral of the squared magnitude of its wave function over that region.

### 1.7. Observable and eigenvalue equation

$$
\hat{A}|a_n\rangle=a_n|a_n\rangle
$$

$$
\hat{A}^{\dagger}=\hat{A}
$$

**In plain language:** An observable is represented by a self-adjoint operator. Its possible sharp measurement values belong to its spectrum; discrete eigenstates have definite values of the observable.

### 1.8. Spectral decomposition

For a discrete spectrum, with projectors onto the eigenspaces:

$$
\hat{A}=\sum_n a_n\hat{P}_n
$$

$$
\hat{P}_n\hat{P}_m=\delta_{nm}\hat{P}_n
$$

$$
\sum_n\hat{P}_n=\hat{I}
$$

**In plain language:** An observable can be built from its possible measurement values and operators that select the corresponding subspaces.

### 1.9. Born rule — discrete observables

$$
P(a_n)=\langle\psi|\hat{P}_n|\psi\rangle
$$

For a nondegenerate eigenvalue:

$$
P(a_n)=|\langle a_n|\psi\rangle|^2
$$

**In plain language:** The probability of a measurement outcome is the squared length of the component of the state belonging to that outcome.

### 1.10. Projective measurement update — Lüders rule

For an ideal projective measurement with a nonzero outcome probability:

$$
|\psi_n\rangle=\frac{\hat{P}_n|\psi\rangle}{\sqrt{\langle\psi|\hat{P}_n|\psi\rangle}}
$$

**In plain language:** After selecting a particular outcome, the state is projected onto its corresponding eigenspace and normalized. This is the state-update rule for ideal projective measurements.

### 1.11. Expectation value

$$
\langle A\rangle=\langle\psi|\hat{A}|\psi\rangle
$$

$$
\langle A\rangle=\sum_n a_nP(a_n)
$$

**In plain language:** The expectation value is the average result obtained over many identical preparations and measurements of an observable.

### 1.12. Variance and standard deviation

$$
(\Delta A)^2=\langle\hat{A}^2\rangle-\langle\hat{A}\rangle^2
$$

**In plain language:** The variance measures how much the outcomes of repeated measurements fluctuate around their average.

### 1.13. Completeness and orthogonality

$$
\langle n|m\rangle=\delta_{nm}
$$

$$
\sum_n|n\rangle\langle n|=\hat{I}
$$

**In plain language:** An orthonormal complete basis consists of mutually orthogonal normalized states that can be used to reconstruct any state in the Hilbert space.

### 1.14. Quantum interference

For two coherent probability amplitudes leading to the same outcome:

$$
|A_1+A_2|^2=|A_1|^2+|A_2|^2+2\mathrm{Re}(A_1^{\ast}A_2)
$$

**In plain language:** Quantum alternatives that remain coherent interfere. Their combined probability can be enhanced or reduced depending on their relative phase.

## 2. Operators, representations and uncertainty

### 2.1. Position operator

$$
\hat{\mathbf{r}}\psi(\mathbf{r})=\mathbf{r}\psi(\mathbf{r})
$$

**In plain language:** In the position representation, the position operator multiplies the wave function by the position coordinate.

### 2.2. Momentum operator

$$
\hat{\mathbf{p}}=-i\hbar\nabla
$$

**In plain language:** In the position representation, momentum is associated with spatial changes in the phase and amplitude of the wave function.

### 2.3. Kinetic energy operator

$$
\hat{T}=\frac{\hat{\mathbf{p}}^2}{2m}=-\frac{\hbar^2}{2m}\nabla^2
$$

**In plain language:** The quantum kinetic energy of a nonrelativistic particle is represented by a second-order spatial differential operator.

### 2.4. Commutator and anticommutator

$$
[\hat{A},\hat{B}]=\hat{A}\hat{B}-\hat{B}\hat{A}
$$

$$
\{\hat{A},\hat{B}\}=\hat{A}\hat{B}+\hat{B}\hat{A}
$$

**In plain language:** The commutator measures how the order of two operations changes their combined effect. The anticommutator instead adds the two possible orderings.

### 2.5. Canonical commutation relations

$$
[\hat{x}_j,\hat{p}_k]=i\hbar\delta_{jk}
$$

$$
[\hat{x}_j,\hat{x}_k]=[\hat{p}_j,\hat{p}_k]=0
$$

**In plain language:** Position and its corresponding momentum do not commute. Different Cartesian position components commute, as do the canonical momentum components.

### 2.6. Robertson uncertainty relation

$$
\Delta A\Delta B\geq\frac{1}{2}|\langle[\hat{A},\hat{B}]\rangle|
$$

**In plain language:** Certain pairs of observables cannot both have arbitrarily small statistical uncertainties in the same quantum state.

### 2.7. Heisenberg position–momentum uncertainty principle

$$
\Delta x\Delta p_x\geq\frac{\hbar}{2}
$$

**In plain language:** A state sharply localized in position must have a sufficiently broad momentum distribution, and vice versa.

### 2.8. Schrödinger–Robertson uncertainty relation

With $\delta\hat{A}=\hat{A}-\langle A\rangle\hat{I}$, and similarly for $B$:

$$
(\Delta A)^2(\Delta B)^2\geq\frac{1}{4}|\langle[\hat{A},\hat{B}]\rangle|^2+\frac{1}{4}|\langle\{\delta\hat{A},\delta\hat{B}\}\rangle|^2
$$

**In plain language:** Quantum uncertainty depends both on the noncommutativity of observables and on their statistical correlations.

### 2.9. Position–momentum Fourier transform

Using three-dimensional momentum normalization:

$$
\widetilde{\psi}(\mathbf{p})=\frac{1}{(2\pi\hbar)^{3/2}}\int e^{-i\mathbf{p}\cdot\mathbf{r}/\hbar}\psi(\mathbf{r})\,d^3r
$$

$$
\psi(\mathbf{r})=\frac{1}{(2\pi\hbar)^{3/2}}\int e^{i\mathbf{p}\cdot\mathbf{r}/\hbar}\widetilde{\psi}(\mathbf{p})\,d^3p
$$

**In plain language:** Position-space and momentum-space wave functions describe the same state through Fourier transforms. The squared magnitude of the momentum-space wave function gives its momentum probability density.

### 2.10. Translation operator

$$
\hat{T}(\mathbf{a})=e^{-i\mathbf{a}\cdot\hat{\mathbf{p}}/\hbar}
$$

$$
\hat{T}(\mathbf{a})\psi(\mathbf{r})=\psi(\mathbf{r}-\mathbf{a})
$$

**In plain language:** Momentum generates spatial translations. Applying this operator shifts a wave packet by a displacement.

### 2.11. Unitary transformations

$$
\hat{U}^{\dagger}\hat{U}=\hat{U}\hat{U}^{\dagger}=\hat{I}
$$

$$
|\psi'\rangle=\hat{U}|\psi\rangle
$$

**In plain language:** Unitary transformations preserve inner products and total probability. They describe reversible changes of quantum states.

## 3. Quantum dynamics

### 3.1. Nonrelativistic Hamiltonian

For a spinless particle in a scalar potential:

$$
\hat{H}=\frac{\hat{\mathbf{p}}^2}{2m}+V(\hat{\mathbf{r}},t)
$$

**In plain language:** The Hamiltonian is the operator representing the total energy of the system, here the sum of kinetic and potential energy.

### 3.2. Time-dependent Schrödinger equation

$$
i\hbar\frac{d}{dt}|\psi(t)\rangle=\hat{H}(t)|\psi(t)\rangle
$$

In the position representation for the Hamiltonian above:

$$
i\hbar\frac{\partial\psi}{\partial t}=-\frac{\hbar^2}{2m}\nabla^2\psi+V\psi
$$

**In plain language:** The Schrödinger equation determines how the quantum state evolves in time under the action of its Hamiltonian.

### 3.3. Time-independent Schrödinger equation

For a time-independent Hamiltonian:

$$
\hat{H}|n\rangle=E_n|n\rangle
$$

$$
-\frac{\hbar^2}{2m}\nabla^2\psi_n+V\psi_n=E_n\psi_n
$$

**In plain language:** Solving the energy eigenvalue equation determines the allowed energy eigenstates and energies, including continua when present.

### 3.4. Stationary states and time evolution

$$
|\psi_n(t)\rangle=e^{-iE_nt/\hbar}|n\rangle
$$

$$
|\psi(t)\rangle=\sum_n c_ne^{-iE_nt/\hbar}|n\rangle
$$

**In plain language:** An energy eigenstate acquires only a global phase. A superposition of different energies develops relative phases that can change observable probabilities.

### 3.5. Time-evolution operator

For a time-independent Hamiltonian:

$$
\hat{U}(t,t_0)=e^{-i\hat{H}(t-t_0)/\hbar}
$$

$$
|\psi(t)\rangle=\hat{U}(t,t_0)|\psi(t_0)\rangle
$$

For a general time-dependent Hamiltonian:

$$
\hat{U}(t,t_0)=\mathcal{T}\exp(-\frac{i}{\hbar}\int_{t_0}^{t}\hat{H}(t')\,dt')
$$

Here $\mathcal{T}$ orders later-time operators to the left.

**In plain language:** The evolution operator advances a state from one time to another. Time ordering accounts for Hamiltonians at different times that may not commute.

### 3.6. Probability density and current

For a spinless particle with a real scalar potential and no vector potential:

$$
\rho(\mathbf{r},t)=|\psi(\mathbf{r},t)|^2
$$

$$
\mathbf{j}=\frac{\hbar}{m}\mathrm{Im}(\psi^{\ast}\nabla\psi)
$$

**In plain language:** Probability density describes where detection is likely, while the current describes how probability flows through space.

### 3.7. Probability continuity equation

$$
\frac{\partial\rho}{\partial t}+\nabla\cdot\mathbf{j}=0
$$

**In plain language:** Probability cannot disappear or appear locally without a corresponding flow. Total probability is conserved for an isolated system with appropriate boundary conditions.

### 3.8. Heisenberg picture

$$
\hat{A}_H(t)=\hat{U}^{\dagger}(t,t_0)\hat{A}_S(t)\hat{U}(t,t_0)
$$

$$
\frac{d\hat{A}_H}{dt}=\frac{i}{\hbar}[\hat{H}_H,\hat{A}_H]+(\frac{\partial\hat{A}}{\partial t})_H
$$

**In plain language:** Quantum evolution can equivalently be described by keeping states fixed and evolving observables instead.

### 3.9. Ehrenfest theorem

$$
\frac{d\langle A\rangle}{dt}=\frac{i}{\hbar}\langle[\hat{H},\hat{A}]\rangle+\left\langle\frac{\partial\hat{A}}{\partial t}\right\rangle
$$

For a particle in a scalar potential:

$$
\frac{d\langle\mathbf{r}\rangle}{dt}=\frac{\langle\mathbf{p}\rangle}{m}
$$

$$
\frac{d\langle\mathbf{p}\rangle}{dt}=-\langle\nabla V\rangle
$$

**In plain language:** Quantum averages obey equations resembling classical mechanics. They reduce to classical trajectories when the force is effectively uniform across a sufficiently localized wave packet.

### 3.10. Conserved observables

For an observable without explicit time dependence:

$$
[\hat{H},\hat{A}]=0\quad\Rightarrow\quad\frac{d\langle A\rangle}{dt}=0
$$

**In plain language:** If an observable commutes with the Hamiltonian, its expectation value remains constant under the system's evolution.

### 3.11. Quantum propagator

$$
K(\mathbf{r},t;\mathbf{r}_0,t_0)=\langle\mathbf{r}|\hat{U}(t,t_0)|\mathbf{r}_0\rangle
$$

$$
\psi(\mathbf{r},t)=\int K(\mathbf{r},t;\mathbf{r}_0,t_0)\psi(\mathbf{r}_0,t_0)\,d^3r_0
$$

**In plain language:** The propagator gives a transition amplitude between positions at two times. Integrating it against the initial wave function produces the evolved wave function.

### 3.12. Feynman path integral

For a nonrelativistic particle, schematically:

$$
K=\int_{\mathbf{r}(t_0)=\mathbf{r}_0}^{\mathbf{r}(t)=\mathbf{r}}\mathcal{D}\mathbf{r}\,e^{iS[\mathbf{r}]/\hbar}
$$

$$
S[\mathbf{r}]=\int_{t_0}^{t}(\frac{m}{2}\dot{\mathbf{r}}^2-V(\mathbf{r},t'))\,dt'
$$

**In plain language:** The transition amplitude is obtained by summing complex contributions over all paths connecting the endpoints. Each path contributes a phase determined by its classical action. The functional measure is defined by a suitable limiting prescription.

### 3.13. Energy–time quantum speed limit

For unitary evolution under a time-independent Hamiltonian with finite, nonzero energy uncertainty:

$$
t_{\perp}\geq\frac{\pi\hbar}{2\Delta E}
$$

**In plain language:** A state needs a minimum amount of time to evolve into a state orthogonal to its initial state. Greater energy uncertainty can allow faster evolution. Time is not generally an operator conjugate to energy.

## 4. Exactly solvable systems and tunneling

### 4.1. Free particle

$$
\psi(\mathbf{r},t)=A e^{i(\mathbf{k}\cdot\mathbf{r}-\omega t)}
$$

$$
E=\hbar\omega=\frac{\hbar^2k^2}{2m}
$$

**In plain language:** A free nonrelativistic particle of definite momentum is represented by a plane wave with energy determined by its wave number. Plane waves are generalized states, not localized normalized wave packets.

### 4.2. Phase and group velocities

$$
v_{\mathrm{phase}}=\frac{\omega}{k}
$$

$$
v_{\mathrm{group}}=\frac{d\omega}{dk}=\frac{\hbar k}{m}
$$

**In plain language:** Phase velocity describes the motion of a wave crest. Group velocity describes the motion of a narrow free-particle wave packet and equals its classical velocity.

### 4.3. Spreading of a Gaussian wave packet

For a free one-dimensional particle with initial minimum-uncertainty Gaussian width $\sigma_0$ and zero initial position–momentum covariance:

$$
\sigma_x(t)=\sigma_0\sqrt{1+(\frac{\hbar t}{2m\sigma_0^2})^2}
$$

**In plain language:** A localized free-particle wave packet spreads over time because its different momentum components travel at different speeds.

### 4.4. Infinite square well

For a particle confined to $0\leq x\leq L$:

$$
\psi_n(x)=\sqrt{\frac{2}{L}}\sin(\frac{n\pi x}{L})
$$

$$
E_n=\frac{n^2\pi^2\hbar^2}{2mL^2}
$$

$$
n=1,2,3,\ldots
$$

**In plain language:** A particle trapped between impenetrable walls can occupy only standing-wave states with discrete energies. Its ground-state energy is nonzero.

### 4.5. Quantum harmonic oscillator

$$
\hat{H}=\frac{\hat{p}^2}{2m}+\frac{1}{2}m\omega^2\hat{x}^2
$$

$$
E_n=\hbar\omega(n+\frac{1}{2})
$$

$$
n=0,1,2,\ldots
$$

**In plain language:** A particle in a quadratic potential has equally spaced energy levels and a nonzero minimum energy known as zero-point energy.

### 4.6. Harmonic oscillator ladder operators

$$
\hat{a}=\sqrt{\frac{m\omega}{2\hbar}}\hat{x}+\frac{i\hat{p}}{\sqrt{2m\hbar\omega}}
$$

$$
\hat{a}^{\dagger}=\sqrt{\frac{m\omega}{2\hbar}}\hat{x}-\frac{i\hat{p}}{\sqrt{2m\hbar\omega}}
$$

$$
[\hat{a},\hat{a}^{\dagger}]=1
$$

$$
\hat{H}=\hbar\omega(\hat{a}^{\dagger}\hat{a}+1/2)
$$

**In plain language:** The annihilation and creation operators lower and raise oscillator excitation by one quantum. Their commutation relation gives the characteristic energy spectrum.

### 4.7. Action of ladder operators

$$
\hat{a}|n\rangle=\sqrt{n}|n-1\rangle
$$

$$
\hat{a}^{\dagger}|n\rangle=\sqrt{n+1}|n+1\rangle
$$

$$
\hat{a}|0\rangle=0
$$

**In plain language:** Removing one excitation from an oscillator changes its quantum number from $n$ to $n-1$. Adding one raises it to $n+1$. The vacuum cannot be lowered further.

### 4.8. Harmonic oscillator ground-state wave function

$$
\psi_0(x)=(\frac{m\omega}{\pi\hbar})^{1/4}e^{-m\omega x^2/(2\hbar)}
$$

$$
\Delta x=\sqrt{\frac{\hbar}{2m\omega}}
$$

$$
\Delta p=\sqrt{\frac{m\hbar\omega}{2}}
$$

**In plain language:** The lowest oscillator state is a Gaussian wave packet with the minimum possible position–momentum uncertainty product.

### 4.9. Harmonic oscillator excited states

With $u=\sqrt{m\omega/\hbar}\,x$ and Hermite polynomials $H_n$:

$$
\psi_n(x)=\frac{(m\omega/(\pi\hbar))^{1/4}}{\sqrt{2^n n!}}H_n(u)e^{-u^2/2}
$$

**In plain language:** Higher oscillator states are Gaussian envelopes multiplied by polynomials that introduce increasing numbers of nodes.

### 4.10. Coherent states

$$
\hat{a}|\alpha\rangle=\alpha|\alpha\rangle
$$

$$
|\alpha\rangle=e^{-|\alpha|^2/2}\sum_{n=0}^{\infty}\frac{\alpha^n}{\sqrt{n!}}|n\rangle
$$

$$
P(n)=e^{-|\alpha|^2}\frac{|\alpha|^{2n}}{n!}
$$

**In plain language:** Coherent states are oscillator states with Poisson-distributed excitation numbers and minimum uncertainty. Their mean position and momentum evolve like a classical harmonic oscillator.

### 4.11. Bound state of an attractive delta potential

For $V(x)=-g\delta(x)$ with $g>0$:

$$
E=-\frac{mg^2}{2\hbar^2}
$$

$$
\psi(x)=\sqrt{\kappa}\,e^{-\kappa|x|}
$$

$$
\kappa=\frac{mg}{\hbar^2}
$$

**In plain language:** Even an infinitely narrow attractive potential of finite integrated strength supports one localized bound state in one dimension.

### 4.12. Evanescent wave in a forbidden region

For a constant potential $V_0$ and $E\lt V_0$:

$$
\psi(x)=Ae^{\kappa x}+Be^{-\kappa x}
$$

$$
\kappa=\frac{\sqrt{2m(V_0-E)}}{\hbar}
$$

**In plain language:** A particle's wave function can penetrate a region where its energy is below the potential energy. The decay length is set by the energy deficit and particle mass.

### 4.13. Reflection and transmission

For stationary scattering between identical asymptotic media:

$$
R=|r|^2
$$

$$
T=|t|^2
$$

$$
R+T=1
$$

For unequal asymptotic wave numbers at the same mass:

$$
T=\frac{k_{\mathrm{out}}}{k_{\mathrm{in}}}|t|^2
$$

**In plain language:** A particle incident on a potential may be reflected or transmitted. Their probabilities sum to one for a lossless potential, with transmission weighted by the ratio of probability fluxes.

### 4.14. Transmission through a rectangular barrier

For a barrier of height $V_0$, width $a$, and incident energy $0\lt E\lt V_0$:

$$
T=[1+\frac{V_0^2\sinh^2(\kappa a)}{4E(V_0-E)}]^{-1}
$$

$$
\kappa=\frac{\sqrt{2m(V_0-E)}}{\hbar}
$$

**In plain language:** Quantum tunneling allows transmission through a finite barrier even when the particle lacks the classical energy to cross it. Increasing the barrier's width or height generally suppresses transmission.

## 5. Angular momentum, spin and symmetry

### 5.1. Orbital angular momentum

$$
\hat{\mathbf{L}}=\hat{\mathbf{r}}\times\hat{\mathbf{p}}=-i\hbar\mathbf{r}\times\nabla
$$

**In plain language:** Orbital angular momentum describes the rotational properties of a particle's spatial state.

### 5.2. Angular momentum algebra

$$
[\hat{J}_i,\hat{J}_j]=i\hbar\sum_k\varepsilon_{ijk}\hat{J}_k
$$

$$
[\hat{\mathbf{J}}^2,\hat{J}_i]=0
$$

**In plain language:** Different Cartesian components of angular momentum generally cannot be simultaneously sharp, but the total squared angular momentum is compatible with any one component.

### 5.3. Angular momentum eigenvalues

$$
\hat{\mathbf{J}}^2|j,m\rangle=\hbar^2j(j+1)|j,m\rangle
$$

$$
\hat{J}_z|j,m\rangle=\hbar m|j,m\rangle
$$

$$
m=-j,-j+1,\ldots,j
$$

**In plain language:** Angular momentum is quantized. The total magnitude is determined by $j$, and its projection along a chosen axis takes discrete values.

### 5.4. Angular momentum ladder operators

$$
\hat{J}_{\pm}=\hat{J}_x\pm i\hat{J}_y
$$

$$
\hat{J}_{\pm}|j,m\rangle=\hbar\sqrt{j(j+1)-m(m\pm1)}|j,m\pm1\rangle
$$

**In plain language:** These operators raise or lower the magnetic quantum number by one without changing total angular momentum.

### 5.5. Spherical harmonics

$$
\hat{\mathbf{L}}^2Y_{\ell m}=\hbar^2\ell(\ell+1)Y_{\ell m}
$$

$$
\hat{L}_zY_{\ell m}=\hbar mY_{\ell m}
$$

$$
\ell=0,1,2,\ldots
$$

**In plain language:** Spherical harmonics are angular wave functions describing quantized orbital angular momentum, including the angular shapes of atomic orbitals.

### 5.6. Spin and Pauli operators

For a spin-one-half particle:

$$
\hat{S}_j=\frac{\hbar}{2}\sigma_j
$$

Using the basis states $|0\rangle$ and $|1\rangle$, the Pauli operators can be written without matrix row separators:

$$
\sigma_x=|0\rangle\langle1|+|1\rangle\langle0|
$$

$$
\sigma_y=-i|0\rangle\langle1|+i|1\rangle\langle0|
$$

$$
\sigma_z=|0\rangle\langle0|-|1\rangle\langle1|
$$

**In plain language:** Spin is intrinsic angular momentum. Pauli operators represent its three Cartesian components for a two-state spin-one-half system.

### 5.7. Pauli algebra

$$
\sigma_i\sigma_j=\delta_{ij}\hat{I}+i\sum_k\varepsilon_{ijk}\sigma_k
$$

$$
\sigma_j^2=\hat{I}
$$

**In plain language:** Pauli operators satisfy a simple noncommutative algebra that determines the behavior of spin measurements and rotations.

### 5.8. Spin-one-half measurement

For a normalized state and measurement along the unit vector $\mathbf{n}$:

$$
\hat{S}_{\mathbf{n}}=\frac{\hbar}{2}\mathbf{n}\cdot\boldsymbol{\sigma}
$$

$$
\hat{P}_{\pm}=\frac{1}{2}(\hat{I}\pm\mathbf{n}\cdot\boldsymbol{\sigma})
$$

$$
P_{\pm}=\langle\psi|\hat{P}_{\pm}|\psi\rangle
$$

**In plain language:** Measuring spin along an axis gives either positive or negative one-half of the reduced Planck constant. The probabilities depend on the state and measurement direction.

### 5.9. Rotations

$$
\hat{U}(\mathbf{n},\theta)=e^{-i\theta\mathbf{n}\cdot\hat{\mathbf{J}}/\hbar}
$$

For spin one-half:

$$
\hat{U}=\cos(\theta/2)\hat{I}-i\sin(\theta/2)\mathbf{n}\cdot\boldsymbol{\sigma}
$$

**In plain language:** Angular momentum generates rotations. A spin-one-half state changes sign after a full 360-degree rotation and returns to the original vector after 720 degrees; the sign alone is a global phase.

### 5.10. Addition of angular momenta

$$
\hat{\mathbf{J}}=\hat{\mathbf{J}}_1+\hat{\mathbf{J}}_2
$$

$$
j=|j_1-j_2|,|j_1-j_2|+1,\ldots,j_1+j_2
$$

$$
m=m_1+m_2
$$

**In plain language:** Coupling two angular momenta produces a restricted set of possible total angular momenta, not simply arbitrary sums of their magnitudes.

### 5.11. Clebsch–Gordan coefficients

$$
|j,m\rangle=\sum_{m_1,m_2}C^{jm}_{j_1m_1,j_2m_2}|j_1,m_1\rangle\otimes|j_2,m_2\rangle
$$

**In plain language:** Clebsch–Gordan coefficients specify how states of two separate angular momenta combine into states with definite total angular momentum.

### 5.12. Two-spin singlet state

$$
|0,0\rangle=\frac{|0\rangle|1\rangle-|1\rangle|0\rangle}{\sqrt{2}}
$$

$$
\hat{\mathbf{J}}^2|0,0\rangle=0
$$

**In plain language:** Two spin-one-half particles can form an entangled state with zero total angular momentum and perfectly anticorrelated spin measurements along the same axis.

### 5.13. Parity symmetry

$$
\hat{P}\psi(\mathbf{r})=\psi(-\mathbf{r})
$$

$$
\hat{P}^2=\hat{I}
$$

$$
\hat{P}Y_{\ell m}=(-1)^{\ell}Y_{\ell m}
$$

**In plain language:** Parity reverses spatial coordinates. States with definite parity are either unchanged or change sign under this inversion.

### 5.14. Magnetic moment and spin Hamiltonian

For a spin angular momentum with gyromagnetic ratio $\gamma$ in an external magnetic field:

$$
\boldsymbol{\mu}=\gamma\hat{\mathbf{S}}
$$

$$
\hat{H}=-\boldsymbol{\mu}\cdot\mathbf{B}
$$

**In plain language:** A particle's spin magnetic moment interacts with a magnetic field, splitting its energy levels depending on spin orientation.

### 5.15. Larmor precession

For a uniform static magnetic field:

$$
\frac{d\langle\mathbf{S}\rangle}{dt}=\gamma\langle\mathbf{S}\rangle\times\mathbf{B}
$$

$$
\omega_L=|\gamma|B
$$

**In plain language:** The average spin precesses around the magnetic field at a frequency proportional to the field strength.

## 6. Atomic quantum mechanics and electromagnetic interactions

### 6.1. Central-potential Schrödinger equation

With $\psi_{n\ell m}(\mathbf{r})=u_{n\ell}(r)Y_{\ell m}(\theta,\phi)/r$ and reduced mass $\mu$ where appropriate:

$$
-\frac{\hbar^2}{2\mu}\frac{d^2u}{dr^2}+[V(r)+\frac{\hbar^2\ell(\ell+1)}{2\mu r^2}]u=Eu
$$

**In plain language:** A spherically symmetric quantum problem separates into radial and angular motion. Angular momentum creates an additional effective repulsive term in the radial equation.

### 6.2. Hydrogen-like atom Hamiltonian

For a nucleus of charge $Ze$ and a single electron, neglecting relativistic effects:

$$
\hat{H}=-\frac{\hbar^2}{2\mu}\nabla^2-\frac{Ze^2}{4\pi\varepsilon_0r}
$$

$$
\mu=\frac{m_eM}{m_e+M}
$$

**In plain language:** A hydrogen-like atom is described by the electron–nucleus relative kinetic energy and their electrostatic attraction. The reduced mass accounts for motion of both particles.

### 6.3. Hydrogen-like energy levels

$$
E_n=-\frac{\mu Z^2e^4}{2(4\pi\varepsilon_0)^2\hbar^2n^2}
$$

$$
n=1,2,3,\ldots
$$

**In plain language:** The bound energies of a one-electron Coulomb atom are negative and proportional to minus the inverse square of the principal quantum number.

### 6.4. Bohr radius and hydrogenic ground state

$$
a_0=\frac{4\pi\varepsilon_0\hbar^2}{m_ee^2}
$$

$$
a=\frac{m_e}{\mu Z}a_0
$$

$$
\psi_{100}(r)=\frac{1}{\sqrt{\pi a^3}}e^{-r/a}
$$

**In plain language:** The Bohr radius establishes the characteristic atomic length scale. The hydrogenic ground-state wave function decreases exponentially with distance from the nucleus.

### 6.5. Atomic quantum numbers

For a one-electron atom with spin one-half:

$$
n=1,2,3,\ldots
$$

$$
\ell=0,1,\ldots,n-1
$$

$$
m=-\ell,-\ell+1,\ldots,\ell
$$

$$
m_s=\pm\frac{1}{2}
$$

**In plain language:** Atomic states are classified by their principal energy index, orbital angular momentum, its projection and the electron spin projection.

### 6.6. Spectral transitions

For emission from energy level $E_i$ to a lower level $E_f$:

$$
h\nu=E_i-E_f
$$

For hydrogen-like bound levels:

$$
\frac{1}{\lambda}=R_MZ^2(\frac{1}{n_f^2}-\frac{1}{n_i^2})
$$

$$
R_M=\frac{\mu}{m_e}R_{\infty}
$$

**In plain language:** An emitted photon's energy equals the difference between the initial and final atomic energies. This creates characteristic atomic spectral lines.

### 6.7. Minimal coupling to electromagnetism

For a nonrelativistic spinless particle of charge $q$:

$$
\hat{H}=\frac{1}{2m}(\hat{\mathbf{p}}-q\mathbf{A})^2+q\phi+V
$$

**In plain language:** A charged quantum particle responds to electromagnetic scalar and vector potentials. Its mechanical momentum differs from its canonical momentum by the vector-potential term.

### 6.8. Electromagnetic gauge transformation

$$
\mathbf{A}'=\mathbf{A}+\nabla\chi
$$

$$
\phi'=\phi-\frac{\partial\chi}{\partial t}
$$

$$
\psi'=e^{iq\chi/\hbar}\psi
$$

**In plain language:** Different electromagnetic potentials can describe the same electric and magnetic fields. The wave function changes by a compensating local phase, leaving physical predictions invariant.

### 6.9. Probability current with electromagnetic coupling

$$
\mathbf{j}=\frac{1}{m}\mathrm{Re}[\psi^{\ast}(-i\hbar\nabla-q\mathbf{A})\psi]
$$

**In plain language:** In an electromagnetic field, probability flow is determined by mechanical momentum and is invariant under gauge transformations.

### 6.10. Pauli Hamiltonian

For a spin-one-half particle with gyromagnetic factor two, neglecting higher-order relativistic effects:

$$
\hat{H}=\frac{(\hat{\mathbf{p}}-q\mathbf{A})^2}{2m}+q\phi-\frac{q\hbar}{2m}\boldsymbol{\sigma}\cdot\mathbf{B}
$$

**In plain language:** The Pauli Hamiltonian extends the nonrelativistic Schrödinger Hamiltonian by including the interaction of spin with the magnetic field.

### 6.11. Zeeman effect

In the weak-field regime where total electronic angular momentum remains a good quantum number:

$$
\Delta E=\mu_Bg_Jm_JB
$$

$$
\mu_B=\frac{e\hbar}{2m_e}
$$

For $\mathbf{J}=\mathbf{L}+\mathbf{S}$ and $J\ne0$, neglecting the anomalous electron magnetic moment:

$$
g_J=1+\frac{J(J+1)+S(S+1)-L(L+1)}{2J(J+1)}
$$

**In plain language:** A weak magnetic field splits atomic energy levels according to angular momentum and its orientation. The Landé factor determines the magnetic response.

### 6.12. Spin–orbit coupling

In a central electrostatic potential, to leading relativistic order for an electron:

$$
\hat{H}_{\mathrm{SO}}=\frac{1}{2m_e^2c^2r}\frac{dV}{dr}\hat{\mathbf{L}}\cdot\hat{\mathbf{S}}
$$

**In plain language:** Relativistic effects couple an electron's orbital motion to its intrinsic spin, contributing to the fine splitting of atomic energy levels.

### 6.13. Hydrogen-like fine structure

For a point nucleus of infinite mass, through order $(Z\alpha)^4$, excluding radiative corrections:

$$
E_{nj}\simeq-\frac{m_ec^2(Z\alpha)^2}{2n^2}-\frac{m_ec^2(Z\alpha)^4}{2n^3}(\frac{1}{j+1/2}-\frac{3}{4n})
$$

$$
\alpha=\frac{e^2}{4\pi\varepsilon_0\hbar c}
$$

**In plain language:** Relativistic corrections break some of the degeneracy of the nonrelativistic hydrogen spectrum. The fine-structure constant governs the strength of the electromagnetic interaction.

### 6.14. Electric-dipole interaction

In the long-wavelength approximation:

$$
\hat{H}_{\mathrm{int}}=-\hat{\mathbf{d}}\cdot\mathbf{E}(t)
$$

$$
\hat{\mathbf{d}}=q\hat{\mathbf{r}}
$$

**In plain language:** An external electric field couples to a particle's electric dipole moment and can drive transitions between quantum states.

### 6.15. Electric-dipole selection rules

For orbital states of a single electron in a central potential:

$$
\Delta\ell=\pm1
$$

$$
\Delta m=0,\pm1
$$

**In plain language:** Electric-dipole transitions can occur only between orbital states satisfying specific angular momentum and parity requirements. Polarization determines which magnetic transitions can be driven.

### 6.16. Spontaneous emission rate

In vacuum, for a nondegenerate electric-dipole transition in the weak-coupling approximation:

$$
\Gamma_{i\to f}=\frac{\omega_{if}^3|\mathbf{d}_{fi}|^2}{3\pi\varepsilon_0\hbar c^3}
$$

$$
\mathbf{d}_{fi}=\langle f|\hat{\mathbf{d}}|i\rangle
$$

**In plain language:** An excited state can emit a photon spontaneously. Its decay rate grows with the cube of the transition frequency and the squared dipole transition strength.

### 6.17. Aharonov–Bohm phase

For a closed path enclosing magnetic flux $\Phi_B$:

$$
\Delta\varphi=\frac{q}{\hbar}\oint\mathbf{A}\cdot d\mathbf{l}=\frac{q\Phi_B}{\hbar}
$$

**In plain language:** A charged particle can acquire a measurable relative phase from enclosed magnetic flux even when the magnetic field vanishes along its accessible paths.

## 7. Approximation methods and the semiclassical limit

### 7.1. Time-independent perturbation theory

For a small perturbation $\lambda\hat{V}$:

$$
\hat{H}=\hat{H}_0+\lambda\hat{V}
$$

$$
E_n=E_n^{(0)}+\lambda E_n^{(1)}+\lambda^2E_n^{(2)}+\cdots
$$

**In plain language:** When an exactly solvable system is modified by a weak interaction, its energies can be approximated as a series of progressively smaller corrections.

### 7.2. First-order energy correction

For a nondegenerate, isolated unperturbed level:

$$
E_n^{(1)}=\langle n^{(0)}|\hat{V}|n^{(0)}\rangle
$$

**In plain language:** The leading shift in an energy level is the average value of the perturbing interaction in the original state.

### 7.3. Second-order energy correction

$$
E_n^{(2)}=\sum_{m\ne n}\frac{|\langle m^{(0)}|\hat{V}|n^{(0)}\rangle|^2}{E_n^{(0)}-E_m^{(0)}}
$$

**In plain language:** The next energy correction comes from coupling to other unperturbed states. Nearby states can contribute strongly, unless their coupling vanishes.

### 7.4. First-order state correction

Using the convention $\langle n^{(0)}|n^{(1)}\rangle=0$:

$$
|n^{(1)}\rangle=\sum_{m\ne n}\frac{\langle m^{(0)}|\hat{V}|n^{(0)}\rangle}{E_n^{(0)}-E_m^{(0)}}|m^{(0)}\rangle
$$

**In plain language:** A weak interaction mixes other energy eigenstates into the original state in proportions set by the interaction strength and energy separation.

### 7.5. Degenerate perturbation theory

If $\hat{P}$ projects onto a degenerate unperturbed eigenspace:

$$
\hat{P}\hat{V}\hat{P}|\chi_a\rangle=v_a|\chi_a\rangle
$$

$$
E_a=E^{(0)}+\lambda v_a+O(\lambda^2)
$$

**In plain language:** When multiple unperturbed states have the same energy, the perturbation must first be diagonalized within that subspace to find their leading energy shifts.

### 7.6. Variational principle

For a nonzero trial state and a Hamiltonian bounded from below:

$$
E_{\mathrm{trial}}=\frac{\langle\phi|\hat{H}|\phi\rangle}{\langle\phi|\phi\rangle}\geq E_0
$$

**In plain language:** The energy expectation of any trial state is no lower than the ground-state energy. Minimizing trial energies provides an approximate ground state and an upper bound on its energy.

### 7.7. Rayleigh–Ritz method

For a trial state expanded in a finite basis:

$$
|\phi\rangle=\sum_j c_j|\phi_j\rangle
$$

$$
\sum_jH_{ij}c_j=E\sum_jS_{ij}c_j
$$

$$
H_{ij}=\langle\phi_i|\hat{H}|\phi_j\rangle
$$

$$
S_{ij}=\langle\phi_i|\phi_j\rangle
$$

**In plain language:** The variational problem becomes a generalized matrix eigenvalue problem in a chosen finite-dimensional subspace.

### 7.8. Time-dependent perturbation theory

For a weak perturbation $\hat{V}(t)$ acting on an initial unperturbed state $|i\rangle$, with $f\ne i$:

$$
c_f^{(1)}(t)=-\frac{i}{\hbar}\int_{t_0}^{t}e^{i\omega_{fi}t'}\langle f|\hat{V}(t')|i\rangle\,dt'
$$

$$
\omega_{fi}=\frac{E_f-E_i}{\hbar}
$$

$$
P_{i\to f}(t)\simeq|c_f^{(1)}(t)|^2
$$

**In plain language:** A weak time-varying interaction creates transition amplitudes between energy states. Their squared magnitudes give approximate transition probabilities.

### 7.9. Fermi's golden rule

For weak coupling to a continuum of final states:

$$
\Gamma_{i\to f}=\frac{2\pi}{\hbar}|V_{fi}|^2\rho_f(E_i)
$$

Equivalently, for a time-independent perturbation in the continuum limit:

$$
\Gamma_i=\frac{2\pi}{\hbar}\sum_f|\langle f|\hat{V}|i\rangle|^2\delta(E_f-E_i)
$$

**In plain language:** The transition rate depends on the squared coupling between states and the density of accessible final states satisfying energy conservation.

### 7.10. Rabi oscillations

For a coherently driven two-level system initially in its ground state, within the rotating-wave approximation:

$$
P_e(t)=\frac{\Omega^2}{\Omega^2+\Delta^2}\sin^2(\frac{t}{2}\sqrt{\Omega^2+\Delta^2})
$$

Here $\Omega$ is the resonant Rabi angular frequency and $\Delta$ is the drive detuning.

**In plain language:** A periodic electromagnetic drive can transfer population back and forth between two quantum states. Detuning reduces the maximum transfer probability.

### 7.11. Adiabatic theorem

For a smoothly varying Hamiltonian and an isolated instantaneous eigenstate, a local slowness criterion is:

$$
\frac{\hbar|\langle m(t)|\dot{\hat{H}}(t)|n(t)\rangle|}{|E_m(t)-E_n(t)|^2}\ll1
$$

$$
m\ne n
$$

**In plain language:** If a Hamiltonian changes sufficiently slowly while an energy gap remains open, a system initially in an eigenstate approximately follows that eigenstate. The displayed condition is a useful scale criterion, not a universal rigorous error bound.

### 7.12. Berry phase

For a nondegenerate eigenstate transported adiabatically around a closed parameter-space loop $C$:

$$
\gamma_n=i\oint_C\langle n(\mathbf{R})|\nabla_{\mathbf{R}}n(\mathbf{R})\rangle\cdot d\mathbf{R}
$$

$$
|\psi(t)\rangle\simeq e^{-i\int_0^t E_n(t')dt'/\hbar}e^{i\gamma_n(t)}|n(t)\rangle
$$

**In plain language:** A quantum state can acquire a geometric phase determined by the path followed by external parameters, in addition to its ordinary energy-dependent phase.

### 7.13. Landau–Zener transition

For the linear two-level crossing model with diagonal diabatic energies $\pm vt/2$ and constant off-diagonal coupling $\Delta/2$, swept from very early to very late times:

$$
P_{\mathrm{diabatic}}=\exp(-\frac{\pi\Delta^2}{2\hbar|v|})
$$

**In plain language:** A rapid sweep through an avoided energy-level crossing can make a system remain on its original diabatic branch. A slower sweep favors adiabatic following.

### 7.14. Born–Oppenheimer approximation

For electronic coordinates $\mathbf{r}$ and nuclear coordinates $\mathbf{R}$:

$$
\Psi(\mathbf{r},\mathbf{R})\simeq\psi_e(\mathbf{r};\mathbf{R})\chi(\mathbf{R})
$$

$$
\hat{H}_e(\mathbf{R})\psi_e=E_e(\mathbf{R})\psi_e
$$

$$
[-\sum_I\frac{\hbar^2}{2M_I}\nabla_I^2+E_e(\mathbf{R})]\chi=E\chi
$$

Here $E_e(\mathbf{R})$ includes the fixed-nuclei repulsion energy, and nonadiabatic and diagonal geometric corrections are neglected.

**In plain language:** Since nuclei are generally much heavier than electrons, electronic states can first be calculated for nearly fixed nuclear positions. The resulting energy surface governs the slower nuclear motion.

### 7.15. WKB approximation — allowed region

For a smooth one-dimensional potential where $E>V(x)$, away from turning points:

$$
p(x)=\sqrt{2m(E-V(x))}
$$

$$
\psi(x)\simeq\frac{C_+}{\sqrt{p(x)}}e^{i\int^x p(x')dx'/\hbar}+\frac{C_-}{\sqrt{p(x)}}e^{-i\int^x p(x')dx'/\hbar}
$$

**In plain language:** In the semiclassical regime, a wave function can be approximated locally by waves whose wavelength varies with the classical momentum.

### 7.16. WKB tunneling

For a smooth classically forbidden region between turning points $x_1$ and $x_2$, at leading exponential order for an opaque barrier:

$$
T\simeq\exp(-2\int_{x_1}^{x_2}\frac{\sqrt{2m(V(x)-E)}}{\hbar}\,dx)
$$

**In plain language:** Tunneling is exponentially suppressed by the accumulated imaginary classical momentum across the barrier.

### 7.17. Bohr–Sommerfeld quantization

For a smooth one-dimensional bound potential with two ordinary turning points:

$$
\oint p(x)\,dx=2\pi\hbar(n+\frac{1}{2})
$$

**In plain language:** Semiclassical bound-state energies are approximately selected by requiring the classical action around one complete orbit to take discrete values.

### 7.18. Hamilton–Jacobi equation and classical limit

Using the ansatz $\psi=Ae^{iS/\hbar}$, the leading semiclassical phase obeys:

$$
\frac{\partial S}{\partial t}+\frac{(\nabla S)^2}{2m}+V=0
$$

**In plain language:** When the wave-function amplitude varies slowly on the scale of its phase, the leading quantum phase follows the classical Hamilton–Jacobi equation.

## 8. Quantum scattering

### 8.1. Scattering asymptotic wave function

For elastic scattering from a short-range potential in three dimensions:

$$
\psi(\mathbf{r})\simeq e^{ikz}+f(\theta,\phi)\frac{e^{ikr}}{r}
$$

**In plain language:** Far from a target, the wave function consists of an incoming plane wave and an outgoing spherical scattered wave.

### 8.2. Differential and total cross sections

$$
\frac{d\sigma}{d\Omega}=|f(\theta,\phi)|^2
$$

$$
\sigma_{\mathrm{el}}=\int|f(\theta,\phi)|^2\,d\Omega
$$

**In plain language:** The differential cross section measures the effective scattering area into a particular solid angle. Integration gives the total elastic cross section.

### 8.3. Lippmann–Schwinger equation

$$
|\psi^{(+)}\rangle=|\mathbf{k}\rangle+\frac{1}{E-\hat{H}_0+i0}\hat{V}|\psi^{(+)}\rangle
$$

**In plain language:** The exact outgoing scattering state equals the incident free state plus a correction produced by the interaction and the outgoing boundary condition.

### 8.4. First Born approximation

For weak scattering by a short-range potential, with reduced mass $\mu$ and incoming/outgoing wave vectors $\mathbf{k}$ and $\mathbf{k}'$:

$$
f_{\mathrm{Born}}(\mathbf{k}',\mathbf{k})=-\frac{\mu}{2\pi\hbar^2}\int e^{-i(\mathbf{k}'-\mathbf{k})\cdot\mathbf{r}}V(\mathbf{r})\,d^3r
$$

**In plain language:** To first order in the interaction, the scattering amplitude is proportional to a Fourier component of the potential at the transferred wave vector.

### 8.5. Partial-wave expansion

For elastic scattering from a central short-range potential:

$$
f(\theta)=\frac{1}{k}\sum_{\ell=0}^{\infty}(2\ell+1)e^{i\delta_{\ell}}\sin\delta_{\ell}\,P_{\ell}(\cos\theta)
$$

**In plain language:** The scattering amplitude is decomposed into angular momentum channels. Each channel is characterized by a phase shift caused by the potential.

### 8.6. Partial-wave total elastic cross section

$$
\sigma_{\mathrm{el}}=\frac{4\pi}{k^2}\sum_{\ell=0}^{\infty}(2\ell+1)\sin^2\delta_{\ell}
$$

**In plain language:** The total elastic scattering probability is the sum of contributions from all angular momentum channels.

### 8.7. Optical theorem

For the conventional scattering amplitude of a short-range interaction:

$$
\sigma_{\mathrm{tot}}=\frac{4\pi}{k}\mathrm{Im}(f(0))
$$

**In plain language:** The total cross section, including all open final channels, is connected to the imaginary part of the forward elastic scattering amplitude.

### 8.8. Low-energy scattering length

For short-range interactions with dominant elastic s-wave scattering:

$$
k\cot\delta_0=-\frac{1}{a_s}+\frac{1}{2}r_ek^2+\cdots
$$

$$
f_0(k)=\frac{1}{k\cot\delta_0-ik}
$$

For distinguishable particles at sufficiently low energy:

$$
\sigma_{\mathrm{el}}\simeq4\pi a_s^2
$$

**In plain language:** At low energy, scattering is often characterized mainly by a single length scale, the scattering length, with corrections from the effective range.

### 8.9. Resonant scattering — Breit–Wigner form

Near an isolated elastic resonance in one partial wave, neglecting background scattering:

$$
\sigma_{\ell}(E)\simeq\frac{4\pi}{k^2}(2\ell+1)\frac{(\Gamma/2)^2}{(E-E_R)^2+(\Gamma/2)^2}
$$

$$
\tau\simeq\frac{\hbar}{\Gamma}
$$

**In plain language:** Scattering can become enhanced near a resonant intermediate state. A narrow energy width corresponds to a long-lived resonance.

## 9. Identical particles and many-body quantum mechanics

### 9.1. Composite Hilbert space

$$
\mathcal{H}_{AB}=\mathcal{H}_A\otimes\mathcal{H}_B
$$

$$
|\psi_{AB}\rangle=\sum_{i,j}c_{ij}|i\rangle_A\otimes|j\rangle_B
$$

**In plain language:** The state space of a composite quantum system is the tensor product of its subsystems. Its states may include correlations that cannot be described by separate states.

### 9.2. Exchange symmetry

For identical ordinary bosons or fermions, including all single-particle coordinates:

$$
\Psi(\ldots,x_i,\ldots,x_j,\ldots)=\pm\Psi(\ldots,x_j,\ldots,x_i,\ldots)
$$

**In plain language:** Exchanging identical bosons leaves the many-particle state unchanged, while exchanging identical fermions changes its sign. This is the ordinary exchange rule in three spatial dimensions.

### 9.3. Symmetrized and antisymmetrized states

For two distinct orthonormal one-particle states $a$ and $b$:

$$
|\psi_{\pm}\rangle=\frac{|a\rangle|b\rangle\pm|b\rangle|a\rangle}{\sqrt{2}}
$$

**In plain language:** Two identical particles must be described by a state with the correct exchange symmetry. The plus sign applies to bosons and the minus sign to fermions.

### 9.4. Slater determinant and Pauli exclusion

For $N$ fermions occupying orthonormal spin orbitals $\phi_j$:

$$
\Psi(x_1,\ldots,x_N)=\frac{1}{\sqrt{N!}}\det[\phi_j(x_i)]_{i,j=1}^{N}
$$

**In plain language:** A Slater determinant automatically makes the many-fermion state antisymmetric. If two occupied spin orbitals are identical, the determinant vanishes, expressing the Pauli exclusion principle.

### 9.5. Many-body Hamiltonian

For $N$ interacting nonrelativistic particles with pairwise interactions:

$$
\hat{H}=\sum_i[-\frac{\hbar^2}{2m_i}\nabla_i^2+V_i(\mathbf{r}_i)]+\sum_{i\lt j}U_{ij}(\mathbf{r}_i,\mathbf{r}_j)
$$

**In plain language:** The total Hamiltonian contains each particle's kinetic and external potential energy plus interactions between distinct particle pairs.

### 9.6. Fock states and number operators

$$
|n_1,n_2,\ldots\rangle
$$

$$
\hat{N}_j=\hat{a}_j^{\dagger}\hat{a}_j
$$

$$
\hat{N}_j|n_1,n_2,\ldots\rangle=n_j|n_1,n_2,\ldots\rangle
$$

**In plain language:** Fock space describes states in terms of how many particles or excitations occupy each mode, allowing particle number to vary.

### 9.7. Bosonic creation and annihilation algebra

$$
[\hat{a}_i,\hat{a}_j^{\dagger}]=\delta_{ij}
$$

$$
[\hat{a}_i,\hat{a}_j]=[\hat{a}_i^{\dagger},\hat{a}_j^{\dagger}]=0
$$

**In plain language:** Bosonic operators obey commutation relations and allow any nonnegative integer occupation number in a mode.

### 9.8. Fermionic creation and annihilation algebra

$$
\{\hat{c}_i,\hat{c}_j^{\dagger}\}=\delta_{ij}
$$

$$
\{\hat{c}_i,\hat{c}_j\}=\{\hat{c}_i^{\dagger},\hat{c}_j^{\dagger}\}=0
$$

$$
(\hat{c}_i^{\dagger})^2=0
$$

**In plain language:** Fermionic operators obey anticommutation relations. Creating two identical fermions in the same mode gives zero.

### 9.9. Second-quantized field operators

$$
\hat{\Psi}(\mathbf{r})=\sum_j\phi_j(\mathbf{r})\hat{a}_j
$$

$$
\hat{\Psi}^{\dagger}(\mathbf{r})=\sum_j\phi_j^{\ast}(\mathbf{r})\hat{a}_j^{\dagger}
$$

For bosons in a complete spatial basis:

$$
[\hat{\Psi}(\mathbf{r}),\hat{\Psi}^{\dagger}(\mathbf{r}')]=\delta^{(3)}(\mathbf{r}-\mathbf{r}')
$$

For fermions the commutator is replaced by the anticommutator.

**In plain language:** Field operators create or remove a particle at a position, expressed through a complete collection of one-particle modes.

### 9.10. Second-quantized Hamiltonian

For one-particle matrix elements $h_{ij}$ and unsymmetrized two-body interaction matrix elements $V_{ijkl}=\langle i,j|\hat{V}|k,l\rangle$:

$$
\hat{H}=\sum_{i,j}h_{ij}\hat{a}_i^{\dagger}\hat{a}_j+\frac{1}{2}\sum_{i,j,k,l}V_{ijkl}\hat{a}_i^{\dagger}\hat{a}_j^{\dagger}\hat{a}_l\hat{a}_k
$$

**In plain language:** The first term describes single-particle motion and transitions. The second describes pairs of particles interacting while preserving the appropriate exchange statistics.

### 9.11. Total particle number and density

$$
\hat{N}=\sum_j\hat{N}_j
$$

$$
\hat{n}(\mathbf{r})=\hat{\Psi}^{\dagger}(\mathbf{r})\hat{\Psi}(\mathbf{r})
$$

$$
\hat{N}=\int\hat{n}(\mathbf{r})\,d^3r
$$

**In plain language:** Particle number is the sum of all mode occupations. The local density operator measures how particles are distributed in space.

### 9.12. Hartree–Fock equations

For orthonormal occupied spin orbitals, with $\hat{h}$ the one-body Hamiltonian and $U$ a two-body interaction:

$$
(\hat{h}+\sum_j(\hat{J}_j-\hat{K}_j))\phi_i=\epsilon_i\phi_i
$$

$$
\hat{J}_j\phi_i(x)=\phi_i(x)\int|\phi_j(x')|^2U(x,x')\,dx'
$$

$$
\hat{K}_j\phi_i(x)=\phi_j(x)\int\phi_j^{\ast}(x')U(x,x')\phi_i(x')\,dx'
$$

**In plain language:** Hartree–Fock approximates a many-fermion state by a single determinant. Each particle experiences an average direct interaction and an exchange interaction arising from antisymmetry.

## 10. Density operators and quantum statistical mechanics

### 10.1. Density operator

For a statistical ensemble of pure states:

$$
\hat{\rho}=\sum_i p_i|\psi_i\rangle\langle\psi_i|
$$

$$
p_i\geq0,\qquad\sum_i p_i=1
$$

$$
\hat{\rho}^{\dagger}=\hat{\rho},\qquad\hat{\rho}\geq0,\qquad\mathrm{Tr}(\hat{\rho})=1
$$

**In plain language:** A density operator represents both pure states and statistical mixtures. It assigns probabilities to ensembles while retaining quantum coherences.

### 10.2. Pure states and purity

$$
\hat{\rho}_{\mathrm{pure}}=|\psi\rangle\langle\psi|
$$

$$
\hat{\rho}_{\mathrm{pure}}^2=\hat{\rho}_{\mathrm{pure}}
$$

$$
\mathcal{P}=\mathrm{Tr}(\hat{\rho}^2)
$$

For a finite Hilbert-space dimension $d$:

$$
\frac{1}{d}\leq\mathcal{P}\leq1
$$

**In plain language:** A pure state has purity one. Mixed states have lower purity, reaching the minimum for a maximally mixed state of a given finite dimension.

### 10.3. Born rule and expectation values for density operators

$$
P(a_n)=\mathrm{Tr}(\hat{\rho}\hat{P}_n)
$$

$$
\langle A\rangle=\mathrm{Tr}(\hat{\rho}\hat{A})
$$

**In plain language:** The trace combines statistical uncertainty and quantum measurement probabilities into a single expression.

### 10.4. Von Neumann equation

$$
i\hbar\frac{d\hat{\rho}}{dt}=[\hat{H},\hat{\rho}]
$$

$$
\hat{\rho}(t)=\hat{U}(t,t_0)\hat{\rho}(t_0)\hat{U}^{\dagger}(t,t_0)
$$

**In plain language:** The density operator of a closed quantum system evolves unitarily according to an equation equivalent to the Schrödinger equation.

### 10.5. Canonical ensemble and partition function

For thermal equilibrium at temperature $T$:

$$
\beta=\frac{1}{k_BT}
$$

$$
Z=\mathrm{Tr}(e^{-\beta\hat{H}})
$$

$$
\hat{\rho}=\frac{e^{-\beta\hat{H}}}{Z}
$$

**In plain language:** In thermal equilibrium, energy eigenstates receive Boltzmann weights. The partition function normalizes their probabilities.

### 10.6. Thermodynamic quantities

For a temperature-independent Hamiltonian in the canonical ensemble:

$$
F=-k_BT\ln Z
$$

$$
U=-\frac{\partial\ln Z}{\partial\beta}
$$

$$
S=k_B(\ln Z+\beta U)
$$

$$
C_V=k_B\beta^2(\langle\hat{H}^2\rangle-\langle\hat{H}\rangle^2)
$$

**In plain language:** The quantum partition function determines the free energy, mean internal energy, entropy and heat capacity. Heat capacity reflects equilibrium energy fluctuations.

### 10.7. Grand canonical ensemble

For a number-conserving Hamiltonian at chemical potential $\mu$:

$$
\mathcal{Z}=\mathrm{Tr}(e^{-\beta(\hat{H}-\mu\hat{N})})
$$

$$
\hat{\rho}=\frac{e^{-\beta(\hat{H}-\mu\hat{N})}}{\mathcal{Z}}
$$

$$
\langle N\rangle=\frac{1}{\beta}\frac{\partial\ln\mathcal{Z}}{\partial\mu}
$$

**In plain language:** When a system can exchange particles as well as energy with a reservoir, equilibrium weights depend on both energy and particle number.

### 10.8. Bose–Einstein distribution

For independent bosonic modes in equilibrium:

$$
\overline{n}_j=\frac{1}{e^{\beta(\epsilon_j-\mu)}-1}
$$

**In plain language:** Bosons can accumulate in the same quantum state. Their mean occupation strongly increases when the chemical potential approaches the mode energy from below.

### 10.9. Fermi–Dirac distribution

For independent fermionic modes in equilibrium:

$$
\overline{n}_j=\frac{1}{e^{\beta(\epsilon_j-\mu)}+1}
$$

**In plain language:** Fermion occupations lie between zero and one because each single-particle mode can contain at most one fermion.

### 10.10. Von Neumann entropy

$$
S(\hat{\rho})=-k_B\mathrm{Tr}(\hat{\rho}\ln\hat{\rho})
$$

**In plain language:** Quantum entropy measures the mixedness of a density operator. It vanishes for pure states and is positive for mixed states.

### 10.11. Quantum harmonic oscillator in thermal equilibrium

$$
Z=\frac{e^{-\beta\hbar\omega/2}}{1-e^{-\beta\hbar\omega}}
$$

$$
\langle n\rangle=\frac{1}{e^{\beta\hbar\omega}-1}
$$

$$
U=\hbar\omega(\langle n\rangle+1/2)
$$

**In plain language:** A thermal oscillator has an average excitation number given by Bose–Einstein statistics, plus the zero-point contribution to its energy.

## 11. Quantum information, entanglement and measurement

### 11.1. Qubit state

$$
|\psi\rangle=\alpha|0\rangle+\beta|1\rangle
$$

$$
|\alpha|^2+|\beta|^2=1
$$

**In plain language:** A qubit is a two-dimensional quantum system whose pure state is a coherent superposition of two basis states.

### 11.2. Bloch sphere representation

Up to a global phase:

$$
|\psi\rangle=\cos(\theta/2)|0\rangle+e^{i\phi}\sin(\theta/2)|1\rangle
$$

For a general pure or mixed qubit:

$$
\hat{\rho}=\frac{1}{2}(\hat{I}+\mathbf{r}\cdot\boldsymbol{\sigma})
$$

$$
|\mathbf{r}|\leq1
$$

**In plain language:** A qubit can be represented geometrically by a vector inside a sphere. Pure states lie on its surface, while mixed states lie inside.

### 11.3. Reduced density operator and partial trace

For a composite density operator $\hat{\rho}_{AB}$:

$$
\hat{\rho}_A=\mathrm{Tr}_B(\hat{\rho}_{AB})
$$

$$
\hat{\rho}_A=\sum_j(\hat{I}_A\otimes\langle j|)\hat{\rho}_{AB}(\hat{I}_A\otimes|j\rangle)
$$

**In plain language:** The partial trace removes the degrees of freedom of one subsystem, producing the density operator that describes all local measurements on the other subsystem.

### 11.4. Product and entangled pure states

A pure state is separable if it can be written as:

$$
|\psi_{AB}\rangle=|\psi_A\rangle\otimes|\psi_B\rangle
$$

A pure state that cannot be factorized this way is entangled.

**In plain language:** Entanglement means that the complete pure state cannot be expressed as independent quantum states for the individual subsystems.

### 11.5. Separable mixed states

$$
\hat{\rho}_{AB}=\sum_i p_i\hat{\rho}_A^{(i)}\otimes\hat{\rho}_B^{(i)}
$$

$$
p_i\geq0,\qquad\sum_i p_i=1
$$

**In plain language:** A mixed state is separable if it can be constructed as a probabilistic mixture of product states. Classical correlations alone do not constitute entanglement.

### 11.6. Schmidt decomposition

For a normalized pure bipartite state:

$$
|\psi_{AB}\rangle=\sum_k\sqrt{\lambda_k}|u_k\rangle_A\otimes|v_k\rangle_B
$$

$$
\lambda_k\geq0,\qquad\sum_k\lambda_k=1
$$

$$
\hat{\rho}_A=\sum_k\lambda_k|u_k\rangle\langle u_k|
$$

**In plain language:** Any pure bipartite state can be decomposed into paired orthonormal states. More than one nonzero Schmidt coefficient indicates entanglement.

### 11.7. Bell states

Using $|ab\rangle=|a\rangle\otimes|b\rangle$:

$$
|\Phi^{\pm}\rangle=\frac{|00\rangle\pm|11\rangle}{\sqrt{2}}
$$

$$
|\Psi^{\pm}\rangle=\frac{|01\rangle\pm|10\rangle}{\sqrt{2}}
$$

**In plain language:** The four Bell states are maximally entangled states of two qubits. Each individual qubit is maximally mixed, even though the joint state is pure.

### 11.8. Entanglement entropy

For a pure bipartite state, in bits:

$$
S_A=-\mathrm{Tr}(\hat{\rho}_A\log_2\hat{\rho}_A)=-\sum_k\lambda_k\log_2\lambda_k
$$

**In plain language:** Entanglement entropy measures the quantum correlations in a pure bipartite state. It is zero for a product state and equals one bit for a Bell state.

### 11.9. CHSH Bell inequality

For two parties measuring observables $A_0,A_1,B_0,B_1$ with outcomes $\pm1$:

$$
\mathcal{B}=E(A_0,B_0)+E(A_0,B_1)+E(A_1,B_0)-E(A_1,B_1)
$$

$$
|\mathcal{B}|\leq2
$$

The quantum Tsirelson bound is:

$$
|\mathcal{B}|\leq2\sqrt{2}
$$

**In plain language:** Local hidden-variable models satisfying the usual Bell assumptions cannot exceed the classical bound. Entangled quantum states can violate it, although they cannot exceed the quantum bound or use these correlations to signal faster than light.

### 11.10. Quantum mutual information

With entropies measured in bits:

$$
I(A:B)=S(\hat{\rho}_A)+S(\hat{\rho}_B)-S(\hat{\rho}_{AB})
$$

**In plain language:** Mutual information measures the total correlations, both classical and quantum, shared between two subsystems.

### 11.11. Quantum fidelity

Using the squared Uhlmann fidelity convention:

$$
F(\rho,\sigma)=[\mathrm{Tr}\sqrt{\sqrt{\rho}\,\sigma\sqrt{\rho}}]^2
$$

For pure states:

$$
F(\psi,\phi)=|\langle\psi|\phi\rangle|^2
$$

**In plain language:** Fidelity measures the similarity between two quantum states. It equals one for identical states and zero for states with orthogonal support.

### 11.12. Trace distance

For two density operators:

$$
D(\rho,\sigma)=\frac{1}{2}\mathrm{Tr}\sqrt{(\rho-\sigma)^{\dagger}(\rho-\sigma)}
$$

For equal prior probabilities, the optimal success probability for distinguishing them is:

$$
P_{\mathrm{success}}=\frac{1+D(\rho,\sigma)}{2}
$$

**In plain language:** Trace distance measures how distinguishable two quantum states are through the best possible measurement.

### 11.13. Generalized measurements — POVMs

$$
\hat{E}_a\geq0
$$

$$
\sum_a\hat{E}_a=\hat{I}
$$

$$
P(a)=\mathrm{Tr}(\hat{\rho}\hat{E}_a)
$$

**In plain language:** A positive operator-valued measure describes general measurement outcome probabilities, including measurements that are not simple orthogonal projections.

### 11.14. Quantum measurement operators

For a measurement described by an operator $\hat{M}_a$ for each outcome:

$$
\hat{E}_a=\hat{M}_a^{\dagger}\hat{M}_a
$$

$$
\sum_a\hat{M}_a^{\dagger}\hat{M}_a=\hat{I}
$$

$$
\hat{\rho}_a=\frac{\hat{M}_a\hat{\rho}\hat{M}_a^{\dagger}}{\mathrm{Tr}(\hat{M}_a\hat{\rho}\hat{M}_a^{\dagger})}
$$

**In plain language:** Measurement operators specify both outcome probabilities and the conditional change of the state. More general instruments can use several operators per outcome.

### 11.15. Single-qubit quantum gates

The Hadamard gate and phase gate are defined by:

$$
\hat{H}_{\mathrm{gate}}=\frac{|0\rangle\langle0|+|0\rangle\langle1|+|1\rangle\langle0|-|1\rangle\langle1|}{\sqrt{2}}
$$

$$
\hat{S}_{\mathrm{gate}}=|0\rangle\langle0|+i|1\rangle\langle1|
$$

**In plain language:** Quantum gates are unitary operations on qubits. The Hadamard gate changes between computational and equal-superposition bases, while the phase gate changes relative phase.

### 11.16. Controlled-NOT gate

For bits $a,b$ with $\oplus$ denoting addition modulo two:

$$
\hat{U}_{\mathrm{CNOT}}|a,b\rangle=|a,a\oplus b\rangle
$$

$$
\hat{U}_{\mathrm{CNOT}}\frac{|0,0\rangle+|1,0\rangle}{\sqrt{2}}=\frac{|0,0\rangle+|1,1\rangle}{\sqrt{2}}
$$

**In plain language:** A controlled-NOT flips a target qubit when its control qubit is in state one. It can turn a product superposition into an entangled state.

### 11.17. No-cloning theorem

A hypothetical universal unitary copying operation would require:

$$
\hat{U}|\psi\rangle|0\rangle=|\psi\rangle|\psi\rangle
$$

$$
\hat{U}|\phi\rangle|0\rangle=|\phi\rangle|\phi\rangle
$$

Unitarity would then imply:

$$
|\langle\psi|\phi\rangle|=|\langle\psi|\phi\rangle|^2
$$

**In plain language:** An arbitrary unknown quantum state cannot be perfectly copied by a single universal physical operation. The condition above fails for distinct nonorthogonal states.

### 11.18. Quantum teleportation

For an unknown qubit $|\psi\rangle$ and a shared Bell pair, the joint state can be expressed in the Bell basis:

$$
|\psi\rangle_1|\Phi^+\rangle_{23}=\frac{1}{2}[|\Phi^+\rangle_{12}|\psi\rangle_3+|\Phi^-\rangle_{12}\sigma_z|\psi\rangle_3+|\Psi^+\rangle_{12}\sigma_x|\psi\rangle_3+|\Psi^-\rangle_{12}\sigma_x\sigma_z|\psi\rangle_3]
$$

**In plain language:** A shared entangled pair, a joint measurement, and two classical bits allow an unknown qubit state to be transferred to another system. The original state is not copied, and classical communication is necessary.

## 12. Open quantum systems and decoherence

### 12.1. System–environment Hamiltonian

$$
\hat{H}_{SE}=\hat{H}_S\otimes\hat{I}_E+\hat{I}_S\otimes\hat{H}_E+\hat{H}_{\mathrm{int}}
$$

$$
\hat{\rho}_S(t)=\mathrm{Tr}_E[\hat{U}_{SE}(t)\hat{\rho}_{SE}(0)\hat{U}_{SE}^{\dagger}(t)]
$$

**In plain language:** A subsystem can exchange energy and information with its environment. Its local state is obtained by evolving the total system and discarding the environment's degrees of freedom.

### 12.2. Kraus representation of quantum channels

For a completely positive, trace-preserving map:

$$
\mathcal{E}(\hat{\rho})=\sum_a\hat{K}_a\hat{\rho}\hat{K}_a^{\dagger}
$$

$$
\sum_a\hat{K}_a^{\dagger}\hat{K}_a=\hat{I}
$$

**In plain language:** Quantum channels describe physical transformations including noise, interactions and unrecorded measurements, while preserving valid normalized density operators.

### 12.3. Lindblad master equation

For Markovian dynamics generated by a time-independent completely positive trace-preserving semigroup:

$$
\frac{d\hat{\rho}}{dt}=-\frac{i}{\hbar}[\hat{H},\hat{\rho}]+\sum_j\gamma_j(\hat{L}_j\hat{\rho}\hat{L}_j^{\dagger}-\frac{1}{2}\{\hat{L}_j^{\dagger}\hat{L}_j,\hat{\rho}\})
$$

$$
\gamma_j\geq0
$$

**In plain language:** The Lindblad equation combines coherent evolution with irreversible processes such as relaxation, dephasing and loss caused by the environment.

### 12.4. Environment-induced decoherence

For a system initially in a two-state superposition interacting with its environment:

$$
|\Psi_{SE}\rangle=\alpha|0\rangle|E_0\rangle+\beta|1\rangle|E_1\rangle
$$

$$
(\rho_S)_{01}=\alpha\beta^{\ast}\langle E_1|E_0\rangle
$$

**In plain language:** When an environment becomes correlated with distinguishable system states, their local quantum coherence is suppressed. Decoherence alone does not select a unique recorded outcome.

### 12.5. Pure dephasing

For a two-level system with a phase damping rate $\gamma_{\phi}$ and angular frequency convention $H=\hbar\omega\sigma_z/2$:

$$
\frac{d\rho}{dt}=-\frac{i}{\hbar}[H,\rho]+\frac{\gamma_{\phi}}{2}(\sigma_z\rho\sigma_z-\rho)
$$

$$
\rho_{01}(t)=\rho_{01}(0)e^{-(\gamma_{\phi}+i\omega)t}
$$

**In plain language:** Pure dephasing destroys relative phase coherence without changing the populations of the two energy levels.

### 12.6. Amplitude damping and relaxation

For a two-level system with ground state $|g\rangle$, excited state $|e\rangle$, zero-temperature relaxation rate $\Gamma$ and $\sigma_-=|g\rangle\langle e|$:

$$
\frac{d\rho}{dt}=\Gamma(\sigma_-\rho\sigma_+-\frac{1}{2}\{\sigma_+\sigma_-,\rho\})
$$

$$
\rho_{ee}(t)=\rho_{ee}(0)e^{-\Gamma t}
$$

**In plain language:** An excited system can lose energy to its environment, causing its excited-state population to decay exponentially.

### 12.7. Relaxation and coherence times

For a two-level system with Markovian energy relaxation and independent pure dephasing:

$$
\frac{1}{T_2}=\frac{1}{2T_1}+\frac{1}{T_{\phi}}
$$

**In plain language:** The coherence lifetime depends both on population relaxation and on additional processes that randomize the relative phase.

### 12.8. Detailed balance

For a weakly coupled system in a thermal reservoir, with transition rates between energy eigenstates:

$$
\frac{\Gamma_{m\to n}}{\Gamma_{n\to m}}=e^{-\beta(E_n-E_m)}
$$

**In plain language:** A thermal reservoir favors downward energy transitions over upward transitions by the appropriate Boltzmann factor, ensuring thermal equilibrium when detailed balance holds.

## 13. Relativistic quantum mechanics

### 13.1. Relativistic energy–momentum relation

$$
E^2=p^2c^2+m^2c^4
$$

**In plain language:** Special relativity relates a particle's total energy to its momentum and rest mass, providing the starting point for relativistic wave equations.

### 13.2. Klein–Gordon equation

For a free spin-zero field in SI units:

$$
(\frac{1}{c^2}\frac{\partial^2}{\partial t^2}-\nabla^2+\frac{m^2c^2}{\hbar^2})\phi=0
$$

**In plain language:** The Klein–Gordon equation describes free relativistic scalar fields. Its conserved charge density is not generally a positive single-particle probability density.

### 13.3. Dirac equation

For a free spin-one-half field, with metric signature $(+,-,-,-)$ and $x^0=ct$:

$$
(i\hbar c\gamma^{\mu}\partial_{\mu}-mc^2)\psi=0
$$

Equivalently:

$$
i\hbar\frac{\partial\psi}{\partial t}=(c\boldsymbol{\alpha}\cdot\hat{\mathbf{p}}+\beta_Dmc^2)\psi
$$

**In plain language:** The Dirac equation describes relativistic spin-one-half fields, incorporating spin and providing the framework for particle and antiparticle degrees of freedom.

### 13.4. Dirac matrix algebra

$$
\{\gamma^{\mu},\gamma^{\nu}\}=2\eta^{\mu\nu}\hat{I}
$$

$$
\eta^{\mu\nu}=\mathrm{diag}(1,-1,-1,-1)
$$

$$
\alpha^j=\gamma^0\gamma^j,\qquad\beta_D=\gamma^0
$$

**In plain language:** The gamma matrices obey a Clifford algebra that ensures solutions of the Dirac equation satisfy the relativistic energy–momentum relation.

### 13.5. Dirac adjoint and conserved current

$$
\overline{\psi}=\psi^{\dagger}\gamma^0
$$

$$
j^{\mu}=c\overline{\psi}\gamma^{\mu}\psi
$$

$$
\partial_{\mu}j^{\mu}=0
$$

$$
j^0=c\psi^{\dagger}\psi
$$

**In plain language:** The Dirac equation has a conserved four-current. For a single-particle spinor, its time component divided by the speed of light gives a nonnegative probability density.

### 13.6. Dirac Hamiltonian in an electromagnetic field

For a particle of charge $q$:

$$
\hat{H}_D=c\boldsymbol{\alpha}\cdot(\hat{\mathbf{p}}-q\mathbf{A})+\beta_Dmc^2+q\phi
$$

**In plain language:** The relativistic interaction of a charged spin-one-half field with electromagnetic potentials is obtained through minimal coupling.

### 13.7. Nonrelativistic energy expansion

When $p\ll mc$:

$$
E=mc^2+\frac{p^2}{2m}-\frac{p^4}{8m^3c^2}+\cdots
$$

**In plain language:** The relativistic energy includes rest energy, ordinary nonrelativistic kinetic energy and smaller relativistic corrections.

## 14. Introductory quantum field theory

This chapter uses natural units, $\hbar=c=1$, and the Minkowski metric $\eta^{\mu\nu}=\mathrm{diag}(1,-1,-1,-1)$. Repeated spacetime indices are summed. Quantized fields are operator-valued distributions; local products and integrals may require regularization and renormalization.

### 14.1. Field action and Euler–Lagrange equation

For a field $\phi$:

$$
S=\int d^4x\,\mathcal{L}(\phi,\partial_{\mu}\phi)
$$

$$
\frac{\partial\mathcal{L}}{\partial\phi}-\partial_{\mu}(\frac{\partial\mathcal{L}}{\partial(\partial_{\mu}\phi)})=0
$$

**In plain language:** The action of a field is constructed from its Lagrangian density. Requiring stationarity yields the classical field equation used as a starting point for quantization.

### 14.2. Free real scalar field

$$
\mathcal{L}=\frac{1}{2}\partial_{\mu}\phi\,\partial^{\mu}\phi-\frac{1}{2}m^2\phi^2
$$

$$
(\partial_{\mu}\partial^{\mu}+m^2)\phi=0
$$

**In plain language:** A free spin-zero field is governed by a quadratic Lagrangian. Its field equation is the Klein–Gordon equation.

### 14.3. Canonical field momentum and Hamiltonian

For the free real scalar field:

$$
\pi=\frac{\partial\mathcal{L}}{\partial(\partial_0\phi)}=\partial_0\phi
$$

$$
\mathcal{H}=\pi\partial_0\phi-\mathcal{L}=\frac{1}{2}\pi^2+\frac{1}{2}(\nabla\phi)^2+\frac{1}{2}m^2\phi^2
$$

$$
H=\int d^3x\,\mathcal{H}
$$

**In plain language:** A field has a conjugate momentum at every spatial point, and its total energy is the integral of a local Hamiltonian density.

### 14.4. Equal-time canonical quantization

$$
[\hat{\phi}(t,\mathbf{x}),\hat{\pi}(t,\mathbf{y})]=i\delta^{(3)}(\mathbf{x}-\mathbf{y})
$$

$$
[\hat{\phi}(t,\mathbf{x}),\hat{\phi}(t,\mathbf{y})]=[\hat{\pi}(t,\mathbf{x}),\hat{\pi}(t,\mathbf{y})]=0
$$

**In plain language:** Canonical quantization promotes classical field variables to operators obeying commutation relations analogous to those of position and momentum.

### 14.5. Scalar field mode expansion

Using the normalization $[a_{\mathbf{p}},a_{\mathbf{q}}^{\dagger}]=(2\pi)^3\delta^{(3)}(\mathbf{p}-\mathbf{q})$:

$$
\hat{\phi}(x)=\int\frac{d^3p}{(2\pi)^3\sqrt{2E_{\mathbf{p}}}}(a_{\mathbf{p}}e^{-ip\cdot x}+a_{\mathbf{p}}^{\dagger}e^{ip\cdot x})
$$

$$
E_{\mathbf{p}}=\sqrt{\mathbf{p}^2+m^2}
$$

**In plain language:** A free scalar quantum field is equivalent to a continuum of oscillator modes. Creating or annihilating one mode excitation corresponds to a particle being added or removed.

### 14.6. Free field energy and vacuum

In a finite spatial box with discrete momentum modes:

$$
\hat{H}=\sum_{\mathbf{p}}E_{\mathbf{p}}(a_{\mathbf{p}}^{\dagger}a_{\mathbf{p}}+1/2)
$$

$$
a_{\mathbf{p}}|0\rangle=0
$$

**In plain language:** Each field mode contributes the energy of its particle excitations plus zero-point energy. The free vacuum contains no excitations. The formal sum of zero-point contributions requires a suitable treatment of divergences.

### 14.7. Scalar field interaction

For quartic self-interaction:

$$
\mathcal{L}=\frac{1}{2}\partial_{\mu}\phi\,\partial^{\mu}\phi-\frac{1}{2}m^2\phi^2-\frac{\lambda}{4!}\phi^4
$$

$$
(\partial_{\mu}\partial^{\mu}+m^2)\phi+\frac{\lambda}{3!}\phi^3=0
$$

**In plain language:** The quartic interaction makes the field nonlinear and permits scattering between its quanta. The classical field equation becomes an operator relation after appropriate quantum-field renormalization.

### 14.8. Free Dirac field Lagrangian

$$
\mathcal{L}_{D}=\overline{\psi}(i\gamma^{\mu}\partial_{\mu}-m)\psi
$$

$$
(i\gamma^{\mu}\partial_{\mu}-m)\psi=0
$$

**In plain language:** This Lagrangian describes free relativistic spin-one-half fields, from which the Dirac equation follows.

### 14.9. Fermionic field quantization

$$
\{\hat{\psi}_{\alpha}(t,\mathbf{x}),\hat{\psi}_{\beta}^{\dagger}(t,\mathbf{y})\}=\delta_{\alpha\beta}\delta^{(3)}(\mathbf{x}-\mathbf{y})
$$

$$
\{\hat{\psi}_{\alpha}(t,\mathbf{x}),\hat{\psi}_{\beta}(t,\mathbf{y})\}=0
$$

**In plain language:** Fermionic fields obey anticommutation relations rather than bosonic commutation relations, leading to fermionic exchange statistics and exclusion.

### 14.10. Spin–statistics connection

In ordinary local relativistic quantum field theory in three spatial dimensions, under the assumptions of the spin–statistics theorem:

$$
s=0,1,2,\ldots\quad\Rightarrow\quad\mathrm{bosons}
$$

$$
s=\frac{1}{2},\frac{3}{2},\ldots\quad\Rightarrow\quad\mathrm{fermions}
$$

**In plain language:** Integer-spin particles obey Bose statistics and half-integer-spin particles obey Fermi statistics under the standard assumptions of relativistic quantum field theory.

### 14.11. Electromagnetic field tensor and free gauge field

$$
F_{\mu\nu}=\partial_{\mu}A_{\nu}-\partial_{\nu}A_{\mu}
$$

$$
\mathcal{L}_{\mathrm{EM}}=-\frac{1}{4}F_{\mu\nu}F^{\mu\nu}
$$

**In plain language:** The electromagnetic field is a gauge field. Quantizing its physical degrees of freedom yields photons.

### 14.12. Quantum electrodynamics — QED Lagrangian

With signed electric charge $q$, covariant derivative and field transformations defined consistently as:

$$
D_{\mu}=\partial_{\mu}+iqA_{\mu}
$$

$$
\mathcal{L}_{\mathrm{QED}}=\overline{\psi}(i\gamma^{\mu}D_{\mu}-m)\psi-\frac{1}{4}F_{\mu\nu}F^{\mu\nu}
$$

$$
\mathcal{L}_{\mathrm{int}}=-q\overline{\psi}\gamma^{\mu}\psi A_{\mu}
$$

**In plain language:** Quantum electrodynamics describes the interactions of charged spin-one-half fields with the electromagnetic field. The interaction couples the electric current of matter to the photon field.

### 14.13. Local gauge symmetry in QED

With the covariant derivative convention in the previous entry:

$$
A_{\mu}'=A_{\mu}+\partial_{\mu}\chi
$$

$$
\psi'=e^{-iq\chi}\psi
$$

$$
D_{\mu}'\psi'=e^{-iq\chi}D_{\mu}\psi
$$

**In plain language:** QED predictions are invariant under a local change of the matter-field phase accompanied by a compensating change of the vector potential.

### 14.14. Noether current

For an infinitesimal continuous internal symmetry of a Lagrangian, without a boundary-term variation:

$$
j^{\mu}=\frac{\partial\mathcal{L}}{\partial(\partial_{\mu}\phi)}\delta\phi
$$

$$
\partial_{\mu}j^{\mu}=0
$$

$$
Q=\int d^3x\,j^0
$$

**In plain language:** Continuous symmetries imply conserved currents and charges. Examples include the association of global phase symmetry with a conserved charge.

### 14.15. Scalar Feynman propagator

For a free real scalar quantum field:

$$
\Delta_F(x-y)=\langle0|\mathcal{T}\hat{\phi}(x)\hat{\phi}(y)|0\rangle
$$

$$
\Delta_F(x-y)=\int\frac{d^4p}{(2\pi)^4}\frac{i\,e^{-ip\cdot(x-y)}}{p^2-m^2+i\epsilon}
$$

The limit $\epsilon\to0^+$ specifies the Feynman boundary prescription.

**In plain language:** The propagator is a time-ordered vacuum correlation between two field points. In perturbative calculations, it represents the propagation associated with internal scalar lines.

### 14.16. Dirac propagator

$$
S_F(p)=\frac{i(\gamma^{\mu}p_{\mu}+m)}{p^2-m^2+i\epsilon}
$$

**In plain language:** The fermion propagator plays the corresponding role for spin-one-half fields and includes their spinor structure.

### 14.17. S-matrix and interaction picture

$$
S=\mathcal{T}\exp(-i\int_{-\infty}^{\infty}dt\,H_I(t))
$$

$$
S_{fi}=\langle f|S|i\rangle
$$

**In plain language:** The scattering matrix connects asymptotic incoming and outgoing states. Expanding its time-ordered exponential organizes interaction processes perturbatively.

### 14.18. Dyson series

For evolution between finite times in the interaction picture:

$$
U_I(t,t_0)=I-i\int_{t_0}^{t}dt_1\,H_I(t_1)+(-i)^2\int_{t_0}^{t}dt_1\int_{t_0}^{t_1}dt_2\,H_I(t_1)H_I(t_2)+\cdots
$$

**In plain language:** Interacting quantum evolution can be expanded as a sum of contributions with increasing numbers of ordered interaction events.

### 14.19. Generating functional

For a scalar field with an external source $J$, in a formal path-integral representation:

$$
Z[J]=\int\mathcal{D}\phi\,e^{iS[\phi]+i\int d^4x\,J(x)\phi(x)}
$$

$$
G_n(x_1,\ldots,x_n)=\frac{1}{i^nZ[0]}\frac{\delta^nZ[J]}{\delta J(x_1)\cdots\delta J(x_n)}|_{J=0}
$$

**In plain language:** Summing over field configurations gives a generating functional. Differentiating with respect to the external source produces time-ordered quantum field correlation functions.

### 14.20. Relativistic two-body scattering cross section

In the center-of-momentum frame, for a two-to-two process with distinguishable final particles:

$$
\frac{d\sigma}{d\Omega}=\frac{1}{64\pi^2s}\frac{|\mathbf{p}_f|}{|\mathbf{p}_i|}\overline{|\mathcal{M}|^2}
$$

Here $s=(p_1+p_2)^2$ is the squared center-of-momentum energy; the bar denotes appropriate initial-state spin averaging and final-state spin summation.

**In plain language:** A measurable scattering cross section is obtained from the squared relativistic transition amplitude multiplied by kinematic factors.

### 14.21. Microcausality

For local bosonic observables at spacelike separation:

$$
[\hat{O}(x),\hat{O}(y)]=0,\qquad(x-y)^2\lt0
$$

**In plain language:** Local observables at points that cannot causally influence one another commute. This prevents local quantum field operations from enabling faster-than-light signaling.

### 14.22. Renormalization group equation

For a renormalized coupling $g$ at energy scale $\mu$:

$$
\mu\frac{dg}{d\mu}=\beta(g)
$$

**In plain language:** Effective interaction strengths depend on the energy scale at which they are measured. The beta function governs how a coupling changes with that scale.

## 15. Quantized light and elementary quantum optics

This chapter returns to SI units.

### 15.1. Quantized electromagnetic field energy

For discrete physical modes:

$$
\hat{H}_{\mathrm{EM}}=\sum_j\hbar\omega_j(\hat{a}_j^{\dagger}\hat{a}_j+1/2)
$$

**In plain language:** Each electromagnetic mode is a quantum harmonic oscillator. Its excitation number counts photons, each carrying energy proportional to the mode frequency.

### 15.2. Photon number states

$$
\hat{n}|n\rangle=n|n\rangle
$$

$$
\hat{a}|n\rangle=\sqrt{n}|n-1\rangle,\qquad\hat{a}^{\dagger}|n\rangle=\sqrt{n+1}|n+1\rangle
$$

**In plain language:** A photon number state has a definite number of photons in a mode. Absorption and emission are associated with annihilation and creation operators.

### 15.3. Electric field operator — single traveling mode

For a mode of polarization $\mathbf{e}$ (chosen real), quantized in volume $V$:

$$
\hat{\mathbf{E}}(\mathbf{r},t)=i\sqrt{\frac{\hbar\omega}{2\varepsilon_0V}}\mathbf{e}[\hat{a}e^{i(\mathbf{k}\cdot\mathbf{r}-\omega t)}-\hat{a}^{\dagger}e^{-i(\mathbf{k}\cdot\mathbf{r}-\omega t)}]
$$

**In plain language:** The electric field becomes an operator whose positive- and negative-frequency parts annihilate and create photons.

### 15.4. Optical quadratures

Using dimensionless quadratures:

$$
\hat{X}=\frac{\hat{a}+\hat{a}^{\dagger}}{\sqrt{2}}
$$

$$
\hat{P}=\frac{\hat{a}-\hat{a}^{\dagger}}{i\sqrt{2}}
$$

$$
[\hat{X},\hat{P}]=i,\qquad\Delta X\Delta P\geq\frac{1}{2}
$$

**In plain language:** A light mode has two conjugate field quadratures, analogous to the position and momentum of a harmonic oscillator.

### 15.5. Squeezed vacuum states

For real squeezing parameter $r$:

$$
|\mathrm{sq}\rangle=\exp[\frac{r}{2}(\hat{a}^2-(\hat{a}^{\dagger})^2)]|0\rangle
$$

$$
(\Delta X)^2=\frac{1}{2}e^{-2r},\qquad(\Delta P)^2=\frac{1}{2}e^{2r}
$$

**In plain language:** Squeezing reduces fluctuations in one field quadrature below ordinary vacuum noise while increasing the conjugate fluctuations, preserving quantum uncertainty.

### 15.6. Photon correlation function

For a stationary single mode with nonzero mean occupation:

$$
g^{(2)}(0)=\frac{\langle\hat{a}^{\dagger}\hat{a}^{\dagger}\hat{a}\hat{a}\rangle}{\langle\hat{a}^{\dagger}\hat{a}\rangle^2}=\frac{\langle n(n-1)\rangle}{\langle n\rangle^2}
$$

Ideal coherent light gives $g^{(2)}(0)=1$, single-mode thermal light gives $g^{(2)}(0)=2$, and a single-photon state gives $g^{(2)}(0)=0$.

**In plain language:** The second-order correlation measures the probability of joint photon detections relative to uncorrelated detections. It distinguishes different photon statistics and reveals nonclassical light.

### 15.7. Jaynes–Cummings Hamiltonian

For a two-level system coupled to a single quantized mode, under the rotating-wave approximation:

$$
\hat{H}=\hbar\omega_c\hat{a}^{\dagger}\hat{a}+\frac{\hbar\omega_0}{2}\sigma_z+\hbar g(\hat{a}\sigma_++\hat{a}^{\dagger}\sigma_-)
$$

**In plain language:** A two-level atom and a quantized light mode can exchange single excitations coherently, producing atom–photon dressed states.

### 15.8. Vacuum Rabi splitting

Writing $\Delta=\omega_0-\omega_c$, the splitting between dressed energy levels in each excitation doublet is:

$$
E_{n,+}-E_{n,-}=\hbar\sqrt{\Delta^2+4g^2(n+1)}
$$

At resonance for the lowest excitation doublet:

$$
E_{0,+}-E_{0,-}=2\hbar g
$$

**In plain language:** Coupling an atom to a light mode splits the combined energy levels. Even a cavity initially containing no photons can exchange an excitation with an excited atom.

## References and further reading

- MIT OpenCourseWare, [Introductory Quantum Mechanics I](https://ocw.mit.edu/courses/5-73-introductory-quantum-mechanics-i-fall-2005/pages/lecture-notes/).
- MIT OpenCourseWare, [Quantum Physics II](https://ocw.mit.edu/courses/8-05-quantum-physics-ii-fall-2013/pages/lecture-notes/).
- MIT OpenCourseWare, [Quantum Physics III](https://ocw.mit.edu/courses/8-06-quantum-physics-iii-spring-2018/pages/lecture-notes/).
- John Preskill, Caltech, [Quantum Information — Chapter 3: Measurement and Evolution](https://www.preskill.caltech.edu/ph219/chap3_15.pdf).
- David Tong, University of Cambridge, [Lectures on Quantum Field Theory](https://www.damtp.cam.ac.uk/user/tong/qft.htm).

This reference includes foundational equations and selected major applications. It is not an exhaustive catalog of specialized quantum chemistry, condensed matter theory, particle physics, advanced quantum optics, quantum gravity or quantum information theory.
