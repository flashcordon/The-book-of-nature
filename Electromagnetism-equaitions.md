# The main equations of electromagnetism

The following are the main equations of classical electromagnetism, expressed in the International System of Units (SI), with a plain-language explanation of each. Unless otherwise specified, the equations use the vacuum constants and total charge and current densities.

## 1. Maxwell's four equations

These equations describe how electric charges and currents produce fields, and how electric and magnetic fields interact.

### 1.1. Gauss's law for electricity

**Differential form:**

$$
\nabla\cdot\vec{E}=\frac{\rho}{\varepsilon_0}
$$

**Integral form:**

$$
\oiint_S\vec{E}\cdot d\vec{S}
=\frac{Q_{\mathrm{enc}}}{\varepsilon_0}
$$

**In plain language:** Electric charges are sources or sinks of the electric field. Positive charges produce outward electric flux, while negative charges produce inward electric flux.

### 1.2. Gauss's law for magnetism

**Differential form:**

$$
\nabla\cdot\vec{B}=0
$$

**Integral form:**

$$
\oiint_S\vec{B}\cdot d\vec{S}=0
$$

**In plain language:** There are no isolated magnetic charges in standard classical electromagnetism. Magnetic field lines have neither sources nor sinks.

### 1.3. Maxwell–Faraday equation

**Differential form:**

$$
\nabla\times\vec{E}
=-\frac{\partial\vec{B}}{\partial t}
$$

**Integral form (for a fixed loop):**

$$
\oint_C\vec{E}\cdot d\vec{\ell}
=-\frac{d\Phi_B}{dt}
$$

**In plain language:** A magnetic field that changes over time generates a circulating electric field. This is the principle of electromagnetic induction, used in generators and transformers.

The negative sign expresses Lenz's law: the induced electromotive force drives a current, when a conducting circuit is present, whose magnetic effect opposes the change in magnetic flux that produced it.

### 1.4. Maxwell–Ampère equation

**Differential form:**

$$
\nabla\times\vec{B}
=\mu_0\vec{J}
+\mu_0\varepsilon_0\frac{\partial\vec{E}}{\partial t}
$$

**Integral form (for a fixed surface):**

$$
\oint_C\vec{B}\cdot d\vec{\ell}
=\mu_0 I_{\mathrm{enc}}
+\mu_0\varepsilon_0\frac{d\Phi_E}{dt}
$$

**In plain language:** An electric current or an electric field that changes over time generates a circulating magnetic field.

## 2. Electromagnetic forces

### 2.1. Lorentz force

$$
\vec{F}=q(\vec{E}+\vec{v}\times\vec{B})
$$

**In plain language:** A charged particle placed in an electromagnetic field experiences two contributions to the force:

- An electric force proportional to its charge and the electric field.
- A magnetic force perpendicular to both its velocity and the magnetic field, when that force is nonzero.

### 2.2. Coulomb's law

$$
\vec{F}_{1\rightarrow2}
=\frac{1}{4\pi\varepsilon_0}
\frac{q_1q_2}{r^2}\hat{r}_{12}
$$

**In plain language:** Two stationary electric charges attract each other if they have opposite signs and repel each other if they have the same sign. The magnitude of this force decreases with the square of the distance between them.

### 2.3. Magnetic force on a current-carrying conductor (Laplace force)

$$
d\vec{F}=I\,d\vec{\ell}\times\vec{B}
$$

**In plain language:** A conductor carrying an electric current can experience a force when placed in a magnetic field.

## 3. Generation of electromagnetic fields

### 3.1. Electric field of a stationary point charge

$$
\vec{E}(\vec{r})
=\frac{1}{4\pi\varepsilon_0}
\frac{q}{r^2}\hat{r}
$$

**In plain language:** An electric charge produces a radial electric field around itself, whose magnitude decreases with the square of the distance.

### 3.2. Biot–Savart law

$$
\vec{B}(\vec{r})
=\frac{\mu_0}{4\pi}
\int_C
\frac{I\,d\vec{\ell}'\times(\vec{r}-\vec{r}')}
{|\vec{r}-\vec{r}'|^3}
$$

**In plain language:** Each segment of a conductor carrying a steady current contributes to the magnetic field around it. The total magnetic field is the sum of all these contributions.

## 4. Electromagnetic potentials

### 4.1. Electric potential in electrostatics

$$
\vec{E}=-\nabla V
$$

**In plain language:** The electric field points in the direction in which the electric potential decreases most rapidly.

### 4.2. Magnetic vector potential

$$
\vec{B}=\nabla\times\vec{A}
$$

**In plain language:** The magnetic field can be described as the curl of a quantity known as the magnetic vector potential.

### 4.3. General relationship between the electric field and potentials

$$
\vec{E}=-\nabla V-\frac{\partial\vec{A}}{\partial t}
$$

**In plain language:** The electric field depends on both spatial variations in the scalar electric potential and temporal variations in the magnetic vector potential.

### 4.4. Poisson's equation in electrostatics

$$
\nabla^2V=-\frac{\rho}{\varepsilon_0}
$$

**In plain language:** The distribution of electric charges determines the spatial curvature (Laplacian) of the electric potential.

### 4.5. Laplace's equation

$$
\nabla^2V=0
$$

**In plain language:** In a region without electric charges, the electrostatic potential is a harmonic function, determined by the appropriate boundary conditions.

## 5. Electromagnetic waves

### 5.1. Electric field wave equation in a vacuum

$$
\nabla^2\vec{E}
-\frac{1}{c^2}
\frac{\partial^2\vec{E}}{\partial t^2}=0
$$

**In plain language:** In the absence of electric charges and currents, disturbances in the electric field can propagate through a vacuum at the speed of light.

### 5.2. Magnetic field wave equation in a vacuum

$$
\nabla^2\vec{B}
-\frac{1}{c^2}
\frac{\partial^2\vec{B}}{\partial t^2}=0
$$

**In plain language:** Disturbances in the magnetic field can also propagate through a vacuum at the speed of light.

### 5.3. Speed of propagation in a vacuum

$$
c=\frac{1}{\sqrt{\mu_0\varepsilon_0}}
$$

**In plain language:** The speed of electromagnetic waves in a vacuum is determined by the vacuum permittivity and vacuum permeability. This relationship helped establish that light is an electromagnetic wave.

### 5.4. Relationship between frequency and wavelength in a vacuum

$$
c=\lambda f
$$

**In plain language:** The higher the frequency of an electromagnetic wave, the shorter its wavelength.

### 5.5. Relationship between the fields of a plane wave in a vacuum

$$
\vec{B}=\frac{1}{c}\hat{k}\times\vec{E}
$$

$$
E=cB
$$

**In plain language:** In a plane electromagnetic wave propagating through a vacuum, the electric and magnetic fields are perpendicular to each other and to the direction of propagation.

## 6. Electromagnetic energy

### 6.1. Electric energy density

$$
u_E=\frac{1}{2}\varepsilon_0 E^2
$$

**In plain language:** An electric field in a vacuum stores an amount of energy per unit volume proportional to the square of its magnitude.

### 6.2. Magnetic energy density

$$
u_B=\frac{B^2}{2\mu_0}
$$

**In plain language:** A magnetic field in a vacuum also stores an amount of energy per unit volume proportional to the square of its magnitude.

### 6.3. Total electromagnetic energy density

$$
u=\frac{1}{2}\left(\varepsilon_0E^2+\frac{B^2}{\mu_0}\right)
$$

**In plain language:** The electromagnetic energy density in a vacuum is the sum of the electric and magnetic energy densities.

### 6.4. Poynting vector

$$
\vec{S}=\frac{1}{\mu_0}\vec{E}\times\vec{B}
$$

**In plain language:** The Poynting vector describes the direction and rate of electromagnetic energy flow per unit area.

### 6.5. Poynting's theorem

$$
\frac{\partial u}{\partial t}
+\nabla\cdot\vec{S}
=-\vec{J}\cdot\vec{E}
$$

**In plain language:** The change in electromagnetic energy within a region depends on the energy flowing across its boundaries and the energy exchanged with electric charges.

## 7. Conservation of electric charge

### Continuity equation

$$
\frac{\partial\rho}{\partial t}
+\nabla\cdot\vec{J}=0
$$

**In plain language:** Electric charge is conserved locally. If the net charge within a region decreases, there must be a net outward flow of electric charge across its boundaries.

## 8. Electromagnetism in matter

### 8.1. Electric displacement field

$$
\vec{D}=\varepsilon_0\vec{E}+\vec{P}
$$

**In plain language:** The electric displacement field accounts for the electric polarization of matter.

### 8.2. Magnetic field strength

$$
\vec{H}=\frac{\vec{B}}{\mu_0}-\vec{M}
$$

**In plain language:** The magnetic field strength helps distinguish the contribution of free currents from that of the magnetization of matter.

### 8.3. Constitutive relations (linear, isotropic media)

$$
\vec{D}=\varepsilon\vec{E}
$$

$$
\vec{B}=\mu\vec{H}
$$

**In plain language:** The electric and magnetic responses of a material depend on its permittivity and permeability.

### 8.4. Local form of Ohm's law

$$
\vec{J}=\sigma\vec{E}
$$

**In plain language:** In an isotropic ohmic conductor, the electric current density is proportional to the applied electric field and the material's electrical conductivity.

## Glossary of symbols

| Symbol | Meaning |
| --- | --- |
| $\vec{E}$ | Electric field |
| $\vec{B}$ | Magnetic flux density (magnetic field) |
| $\vec{F}$ | Force |
| $q, Q$ | Electric charge |
| $\rho$ | Volume charge density |
| $\vec{J}$ | Electric current density |
| $I$ | Electric current |
| $V$ | Electric potential |
| $\vec{A}$ | Magnetic vector potential |
| $\varepsilon_0$ | Vacuum permittivity |
| $\mu_0$ | Vacuum permeability |
| $\varepsilon$ | Material permittivity |
| $\mu$ | Material permeability |
| $\Phi_E, \Phi_B$ | Electric and magnetic flux |
| $c$ | Speed of light in a vacuum |
| $\lambda$ | Wavelength |
| $f$ | Frequency |
| $u$ | Energy density |
| $\vec{S}$ | Poynting vector |
| $\vec{P}$ | Electric polarization |
| $\vec{M}$ | Magnetization |
| $\vec{D}$ | Electric displacement field |
| $\vec{H}$ | Magnetic field strength |
| $\sigma$ | Electrical conductivity |
| $\vec{v}$ | Particle velocity |
| $\vec{r}, \vec{r}'$ | Observation and source positions |
| $\hat{r}_{12}$ | Unit vector pointing from charge 1 to charge 2 |
| $\hat{k}$ | Unit vector in the direction of wave propagation |
| $t$ | Time |
| $\nabla$ | Del operator (gradient when applied to a scalar) |
| $\nabla\cdot$ | Divergence |
| $\nabla\times$ | Curl |
| $\nabla^2$ | Laplacian |

**Key takeaway:** Maxwell's four equations and the Lorentz force form the foundation of classical electromagnetism. Many of the other equations follow from them under specific conditions, including those of electrostatics, magnetostatics, and electromagnetic wave propagation.
