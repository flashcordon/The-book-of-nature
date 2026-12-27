# Particle Physics — Main Equations

A reference to the principal equations of elementary particle physics, the Standard Model, particle reactions, and experimental observables. Each entry presents equations in Markdown/LaTeX together with their physical interpretation in plain English.

## Conventions

- Unless explicitly stated otherwise, natural units are used: $\hbar=c=1$.
- The metric convention is $g^{\mu\nu}=\mathrm{diag}(1,-1,-1,-1)$, with repeated spacetime indices summed.
- The electric charge of a particle is $q=eQ$, where $e$ is the positive elementary charge and $Q$ is its dimensionless charge. Weak hypercharge is normalized so that $Q=T_3+Y$.
- Gauge covariant derivatives use the convention $D_{\mu}=\partial_{\mu}+igA_{\mu}^aT^a$. Other sign conventions are equivalent when used consistently.
- A bar over a spinor denotes the Dirac adjoint; an asterisk denotes complex conjugation; a dagger denotes the adjoint. The bar over a squared reaction amplitude denotes the applicable initial-state average and final-state sum.
- The terms tree level and leading order identify lowest-order perturbative formulas. Higher-order, finite-mass and nonperturbative corrections may be necessary for precision applications.
- Neutrino oscillations are established experimentally; their mass origin and the additional beyond-Standard-Model scenarios in the final chapter are not established.

## Contents

1. Relativistic kinematics
2. Particle states and quantum field theory
3. Symmetries, quantum numbers and gauge theory
4. Standard Model structure
5. Quantum electrodynamics and electromagnetic reactions
6. Quantum chromodynamics and hadron structure
7. Electroweak symmetry breaking and the Higgs
8. Weak interactions
9. Quark flavor mixing and CP violation
10. Neutrino physics
11. Scattering, phase space and particle decays
12. Collider physics and particle detection
13. Effective theories and physics beyond the Standard Model

## 1. Relativistic kinematics

### 1.1. Natural units

$$
\hbar=c=1
$$

$$
[E]=[m]=[p]=[t]^{-1}=[L]^{-1}
$$

**In plain language:** In particle physics, energy, mass, momentum, inverse time and inverse length are commonly expressed in the same unit, usually electronvolts or their multiples. Factors of the speed of light and reduced Planck constant can be restored to convert to SI units.

### 1.2. Lorentz factor

$$
\beta=\frac{v}{c}
$$

$$
\gamma=\frac{1}{\sqrt{1-\beta^2}}
$$

**In plain language:** The Lorentz factor quantifies special-relativistic effects as a particle's speed approaches the speed of light. In natural units, the numerical value of the speed of light is one.

### 1.3. Four-momentum and mass shell

$$
p^{\mu}=(E,\mathbf{p})
$$

$$
p^{\mu}p_{\mu}=E^2-|\mathbf{p}|^2=m^2
$$

**In plain language:** Energy and three-momentum combine into a four-vector. Its invariant squared length is the particle's rest mass squared.

### 1.4. Relativistic energy and velocity

$$
E=\gamma m
$$

$$
\mathbf{p}=\gamma m\mathbf{v}
$$

$$
\mathbf{v}=\frac{\mathbf{p}}{E}
$$

**In plain language:** For a massive free particle, energy and momentum increase with its speed according to special relativity. A massless particle obeys the last relation and travels at the speed of light in vacuum.

### 1.5. Lorentz boost

For a boost of speed beta along the z direction:

$$
E'=\gamma(E-\beta p_z)
$$

$$
p_z'=\gamma(p_z-\beta E)
$$

$$
p_x'=p_x,\qquad p_y'=p_y
$$

**In plain language:** A Lorentz boost transforms a particle's measured energy and momentum between inertial observers. Transverse momentum is unchanged by a boost along the longitudinal axis.

### 1.6. Four-momentum conservation

$$
\sum_{\mathrm{in}}p_i^{\mu}=\sum_{\mathrm{out}}p_f^{\mu}
$$

**In plain language:** In an isolated particle collision or decay, total energy and all three components of momentum are conserved.

### 1.7. Invariant mass

$$
M^2=(\sum_i p_i)^2=(\sum_i E_i)^2-|\sum_i\mathbf{p}_i|^2
$$

**In plain language:** A set of detected particles has an invariant mass independent of the observer's inertial frame. It can reveal a common parent particle when all relevant decay products are accounted for.

### 1.8. Mandelstam variables

For a two-to-two reaction with incoming momenta p1, p2 and outgoing momenta p3, p4:

$$
s=(p_1+p_2)^2
$$

$$
t=(p_1-p_3)^2
$$

$$
u=(p_1-p_4)^2
$$

$$
s+t+u=m_1^2+m_2^2+m_3^2+m_4^2
$$

**In plain language:** The Mandelstam variables encode the collision energy and momentum transfers in Lorentz-invariant form.

### 1.9. Center-of-momentum energy

$$
E_{\mathrm{CM}}=\sqrt{s}
$$

$$
s=m_1^2+m_2^2+2(E_1E_2-\mathbf{p}_1\cdot\mathbf{p}_2)
$$

**In plain language:** The center-of-momentum energy is the total energy available in the frame where total three-momentum vanishes.

### 1.10. Fixed-target collision

Particle 2 is initially at rest in the laboratory.

$$
s=m_1^2+m_2^2+2m_2E_1
$$

**In plain language:** In a fixed-target experiment, only part of the incoming beam energy is available for creating new particles because the final system must also carry momentum.

### 1.11. Symmetric collider

For two equal-mass beams with equal energies and opposite momenta:

$$
\sqrt{s}=2E_{\mathrm{beam}}
$$

**In plain language:** In a symmetric collider, the total beam energy is available as center-of-momentum energy.

### 1.12. Production threshold

For production of a final state with minimum invariant mass M_min in a fixed-target reaction:

$$
s_{\mathrm{thr}}=M_{\mathrm{min}}^2
$$

$$
E_{1,\mathrm{thr}}=\frac{M_{\mathrm{min}}^2-m_1^2-m_2^2}{2m_2}
$$

**In plain language:** A reaction becomes kinematically possible when the available invariant energy reaches the minimum final-state mass, provided the other conservation laws permit it.

### 1.13. Kallen function

$$
\lambda(a,b,c)=a^2+b^2+c^2-2ab-2ac-2bc
$$

**In plain language:** This function appears when solving relativistic two-body momentum conservation and is widely used in decay and scattering phase space.

### 1.14. Two-body decay at rest

For a parent of mass M decaying into daughters of masses m1 and m2:

$$
|\mathbf{p}|=\frac{\sqrt{\lambda(M^2,m_1^2,m_2^2)}}{2M}
$$

$$
E_1=\frac{M^2+m_1^2-m_2^2}{2M}
$$

$$
E_2=\frac{M^2+m_2^2-m_1^2}{2M}
$$

**In plain language:** The energies and opposite momenta of the decay products are uniquely fixed in the parent rest frame by the three masses.

### 1.15. Two-body scattering kinematics

$$
|\mathbf{p}_i|=\frac{\sqrt{\lambda(s,m_1^2,m_2^2)}}{2\sqrt{s}}
$$

$$
|\mathbf{p}_f|=\frac{\sqrt{\lambda(s,m_3^2,m_4^2)}}{2\sqrt{s}}
$$

$$
t=m_1^2+m_3^2-2E_1E_3+2|\mathbf{p}_i||\mathbf{p}_f|\cos\theta
$$

**In plain language:** At a specified collision energy, the momentum magnitudes and scattering angle determine the invariant momentum transfer.

### 1.16. Rapidity

$$
y=\frac{1}{2}\ln(\frac{E+p_z}{E-p_z})
$$

$$
E=m_T\cosh y,\qquad p_z=m_T\sinh y
$$

$$
m_T=\sqrt{m^2+p_T^2}
$$

**In plain language:** Rapidity measures longitudinal motion in a form that changes by an additive constant under longitudinal Lorentz boosts.

### 1.17. Pseudorapidity and angular separation

$$
\eta=-\ln\tan(\theta/2)
$$

$$
\Delta R=\sqrt{(\Delta\eta)^2+(\Delta\phi)^2}
$$

**In plain language:** Pseudorapidity describes the angle relative to the beam axis. For highly relativistic particles it approaches rapidity. The distance Delta R is commonly used to compare particle directions in a collider detector.

### 1.18. Transverse mass for a visible particle and missing momentum

When the visible particle and invisible daughter masses can be neglected:

$$
m_T^2=2p_{T,\mathrm{vis}}p_{T,\mathrm{miss}}(1-\cos\Delta\phi)
$$

**In plain language:** Transverse mass provides a lower bound on the parent mass under the assumed decay topology and mass approximation, without requiring the invisible particle's longitudinal momentum.

## 2. Particle states and quantum field theory

### 2.1. Relativistic scalar field

$$
\mathcal{L}=\frac{1}{2}\partial_{\mu}\phi\,\partial^{\mu}\phi-\frac{1}{2}m^2\phi^2
$$

$$
(\partial_{\mu}\partial^{\mu}+m^2)\phi=0
$$

**In plain language:** The Klein-Gordon equation governs a free spin-zero field. Quantizing the field gives spin-zero particles.

### 2.2. Dirac field

$$
\mathcal{L}_{D}=\bar{\psi}(i\gamma^{\mu}\partial_{\mu}-m)\psi
$$

$$
(i\gamma^{\mu}\partial_{\mu}-m)\psi=0
$$

$$
\bar{\psi}=\psi^{\dagger}\gamma^0
$$

**In plain language:** The Dirac equation describes relativistic spin-one-half fields, including their particle and antiparticle degrees of freedom.

### 2.3. Gamma-matrix algebra

$$
\{\gamma^{\mu},\gamma^{\nu}\}=2g^{\mu\nu}I
$$

$$
\gamma^5=i\gamma^0\gamma^1\gamma^2\gamma^3
$$

$$
\{\gamma^5,\gamma^{\mu}\}=0
$$

**In plain language:** Gamma matrices encode the relativistic spinor structure and ensure the Dirac equation implies the relativistic energy-momentum relation.

### 2.4. Chirality projectors

$$
P_L=\frac{1-\gamma^5}{2},\qquad P_R=\frac{1+\gamma^5}{2}
$$

$$
\psi_L=P_L\psi,\qquad\psi_R=P_R\psi
$$

$$
P_LP_R=0,\qquad P_L+P_R=I
$$

**In plain language:** A Dirac spinor separates into left-chiral and right-chiral components. Weak interactions distinguish these components.

### 2.5. Helicity

$$
h=\frac{\mathbf{S}\cdot\mathbf{p}}{|\mathbf{p}|}
$$

**In plain language:** Helicity is spin projected along the direction of motion. In the massless limit it is closely related to chirality, with the appropriate particle or antiparticle convention.

### 2.6. Relativistic one-particle normalization

For momentum eigenstates, suppressing spin labels:

$$
\langle\mathbf{p}'|\mathbf{p}\rangle=(2\pi)^3\,2E_{\mathbf{p}}\,\delta^{(3)}(\mathbf{p}'-\mathbf{p})
$$

$$
I_1=\int\frac{d^3p}{(2\pi)^3\,2E_{\mathbf{p}}}|\mathbf{p}\rangle\langle\mathbf{p}|
$$

**In plain language:** This normalization makes the one-particle integration measure Lorentz invariant and is convenient for scattering and decay calculations.

### 2.7. Spinor equations and spin sums

With conventional relativistic normalization:

$$
(\gamma^{\mu}p_{\mu}-m)u_s(p)=0
$$

$$
(\gamma^{\mu}p_{\mu}+m)v_s(p)=0
$$

$$
\sum_su_s(p)\bar{u}_s(p)=\gamma^{\mu}p_{\mu}+m
$$

$$
\sum_sv_s(p)\bar{v}_s(p)=\gamma^{\mu}p_{\mu}-m
$$

**In plain language:** Particle and antiparticle spinors satisfy related Dirac equations. Spin-sum identities allow unobserved spin states to be summed analytically in reaction probabilities.

### 2.8. Bosonic and fermionic creation operators

$$
[a_i,a_j^{\dagger}]=\delta_{ij}
$$

$$
\{b_i,b_j^{\dagger}\}=\delta_{ij}
$$

$$
(b_i^{\dagger})^2=0
$$

**In plain language:** Bosonic modes permit multiple identical excitations, while fermionic modes allow at most one excitation per mode.

### 2.9. Scalar propagator

$$
\Delta_F(p)=\frac{i}{p^2-m^2+i\epsilon}
$$

**In plain language:** The scalar Feynman propagator describes the time-ordered propagation of a scalar field in perturbation theory, with the Feynman boundary prescription understood as epsilon approaches zero from above.

### 2.10. Fermion propagator

$$
S_F(p)=\frac{i(\gamma^{\mu}p_{\mu}+m)}{p^2-m^2+i\epsilon}
$$

**In plain language:** The fermion propagator describes internal spin-one-half lines and retains the spinor structure of their propagation.

### 2.11. Vector propagator

For a massless Abelian gauge field in a covariant gauge with gauge parameter xi:

$$
D_{\mu\nu}(p)=\frac{-i}{p^2+i\epsilon}(g_{\mu\nu}-(1-\xi)\frac{p_{\mu}p_{\nu}}{p^2})
$$

**In plain language:** The gauge-field propagator depends on gauge choice, but gauge-invariant physical predictions do not depend on this unphysical parameter.

### 2.12. Scalar self-interaction

$$
\mathcal{L}_{\mathrm{int}}=-\frac{\lambda}{4!}\phi^4
$$

$$
\mathrm{vertex}=-i\lambda
$$

**In plain language:** A quartic scalar interaction generates a four-scalar vertex. Its coefficient determines the leading strength of scalar scattering.

### 2.13. Scattering operator

$$
S=\mathcal{T}\exp(-i\int_{-\infty}^{\infty}H_I(t)\,dt)
$$

$$
\langle f|S-I|i\rangle=i(2\pi)^4\delta^{(4)}(p_f-p_i)\mathcal{M}_{fi}
$$

**In plain language:** The scattering operator connects asymptotic incoming states to outgoing states. The momentum-conserving delta function separates from the invariant transition amplitude.

### 2.14. Dyson expansion

$$
S=I+\sum_{n=1}^{\infty}\frac{(-i)^n}{n!}\int dt_1\cdots dt_n\,\mathcal{T}[H_I(t_1)\cdots H_I(t_n)]
$$

**In plain language:** Perturbation theory approximates interactions by systematically including increasing orders in the interaction Hamiltonian.

### 2.15. Loop integration

Schematically, one independent four-momentum integral is associated with each loop:

$$
\mathcal{M}_{\mathrm{loop}}\propto\int\frac{d^4k}{(2\pi)^4}\frac{N(k,p_i)}{\prod_j(q_j^2-m_j^2+i\epsilon)}
$$

**In plain language:** Internal loop momenta are not fixed by external kinematics and must be integrated over. The numerator encodes spin and vertex factors; divergent integrals require regularization and renormalization.

### 2.16. Scattering unitarity

$$
S^{\dagger}S=I
$$

$$
S=I+iT
$$

$$
i(T^{\dagger}-T)=T^{\dagger}T
$$

**In plain language:** Quantum unitarity enforces probability conservation and relates imaginary parts of amplitudes to accessible intermediate states.

### 2.17. Optical theorem for invariant amplitudes

With conventional invariant-amplitude normalization, and sums and phase-space integrals over all final channels:

$$
2\,\mathrm{Im}(\mathcal{M}_{ii})=\sum_f\int d\Phi_f\,|\mathcal{M}_{fi}|^2
$$

**In plain language:** The imaginary part of a forward scattering amplitude encodes the total probability for transitions to all physically accessible final states.

### 2.18. Generating functional

$$
Z[J]=\int\mathcal{D}\phi\,\exp(iS[\phi]+i\int d^4x\,J(x)\phi(x))
$$

$$
G_n(x_1,\ldots,x_n)=\frac{1}{i^nZ[0]}\frac{\delta^nZ[J]}{\delta J(x_1)\cdots\delta J(x_n)}|_{J=0}
$$

**In plain language:** A field path integral sums over configurations rather than particle trajectories alone. Functional derivatives generate the time-ordered correlations needed to calculate particle amplitudes.

### 2.19. Renormalization group

$$
\beta(g)=\mu\frac{dg}{d\mu}
$$

$$
g(\mu)=g(\mu_0)+\int_{\mu_0}^{\mu}\beta(g(\mu'))\,d\ln\mu'
$$

**In plain language:** Renormalized interaction strengths depend on the resolution or energy scale of a measurement. The beta function governs this running.

## 3. Symmetries, quantum numbers and gauge theory

### 3.1. Poincare invariants

$$
P^{\mu}P_{\mu}=m^2
$$

$$
W^{\mu}W_{\mu}=-m^2s(s+1)
$$

$$
W^{\mu}=\frac{1}{2}\varepsilon^{\mu\nu\rho\sigma}P_{\nu}J_{\rho\sigma}
$$

**In plain language:** Massive elementary particle states are classified by mass and spin, the two Casimir invariants of the Poincare group. Massless representations have a different helicity-based classification.

### 3.2. Noether's theorem

For a continuous internal symmetry with infinitesimal transformations delta phi_a and no boundary-term variation:

$$
j^{\mu}=\sum_a\frac{\partial\mathcal{L}}{\partial(\partial_{\mu}\phi_a)}\delta\phi_a
$$

$$
\partial_{\mu}j^{\mu}=0
$$

$$
Q=\int d^3x\,j^0
$$

**In plain language:** Continuous symmetries of the action give conserved currents and charges. Their quantum conservation can fail if the symmetry is anomalous.

### 3.3. Charge conservation

$$
\sum_{\mathrm{in}}Q_i=\sum_{\mathrm{out}}Q_f
$$

**In plain language:** Total electric charge is exactly conserved in Standard Model reactions.

### 3.4. Baryon and lepton number

$$
B_q=\frac{1}{3},\qquad B_{\bar q}=-\frac{1}{3}
$$

$$
L_{\ell}=L_{\nu}=1,\qquad L_{\bar\ell}=L_{\bar\nu}=-1
$$

**In plain language:** Quarks carry baryon number and leptons carry lepton number. These are accidental perturbative symmetries of the minimal renormalizable Standard Model; nonperturbative electroweak processes violate B plus L, and Majorana neutrino masses would violate lepton number.

### 3.5. Discrete parity

$$
\mathcal{P}:\quad(t,\mathbf{x})\mapsto(t,-\mathbf{x})
$$

$$
\mathcal{P}^2=I
$$

**In plain language:** Parity reverses the spatial coordinates. Strong and electromagnetic interactions preserve parity under usual assumptions, whereas the weak interaction does not.

### 3.6. Charge conjugation

$$
\psi^c=C\bar{\psi}^{\,T}
$$

$$
C(\gamma^{\mu})^TC^{-1}=-\gamma^{\mu}
$$

**In plain language:** Charge conjugation changes a field into its antiparticle counterpart, reversing additive internal charges.

### 3.7. CPT symmetry

$$
m_{\mathrm{particle}}=m_{\mathrm{antiparticle}}
$$

$$
\Gamma_{\mathrm{particle}}=\Gamma_{\mathrm{antiparticle}}
$$

**In plain language:** Under the usual assumptions of local Lorentz-invariant quantum field theory, combined charge conjugation, parity and time reversal imply identical particle and antiparticle masses and total decay widths.

### 3.8. Angular momentum and spin statistics

$$
\mathbf{J}^2|j,m\rangle=j(j+1)|j,m\rangle
$$

$$
J_z|j,m\rangle=m|j,m\rangle
$$

$$
(-1)^{2j}=+1\quad\mathrm{for\ bosons}
$$

$$
(-1)^{2j}=-1\quad\mathrm{for\ fermions}
$$

**In plain language:** Angular momentum and its projection are quantized. In ordinary local relativistic field theory, integer-spin particles are bosons and half-integer-spin particles are fermions.

### 3.9. Lie algebra and gauge generators

$$
[T^a,T^b]=if^{abc}T^c
$$

$$
\mathrm{Tr}(T^aT^b)=\frac{1}{2}\delta^{ab}
$$

**In plain language:** Non-Abelian symmetry generators obey commutation relations with structure constants. The displayed trace normalization applies to the fundamental representation of SU(N).

### 3.10. Abelian gauge transformation

Convention: D_mu = partial_mu + i q A_mu, where q is the signed electric charge.

$$
\psi'=e^{-iq\chi}\psi
$$

$$
A_{\mu}'=A_{\mu}+\partial_{\mu}\chi
$$

$$
D_{\mu}'\psi'=e^{-iq\chi}D_{\mu}\psi
$$

**In plain language:** A local change of field phase is compensated by a transformation of the gauge potential, leaving gauge-invariant predictions unchanged.

### 3.11. Non-Abelian covariant derivative

Throughout this document use the plus-sign convention for the covariant derivative.

$$
D_{\mu}=\partial_{\mu}+igA_{\mu}^aT^a
$$

$$
[D_{\mu},D_{\nu}]=igF_{\mu\nu}^aT^a
$$

$$
F_{\mu\nu}^a=\partial_{\mu}A_{\nu}^a-\partial_{\nu}A_{\mu}^a-gf^{abc}A_{\mu}^bA_{\nu}^c
$$

**In plain language:** Non-Abelian gauge fields interact with one another because their generators do not commute. An opposite sign convention for D changes the corresponding field-tensor convention.

### 3.12. Yang-Mills Lagrangian

$$
\mathcal{L}_{\mathrm{YM}}=-\frac{1}{4}F_{\mu\nu}^aF^{a\mu\nu}
$$

**In plain language:** The Yang-Mills Lagrangian governs non-Abelian gauge fields, including their three- and four-gauge-boson self-interactions.

### 3.13. Global spontaneous symmetry breaking

Example: a complex scalar field with a global U(1) symmetry and positive mu squared and lambda.

$$
V(\phi)=-\mu^2|\phi|^2+\lambda|\phi|^4
$$

$$
|\phi_{\mathrm{vac}}|^2=\frac{\mu^2}{2\lambda}
$$

**In plain language:** A symmetric theory may have a vacuum that selects one of several equivalent configurations. With an exact continuous global symmetry, this produces massless Goldstone modes under the conditions of Goldstone's theorem.

### 3.14. Gauge anomaly cancellation

All fermions in the sum are written as left-handed Weyl fields, including charge-conjugated right-handed fields.

$$
\sum_f\mathrm{Tr}_f(T^a\{T^b,T^c\})=0
$$

**In plain language:** Gauge anomalies arise from quantum loops of chiral fermions. Their cancellation is required for a consistent quantum gauge theory. Mixed gauge-gravitational anomalies must also cancel where applicable.

## 4. Standard Model structure

### 4.1. Standard Model gauge group

$$
G_{\mathrm{SM}}=SU(3)_C\times SU(2)_L\times U(1)_Y
$$

**In plain language:** The Standard Model contains the strong color gauge symmetry and the two electroweak gauge symmetries. This is the usual local gauge-group notation; discrete global quotients are not specified.

### 4.2. Electric charge and weak hypercharge

$$
Q=T_3+Y
$$

$$
q=eQ
$$

**In plain language:** Electric charge, in units of the positive elementary charge, is the sum of the third weak-isospin component and weak hypercharge in the convention used throughout this reference.

### 4.3. Quark gauge representations

A representation is written as (color representation, weak-isospin representation, hypercharge), for each of the three generations:

$$
Q_L:(3,2,1/6)
$$

$$
u_R:(3,1,2/3)
$$

$$
d_R:(3,1,-1/3)
$$

**In plain language:** Left-handed quarks are weak-isospin doublets, while right-handed quarks are weak-isospin singlets. All transform as color triplets and carry fractional electric charges.

### 4.4. Lepton and Higgs representations

$$
L_L:(1,2,-1/2)
$$

$$
e_R:(1,1,-1)
$$

$$
H:(1,2,1/2)
$$

**In plain language:** Leptons and the Higgs field are color singlets. Left-handed leptons form electroweak doublets, while right-handed charged leptons are singlets. A right-handed neutrino is absent from the minimal Standard Model.

### 4.5. Gauge bosons

$$
N_{\mathrm{gauge}}=(3^2-1)+(2^2-1)+1=12
$$

**In plain language:** Before electroweak symmetry breaking, the gauge fields consist of eight gluons, three weak-isospin gauge fields and one hypercharge gauge field.

### 4.6. Standard Model gauge derivative

$$
D_{\mu}=\partial_{\mu}+ig_sG_{\mu}^aT_C^a+igW_{\mu}^iT_L^i+ig'YB_{\mu}
$$

**In plain language:** Every matter field couples to the gauge fields according to its color, weak isospin and hypercharge. The generators for groups under which it is a singlet vanish.

### 4.7. Standard Model Lagrangian

A compact, classical, gauge-invariant form, omitting gauge-fixing, ghost and topological terms:

$$
\mathcal{L}_{\mathrm{SM}}=-\frac{1}{4}G_{\mu\nu}^aG^{a\mu\nu}-\frac{1}{4}W_{\mu\nu}^iW^{i\mu\nu}-\frac{1}{4}B_{\mu\nu}B^{\mu\nu}+\sum_f\bar f i\gamma^{\mu}D_{\mu}f+(D_{\mu}H)^{\dagger}D^{\mu}H-V(H)+\mathcal{L}_Y
$$

**In plain language:** The Standard Model Lagrangian combines kinetic and interaction terms for gauge fields, chiral matter fields and the Higgs field, with Yukawa couplings giving charged fermions their masses after electroweak symmetry breaking.

### 4.8. Fermion generations

$$
N_{\mathrm{gen}}=3
$$

$$
Q_{u,c,t}=2/3,\qquad Q_{d,s,b}=-1/3
$$

$$
Q_{e,\mu,\tau}=-1,\qquad Q_{\nu_e,\nu_{\mu},\nu_{\tau}}=0
$$

**In plain language:** Known elementary matter is organized into three generations with the same gauge charges but different masses and flavor mixing.

### 4.9. Explicit hypercharge anomaly checks

Per generation, write right-handed fermions as their left-handed charge conjugates with reversed hypercharge. Multiplicities include color and weak components.

$$
\sum_fY_f=6(1/6)+3(-2/3)+3(1/3)+2(-1/2)+1=0
$$

$$
\sum_fY_f^3=6(1/6)^3+3(-2/3)^3+3(1/3)^3+2(-1/2)^3+1=0
$$

$$
3(1/6)+(-1/2)=0
$$

**In plain language:** Quark and lepton charges cancel the mixed gravitational-hypercharge, pure hypercharge and SU(2)-squared hypercharge anomalies generation by generation. Other gauge anomalies cancel as well.

## 5. Quantum electrodynamics and electromagnetic reactions

### 5.1. Fine-structure constant

$$
\alpha=\frac{e^2}{4\pi}
$$

In SI units:

$$
\alpha=\frac{e_{\mathrm{SI}}^2}{4\pi\varepsilon_0\hbar c}
$$

**In plain language:** The fine-structure constant measures electromagnetic interaction strength. It is dimensionless and depends on energy scale once quantum corrections are included.

### 5.2. QED Lagrangian

$$
\mathcal{L}_{\mathrm{QED}}=-\frac{1}{4}F_{\mu\nu}F^{\mu\nu}+\sum_f\bar f(i\gamma^{\mu}D_{\mu}-m_f)f
$$

$$
D_{\mu}=\partial_{\mu}+ieQ_fA_{\mu}
$$

$$
\mathcal{L}_{\mathrm{int}}=-e\sum_fQ_f\bar f\gamma^{\mu}f A_{\mu}
$$

**In plain language:** QED describes electromagnetic interactions between charged fermions and photons. The coupling to the photon is proportional to electric charge.

### 5.3. QED fermion-photon vertex

$$
\mathrm{vertex}=-ieQ_f\gamma^{\mu}
$$

**In plain language:** In perturbative QED, an electromagnetic interaction between a fermion and a photon contributes a factor proportional to the fermion's charge and spinor current.

### 5.4. Photon gauge invariance — Ward identity

$$
k_{\mu}\mathcal{M}^{\mu}=0
$$

**In plain language:** For a physical external photon, replacing its polarization by its momentum gives zero in the full gauge-invariant amplitude.

### 5.5. Coulomb potential

$$
V(r)=\frac{\alpha Q_1Q_2}{r}
$$

**In plain language:** At low energies, exchanging a photon gives the electrostatic inverse-distance potential between charges.

### 5.6. Electron-positron annihilation into muons

At tree level, neglecting both lepton masses and Z exchange:

$$
\frac{d\sigma}{d\Omega}=\frac{\alpha^2}{4s}(1+\cos^2\theta)
$$

$$
\sigma(e^+e^-\to\mu^+\mu^-)=\frac{4\pi\alpha^2}{3s}
$$

**In plain language:** Electrons and positrons can annihilate into a virtual photon and produce a muon pair. At high energies where the stated approximations hold, the rate falls inversely with the squared collision energy.

### 5.7. Electron-positron annihilation into charged fermions

At leading electromagnetic order for a fermion of mass m_f, with negligible initial electron mass, away from threshold bound-state effects:

$$
\beta_f=\sqrt{1-\frac{4m_f^2}{s}}
$$

$$
\sigma_f=\frac{4\pi\alpha^2N_CQ_f^2}{3s}\beta_f(1+\frac{2m_f^2}{s})
$$

**In plain language:** The pair-production cross section depends on the final-state charge, number of colors and available phase space. For quarks, strong-interaction corrections are needed.

### 5.8. Compton scattering

For a photon incident on a free electron initially at rest:

$$
E_{\gamma}'=\frac{E_{\gamma}}{1+(E_{\gamma}/m_e)(1-\cos\theta)}
$$

$$
\frac{d\sigma}{d\Omega}=\frac{\alpha^2}{2m_e^2}(\frac{E_{\gamma}'}{E_{\gamma}})^2(\frac{E_{\gamma}'}{E_{\gamma}}+\frac{E_{\gamma}}{E_{\gamma}'}-\sin^2\theta)
$$

**In plain language:** In Compton scattering, a photon transfers energy and momentum to an electron. The unpolarized Klein-Nishina formula describes how the scattering probability depends on angle and energy.

### 5.9. Thomson limit

For photon energy much smaller than electron rest mass:

$$
\sigma_T=\frac{8\pi\alpha^2}{3m_e^2}
$$

**In plain language:** Low-energy photon-electron scattering approaches a constant total cross section.

### 5.10. Anomalous magnetic moment

$$
\boldsymbol{\mu}=g\frac{q}{2m}\mathbf{S}
$$

$$
a_{\ell}=\frac{g_{\ell}-2}{2}
$$

$$
a_{\ell}^{(1)}=\frac{\alpha}{2\pi}
$$

**In plain language:** The Dirac theory gives a magnetic g factor of two for a pointlike charged lepton. Quantum loops shift this value, with the displayed one-loop QED term as the leading correction.

### 5.11. QED running coupling

For active Dirac fermions with multiplicity N_c and in the perturbative high-energy regime:

$$
\mu\frac{d\alpha}{d\mu}=\frac{2\alpha^2}{3\pi}\sum_fN_{c,f}Q_f^2+O(\alpha^3)
$$

**In plain language:** Vacuum polarization modifies the effective electromagnetic coupling. It generally grows as the probing energy increases, with thresholds treated appropriately.

## 6. Quantum chromodynamics and hadron structure

### 6.1. QCD Lagrangian

$$
\mathcal{L}_{\mathrm{QCD}}=-\frac{1}{4}G_{\mu\nu}^aG^{a\mu\nu}+\sum_q\bar q(i\gamma^{\mu}D_{\mu}-m_q)q
$$

$$
D_{\mu}=\partial_{\mu}+ig_sG_{\mu}^aT^a
$$

$$
\alpha_s=\frac{g_s^2}{4\pi}
$$

**In plain language:** Quantum chromodynamics describes quarks, gluons and their strong interactions. Gluons carry color charge and can interact directly with other gluons.

### 6.2. Color factors

For SU(N_c), with the usual fundamental generator normalization:

$$
C_F=\frac{N_c^2-1}{2N_c},\qquad C_A=N_c,\qquad T_F=1/2
$$

$$
N_c=3\quad\Rightarrow\quad C_F=4/3,\quad C_A=3
$$

**In plain language:** Different quark and gluon processes have characteristic group-theory factors. These quantify how color charges combine in interaction probabilities.

### 6.3. Quark-gluon vertex

$$
\mathrm{vertex}=-ig_s\gamma^{\mu}T^a
$$

**In plain language:** A quark couples to a gluon through both its spinor structure and a color generator, allowing color to be transferred while total gauge charge is conserved.

### 6.4. QCD running coupling

For n_f active quark flavors, at one-loop order:

$$
\mu\frac{d\alpha_s}{d\mu}=-\frac{\beta_0}{2\pi}\alpha_s^2+O(\alpha_s^3)
$$

$$
\beta_0=\frac{11}{3}C_A-\frac{4}{3}T_Fn_f=11-\frac{2n_f}{3}
$$

$$
\alpha_s(Q)=\frac{4\pi}{\beta_0\ln(Q^2/\Lambda_{\mathrm{QCD}}^2)}
$$

**In plain language:** The strong coupling decreases at high energy, a property called asymptotic freedom. The one-loop expression applies far above the strong-interaction scale, with fixed active-flavor content, and fails near that scale.

### 6.5. Two-loop QCD beta function

With SU(3) color and n_f active quark flavors:

$$
\mu\frac{d\alpha_s}{d\mu}=-\frac{\beta_0}{2\pi}\alpha_s^2-\frac{\beta_1}{8\pi^2}\alpha_s^3+\cdots
$$

$$
\beta_1=102-\frac{38}{3}n_f
$$

**In plain language:** Higher-order corrections improve predictions of the running strong coupling and are important for high-precision particle physics.

### 6.6. Color neutrality of hadrons

$$
3\otimes\bar 3=1\oplus8
$$

$$
3\otimes3\otimes3=1\oplus8\oplus8\oplus10
$$

**In plain language:** A quark-antiquark pair or three quarks can combine into a color singlet. Ordinary mesons and baryons exploit these combinations, while more complex color-singlet configurations also exist.

### 6.7. Meson and baryon color wave functions

$$
|\mathrm{meson}\rangle_C=\frac{1}{\sqrt{3}}\sum_{a=1}^3|a\bar a\rangle
$$

$$
|\mathrm{baryon}\rangle_C=\frac{1}{\sqrt{6}}\sum_{a,b,c=1}^3\varepsilon_{abc}|abc\rangle
$$

**In plain language:** The color wave functions of a conventional quark-antiquark meson and three-quark baryon are invariant under color transformations.

### 6.8. Constituent quantum numbers

For ordinary valence-quark configurations:

$$
Q_H=\sum_{\mathrm{quarks}}Q_i+\sum_{\mathrm{antiquarks}}Q_j
$$

$$
B_H=\frac{N_q-N_{\bar q}}{3}
$$

**In plain language:** Hadron electric charge and baryon number can be calculated from the quark and antiquark content. Use signed constituent electric charges, including the opposite charge for each antiquark.

### 6.9. Heavy-quark potential

A phenomenological short-to-intermediate-distance potential for heavy quark-antiquark bound states:

$$
V(r)\simeq-\frac{C_F\alpha_s}{r}+\sigma r+C
$$

**In plain language:** The Coulomb-like term models short-distance attraction, while the linear term models confinement over an appropriate range. With dynamical light quarks, eventual string breaking limits the linear potential.

### 6.10. Wilson loop and area law

In a confining pure gauge theory, for large Euclidean loops:

$$
W(C)=\frac{1}{N_c}\mathrm{Tr}\,\mathcal{P}\exp(-ig_s\oint_CG_{\mu}^aT^a\,dx^{\mu})
$$

$$
\langle W(C)\rangle\sim e^{-\sigma A(C)}
$$

**In plain language:** A Wilson loop measures gauge transport around a closed path. An area-law behavior is a diagnostic of confinement in pure gauge theory.

### 6.11. Lattice QCD

For a four-dimensional Euclidean lattice with Wilson gauge action:

$$
Z=\int\prod_{\mathrm{links}}dU\,e^{-S_g[U]}\prod_f\det D_f[U]
$$

$$
S_g=\beta_{\mathrm{lat}}\sum_P(1-\frac{1}{N_c}\mathrm{Re}\,\mathrm{Tr}U_P)
$$

$$
\beta_{\mathrm{lat}}=\frac{2N_c}{g_s^2}
$$

**In plain language:** Lattice QCD replaces continuous spacetime by a grid and computes nonperturbative quantum averages numerically. The fermion determinants account for dynamical quark fields.

### 6.12. Hadron mass from a Euclidean correlator

For a zero-momentum interpolating operator and sufficiently large Euclidean time:

$$
C_H(t)=\sum_{\mathbf{x}}\langle O_H(t,\mathbf{x})O_H^{\dagger}(0)\rangle
$$

$$
C_H(t)\sim A_He^{-m_Ht}
$$

$$
m_{\mathrm{eff}}(t)=\frac{1}{a}\ln\frac{C_H(t)}{C_H(t+a)}
$$

**In plain language:** The decay of a Euclidean correlation function at long times reveals the lowest mass state that couples to the chosen operator. The effective mass approaches that state mass.

### 6.13. Deep inelastic scattering variables

Let p be the target momentum, k the incoming lepton momentum, k' the outgoing momentum and q their difference.

$$
q=k-k'
$$

$$
Q^2=-q^2
$$

$$
x_B=\frac{Q^2}{2p\cdot q}
$$

$$
y=\frac{p\cdot q}{p\cdot k}
$$

$$
W^2=(p+q)^2=M_p^2+Q^2(\frac{1}{x_B}-1)
$$

**In plain language:** Deep inelastic scattering probes the internal parton structure of a hadron. The variables describe the virtuality, longitudinal momentum fraction in the parton-model limit, inelasticity and hadronic final-state mass.

### 6.14. Electromagnetic DIS cross section

At leading electromagnetic order, neglecting lepton and target-mass corrections and Z exchange:

$$
\frac{d^2\sigma}{dx_BdQ^2}=\frac{2\pi\alpha^2}{x_BQ^4}[(1+(1-y)^2)F_2(x_B,Q^2)-y^2F_L(x_B,Q^2)]
$$

**In plain language:** Inclusive lepton-hadron scattering is described by structure functions that encode how the target responds to the exchanged virtual photon.

### 6.15. Leading-order parton-model structure functions

For massless quarks:

$$
F_2(x,Q^2)=x\sum_qQ_q^2[q(x,Q^2)+\bar q(x,Q^2)]
$$

$$
F_2=2xF_1,\qquad F_L=0
$$

**In plain language:** Deep inelastic electromagnetic scattering measures charge-weighted quark and antiquark distributions. The Callan-Gross relation reflects spin-one-half pointlike partons at leading order; QCD corrections generate nonzero longitudinal structure.

### 6.16. Parton distribution functions and sum rules

At a common factorization scale; for a proton:

$$
\int_0^1[u(x)-\bar u(x)]\,dx=2
$$

$$
\int_0^1[d(x)-\bar d(x)]\,dx=1
$$

$$
\int_0^1x[g(x)+\sum_q(q(x)+\bar q(x))]dx=1
$$

**In plain language:** PDFs encode momentum sharing within a fast-moving hadron. Valence sum rules reproduce proton quantum numbers, and the momentum sum rule ensures that all partons carry the hadron's total momentum.

### 6.17. DGLAP evolution

$$
\frac{\partial f_i(x,\mu_F^2)}{\partial\ln\mu_F^2}=\sum_j\int_x^1\frac{dz}{z}P_{ij}(z,\alpha_s)f_j(x/z,\mu_F^2)
$$

$$
P_{ij}(z,\alpha_s)=\frac{\alpha_s}{2\pi}P_{ij}^{(0)}(z)+\cdots
$$

**In plain language:** Parton distributions change with resolution because quarks and gluons can radiate or split. The DGLAP equations govern this scale evolution in collinear perturbative QCD.

### 6.18. Leading-order parton splitting kernels

For real, unregularized emissions with $0\lt z\lt 1$:

$$
P_{qq}^{(0),\mathrm{real}}(z)=C_F\frac{1+z^2}{1-z}
$$

$$
P_{gq}^{(0)}(z)=C_F\frac{1+(1-z)^2}{z}
$$

$$
P_{qg}^{(0)}(z)=T_F[z^2+(1-z)^2]
$$

$$
P_{gg}^{(0),\mathrm{real}}(z)=2C_A[\frac{z}{1-z}+\frac{1-z}{z}+z(1-z)]
$$

**In plain language:** The kernels describe the momentum fractions in elementary parton branching. The diagonal kernels require plus prescriptions and virtual endpoint terms when used inside the full DGLAP evolution.

### 6.19. Hadronic collision factorization

For sufficiently inclusive hard processes, at leading power:

$$
\sigma_{AB\to X}=\sum_{i,j}\int_0^1dx_1dx_2\,f_{i/A}(x_1,\mu_F)f_{j/B}(x_2,\mu_F)\hat{\sigma}_{ij\to X}(x_1x_2s,\mu_F,\mu_R)
$$

**In plain language:** A hard hadron-collider cross section is obtained by combining the distributions of incoming partons with their short-distance interaction cross sections. Power corrections and factorization assumptions matter.

### 6.20. Hadronic R ratio

At leading order in photon-mediated electron-positron annihilation, for active quarks treated as massless:

$$
R(s)=\frac{\sigma(e^+e^-\to\mathrm{hadrons})}{\sigma(e^+e^-\to\mu^+\mu^-)}
$$

$$
R(s)=N_c\sum_qQ_q^2(1+\frac{\alpha_s}{\pi}+\cdots)
$$

**In plain language:** The production of hadrons relative to muons reveals the quarks' fractional charges, three colors and strong-interaction radiative corrections, away from thresholds and resonances.

### 6.21. Fragmentation functions

Schematically, for inclusive production of an identified hadron h in a hard process:

$$
d\sigma_h=\sum_i d\hat{\sigma}_i\otimes D_{i\to h}
$$

**In plain language:** Fragmentation functions describe the conversion of a high-energy parton into an observed hadron carrying a fraction of its momentum. The convolution includes the momentum fraction and relevant kinematic factors.

### 6.22. Chiral symmetry and pion masses

Gell-Mann-Oakes-Renner relation at leading order in light-quark masses, with the condensate defined per light flavor in the isospin limit:

$$
f_{\pi}^2m_{\pi}^2=-(m_u+m_d)\langle\bar qq\rangle+O(m_q^2)
$$

**In plain language:** Pions are light because they are approximate Goldstone bosons of spontaneously broken chiral symmetry. Small explicit quark masses give them nonzero masses.

### 6.23. Strong CP term

$$
\mathcal{L}_{\theta}=\frac{\bar\theta g_s^2}{32\pi^2}G_{\mu\nu}^a\widetilde{G}^{a\mu\nu}
$$

$$
\widetilde{G}^{a\mu\nu}=\frac{1}{2}\varepsilon^{\mu\nu\rho\sigma}G_{\rho\sigma}^a
$$

**In plain language:** QCD permits a CP-violating topological term. Its physical coefficient, including quark mass phases, is constrained to be very small; explaining this is the strong CP problem.

## 7. Electroweak symmetry breaking and the Higgs

### 7.1. Electroweak gauge group and coupling

$$
G_{\mathrm{EW}}=SU(2)_L\times U(1)_Y
$$

$$
D_{\mu}=\partial_{\mu}+igW_{\mu}^iT^i+ig'YB_{\mu}
$$

**In plain language:** The weak and electromagnetic interactions originate from a unified gauge theory with two gauge couplings before electroweak symmetry breaking.

### 7.2. Higgs potential

$$
V(H)=-\mu^2H^{\dagger}H+\lambda(H^{\dagger}H)^2
$$

$$
v^2=\frac{\mu^2}{\lambda}
$$

**In plain language:** For positive mu squared and lambda, the minimum of the potential occurs at a nonzero magnitude of the Higgs field.

### 7.3. Higgs vacuum expectation value

Written using components, so no matrix row syntax is required:

$$
\langle H_1\rangle=0,\qquad \langle H_2\rangle=\frac{v}{\sqrt{2}}
$$

$$
H_1=0,\qquad H_2=\frac{v+h}{\sqrt{2}}
$$

**In plain language:** In unitary gauge, only the real Higgs excitation h remains explicit. The vacuum expectation value gives the weak gauge bosons and charged fermions their masses while leaving electromagnetism unbroken.

### 7.4. Charged weak gauge bosons

$$
W_{\mu}^{\pm}=\frac{W_{\mu}^1\mp iW_{\mu}^2}{\sqrt{2}}
$$

**In plain language:** Two of the weak-isospin gauge fields combine into the electrically charged W bosons.

### 7.5. Electroweak mixing

$$
A_{\mu}=\sin\theta_W W_{\mu}^3+\cos\theta_W B_{\mu}
$$

$$
Z_{\mu}=\cos\theta_W W_{\mu}^3-\sin\theta_W B_{\mu}
$$

$$
\tan\theta_W=\frac{g'}{g}
$$

**In plain language:** The photon and Z boson are different mixtures of the neutral weak-isospin and hypercharge gauge fields.

### 7.6. Electromagnetic coupling

$$
e=g\sin\theta_W=g'\cos\theta_W
$$

**In plain language:** The electromagnetic coupling is determined by the two electroweak gauge couplings and the weak mixing angle.

### 7.7. Gauge boson masses

At tree level in the minimal Higgs-doublet model:

$$
m_W=\frac{gv}{2}
$$

$$
m_Z=\frac{v}{2}\sqrt{g^2+g'^2}
$$

$$
m_{\gamma}=0
$$

$$
m_W=m_Z\cos\theta_W
$$

**In plain language:** The Higgs vacuum gives masses to W and Z bosons. The photon remains massless because the electromagnetic gauge symmetry is unbroken.

### 7.8. Electroweak vacuum scale from muon decay

At tree level:

$$
\frac{G_F}{\sqrt{2}}=\frac{g^2}{8m_W^2}=\frac{1}{2v^2}
$$

$$
v=(\sqrt{2}G_F)^{-1/2}
$$

**In plain language:** The Fermi constant measured in low-energy weak processes determines the characteristic electroweak symmetry-breaking scale, with radiative corrections in precision analyses.

### 7.9. Electroweak rho parameter

$$
\rho_{\mathrm{EW}}=\frac{m_W^2}{m_Z^2\cos^2\theta_W}
$$

$$
\rho_{\mathrm{EW}}^{\mathrm{tree}}=1
$$

**In plain language:** The minimal Higgs sector predicts a specific relation between W and Z masses. Departures from the tree-level value can arise from loop corrections or additional Higgs-sector structure. The precise renormalized definition depends on the weak-angle scheme.

### 7.10. Higgs mass and self-coupling

At tree level:

$$
m_h^2=2\lambda v^2
$$

$$
V(h)=V_0+\frac{1}{2}m_h^2h^2+\frac{m_h^2}{2v}h^3+\frac{m_h^2}{8v^2}h^4
$$

**In plain language:** The Higgs boson mass is determined by the curvature of its potential at the minimum. The cubic and quartic interactions describe Higgs self-couplings.

### 7.11. Yukawa Lagrangian

$$
\widetilde H=i\sigma_2H^{\ast}
$$

$$
\mathcal{L}_Y=-\bar Q_LY_dHd_R-\bar Q_LY_u\widetilde Hu_R-\bar L_LY_eHe_R+\mathrm{h.c.}
$$

**In plain language:** Gauge-invariant Yukawa interactions couple chiral fermions to the Higgs field. The matrices Y describe the strength and flavor structure of these couplings.

### 7.12. Fermion mass matrices

$$
M_u=\frac{vY_u}{\sqrt{2}}
$$

$$
M_d=\frac{vY_d}{\sqrt{2}}
$$

$$
M_e=\frac{vY_e}{\sqrt{2}}
$$

**In plain language:** Charged fermions acquire masses proportional to their Yukawa couplings once the Higgs field takes a nonzero vacuum value.

### 7.13. Higgs interaction with mass eigenstates

$$
\mathcal{L}_{hff}=-\sum_f\frac{m_f}{v}h\bar ff
$$

$$
\mathcal{L}_{hVV}=(\frac{2h}{v}+\frac{h^2}{v^2})(m_W^2W_{\mu}^+W^{-\mu}+\frac{1}{2}m_Z^2Z_{\mu}Z^{\mu})
$$

**In plain language:** Higgs couplings to elementary fermions are proportional to their masses. Couplings to W and Z bosons follow from their gauge-generated mass terms.

### 7.14. Higgs decay to fermions

At tree level, for a kinematically open Dirac fermion pair:

$$
\Gamma(h\to f\bar f)=\frac{N_cG_Fm_hm_f^2}{4\pi\sqrt{2}}(1-\frac{4m_f^2}{m_h^2})^{3/2}
$$

**In plain language:** Heavy accessible fermions couple more strongly to the Higgs and generally have larger partial decay widths. QCD and electroweak corrections modify the tree-level expression.

### 7.15. Higgs decay to massive gauge bosons

At tree level with both vector bosons on shell:

$$
x_V=\frac{m_V^2}{m_h^2}
$$

$$
\Gamma(h\to VV)=\frac{\delta_VG_Fm_h^3}{16\pi\sqrt{2}}(1-4x_V+12x_V^2)\sqrt{1-4x_V}
$$

$$
\delta_W=2,\qquad\delta_Z=1
$$

**In plain language:** Higgs decay into vector bosons depends on their available phase space and polarizations. For the observed Higgs, the two-on-shell threshold is not reached for either W or Z pairs, so off-shell decays require a different calculation.

### 7.16. Effective loop-induced Higgs couplings

In the heavy-top limit at leading order, with the top integrated out:

$$
\mathcal{L}_{hgg}^{\mathrm{eff}}=\frac{\alpha_s}{12\pi v}hG_{\mu\nu}^aG^{a\mu\nu}
$$

**In plain language:** The Higgs has no tree-level coupling to two gluons but can interact with them through heavy-quark loops. This effective operator approximates the dominant gluon-fusion production mechanism when energies do not resolve the top loop.

### 7.17. Higgs narrow-width factorization

For an isolated resonance with total width much smaller than its mass:

$$
\sigma(A\to h\to X)\simeq\sigma(A\to h)\frac{\Gamma(h\to X)}{\Gamma_h}
$$

**In plain language:** Higgs production and subsequent decay can often be approximated as separate probabilities. Interference, off-shell effects and selection cuts can limit this approximation.

### 7.18. Higgs decay to gluons

In the heavy-top limit at leading order, with the top contribution dominating:

$$
\Gamma(h\to gg)\simeq\frac{G_F\alpha_s^2m_h^3}{36\sqrt{2}\pi^3}
$$

**In plain language:** The Higgs can decay to two gluons through a virtual heavy-quark loop. The formula is an effective-theory approximation; finite quark masses and higher-order QCD corrections are needed for precision.

### 7.19. Higgs decay to two photons

At leading nonvanishing loop order in the Standard Model:

$$
\Gamma(h\to\gamma\gamma)=\frac{G_F\alpha^2m_h^3}{128\sqrt{2}\pi^3}|A_1(\tau_W)+\sum_fN_cQ_f^2A_{1/2}(\tau_f)|^2
$$

$$
\tau_i=\frac{m_h^2}{4m_i^2}
$$

For a Higgs mass at or below twice the loop particle mass, $\tau_i\leq1$:

$$
f(\tau)=\arcsin^2\sqrt{\tau}
$$

$$
A_{1/2}(\tau)=\frac{2[\tau+(\tau-1)f(\tau)]}{\tau^2}
$$

$$
A_1(\tau)=-\frac{2\tau^2+3\tau+3(2\tau-1)f(\tau)}{\tau^2}
$$

Above threshold, these functions are analytically continued with the Feynman prescription.

**In plain language:** Higgs decay into two photons occurs mainly through W boson and heavy charged fermion loops. Their amplitudes interfere, so this channel tests the electromagnetic and Higgs couplings of virtual particles.

## 8. Weak interactions

### 8.1. Charged-current interaction

In mass eigenstates, neglecting neutrino mass effects here and displaying flavor mixing:

$$
\mathcal{L}_{\mathrm{CC}}=-\frac{g}{\sqrt{2}}W_{\mu}^+(\sum_{i,j}\bar u_i\gamma^{\mu}P_LV_{ij}d_j+\sum_{\alpha}\bar\nu_{\alpha}\gamma^{\mu}P_L\ell_{\alpha})+\mathrm{h.c.}
$$

**In plain language:** Charged W bosons couple to left-chiral fermion fields, change electric charge and can change quark flavor through the CKM matrix.

### 8.2. Neutral-current interaction

$$
\mathcal{L}_{\mathrm{NC}}=-\frac{g}{2\cos\theta_W}Z_{\mu}\sum_f\bar f\gamma^{\mu}(g_V^f-g_A^f\gamma^5)f
$$

$$
g_V^f=T_3^f-2Q_f\sin^2\theta_W
$$

$$
g_A^f=T_3^f
$$

**In plain language:** Z bosons couple differently to vector and axial currents. The weak isospin of the left-handed component and the electric charge determine the tree-level couplings.

### 8.3. V minus A structure

$$
\gamma^{\mu}(1-\gamma^5)=2\gamma^{\mu}P_L
$$

**In plain language:** Charged weak interactions select left chirality, which explains the maximal parity violation of the fundamental charged-current coupling.

### 8.4. Fermi four-fermion interaction

Example: muon decay far below the W mass.

$$
\mathcal{L}_{\mathrm{Fermi}}=-\frac{G_F}{\sqrt{2}}[\bar e\gamma^{\mu}(1-\gamma^5)\nu_e][\bar\nu_{\mu}\gamma_{\mu}(1-\gamma^5)\mu]+\mathrm{h.c.}
$$

**In plain language:** At small momentum transfer, W exchange is approximated by a local interaction between two fermionic currents.

### 8.5. Muon decay width

At leading order, neglecting neutrino and electron masses:

$$
\Gamma(\mu^-\to e^-\bar\nu_e\nu_{\mu})=\frac{G_F^2m_{\mu}^5}{192\pi^3}
$$

$$
\tau_{\mu}=\frac{1}{\Gamma_{\mu}}
$$

**In plain language:** Muon decay proceeds through the weak interaction. Its strong fifth-power dependence on mass is characteristic of a three-body decay mediated by the low-energy four-fermion interaction.

### 8.6. Electron mass correction to muon decay

At tree level with massless neutrinos:

$$
x=\frac{m_e^2}{m_{\mu}^2}
$$

$$
F(x)=1-8x+8x^3-x^4-12x^2\ln x
$$

$$
\Gamma_{\mu}^{\mathrm{tree}}=\frac{G_F^2m_{\mu}^5}{192\pi^3}F(x)
$$

**In plain language:** Finite electron mass slightly reduces the available muon-decay phase space. Radiative corrections are additionally required for an accurate extraction of the Fermi constant.

### 8.7. Neutron beta-decay amplitude

At low energy, retaining leading vector and axial nucleon form factors:

$$
\mathcal{M}=\frac{G_FV_{ud}}{\sqrt{2}}[\bar u_p\gamma^{\mu}(g_V-g_A\gamma^5)u_n][\bar u_e\gamma_{\mu}(1-\gamma^5)v_{\nu}]
$$

**In plain language:** A neutron can decay into a proton, electron and antineutrino through the charged weak current. Nucleon form factors encode its composite internal structure.

### 8.8. Allowed beta-decay spectrum

Neglecting recoil and neutrino mass, for an allowed transition:

$$
\frac{d\Gamma}{dE_e}\propto F(Z,E_e)p_eE_e(E_0-E_e)^2
$$

**In plain language:** Beta decay produces a continuous electron-energy spectrum because energy is shared with the neutrino. The Fermi function accounts for Coulomb distortion by the final nucleus.

### 8.9. Leptonic pseudoscalar meson decay

For a charged pseudoscalar meson P with decay constant f_P and the relevant CKM element V:

$$
\langle0|\bar q\gamma^{\mu}\gamma^5q'|P(p)\rangle=if_Pp^{\mu}
$$

$$
\Gamma(P^+\to\ell^+\nu_{\ell})=\frac{G_F^2|V|^2f_P^2m_Pm_{\ell}^2}{8\pi}(1-\frac{m_{\ell}^2}{m_P^2})^2
$$

**In plain language:** Weak meson decay connects the quark-antiquark content of a meson to a lepton pair. The factor of lepton mass squared makes the light-lepton channel helicity suppressed at tree level.

### 8.10. W decay width

For a light lepton and its neutrino at tree level:

$$
\Gamma(W\to\ell\nu_{\ell})=\frac{G_Fm_W^3}{6\pi\sqrt{2}}
$$

$$
\Gamma(W\to q_i\bar q_j)=3|V_{ij}|^2\frac{G_Fm_W^3}{6\pi\sqrt{2}}(1+\alpha_s(m_W)/\pi+\cdots)
$$

**In plain language:** W decay probabilities reflect charged-current couplings, color multiplicity and quark mixing. The quark expression neglects final-state masses, includes the leading strong correction and is applicable only to open channels.

### 8.11. Z decay width

For effectively massless fermions at tree level:

$$
\Gamma(Z\to f\bar f)=\frac{N_cG_Fm_Z^3}{6\pi\sqrt{2}}[(g_V^f)^2+(g_A^f)^2]
$$

**In plain language:** Z decay widths are determined by each fermion species' vector and axial weak couplings. Invisible decays are especially useful for determining the number of light active neutrinos.

### 8.12. Invisible Z width

Assuming N_nu active neutrino species much lighter than half the Z mass:

$$
\Gamma_{\mathrm{inv}}=N_{\nu}\Gamma(Z\to\nu\bar\nu)
$$

$$
\Gamma(Z\to\nu\bar\nu)=\frac{G_Fm_Z^3}{12\pi\sqrt{2}}
$$

**In plain language:** The invisible Z decay width measures the number of light neutrinos with Standard Model-strength Z couplings; it does not count neutrinos that are too heavy or do not have those couplings.

### 8.13. Forward-backward asymmetry at the Z pole

At leading Z-pole order for effectively massless final-state fermions, neglecting photon interference:

$$
A_f=\frac{2g_V^fg_A^f}{(g_V^f)^2+(g_A^f)^2}
$$

$$
A_{\mathrm{FB}}^f=\frac{3}{4}A_eA_f
$$

**In plain language:** Parity-violating neutral currents cause asymmetric angular distributions in fermion pair production. These asymmetries constrain electroweak couplings.

### 8.14. Top-quark decay

At tree level, neglecting the bottom quark mass and assuming an on-shell W boson:

$$
x_W=\frac{m_W^2}{m_t^2}
$$

$$
\Gamma(t\to bW^+)=\frac{G_Fm_t^3|V_{tb}|^2}{8\pi\sqrt{2}}(1-x_W)^2(1+2x_W)
$$

**In plain language:** The top quark predominantly decays through the charged weak current to a bottom quark and a W boson. The rate depends on the top mass, the available phase space and quark mixing; QCD and electroweak corrections refine the prediction.

## 9. Quark flavor mixing and CP violation

### 9.1. Fermion mass diagonalization

$$
U_{uL}^{\dagger}M_uU_{uR}=\mathrm{diag}(m_u,m_c,m_t)
$$

$$
U_{dL}^{\dagger}M_dU_{dR}=\mathrm{diag}(m_d,m_s,m_b)
$$

$$
V_{\mathrm{CKM}}=U_{uL}^{\dagger}U_{dL}
$$

**In plain language:** Quark mass matrices and weak charged currents are generally not diagonal in the same basis. Their mismatch produces the CKM matrix.

### 9.2. CKM matrix unitarity

$$
V_{\mathrm{CKM}}V_{\mathrm{CKM}}^{\dagger}=I
$$

$$
\sum_jV_{ij}V_{kj}^{\ast}=\delta_{ik}
$$

**In plain language:** Within the three-generation Standard Model, CKM mixing preserves total charged-current coupling strength and implies relations among the quark transition amplitudes.

### 9.3. Cabibbo mixing

In the approximation of only two generations:

$$
d'=\cos\theta_C\,d+\sin\theta_C\,s
$$

$$
s'=-\sin\theta_C\,d+\cos\theta_C\,s
$$

**In plain language:** Weak down-type quark states are rotated relative to mass states. The Cabibbo angle sets the relative amplitudes for flavor-changing transitions in the two-generation approximation.

### 9.4. Wolfenstein parametrization

Leading terms of the hierarchical CKM expansion:

$$
V_{us}=\lambda+O(\lambda^7),\qquad V_{cb}=A\lambda^2+O(\lambda^8)
$$

$$
V_{ub}=A\lambda^3(\rho-i\eta)
$$

$$
V_{td}=A\lambda^3(1-\rho-i\eta)+O(\lambda^5)
$$

**In plain language:** The Wolfenstein parametrization makes the observed hierarchy of quark mixing transparent. A complex phase permits CP-violating interference.

### 9.5. Unitarity triangle

$$
V_{ud}V_{ub}^{\ast}+V_{cd}V_{cb}^{\ast}+V_{td}V_{tb}^{\ast}=0
$$

**In plain language:** Three complex CKM products add to zero and form a triangle in the complex plane. Precision flavor measurements test whether this triangle closes.

### 9.6. Jarlskog invariant

$$
J=\mathrm{Im}(V_{us}V_{cb}V_{ub}^{\ast}V_{cs}^{\ast})
$$

$$
J\simeq A^2\lambda^6\eta
$$

**In plain language:** The Jarlskog invariant measures CP violation in quark mixing independently of arbitrary field-phase conventions. Physical quark-sector CP violation also requires nondegenerate quark masses.

### 9.7. GIM cancellation

For different down-type flavors i and j, and a flavor-independent loop function F:

$$
\sum_{k=u,c,t}V_{ki}^{\ast}V_{kj}=\delta_{ij}
$$

$$
\sum_kV_{ki}^{\ast}V_{kj}F=0\qquad(i\ne j)
$$

**In plain language:** Contributions of internal quark flavors cancel when their loop functions are identical. This Glashow-Iliopoulos-Maiani mechanism suppresses flavor-changing neutral currents.

### 9.8. Effective weak Hamiltonian

$$
\mathcal{H}_{\mathrm{eff}}=\frac{G_F}{\sqrt{2}}\sum_i\lambda_iC_i(\mu)O_i(\mu)+\mathrm{h.c.}
$$

**In plain language:** Low-energy weak transitions are represented by local operators. Wilson coefficients describe short-distance physics, and operator matrix elements describe long-distance hadronic effects.

### 9.9. Direct CP asymmetry

$$
A_{\mathrm{CP}}=\frac{\Gamma(\bar P\to\bar f)-\Gamma(P\to f)}{\Gamma(\bar P\to\bar f)+\Gamma(P\to f)}
$$

**In plain language:** Direct CP violation occurs when a decay and its CP-conjugate decay have different partial rates. The sign convention is stated by the order in the numerator.

### 9.10. Interference and direct CP violation

For two amplitudes with positive magnitudes a1, a2, CP-even phases delta and CP-odd phases phi:

$$
A=a_1e^{i(\delta_1+\phi_1)}+a_2e^{i(\delta_2+\phi_2)}
$$

$$
\bar A=a_1e^{i(\delta_1-\phi_1)}+a_2e^{i(\delta_2-\phi_2)}
$$

$$
|\bar A|^2-|A|^2=4a_1a_2\sin(\delta_1-\delta_2)\sin(\phi_1-\phi_2)
$$

**In plain language:** A direct rate asymmetry requires interfering contributions with both different CP-odd weak phases and different CP-even phases, such as strong-interaction phases.

### 9.11. Neutral meson mixing

$$
H_{\mathrm{eff}}=M-\frac{i}{2}\Gamma
$$

$$
i\frac{d}{dt}|\Psi\rangle=H_{\mathrm{eff}}|\Psi\rangle
$$

$$
|P_{H,L}\rangle=p|P^0\rangle\mp q|\bar P^0\rangle
$$

$$
|p|^2+|q|^2=1
$$

**In plain language:** Neutral mesons can oscillate into their antiparticles. Their propagation eigenstates are mixtures with distinct masses and decay widths, assuming CPT-invariant diagonal elements.

### 9.12. Meson oscillation frequency

In the limit of negligible width difference and CP violation in mixing:

$$
P(P^0\to\bar P^0;t)=e^{-\Gamma t}\sin^2(\Delta m\,t/2)
$$

$$
P(P^0\to P^0;t)=e^{-\Gamma t}\cos^2(\Delta m\,t/2)
$$

**In plain language:** The mass difference between propagation eigenstates controls the oscillation frequency. The overall exponential is the survival probability against decay.

### 9.13. Mixing-induced CP asymmetry

For a common final state f, with negligible width difference and |q/p| = 1:

$$
\lambda_f=\frac{q}{p}\frac{\bar A_f}{A_f}
$$

$$
C_f=\frac{1-|\lambda_f|^2}{1+|\lambda_f|^2}
$$

$$
S_f=\frac{2\,\mathrm{Im}(\lambda_f)}{1+|\lambda_f|^2}
$$

$$
A_{\mathrm{CP}}(t)=S_f\sin(\Delta m\,t)-C_f\cos(\Delta m\,t)
$$

**In plain language:** Mixing can interfere with direct decay to the same final state. The resulting time-dependent asymmetry provides sensitivity to CP-violating phases, with sign conventions tied to the initial flavor and eigenstate definitions.

## 10. Neutrino physics

### 10.1. Neutrino flavor and mass eigenstates

$$
|\nu_{\alpha}\rangle=\sum_{i=1}^{3}U_{\alpha i}^{\ast}|\nu_i\rangle
$$

$$
UU^{\dagger}=I
$$

**In plain language:** Neutrinos produced or detected through weak interactions have a definite flavor. They are coherent superpositions of mass eigenstates connected by the PMNS mixing matrix.

### 10.2. Neutrino mass-squared differences

$$
\Delta m_{ij}^2=m_i^2-m_j^2
$$

$$
\Delta m_{31}^2=\Delta m_{32}^2+\Delta m_{21}^2
$$

**In plain language:** Oscillation experiments measure differences of squared neutrino masses rather than the absolute masses themselves. Only two differences are independent for three mass eigenstates.

### 10.3. PMNS parametrization

Using real rotation matrices R_ij in the indicated planes and a complex phase in the 1-3 rotation:

$$
U=R_{23}U_{13}(\delta)R_{12}P_M
$$

$$
(U_{13})_{13}=\sin\theta_{13}e^{-i\delta}
$$

$$
P_M=\mathrm{diag}(1,e^{i\alpha_{21}/2},e^{i\alpha_{31}/2})
$$

**In plain language:** Three mixing angles and one Dirac CP phase govern three-flavor oscillations. Two extra phases may exist for Majorana neutrinos, but cancel from ordinary oscillation probabilities; set them to zero for Dirac neutrinos.

### 10.4. Neutrino oscillation amplitude in vacuum

In the relativistic approximation with coherent production and detection:

$$
\mathcal{A}_{\alpha\to\beta}=\sum_iU_{\beta i}U_{\alpha i}^{\ast}e^{-im_i^2L/(2E)}
$$

$$
P_{\alpha\to\beta}=|\mathcal{A}_{\alpha\to\beta}|^2
$$

**In plain language:** Different mass eigenstates acquire different phases as the neutrino propagates. Their interference changes the probability of detecting each flavor.

### 10.5. Three-flavor oscillation probability

With the following interference coefficients and oscillation phases:

$$
X_{ij}^{\alpha\beta}=U_{\alpha i}^{\ast}U_{\beta i}U_{\alpha j}U_{\beta j}^{\ast}
$$

$$
\Delta_{ij}=\frac{\Delta m_{ij}^2L}{4E}
$$

$$
P_{\alpha\to\beta}=\delta_{\alpha\beta}-4\sum_{i>j}\mathrm{Re}(X_{ij}^{\alpha\beta})\sin^2\Delta_{ij}+2\sum_{i>j}\mathrm{Im}(X_{ij}^{\alpha\beta})\sin(2\Delta_{ij})
$$

**In plain language:** Three-flavor oscillations contain contributions from each mass-squared splitting and may exhibit CP violation through complex mixing coefficients.

### 10.6. Two-flavor oscillation approximation

$$
P_{\alpha\to\beta}=\sin^2(2\theta)\sin^2(\frac{\Delta m^2L}{4E})\quad(\alpha\ne\beta)
$$

$$
P_{\alpha\to\alpha}=1-P_{\alpha\to\beta}
$$

**In plain language:** The oscillation amplitude is set by the mixing angle and the oscillation period by the mass-squared difference and the ratio of distance to energy.

### 10.7. Oscillation phase in practical units

$$
\frac{\Delta m^2L}{4E}\simeq1.267\frac{\Delta m^2[\mathrm{eV}^2]\,L[\mathrm{km}]}{E[\mathrm{GeV}]}
$$

$$
L_{\mathrm{osc}}=\frac{4\pi E}{|\Delta m^2|}
$$

**In plain language:** This conversion allows an experimental baseline and beam energy to be chosen for a particular oscillation scale. The oscillation length is the distance over which the probability repeats.

### 10.8. Neutrino CP violation

In vacuum, antineutrino oscillations are obtained by replacing U by U*.

$$
J_{\nu}=\mathrm{Im}(U_{e1}U_{\mu2}U_{e2}^{\ast}U_{\mu1}^{\ast})
$$

$$
J_{\nu}=c_{12}s_{12}c_{23}s_{23}c_{13}^2s_{13}\sin\delta
$$

$$
P_{\alpha\to\beta}-P_{\bar\alpha\to\bar\beta}=4\sum_{i>j}\mathrm{Im}(X_{ij}^{\alpha\beta})\sin(2\Delta_{ij})
$$

**In plain language:** A complex phase in the lepton mixing matrix can make neutrinos and antineutrinos oscillate differently even in vacuum. Matter effects must be separated from intrinsic CP violation.

### 10.9. Neutrino propagation in matter

In ordinary unpolarized matter, up to a common neutral-current term for three active flavors:

$$
i\frac{d}{dx}\nu_f=H_f\nu_f
$$

$$
H_f=\frac{1}{2E}U\,\mathrm{diag}(m_1^2,m_2^2,m_3^2)U^{\dagger}+\mathrm{diag}(V_e,0,0)
$$

$$
V_e=\sqrt{2}G_Fn_e
$$

**In plain language:** Coherent forward weak scattering on electrons changes the effective propagation Hamiltonian. For antineutrinos the matter potential reverses sign and the mixing matrix is complex conjugated.

### 10.10. MSW effect and resonance

For two flavors in matter of constant electron density:

$$
A=2EV_e
$$

$$
\sin^2(2\theta_m)=\frac{(\Delta m^2\sin2\theta)^2}{(\Delta m^2\cos2\theta-A)^2+(\Delta m^2\sin2\theta)^2}
$$

$$
A_{\mathrm{res}}=\Delta m^2\cos2\theta
$$

**In plain language:** Matter can enhance flavor conversion by changing the effective mixing angle. The resonance is reached when the matter contribution balances the appropriate vacuum mass term.

### 10.11. Dirac neutrino mass

A gauge-singlet right-handed neutrino extends the minimal Standard Model:

$$
\mathcal{L}_{Y,\nu}=-\bar L_LY_{\nu}\widetilde H\nu_R+\mathrm{h.c.}
$$

$$
M_D=\frac{vY_{\nu}}{\sqrt{2}}
$$

**In plain language:** Neutrinos could acquire Dirac masses through Higgs Yukawa interactions if right-handed neutrino fields exist. This possibility is not established by oscillation data alone.

### 10.12. Majorana mass

For a neutral left-handed field, in the low-energy theory after electroweak symmetry breaking:

$$
\mathcal{L}_M=-\frac{1}{2}m_M\overline{\nu_L^c}\nu_L+\mathrm{h.c.}
$$

**In plain language:** A Majorana mass couples a neutral fermion to its charge conjugate and violates lepton number by two units. Whether neutrinos are Majorana or Dirac particles is experimentally unresolved.

### 10.13. Type-I seesaw mechanism

With heavy singlet Majorana mass matrix M_R and Dirac mass matrix M_D, in a basis and convention where the light mass matrix is symmetric:

$$
M_{\nu,\mathrm{light}}\simeq-M_DM_R^{-1}M_D^T
$$

**In plain language:** If heavy Majorana neutrino states exist, mixing with them can naturally suppress the light neutrino masses when the heavy mass scale is much larger than the Dirac mass scale.

### 10.14. Weinberg dimension-five operator

Gauge-invariant effective operator, with symmetric flavor coefficients C and a heavy scale Lambda:

$$
\mathcal{L}_5=-\frac{C_{\alpha\beta}}{2\Lambda}(\overline{L_{\alpha}^c}\widetilde H^{\ast})(\widetilde H^{\dagger}L_{\beta})+\mathrm{h.c.}
$$

$$
(M_{\nu})_{\alpha\beta}=\frac{C_{\alpha\beta}v^2}{2\Lambda}
$$

**In plain language:** This operator generates Majorana neutrino masses after electroweak symmetry breaking. Its suppression by a high energy scale offers a model-independent effective description of one possible mass origin.

### 10.15. Effective beta-decay neutrino mass

$$
m_{\beta}^2=\sum_i|U_{ei}|^2m_i^2
$$

**In plain language:** When the individual neutrino masses cannot be resolved, the electron spectrum near a beta-decay endpoint constrains this mixing-weighted combination of squared masses.

### 10.16. Neutrinoless double-beta decay

For the light-Majorana-neutrino exchange mechanism:

$$
m_{\beta\beta}=\left|\sum_iU_{ei}^2m_i\right|
$$

$$
(T_{1/2}^{0\nu})^{-1}=G_{0\nu}g_A^4|M_{0\nu}|^2\frac{|m_{\beta\beta}|^2}{m_e^2}
$$

**In plain language:** Such a decay would violate lepton number. Under the assumed mechanism its inverse half-life depends on an effective Majorana mass, a phase-space factor and a nuclear matrix element. Other mechanisms could also contribute.

### 10.17. Coherent elastic neutrino-nucleus scattering

For low-energy neutrinos scattering on a spin-zero nucleus, at leading order in E_nu/M:

$$
Q_W=N-(1-4\sin^2\theta_W)Z
$$

$$
\frac{d\sigma}{dT}\simeq\frac{G_F^2M}{4\pi}Q_W^2(1-\frac{MT}{2E_{\nu}^2})|F(Q^2)|^2
$$

$$
Q^2\simeq2MT
$$

**In plain language:** A low-momentum-transfer neutrino can scatter coherently off an entire nucleus. The weak charge is approximately its neutron number, yielding a relatively enhanced recoil signal.

### 10.18. Inverse beta decay threshold

For electron antineutrino capture on a proton at rest:

$$
\bar\nu_e+p\to n+e^+
$$

$$
E_{\nu,\mathrm{thr}}=\frac{(m_n+m_e)^2-m_p^2}{2m_p}
$$

**In plain language:** A minimum energy is required to produce a neutron and positron. This kinematic threshold is fundamental to reactor antineutrino detection.

## 11. Scattering, phase space and particle decays

### 11.1. Lorentz-invariant phase space

$$
d\Phi_n=(2\pi)^4\delta^{(4)}(P-\sum_{i=1}^np_i)\prod_{i=1}^n\frac{d^3p_i}{(2\pi)^3\,2E_i}
$$

**In plain language:** Phase space counts the allowed outgoing momenta for a reaction while enforcing energy-momentum conservation in a Lorentz-invariant way.

### 11.2. General scattering cross section

For two incoming particles; average over unobserved initial spin and color and sum final states. Include symmetry factors for identical final particles when needed.

$$
d\sigma=\frac{\overline{|\mathcal{M}|^2}}{4\sqrt{(p_1\cdot p_2)^2-m_1^2m_2^2}}d\Phi_n
$$

**In plain language:** The differential cross section is the squared invariant transition amplitude multiplied by final-state phase space and divided by the invariant incident flux.

### 11.3. Two-body center-of-momentum cross section

$$
\frac{d\sigma}{d\Omega}=\frac{1}{64\pi^2s}\frac{|\mathbf{p}_f|}{|\mathbf{p}_i|}\overline{|\mathcal{M}|^2}
$$

**In plain language:** For two distinct outgoing particles, the angular probability of scattering follows directly from the squared invariant amplitude and the ratio of outgoing to incoming momenta.

### 11.4. Differential cross section in momentum transfer

For a two-to-two reaction with azimuthal symmetry and distinct outgoing particles:

$$
\frac{d\sigma}{dt}=\frac{\overline{|\mathcal{M}|^2}}{16\pi\lambda(s,m_1^2,m_2^2)}
$$

**In plain language:** The distribution in invariant momentum transfer quantifies the probability of scattering at different angles or momentum exchanges.

### 11.5. Partial-wave amplitude and unitarity

For elastic scattering of distinguishable spinless particles, using S_l = 1+2i a_l:

$$
a_{\ell}=e^{i\delta_{\ell}}\sin\delta_{\ell}
$$

$$
\mathrm{Im}(a_{\ell})=|a_{\ell}|^2
$$

$$
\sigma_{\mathrm{el}}=\frac{4\pi}{k^2}\sum_{\ell=0}^{\infty}(2\ell+1)|a_{\ell}|^2
$$

**In plain language:** Unitarity bounds the strength of each elastic angular-momentum channel. Opening inelastic channels changes the equality to an inequality for the elastic amplitude.

### 11.6. General decay rate

For a parent of mass M in its rest frame:

$$
d\Gamma=\frac{1}{2M}\overline{|\mathcal{M}_{\mathrm{decay}}|^2}\,d\Phi_n
$$

**In plain language:** A particle's partial decay width depends on the transition amplitude to the daughters and their available phase space.

### 11.7. Two-body decay width

For distinguishable daughter particles; integrate or average spin-summed squared amplitude over directions:

$$
\Gamma_{1\to2}=\frac{|\mathbf{p}|}{8\pi M^2}\langle\overline{|\mathcal{M}|^2}\rangle_{\Omega}
$$

$$
|\mathbf{p}|=\frac{\sqrt{\lambda(M^2,m_1^2,m_2^2)}}{2M}
$$

**In plain language:** A two-body decay width is especially simple because daughter momentum is fixed by the masses. A factor of one-half is required when the two final particles are identical and the amplitude and phase space otherwise count both orderings.

### 11.8. Dalitz plot

For a spinless parent with three distinguishable daughters:

$$
s_{ij}=(p_i+p_j)^2
$$

$$
s_{12}+s_{13}+s_{23}=M^2+m_1^2+m_2^2+m_3^2
$$

$$
\frac{d^2\Gamma}{ds_{12}ds_{23}}=\frac{|\mathcal{M}|^2}{256\pi^3M^3}
$$

**In plain language:** A Dalitz plot displays the density of three-body decays as a function of two invariant masses squared. Resonances and interference create recognizable structures within its kinematically allowed region.

### 11.9. Partial widths and branching ratios

$$
\Gamma_{\mathrm{tot}}=\sum_f\Gamma_f
$$

$$
\mathrm{BR}_f=\frac{\Gamma_f}{\Gamma_{\mathrm{tot}}}
$$

$$
\sum_f\mathrm{BR}_f=1
$$

**In plain language:** An unstable particle can decay through several channels. Its total decay width is their sum, and each branching ratio gives the probability of a particular final state.

### 11.10. Lifetime and decay length

Rest-frame lifetime and exponential decay approximation:

$$
\tau=\frac{1}{\Gamma_{\mathrm{tot}}}
$$

$$
P_{\mathrm{surv}}(t_{\mathrm{rest}})=e^{-t_{\mathrm{rest}}/\tau}
$$

$$
\overline L=\beta\gamma c\tau
$$

**In plain language:** An unstable particle survives with an approximately exponential probability. Its average laboratory flight distance is increased by relativistic time dilation. In SI units the lifetime is hbar divided by the energy width.

### 11.11. Breit-Wigner resonance

For an isolated resonance with a nearly constant width:

$$
|\mathcal{M}_{\mathrm{res}}|^2\propto\frac{1}{(s-M^2)^2+M^2\Gamma^2}
$$

$$
s_{\mathrm{pole}}\simeq M^2-iM\Gamma
$$

**In plain language:** An unstable intermediate particle produces an enhancement near its mass. The width reflects its lifetime and spreads the resonance over a range of invariant masses.

### 11.12. Narrow-width approximation

For Gamma much smaller than M and slowly varying external factors:

$$
\frac{1}{(s-M^2)^2+M^2\Gamma^2}\longrightarrow\frac{\pi}{M\Gamma}\delta(s-M^2)
$$

**In plain language:** A sufficiently narrow resonance behaves approximately like an on-shell particle. Its production and decay can then be factorized, unless interference or kinematic cuts invalidate the approximation.

### 11.13. Decay angular distribution

Illustrative two-body decay of an unpolarized spin-zero parent:

$$
\frac{d\Gamma}{d\Omega}=\frac{\Gamma}{4\pi}
$$

**In plain language:** An unpolarized scalar particle has no preferred spatial axis in its rest frame, so its two-body decay directions are isotropic.

### 11.14. Crossing symmetry

Schematic analytic continuation, with the appropriate spinor and quantum-number replacements:

$$
\mathcal{M}_{a+b\to c+d}(s,t,u)\longleftrightarrow\mathcal{M}_{a+\bar c\to\bar b+d}(t,s,u)
$$

**In plain language:** Relativistic quantum field theory relates processes obtained by exchanging an incoming particle with an outgoing antiparticle, after analytic continuation to the crossed physical region.

### 11.15. Infrared-safe inclusive observables

Schematically, for an infrared-safe observable at next-to-leading order:

$$
\sigma_{\mathrm{NLO}}=\int d\Phi_n(B+V)+\int d\Phi_{n+1}R
$$

**In plain language:** The Born, virtual and real-emission contributions must be combined with a consistent infrared subtraction or slicing procedure. Unphysical soft and collinear divergences cancel or factorize into PDFs for sufficiently inclusive observables.

## 12. Collider physics and particle detection

### 12.1. Instantaneous luminosity

For two head-on, identical Gaussian transverse beams without crossing-angle or hourglass corrections:

$$
\mathcal{L}=\frac{f_{\mathrm{rev}}n_bN_1N_2}{4\pi\sigma_x\sigma_y}
$$

**In plain language:** Luminosity measures the density of encounters between the two particle beams per area and time. More intense, tightly focused beams produce more collisions.

### 12.2. Event yields

$$
\mathcal{L}_{\mathrm{int}}=\int\mathcal{L}(t)dt
$$

$$
N_{\mathrm{produced}}=\sigma\mathcal{L}_{\mathrm{int}}
$$

$$
N_{\mathrm{selected}}=\sigma\mathcal{L}_{\mathrm{int}}\mathrm{BR}\,A\epsilon
$$

**In plain language:** The expected number of events is proportional to the cross section and accumulated luminosity. Branching ratio, geometric and kinematic acceptance, and detection efficiency determine how many are actually selected.

### 12.3. Cross-section measurement

$$
\sigma=\frac{N_{\mathrm{obs}}-N_{\mathrm{bkg}}}{\mathcal{L}_{\mathrm{int}}A\epsilon\,\mathrm{BR}}
$$

**In plain language:** A measured event count is corrected for background, luminosity, acceptance, efficiency and the observed decay branching fraction to infer the underlying production cross section.

### 12.4. Partonic center-of-momentum energy

In the collinear approximation for hadron-hadron scattering:

$$
\hat{s}=x_1x_2s
$$

$$
y_X=\frac{1}{2}\ln\frac{x_1}{x_2}
$$

**In plain language:** Only fractions of the colliding hadrons' momenta participate in an individual hard parton collision. The second equation gives the rapidity of the entire partonic final state.

### 12.5. Missing transverse momentum

$$
\mathbf{p}_T^{\mathrm{miss}}=-\sum_{\mathrm{reconstructed}\ i}\mathbf{p}_{T,i}
$$

$$
E_T^{\mathrm{miss}}=|\mathbf{p}_T^{\mathrm{miss}}|
$$

**In plain language:** Because the colliding beams have negligible net transverse momentum in the idealized case, an imbalance can reveal invisible particles such as neutrinos. Detector imperfections can also cause apparent missing momentum.

### 12.6. Jet clustering — anti-k_t algorithm

$$
d_{ij}=\min(p_{T,i}^{-2},p_{T,j}^{-2})\frac{\Delta R_{ij}^2}{R^2}
$$

$$
d_{iB}=p_{T,i}^{-2}
$$

**In plain language:** The anti-k_t algorithm groups nearby detected particles into jets using their transverse momenta and angular separations. It iteratively merges the closest pair or declares a jet when a beam distance is smallest.

### 12.7. Jet mass and scalar transverse energy

$$
m_J^2=(\sum_{i\in J}p_i)^2
$$

$$
H_T=\sum_{\mathrm{selected\ jets}}p_{T,j}
$$

**In plain language:** Jet mass describes the invariant mass of particles clustered into one jet. H_T measures the total transverse activity in a selected jet collection.

### 12.8. Charged-particle curvature in a magnetic field

With p_T in GeV/c, B in teslas and radius R in meters:

$$
p_T=0.299792458\,|Q|BR
$$

**In plain language:** Charged particles bend in a magnetic field. The curvature of their tracks reveals their transverse momentum and, from the direction of curvature, the sign of their electric charge.

### 12.9. Time-of-flight identification

In natural units, or with consistent SI time and distance units when using beta = L/(ct):

$$
\beta=\frac{L}{t}
$$

$$
m=p\sqrt{\frac{1}{\beta^2}-1}
$$

**In plain language:** Combining a particle's measured momentum with its travel time over a known distance allows its mass to be estimated and helps distinguish particle species.

### 12.10. Bethe stopping power

Mean ionization loss of a heavy charged particle in matter, using standard detector units:

$$
-\left\langle\frac{dE}{dx}\right\rangle=Kz^2\frac{Z}{A}\frac{1}{\beta^2}[\frac{1}{2}\ln\frac{2m_e\beta^2\gamma^2T_{\mathrm{max}}}{I^2}-\beta^2-\frac{\delta}{2}]
$$

$$
T_{\mathrm{max}}=\frac{2m_e\beta^2\gamma^2}{1+2\gamma m_e/M+(m_e/M)^2}
$$

**In plain language:** Charged particles lose energy by ionizing detector material. The Bethe formula gives the mean mass stopping power when x is an areal density, with K, A and energies in consistent units. I is the mean excitation energy and delta the density correction; low-energy and electron-specific corrections are omitted.

### 12.11. Cherenkov radiation

$$
\cos\theta_C=\frac{1}{n(\omega)\beta}
$$

Radiation occurs in a transparent medium when $n(\omega)\beta>1$, with the refractive index evaluated at the photon frequency.

**In plain language:** When a charged particle travels faster than light's phase velocity in a medium, it emits a characteristic radiation cone. The angle can be used to determine the particle speed.

### 12.12. Calorimeter resolution

A common empirical form, with energy in the units used to define a and b:

$$
\frac{\sigma_E}{E}=\sqrt{\frac{a^2}{E}+\frac{b^2}{E^2}+c_0^2}
$$

**In plain language:** Calorimeter energy resolution has stochastic, electronic noise and constant contributions. Their sizes depend on the detector and calibration.

### 12.13. Displaced vertex and proper decay time

For a particle of known mass m with a measured flight distance L projected onto its momentum:

$$
t_{\mathrm{proper}}=\frac{Lm}{|\mathbf{p}|}
$$

**In plain language:** The distance between production and decay vertices, together with the reconstructed momentum, determines the particle's proper decay time in natural units.

### 12.14. Poisson likelihood for event counts

$$
P(n|\mu)=\frac{\mu^ne^{-\mu}}{n!}
$$

$$
\mathcal{L}(\mu_s,\theta)=\prod_i\frac{[\mu_ss_i(\theta)+b_i(\theta)]^{n_i}e^{-[\mu_ss_i(\theta)+b_i(\theta)]}}{n_i!}\,\mathcal{L}_{\mathrm{aux}}(\theta)
$$

**In plain language:** Event counts fluctuate statistically. A likelihood combines information across analysis bins to estimate the signal strength while accounting for background and nuisance parameters.

### 12.15. Approximate discovery significance

For expected signal s and exactly known positive background b, in the asymptotic Asimov counting approximation:

$$
Z_A=\sqrt{2[(s+b)\ln(1+s/b)-s]}
$$

$$
Z_A\simeq\frac{s}{\sqrt b}\qquad(s\ll b)
$$

**In plain language:** Discovery sensitivity compares an expected signal with background fluctuations. The simple ratio is only valid in a specific limit; small counts, uncertain backgrounds and searches over many hypotheses require more careful inference.

### 12.16. Profile likelihood ratio

$$
\lambda(\mu)=\frac{\mathcal{L}(\mu,\hat{\hat\theta}(\mu))}{\mathcal{L}(\hat\mu,\hat\theta)}
$$

$$
q_{\mu}=-2\ln\lambda(\mu)
$$

**In plain language:** Profiling nuisance parameters compares a specified signal hypothesis with the best-fitting hypothesis. Suitable one-sided and asymptotic or simulation-based test statistics are used to set limits or significance.

## 13. Effective theories and physics beyond the Standard Model

### 13.1. Effective field theory expansion

$$
\mathcal{L}_{\mathrm{EFT}}=\mathcal{L}_{\mathrm{SM}}+\sum_{d>4}\sum_i\frac{C_i^{(d)}}{\Lambda^{d-4}}O_i^{(d)}
$$

**In plain language:** Unknown heavy physics can produce small deviations from the Standard Model through higher-dimensional operators. The expansion is controlled when characteristic energies remain sufficiently below the heavy scale and the chosen power counting applies.

### 13.2. Effective operator running

Define the anomalous-dimension matrix gamma for Wilson coefficients:

$$
\mu\frac{dC_i}{d\mu}=\sum_j\gamma_{ij}C_j
$$

**In plain language:** Wilson coefficients change with renormalization scale and may mix with one another. Matching and running connect predictions made at different energy scales.

### 13.3. Proton decay from higher-dimensional operators

Dimensional estimate for a baryon-number-violating dimension-six interaction:

$$
\Gamma_p\sim\frac{|C|^2m_p^5}{\Lambda^4}
$$

**In plain language:** Some theories extending the Standard Model permit proton decay through interactions suppressed by a very high energy scale. Actual lifetimes require hadronic matrix elements, flavor factors and renormalization. Proton decay has not been established.

### 13.4. Electroweak sphaleron selection rule

For a unit change in SU(2) topological winding number:

$$
\Delta B=\Delta L=N_{\mathrm{gen}}\Delta N_{\mathrm{CS}}
$$

$$
\Delta(B-L)=0
$$

**In plain language:** Nonperturbative electroweak processes can violate baryon and lepton number together while preserving their difference. They can be important at high temperatures and are very strongly suppressed at ordinary low energies.

### 13.5. Axion coupling

A representative effective interaction for a hypothetical QCD axion a, with normalization defining the decay scale f_a:

$$
\mathcal{L}_{agg}=\frac{\alpha_s}{8\pi}\frac{a}{f_a}G_{\mu\nu}^a\widetilde G^{a\mu\nu}
$$

$$
\mathcal{L}_{a\gamma\gamma}=-\frac{g_{a\gamma}}{4}aF_{\mu\nu}\widetilde F^{\mu\nu}
$$

**In plain language:** A QCD axion is a proposed dynamical solution to the strong CP problem; axions or axion-like particles may also couple to photons. Their existence has not been confirmed.

### 13.6. Thermal dark-matter freeze-out

For a stable self-conjugate species in an expanding universe under the standard thermal-annihilation assumptions:

$$
\frac{dn_{\chi}}{dt}+3Hn_{\chi}=-\langle\sigma v\rangle(n_{\chi}^2-n_{\chi,\mathrm{eq}}^2)
$$

**In plain language:** If a dark-matter species was once in thermal equilibrium, cosmic expansion and annihilation compete to determine the surviving abundance. This describes one candidate production mechanism, not a confirmed particle identity.

### 13.7. Dark matter elastic recoil

For nonrelativistic elastic scattering on a stationary nucleus of mass M:

$$
\mu_{\chi N}=\frac{m_{\chi}M}{m_{\chi}+M}
$$

$$
E_{R,\mathrm{max}}=\frac{2\mu_{\chi N}^2v^2}{M}
$$

**In plain language:** A hypothetical dark-matter particle can transfer kinetic energy to a nucleus. The maximum recoil depends on the masses and incoming speed.

### 13.8. Grand unification running

With a common normalization of all gauge generators, at one-loop order and within a fixed particle-content regime:

$$
\alpha_i^{-1}(\mu)=\alpha_i^{-1}(\mu_0)-\frac{b_i}{2\pi}\ln\frac{\mu}{\mu_0}
$$

$$
\mu\frac{dg_i}{d\mu}=\frac{b_i}{16\pi^2}g_i^3
$$

**In plain language:** Grand unified models explore whether the strong, weak and hypercharge couplings approach a common value at a high energy scale. Such unification is model-dependent and has not been experimentally demonstrated.

### 13.9. Supersymmetry algebra

Minimal four-dimensional supersymmetry, without central charges:

$$
\{Q_{\alpha},\bar Q_{\dot\beta}\}=2\sigma^{\mu}_{\alpha\dot\beta}P_{\mu}
$$

$$
\{Q_{\alpha},Q_{\beta}\}=0
$$

**In plain language:** Supersymmetry is a proposed extension of spacetime symmetry relating bosonic and fermionic degrees of freedom. No superpartner has been experimentally established.

### 13.10. Heavy mediator contact interaction

At momentum transfer much smaller than a hypothetical mediator mass M:

$$
\frac{g_1g_2}{q^2-M^2}\simeq-\frac{g_1g_2}{M^2}
$$

**In plain language:** An unresolved heavy exchanged particle can mimic a local contact interaction. Searches for such deviations constrain combinations of mediator masses and couplings, rather than necessarily discovering a new particle directly.

## References and further reading

- Particle Data Group, [Review of Particle Physics (2024 and updates)](https://pdg.lbl.gov/).
- Particle Data Group, [Electroweak Model and Constraints on New Physics](https://pdg.lbl.gov/2025/reviews/rpp2025-rev-standard-model.pdf).
- Particle Data Group, [Quantum Chromodynamics](https://pdg.lbl.gov/2022/reviews/rpp2022-rev-qcd.pdf).
- Particle Data Group, [Neutrino Masses, Mixing, and Oscillations](https://pdg.lbl.gov/2024/reviews/rpp2024-rev-neutrino-mixing.pdf).
- David Tong, University of Cambridge, [The Standard Model](https://davidtong.org/teaching/standard-model/).
- David Tong, University of Cambridge, [Particle Physics](https://davidtong.org/teaching/particle-physics/).
- David Tong, University of Cambridge, [Quantum Field Theory](https://www.damtp.cam.ac.uk/user/tong/qft.htm).

This reference is a broad selection of fundamental and widely used equations, not an exhaustive catalog of every specialized scattering channel, perturbative correction, experimental technique or model beyond the Standard Model.
