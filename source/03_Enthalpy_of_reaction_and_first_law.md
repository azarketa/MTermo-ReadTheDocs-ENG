(sec_enthalpy_of_reaction_first_law)=
## Enthalpy of reaction and the first law

A combustion is carried out to release energy, so the next step is to quantify it. This requires a new contribution to the energy of a system, the chemical energy stored in the bonds of its molecules, and a common reference state from which the enthalpies of all the substances taking part in a reaction are measured. With them, the enthalpies of reaction, combustion and formation, the heating values of fuels and the first law for reacting systems follow.

---

(subsec_comb_enthalpy_combustion_formation)=
### Enthalpy of combustion and enthalpy of formation

When the fundamentals of thermodynamics were described and the different forms of energy were defined, it was considered that the atoms and molecules of a system have a certain microscopic energy, independent of any external frame of reference, which can be split into several contributions. One of them is the internal energy, made up of sensible and latent energy, which is associated with the state of the system: when the system changed state, its internal energy changed too. If there was no phase change, the whole change of internal energy was due to a change of sensible internal energy and, since the latter is related to temperature, to a change in the thermal state of the system. If there was a phase change, part of the change of internal energy took place in the latent part and part in the sensible part.

Besides sensible and latent energy, however, there are other contributions to the microscopic energy of a system. One of them is the **chemical energy**, associated with the molecular structure, and another is the nuclear energy, associated with the atomic structure. Since nuclear fission or fusion processes, in which the atomic structure (and hence the elements of matter) changes, are not studied here, and attention is focused only on changes of the molecular structure, the contribution to be considered in combustion processes besides the sensible and latent energy is the chemical energy of the **chemical bonds** between the atoms of each molecule.

During a chemical reaction, some of these bonds break and others form; this is the physical mechanism by which reactants turn into products. The energy of these bonds is, in general, different for the reactants and for the products, so a process involving a chemical reaction also involves a change of chemical energy, which must be accounted for in the energy balance. Breaking the bonds of the reactants requires an energy input, the **activation energy**, which is why a fuel–air mixture must be brought to its ignition temperature before it burns; once the new bonds of the products form, the energy released or absorbed in the overall process is the change of enthalpy of the reaction ({numref}`fig-comb-energy-diagram`). Assuming, therefore, that the atoms of the elements do not change (no nuclear reactions) and neglecting any kinetic or potential contribution, the change of energy of a system during a chemical reaction is due to the change of its state and to the change of its chemical composition:

(eq_comb_energy_change)=
$$\Delta E_\text{sys}{}={}\Delta E_\text{state}+\Delta E_\text{chem}$$

If the products are at the same thermodynamic state as the reactants (same pressure and temperature), the state of the system does not change, and the whole change of energy is due to the change of the molecular structure of the gas mixture.

:::{figure} 5_combustion_figs/comb_energy_diagram.svg
:name: fig-comb-energy-diagram
:width: 100%
:align: center

Energy along the reaction path: the reactants must overcome the activation energy before the products form. (a) The combustion of methane is exothermic ($\Delta H < 0$); (b) the formation of nitric oxide from nitrogen and oxygen, which takes place in high-temperature combustion, is endothermic ($\Delta H > 0$). Reaction enthalpies at 25 °C and 1 atm computed from NASA Glenn enthalpies of formation; energy levels not to scale.
:::

In thermodynamics, the interest lies in the change of energy of a system during a process, not in the value of its energy at a given state: thermodynamics cannot provide absolute values of energy as such, only changes of energy between states. A generic state can thus be taken as the reference state, and zero energy and enthalpy can be assigned to it, so that any change of energy in another process is referred to that state. When the process involves no chemical reactions, the choice of reference state is irrelevant. When chemical reactions take place, however, the composition of the system at the end of the process is not the same as at its beginning, so the reference state matters, since it must be the same for all the components of the system. The usual choice is 25 °C and 1 atm, called the **standard reference state**. Property values at the standard reference state are denoted by a superscript (°), so that the molar enthalpy and internal energy of a given component at that state are $\bar{h}^\circ$ and $\bar{u}^\circ$, respectively (the overbar denotes a molar quantity).

When reacting systems are analysed, property values referred to the standard reference state must be used. New property tables are not needed for this: it is enough to subtract the value at the standard reference state from the value at the state of interest. For instance, the enthalpy of nitrogen at 500 K relative to the standard reference state is $\bar{h}_{500\,\text{K}} - \bar{h}^\circ = 14\,581 - 8669 = 5912$ kJ/kmol.

Consider now the formation of CO$_2$ from its elements, carbon and oxygen, during a steady-flow combustion process. Both carbon and oxygen enter the combustion chamber at 25 °C and 1 atm, that is, at the standard reference state, and the CO$_2$ formed leaves the chamber at the same state. The combustion of carbon is an exothermic reaction (heat is released, which is why coal is burned in stoves), so some heat is transferred from the combustion chamber to the surroundings during the process; if it is measured, it turns out that the formation of 1 kmol of CO$_2$ releases 393 520 kJ. In other words, the formation of CO$_2$ is an exothermic reaction that releases 393 520 kJ per kmol. Since the process involves no work of any kind, the steady-flow energy balance shows that the heat transferred during the reaction must equal the difference between the enthalpies of the products and of the reactants:

(eq_comb_q_co2)=
$$\bar{q}{}={}\bar{h}_\text{prod}-\bar{h}_\text{react}{}={}-393\,520\ \text{kJ/kmol}$$

Since products and reactants are at the same thermodynamic state, the change of enthalpy during the process is due only to the change of chemical composition. This change of enthalpy is different for each chemical reaction, so a property that represents the change of chemical energy during a reaction is useful. This property is the **enthalpy of reaction**, $h_R$, defined as **the difference between the enthalpy of the products at a given state and the enthalpy of the reactants at the same state, for a complete reaction**. For combustion reactions, the enthalpy of reaction is usually called the **enthalpy of combustion**, $h_C$, and its magnitude is the amount of heat released during a steady-flow combustion per kmol (or kg) of fuel burned completely at a given temperature and pressure:

(eq_comb_hr_hc)=
$$h_R{}={}h_C{}={}h_\text{prod}-h_\text{react}$$

which takes a value of $-393\,520$ kJ/kmol for carbon at the standard reference state. The enthalpy of combustion of any other fuel will be different at the same reference state, as will that of carbon at a state different from the standard reference state.

Although the enthalpy of combustion is a very useful property for analysing the combustion of different fuels, their wide variety makes it impractical to list $h_C$ for every possible case. Moreover, the enthalpy of combustion is not very useful when the combustion is incomplete. It is more practical, therefore, to use a more fundamental property that represents the chemical energy of an element or compound at a given reference state. This property is the **enthalpy of formation**, $\bar{h}_f$, which can be defined as **the enthalpy of a substance at a specified state due to its chemical composition**.

To tabulate enthalpies of formation, a zero enthalpy of formation is assigned to all the elements that are stable at the standard reference state, that is, $\bar{h}^\circ_f = 0$ for all of them. "Stable" means chemically stable at the standard reference state: nitrogen, for instance, exists in diatomic form, N$_2$, at 25 °C and 1 atm, so the stable form of nitrogen at the standard reference state is the diatomic one, not the monatomic one. If an element has allotropic forms, or exists in more than one stable form, the stable one must be specified; for carbon, the stable form at the standard reference state is graphite, not diamond. Back to the formation of CO$_2$ from O$_2$ and C at the standard reference state, the enthalpy change of the process was found to be $-393\,520$ kJ/kmol. Now, however, $h_\text{react} = 0$, since both reactants are stable elements at that state. Hence, the enthalpy of formation of CO$_2$ at the standard reference state is

(eq_comb_hf_co2)=
$$\bar{h}^\circ_{f,\text{CO}_2}{}={}-393\,520\ \text{kJ/kmol}$$

where the negative sign indicates that the enthalpy of 1 kmol of CO$_2$ at 25 °C and 1 atm is 393 520 kJ lower than the enthalpy of 1 kmol of C and 1 kmol of O$_2$ at the same state; that is, 393 520 kJ of chemical energy are released when C and O$_2$ combine to form CO$_2$. Thus, a negative enthalpy of formation indicates that energy is released during the formation of the compound (it forms through an exothermic reaction), whereas a positive one indicates that the compound must absorb energy to form ({numref}`fig-comb-formation-bars`). It is the enthalpy of formation that is tabulated for each compound, and the one used in the energy balances of combustion reactions or of any other reaction to be analysed thermodynamically.

:::{figure} 5_combustion_figs/comb_formation_bars.svg
:name: fig-comb-formation-bars
:width: 85%
:align: center

Enthalpies of formation at 25 °C and 1 atm of combustion products, fuels and radicals, from the NASA Glenn thermodynamic data. Negative values: energy released in the formation of the compound from its stable elements, whose enthalpy of formation is zero.
:::

---

(subsec_comb_heating_values)=
### Higher and lower heating values

A parameter frequently used in the combustion of hydrocarbons is the **heating value** of the fuel, defined as the amount of heat released when the fuel is burned completely in a steady-flow process and the products are returned to the state of the reactants. In other words, the heating value, HV, of a fuel equals the absolute value of its enthalpy of combustion:

(eq_comb_hv)=
$$\text{HV}{}={}|h_C|\qquad \text{(kJ/kg fuel)}$$

The heating value depends on the phase of the H$_2$O in the products. If the water is liquid, it is called the **higher heating value** (HHV); if it is vapour, the **lower heating value** (LHV). The reason for the names is that bringing the water to the liquid state releases its latent heat of condensation, so the higher heating value is always larger than the lower one, by the amount

(eq_comb_hhv_lhv)=
$$\text{HHV}{}={}\text{LHV}+(m\,h_{fg})_{\text{H}_2\text{O}}$$

where $m$ is the mass of H$_2$O in the products per unit mass of fuel and $h_{fg}$ is the enthalpy of vaporization of water at the temperature at which the heating value is specified (2442 kJ/kg at 25 °C). For methane, for instance, the products of 1 kg of fuel contain 2.25 kg of water, so the two heating values differ by $2.25 \times 2.442 = 5.49$ MJ/kg ({numref}`fig-comb-hhv-lhv`). The heating value, or the enthalpy of combustion, of a fuel can thus be determined from the enthalpies of formation of the components of the reacting mixture, which is why the enthalpy of formation was defined: it is a more fundamental property than the heating value or the enthalpy of reaction.

:::{figure} 5_combustion_figs/comb_hhv_lhv.svg
:name: fig-comb-hhv-lhv
:width: 90%
:align: center

Enthalpy levels of the stoichiometric combustion of methane at 25 °C, per kg of fuel: the lower heating value (water in the products as vapour) and the higher heating value (water as liquid) differ by the latent heat of the water formed (computed from NASA Glenn enthalpies of formation).
:::

---

(subsec_comb_first_law)=
### First law for steady-flow reacting systems

With the concepts described so far, the first law of thermodynamics (the energy balance) can be formulated for reacting systems such as a combustion process. The first law as such applies to both reacting and non-reacting systems, and the latter are the ones considered so far. The difference with respect to non-reacting systems is that, in a combustion process, the chemical energy of the system must be accounted for explicitly; this is done here for steady-flow systems, such as the combustion chambers considered so far.

The first step is to express the enthalpy of a generic component in a form usable for reacting systems, that is, referred to the standard reference state. When this is done properly, the enthalpy term should reduce to the enthalpy of formation $\bar{h}^\circ_f$ of the component at the standard reference state. The enthalpy of any component, on a molar basis, is therefore expressed as

(eq_comb_enthalpy_component)=
$$\text{Enthalpy}{}={}\bar{h}^\circ_f+(\bar{h}-\bar{h}^\circ)\qquad \text{(kJ/kmol)}$$

where the term in parentheses is the sensible enthalpy (the one not associated with the chemical composition) relative to the standard reference state, that is, the difference between $\bar{h}$, the sensible enthalpy at the specified state, and $\bar{h}^\circ$, the sensible enthalpy at the standard reference state ({numref}`fig-comb-enthalpy-breakdown`). This definition allows tabulated enthalpies to be used whatever the state of interest, since $\bar{h}^\circ_f$ is tabulated separately and both $\bar{h}$ and $\bar{h}^\circ$ are enthalpies at different states, but enthalpies after all. If the enthalpy of reaction or combustion were used instead, the total enthalpy could not be split into these three terms, since part of the sensible enthalpy change would be included in the enthalpy of reaction (recall that the enthalpy of reaction depends on the state of the components as well as on the reaction itself, whereas the enthalpy of formation depends only on the chemical composition of the component). The breakdown thus reads: the total enthalpy of a chemical component at a given state is the sum of three tabulated enthalpies: the enthalpy of formation at the standard reference state, which depends only on the chemical composition, the sensible enthalpy at the state of interest, and the sensible enthalpy at the standard reference state (which, having nothing to do with the chemical composition, does not correspond to the enthalpy of formation).

:::{figure} 5_combustion_figs/comb_enthalpy_breakdown.svg
:name: fig-comb-enthalpy-breakdown
:width: 60%
:align: center

Molar enthalpy of CO$_2$ against temperature, referred to the stable elements at 25 °C and 1 atm: the enthalpy of formation ($-393.5$ MJ/kmol) plus the sensible enthalpy relative to the standard reference state ($33.4$ MJ/kmol at 1000 K). NASA Glenn data.
:::

The first law, or conservation of energy, can now be formulated with this breakdown of the enthalpy. The first law for reacting systems takes a simpler form if the analysis is restricted to steady-flow open systems, since no changes of the specific volume of each component need to be considered. Taking, therefore, a steady-flow open system and neglecting the changes of kinetic and potential energy, the steady state implies the energy balance $\dot{E}_\text{in} = \dot{E}_\text{out}$ ({numref}`fig-comb-first-law`). The balance for a reacting system can be expressed as

(eq_comb_first_law_rates)=
$$\dot{Q}_\text{in}+\dot{W}_\text{in}+\sum_r \dot{n}_r\left[\bar{h}^\circ_f+(\bar{h}-\bar{h}^\circ)\right]_r{}={}\dot{Q}_\text{out}+\dot{W}_\text{out}+\sum_p \dot{n}_p\left[\bar{h}^\circ_f+(\bar{h}-\bar{h}^\circ)\right]_p$$

where $\dot{n}_r$ and $\dot{n}_p$ are the molar flow rates of the reactants and of the products, respectively. In combustion analyses it is more practical to work with quantities per mole of fuel, which are obtained by dividing each term of the equation above by the molar flow rate of the fuel, giving an equation in kJ/kmol of fuel:

(eq_comb_first_law_per_kmol)=
$$Q_\text{in}+W_\text{in}+\sum_r N_r\left[\bar{h}^\circ_f+(\bar{h}-\bar{h}^\circ)\right]_r{}={}Q_\text{out}+W_\text{out}+\sum_p N_p\left[\bar{h}^\circ_f+(\bar{h}-\bar{h}^\circ)\right]_p$$

where $N_p$ and $N_r$ are the numbers of moles of each product and reactant, respectively, per mole of fuel. Note that $N_r = 1$ for the fuel (hydrocarbon), and that the other coefficients follow from balancing the combustion equation. Taking as positive both the heat transferred to the system and the work done by the system, the energy balance can be written more compactly as

(eq_comb_first_law_q_w)=
$$Q-W{}={}\sum_p N_p\left[\bar{h}^\circ_f+(\bar{h}-\bar{h}^\circ)\right]_p-\sum_r N_r\left[\bar{h}^\circ_f+(\bar{h}-\bar{h}^\circ)\right]_r$$

More succinctly, with $H_p = \sum_p N_p\left[\bar{h}^\circ_f+(\bar{h}-\bar{h}^\circ)\right]_p$ and $H_r = \sum_r N_r\left[\bar{h}^\circ_f+(\bar{h}-\bar{h}^\circ)\right]_r$,

(eq_comb_first_law_compact)=
$$Q-W{}={}H_p-H_r$$

where the capital symbols must not be mistaken for extensive quantities: they are quantities **per mole of fuel**.

:::{figure} 5_combustion_figs/comb_first_law.svg
:name: fig-comb-first-law
:width: 75%
:align: center

Energy balance of a steady-flow reacting system per kmol of fuel: the reactants bring the enthalpy $H_r$ and the products carry away $H_p$, each including the enthalpies of formation, while heat and work may cross the boundary in either direction.
:::

The equation simplifies further if the enthalpy of combustion $\bar{h}^\circ_C$ of the reaction is known in advance (that is, the balance of the enthalpies of formation, which is nothing but the enthalpy of reaction of the combustion at the standard reference state), in which case the energy balance per mole of fuel reads

(eq_comb_first_law_hc)=
$$Q-W{}={}\bar{h}^\circ_C+\sum_p N_p(\bar{h}-\bar{h}^\circ)_p-\sum_r N_r(\bar{h}-\bar{h}^\circ)_r$$

But, more importantly, in a combustion chamber it is generally assumed that no heat is supplied and that no work is done by or on the system. The only term left on the left-hand side of the balance is therefore a heat output, $Q_\text{out}$; with $Q = -Q_\text{out}$ and $W = 0$, the compact balance gives

(eq_comb_qout)=
$$Q_\text{out}{}={}H_r-H_p$$

which is positive for an exothermic combustion, since the enthalpy of the products is lower than that of the reactants.
