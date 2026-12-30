(sec_chemical_equilibrium)=
## Chemical equilibrium

To close the system of equations of a reacting mixture whose products are not fixed in advance, as in the {ref}`rich combustion at low temperature <sec_low_temperature_model>`, the element balances are not enough: the condition of chemical equilibrium has to be imposed on the reaction. This section develops that condition.

---

(subsec_criterion_chemical_equilibrium)=
### Criterion of chemical equilibrium

As mentioned when the fundamental concepts of thermodynamics were introduced, equilibrium of a certain type means the absence of changes of that type when the system is isolated. An isolated system is in **mechanical equilibrium** if there are no changes of pressure (of force) when it is isolated, and in **thermal equilibrium** if there are no changes of temperature. The conditions for mechanical and thermal equilibrium are immediate to establish and apply, but there are other types of equilibrium for which the conditions are not so obvious. One of them is **phase equilibrium**, in which there are no changes in the phases of the components of the system (no phase change takes place); another is **chemical equilibrium**, in which there are no changes in the chemical composition.

These two types of equilibrium are more complex to evaluate than mechanical and thermal equilibrium. Chemical equilibrium is related to the second law of thermodynamics, more precisely to the principle of the increase of entropy. This principle, however, only serves for reacting systems under adiabatic conditions, for which chemical equilibrium is reached when the entropy of the system reaches a maximum. When the reacting system is not adiabatically isolated (the most common practical cases, and the most interesting ones), the criterion of maximum entropy no longer holds, and a more general criterion of equilibrium is needed.

To see this more clearly, consider a generic combustion equation in which carbon monoxide, CO, oxygen, O$_2$, and carbon dioxide, CO$_2$, take part, the combustion of the first two being the cause of the third. The stoichiometric equation reads

(eq_comb_co_co2)=
$$\text{CO}+\tfrac{1}{2}\,\text{O}_2\rightleftharpoons \text{CO}_2$$

This reaction is possible, but it is not the only possibility: some of the CO$_2$ present in the combustion chamber could dissociate into CO and O$_2$, or no reaction at all could take place, the whole system remaining in equilibrium. It seems that, even knowing the temperature, the pressure and the composition (and, therefore, the state) of the system, one cannot predict whether it is in chemical equilibrium or not. Assume, however, that the mixture is in equilibrium at a given pressure and temperature; that is, its chemical composition does not change unless the temperature or the pressure change. In general, a reacting mixture has different equilibrium compositions at different pressures and temperatures, which is why, when the concept of chemical equilibrium of reacting systems is considered, the systems are taken to be at a fixed pressure and temperature.

With this definition, and taking the heat transferred to the system as positive, the principle of the increase of entropy for any type of system (reacting or not) states that

(eq_comb_entropy_increase)=
$$\text{d}S_\text{sys}{}\geq{}\frac{\delta Q}{T}$$

For an adiabatic system (such as a system together with its surroundings, which form an isolated whole), the expression reduces to $\text{d}S_\text{sys} \geq 0$: a chemical reaction that takes place in an adiabatic chamber evolves towards higher values of entropy, and it stops when the entropy reaches a maximum. Entropy is thus a very useful property for the analysis of adiabatic reacting systems.

When the reacting system exchanges heat, the principle of the increase of entropy becomes impractical, since it requires knowing the heat transferred between the system and its surroundings. It is more useful to derive a criterion of chemical equilibrium based only on the properties of the reacting system. Consider, then, a generic simple (in the thermodynamic sense, only one relevant mode of work), compressible system (reacting or not) with a fixed amount of mass, whose relevant modes of work are quasi-static, at a temperature $T$ and a pressure $P$. Combining the first and second laws for this system:

(eq_comb_first_second)=
$$\left.\begin{array}{l}\delta Q-P\,\text{d}V{}={}\text{d}U\\[2pt] \text{d}S_\text{sys}\geq \dfrac{\delta Q}{T}\end{array}\right\}\quad \text{d}U+P\,\text{d}V-T\,\text{d}S{}\leq{}0$$

On the other hand, the differential of the Gibbs function, $G = H - TS$ (also called Gibbs free energy or free enthalpy; a thermodynamic potential, i.e. a state property, that gives the maximum reversible work that a thermodynamic system can perform at constant temperature and pressure), at constant temperature and pressure is

(eq_comb_dG)=
$$(\text{d}G)_{T,P}{}={}\text{d}H-T\,\text{d}S-S\,\underbrace{\text{d}T}_{0}{}={}\big(\text{d}U+P\,\text{d}V+V\,\underbrace{\text{d}P}_{0}\big)-T\,\text{d}S{}={}\text{d}U+P\,\text{d}V-T\,\text{d}S$$

so, combining it with the previous expression, the differential of the Gibbs function must be negative, $(\text{d}G)_{T,P} \leq 0$. A chemical reaction at a given pressure and temperature therefore proceeds towards lower values of the Gibbs function, and it stops when the minimum is reached ({numref}`fig-comb-gibbs-minimum`). The criterion of chemical equilibrium of a generic reacting system is

(eq_comb_dG_zero)=
$$(\text{d}G)_{T,P}{}={}0$$

:::{figure} 5_combustion_figs/comb_gibbs_minimum.svg
:name: fig-comb-gibbs-minimum
:width: 75%
:align: center

Gibbs function of 1 kmol of CO and ½ kmol of O$_2$ at 3000 K and 1 atm against the extent of reaction $\varepsilon$ (kmol of CO$_2$ formed): from either side, the reaction evolves with $(\text{d}G)_{T,P} < 0$ towards the minimum, reached at $\varepsilon = 0.56$ (computed for ideal gases with NASA Glenn data).
:::

A chemical reaction at a given pressure and temperature cannot evolve towards increasing values of the Gibbs function, since that would violate the second law of thermodynamics. Note, too, that if the pressure or the temperature change, the chemical equilibrium changes as well: the reacting system adopts a new equilibrium state, the state of minimum Gibbs free energy at the new pressure and temperature.

---

(subsec_equilibrium_condition)=
### Equilibrium condition of a reaction

To obtain a relation between the equilibrium compounds in terms of the properties of the individual compounds, consider a generic mixture of four compounds A, B, C and D that coexist in equilibrium at a given pressure and temperature, with $N_\text{A}$, $N_\text{B}$, $N_\text{C}$ and $N_\text{D}$ moles, respectively. Consider, finally, that a reaction takes place to an infinitesimal extent, in which differential amounts of the compounds A and B (the reactants) turn into C and D while temperature and pressure remain constant:

(eq_comb_dN_reaction)=
$$\text{d}N_\text{A}\,\text{A}+\text{d}N_\text{B}\,\text{B}\rightleftharpoons \text{d}N_\text{C}\,\text{C}+\text{d}N_\text{D}\,\text{D}$$

The criterion of equilibrium states that the differential of the Gibbs function must be zero, that is,

(eq_comb_dG_sum)=
$$(\text{d}G)_{T,P}{}={}\sum(\text{d}G_i)_{T,P}{}={}\sum\left(\bar{g}_i\,\text{d}N_i\right)_{T,P}{}={}0$$

or, in other words,

(eq_comb_dG_ABCD)=
$$\bar{g}_\text{C}\,\text{d}N_\text{C}+\bar{g}_\text{D}\,\text{d}N_\text{D}+\bar{g}_\text{A}\,\text{d}N_\text{A}+\bar{g}_\text{B}\,\text{d}N_\text{B}{}={}0$$

where the $\bar{g}$'s are the molar Gibbs functions (or chemical potentials; the chemical potential is the change of energy of the system when one additional particle is introduced into it at constant pressure and temperature).

To find a relation between the molar differentials $\text{d}N$, the corresponding (theoretical) stoichiometric equation is used:

(eq_comb_reaction_generic)=
$$\nu_\text{A}\,\text{A}+\nu_\text{B}\,\text{B}\rightleftharpoons \nu_\text{C}\,\text{C}+\nu_\text{D}\,\text{D}$$

where the $\nu$'s are the stoichiometric coefficients, which are easily evaluated once the reaction is specified. The stoichiometric reaction plays an important role in determining the equilibrium composition of the reacting mixture, since the change in the number of moles of the compounds is proportional to the stoichiometric coefficients:

(eq_comb_dN)=
$$\text{d}N_\text{A}{}={}-\varepsilon\,\nu_\text{A}\qquad \text{d}N_\text{B}{}={}-\varepsilon\,\nu_\text{B}\qquad \text{d}N_\text{C}{}={}\varepsilon\,\nu_\text{C}\qquad \text{d}N_\text{D}{}={}\varepsilon\,\nu_\text{D}$$

where $\varepsilon$ is the constant of proportionality and represents the **extent** to which the reaction takes place. The minus sign in the infinitesimal changes of A and B expresses that the number of moles of the reactants decreases during the reaction, whereas the plus sign of C and D expresses the opposite: the number of moles of the products increases. As an example, take C$_2$H$_6$ and O$_2$ as reactants and CO$_2$ and H$_2$O as products (a stoichiometric combustion, unlike the non-stoichiometric case considered so far, but the example serves to illustrate what the constant of proportionality represents). The reaction of 1 μmol of C$_2$H$_6$ results in an increase of 2 μmol of CO$_2$ and 3 μmol of H$_2$O and a decrease of 3.5 μmol of O$_2$, according to the balanced stoichiometric equation

(eq_comb_ethane)=
$$\text{C}_2\text{H}_6+3.5\,\text{O}_2\rightleftharpoons 2\,\text{CO}_2+3\,\text{H}_2\text{O}$$

that is, the change in the number of moles of each component is one millionth of its stoichiometric coefficient ($\varepsilon = 10^{-6}$ mol).

Substituting these relations into the equilibrium condition derived above gives

(eq_comb_eq_cond)=
$$\nu_\text{C}\,\bar{g}_\text{C}+\nu_\text{D}\,\bar{g}_\text{D}-\nu_\text{A}\,\bar{g}_\text{A}-\nu_\text{B}\,\bar{g}_\text{B}{}={}0$$

This equation involves the stoichiometric coefficients and the molar Gibbs functions of the reactants and products, and it is the criterion for the condition of chemical equilibrium. It is valid whatever the chemical reaction and the phases of matter involved and, although it has been derived for two reactants and two products, it can be extended to any number of compounds.

---

(subsec_equilibrium_constant_ideal_gases)=
### Equilibrium constant of ideal-gas mixtures

Once the criterion of chemical equilibrium has been established, consider the (simplest) case of a mixture of ideal gases in chemical equilibrium at a given pressure and temperature. As with entropy, the Gibbs function of an ideal gas depends on both its pressure and its temperature. The values of the Gibbs function of a compound are tabulated against temperature at a reference pressure, usually 1 atm, so the variation of the Gibbs function of an ideal gas with pressure at a given temperature can be found from the definition of the Gibbs function ($\bar{g} = \bar{h} - T\bar{s}$) and the change of entropy in isothermal processes ($\Delta\bar{s} = -R_u\ln(P_2/P_1)$). The variation with pressure has to be determined for two reasons:

* The values are tabulated against temperature at a given pressure, so their dependence on pressure has to be computed in some way.
* In a gas mixture, each compound is at its own partial pressure, which is the pressure at which the Gibbs function must be evaluated to impose the condition of chemical equilibrium.

The variation of the Gibbs function with pressure at a given temperature is therefore

(eq_comb_dg_pressure)=
$$(\Delta\bar{g})_T{}={}\underbrace{\Delta\bar{h}}_{0}-T\,(\Delta\bar{s})_T{}={}-T\,(\Delta\bar{s})_T{}={}R_u\,T\ln\frac{P_2}{P_1}$$

where the change of enthalpy is zero because $\Delta\bar{h} = \Delta(\bar{u} + P\bar{v}) = \Delta\bar{u} + \Delta(P\bar{v})$ and, for ideal gases, $\bar{u} = \bar{u}(T)$ and $P\bar{v} = R_u T$, so both terms vanish at constant temperature.

The Gibbs function of a generic compound of the ideal-gas mixture, at the temperature $T$ and at its partial pressure $P_i$, can thus be expressed as

(eq_comb_gi)=
$$\bar{g}_i(T,P_i){}={}\bar{g}_i^{\,*}(T)+R_u\,T\ln P_i$$

where $\bar{g}_i^{\,*}(T)$ is the Gibbs function of the compound $i$ at 1 atm and temperature $T$, and the partial pressure $P_i$ is also given in atmospheres. Substituting this expression into the Gibbs function of each component of the equilibrium equation:

(eq_comb_eq_cond_P)=
$$\nu_\text{C}\big[\bar{g}_\text{C}^{\,*}(T)+R_uT\ln P_\text{C}\big]+\nu_\text{D}\big[\bar{g}_\text{D}^{\,*}(T)+R_uT\ln P_\text{D}\big]-\nu_\text{A}\big[\bar{g}_\text{A}^{\,*}(T)+R_uT\ln P_\text{A}\big]-\nu_\text{B}\big[\bar{g}_\text{B}^{\,*}(T)+R_uT\ln P_\text{B}\big]{}={}0$$

and calling, for convenience,

(eq_comb_dGstar)=
$$\Delta G^*(T){}={}\nu_\text{C}\,\bar{g}_\text{C}^{\,*}(T)+\nu_\text{D}\,\bar{g}_\text{D}^{\,*}(T)-\nu_\text{A}\,\bar{g}_\text{A}^{\,*}(T)-\nu_\text{B}\,\bar{g}_\text{B}^{\,*}(T)$$

one obtains

(eq_comb_dGstar_lnP)=
$$\Delta G^*(T){}={}-R_u\,T\left(\nu_\text{C}\ln P_\text{C}+\nu_\text{D}\ln P_\text{D}-\nu_\text{A}\ln P_\text{A}-\nu_\text{B}\ln P_\text{B}\right){}={}-R_u\,T\ln\frac{P_\text{C}^{\nu_\text{C}}\,P_\text{D}^{\nu_\text{D}}}{P_\text{A}^{\nu_\text{A}}\,P_\text{B}^{\nu_\text{B}}}$$

where the last step simply rewrites the sum of logarithms as the logarithm of a product of powers. The **equilibrium constant** of the chemical equilibrium of an ideal-gas mixture is defined as

(eq_comb_Kp_def)=
$$K_P{}={}\frac{P_\text{C}^{\nu_\text{C}}\,P_\text{D}^{\nu_\text{D}}}{P_\text{A}^{\nu_\text{A}}\,P_\text{B}^{\nu_\text{B}}}$$

which, finally, gives the condition of chemical equilibrium the form

(eq_comb_Kp)=
$$K_P{}={}\exp\left(-\frac{\Delta G^*(T)}{R_u\,T}\right)$$

The equilibrium constant $K_P$ of an ideal-gas mixture at a given temperature can thus be determined from the change of the Gibbs function at that temperature, referred to the standard state.

What is interesting, however, is that once the equilibrium constant is known, it can be used to determine the equilibrium composition of the ideal-gas mixture, which was the purpose of introducing the concept of chemical equilibrium in the first place. This requires bringing back the concept of mole fraction: expressing the partial pressures of the components in terms of their mole fractions, according to Dalton's law ($P_i = P\,N_i/N_\text{total}$),

(eq_comb_Kp_N)=
$$K_P{}={}\frac{N_\text{C}^{\nu_\text{C}}\,N_\text{D}^{\nu_\text{D}}}{N_\text{A}^{\nu_\text{A}}\,N_\text{B}^{\nu_\text{B}}}\left(\frac{P}{N_\text{total}}\right)^{\Delta\nu},\qquad \Delta\nu{}={}\nu_\text{C}+\nu_\text{D}-\nu_\text{A}-\nu_\text{B}$$

---

(subsec_remarks_Kp)=
### Remarks on the equilibrium constant of ideal-gas mixtures

The equilibrium constant of ideal-gas mixtures can be interpreted to draw some preliminary conclusions about how these mixtures behave.

* $K_P$ **depends only on temperature**, $K_P = K_P(T)$. It is independent of the equilibrium pressure of the mixture and it is not affected by the presence of inert gases, since it depends explicitly on $\Delta G^*(T)$, which depends only on temperature and is zero for inert gases. The following reactions, therefore, have the same equilibrium constant:

(eq_comb_same_Kp)=
$$\begin{array}{ll}\text{H}_2+\tfrac{1}{2}\,\text{O}_2\rightleftharpoons \text{H}_2\text{O} & \text{at 1 atm}\\ \text{H}_2+\tfrac{1}{2}\,\text{O}_2\rightleftharpoons \text{H}_2\text{O} & \text{at 5 atm}\\ \text{H}_2+\tfrac{1}{2}\,\text{O}_2+3\,\text{N}_2\rightleftharpoons \text{H}_2\text{O}+3\,\text{N}_2 & \text{at 3 atm}\\ \text{H}_2+2\,\text{O}_2+5\,\text{N}_2\rightleftharpoons \text{H}_2\text{O}+1.5\,\text{O}_2+5\,\text{N}_2 & \text{at 2 atm}\end{array}$$

* **The $K_P$ of the reverse reaction is $1/K_P$**, since reactants and products swap places in the equation and the terms of the numerator of the constant go to the denominator, and vice versa. For example, the $K_P$ of the formation of water from hydrogen and oxygen and that of the reverse reaction (the formation of hydrogen and oxygen from water) are, at 1000 K,

(eq_comb_Kp_reverse)=
$$\begin{array}{lll}K_P{}={}1.147\cdot10^{10} & \text{for}\ \ \text{H}_2+\tfrac{1}{2}\,\text{O}_2\rightleftharpoons \text{H}_2\text{O} & \text{at 1000 K}\\ K_P{}={}8.718\cdot10^{-11} & \text{for}\ \ \text{H}_2\text{O}\rightleftharpoons \text{H}_2+\tfrac{1}{2}\,\text{O}_2 & \text{at 1000 K}\end{array}$$

* **The larger $K_P$, the more complete the reaction.** If the equilibrium composition consists mainly of product gases, their partial pressures are much larger than those of the reactants, which means a large $K_P$. In the limiting case of a complete reaction (no reactant gases left in the equilibrium mixture), $K_P$ tends to infinity. Conversely, small values of $K_P$ indicate that the reaction does not take place, at least not to a noticeable extent, so reactions with a low equilibrium constant at a given temperature can be neglected. A reaction with $K_P > 1000$ (or $\ln K_P > 7$) is usually assumed to proceed to completion, whereas one with $K_P < 0.001$ (or $\ln K_P < -7$) is assumed not to take place. The combination of hydrogen and oxygen into water goes to completion at 1000 K ($\ln K_P = 23.2$), whereas the reverse reaction does not ({numref}`fig-comb-lnKp-T`).

:::{figure} 5_combustion_figs/comb_lnKp_T.svg
:name: fig-comb-lnKp-T
:width: 85%
:align: center

$\ln K_P$ of several reactions against temperature at the standard pressure of 1 bar, with the bands of practically complete ($\ln K_P > 7$) and negligible ($\ln K_P < -7$) reactions: the formation of H$_2$O and CO$_2$ is complete at low temperature, whereas the dissociation of O$_2$, H$_2$ and N$_2$ only becomes noticeable at a few thousand kelvin (computed with NASA Glenn data).
:::

* **The pressure of the mixture affects the equilibrium composition** (although it does not affect the value of $K_P$), as the term $P^{\Delta\nu}$ shows. At a given temperature, $K_P$ remains constant, so the numbers of moles of reactants and products must offset any change in the pressure term. The direction of the change depends on the sign of $\Delta\nu = \sum\nu_P - \sum\nu_R$: an increase of pressure at a given temperature increases the number of moles of reactants and decreases that of products if $\Delta\nu$ is positive, and the opposite occurs if $\Delta\nu$ is negative.

* **The presence of inert gases affects the equilibrium composition** (although it does not affect the value of $K_P$), as the term $(1/N_\text{total})^{\Delta\nu}$ shows, where $N_\text{total}$ is the total number of moles of the ideal-gas mixture in equilibrium, inert gases included. The sign of $\Delta\nu$ determines how the inert gases act: increasing the moles of inert gases at a given pressure and temperature decreases the moles of reactants and increases those of products if $\Delta\nu$ is positive, and the opposite occurs if $\Delta\nu$ is negative. Both effects are shown in {numref}`fig-comb-Kp-pressure` for the dissociation of CO$_2$ ($\Delta\nu = +\tfrac{1}{2}$) at 3000 K: from 1 to 100 bar the dissociated fraction of pure CO$_2$ falls from 0.44 to 0.12, and diluting it with 3.76 or 10 kmol of N$_2$ raises it, at 100 bar, to 0.19 and 0.24.

:::{figure} 5_combustion_figs/comb_Kp_pressure.svg
:name: fig-comb-Kp-pressure
:width: 75%
:align: center

Fraction of CO$_2$ dissociated into CO and ½ O$_2$ at 3000 K against pressure, for pure CO$_2$ and for 1 kmol of CO$_2$ diluted with 3.76 and 10 kmol of N$_2$; $K_P$ is the same in the three cases (computed for ideal gases with NASA Glenn data).
:::

* **When the stoichiometric coefficients of a reaction are doubled, the value of $K_P$ is squared.** Therefore, when values of $K_P$ are read from tables, the stoichiometric coefficients of the tabulated reaction must be the same as those of the equation used in the analysis. Multiplying all the stoichiometric coefficients by a constant does not affect the mass (atomic) balance, but it does affect the equilibrium constant, since the stoichiometric coefficients appear as exponents of the partial pressures in the equilibrium equation.

* **Free electrons in the equilibrium composition can be treated as an ideal gas.** At high temperatures (above 2500 K), gas molecules begin to dissociate into individual atoms and, as the temperature rises further, some atoms begin to lose electrons and ionize. Dissociation and ionization occur to a noticeable extent only at very high temperatures, and the mixture of electrons, ions and neutral atoms can be modelled as an ideal gas. This model may cease to be valid, or depart from what is observed, in the presence of electric fields, since the electrons may then be at a temperature different from that of the ions.

* **Chemical-equilibrium calculations give the equilibrium composition of a reaction, but not its rate.** It may even take years to reach chemical equilibrium. The reaction $\text{H}_2 + \tfrac{1}{2}\,\text{O}_2 \rightleftharpoons \text{H}_2\text{O}$ at 298 K has an equilibrium constant of about $10^{40}$, which suggests that a stoichiometric mixture of hydrogen and oxygen at room temperature should react to form H$_2$O and that the reaction should go to completion. The rate of that reaction, however, is so slow that in practice it does not occur; with the appropriate catalyst, the reaction can take place quickly.

---

(subsec_Kp_temperature)=
### Variation of $K_P$ with temperature

The equilibrium constant of ideal-gas mixtures, $K_P$, depends only on temperature. Its logarithm can be written in terms of the change of Gibbs free energy at a given temperature divided by $R_u T$:

(eq_comb_lnKp)=
$$\ln K_P{}={}-\frac{\Delta G^*(T)}{R_u\,T}$$

Substituting $\Delta G^*(T) = \Delta H^*(T) - T\,\Delta S^*(T)$ into this expression and differentiating:

(eq_comb_dlnKp)=
$$\frac{\text{d}(\ln K_P)}{\text{d}T}{}={}\frac{\Delta H^*(T)}{R_u\,T^2}-\frac{\text{d}\big[\Delta H^*(T)\big]}{R_u\,T\,\text{d}T}+\frac{\text{d}\big[\Delta S^*(T)\big]}{R_u\,\text{d}T}$$

At constant pressure, the second $T\text{d}S$ relation, $T\,\text{d}S = \text{d}H - V\,\text{d}P$, becomes $T\,\text{d}S = \text{d}H$ and, likewise, $T\,\text{d}[\Delta S^*] = \text{d}[\Delta H^*]$, since $\Delta S^*$ and $\Delta H^*$ are the entropy and enthalpy terms of the reactants and products. The last two terms of the relation thus cancel, and

(eq_comb_vanthoff)=
$$\frac{\text{d}(\ln K_P)}{\text{d}T}{}={}\frac{\Delta H^*(T)}{R_u\,T^2}{}={}\frac{\bar{h}_R(T)}{R_u\,T^2}$$

where $\bar{h}_R(T)$ is the enthalpy of reaction at temperature $T$. The superscript "∗", which indicates the constant pressure of 1 atm, is dropped because the enthalpy of an ideal gas depends only on temperature and is independent of pressure. This expression, known as the **van't Hoff equation**, gives the variation of $K_P$ with temperature in terms of $\bar{h}_R(T)$: exothermic reactions ($\bar{h}_R < 0$) have an equilibrium constant that decreases with temperature, and endothermic ones one that increases. Plotted against $1/T$, $\ln K_P$ is nearly a straight line of slope $-\bar{h}_R/R_u$ ({numref}`fig-comb-vanthoff`).

:::{figure} 5_combustion_figs/comb_vanthoff.svg
:name: fig-comb-vanthoff
:width: 80%
:align: center

$\ln K_P$ against $1000/T$ for the formation of CO$_2$ and H$_2$O (exothermic, $\bar{h}_R(2000\ \text{K}) = -278$ and $-251$ MJ/kmol) and of NO (endothermic, $+91$ MJ/kmol): the local slope of each curve equals $-\bar{h}_R/R_u$ (computed with NASA Glenn data).
:::

The equation is not usually integrated; instead, the dependence of $K_P$ on temperature is given in tables or by fits of the form used for the {ref}`water–gas shift reaction <eq_comb_lnK_fit>` of the low-temperature model,

(eq_comb_lnK_fit_wgs)=
$$\ln K_P{}={}2.743-\frac{1.761}{t}-\frac{1.611}{t^2}+\frac{0.2803}{t^3},\qquad t{}={}\frac{T}{1000\ \text{K}}$$

The idea put forward when the concept of chemical equilibrium was introduced is now sufficiently clear. The notion of chemical equilibrium, which leads to the zero variation of the Gibbs function as the condition of equilibrium, and the subsequent definition of the equilibrium constant and its formulation for ideal-gas mixtures, provide the additional equation that closes the system of equations to be solved to determine the equilibrium composition of a reacting system, as done for the {ref}`rich mixtures of the low-temperature model <eq_comb_n5>`.
