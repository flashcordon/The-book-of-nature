# The main equations of black hole physics and astrophysics

Black holes are regions of spacetime whose geometry prevents signals inside an event horizon from reaching distant observers. Their physics combines general relativity, quantum field theory in curved spacetime, thermodynamics, fluid dynamics and plasma physics. Their astrophysics includes formation, accretion, jets, tidal disruption events, electromagnetic observations and gravitational-wave emission.

This reference presents the main equations and theoretical models in these domains. Each is accompanied by a plain-language explanation, with its assumptions and range of validity made explicit. It is a structured reference rather than an exhaustive catalog of every black hole model.

**Conventions:** SI units are used unless otherwise stated. The spacetime signature is $(-,+,+,+)$. The black hole mass is $M$, angular momentum is $J$, and electric charge is $Q$. Define the gravitational radius $r_g=GM/c^2$, the Kerr spin length $a=J/(Mc)$, and the dimensionless spin $\chi=a/r_g=cJ/(GM^2)$. The symbol $a$ in this document denotes black hole spin length, not the cosmological scale factor. The angle $\theta$ is measured from the spin axis.

## 1. General relativistic foundations

### 1.1. Spacetime metric

$$
ds^2=g_{\mu\nu}\,dx^\mu dx^\nu
$$

**In plain language:** The metric describes the geometry of spacetime. It determines the intervals between events, the passage of time, the motion of freely falling objects and the trajectories of light.

### 1.2. Einstein field equations

$$
R_{\mu\nu}-\frac12Rg_{\mu\nu}+\Lambda g_{\mu\nu}
=\frac{8\pi G}{c^4}T_{\mu\nu}
$$

**In plain language:** Matter, radiation and other forms of energy determine the curvature of spacetime. The resulting geometry determines how objects and light move. For the standard isolated black hole solutions in this reference, the cosmological constant is set to zero unless otherwise specified.

### 1.3. Vacuum Einstein field equations

**For a region with no matter or electromagnetic stress-energy, and $\Lambda=0$:**

$$
R_{\mu\nu}=0
$$

**In plain language:** Spacetime can remain curved even in a region containing no local matter. The exterior of an isolated uncharged black hole is a vacuum solution of Einstein's equations.

### 1.4. Geodesic equation

$$
\frac{d^2x^\mu}{d\lambda^2}
+\Gamma^\mu_{\alpha\beta}
\frac{dx^\alpha}{d\lambda}
\frac{dx^\beta}{d\lambda}=0
$$

**In plain language:** Freely falling objects and light follow trajectories governed by spacetime curvature. The parameter $\lambda$ can be proper time for a massive freely falling object or an affine parameter for a light ray.

### 1.5. Geodesic deviation and tidal gravity

**With curvature sign convention defined by $R^\mu{}_{\nu\alpha\beta}
=\partial_\alpha\Gamma^\mu_{\beta\nu}-\partial_\beta\Gamma^\mu_{\alpha\nu}+\cdots$:**

$$
\frac{D^2\xi^\mu}{D\tau^2}
=-R^\mu{}_{\alpha\nu\beta}u^\alpha\xi^\nu u^\beta
$$

**In plain language:** Neighboring freely falling particles can accelerate relative to each other because spacetime is curved. This relative acceleration is the relativistic description of tidal forces.

### 1.6. Event horizon

**For an asymptotically flat spacetime, where future null infinity is $\mathcal I^+$:**

$$
\mathcal H^+=\partial J^-(\mathcal I^+)
$$

**In plain language:** The event horizon is the boundary separating events that can send a light signal to arbitrarily distant future observers from events that cannot. It is a global causal boundary, not a material surface.

### 1.7. Marginally outer trapped surfaces

$$
\theta_{\mathrm{out}}=0,
\qquad \theta_{\mathrm{in}}\lt0
$$

**In plain language:** On a marginally outer trapped surface, outward-directed bundles of light rays have zero instantaneous expansion, while inward-directed bundles converge. Such surfaces are used to locate apparent horizons on spatial slices in dynamical simulations. An apparent horizon need not coincide with the event horizon.

### 1.8. Null Raychaudhuri equation

**For an affinely parametrized, hypersurface-orthogonal null congruence in four spacetime dimensions, with tangent $k^\mu$ and expansion $\vartheta$:**

$$
\frac{d\vartheta}{d\lambda}
=-\frac12\vartheta^2-\sigma_{\mu\nu}\sigma^{\mu\nu}
-R_{\mu\nu}k^\mu k^\nu
$$

**In plain language:** The expansion of a bundle of light rays is reduced by its own convergence, shear and the gravitational focusing arising from curvature. Under the null convergence condition, these terms cannot increase the expansion. This equation is central to understanding trapped surfaces, gravitational collapse and classical horizon-area results.

## 2. Schwarzschild black holes

The Schwarzschild solution describes an isolated, spherical, nonrotating and electrically neutral black hole.

### 2.1. Gravitational radius and Schwarzschild radius

$$
r_g=\frac{GM}{c^2}
$$

$$
r_s=2r_g=\frac{2GM}{c^2}
$$

**In plain language:** The gravitational radius sets the characteristic size associated with a mass. The Schwarzschild radius is twice this value and is the event-horizon areal radius for a Schwarzschild black hole.

### 2.2. Schwarzschild metric

$$
f(r)=1-\frac{2r_g}{r}
$$

$$
ds^2=-f(r)c^2dt^2+\frac{dr^2}{f(r)}
+r^2(d\theta^2+\sin^2\theta\,d\varphi^2)
$$

**In plain language:** This metric describes the spacetime geometry outside and, with the appropriate interpretation of its coordinates, inside an ideal nonrotating uncharged black hole. Its Schwarzschild coordinates become singular at the horizon, although the physical curvature there remains finite.

### 2.3. Gravitational time dilation

**For a static clock at radius $r>r_s$, with Schwarzschild time normalized at infinity:**

$$
d\tau=\sqrt{1-\frac{2r_g}{r}}\,dt
$$

**In plain language:** A clock held stationary closer to a Schwarzschild black hole runs more slowly relative to a clock at infinity. A stationary observer requires increasing acceleration as the horizon is approached. No static timelike observer exists at or inside the horizon.

### 2.4. Gravitational redshift

**For light emitted by a static source at radius $r$ and received by a static observer at infinity:**

$$
\frac{\nu_\infty}{\nu_{\mathrm{em}}}
=\sqrt{1-\frac{2r_g}{r}}
$$

$$
1+z_{\mathrm{grav}}
=\left(1-\frac{2r_g}{r}\right)^{-1/2}
$$

**In plain language:** Light emitted from deep in a gravitational field reaches a distant observer at a lower frequency. The static-source formula predicts an unbounded redshift as the emission radius approaches the horizon.

### 2.5. Proper acceleration of a static observer

$$
a_{\mathrm{stat}}(r)=
\frac{GM}{r^2\sqrt{1-2r_g/r}}
$$

**In plain language:** An observer trying to remain at a fixed radius must accelerate outward to resist gravity. The required proper acceleration becomes arbitrarily large as the horizon is approached.

### 2.6. Schwarzschild surface gravity

$$
\kappa=\frac{c^4}{4GM}
=\frac{c^2}{4r_g}
$$

**In plain language:** Surface gravity is the redshifted acceleration scale associated with the black hole horizon, normalized relative to infinity. Unlike the local acceleration required to hover just outside the horizon, it remains finite for a nonextremal stationary black hole.

### 2.7. Kretschmann curvature invariant

$$
\mathcal K=R_{\mu\nu\rho\sigma}R^{\mu\nu\rho\sigma}
=\frac{48G^2M^2}{c^4r^6}
$$

**In plain language:** This scalar measures the strength of spacetime curvature independently of coordinates. It is finite at the Schwarzschild horizon and diverges when $r$ approaches zero in the classical Schwarzschild solution.

### 2.8. Radial and transverse tidal accelerations

**For neighboring freely falling particles in a radially falling local orthonormal frame:**

$$
\frac{d^2\xi_{\hat r}}{d\tau^2}
=\frac{2GM}{r^3}\xi_{\hat r}
$$

$$
\frac{d^2\xi_{\hat\theta}}{d\tau^2}
=-\frac{GM}{r^3}\xi_{\hat\theta},
\qquad
\frac{d^2\xi_{\hat\varphi}}{d\tau^2}
=-\frac{GM}{r^3}\xi_{\hat\varphi}
$$

**In plain language:** Tidal gravity stretches an infalling object radially and compresses it in transverse directions. These effects grow rapidly at smaller radii. At the horizon itself, the tidal acceleration per unit separation is weaker for more massive Schwarzschild black holes.

### 2.9. Tortoise coordinate and Eddington–Finkelstein metric

**Define the radial tortoise coordinate and an ingoing time coordinate:**

$$
r_{\mathrm{tort}}=
r+2r_g\ln\left|\frac{r}{2r_g}-1\right|
$$

$$
v=t+\frac{r_{\mathrm{tort}}}{c}
$$

$$
ds^2=-f(r)c^2dv^2+2c\,dv\,dr
+r^2(d\theta^2+\sin^2\theta\,d\varphi^2)
$$

**In plain language:** Changing coordinates removes the apparent singularity of the Schwarzschild metric at the event horizon. These ingoing coordinates describe freely falling matter crossing the horizon without the coordinate breakdown that occurs in Schwarzschild time.

### 2.10. Radial outgoing light rays

**In the ingoing Eddington–Finkelstein coordinates:**

$$
\frac{dr}{dv}=\frac c2\left(1-\frac{2r_g}{r}\right)
$$

**In plain language:** Outward-directed radial light rays can move toward increasing radius outside the horizon, remain at the horizon along its null generators, and move toward decreasing radius inside it. Ingoing radial light rays follow the separate family $v=\mathrm{constant}$.

### 2.11. Proper time of radial infall from rest at infinity

**For a massive test particle released from rest at infinity:**

$$
\frac{dr}{d\tau}=-c\sqrt{\frac{2r_g}{r}}
$$

**From horizon crossing to the classical singularity:**

$$
\Delta\tau=\frac{4GM}{3c^3}
$$

**In plain language:** A freely falling observer reaches and crosses the horizon in finite proper time. For this particular radial trajectory, the observer reaches the classical singularity a further finite time later. Other infalling trajectories can have different proper infall times.

## 3. Rotating and charged black holes

### 3.1. Dimensionless spin parameter

$$
\chi=\frac{cJ}{GM^2}=\frac{a}{r_g}
$$

**In plain language:** The dimensionless spin measures a black hole's angular momentum relative to the maximum allowed by an uncharged Kerr solution. Its magnitude ranges from zero to one for a Kerr black hole with a horizon. The spin length $a$ has units of distance.

### 3.2. Reissner–Nordström metric

**For an isolated nonrotating black hole of electric charge $Q$:**

$$
r_Q^2=\frac{GQ^2}{4\pi\varepsilon_0c^4}
$$

$$
f_Q(r)=1-\frac{2r_g}{r}+\frac{r_Q^2}{r^2}
$$

$$
ds^2=-f_Q(r)c^2dt^2+\frac{dr^2}{f_Q(r)}
+r^2(d\theta^2+\sin^2\theta\,d\varphi^2)
$$

**In plain language:** Electrical charge changes the geometry of a spherical black hole. It contributes energy through the electromagnetic field and modifies the positions of its horizons. Large net electric charge is generally not expected to persist on astrophysical black holes surrounded by ordinary plasma.

### 3.3. Kerr metric

**For an isolated uncharged rotating black hole in Boyer–Lindquist coordinates:**

$$
\Sigma=r^2+a^2\cos^2\theta,
\qquad
\Delta=r^2-2r_gr+a^2
$$

$$
\begin{aligned}
ds^2={}&-\left(1-\frac{2r_gr}{\Sigma}\right)c^2dt^2
-\frac{4r_gar\sin^2\theta}{\Sigma}c\,dt\,d\varphi\\
&+\frac{\Sigma}{\Delta}dr^2+\Sigma d\theta^2\\
&+\left(r^2+a^2+\frac{2r_ga^2r\sin^2\theta}{\Sigma}\right)
\sin^2\theta\,d\varphi^2
\end{aligned}
$$

**In plain language:** The Kerr metric describes the spacetime of a rotating uncharged black hole. Rotation couples time and azimuthal motion, distorts the geometry and produces frame dragging. Boyer–Lindquist coordinates do not remain regular across the horizons.

### 3.4. Kerr–Newman metric

**For a rotating and electrically charged black hole, using the same $\Sigma$ and now:**

$$
\Delta_Q=r^2-2r_gr+a^2+r_Q^2
$$

$$
\begin{aligned}
ds^2={}&-\frac{\Delta_Q}{\Sigma}
(c\,dt-a\sin^2\theta\,d\varphi)^2\\
&+\frac{\Sigma}{\Delta_Q}dr^2+\Sigma d\theta^2\\
&+\frac{\sin^2\theta}{\Sigma}
[(r^2+a^2)d\varphi-a c\,dt]^2
\end{aligned}
$$

**In plain language:** The Kerr–Newman solution combines mass, angular momentum and electric charge in an asymptotically flat stationary black hole spacetime in Einstein–Maxwell theory. Its uncharged limit is Kerr, its nonrotating limit is Reissner–Nordström, and its uncharged nonrotating limit is Schwarzschild.

### 3.5. Horizons and extremality

**For the Kerr–Newman family:**

$$
r_\pm=r_g\pm\sqrt{r_g^2-a^2-r_Q^2}
$$

**Condition for horizons in this exact solution:**

$$
a^2+r_Q^2\leq r_g^2
$$

**In plain language:** The stationary Kerr–Newman solution can have an outer event horizon and an inner Cauchy horizon. In the extremal limit, these horizons coincide. If the spin and charge exceed the stated bound, this ideal mathematical solution has no horizon. The inner horizon of realistic perturbed black holes is expected to be unstable; these expressions describe the exact stationary geometry.

### 3.6. Ergosphere and stationary limit

**Outer stationary-limit surface of Kerr–Newman:**

$$
r_{\mathrm{stat}}(\theta)=r_g+
\sqrt{r_g^2-a^2\cos^2\theta-r_Q^2}
$$

**In plain language:** Outside the event horizon, a rotating black hole can have an ergoregion where no observer can remain at rest relative to infinity. Spacetime is dragged strongly enough that all timelike trajectories must have azimuthal motion in the direction of rotation. The ergoregion makes rotational-energy extraction possible.

### 3.7. Angular velocity of the horizon

$$
\Omega_H=\frac{ac}{r_+^2+a^2}
$$

**For an uncharged Kerr black hole:**

$$
\Omega_H=\frac{\chi c}{2r_g(1+\sqrt{1-\chi^2})}
$$

**In plain language:** The angular velocity of the horizon characterizes the rotation of its null generators as measured relative to asymptotic time. It determines important properties of particle motion, electromagnetic energy extraction and black hole thermodynamics.

### 3.8. Frame dragging

**For an uncharged Kerr black hole, the angular velocity of a zero-angular-momentum observer is:**

$$
\omega_{\mathrm{FD}}(r,\theta)=
-\frac{g_{t\varphi}}{g_{\varphi\varphi}}
=\frac{2cr_gar}
{(r^2+a^2)^2-a^2\Delta\sin^2\theta}
$$

**In the distant weak-field limit:**

$$
\omega_{\mathrm{FD}}\simeq\frac{2GJ}{c^2r^3}
$$

**In plain language:** A rotating black hole drags local inertial frames around its spin axis. An observer with zero conserved angular momentum can still rotate relative to infinity. The frame-dragging effect decreases rapidly with distance.

### 3.9. Horizon area

$$
A_H=4\pi(r_+^2+a^2)
$$

**For Schwarzschild:**

$$
A_H=16\pi r_g^2
=\frac{16\pi G^2M^2}{c^4}
$$

**In plain language:** The black hole horizon has a finite geometrical area determined by its mass, spin and charge. This area plays a central role in black hole thermodynamics.

### 3.10. Electric potential of the horizon

**For Kerr–Newman, in a gauge with potential vanishing at infinity:**

$$
\Phi_H=\frac{Qr_+}{4\pi\varepsilon_0(r_+^2+a^2)}
$$

**In plain language:** The horizon has an electric potential relative to infinity. Adding or removing charge changes the black hole energy through the corresponding electrostatic contribution.

## 4. Orbital dynamics and the photon sphere

### 4.1. Effective potential for massive particles in Schwarzschild spacetime

**For equatorial geodesics, with dimensionless conserved energy per rest energy $\mathcal E$ and specific angular momentum in length units $\ell=L/(mc)$:**

$$
\frac1{c^2}\left(\frac{dr}{d\tau}\right)^2
=\mathcal E^2-V_{\mathrm{eff}}(r)
$$

$$
V_{\mathrm{eff}}(r)=
\left(1-\frac{2r_g}{r}\right)
\left(1+\frac{\ell^2}{r^2}\right)
$$

**In plain language:** A massive test particle's radial motion can be described by an effective potential containing both gravitational attraction and angular-momentum effects. Its extrema determine possible circular orbits.

### 4.2. Energy and angular momentum of a Schwarzschild circular orbit

**For a timelike circular orbit outside the photon sphere:**

$$
\mathcal E(r)=
\frac{1-2r_g/r}{\sqrt{1-3r_g/r}}
$$

$$
\ell(r)=\frac{\sqrt{r_gr}}{\sqrt{1-3r_g/r}}
$$

**In plain language:** An object's conserved orbital energy and angular momentum depend on its distance from the black hole. Unlike Newtonian gravity, general relativity permits unstable circular orbits close to the horizon.

### 4.3. Circular orbital angular frequency

**For circular Schwarzschild geodesics, measured using time at infinity:**

$$
\Omega_{\mathrm{orb}}=\sqrt{\frac{GM}{r^3}}
$$

$$
P_{\mathrm{orb}}=\frac{2\pi}{\Omega_{\mathrm{orb}}}
$$

**In plain language:** The orbital frequency increases as an orbit approaches the black hole. Although this coordinate-frequency expression matches Kepler's Newtonian formula, the orbit's energy, local velocity and stability differ in strong gravity.

### 4.4. Innermost stable circular orbit (ISCO)

**For Schwarzschild:**

$$
r_{\mathrm{ISCO}}=6r_g=\frac{6GM}{c^2}
$$

$$
\mathcal E_{\mathrm{ISCO}}=\sqrt{\frac89}
$$

$$
f_{\mathrm{ISCO}}=
\frac{c^3}{2\pi6^{3/2}GM}
$$

**In plain language:** The ISCO is the smallest radius at which a massive test particle can maintain a stable circular orbit, in the limiting sense of marginal stability. Inside it, circular orbits cease to be stable. It provides an important characteristic scale for thin accretion disks and gravitational-wave inspiral.

### 4.5. Marginally bound circular orbit

**For Schwarzschild:**

$$
r_{\mathrm{mb}}=4r_g,
\qquad
\mathcal E_{\mathrm{mb}}=1
$$

**In plain language:** The marginally bound circular orbit has the same conserved energy as a particle at rest at infinity. It is unstable and marks an important distinction between bound and unbound circular trajectories.

### 4.6. Photon effective potential

**For an equatorial null geodesic, with affine parameter $\lambda$ in length units and constants $\mathcal E_\gamma,\ell_\gamma$:**

$$
\left(\frac{dr}{d\lambda}\right)^2
=\mathcal E_\gamma^2-
\left(1-\frac{2r_g}{r}\right)\frac{\ell_\gamma^2}{r^2}
$$

$$
b=\frac{\ell_\gamma}{\mathcal E_\gamma}
$$

**In plain language:** A light ray's trajectory depends on its conserved energy and angular momentum through the impact parameter $b$. Gravitational attraction and angular momentum together determine whether a ray escapes, orbits temporarily or falls into the black hole.

### 4.7. Photon sphere and critical impact parameter

**For Schwarzschild:**

$$
r_{\mathrm{ph}}=3r_g
$$

$$
b_c=3\sqrt3\,r_g
$$

**In plain language:** At the photon sphere, light can follow unstable circular trajectories. A photon arriving from far away with an impact parameter smaller in magnitude than $b_c$ is captured in the Schwarzschild geometry. The critical impact parameter is not the same as the photon sphere's coordinate radius.

### 4.8. Kerr geodesics and the Carter constant

**For Kerr, let $x^0=ct$ and choose an affine parameter $\lambda$ in length units, with $\lambda=c\tau$ for massive particles. Define $\mathcal E$, $\ell$, $\mathcal Q$ and $\epsilon$, where $\epsilon=1$ for timelike geodesics and $\epsilon=0$ for null geodesics:**

$$
\mathcal P(r)=\mathcal E(r^2+a^2)-a\ell
$$

$$
\mathcal R(r)=\mathcal P^2
-\Delta\left[\epsilon r^2+(\ell-a\mathcal E)^2+\mathcal Q\right]
$$

$$
\Theta(\theta)=
\mathcal Q-\cos^2\theta
\left[
a^2(\epsilon-\mathcal E^2)+\frac{\ell^2}{\sin^2\theta}
\right]
$$

$$
\Sigma^2\left(\frac{dr}{d\lambda}\right)^2=\mathcal R(r),
\qquad
\Sigma^2\left(\frac{d\theta}{d\lambda}\right)^2=\Theta(\theta)
$$

$$
\Sigma\frac{dx^0}{d\lambda}
=-a(a\mathcal E\sin^2\theta-\ell)
+\frac{(r^2+a^2)\mathcal P}{\Delta}
$$

$$
\Sigma\frac{d\varphi}{d\lambda}
=-a\mathcal E+\frac{\ell}{\sin^2\theta}
+\frac{a\mathcal P}{\Delta}
$$

**In plain language:** Motion around a rotating black hole is more complicated than motion in spherical symmetry. Conservation of energy, axial angular momentum and the additional Carter constant allows the radial and polar motions to be separated and the time and angular trajectories to be calculated.

### 4.9. Equatorial orbital frequency in Kerr spacetime

**Choose the spin axis so that $\chi\geq0$. Let $x=r/r_g$, with $s=+1$ for prograde orbits and $s=-1$ for retrograde orbits:**

$$
\Omega_s=
s\frac{c^3}{GM}\frac1{x^{3/2}+s\chi}
$$

**In plain language:** The orbital frequency depends on whether the particle moves with or against the rotation of the black hole. Prograde and retrograde orbits experience different frame-dragging effects.

### 4.10. Energy and angular momentum of equatorial Kerr circular orbits

$$
\mathcal E_s=
\frac{x^{3/2}-2\sqrt{x}+s\chi}
{x^{3/4}\sqrt{x^{3/2}-3\sqrt{x}+2s\chi}}
$$

$$
\ell_s=
\frac{s r_g(x^2-2s\chi\sqrt{x}+\chi^2)}
{x^{3/4}\sqrt{x^{3/2}-3\sqrt{x}+2s\chi}}
$$

**In plain language:** Rotation changes the energy and angular momentum required for circular motion. The different binding energies of prograde and retrograde orbits affect the energy released by accretion.

### 4.11. Kerr innermost stable circular orbit

**For equatorial orbits, with the sign convention of Section 4.9:**

$$
Z_1=1+(1-\chi^2)^{1/3}
\left[(1+\chi)^{1/3}+(1-\chi)^{1/3}\right]
$$

$$
Z_2=\sqrt{3\chi^2+Z_1^2}
$$

$$
r_{\mathrm{ISCO},s}
=r_g\left[
3+Z_2-s\sqrt{(3-Z_1)(3+Z_1+2Z_2)}
\right]
$$

**In plain language:** Spin allows prograde stable circular orbits to extend closer to the horizon while pushing the retrograde ISCO farther away. In the ideal extremal Kerr limit, the prograde ISCO coordinate radius approaches $r_g$; the retrograde ISCO is $9r_g$. The limiting coordinate coincidence with the horizon must not be interpreted as an ordinary timelike orbit located on the horizon.

### 4.12. Equatorial photon orbits of Kerr

$$
r_{\mathrm{ph},s}=
2r_g\left[
1+\cos\left(\frac23\arccos(-s\chi)\right)
\right]
$$

**In plain language:** Black hole rotation separates the prograde and retrograde equatorial unstable photon-orbit radii. More general constant-radius null trajectories need not be confined to the equatorial plane.

### 4.13. Radial and vertical epicyclic frequencies

**For small perturbations about equatorial Kerr circular geodesics, measured using time at infinity:**

$$
\Omega_r^2=\Omega_s^2
\left(1-\frac6x+\frac{8s\chi}{x^{3/2}}
-\frac{3\chi^2}{x^2}\right)
$$

$$
\Omega_\theta^2=\Omega_s^2
\left(1-\frac{4s\chi}{x^{3/2}}
+\frac{3\chi^2}{x^2}\right)
$$

**In plain language:** Small radial and vertical disturbances around a circular orbit oscillate at frequencies different from the orbital frequency. The radial oscillation frequency vanishes at the ISCO, signaling marginal radial stability. These frequencies are also used in some models of accretion-flow variability.

### 4.14. Periapsis and nodal precession

**For small perturbations of a stable equatorial circular orbit:**

$$
\Omega_{\mathrm{peri}}=|\Omega_s|-\Omega_r
$$

$$
\Omega_{\mathrm{nodal}}=|\Omega_s|-\Omega_\theta
$$

**In plain language:** When orbital and oscillation frequencies differ, the direction of an orbit's closest approach and the orientation of a slightly tilted orbit can precess. The expressions use orbital-direction frequency magnitudes; a signed precession convention additionally specifies the direction of rotation.

## 5. Light propagation, gravitational lensing and black hole shadows

### 5.1. Weak-field light deflection

**For a light ray passing an isolated spherical mass with impact parameter $b\gg r_g$:**

$$
\hat\alpha\simeq\frac{4GM}{c^2b}
$$

**In plain language:** Spacetime curvature deflects light passing near a massive object. The deflection increases when the mass increases or the light passes closer to it. This approximation breaks down near the black hole photon region.

### 5.2. Schwarzschild light-ray orbit equation

**For an equatorial null geodesic, writing $u=1/r$:**

$$
\frac{d^2u}{d\varphi^2}+u=3r_gu^2
$$

**In plain language:** The path of light differs from a straight line because of spacetime curvature. The nonlinear term produces gravitational bending and allows strongly deflected light rays to circle the black hole.

### 5.3. Thin gravitational lens equation

$$
\boldsymbol\beta=\boldsymbol\theta-
\frac{D_{ls}}{D_s}\hat{\boldsymbol\alpha}(\boldsymbol\theta)
$$

**In plain language:** A gravitational lens changes the apparent direction of a source by an amount determined by the bending angle and the geometry of the observer, lens and source. These distances are angular diameter distances.

### 5.4. Einstein ring radius

**For a point-mass thin lens with exact source alignment in the weak-deflection regime:**

$$
\theta_E=\sqrt{\frac{4GM}{c^2}\frac{D_{ls}}{D_lD_s}}
$$

**In plain language:** If a compact mass aligns with a sufficiently distant light source, gravity can produce a ring-shaped image. Its angular size depends on the lens mass and the observer–lens–source distances. An Einstein ring is distinct from a black hole photon ring or shadow.

### 5.5. Schwarzschild shadow radius and angular diameter

**For a distant observer viewing a Schwarzschild black hole against an illuminated background:**

$$
R_{\mathrm{shadow}}=3\sqrt3\,r_g
$$

$$
\theta_{\mathrm{diam}}\simeq
\frac{6\sqrt3\,GM}{c^2D}
$$

**In plain language:** The dark capture region on the image plane of a distant observer is larger than the horizon's areal radius because of gravitational bending. Its angular diameter depends mainly on the mass-to-distance ratio (using angular diameter distance when cosmological effects are treated through that distance). The observed bright emission ring in an actual accreting system is influenced by plasma emission and need not equal the exact geometrical shadow boundary.

### 5.6. Shadow of a Kerr black hole

**For nonzero Kerr spin and a distant observer at inclination $i$ to the spin axis, define the impact parameters of unstable spherical photon orbits $\xi_\gamma=\ell/\mathcal E$ and $\eta_\gamma=\mathcal Q/\mathcal E^2$:**

$$
\xi_\gamma(r)=
\frac{r^2(r-3r_g)+a^2(r+r_g)}
{a(r_g-r)}
$$

$$
\eta_\gamma(r)=
\frac{r^3[4a^2r_g-r(r-3r_g)^2]}
{a^2(r_g-r)^2}
$$

**Image-plane coordinates, for $\sin i\ne 0$:**

$$
\alpha_{\mathrm{im}}=-\frac{\xi_\gamma}{\sin i}
$$

$$
\beta_{\mathrm{im}}=
\pm\sqrt{\eta_\gamma+a^2\cos^2i-\xi_\gamma^2\cot^2i}
$$

**In plain language:** The shadow boundary of a rotating black hole is determined by unstable spherical photon trajectories. Spin and viewing inclination can change its shape and shift its position on the image plane. The expressions parameterize the physically allowed unstable orbits and require separate limiting treatment for a nonrotating black hole or an observer exactly on the spin axis.

### 5.7. Relativistic frequency shift

**For a photon with four-momentum $p_\mu$ measured by an emitter and observer with four-velocities $u^\mu_{\mathrm{em}}$ and $u^\mu_{\mathrm{obs}}$:**

$$
g_{\mathrm{red}}=\frac{\nu_{\mathrm{obs}}}{\nu_{\mathrm{em}}}
=\frac{(p_\mu u^\mu)_{\mathrm{obs}}}
{(p_\mu u^\mu)_{\mathrm{em}}}
$$

**In plain language:** The total observed frequency shift combines gravitational redshift, Doppler effects and the motion of the emitter and observer in curved spacetime. This relation is fundamental for ray tracing radiation from gas around a black hole.

### 5.8. Relativistic specific intensity

**In geometric optics, along a ray in vacuum without emission, absorption or scattering:**

$$
\frac{I_\nu}{\nu^3}=\mathrm{constant}
$$

$$
I_{\nu,\mathrm{obs}}(\nu_{\mathrm{obs}})
=g_{\mathrm{red}}^3
I_{\nu,\mathrm{em}}(\nu_{\mathrm{obs}}/g_{\mathrm{red}})
$$

**In plain language:** The observed brightness per unit frequency is transformed by the combined gravitational and Doppler frequency shift. Relativistically moving gas can therefore produce strongly asymmetric black hole images.

## 6. Black hole mechanics and thermodynamics

The relations in this section concern stationary, asymptotically flat black holes in four-dimensional Einstein–Maxwell theory unless otherwise stated. The thermodynamic interpretation involves semiclassical quantum field theory. Surface gravity $\kappa$ is expressed as a physical acceleration.

### 6.1. Kerr–Newman surface gravity

$$
\kappa=
\frac{c^2(r_+-r_-)}{2(r_+^2+a^2)}
$$

**In plain language:** The surface gravity depends on the separation of the two horizon radii and on the horizon geometry. It approaches zero in the extremal limit, when the inner and outer horizons coincide.

### 6.2. Zeroth law of black hole mechanics

$$
\kappa\big|_{\mathcal H}=\mathrm{constant}
$$

**In plain language:** Under the usual stationarity and regularity conditions, surface gravity is constant over a connected stationary black hole Killing horizon. This is analogous to uniform temperature in thermal equilibrium.

### 6.3. First law of black hole mechanics

$$
d(Mc^2)=
\frac{\kappa c^2}{8\pi G}\,dA_H
+\Omega_H\,dJ+\Phi_H\,dQ
$$

**In plain language:** A small change between stationary black hole states changes the total energy through contributions from horizon area, angular momentum and charge. The associated coefficients act as temperature-like, rotational and electrostatic potentials.

### 6.4. Classical area theorem

**Under the classical null energy condition and suitable global predictability assumptions:**

$$
\Delta A_H\geq0
$$

**In plain language:** In classical general relativity, the total area of black hole event horizons cannot decrease under the stated assumptions. When two classical black holes merge, the final horizon area must be at least as large as the sum of their initial areas. Quantum effects such as Hawking evaporation are outside the assumptions of this theorem.

### 6.5. Bekenstein–Hawking entropy

$$
S_{\mathrm{BH}}=\frac{k_Bc^3A_H}{4G\hbar}
=\frac{k_BA_H}{4\ell_P^2}
$$

$$
\ell_P=\sqrt{\frac{\hbar G}{c^3}}
$$

**In plain language:** A black hole has a thermodynamic entropy proportional to the area of its event horizon measured in Planck-scale units, rather than to the volume of its interior. This is the leading semiclassical entropy in Einstein gravity.

### 6.6. Hawking temperature

$$
T_H=\frac{\hbar\kappa}{2\pi c k_B}
$$

**For Schwarzschild:**

$$
T_H=\frac{\hbar c^3}{8\pi GMk_B}
$$

**In plain language:** Quantum fields around a black hole predict the emission of radiation characterized by a temperature set by surface gravity. More massive Schwarzschild black holes are colder. This is a theoretical semiclassical prediction, not a directly detected thermal spectrum from an astrophysical black hole.

### 6.7. Thermodynamic first law

$$
d(Mc^2)=T_H\,dS_{\mathrm{BH}}+\Omega_H\,dJ+\Phi_H\,dQ
$$

**In plain language:** Once Hawking temperature and Bekenstein–Hawking entropy are introduced, the first law of black hole mechanics takes the form of a thermodynamic energy balance.

### 6.8. Smarr relation

$$
Mc^2=
2T_HS_{\mathrm{BH}}+2\Omega_HJ+\Phi_HQ
$$

**In plain language:** The total energy of a stationary Kerr–Newman black hole can be related to its horizon temperature and entropy, angular momentum and electric charge. This relation follows from the scaling properties of the four-dimensional asymptotically flat black hole solution.

### 6.9. Generalized second law

$$
S_{\mathrm{gen}}=S_{\mathrm{BH}}+S_{\mathrm{outside}}
$$

$$
\Delta S_{\mathrm{gen}}\geq0
$$

**In plain language:** Even if the black hole horizon shrinks through quantum emission, the sum of black hole entropy and the appropriately defined entropy of exterior quantum matter is expected not to decrease in the semiclassical regimes covered by the generalized second law.

### 6.10. Extremal limit and the third law

$$
a^2+r_Q^2=r_g^2
\quad\Longrightarrow\quad
\kappa=0,\qquad T_H=0
$$

**In plain language:** An exactly extremal stationary Kerr–Newman black hole has zero surface gravity and formal zero Hawking temperature. The unattainability version of the third law states that a nonextremal black hole cannot be driven to zero surface gravity through a finite physical process under the theorem's assumptions. Its entropy does not generally vanish in the extremal limit.

### 6.11. Irreducible mass

$$
M_{\mathrm{irr}}=
\frac{c^2}{G}\sqrt{\frac{A_H}{16\pi}}
$$

**For an uncharged Kerr black hole:**

$$
M_{\mathrm{irr}}=
M\sqrt{\frac{1+\sqrt{1-\chi^2}}2}
$$

$$
M^2=M_{\mathrm{irr}}^2+
\frac{J^2c^2}{4G^2M_{\mathrm{irr}}^2}
$$

**In plain language:** The horizon area determines an irreducible contribution to the black hole mass. Angular momentum contributes additional energy that can, in principle, be extracted without decreasing the horizon area.

### 6.12. Maximum extractable rotational energy

**For an ideal reversible spin-down of an uncharged Kerr black hole:**

$$
E_{\mathrm{rot,max}}=(M-M_{\mathrm{irr}})c^2
$$

$$
\frac{E_{\mathrm{rot,max}}}{Mc^2}
=1-\sqrt{\frac{1+\sqrt{1-\chi^2}}2}
$$

**Extremal Kerr limit:**

$$
\frac{E_{\mathrm{rot,max}}}{Mc^2}
\longrightarrow1-\frac1{\sqrt2}\simeq0.293
$$

**In plain language:** A fraction of a rotating black hole's energy is stored in its rotation. The ideal maximum extractable fraction approaches about 29 percent for an extremal uncharged Kerr black hole; practical extraction processes need not be reversible or achieve this limit.

### 6.13. Schwarzschild heat capacity

$$
C_{\mathrm{BH}}=\frac{d(Mc^2)}{dT_H}
=-\frac{8\pi Gk_BM^2}{\hbar c}
$$

**In plain language:** A Schwarzschild black hole has negative heat capacity: it becomes hotter as it loses mass and colder as it gains mass. Consequently, an isolated asymptotically flat Schwarzschild black hole is not in stable canonical thermal equilibrium with a reservoir of effectively infinite heat capacity held at its Hawking temperature.

### 6.14. Penrose energy extraction

**For a particle splitting in a stationary Kerr ergoregion, with energies defined by the conserved time-translation quantity at infinity:**

$$
E_{\mathrm{in}}=E_{\mathrm{esc}}+E_{\mathrm{fall}}
$$

$$
E_{\mathrm{fall}}\lt0
\quad\Longrightarrow\quad
E_{\mathrm{esc}}>E_{\mathrm{in}}
$$

**In plain language:** Within the ergoregion, some trajectories can carry negative conserved energy as measured relative to infinity. If a negative-energy fragment enters the black hole while another escapes, the escaping fragment can carry more energy than the original particle. The extra energy is extracted from black hole rotation.

### 6.15. Black hole superradiance

**For a bosonic wave of angular frequency $\omega$ and azimuthal mode number $m_\varphi$ incident on an uncharged rotating black hole:**

$$
0\lt\omega\lt m_\varphi\Omega_H
$$

**In plain language:** Waves in the appropriate frequency range can be reflected with more energy than they initially carried. The additional energy comes from black hole rotation. This is the wave analogue of rotational energy extraction.

## 7. Hawking radiation and quantum aspects

### 7.1. Hawking emission spectrum with greybody factors

**For a neutral particle species of spin $s$ emitted by a nonrotating uncharged black hole, with polarization multiplicities included in the mode sum:**

$$
\frac{d^2N}{dt\,d\omega}
=\frac1{2\pi}\sum_{\ell,m_\varphi}
\frac{\Gamma_{\ell m_\varphi s}(\omega)}
{\exp[\hbar\omega/(k_BT_H)]-(-1)^{2s}}
$$

**In plain language:** Hawking emission has a thermal occupation factor, but spacetime curvature partially scatters the radiation before it reaches infinity. Greybody factors describe the transmission probabilities for the available quantum modes. Integer-spin particles have a Bose–Einstein factor and half-integer-spin particles have a Fermi–Dirac factor.

### 7.2. Hawking luminosity: ideal blackbody estimate

**Approximating a Schwarzschild horizon as a blackbody emitter of area $A_H$ and ignoring exact greybody factors and additional particle species:**

$$
P_H\simeq\sigma_{\mathrm{SB}}A_HT_H^4
$$

$$
P_H\simeq\frac{\hbar c^6}{15360\pi G^2M^2}
$$

**In plain language:** Hawking power increases rapidly as a black hole loses mass. This commonly quoted coefficient is an idealized blackbody estimate; the exact semiclassical emission rate depends on transmission factors and the particle species available at a given temperature.

### 7.3. Evaporation rate and lifetime

**In the same idealized approximation, with no incoming accretion or radiation:**

$$
\frac{dM}{dt}\simeq-\frac{\hbar c^4}{15360\pi G^2M^2}
$$

$$
t_{\mathrm{evap}}\simeq
\frac{5120\pi G^2M_0^3}{\hbar c^4}
$$

**In plain language:** Hawking radiation carries away energy, causing the black hole to lose mass. The estimated lifetime grows with the cube of its initial mass. The formula extrapolates the semiclassical approximation toward the end of evaporation, where quantum-gravity effects are expected to matter.

### 7.4. Unruh temperature

**For an observer with constant proper acceleration $a_{\mathrm{proper}}$ in flat spacetime:**

$$
T_U=\frac{\hbar a_{\mathrm{proper}}}{2\pi c k_B}
$$

**In plain language:** An ideal uniformly accelerated detector perceives a thermal spectrum in the Minkowski vacuum. The analogy between this acceleration-induced temperature and Hawking temperature helps explain relationships between horizons, acceleration and quantum fields.

### 7.5. Quantum entropy and the information problem

**For a quantum state with density operator $\hat\rho$:**

$$
S_{\mathrm{vN}}=
-k_B\,\mathrm{Tr}(\hat\rho\ln\hat\rho)
$$

**In plain language:** Von Neumann entropy measures the quantum uncertainty of a state, including entanglement with inaccessible degrees of freedom. If an initially pure collapsing state evolves unitarily into a final pure radiation state, its fine-grained total entropy must return to zero. Reconciling this with the semiclassical description of thermal Hawking radiation is part of the black hole information problem.

### 7.6. Generalized entropy and quantum extremal surfaces

**In semiclassical gravitational entropy calculations that admit the quantum-extremal-surface prescription:**

$$
S_{\mathrm{gen}}(X)=
\frac{k_B\,\mathrm{Area}(X)}{4\ell_P^2}
+S_{\mathrm{bulk}}(X)
$$

$$
S(R)=\min_X\,\mathrm{ext}_X\,
S_{\mathrm{gen}}(X;R)
$$

**In plain language:** In certain holographic and semiclassical models, the entropy of a chosen quantum region is obtained by extremizing and then selecting the smallest appropriately defined generalized entropy among allowed surfaces. This approach can reproduce a unitary Page-curve behavior in controlled evaporation models. It is not a universally verified microscopic theory of astrophysical black hole interiors.

## 8. Black hole formation and population growth

### 8.1. Compactness

$$
\mathcal C=\frac{GM}{Rc^2}
$$

**In plain language:** Compactness compares a body's gravitational radius to its physical radius. When a spherical mass in a vacuum exterior has an areal radius equal to its Schwarzschild radius, its compactness is one-half. Horizon formation in a general dynamical or rotating configuration requires a relativistic analysis rather than a universal compactness threshold.

### 8.2. Tolman–Oppenheimer–Volkoff (TOV) equations

**For a static, spherically symmetric perfect-fluid star with mass-equivalent energy density $\rho$, pressure $p$ and enclosed gravitational mass $m(r)$:**

$$
\frac{dm}{dr}=4\pi r^2\rho
$$

$$
\frac{dp}{dr}=
-\frac{G(\rho+p/c^2)(m+4\pi r^3p/c^2)}
{r^2[1-2Gm/(rc^2)]}
$$

**In plain language:** A relativistic star is supported by a pressure gradient balancing gravity. General relativity adds the gravitational effects of pressure and spacetime curvature. Combined with a physical equation of state and stability analysis, these equations determine the possible masses and radii of nonrotating compact stars.

### 8.3. Spherical trapped-surface condition

**For a spherically symmetric spacetime with areal radius $R$ and Misner–Sharp mass $m_{\mathrm{MS}}$:**

$$
1-\frac{2Gm_{\mathrm{MS}}}{Rc^2}
=g^{\mu\nu}\partial_\mu R\,\partial_\nu R
$$

**In a collapsing geometry, a marginal surface occurs where:**

$$
R=\frac{2Gm_{\mathrm{MS}}}{c^2}
$$

**In plain language:** In spherical symmetry, the Misner–Sharp mass measures gravitational energy inside an areal radius. When the radius reaches twice the corresponding gravitational radius during collapse, a marginally trapped surface can form. The expansion of the future-directed null rays distinguishes black hole trapping from other types of cosmological marginal surfaces.

### 8.4. Primordial black hole horizon-mass scale

**For a spatially flat Friedmann Universe, the Hubble radius is $c/H$. The mass-equivalent energy enclosed in that radius is:**

$$
M_H=\frac{4\pi}{3}\rho
\left(\frac cH\right)^3
=\frac{c^3}{2GH}
$$

$$
M_{\mathrm{PBH}}\sim\gamma_{\mathrm{coll}} M_H
$$

**In plain language:** If sufficiently large early-Universe density fluctuations collapse, their characteristic black hole masses are related to the mass within the cosmological Hubble radius when they form. The collapse factor depends on the perturbation profile and formation model; primordial black holes have not been established as a population.

### 8.5. Mass growth through radiatively efficient accretion

**For supplied rest-mass accretion rate $\dot M_{\mathrm{in}}$ and radiative efficiency $\eta_{\mathrm{rad}}$, neglecting separate outflows and other energy losses:**

$$
L=\eta_{\mathrm{rad}}\dot M_{\mathrm{in}}c^2
$$

$$
\frac{dM}{dt}=(1-\eta_{\mathrm{rad}})\dot M_{\mathrm{in}}
$$

**In plain language:** Accretion converts part of the supplied rest-mass energy into outgoing radiation. The remaining energy increases the black hole mass under this simplified steady-state energy budget.

### 8.6. Spin evolution during accretion

$$
\frac{d\chi}{dt}
=\frac{c}{GM^2}\frac{dJ}{dt}
-2\chi\frac1M\frac{dM}{dt}
$$

**In plain language:** Accretion, radiation and electromagnetic torques can change black hole angular momentum. Spin evolution depends on both angular momentum gained or lost and the simultaneous change in black hole mass.

## 9. Accretion disks and black hole feeding

### 9.1. Eddington luminosity

**For spherical, steady force balance in fully ionized hydrogen dominated by Thomson scattering:**

$$
L_{\mathrm{Edd}}=
\frac{4\pi GMm_pc}{\sigma_T}
$$

**In terms of a mass opacity $\kappa_{\mathrm{op}}$:**

$$
L_{\mathrm{Edd}}=\frac{4\pi GMc}{\kappa_{\mathrm{op}}}
$$

**In plain language:** The Eddington luminosity is the luminosity at which outward radiation force balances inward gravitational attraction in a simple spherical model. It provides a characteristic luminosity scale; real nonspherical or optically thick accretion flows can exceed it.

### 9.2. Eddington ratio and accretion-rate scale

$$
\lambda_{\mathrm{Edd}}=\frac{L}{L_{\mathrm{Edd}}}
$$

$$
\dot M_{\mathrm{Edd}}
=\frac{L_{\mathrm{Edd}}}{\eta_{\mathrm{rad}}c^2}
$$

**In plain language:** The Eddington ratio expresses observed or inferred accretion luminosity relative to the Eddington scale. The Eddington accretion rate is convention dependent because the definition includes an assumed radiative efficiency.

### 9.3. Salpeter growth time

**For constant Eddington ratio and radiative efficiency in the mass-growth model of Section 8.5:**

$$
M(t)=M_0e^{t/t_{\mathrm{grow}}}
$$

$$
t_{\mathrm{grow}}=
\frac{\eta_{\mathrm{rad}}}
{(1-\eta_{\mathrm{rad}})\lambda_{\mathrm{Edd}}}
\frac{\sigma_Tc}{4\pi Gm_p}
$$

**In plain language:** At a fixed fraction of its Eddington luminosity, a steadily accreting black hole grows approximately exponentially. The e-folding time depends on how much of the incoming energy is radiated and how efficiently matter is supplied. The mass-doubling time is the e-folding time multiplied by the natural logarithm of two.

### 9.4. Bondi radius and spherical accretion

**For a compact object in a stationary, approximately homogeneous, unmagnetized gas at large distance:**

$$
r_B=\frac{GM}{c_{s,\infty}^2}
$$

$$
\dot M_B=
4\pi\lambda_B\frac{(GM)^2\rho_\infty}{c_{s,\infty}^3}
$$

**In plain language:** The Bondi radius is a characteristic scale where gravitational influence overtakes gas thermal motion. The Bondi accretion rate estimates how rapidly gas can fall inward in an ideal stationary spherical flow, with the dimensionless coefficient determined by the gas equation of state. Angular momentum, heating, magnetic fields and feedback can invalidate this approximation.

### 9.5. Bondi–Hoyle–Lyttleton accretion

**Common approximate interpolation for motion through a uniform gas:**

$$
\dot M_{\mathrm{BHL}}\sim
\frac{4\pi G^2M^2\rho_\infty}
{(c_{s,\infty}^2+v_\infty^2)^{3/2}}
$$

**In plain language:** A compact object moving relative to surrounding gas gravitationally focuses and captures some of that gas. Faster motion and a hotter medium generally reduce the capture rate. The coefficient is not universal.

### 9.6. Steady disk mass continuity

**For an axisymmetric vertically integrated disk with no mass loss:**

$$
\dot M=-2\pi r\Sigma_d v_r
$$

**In plain language:** The inward mass accretion rate equals the disk surface density multiplied by the radial inflow speed and circumference. The negative sign makes inward accretion positive when the radial velocity is negative.

### 9.7. Radial diffusion of a thin disk

**For a Newtonian axisymmetric Keplerian thin disk with kinematic viscosity $\nu_{\mathrm{visc}}$ and no external torques or sources:**

$$
\frac{\partial\Sigma_d}{\partial t}
=\frac3r\frac{\partial}{\partial r}
\left[
r^{1/2}\frac{\partial}{\partial r}
(\nu_{\mathrm{visc}}\Sigma_d r^{1/2})
\right]
$$

**In plain language:** Stresses redistribute angular momentum across a disk, allowing some matter to move inward and other matter to move outward. The surface density evolves over the viscous timescale.

### 9.8. Shakura–Sunyaev alpha prescription

**For an effective turbulent stress in a thin disk, with local pressure $p$ and phenomenological stress parameter $\alpha_d$:**

$$
|T_{r\varphi}|=\alpha_d p
$$

$$
\nu_{\mathrm{visc}}\sim\alpha_d c_sH_d
$$

**In plain language:** The alpha prescription represents angular momentum transport by an effective stress proportional to pressure. In many magnetized disks, turbulence associated with magnetorotational instability contributes to this transport. The parameter is an effective description, not a microscopic universal constant.

### 9.9. Vertical hydrostatic balance and viscous timescale

**For an approximately Keplerian, geometrically thin disk:**

$$
H_d\simeq\frac{c_s}{\Omega_K}
$$

$$
t_{\mathrm{visc}}\sim
\frac{r^2}{\nu_{\mathrm{visc}}}
\sim\frac1{\alpha_d\Omega_K}
\left(\frac r{H_d}\right)^2
$$

**In plain language:** Gas pressure determines the disk's characteristic thickness by balancing vertical gravity. Angular momentum transport usually acts over a longer timescale than orbital motion, particularly in a geometrically thin disk.

### 9.10. Thin-disk radiative flux

**For a Newtonian steady, radiatively efficient Keplerian disk with zero inner-edge torque, flux from one disk face:**

$$
F(r)=\frac{3GM\dot M}{8\pi r^3}
\left[1-\sqrt{\frac{r_{\mathrm{in}}}{r}}\right]
$$

**In plain language:** Gravitational binding energy released by inward accretion heats the disk. Its radiative flux generally rises toward the inner region, then falls to zero at the ideal zero-torque inner boundary. Close to a relativistic black hole, the Novikov–Thorne model or numerical relativistic solutions are required for an accurate flux profile.

### 9.11. Disk effective temperature

**For a locally optically thick, thermally radiating disk:**

$$
F(r)=\sigma_{\mathrm{SB}}T_{\mathrm{eff}}^4(r)
$$

$$
T_{\mathrm{eff}}(r)=
\left[
\frac{3GM\dot M}{8\pi\sigma_{\mathrm{SB}}r^3}
\left(1-\sqrt{\frac{r_{\mathrm{in}}}{r}}\right)
\right]^{1/4}
$$

**In plain language:** Different disk radii emit at different effective temperatures. The inner disk generally produces higher-frequency thermal radiation than the outer disk. Spectral modeling also requires atmospheric, relativistic and viewing-angle corrections.

### 9.12. Novikov–Thorne relativistic thin-disk flux

**For an equatorial, steady, radiatively efficient Kerr disk with constant rest-mass accretion rate and zero torque at the ISCO, let $\bar\Omega=\Omega_s/c$ be angular frequency per unit length, $\mathcal E$ dimensionless specific energy, and $\ell$ specific angular momentum in length units. The emitted energy flux from one disk face in SI units is:**

$$
F_{\mathrm{NT}}(r)=
-\frac{\dot M c^2}{4\pi r}
\frac{d\bar\Omega/dr}{(\mathcal E-\bar\Omega\ell)^2}
\int_{r_{\mathrm{ISCO}}}^{r}
(\mathcal E(r')-\bar\Omega(r')\ell(r'))
\frac{d\ell(r')}{dr'}\,dr'
$$

**In plain language:** Relativistic disk emission is determined by the binding energy, angular momentum and orbital frequency of circular Kerr geodesics. The flux profile accounts for relativistic effects that become important near the ISCO, and approaches the Newtonian thin-disk result at large radii under consistent boundary conditions.

### 9.13. Relativistic thin-disk radiative efficiency

**For an ideal Novikov–Thorne disk terminating at the ISCO, with negligible returning radiation, photon capture, inner-edge torque and outflows:**

$$
\eta_{\mathrm{NT}}\simeq1-\mathcal E_{\mathrm{ISCO}}
$$

**Schwarzschild:**

$$
\eta_{\mathrm{NT}}\simeq1-\sqrt{\frac89}
\simeq0.0572
$$

**Prograde extremal Kerr limit:**

$$
\eta_{\mathrm{NT}}\longrightarrow
1-\frac1{\sqrt3}\simeq0.423
$$

**In plain language:** The fraction of incoming rest-mass energy available to be radiated depends on the binding energy of the innermost stable circular orbit. For prograde orbits around a rapidly rotating black hole, this ideal efficiency can be much larger than for a nonrotating one. Photon capture and spin evolution reduce the practical limiting efficiency of a standard spinning-up thin disk.

### 9.14. Magnetorotational instability (MRI)

**For a weakly magnetized ideal disk with vertical field, decreasing orbital angular velocity and suitable local wavelengths:**

$$
\frac{d\Omega^2}{d\ln r}\lt0
$$

**In the ideal incompressible local Keplerian limit, the fastest MRI growth rate is:**

$$
\gamma_{\mathrm{MRI,max}}=\frac34\Omega_K
$$

**In plain language:** Weak magnetic fields can destabilize a differentially rotating disk. Growing perturbations allow magnetic stresses and turbulence to transport angular momentum outward and permit gas to accrete. The quoted growth rate applies to the simple local ideal-MHD Keplerian case.

### 9.15. General relativistic magnetohydrodynamics (GRMHD)

$$
\nabla_\mu(\rho_0u^\mu)=0
$$

$$
\nabla_\mu T^{\mu\nu}_{\mathrm{fluid+EM}}=0
$$

$$
\nabla_\mu\,{}^\star F^{\mu\nu}=0
$$

$$
F_{\mu\nu}u^\nu=0
$$

**In plain language:** GRMHD combines conservation of rest mass, conservation of fluid and electromagnetic energy-momentum, Maxwell's homogeneous equations and the ideal-conductivity condition. These equations are used to simulate relativistic magnetized accretion flows and jets. The ideal condition assumes the electric field vanishes in the fluid rest frame; an equation of state and appropriate field definitions complete the model.

## 10. Radiation, plasma physics and relativistic jets

### 10.1. Radiative transfer equation

**For specific intensity $I_\nu$ along a path of physical length $l$ in a local inertial frame, without scattering into the ray:**

$$
\frac{dI_\nu}{dl}=j_\nu-\alpha_\nu I_\nu
$$

$$
\tau_\nu=\int\alpha_\nu\,dl
$$

**In plain language:** Radiation passing through plasma gains intensity through local emission and loses intensity through absorption. Optical depth determines whether the plasma is effectively transparent or opaque at a given frequency. Relativistic ray tracing must also account for frequency and intensity transformations.

### 10.2. Synchrotron characteristic frequency

**For a highly relativistic electron of Lorentz factor $\gamma_e$ moving through a local magnetic field $B$ at pitch angle $\alpha_p$:**

$$
\nu_c=\frac{3}{4\pi}
\gamma_e^2\frac{eB}{m_e}\sin\alpha_p
$$

**In plain language:** Relative to the local plasma frame, electrons moving at relativistic speeds around magnetic field lines emit synchrotron radiation. Higher electron energies and stronger magnetic fields produce higher characteristic frequencies.

### 10.3. Synchrotron cooling power

**For an ultrarelativistic electron distribution with isotropic pitch angles:**

$$
\langle P_{\mathrm{syn}}\rangle
=\frac43\sigma_Tc\,\gamma_e^2\beta_e^2U_B
$$

$$
U_B=\frac{B^2}{2\mu_0}
$$

**In plain language:** Relativistic electrons lose energy through synchrotron radiation. For an isotropic distribution of their directions, the energy-loss rate increases with the magnetic energy density and approximately with the square of the electron Lorentz factor.

### 10.4. Inverse Compton scattering

**For highly relativistic electrons scattering an approximately isotropic low-energy photon field in the Thomson regime:**

$$
\langle E_{\gamma,\mathrm{out}}\rangle
\simeq\frac43\gamma_e^2 E_{\gamma,\mathrm{in}}
$$

$$
P_{\mathrm{IC}}\simeq
\frac43\sigma_Tc\,\gamma_e^2\beta_e^2U_{\mathrm{rad}}
$$

**In plain language:** Energetic electrons can transfer energy to lower-energy photons, raising their frequencies. This process contributes to X-ray and gamma-ray emission from black hole coronae and relativistic jets. The simple Thomson-limit equations fail when photon energies in the electron rest frame become sufficiently high for Klein–Nishina effects to matter.

### 10.5. Thermal Comptonization parameter

**Approximate expression for a homogeneous, nonrelativistic or mildly relativistic thermal plasma, soft seed photons and Thomson scattering:**

$$
\theta_e=\frac{k_BT_e}{m_ec^2}
$$

$$
y\simeq4\theta_e\max(\tau_T,\tau_T^2)
$$

**In plain language:** The Compton parameter estimates how much energy photons gain through repeated scattering from hot electrons. It depends on the characteristic energy gain per scattering and the expected number of scatterings. It is often used to characterize the hot plasma surrounding an accretion disk.

### 10.6. Lorentz factor and relativistic Doppler factor

**For a flow with speed $v_j=\beta_jc$ at viewing angle $i_j$:**

$$
\Gamma_j=\frac1{\sqrt{1-\beta_j^2}}
$$

$$
\delta_{\mathrm D}=\frac1{\Gamma_j(1-\beta_j\cos i_j)}
$$

$$
\nu_{\mathrm{obs}}=\frac{\delta_{\mathrm D}\nu'}{1+z}
$$

**In plain language:** Radiation from plasma moving toward an observer is Doppler shifted and can be strongly boosted. Radiation from plasma moving away is generally deboosted. The final observed frequency can also include cosmological redshift.

### 10.7. Apparent superluminal motion

$$
\beta_{\mathrm{app}}=
\frac{\beta_j\sin i_j}{1-\beta_j\cos i_j}
$$

**In plain language:** A relativistic jet moving almost toward an observer can appear to travel across the sky faster than light because photons emitted at different points arrive at compressed time intervals. The actual plasma speed remains below the speed of light.

### 10.8. Blandford–Znajek jet power

**Leading scaling for electromagnetic energy extraction through magnetic flux $\Phi_B$ threading a rotating black hole horizon, in SI units:**

$$
P_{\mathrm{BZ}}\sim
C_{\mathrm{BZ}}\frac{\Phi_B^2\Omega_H^2}{\mu_0c}
$$

**In plain language:** Magnetic fields threading a rotating black hole can extract rotational energy and carry it outward as electromagnetic energy flux, potentially powering relativistic jets. Power depends on the square of both the magnetic flux and the horizon angular velocity at leading order. The dimensionless coefficient and higher-spin corrections depend on the magnetic geometry, flux definition and external load.

### 10.9. Jet production efficiency

$$
\eta_{\mathrm{jet}}=\frac{P_{\mathrm{jet}}}{\dot M_{\mathrm{in}}c^2}
$$

**In plain language:** Jet efficiency compares outgoing jet power with the rest-mass energy supplied by accretion. It can temporarily exceed one if the outflow taps stored black hole rotational energy in addition to the incoming accretion energy.

## 11. Tidal disruption events and stellar orbits

### 11.1. Tidal disruption radius

**Newtonian order-of-magnitude estimate for a star of mass $m_{\mathrm{star}}$ and radius $R_{\mathrm{star}}$:**

$$
r_t\simeq R_{\mathrm{star}}
\left(\frac{M}{m_{\mathrm{star}}}\right)^{1/3}
$$

**In plain language:** A star may be torn apart when the black hole's differential gravitational force across the star exceeds the star's self-gravity. The disruption radius depends on the stellar structure, mass and radius, as well as black hole mass. Relativistic corrections become important for encounters close to the horizon.

### 11.2. Hills mass scale

**Using the simplified Newtonian condition $r_t\simeq r_s$ as an order-of-magnitude estimate:**

$$
M_{\mathrm{Hills}}\sim
\left(\frac{c^2R_{\mathrm{star}}}{2G}\right)^{3/2}
m_{\mathrm{star}}^{-1/2}
$$

**In plain language:** Since the Schwarzschild radius grows faster with black hole mass than the Newtonian tidal radius, sufficiently massive black holes can swallow ordinary stars without producing an observable external tidal disruption. The actual direct-capture boundary depends on black hole spin, stellar orbit and relativistic tidal forces; equating the tidal radius to the horizon is only a scale estimate.

### 11.3. Tidal debris energy spread

**In the simplified frozen-in approximation for an initially nearly parabolic encounter:**

$$
\Delta\varepsilon\simeq
\frac{GMR_{\mathrm{star}}}{r_t^2}
$$

**In plain language:** Different parts of a disrupted star acquire different orbital energies because they experience different gravitational potentials. Some debris becomes bound to the black hole while other debris may escape.

### 11.4. Return time of the most bound debris

$$
t_{\min}\simeq
\frac{2\pi GM}{(2\Delta\varepsilon)^{3/2}}
$$

**In plain language:** The most tightly bound stellar debris has the shortest orbital period and returns first. Its return time provides a characteristic timescale for the beginning of debris fallback.

### 11.5. Tidal disruption fallback rate

**For a full disruption with an approximately flat debris mass distribution in orbital energy, at and after the return time in the idealized model:**

$$
\dot M_{\mathrm{fb}}(t)\simeq
\frac{m_{\mathrm{star}}}{3t_{\min}}
\left(\frac{t}{t_{\min}}\right)^{-5/3}
$$

**In plain language:** Stellar debris with a range of binding energies returns over a range of orbital periods. Under simple assumptions, the fallback rate declines as time to the power of minus five-thirds. The actual accretion rate and observed luminosity can differ because of circularization, outflows and radiative effects.

### 11.6. Relativistic periapsis advance of a stellar orbit

**For a bound test-particle orbit in the weak-field Schwarzschild limit, with semimajor axis $a_{\mathrm{orb}}$ and eccentricity $e_{\mathrm{orb}}$:**

$$
\Delta\varphi_{\mathrm{peri}}\simeq
\frac{6\pi GM}{a_{\mathrm{orb}}(1-e_{\mathrm{orb}}^2)c^2}
$$

**In plain language:** The point of closest approach of an orbit advances each time the star travels around the black hole. Measuring this orbital precession provides a test of relativistic gravity.

### 11.7. Stellar dynamics as a black hole mass probe

**For a test star orbiting a dominant central mass in the Newtonian two-body limit:**

$$
M\simeq\frac{4\pi^2a_{\mathrm{orb}}^3}{GP_{\mathrm{orb}}^2}
$$

**In plain language:** Measuring a star's orbital size and period allows the mass of the central object to be inferred. Relativistic corrections and extended mass distributions can be included for more precise orbital fits.

## 12. Binary black holes and gravitational waves

### 12.1. Binary total mass, reduced mass and mass ratio

$$
M_{\mathrm{tot}}=m_1+m_2
$$

$$
\mu_{\mathrm{bin}}=\frac{m_1m_2}{M_{\mathrm{tot}}}
$$

$$
\eta_{\mathrm{bin}}=\frac{m_1m_2}{M_{\mathrm{tot}}^2}
$$

**In plain language:** A binary system is characterized by the total mass, a reduced mass describing its relative motion and a dimensionless symmetric mass ratio. These combinations determine much of its orbital and radiative behavior.

### 12.2. Chirp mass

$$
\mathcal M=\mu_{\mathrm{bin}}^{3/5}
M_{\mathrm{tot}}^{2/5}
=\frac{(m_1m_2)^{3/5}}{(m_1+m_2)^{1/5}}
$$

**In plain language:** The chirp mass is the combination of component masses that controls the leading change in gravitational-wave frequency during a quasi-circular inspiral. It is one of the most directly constrained mass combinations in the early gravitational-wave signal.

### 12.3. Leading-order orbital frequency

**For a widely separated nearly circular binary of separation $R$:**

$$
\Omega_{\mathrm{orb}}^2\simeq\frac{GM_{\mathrm{tot}}}{R^3}
$$

$$
f_{\mathrm{GW}}\simeq\frac{\Omega_{\mathrm{orb}}}{\pi}
$$

**In plain language:** The binary orbit becomes faster as the two black holes approach one another. The dominant quadrupolar gravitational wave has twice the orbital frequency for a quasi-circular binary.

### 12.4. Orbital binding energy

**In the Newtonian circular-orbit approximation:**

$$
E_{\mathrm{orb}}=-\frac{Gm_1m_2}{2R}
$$

**In plain language:** Two gravitationally bound black holes have negative orbital binding energy relative to infinite separation. As gravitational radiation removes energy, the orbit moves toward a smaller separation and a more negative binding energy.

### 12.5. Gravitational-wave quadrupole formula

**In the weak-field slow-motion approximation, at far-zone distance $D$:**

$$
h_{ij}^{\mathrm{TT}}(t,\mathbf x)
=\frac{2G}{c^4D}
\frac{d^2Q_{ij}^{\mathrm{TT}}}{dt^2}
\left(t-\frac Dc\right)
$$

$$
Q_{ij}=\int\rho(\mathbf x)
\left(x_ix_j-\frac13r^2\delta_{ij}\right)d^3x
$$

**In plain language:** Accelerating mass distributions emit gravitational waves when their quadrupole moment varies with time. The wave strain is proportional to the second time derivative of the transverse-traceless quadrupole and decreases inversely with distance.

### 12.6. Gravitational-wave luminosity

**Leading quadrupole formula:**

$$
P_{\mathrm{GW}}=
\frac{G}{5c^5}
\left\langle
\sum_{i,j}
\left(\frac{d^3Q_{ij}}{dt^3}\right)^2
\right\rangle
$$

**For a Newtonian quasi-circular binary:**

$$
P_{\mathrm{GW}}=
\frac{32}{5}
\frac{G^4\mu_{\mathrm{bin}}^2M_{\mathrm{tot}}^3}
{c^5R^5}
$$

**In plain language:** The emitted gravitational-wave power increases rapidly as the binary separation shrinks. Radiation carries away orbital energy and angular momentum, accelerating the inspiral.

### 12.7. Orbital shrinkage and coalescence time

**Leading-order circular inspiral with fixed component masses:**

$$
\frac{dR}{dt}=
-\frac{64}{5}
\frac{G^3m_1m_2M_{\mathrm{tot}}}{c^5R^3}
$$

$$
t_c-t\simeq
\frac{5c^5R^4}{256G^3m_1m_2M_{\mathrm{tot}}}
$$

**In plain language:** Gravitational-wave emission reduces the orbital separation. At small separations, the inspiral accelerates dramatically. The quoted time extrapolates the leading approximation to coalescence; it is not an accurate standalone model of the final strong-field merger.

### 12.8. Eccentric binary radiation reaction

**Leading orbit-averaged Peters equations for orbital semimajor axis $a_{\mathrm{orb}}$ and eccentricity $e_{\mathrm{orb}}$:**

$$
\frac{da_{\mathrm{orb}}}{dt}=
-\frac{64}{5}
\frac{G^3m_1m_2M_{\mathrm{tot}}}
{c^5a_{\mathrm{orb}}^3(1-e_{\mathrm{orb}}^2)^{7/2}}
\left(1+\frac{73}{24}e_{\mathrm{orb}}^2
+\frac{37}{96}e_{\mathrm{orb}}^4\right)
$$

$$
\frac{de_{\mathrm{orb}}}{dt}=
-\frac{304}{15}
\frac{G^3m_1m_2M_{\mathrm{tot}}}
{c^5a_{\mathrm{orb}}^4(1-e_{\mathrm{orb}}^2)^{5/2}}
e_{\mathrm{orb}}
\left(1+\frac{121}{304}e_{\mathrm{orb}}^2\right)
$$

**In plain language:** Gravitational-wave emission generally reduces both orbital size and eccentricity in an isolated Newtonian binary. Eccentric orbits radiate particularly strongly near their closest approach. Strong-field dynamics and external perturbations require more complete models.

### 12.9. Gravitational-wave chirp

**For a leading-order quasi-circular inspiral in the source frame:**

$$
\frac{df}{dt}=
\frac{96}{5}\pi^{8/3}
\left(\frac{G\mathcal M}{c^3}\right)^{5/3}f^{11/3}
$$

$$
t_c-t\simeq
\frac5{256}
\left(\frac{G\mathcal M}{c^3}\right)^{-5/3}
(\pi f)^{-8/3}
$$

**In plain language:** As the black holes spiral together, the wave frequency increases at a predictable rate. The chirp mass sets the leading frequency evolution, allowing the masses to be constrained from the measured gravitational-wave signal.

### 12.10. Gravitational-wave strain amplitude

**For a quasi-circular binary in the leading quadrupole approximation, define the source-frame amplitude scale in an asymptotically flat geometry:**

$$
h_0=
\frac{4(G\mathcal M)^{5/3}}{c^4D}
(\pi f)^{2/3}
$$

$$
h_+(t)=h_0\frac{1+\cos^2i_b}{2}\cos\phi_{\mathrm{GW}}(t)
$$

$$
h_\times(t)=h_0\cos i_b\sin\phi_{\mathrm{GW}}(t)
$$

**In plain language:** A binary produces two independent gravitational-wave polarizations. The strain increases with chirp mass and frequency, decreases with distance and depends on the inclination of the binary relative to the observer.

### 12.11. Cosmological redshift of gravitational-wave signals

$$
f_{\mathrm{obs}}=\frac{f_{\mathrm{src}}}{1+z}
$$

$$
\mathcal M_z=(1+z)\mathcal M_{\mathrm{src}}
$$

$$
h_0=
\frac{4(G\mathcal M_z)^{5/3}}{c^4D_L}
(\pi f_{\mathrm{obs}})^{2/3}
$$

**In plain language:** Cosmic expansion stretches gravitational-wave signals. Binary masses inferred from their timescales are redshifted masses unless the cosmological redshift is independently determined or modeled. The amplitude involves luminosity distance, allowing gravitational-wave sources to act as standard sirens.

### 12.12. Effective aligned spin

$$
\chi_{\mathrm{eff}}=
\frac{m_1\boldsymbol\chi_1\cdot\hat{\mathbf L}
+m_2\boldsymbol\chi_2\cdot\hat{\mathbf L}}
{m_1+m_2}
$$

**In plain language:** The effective aligned spin measures the mass-weighted components of the two black hole spins along the orbital angular momentum. It influences gravitational-wave phase evolution and is often better constrained than the individual spin vectors.

### 12.13. Energy radiated in a merger

**For an isolated binary initially specified by total energy $E_{\mathrm{ini}}$ and a final stationary remnant of rest mass $M_f$:**

$$
E_{\mathrm{GW}}=E_{\mathrm{ini}}-E_{\mathrm{rem}}
$$

**If remnant recoil energy is negligible and the initial binary is very widely separated:**

$$
E_{\mathrm{GW}}\simeq(m_1+m_2-M_f)c^2
$$

**In plain language:** The mass-energy of the final black hole is smaller than the initial total mass-energy by the energy carried away in gravitational waves and any other outgoing energy. In an isolated vacuum merger with small recoil, the difference between the initial component masses and the final remnant mass estimates the radiated energy.

### 12.14. Black hole ringdown and quasinormal modes

**For a perturbed remnant black hole in the linear ringdown regime, with complex mode frequencies $\omega_n$:**

$$
\omega_n=\omega_{R,n}-i\omega_{I,n},
\qquad \omega_{I,n}>0
$$

$$
h_n(t)=A_ne^{-t/\tau_n}\cos(2\pi f_nt+\phi_n)
$$

$$
f_n=\frac{\omega_{R,n}}{2\pi},
\qquad
\tau_n=\frac1{\omega_{I,n}}
$$

**For a vacuum Kerr remnant, the dimensionless complex frequencies depend on spin and mode labels:**

$$
\omega_n=\frac{c^3}{GM_f}\,\hat\omega_n(\chi_f)
$$

**In plain language:** After merger, the distorted black hole relaxes toward a stationary Kerr geometry while emitting damped gravitational oscillations. Their frequencies and decay times are determined by the remnant mass, spin and mode labels. Measuring multiple modes can test whether the remnant behaves like a Kerr black hole.

### 12.15. Black hole perturbation master equation

**For axial linear vacuum perturbations of Schwarzschild spacetime, the Regge–Wheeler equation in Fourier form, using time dependence $e^{-i\omega t}$:**

$$
\frac{d^2\Psi_\ell}{dr_{\mathrm{tort}}^2}
+\left[
\frac{\omega^2}{c^2}-V_{\mathrm{RW}}(r)
\right]\Psi_\ell=0
$$

$$
V_{\mathrm{RW}}(r)=
\left(1-\frac{2r_g}{r}\right)
\left[\frac{\ell(\ell+1)}{r^2}-\frac{6r_g}{r^3}\right]
$$

**In plain language:** Small gravitational disturbances of a Schwarzschild black hole propagate through an effective curvature potential. Requiring ingoing behavior at the horizon and outgoing behavior at infinity selects discrete complex quasinormal frequencies. Even-parity Schwarzschild perturbations and rotating Kerr perturbations are described by related but different master equations.

### 12.16. Teukolsky radial equation for Kerr perturbations

**For a separated, source-free linear perturbation of uncharged Kerr spacetime with spin weight $s_w$ and dependence $e^{i(m_\varphi\varphi-\omega t)}$, define $\bar\omega=\omega/c$ and the angular separation constant $\lambda_T$:**

$$
K_T(r)=(r^2+a^2)\bar\omega-am_\varphi
$$

$$
\Delta^{-s_w}\frac{d}{dr}
\left(\Delta^{s_w+1}\frac{dR_T}{dr}\right)
+\left[
\frac{K_T^2-2is_w(r-r_g)K_T}{\Delta}
+4is_w\bar\omega r-\lambda_T
\right]R_T=0
$$

**In plain language:** The Teukolsky equation describes how small radiative perturbations propagate around a rotating black hole. Its radial equation, together with the angular equation for spin-weighted spheroidal harmonics, can be used to calculate scattering, superradiance and gravitational-wave ringdown. The spin weight selects the relevant radiative field component.

## 13. Observational mass estimates and characteristic scales

### 13.1. Black hole gravitational timescale

$$
t_g=\frac{GM}{c^3}
$$

**In plain language:** The gravitational timescale is the light travel time across one gravitational radius. Many orbital, variability and ringdown timescales scale with black hole mass through this quantity.

### 13.2. Causality limit from variability

**For a stationary source at cosmological redshift $z$, with observed variability time $\Delta t_{\mathrm{obs}}$:**

$$
R_{\mathrm{em}}\lesssim
\frac{c\Delta t_{\mathrm{obs}}}{1+z}
$$

**For a relativistically moving compact emitting region, with Doppler factor $\delta_{\mathrm D}$:**

$$
R'_{\mathrm{em}}\lesssim
\frac{c\delta_{\mathrm D}\Delta t_{\mathrm{obs}}}{1+z}
$$

**In plain language:** If a whole emitting region changes coherently, its size cannot generally be much larger than the distance light travels during the intrinsic variability time. Relativistic motion and cosmological time dilation alter the observed timescale. Geometric or propagation effects can complicate the inference.

### 13.3. Mean density within the Schwarzschild radius

**A conventional Euclidean volume estimate, not the proper density of the relativistic black hole interior:**

$$
\bar\rho_{\mathrm{conv}}=\frac{3M}{4\pi r_s^3}
=\frac{3c^6}{32\pi G^3M^2}
$$

**In plain language:** Dividing a Schwarzschild mass by a sphere of its areal horizon radius gives a characteristic density scale that decreases with the square of mass. It should not be interpreted as a literal uniform material density inside a black hole.

### 13.4. Sphere of gravitational influence

**Order-of-magnitude estimate for a massive black hole embedded in a stellar system with velocity dispersion $\sigma_{\mathrm{bulge}}$:**

$$
r_{\mathrm{inf}}\sim\frac{GM}{\sigma_{\mathrm{bulge}}^2}
$$

**In plain language:** The sphere of influence is the approximate distance over which the central black hole's gravity dominates typical stellar motions compared with the surrounding galaxy. Resolving this scale helps measure the black hole mass dynamically.

### 13.5. Reverberation-mapping mass estimate

$$
R_{\mathrm{BLR}}\simeq c\,\tau_{\mathrm{lag}}
$$

$$
M_{\mathrm{BH}}\simeq
f_{\mathrm{vir}}\frac{R_{\mathrm{BLR}}\Delta V^2}{G}
$$

**In plain language:** In an active galactic nucleus, changes in central radiation are echoed by gas in the broad-line region. The rest-frame time delay estimates the size of that region and the spectral line width provides a velocity scale. A calibrated virial factor accounts for geometry, inclination and the adopted velocity measure.

### 13.6. Spectral gravitational and Doppler shifts of disk lines

$$
E_{\mathrm{obs}}=g_{\mathrm{red}}E_{\mathrm{em}}
$$

**In plain language:** An intrinsically narrow spectral line emitted at different positions in a relativistic accretion disk is received with a range of energy shifts. Its broadened and asymmetric profile can constrain disk geometry and black hole spin when modeled together with illumination, ionization and plasma effects.

### 13.7. Kerr mass–spin multipole relation

**For an isolated Kerr black hole, using geometrized multipole moments with $M_{\mathrm{geo}}=r_g$ and spin length $a$:**

$$
M_\ell+iS_\ell=r_g(ia)^\ell
$$

**For the quadrupole moment:**

$$
M_2=-r_ga^2=-\chi^2r_g^3
$$

**In plain language:** In the Kerr solution, the entire sequence of stationary gravitational mass and current multipole moments is determined by mass and angular momentum. In particular, the quadrupole represents a spin-induced departure from spherical symmetry. Testing these relationships can distinguish a Kerr black hole from alternative compact-object geometries under the appropriate uniqueness assumptions.

## Glossary of frequently used symbols

Symbols reused in different contexts are defined where they occur. In particular, $a$ denotes the Kerr spin length, $r_s$ denotes the Schwarzschild radius, and $Q$ is electric charge unless used locally for a different defined quantity.

| Symbol | Meaning |
| --- | --- |
| $G,c$ | Newtonian gravitational constant; speed of light |
| $M,J,Q$ | Black hole mass, angular momentum and electric charge |
| $r_g,r_s$ | Gravitational and Schwarzschild radii |
| $a,\chi$ | Kerr spin length and dimensionless spin |
| $r_Q$ | Charge length scale of the Reissner–Nordström or Kerr–Newman metric |
| $g_{\mu\nu}$ | Spacetime metric tensor |
| $R_{\mu\nu},R$ | Ricci tensor and Ricci scalar |
| $T_{\mu\nu}$ | Stress-energy tensor |
| $\Lambda$ | Cosmological constant |
| $\tau,t$ | Proper time and asymptotically normalized coordinate time |
| $r_\pm$ | Outer and inner horizon radii |
| $\Sigma,\Delta,\Delta_Q$ | Kerr and Kerr–Newman metric functions |
| $\kappa$ | Physical surface gravity (acceleration) |
| $\Omega_H$ | Horizon angular velocity |
| $\omega_{\mathrm{FD}}$ | Frame-dragging angular velocity |
| $\Phi_H$ | Electric potential at the horizon relative to infinity |
| $A_H$ | Horizon area |
| $\mathcal E,\ell,\mathcal Q$ | Specific conserved energy in rest-energy units, specific angular momentum in length units, and Carter constant in geodesic equations |
| $r_{\mathrm{ISCO}},r_{\mathrm{mb}},r_{\mathrm{ph}}$ | Innermost stable circular orbit, marginally bound orbit and equatorial circular photon-orbit radii |
| $b,b_c$ | Impact parameter and critical impact parameter |
| $\Omega_s,\Omega_r,\Omega_\theta$ | Orbital, radial epicyclic and vertical epicyclic angular frequencies |
| $g_{\mathrm{red}}$ | Relativistic frequency-shift factor |
| $I_\nu,j_\nu,\alpha_\nu$ | Specific intensity, emission coefficient and absorption coefficient |
| $\ell_P,\hbar,k_B$ | Planck length, reduced Planck constant and Boltzmann constant |
| $S_{\mathrm{BH}},T_H$ | Bekenstein–Hawking entropy and Hawking temperature |
| $M_{\mathrm{irr}}$ | Irreducible mass |
| $P_H$ | Hawking radiative power |
| $\sigma_{\mathrm{SB}}$ | Stefan–Boltzmann constant |
| $\dot M,\dot M_{\mathrm{in}}$ | Mass accretion rate and supplied rest-mass rate |
| $L,L_{\mathrm{Edd}}$ | Luminosity and Eddington luminosity |
| $\eta_{\mathrm{rad}},\lambda_{\mathrm{Edd}}$ | Radiative efficiency and Eddington ratio |
| $\sigma_T$ | Thomson scattering cross section |
| $\Sigma_d,H_d$ | Disk surface density and characteristic thickness |
| $\alpha_d,\nu_{\mathrm{visc}}$ | Disk stress parameter and kinematic viscosity |
| $c_s$ | Sound speed |
| $B,\mathbf B$ | Magnetic field magnitude and vector |
| $\mu_0,\varepsilon_0$ | Vacuum permeability and permittivity |
| $\gamma_e$ | Electron Lorentz factor |
| $\Gamma_j,\delta_{\mathrm D}$ | Bulk jet Lorentz factor and Doppler factor |
| $\Phi_B$ | Magnetic flux threading a black hole horizon |
| $r_t$ | Tidal disruption radius |
| $m_{\mathrm{star}},R_{\mathrm{star}}$ | Stellar mass and radius |
| $a_{\mathrm{orb}},e_{\mathrm{orb}}$ | Orbital semimajor axis and eccentricity |
| $m_1,m_2,M_{\mathrm{tot}}$ | Binary component masses and total mass |
| $\mu_{\mathrm{bin}},\eta_{\mathrm{bin}}$ | Binary reduced mass and symmetric mass ratio |
| $\mathcal M,\mathcal M_z$ | Source-frame chirp mass and redshifted chirp mass |
| $f_{\mathrm{GW}},h_+,h_\times$ | Gravitational-wave frequency and two strains |
| $\chi_{\mathrm{eff}}$ | Effective aligned binary spin |
| $M_f,\chi_f$ | Final black hole mass and dimensionless spin |
| $D_L$ | Luminosity distance |
| $t_g$ | Gravitational timescale |
| $R_{\mathrm{BLR}},\Delta V$ | Broad-line region radius and characteristic measured velocity |

## References for further study

- J. M. Bardeen, W. H. Press and S. A. Teukolsky, [Rotating Black Holes: Locally Nonrotating Frames, Energy Extraction, and Scalar Synchrotron Radiation](https://thesis.caltech.edu/2997/3/Teukolsky_sa_1974.pdf), The Astrophysical Journal (1972), reproduced in the linked thesis. Circular orbits and frame dragging.
- Robert M. Wald, [The Thermodynamics of Black Holes](https://arxiv.org/abs/gr-qc/9912119), Living Reviews in Relativity (2001). Classical black hole mechanics, entropy, Hawking radiation and the generalized second law.
- Marek A. Abramowicz and P. Chris Fragile, [Foundations of Black Hole Accretion Disk Theory](https://doi.org/10.12942/lrr-2013-1), Living Reviews in Relativity (2013). Relativistic orbital dynamics, thin disks, magnetized accretion and disk models.
- Volker Perlick and Oleg Yu. Tsupko, [Calculating Black Hole Shadows: Review of Analytical Studies](https://arxiv.org/abs/2105.07101), Physics Reports (2022). Photon trajectories, critical impact parameters and shadow geometry.
- Konstantin A. Postnov and Lev R. Yungelson, [The Evolution of Compact Binary Star Systems](https://doi.org/10.12942/lrr-2014-3), Living Reviews in Relativity (2014). Orbital evolution and gravitational radiation from compact binaries.
- LIGO Scientific Collaboration and Virgo Collaboration, [The Basic Physics of the Binary Black Hole Merger GW150914](https://dcc.ligo.org/public/0126/P1600161/016/BBHBasicsANDPFullAuth.pdf), Annalen der Physik (2017). Inspiral, merger and ringdown physics.

- Suvi Gezari, [Tidal Disruption Events](https://doi.org/10.1146/annurev-astro-111720-030029), Annual Review of Astronomy and Astrophysics (2021). Stellar disruption, fallback and observed transients.
- A. Tchekhovskoy, R. Narayan and J. C. McKinney, [Efficient Generation of Jets from Magnetically Arrested Accretion on a Rapidly Spinning Black Hole](https://doi.org/10.1111/j.1745-3933.2011.01147.x), Monthly Notices of the Royal Astronomical Society (2011). Relativistic jet power and rotational-energy extraction.
- E. Berti, V. Cardoso and A. O. Starinets, [Quasinormal Modes of Black Holes and Black Branes](https://arxiv.org/abs/0905.2975), Classical and Quantum Gravity (2009). Black hole perturbations and ringdown.
- S. A. Teukolsky, [Rotating Black Holes: Separable Wave Equations for Gravitational and Electromagnetic Perturbations](https://authors.library.caltech.edu/records/4hw5r-ef190), Physical Review Letters (1972). Kerr perturbation equations.
- A. Almheiri et al., [The Entropy of Hawking Radiation](https://arxiv.org/abs/2006.06872), Reviews of Modern Physics (2021). Fine-grained gravitational entropy and the information problem.

**Key takeaway:** The Einstein field equations determine black hole spacetime geometry. Geodesic dynamics describes orbits, photon propagation and observable shadows. Thermodynamics and semiclassical quantum theory give black holes entropy and a predicted Hawking temperature. Accretion and plasma physics explain much of their electromagnetic activity, while binary dynamics and gravitational waves reveal their masses, spins and mergers.
