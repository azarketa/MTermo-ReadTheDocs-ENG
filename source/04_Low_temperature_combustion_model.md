(sec_low_temperature_model)=
## Combustion model at low temperature

The low-temperature combustion model considered here has two branches: **stoichiometric** combustion and **non-stoichiometric** combustion.

"Low temperature" refers to a range below 1000 K, which is the upper limit of validity of the model. Above that temperature, additional dissociation reactions take place that change the composition of the gases, generally of the products.

The assumptions of the model regarding the air are:

* Oxygen is needed for combustion to take place.
* The oxygen is supplied by the air (pure oxygen is used only in specific applications, such as welding or cutting).
* The air is taken as a mixture of 79 % nitrogen and 21 % oxygen (on a molar basis), that is, {ref}`3.76 moles of nitrogen per mole of oxygen <eq_comb_air_kmol>`.
* Nitrogen is assumed to be an inert gas in this temperature range (it does not dissociate or react in the products).

---

(subsec_stoichiometric_combustion)=
### Stoichiometric combustion

The simplest case is the determination of the amount of theoretical air needed for the complete combustion of a fuel. Take methane as an example: its stoichiometric combustion can be written with unknown coefficients as

(eq_comb_ch4_general)=
$$\text{CH}_4+a_s\,(\text{O}_2+3.76\,\text{N}_2)\rightarrow b\,\text{CO}_2+c\,\text{H}_2\text{O}+d\,\text{N}_2$$

where the coefficients $a_s$, $b$, $c$ and $d$ are the amounts (kmol per kmol of fuel) of oxygen, carbon dioxide, water and nitrogen, respectively. The steps to determine them are the following:

* Apply the conservation of mass to each of the four elements of the reaction equation (C, H, O and N), which gives four equations:

(eq_comb_ch4_balance)=
$$\text{C:}\ b=1 \qquad \text{H:}\ 2c=4 \qquad \text{O:}\ 2b+c=2a_s \qquad \text{N:}\ 2d=2\cdot 3.76\,a_s$$

* Solve for the four unknowns ($b = 1$, $c = 2$, $a_s = 2$, $d = 7.52$) and write the balanced equation:

(eq_comb_ch4_stoich)=
$$\text{CH}_4+2\,(\text{O}_2+3.76\,\text{N}_2)\rightarrow \text{CO}_2+2\,\text{H}_2\text{O}+7.52\,\text{N}_2$$

so burning 1 kmol of methane requires 2 kmol of oxygen and, since air carries 3.76 kmol of nitrogen per kmol of oxygen, $2 + 2 \cdot 3.76 = 9.52$ kmol of air.

* Determine the air–fuel ratio on a mass basis, which for the stoichiometric case is denoted $A_s$ (the {ref}`air–fuel ratio <eq_comb_af>` *AF* at the stoichiometric condition). With the molar masses $M_{\text{CH}_4} = 16.04$ kg/kmol, $M_\text{O} = 16.00$ kg/kmol and $M_\text{N} = 14.01$ kg/kmol, the molar mass of air is $M_\text{air} = 0.21\,M_{\text{O}_2} + 0.79\,M_{\text{N}_2} = 28.85$ kg/kmol, and

(eq_comb_ch4_as)=
$$A_s{}={}9.52\,\frac{M_\text{air}}{M_{\text{CH}_4}}{}={}9.52\,\frac{28.85}{16.04}{}={}17.12\ \text{kg}_\text{air}/\text{kg}_{\text{CH}_4}$$

* Generalize the result to a generic fuel C$_\alpha$H$_\beta$O$_\gamma$N$_\delta$, whose stoichiometric combustion reads

(eq_comb_generic_stoich)=
$$\text{C}_\alpha\text{H}_\beta\text{O}_\gamma\text{N}_\delta+a_s\,(\text{O}_2+3.76\,\text{N}_2)\rightarrow n_1\,\text{CO}_2+n_2\,\text{H}_2\text{O}+n_3\,\text{N}_2$$

The element balances give

(eq_comb_generic_coeffs)=
$$a_s{}={}\alpha+\frac{\beta}{4}-\frac{\gamma}{2} \qquad n_1{}={}\alpha \qquad n_2{}={}\frac{\beta}{2} \qquad n_3{}={}\frac{\delta}{2}+3.76\,a_s$$

and, with the atomic masses $M_\text{C} = 12.01$, $M_\text{H} = 1.008$, $M_\text{O} = 16.00$ and $M_\text{N} = 14.01$ kg/kmol, the stoichiometric air–fuel ratio is

(eq_comb_as_generic)=
$$A_s{}={}\frac{4.76\,a_s\,M_\text{air}}{\alpha\,M_\text{C}+\beta\,M_\text{H}+\gamma\,M_\text{O}+\delta\,M_\text{N}}$$

* Interpret the stoichiometric relations of the most common fuels ({numref}`fig-comb-stoich-table`), which gives their molar masses, the stoichiometric air–fuel ratio $A_s$ (on a mass basis) and its inverse, the stoichiometric fuel–air ratio $F_s = 1/A_s$, the molar air–fuel ratio $a_s$ (kmol of O$_2$ per kmol of fuel) and the mole fractions of the products of the stoichiometric reaction. Hydrocarbons need about 15 kg of air per kg of fuel (methane, richer in hydrogen, 17.1; hydrogen itself, 34.1), whereas fuels that carry their own oxygen need much less: 6.4 kg for methanol and only 1.7 kg for nitromethane.

:::{figure} 5_combustion_figs/comb_stoich_table.svg
:name: fig-comb-stoich-table
:width: 100%
:align: center

Stoichiometric relations of various fuels: molar mass, stoichiometric air–fuel ratio $A_s$ and fuel–air ratio $F_s$ (mass basis), kmol of O$_2$ per kmol of fuel $a_s$ and mole fractions of the products, for complete combustion with theoretical air (computed with the equations above; gasoline and diesel represented as C$_7$H$_{17}$ and C$_{14.4}$H$_{24.9}$).
:::

---

(subsec_non_stoichiometric_combustion)=
### Non-stoichiometric combustion

Non-stoichiometric combustion is the most general case. In fact, the **heat supplied** in a closed combustion chamber (that is, the heat that a combustion will release) can be expressed in terms of parameters that indicate how rich the mixture is. The reference richness is that of the stoichiometric case, in which the air–fuel ratio matches the chemical reaction. A **lean mixture** is therefore one with excess air (and thus a shortage of fuel); conversely, a **rich mixture** is one with a deficit of air (and thus an excess of fuel). Taking a conservative value for the heating value of a generic fuel, namely its lower heating value (LHV), the energy that a combustion can release is the product of that LHV and the mass of fuel, so the heat supplied to the engine can be taken as

(eq_comb_qin_total)=
$$Q_\text{in}{}={}\text{LHV}\cdot m_\text{fuel}\qquad \text{(J)}$$

This quantity, which is extensive, can be made intensive by dividing it by the mass that enters the combustion chamber, which **is not the mass of fuel, but the mass of fuel plus that of air**. The heat supplied per kilogram of air–fuel mixture is therefore

(eq_comb_qin)=
$$q_\text{in}{}={}\frac{\text{LHV}\cdot m_\text{fuel}}{m_\text{fuel}+m_\text{air}}{}={}\frac{\text{LHV}}{1+A}{}={}\frac{\text{LHV}}{1+\lambda A_s}{}={}\frac{\text{LHV}}{1+A_s/\phi}\qquad \text{(J/kg mixture)}$$

where some parameters have been added to those introduced so far. Besides the air–fuel ratio $A$ (the {ref}`air–fuel ratio <eq_comb_af>` *AF*), $A_s$ is the stoichiometric air–fuel ratio (kg$_\text{air}$/kg$_\text{fuel}$), and its inverse, $F_s = 1/A_s$, is the stoichiometric fuel–air ratio (kg$_\text{fuel}$/kg$_\text{air}$). The ratio of the actual air–fuel ratio to the stoichiometric one, $\lambda = A/A_s$, is the **relative air–fuel ratio**, and its inverse is the {ref}`equivalence ratio <eq_comb_equivalence_ratio>`, $\phi = 1/\lambda = F/F_s$. A stoichiometric mixture obviously has $\lambda = \phi = 1$; a lean mixture has $\lambda > 1$ (more air than needed) or $\phi < 1$, and a rich mixture has $\lambda < 1$ or $\phi > 1$:

(eq_comb_lean_rich)=
$$\text{lean:}\ A > A_s,\ F < F_s,\ \lambda > 1,\ \phi < 1 \qquad \text{rich:}\ A < A_s,\ F > F_s,\ \lambda < 1,\ \phi > 1$$

For lean mixtures, the heat supplied per kilogram of mixture grows with $\phi$ and, at a given $\phi$, it is remarkably similar for hydrocarbons and alcohols (about 2.8 MJ/kg at $\phi = 1$), whereas hydrogen and, above all, nitromethane, which carries its own oxygen, stand out ({numref}`fig-comb-qin-phi`).

:::{figure} 5_combustion_figs/comb_qin_phi.svg
:name: fig-comb-qin-phi
:width: 80%
:align: center

Heat supplied per kg of air–fuel mixture, $\text{LHV}/(1 + A_s/\phi)$, against the equivalence ratio for lean mixtures of several fuels (LHV at 25 °C, computed from NASA Glenn enthalpies of formation).
:::

Non-stoichiometric combustion has its advantages and drawbacks, for both rich and lean mixtures ({numref}`fig-comb-phi-performance`). The specific fuel consumption is much higher for rich mixtures (obviously), and its optimum (the lowest consumption) is reached with slightly lean mixtures, roughly $0.85 < \phi < 0.9$. Slightly rich mixtures ($1.05 < \phi < 1.1$), in turn, give more power than the mixtures that are optimal for consumption. The thermal efficiency of the engine decreases markedly towards rich mixtures, with its maximum close to the stoichiometric mixture.

:::{figure} 5_combustion_figs/comb_phi_performance.svg
:name: fig-comb-phi-performance
:width: 70%
:align: center

Qualitative behaviour of a spark-ignition engine against the equivalence ratio: power, thermal efficiency and specific fuel consumption, with the best-economy and best-power mixtures and the lean and rich limits of flammability (conceptual figure, no scale).
:::

The composition of the products also changes with the equivalence ratio ({numref}`fig-comb-equilibrium-t` and {numref}`fig-comb-equilibrium-phi`). Nitrogen oxides are more abundant in lean mixtures, especially at high temperatures (at 3000 K and 50 bar, about 1.9 % of NO for $\phi = 0.8$ against 0.5 % for $\phi = 1.2$), and they decrease for rich ones. Carbon monoxide and hydrogen, however, grow considerably with richness and temperature (CO goes from 2.0 % to 6.9 % between $\phi = 0.8$ and $\phi = 1.2$ at 3000 K), whereas oxygen decreases towards richer mixtures. Moreover, the number of species in the products grows at high temperatures (OH, H, O, NO… and, in very rich mixtures, HCN, C$_2$H$_2$ or even solid carbon), which makes balancing the reaction equation harder and requires the concept of chemical equilibrium to solve the model. This is why two models are distinguished for non-stoichiometric mixtures: the **low-temperature model** ($T < 1000$ K) and the **high-temperature model** (up to about 3000 K).

:::{figure} 5_combustion_figs/comb_equilibrium_T.svg
:name: fig-comb-equilibrium-t
:width: 100%
:align: center

Equilibrium mole fractions of octane–air mixtures at 50 bar against temperature, for $\phi = 0.8$, 1.0 and 1.2 (computed with Cantera and NASA Glenn data, graphite allowed as a separate phase).
:::

:::{figure} 5_combustion_figs/comb_equilibrium_phi.svg
:name: fig-comb-equilibrium-phi
:width: 85%
:align: center

Equilibrium mole fractions of octane–air mixtures at 3000 K and 50 bar against the equivalence ratio: dissociation products dominate the lean side, while CO, H$_2$, HCN, C$_2$H$_2$ and solid carbon appear on the very rich side (computed as in {numref}`fig-comb-equilibrium-t`).
:::

---

(subsec_non_stoichiometric_low_temperature)=
### Non-stoichiometric combustion at low temperature

In this model, valid for $T < 1000$ K, the gas mixture resulting from the combustion is taken to consist of six products: CO$_2$, H$_2$O and N$_2$, which are those of the stoichiometric mixture, plus O$_2$, CO and H$_2$. The reaction equation for the non-stoichiometric, low-temperature combustion of a generic fuel takes the form

(eq_comb_lowT_reaction)=
$$\text{C}_\alpha\text{H}_\beta\text{O}_\gamma\text{N}_\delta+\frac{a_s}{\phi}\,(\text{O}_2+3.76\,\text{N}_2)\rightarrow n_1\,\text{CO}_2+n_2\,\text{H}_2\text{O}+n_3\,\text{N}_2+n_4\,\text{O}_2+n_5\,\text{CO}+n_6\,\text{H}_2$$

For this generic equation, the coefficients $n_i$ of the products can be obtained from the element balances, as functions of the numbers $\alpha$, $\beta$, $\gamma$, $\delta$ that characterize the fuel, the molar stoichiometric coefficient $a_s$ and the equivalence ratio $\phi$. However, the element balances provide only four equations, whereas there are six products. Solving the system for lean and for rich mixtures gives {numref}`fig-comb-lowT-table`:

:::{figure} 5_combustion_figs/comb_lowT_table.svg
:name: fig-comb-lowT-table
:width: 75%
:align: center

Products of the low-temperature model ($T < 1000$ K) of a generic fuel C$_\alpha$H$_\beta$O$_\gamma$N$_\delta$ for lean ($\phi \le 1$) and rich ($\phi > 1$) mixtures, with $d_1 = 2a_s(1 - 1/\phi)$.
:::

Lean mixtures are fully determined: all the carbon and hydrogen burn completely and the excess oxygen, $n_4 = a_s(1/\phi - 1)$, remains in the products. For rich mixtures, however, the solution depends on $n_5$, so another equation or equilibrium condition is needed to close the system. The closure comes from adding a complementary reaction, the **water–gas shift reaction**,

(eq_comb_wgs)=
$$\text{CO}_2+\text{H}_2\rightleftharpoons \text{CO}+\text{H}_2\text{O}$$

and imposing the condition of chemical equilibrium on it (developed in {ref}`the next section <sec_chemical_equilibrium>`), whose constant depends only on temperature:

(eq_comb_K_wgs)=
$$K(T){}={}\frac{n_2\,n_5}{n_1\,n_6}{}={}\frac{x_{\text{H}_2\text{O}}\,x_\text{CO}}{x_{\text{CO}_2}\,x_{\text{H}_2}}$$

Since the reaction does not change the number of moles, $K$ does not depend on pressure. $K(T)$ can be read from the JANAF tables or computed from the fit

(eq_comb_lnK_fit)=
$$\ln K(T){}={}2.743-\frac{1.761}{t}-\frac{1.611}{t^2}+\frac{0.2803}{t^3},\qquad t{}={}\frac{T}{1000\ \text{K}}$$

which reproduces the NASA Glenn data within 0.06 in $\ln K$ between 400 and 3000 K ({numref}`fig-comb-wgs-K`).

:::{figure} 5_combustion_figs/comb_wgs_K.svg
:name: fig-comb-wgs-K
:width: 75%
:align: center

Equilibrium constant of the water–gas shift reaction against temperature: NASA Glenn data (line) and the polynomial fit above (circles); $K = 0.71$ at 1000 K.
:::

Substituting the expressions of the table for rich mixtures into the definition of $K$ gives a quadratic equation in $n_5$, whose positive root is

(eq_comb_n5)=
$$n_5{}={}\frac{-b_1+\sqrt{b_1^2-4a_1c_1}}{2a_1}$$

with

(eq_comb_n5_coeffs)=
$$a_1{}={}1-K \qquad d_1{}={}2a_s\left(1-\frac{1}{\phi}\right) \qquad c_1{}={}-\alpha\,d_1\,K \qquad b_1{}={}\frac{\beta}{2}+K\alpha-d_1a_1$$

{numref}`fig-comb-lowT-products` applies the model to octane at 1000 K: the lean side shows the excess oxygen, the rich side the CO and H$_2$ of the incomplete combustion, and the predicted mole fractions agree closely with a full chemical-equilibrium calculation at the same temperature (for $\phi = 1.2$, 3.0 % of CO and 4.4 % of H$_2$ against 2.8 % and 4.1 %).

:::{figure} 5_combustion_figs/comb_lowT_products.svg
:name: fig-comb-lowT-products
:width: 80%
:align: center

Mole fractions of the products of octane at 1000 K against the equivalence ratio: low-temperature model (lines; N$_2$ not shown) and full chemical equilibrium at 50 bar (circles, computed with Cantera and NASA Glenn data).
:::
