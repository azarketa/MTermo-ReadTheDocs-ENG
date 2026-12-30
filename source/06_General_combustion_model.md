(sec_general_combustion_model)=
## General combustion model

(subsec_resolution_nonstoichiometric)=
### Resolution of non-stoichiometric combustion

Going back to the case set out before the notion of chemical equilibrium was introduced, the reaction needed to solve non-stoichiometric combustion at low temperatures was the {ref}`water–gas shift reaction <eq_comb_wgs>`, $\text{CO}_2 + \text{H}_2 \rightleftharpoons \text{CO} + \text{H}_2\text{O}$. From that equation, the assumption that the gases form an ideal-gas mixture and the {ref}`definition of the equilibrium constant <eq_comb_Kp_N>` (here $\Delta\nu = 0$, so neither pressure nor the total number of moles appears),

(eq_comb_K_wgs_resolution)=
$$K{}={}\frac{n_2\,n_5}{n_1\,n_6}$$

and solving for $n_5$, the unknown left in the {ref}`table of products of the low-temperature model <sec_low_temperature_model>`, one obtains the {ref}`positive root <eq_comb_n5>`

(eq_comb_n5_resolution)=
$$n_5{}={}\frac{-b_1+\sqrt{b_1^2-4a_1c_1}}{2a_1}$$

with

(eq_comb_n5_coeffs_resolution)=
$$a_1{}={}1-K \qquad d_1{}={}2a_s\left(1-\frac{1}{\phi}\right) \qquad c_1{}={}-\alpha\,d_1\,K \qquad b_1{}={}\frac{\beta}{2}+K\alpha-d_1a_1$$

which solves the system.

---

(subsec_general_model)=
### General combustion model

In the general model, valid at both high and low temperatures, the generic reaction includes 11 unknowns:

(eq_comb_general_reaction)=
$$\text{C}_\alpha\text{H}_\beta\text{O}_\gamma\text{N}_\delta+\frac{a_s}{\phi}\,(\text{O}_2+3.76\,\text{N}_2)\rightleftharpoons n_1\,\text{CO}_2+n_2\,\text{H}_2\text{O}+n_3\,\text{N}_2+n_4\,\text{O}_2+n_5\,\text{CO}+n_6\,\text{H}_2+n_7\,\text{H}+n_8\,\text{O}+n_9\,\text{OH}+n_{10}\,\text{NO}+n_{11}\,\text{N}$$

To solve them, there are 4 equations from the element balances and 7 equations from chemical equilibrium. This situation arises, logically, when there is more than one reaction in the system. When there are simultaneous reactions, the equilibrium condition is satisfied only when the change of the Gibbs function is zero for each reaction, which is why the equilibrium constants serve as the additional equations that close the system. For the combustion reaction above, taking the mole fraction of each of the 11 components as $y_i$ and the total number of moles as $N$ (so that $n_i = y_i N$, with $\sum y_i = 1$), the element balances give

(eq_comb_general_balances)=
$$\begin{array}{ll}\text{C:} & \alpha{}={}(y_1+y_5)\,N\\[2pt] \text{H:} & \beta{}={}(2y_2+2y_6+y_7+y_9)\,N\\[2pt] \text{O:} & \gamma+2\,\dfrac{a_s}{\phi}{}={}(2y_1+y_2+2y_4+y_5+y_8+y_9+y_{10})\,N\\[6pt] \text{N:} & \delta+2\,\dfrac{3.76\,a_s}{\phi}{}={}(2y_3+y_{10}+y_{11})\,N\end{array}$$

whereas the 7 complementary equations of chemical equilibrium, with the pressure $p$ in atmospheres, are

(eq_comb_general_K)=
$$\begin{array}{lll}1: & \tfrac{1}{2}\,\text{H}_2\rightleftharpoons \text{H} & K_{P,1}{}={}\dfrac{y_7\sqrt{p}}{\sqrt{y_6}}\\[8pt] 2: & \tfrac{1}{2}\,\text{O}_2\rightleftharpoons \text{O} & K_{P,2}{}={}\dfrac{y_8\sqrt{p}}{\sqrt{y_4}}\\[8pt] 3: & \tfrac{1}{2}\,\text{N}_2\rightleftharpoons \text{N} & K_{P,3}{}={}\dfrac{y_{11}\sqrt{p}}{\sqrt{y_3}}\\[8pt] 4: & \tfrac{1}{2}\,\text{H}_2+\tfrac{1}{2}\,\text{O}_2\rightleftharpoons \text{OH} & K_{P,4}{}={}\dfrac{y_9}{\sqrt{y_4\,y_6}}\\[8pt] 5: & \tfrac{1}{2}\,\text{N}_2+\tfrac{1}{2}\,\text{O}_2\rightleftharpoons \text{NO} & K_{P,5}{}={}\dfrac{y_{10}}{\sqrt{y_3\,y_4}}\\[8pt] 6: & \text{H}_2+\tfrac{1}{2}\,\text{O}_2\rightleftharpoons \text{H}_2\text{O} & K_{P,6}{}={}\dfrac{y_2}{y_6\sqrt{y_4\,p}}\\[8pt] 7: & \text{CO}+\tfrac{1}{2}\,\text{O}_2\rightleftharpoons \text{CO}_2 & K_{P,7}{}={}\dfrac{y_1}{y_5\sqrt{y_4\,p}}\end{array}$$

where the coefficients $K_{P,i}$ can be obtained, for a given temperature $T$, from the approximation

(eq_comb_logKp_fit)=
$$\log_{10} K_{P,i}(T){}={}A_i\ln\left(\frac{T}{1000}\right)+\frac{B_i}{T}+C_i+D_i\,T+E_i\,T^2$$

the coefficients $A_i$ to $E_i$ being tabulated for each chemical reaction ({numref}`fig-comb-general-Kp-table`).

:::{figure} 5_combustion_figs/comb_general_Kp_table.svg
:name: fig-comb-general-Kp-table
:width: 95%
:align: center

Coefficients of the fit of $\log_{10} K_{P,i}(T)$ for the 7 reactions of the general model, obtained by least squares from NASA Glenn data between 600 and 4000 K ($K_P$ with partial pressures in atm); the largest deviation in $\log_{10} K_P$ is below 0.001.
:::

Solving the 11 equations together with $\sum y_i = 1$ (12 equations for the 11 mole fractions and $N$) gives the composition of the products. {numref}`fig-comb-general-products` applies the model to octane–air at 50 bar: at $\phi = 1$, dissociation is negligible below about 2000 K (0.1 % of CO) but grows quickly above it (3.6 % of CO, 1.1 % of OH and 1.1 % of NO at 3000 K), and at 2500 K lean mixtures keep excess O$_2$ and form more NO, whereas rich ones turn the missing oxygen into CO and H$_2$. The 11 species of the model reproduce a full chemical-equilibrium calculation with the 146 gaseous C/H/O/N species of the NASA Glenn database to within 0.01 % in every mole fraction; the species left out of the model add up to less than 0.011 % of the mixture.

:::{figure} 5_combustion_figs/comb_general_products.svg
:name: fig-comb-general-products
:width: 95%
:align: center

Minor products of octane–air combustion at 50 bar: (a) against temperature at $\phi = 1$; (b) against the equivalence ratio at 2500 K. Lines: general model (11 species, $K_P$ fits of {numref}`fig-comb-general-Kp-table`); circles: full chemical equilibrium with the 146 C/H/O/N gas species of NASA Glenn (computed with Cantera). CO$_2$, H$_2$O and N$_2$ are not shown.
:::
