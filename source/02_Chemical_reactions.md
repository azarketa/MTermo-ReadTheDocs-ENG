(sec_chemical_reactions)=
## Chemical reactions

Combustion is, essentially, a chemical reaction between a fuel and an oxidizer, and both its reactants and its products are gas mixtures. Before the energy released by a combustion can be computed, two things are needed: the rules that describe gas mixtures, which are recalled briefly here, and the thermodynamic description of the reaction itself, namely where it takes place, how it is balanced and in which proportions the fuel and the air must be mixed.

---

(subsec_comb_gas_mixtures_recap)=
### Gas mixtures: a brief recap

The reactants (a mixture of fuel and oxidizer) and the products of a combustion are gas mixtures, so the definitions and laws developed in {ref}`sec_gas_mixtures` apply directly. Take a generic mixture of $k$ components, each denoted by the subscript $i$ (for instance, oxygen and carbon monoxide). Mass and amount of substance are extensive, so the {ref}`total number of moles and the total mass <eq_total_moles_mass>` of the mixture are the sums of those of its components, and each component is characterized by its **mass fraction** $x_i = m_i/m_\text{total}$ and its **molar fraction** $y_i = N_i/N_\text{total}$, both of which {ref}`add up to one <eq_normalization_mass_molar>` over the mixture.

If the mixture behaves as an ideal gas, {ref}`Dalton's law <eq_dalton_law>` (the total pressure is the sum of the partial pressures, each evaluated at the temperature and volume of the mixture) and {ref}`Amagat's law <eq_amagat_law>` (the total volume is the sum of the partial volumes, each evaluated at the temperature and pressure of the mixture) lead, through the ideal-gas equation of state, to the key result

(eq_comb_y_relation)=
$$\frac{P_i}{P_\text{total}}{}={}\frac{V_i}{V_\text{total}}{}={}\frac{N_i}{N_\text{total}}{}={}y_i$$

which is where the importance of the molar fraction lies. The properties of the mixture follow from those of its components, weighted with the molar fractions for molar quantities and with the mass fractions for quantities per unit mass:

(eq_comb_mixture_properties)=
$$\bar{c}_{p,\text{mix}}{}={}\sum_{i=1}^{k} y_i\,\bar{c}_{p,i} \qquad c_{p,\text{mix}}{}={}\sum_{i=1}^{k} x_i\,c_{p,i} \qquad M_\text{mix}{}={}\sum_{i=1}^{k} y_i\,M_i \qquad R_\text{mix}{}={}\sum_{i=1}^{k} x_i\,R_i$$

(and likewise for $c_v$). Finally, the changes of internal energy, enthalpy and entropy of the mixture are the sums of those of its components:

(eq_comb_mixture_changes)=
$$\Delta U_\text{mix}{}={}\sum_{i=1}^{k} m_i\,\Delta u_i \qquad \Delta H_\text{mix}{}={}\sum_{i=1}^{k} m_i\,\Delta h_i \qquad \Delta S_\text{mix}{}={}\sum_{i=1}^{k} m_i\,\Delta s_i$$

---

(subsec_comb_chamber)=
### The combustion chamber and the mass balance

As already mentioned, the combustion reaction is analysed as the transformation that takes place when a fuel is mixed with air, giving mainly water and carbon dioxide as products. The combustions of interest here take place in devices that need the energy released by the reaction to work, and these devices usually have a space set aside for it, called, without loss of generality, the **combustion chamber**. Combustion chambers can be **external**, as in old steam locomotives or in boilers, where the heat released crosses a wall towards a separate working fluid, or **internal**, as in the reciprocating engines of cars or in the gas turbines of aircraft, where the products of the combustion are themselves the working fluid ({numref}`fig-comb-chamber-types`).

:::{figure} 5_combustion_figs/comb_chamber_types.svg
:name: fig-comb-chamber-types
:width: 95%
:align: center

(a) External combustion: a furnace whose heat crosses the tube walls towards a separate working fluid (water turned into steam). (b) Internal combustion: in a reciprocating engine and in a gas-turbine combustor, the products of the combustion are the working fluid.
:::

In any case, whether the chamber is internal or external has little influence on the thermodynamic analysis, which focuses mainly on the combustion process and not on how the heat is transferred to the surroundings (where the type of chamber would indeed matter, along with the conductivity of its materials, its thermal resistances and a long list of other properties).

The combustion chamber is therefore modelled as an **open system working in steady state**: a sort of black box into which the reactants enter, where they mix and undergo the combustion reaction, and from which the gaseous products leave ({numref}`fig-comb-control-volume`). The energy released by the reaction, which can be referred to as a heat $Q$, is taken to be transferred entirely across the boundary of the system. As mentioned when discussing {ref}`the properties of fuels <subsec_fuel_properties>`, air is taken as a mixture of 79 % N$_2$ and 21 % O$_2$ on a molar basis; that is, a mole of air is made up of 0.79 moles of N$_2$ and 0.21 moles of O$_2$, so that each kmol of oxygen comes with {ref}`3.76 kmol of nitrogen <eq_comb_air_kmol>`.

Finally, as should be remembered from chemistry, the equations that represent chemical reactions are balanced on the basis of the conservation of mass (the **mass balance**), which states that

**the total mass of each element is conserved during a chemical reaction,**

that is, the total mass of each element on the left-hand side of the equation (reactants) must equal the mass of that same element on the right-hand side (products), even though the elements appear in different chemical compounds in the reactants and in the products. This has a clear implication: **the number of atoms of each element is conserved** during the reaction, since that number equals the total mass of the element divided by its atomic mass. The **number of moles, however, need not be conserved**: since the chemical compounds change from reactants to products, no law requires the number of moles of the reactants to equal that of the products. The balance of propane burnt with its theoretical air in {numref}`fig-comb-control-volume` illustrates both facts: 730.8 kg and 3, 8, 10 and 37.6 kmol of C, H, O and N atoms on each side, but 24.8 kmol of reactants against 25.8 kmol of products.

:::{figure} 5_combustion_figs/comb_control_volume.svg
:name: fig-comb-control-volume
:width: 100%
:align: center

The combustion chamber as an open, steady-flow control volume, and the balance of 1 kmol of propane burnt with its theoretical air: the mass and the atoms of each element are conserved, the moles are not (molar masses from the atomic masses of C, H, O and N).
:::

---

(subsec_comb_nitrogen_moisture)=
### Nitrogen, moisture and the air–fuel ratio

As also mentioned earlier, **nitrogen** is treated as an inert gas in the reaction; that is, its chemical composition does not change, in principle, during the combustion. Even so, nitrogen affects the heat released, since it enters and leaves the chamber at different temperatures, and in high-temperature reactions it may combine with oxygen to form nitrogen oxides (NO$_x$).

The **water vapour** (moisture) of the air, or the one formed in the combustion, is usually treated as inert as well, although at high temperatures it dissociates into H$_2$ and O$_2$, and into H, O and OH. If the temperature of the gases falls below the **dew-point temperature** of the water at the given pressure, part of the water condenses at the outlet, which may have consequences for the corrosion of the materials of the system. The dew point is the saturation temperature of water at its partial pressure in the products, $P_v = y_{\text{H}_2\text{O}}\,P_\text{total}$ (by {ref}`the relation between partial pressure and molar fraction <eq_comb_y_relation>`), so it depends on the fuel and on the amount of air: the richer the fuel in hydrogen, the more water in the products and the higher the dew point, while excess air dilutes the water and lowers it ({numref}`fig-comb-dewpoint`). For complete combustion with theoretical dry air at 1 atm, the dew point is about 73 °C for hydrogen, 59 °C for methane, 55 °C for propane and 53 °C for octane and dodecane; with 200 % theoretical air, that of methane drops to about 46 °C.

:::{figure} 5_combustion_figs/comb_dewpoint.svg
:name: fig-comb-dewpoint
:width: 85%
:align: center

Dew-point temperature of the combustion products against the percentage of theoretical air, for complete combustion with dry air at 1 atm (computed from the molar fraction of water in the products and the saturation curve of water). Octane and dodecane stand for gasoline and diesel.
:::

As can be seen, the main constituents of the combustion process are the fuel and the air, so a relevant parameter of the process is the {ref}`air–fuel ratio <eq_comb_af>`, defined on a mass basis. Since the mass of each constituent is its number of moles times its molar mass, $m = N M$, it can also be computed from the moles of the reaction equation:

(eq_comb_af_molar)=
$$AF{}={}\frac{m_\text{air}}{m_\text{fuel}}{}={}\frac{(N M)_\text{air}}{(N M)_\text{fuel}}$$

---

(subsec_comb_complete_incomplete)=
### Complete and incomplete combustion

A simple way to start analysing the combustion process is to distinguish between complete and incomplete combustion. A combustion is called **complete** when all the carbon in the reactants burns to CO$_2$ and all the hydrogen to water vapour, H$_2$O. A combustion is called **incomplete** when the products contain unburnt or partially burnt species: C, H$_2$, CO, OH…

There are several reasons for an incomplete combustion. The main one is a lack of oxygen, but it is not the only one: an incomplete combustion may take place even when the chamber holds more oxygen than needed. In such cases, the cause lies in a poor mixing of the reactants. Another possible cause is the dissociation of the components of the products at high temperatures. Since oxygen combines more readily with hydrogen than with carbon, the hydrogen of the fuel usually ends up entirely as H$_2$O, whereas part of the carbon ends up as CO or simply as soot particles (particles of C) in the products.

The minimum amount of air needed for the complete combustion of the reactants is called the **stoichiometric** or **theoretical air**. Thus, when a fuel burns completely with its stoichiometric amount of air, there is no uncombined oxygen in the products. The theoretical or stoichiometric air is also referred to as 100 % theoretical air, and a combustion with less air than the theoretical one is bound to be incomplete. An example of a stoichiometric or theoretical combustion is the one represented by the following (balanced) chemical equation:

(eq_comb_methane_stoich)=
$$\text{CH}_4 + 2\,(\text{O}_2 + 3.76\,\text{N}_2) \rightarrow \text{CO}_2 + 2\,\text{H}_2\text{O} + 7.52\,\text{N}_2$$

where it should be noted that the products contain no traces of unburnt fuel, such as C, H$_2$, CO or OH, nor any O$_2$.

In combustion processes, it is common to use more air than the stoichiometric amount, to increase the chances of a complete combustion and to control the temperature in the combustion chamber. The amount of air above the theoretical or stoichiometric one is called **excess air**, and it is usually expressed as a percentage of the stoichiometric air. Thus, 50 % excess air is equivalent to 150 % theoretical air, and 200 % excess air to 300 % theoretical air; likewise, a stoichiometric process can be described as one with 0 % excess air or 100 % theoretical air. Conversely, a shortage of air with respect to the stoichiometric amount is called **air deficiency**, and it is expressed, likewise, as a percentage of the theoretical amount ({numref}`fig-comb-air-regimes`). The proportion of fuel and air is often characterized by the **equivalence ratio**, $\phi$, the ratio of the actual fuel–air ratio to the stoichiometric one, or, equivalently, of the stoichiometric air–fuel ratio to the actual one:

(eq_comb_equivalence_ratio)=
$$\phi{}={}\frac{FA}{FA_s}{}={}\frac{AF_s}{AF}$$

so that $\phi < 1$ means excess air (a lean mixture), $\phi = 1$ the stoichiometric mixture and $\phi > 1$ air deficiency (a rich mixture). Its inverse, $\lambda = 1/\phi = AF/AF_s$, is the fraction of theoretical air (with $\lambda = 1.5$ for 150 % theoretical air).

:::{figure} 5_combustion_figs/comb_air_regimes.svg
:name: fig-comb-air-regimes
:width: 100%
:align: center

Air deficiency (rich mixture), theoretical air and excess air (lean mixture), with the combustion of methane at 80, 100 and 150 % theoretical air. With 20 % air deficiency, the products are assumed to contain CO but no H$_2$ or O$_2$, since the hydrogen burns first.
:::

Predicting the composition of the products is simple when the combustion is assumed to be complete and the amounts of fuel and air are known: all that is needed is to apply the mass balance to each element of the reaction equation. The matter becomes more involved for incomplete reactions, which are the ones taking place in real combustion processes. In such processes, the composition of the products cannot usually be predicted from the mass balance alone, and the alternative is to measure the amount of each component of the products with a gas analyser, such as the **Orsat analyser**.
