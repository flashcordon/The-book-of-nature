# The main equations of thermodynamics

The following are the main equations of classical thermodynamics, together with a selection of fundamental equations from statistical mechanics and heat transfer. They are expressed in the International System of Units (SI), with a plain-language explanation of each and the conditions under which they apply.

**Sign convention:** Heat $Q$ is positive when supplied to a system. Work $W$ is positive when performed by the system on its surroundings. Temperatures appearing in thermodynamic formulas are absolute temperatures, measured in kelvin (K). The symbol $d$ denotes an exact differential of a state function, whereas $\delta$ denotes an infinitesimal amount of a path-dependent transfer, such as heat or work.

## 1. The four laws of thermodynamics

### 1.1. Zeroth law of thermodynamics

$$
T_A=T_B,\qquad T_B=T_C
\quad\Longrightarrow\quad T_A=T_C
$$

**In plain language:** If two systems are each in thermal equilibrium with a third system, they are in thermal equilibrium with each other. This principle makes temperature measurement possible.

### 1.2. First law of thermodynamics (conservation of energy)

**For a closed system, neglecting changes in macroscopic kinetic and potential energy:**

$$
\Delta U=Q-W
$$

**Differential form:**

$$
dU=\delta Q-\delta W
$$

**In plain language:** The change in a system's internal energy equals the heat it receives minus the work it performs. Energy is transferred or transformed, but it is not created or destroyed.

### 1.3. Second law of thermodynamics

**For a system and its surroundings, considered together as an isolated total system:**

$$
\Delta S_{\mathrm{total}}
=\Delta S_{\mathrm{system}}+\Delta S_{\mathrm{surroundings}}
\geq 0
$$

**In plain language:** The total entropy cannot decrease during a spontaneous process. It remains constant for an ideal reversible process and increases for an irreversible process.

### 1.4. Third law of thermodynamics

**For a pure perfect crystal with a unique ground state:**

$$
\lim_{T\to 0^+}S(T)=0
$$

**In plain language:** The entropy of a perfect crystal approaches zero as its temperature approaches absolute zero, provided its ground state is unique. Systems with ground-state degeneracy or residual disorder need not have zero residual entropy.

A related formulation of the third law states that absolute zero cannot be attained by a finite sequence of ordinary thermodynamic operations.

## 2. Heat, work and heat capacity

### 2.1. Pressure–volume work

$$
\delta W_{\mathrm{PV}}=P_{\mathrm{ext}}\,dV
$$

$$
W_{\mathrm{PV}}=\int_{V_1}^{V_2}P_{\mathrm{ext}}\,dV
$$

**In plain language:** A system performs mechanical work when it expands against an external pressure. Compression corresponds to negative work by the system. In the reversible limit, the external pressure equals the system's pressure.

### 2.2. Heat capacity

**Along a specified heating process:**

$$
C=\frac{\delta Q}{dT}
$$

**In plain language:** Heat capacity measures the heat needed to raise the temperature of a system by one kelvin along a given process.

### 2.3. Specific heat capacity and sensible heat

**For a specified process with no phase change:**

$$
Q=m\int_{T_1}^{T_2}c(T)\,dT
$$

**If the specific heat capacity is constant:**

$$
Q=mc\,\Delta T
$$

**In plain language:** Heating or cooling an object requires an amount of heat that depends on its mass, its specific heat capacity along the process, and its temperature change.

### 2.4. Latent heat

$$
Q=mL
$$

**In plain language:** During an equilibrium first-order phase transition of a pure substance at constant pressure, the substance can absorb or release heat without changing its temperature. The amount of heat depends on the mass undergoing the transition and the specific latent heat. Here $L$ is positive for a transition that absorbs heat and negative for the reverse transition.

### 2.5. Heat capacities at constant volume and constant pressure

**For a fixed-composition, simple compressible system:**

$$
C_V=\left(\frac{\partial U}{\partial T}\right)_{V,N}
$$

$$
C_P=\left(\frac{\partial H}{\partial T}\right)_{P,N}
$$

**In plain language:** Heat capacity at constant volume describes how internal energy changes with temperature, while heat capacity at constant pressure describes how enthalpy changes with temperature. At constant pressure, heating may also cause expansion work.

## 3. Entropy and irreversibility

### 3.1. Clausius definition of entropy

**For a reversible heat transfer:**

$$
dS=\frac{\delta Q_{\mathrm{rev}}}{T}
$$

$$
\Delta S=\int_1^2\frac{\delta Q_{\mathrm{rev}}}{T}
$$

**In plain language:** The entropy change between two equilibrium states can be calculated by dividing each infinitesimal amount of reversibly transferred heat by the absolute temperature at which the transfer occurs. Because entropy is a state function, a reversible reference path can be used even if the actual process is irreversible.

### 3.2. Clausius inequality

**For a complete thermodynamic cycle:**

$$
\oint\frac{\delta Q}{T_b}\leq 0
$$

**In plain language:** Over a complete cycle, the heat exchanges divided by their respective boundary temperatures sum to zero if there is no internal entropy production and to a negative value if entropy is produced within the system during the cycle.

### 3.3. Entropy balance

**For a closed system exchanging heat across boundaries at temperatures $T_{b,j}$:**

$$
dS=\sum_j\frac{\delta Q_j}{T_{b,j}}+d_iS
$$

$$
d_iS\geq 0
$$

**In plain language:** A system's entropy can change through heat transfer with its surroundings or through entropy produced internally by irreversible processes, such as friction, diffusion or heat transfer across a finite temperature difference.

### 3.4. Entropy production during heat transfer

**For a quantity of heat $Q>0$ transferred from a hot reservoir to a cold reservoir:**

$$
\Delta S_{\mathrm{total}}
=Q\left(\frac{1}{T_c}-\frac{1}{T_h}\right)>0
\qquad (T_h>T_c)
$$

**In plain language:** Heat flowing spontaneously from a hotter body to a colder one increases total entropy. The decrease in entropy of the hot reservoir is smaller than the increase in entropy of the cold reservoir.

## 4. Thermodynamic potentials

Thermodynamic potentials are state functions suited to different combinations of externally controlled variables.

### 4.1. Fundamental thermodynamic relation for internal energy

**For equilibrium states of a simple compressible system with possible composition changes:**

$$
dU=T\,dS-P\,dV+\sum_i\mu_i\,dN_i
$$

**In plain language:** A change in internal energy can be described in terms of changes in entropy, volume and the amounts of chemical species present. The chemical potential determines the energy contribution associated with changing the amount of each species. This is a relation between equilibrium states, not a general formula for irreversible heat and work transfers.

### 4.2. Enthalpy

$$
H=U+PV
$$

$$
dH=T\,dS+V\,dP+\sum_i\mu_i\,dN_i
$$

**In plain language:** Enthalpy combines internal energy with the pressure–volume term. For a closed, fixed-composition system heated at constant pressure with only pressure–volume work and negligible changes in bulk kinetic and potential energy, the heat supplied equals the change in enthalpy:

$$
Q_P=\Delta H
$$

### 4.3. Helmholtz free energy

$$
F=U-TS
$$

$$
dF=-S\,dT-P\,dV+\sum_i\mu_i\,dN_i
$$

**In plain language:** Helmholtz free energy is the thermodynamic potential suited to systems at fixed temperature and volume. Its decrease limits the useful non-expansion work that can be extracted from a system held at those conditions.

### 4.4. Gibbs free energy

$$
G=H-TS=U+PV-TS
$$

$$
dG=-S\,dT+V\,dP+\sum_i\mu_i\,dN_i
$$

**In plain language:** Gibbs free energy is the thermodynamic potential suited to systems at fixed temperature and pressure. Its decrease limits the useful non-expansion work available under those conditions and helps determine whether chemical reactions or phase changes can occur spontaneously.

### 4.5. Conditions for thermodynamic equilibrium

**For a closed system with no externally supplied non-expansion work:**

$$
(dF)_{T,V}\leq 0
$$

$$
(dG)_{T,P}\leq 0
$$

**In plain language:** At fixed temperature and volume, spontaneous changes tend to decrease Helmholtz free energy. At fixed temperature and pressure, they tend to decrease Gibbs free energy. Stable equilibrium corresponds to a minimum of the appropriate potential under the imposed constraints.

## 5. Maxwell relations and thermodynamic response functions

The Maxwell relations follow from equality of mixed second derivatives of thermodynamic potentials. They hold for sufficiently smooth equilibrium state functions at fixed composition.

### 5.1. Maxwell relations

**From internal energy:**

$$
\left(\frac{\partial T}{\partial V}\right)_S
=-\left(\frac{\partial P}{\partial S}\right)_V
$$

**In plain language:** The way temperature responds to volume at constant entropy is related to the way pressure responds to entropy at constant volume.

**From enthalpy:**

$$
\left(\frac{\partial T}{\partial P}\right)_S
=\left(\frac{\partial V}{\partial S}\right)_P
$$

**In plain language:** The way temperature responds to pressure at constant entropy is related to the way volume responds to entropy at constant pressure.

**From Helmholtz free energy:**

$$
\left(\frac{\partial S}{\partial V}\right)_T
=\left(\frac{\partial P}{\partial T}\right)_V
$$

**In plain language:** An entropy change caused by changing volume at constant temperature can be determined from the change in pressure caused by heating at constant volume.

**From Gibbs free energy:**

$$
\left(\frac{\partial S}{\partial P}\right)_T
=-\left(\frac{\partial V}{\partial T}\right)_P
$$

**In plain language:** The entropy response to pressure at constant temperature is directly related, with the opposite sign, to thermal expansion at constant pressure.

### 5.2. Thermal expansion coefficient

$$
\alpha=\frac{1}{V}
\left(\frac{\partial V}{\partial T}\right)_P
$$

**In plain language:** The volumetric thermal expansion coefficient measures the fractional change in volume per kelvin of temperature change at constant pressure.

### 5.3. Isothermal compressibility

$$
\kappa_T=-\frac{1}{V}
\left(\frac{\partial V}{\partial P}\right)_T
$$

**In plain language:** Isothermal compressibility measures how easily a substance can be compressed while its temperature remains constant. For an ordinary stable material, volume decreases as pressure increases.

### 5.4. General relationship between heat capacities

**For a single-phase, stable, simple compressible system at fixed composition:**

$$
C_P-C_V=\frac{TV\alpha^2}{\kappa_T}
$$

**In plain language:** The difference between the two heat capacities is determined by the material's thermal expansion and compressibility. At constant pressure, some of the heat supplied may contribute to expansion rather than increasing internal energy alone.

## 6. Equations of state and thermodynamic processes

### 6.1. Ideal gas law

$$
PV=nRT=Nk_BT
$$

**In plain language:** The pressure, volume and absolute temperature of an ideal gas are related to the amount of gas present. Raising its temperature at fixed volume increases its pressure, while raising its temperature at fixed pressure increases its volume.

### 6.2. Van der Waals equation

$$
\left(P+a\frac{n^2}{V^2}\right)(V-nb)=nRT
$$

**In plain language:** This approximate equation describes real gases by correcting the ideal gas law for two effects: intermolecular attraction, represented by $a$, and the finite volume occupied by molecules, represented by $b$.

### 6.3. Internal energy of a classical monatomic ideal gas

$$
U=\frac{3}{2}nRT=\frac{3}{2}Nk_BT
$$

**In plain language:** The internal energy of a classical monatomic ideal gas consists of the translational kinetic energy of its particles. It is proportional to the number of particles and their absolute temperature, up to an arbitrary constant energy reference.

### 6.4. Mayer's relation for an ideal gas

**For the total heat capacities of a fixed amount of ideal gas:**

$$
C_P-C_V=nR
$$

**In plain language:** Heating an ideal gas at constant pressure requires more heat per kelvin than heating it at constant volume, because the gas expands and performs mechanical work.

### 6.5. Isochoric process (constant volume)

**For a closed system with only pressure–volume work:**

$$
dV=0,\qquad W=0,\qquad Q_V=\Delta U
$$

**In plain language:** If a system is heated without changing its volume, it performs no expansion work. Neglecting changes in bulk kinetic and potential energy, the heat supplied changes its internal energy.

### 6.6. Isobaric process (constant pressure)

**For a closed system under a constant external pressure equal to its initial and final equilibrium pressures, with only pressure–volume work:**

$$
W=P(V_2-V_1)
$$

$$
Q_P=\Delta H
$$

**In plain language:** Heating or cooling at constant pressure can change both temperature and volume. Some energy may be transferred as expansion or compression work, and the heat exchanged equals the enthalpy change when changes in bulk kinetic and potential energy are negligible.

### 6.7. Reversible isothermal process (constant temperature)

**For a fixed amount of ideal gas with only pressure–volume work:**

$$
PV=\mathrm{constant}
$$

$$
W=nRT\ln\left(\frac{V_2}{V_1}\right)
$$

$$
\Delta U=0,\qquad Q=W
$$

**In plain language:** During reversible isothermal expansion, an ideal gas absorbs heat and converts it into an equal amount of work without changing its internal energy. During compression, the reverse occurs.

### 6.8. Reversible adiabatic process (no heat exchange)

**For a general adiabatic process:**

$$
Q=0,\qquad \Delta U=-W
$$

**In plain language:** An adiabatic system exchanges no heat with its surroundings. For a closed system with negligible changes in bulk kinetic and potential energy, work is accompanied by a change in internal energy.

**For a reversible adiabatic process of an ideal gas with constant heat capacities:**

$$
PV^\gamma=\mathrm{constant}
$$

$$
TV^{\gamma-1}=\mathrm{constant}
$$

$$
\gamma=\frac{C_P}{C_V}
$$

**In plain language:** When an ideal gas expands reversibly without receiving heat, it cools. When compressed reversibly without releasing heat, it warms. These power laws require a constant heat capacity ratio and do not generally hold for irreversible adiabatic processes.

### 6.9. Entropy change of an ideal gas

**For a fixed amount of ideal gas with constant heat capacities:**

$$
\Delta S=C_V\ln\left(\frac{T_2}{T_1}\right)
+nR\ln\left(\frac{V_2}{V_1}\right)
$$

**Equivalently:**

$$
\Delta S=C_P\ln\left(\frac{T_2}{T_1}\right)
-nR\ln\left(\frac{P_2}{P_1}\right)
$$

**In plain language:** The entropy change of an ideal gas can be calculated from its initial and final temperatures and volumes, or from its temperatures and pressures. The result is independent of the actual path between the two equilibrium states.

## 7. Chemical potential and phase transitions

### 7.1. Chemical potential

$$
\mu_i=\left(\frac{\partial G}{\partial N_i}\right)_{T,P,N_{j\ne i}}
$$

**In plain language:** The chemical potential is the change in Gibbs free energy per added particle of a species, at fixed temperature, pressure and amounts of the other species. When amounts are measured in moles instead of particles, the corresponding molar chemical potential is expressed in joules per mole.

### 7.2. Phase equilibrium

**For two coexisting phases of a pure substance in ordinary bulk equilibrium:**

$$
T^{(1)}=T^{(2)},\qquad
P^{(1)}=P^{(2)},\qquad
\mu^{(1)}=\mu^{(2)}
$$

**In plain language:** Two phases, such as liquid water and its vapor, coexist in equilibrium when their temperatures, pressures and chemical potentials are equal, neglecting interfacial curvature and external field effects.

### 7.3. Clapeyron equation

**Along a coexistence curve for two phases of a pure substance:**

$$
\frac{dP_{\mathrm{eq}}}{dT}
=\frac{\Delta s_m}{\Delta v_m}
=\frac{\Delta h_m}{T\,\Delta v_m}
$$

**In plain language:** The change in equilibrium transition pressure with temperature is determined by the latent heat and the molar volume change associated with the phase transition.

### 7.4. Clausius–Clapeyron equation

**For liquid–vapor equilibrium, assuming ideal vapor behavior and negligible liquid volume relative to vapor volume:**

$$
\frac{d\ln(P_{\mathrm{sat}}/P^\circ)}{dT}
\simeq\frac{\Delta h_{\mathrm{vap},m}}{RT^2}
$$

**If the molar enthalpy of vaporization is approximately constant:**

$$
\ln\left(\frac{P_2}{P_1}\right)
\simeq-\frac{\Delta h_{\mathrm{vap},m}}{R}
\left(\frac{1}{T_2}-\frac{1}{T_1}\right)
$$

**In plain language:** The saturation vapor pressure typically increases rapidly with temperature. Its rate of increase depends on the energy required to vaporize the substance. The approximations become less reliable near the critical point.

### 7.5. Gibbs free energy of a chemical reaction

**Using molar chemical potentials and signed stoichiometric coefficients:**

$$
\Delta_rG=\sum_i\nu_i\mu_{i,m}
$$

**For a reaction in terms of dimensionless activities:**

$$
\Delta_rG=\Delta_rG^\circ+RT\ln Q_r
$$

**At chemical equilibrium:**

$$
\Delta_rG=0,\qquad
\Delta_rG^\circ=-RT\ln K
$$

**In plain language:** At fixed temperature and pressure, a negative reaction Gibbs free energy favors progress in the forward direction, whereas a positive value favors the reverse direction. At equilibrium, neither direction is thermodynamically favored. This says nothing by itself about the speed of the reaction.

## 8. Heat engines, refrigerators and open systems

In this section, $Q_h$ and $Q_c$ denote positive magnitudes of heat exchanged with the hot and cold reservoirs, respectively.

### 8.1. Thermal efficiency of a heat engine

**For a cyclic engine exchanging heat with two reservoirs:**

$$
W_{\mathrm{net}}=Q_h-Q_c
$$

$$
\eta=\frac{W_{\mathrm{net}}}{Q_h}
=1-\frac{Q_c}{Q_h}
$$

**In plain language:** A heat engine converts part of the heat absorbed from a hot reservoir into useful work and releases the remaining heat to a cold reservoir. Thermal efficiency is the fraction of the incoming heat converted into net work.

### 8.2. Carnot efficiency

**For an ideal reversible engine operating between two reservoirs:**

$$
\eta_{\mathrm{Carnot}}=1-\frac{T_c}{T_h}
$$

$$
\eta\leq\eta_{\mathrm{Carnot}}
$$

**In plain language:** No heat engine operating between two fixed reservoir temperatures can exceed the efficiency of a reversible Carnot engine. This maximum efficiency increases when the cold reservoir is colder or the hot reservoir is hotter.

### 8.3. Coefficient of performance of a refrigerator

$$
\mathrm{COP}_{\mathrm{ref}}=\frac{Q_c}{W_{\mathrm{in}}}
$$

**For a reversible refrigerator:**

$$
\mathrm{COP}_{\mathrm{ref,Carnot}}=\frac{T_c}{T_h-T_c}
$$

**In plain language:** A refrigerator uses work to extract heat from a cold reservoir and transfer it to a warmer one. Its coefficient of performance measures how much heat it removes per unit of work supplied.

### 8.4. Coefficient of performance of a heat pump

$$
\mathrm{COP}_{\mathrm{HP}}=\frac{Q_h}{W_{\mathrm{in}}}
$$

**For a reversible heat pump:**

$$
\mathrm{COP}_{\mathrm{HP,Carnot}}=\frac{T_h}{T_h-T_c}
$$

**In plain language:** A heat pump uses work to transfer heat into a warmer space. Its coefficient of performance measures the heat delivered per unit of work supplied. Because it transfers heat as well as converting work into heat, this ratio can exceed one.

### 8.5. Energy balance for an open system

**For a fixed control volume with steady flow:**

$$
\dot{Q}-\dot{W}_{\mathrm{shaft}}
=\sum_{\mathrm{out}}\dot{m}
\left(h+\frac{v^2}{2}+gz\right)
-\sum_{\mathrm{in}}\dot{m}
\left(h+\frac{v^2}{2}+gz\right)
$$

**In plain language:** In a steady-flow system, such as a turbine or compressor, net heat supplied minus shaft work produced equals the net energy carried out by the flowing matter. This energy includes specific enthalpy, kinetic energy and gravitational potential energy. The equation assumes no other work modes.

### 8.6. Entropy balance for an open system

**For a fixed control volume with steady flow:**

$$
0=\sum_{\mathrm{in}}\dot{m}s-\sum_{\mathrm{out}}\dot{m}s
+\sum_j\frac{\dot{Q}_j}{T_{b,j}}+\dot{S}_{\mathrm{gen}}
$$

$$
\dot{S}_{\mathrm{gen}}\geq 0
$$

**In plain language:** Entropy enters and leaves with flowing matter and through heat exchange. Irreversible processes inside the control volume produce additional entropy. In steady operation, these contributions balance so that the entropy stored inside the control volume stays constant.

## 9. Heat transfer

These equations describe how thermal energy is transported, complementing equilibrium thermodynamics.

### 9.1. Fourier's law of heat conduction

**For an isotropic material:**

$$
\vec{q}=-k_{\mathrm{th}}\nabla T
$$

**In plain language:** Heat flows by conduction from regions of higher temperature toward regions of lower temperature. The rate of heat flow per unit area depends on the temperature gradient and the material's thermal conductivity.

### 9.2. Heat diffusion equation

**For a stationary homogeneous solid with constant thermal properties and no internal heat sources:**

$$
\frac{\partial T}{\partial t}=D_{\mathrm{th}}\nabla^2T
$$

$$
D_{\mathrm{th}}=\frac{k_{\mathrm{th}}}{\rho_m c_P}
$$

**In plain language:** Temperature differences within a material tend to even out over time through heat conduction. Thermal diffusivity measures how quickly these temperature changes spread. Here $c_P$ denotes the mass-specific heat capacity used in the ordinary solid heat-transfer model.

### 9.3. Newton's law of cooling

**For convective heat transfer from a surface:**

$$
\dot{Q}_{\mathrm{out}}=h_{\mathrm{conv}}A(T_s-T_\infty)
$$

**In plain language:** The rate at which heat is transferred between a surface and a surrounding fluid is proportional to their temperature difference and the surface area. The heat transfer coefficient depends on the fluid and flow conditions.

### 9.4. Stefan–Boltzmann law

**For the total thermal radiation emitted by a blackbody:**

$$
\frac{P_{\mathrm{rad}}}{A}=\sigma_{\mathrm{SB}}T^4
$$

**For a gray surface exchanging radiation with a much larger isothermal black enclosure:**

$$
P_{\mathrm{net,out}}
=\varepsilon_{\mathrm{rad}}\sigma_{\mathrm{SB}}A
(T^4-T_{\mathrm{env}}^4)
$$

**In plain language:** The thermal radiation emitted by an ideal blackbody increases with the fourth power of its absolute temperature. For a real gray surface, the net radiative exchange also depends on its emissivity and the temperature of its surroundings.

## 10. Statistical foundations of thermodynamics

Statistical mechanics connects macroscopic thermodynamic quantities to the microscopic states of matter.

### 10.1. Boltzmann entropy

**For equally probable accessible microstates:**

$$
S=k_B\ln\Omega
$$

**In plain language:** Entropy measures how many microscopic configurations are compatible with a macroscopic state. More accessible microstates correspond to greater entropy.

### 10.2. Gibbs entropy

**For a discrete probability distribution over microstates:**

$$
S=-k_B\sum_i p_i\ln p_i
$$

**In plain language:** Statistical entropy measures uncertainty about which microscopic state a system occupies. It reduces to Boltzmann's formula when all accessible microstates are equally probable.

### 10.3. Boltzmann distribution

**For a system in thermal equilibrium with a reservoir at temperature $T$:**

$$
p_i=\frac{e^{-E_i/(k_BT)}}{Z}
$$

**In plain language:** At positive absolute temperature, microscopic states with lower energy are more probable than individual higher-energy states. As temperature increases, the probabilities of higher-energy states become larger relative to those of lower-energy states.

### 10.4. Canonical partition function

$$
Z=\sum_i e^{-E_i/(k_BT)}
$$

**In plain language:** The partition function sums the statistical weights of all microscopic states accessible to a system in the canonical ensemble. It normalizes their probabilities and contains information from which many thermodynamic quantities can be calculated.

### 10.5. Internal energy and the partition function

**For a fixed Hamiltonian in the canonical ensemble:**

$$
\beta=\frac{1}{k_BT}
$$

$$
U=\langle E\rangle
=-\left(\frac{\partial\ln Z}{\partial\beta}\right)_{V,N}
$$

**In plain language:** The internal energy is the statistically weighted average of all microscopic energies. It can be calculated from the way the partition function changes with inverse temperature.

### 10.6. Helmholtz free energy and the partition function

$$
F=-k_BT\ln Z
$$

**In plain language:** The Helmholtz free energy of a system in the canonical ensemble is determined by its partition function. This equation provides a direct link between microscopic statistics and macroscopic thermodynamics.

### 10.7. Equipartition of energy

**For classical quadratic degrees of freedom in thermal equilibrium:**

$$
\langle E_{\mathrm{quadratic}}\rangle
=\frac{1}{2}k_BT
$$

**If a system has $f$ independent quadratic energy contributions per particle:**

$$
U=\frac{f}{2}Nk_BT
$$

**In plain language:** Each independent quadratic contribution to the energy of a classical system has an average thermal energy of one-half of Boltzmann's constant multiplied by the absolute temperature. Quantum effects can invalidate this relation, particularly at low temperatures.

## Glossary of symbols

| Symbol | Meaning |
| --- | --- |
| $T$ | Absolute temperature (K) |
| $P$ | Pressure (Pa) |
| $V$ | Volume (m³) |
| $U$ | Internal energy (J) |
| $Q$ | Heat transferred (J) |
| $W$ | Work performed by the system (J) |
| $S$ | Entropy (J/K) |
| $H$ | Enthalpy (J) |
| $F$ | Helmholtz free energy (J) |
| $G$ | Gibbs free energy (J) |
| $C, C_V, C_P$ | Total heat capacities (J/K) |
| $c, c_P$ | Mass-specific heat capacity (J/(kg·K)) |
| $m$ | Mass (kg) |
| $L$ | Specific latent heat (J/kg) |
| $n$ | Amount of substance (mol) |
| $N, N_i$ | Number of particles, or number of particles of species $i$ |
| $R$ | Molar gas constant (approximately 8.314 J/(mol·K)) |
| $k_B$ | Boltzmann constant (exactly $1.380649\times10^{-23}$ J/K) |
| $\mu_i$ | Chemical potential per particle (J) |
| $\mu_{i,m}$ | Molar chemical potential (J/mol) |
| $\alpha$ | Volumetric thermal expansion coefficient (1/K) |
| $\kappa_T$ | Isothermal compressibility (1/Pa) |
| $\gamma$ | Heat capacity ratio, $C_P/C_V$ |
| $a,b$ | Van der Waals attraction and excluded-volume parameters |
| $\Delta s_m$ | Molar entropy change (J/(mol·K)) |
| $\Delta v_m$ | Molar volume change (m³/mol) |
| $\Delta h_m$ | Molar enthalpy change (J/mol) |
| $\nu_i$ | Signed stoichiometric coefficient of species $i$ |
| $Q_r$ | Dimensionless reaction quotient |
| $K$ | Dimensionless equilibrium constant |
| $P_{\mathrm{sat}}$ | Saturation vapor pressure (Pa) |
| $P^\circ$ | Fixed reference pressure (Pa) |
| $\eta$ | Thermal efficiency |
| $T_h,T_c$ | Hot and cold reservoir temperatures (K) |
| $\mathrm{COP}$ | Coefficient of performance |
| $h$ | Mass-specific enthalpy (J/kg) |
| $s$ | Mass-specific entropy (J/(kg·K)) |
| $\dot{m}$ | Mass flow rate (kg/s) |
| $\dot{Q},\dot{W}$ | Heat transfer rate and work rate (W) |
| $v$ | Flow speed (m/s) |
| $g$ | Gravitational acceleration (m/s²) |
| $z$ | Elevation (m) |
| $\vec{q}$ | Conductive heat flux (W/m²) |
| $k_{\mathrm{th}}$ | Thermal conductivity (W/(m·K)) |
| $D_{\mathrm{th}}$ | Thermal diffusivity (m²/s) |
| $\rho_m$ | Mass density (kg/m³) |
| $h_{\mathrm{conv}}$ | Convective heat transfer coefficient (W/(m²·K)) |
| $A$ | Surface area (m²) |
| $\sigma_{\mathrm{SB}}$ | Stefan–Boltzmann constant (approximately $5.6704\times10^{-8}$ W/(m²·K⁴)) |
| $\varepsilon_{\mathrm{rad}}$ | Thermal emissivity |
| $\Omega$ | Number of accessible microstates |
| $p_i$ | Probability of microstate $i$ |
| $E_i$ | Energy of microstate $i$ (J) |
| $Z$ | Canonical partition function |
| $\beta$ | Inverse thermal energy, $1/(k_BT)$ |
| $f$ | Number of independent quadratic energy contributions per particle |
| $\nabla$ | Gradient operator, when applied to a scalar field |
| $\nabla^2$ | Laplacian operator |

**Key takeaway:** The first law describes the conservation of energy, the second law establishes the direction and limits of spontaneous processes, the zeroth law defines thermal equilibrium, and the third law describes the limiting behavior of entropy at absolute zero. Thermodynamic potentials, equations of state and statistical mechanics extend these principles to the behavior of matter, phase transitions, engines and microscopic systems.
