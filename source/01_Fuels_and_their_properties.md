(sec_fuels_and_their_properties)=
## Fuels and their properties

Combustion is the process by which the chemical energy stored in a fuel is released as heat. It drives the most basic energy-conversion devices of engineering, from the internal combustion engines of cars and other means of transport to the turbomachines of aircraft and power plants, and the thermodynamic analysis of all of them requires a model of the combustion process. This module builds such a model step by step:

* It starts with a brief overview of **fuels**, showing why they matter in industry and technology and which **properties** characterize them.
* Since the reactants and the products of a combustion are **gas mixtures**, it recalls how such mixtures are characterized.
* Combustion is, essentially, a **chemical reaction**, so the reaction must be described in thermodynamic terms. The concepts developed for that purpose (mass balance per element, enthalpy of formation, energy balance of reacting systems, chemical equilibrium) serve any other application where chemical reactions take place, whether they are combustions or not.
* With all of the above, two **low-temperature combustion models** are obtained: the **stoichiometric** (complete) combustion and the **non-stoichiometric** combustion.
* Finally, a **general combustion model** is described, in which the concept of **chemical equilibrium** comes into play.

---

(subsec_what_are_fuels)=
### What are fuels?

A **fuel** is any material that can be burned to release thermal energy. Burning is a **chemical reaction**, that is, a process that changes the molecular composition of the substances taking part in it. As such, a combustion reaction consists of two sides: the mixture of fuel and **oxidizer**, called the **reactants**, and the mixture of **products**. The passage from reactants to products is indicated by an arrow, the chemical counterpart of the "=" sign of a mathematical equation:

:::{figure} 5_combustion_figs/eq_comb_reaction.svg
:name: fig-comb-reaction
:width: 60%
:align: center

A combustion reaction: the fuel and the oxidizer (reactants) turn into the products of the combustion.
:::

There are many kinds of fuels and of oxidizers and, accordingly, a wide range of products, which depend essentially on the reactants they come from. The most common oxidizer, however, is **air**, owing to its availability, and the most typical fuels are made up mainly of **hydrogen** and **carbon** atoms, plus some **sulphur**. Hydrogen and carbon are the main contributors to the thermal energy released by the combustion; sulphur contributes relatively little energy, but it is harmful both as a pollutant and as a cause of corrosion.

The most typical fuels are the **hydrocarbons**, made up of hydrogen and carbon atoms and denoted generically by the formula C$_n$H$_m$, where the values of $n$ and $m$ distinguish one hydrocarbon from another. Hydrocarbons are found in nature in any of the three phases of matter:

* The most typical **solid** fuel is **coal**, whose main constituent is, as its name suggests, carbon. Besides carbon, coal contains oxygen, hydrogen, nitrogen, sulphur, moisture and ash. Its exact composition is hard to state, since it depends on the place it is mined from and changes considerably from one location to another; it is usually obtained by analysis of the coal itself.
* **Liquid** hydrocarbons are, generally, mixtures of many hydrocarbons obtained by distillation of **crude oil**. The most volatile components evaporate first, giving butane and propane gases and gasoline; the less volatile ones are kerosene, diesel and fuel oils. As with coal, the composition of each product depends on the origin of the crude and on the refining process. Even so, refined mixtures are usually represented by a single hydrocarbon, which eases their analysis: gasoline is treated as **octane**, C$_8$H$_{18}$, and diesel as **dodecane**, C$_{12}$H$_{26}$.
* The hydrocarbon most typically found as a **gas** is **methane**, CH$_4$, the main component of natural gas, which also contains traces of ethane, propane, hydrogen, helium, carbon dioxide, nitrogen, hydrogen sulphide and water vapour.

Hydrocarbons are the usual fuels of transport, and they are major contributors to air pollution through substances such as nitrogen oxides, carbon monoxide and unburned hydrocarbons; their combustion also releases carbon dioxide, the main contributor to the greenhouse effect. This has led the industry to develop **alternative fuels** that are less harmful to the environment: **methanol** and **ethanol** are two typical examples, as is **hydrogen**, so much in vogue lately.

**Nitroparaffins** are another kind of fuel, used less in transport than as solvents of organic compounds and polymers. The four most common in industry are nitromethane, nitroethane, 1-nitropropane and 2-nitropropane. Their reactivity makes them useful for synthesizing other compounds of commercial interest, such as nitrate salts used in the production of fumigants, or nitro-alcohols obtained by condensation with carbonyl compounds.

---

(subsec_crude_oil_distillation)=
### Crude oil distillation and its products

Liquid hydrocarbons are separated from crude oil in refineries by **fractional distillation**. The crude is heated in a furnace and fed into the lower part of a distillation column, whose temperature drops from the bottom to the top: each fraction condenses on the trays at the height where the temperature falls below its boiling range, and it is drawn off there. The lightest fractions (gases and gasolines, with few carbon atoms per molecule) leave at the top, and the heaviest (residues, with more than 25 carbon atoms) at the bottom.

:::{figure} 5_combustion_figs/comb_distillation.svg
:name: fig-comb-distillation
:width: 100%
:align: center

Fractional distillation of crude oil: the crude, heated in the furnace, enters the bottom of the column, and each fraction is drawn off at the height of its boiling range. For each fraction, its boiling range, the number of carbon atoms per molecule and its share of the crude (yield) are given; the column is coloured by temperature, from about 20 °C at the top to about 400 °C at the bottom.
:::

The products of the primary distillation are then converted and refined in other units of the refinery, which deliver the commercial products. Their main uses are worth knowing as general background:

* **Gaseous products** (refinery gas, liquefied petroleum gas, LPG): household appliances and heating.
* **Light products** (naphthas, gasolines): aviation gasoline and motor gasoline.
* **Middle distillates** (kerosenes, gas oils): jet fuel (kerosene), diesel (lorries, vans, motorcycles), fuel oil (ships), heavy fuel oil (industry, refineries) and lubricating oils.
* **Heavy products** (residues and others): waxes and asphalts.

:::{figure} 5_combustion_figs/comb_refinery.svg
:name: fig-comb-refinery
:width: 100%
:align: center

From crude oil to commercial products: the primary distillation separates four groups of products, which other units of the refinery convert and refine into the commercial products, listed with their main uses.
:::

---

(subsec_fuel_properties)=
### Fuel properties

As reactants of a chemical reaction, fuels have a number of properties that characterize them and serve to tell them apart or classify them:

* **Oxygen requirements**: as said, air is the most widely used oxidizer owing to its availability, but air as a whole does not react with the fuel. Atmospheric air is made up mainly of nitrogen and oxygen, plus other gases such as argon, carbon dioxide, helium, neon or hydrogen. On a molar basis (or a volume basis, since atmospheric air can be modelled as an ideal gas), air contains 78.1 % nitrogen, 20.9 % oxygen and 0.9 % argon, to a first approximation. Since argon is an inert gas, it is usually lumped with nitrogen, and **air is taken as 79 % nitrogen and 21 % oxygen**. Like argon, nitrogen does not react with the fuel; at most, it can appear in the products when it dissociates, along with the oxygen, at high temperatures and recombines into nitrogen oxides. The oxidizer proper is therefore **oxygen**, which is even used pure (O$_2$) in certain applications, such as cutting or welding, where air would lower the flame temperature too much. In general, however, the oxidizer will be atmospheric air, so that each mole of O$_2$ comes with $0.79/0.21 = 3.76$ moles of N$_2$. Thus, for each kmol of O$_2$ entering a combustion chamber:

(eq_comb_air_kmol)=
$$1\ \text{kmol O}_2 + 3.76\ \text{kmol N}_2 = 4.76\ \text{kmol air}$$

* **Heating value**: energy released by the complete combustion per unit mass of fuel, in units of specific energy, kJ/kg (or MJ/kg) of fuel.
* **Specific energy**: like the heating value, it is the energy released by the combustion, but referred to the unit mass of air (or of combustion gases). Referring the energy released to the mass of fuel or to that of air is not the same, and it may rank fuels differently. In applications such as racing engines, where the amount of air the cylinder can hold is the limiting factor, the specific energy of the fuel is the more relevant figure. In aircraft propulsion systems working at constant pressure, by contrast, the availability of air is not the limiting factor, and the heating value is the more relevant figure.
* **Gasoline equivalence**: volume of a fuel whose energy equals that of one litre of gasoline. Like the difference between heating value and specific energy, it helps to tell fuels apart. Alternative fuels such as methanol or ethanol have a relatively large gasoline equivalence: about two litres of methanol are needed to deliver the energy of one litre of gasoline, whereas diesel needs about 0.9 litres. Thus, even if a litre of methanol were cheaper than a litre of gasoline, the larger volume needed for the same energy may make it the more expensive fuel in the end. In short, different indicators must be considered depending on the characteristics of the fuels and on their application.
* **Ignition temperature**: temperature to which the fuel–air mixture must be raised for the combustion to start. Putting fuel and oxidizer in contact is not enough; the temperature must exceed a threshold that depends on the fuel, for instance about 570 °C for hydrogen, 580 °C for methane or 285 °C for *n*-heptane (minimum auto-ignition temperatures in air at atmospheric pressure, after Van Tiggelen, 1968).
* **Air–fuel ratio**: besides reaching the ignition temperature, the proportion of fuel and air (fuel and oxidizer) must lie within a certain range for the combustion to take place. Natural gas, for instance, does not burn in air when its concentration is below about 5 % or above about 15 %. This proportion is expressed by the **air–fuel ratio**, denoted *AF*, defined as the ratio of the mass of air to the mass of fuel:

(eq_comb_af)=
$$AF{}={}\frac{m_\text{air}}{m_\text{fuel}}$$

* **Heat/enthalpy of vaporization**: as seen in previous modules, energy required per unit mass of substance to change it from liquid to vapour. As will be seen, the enthalpy of vaporization of water sets the difference between the two heating values of a fuel.
* **Volatility**: ease with which a substance evaporates; as mentioned, it is what the distillation in refineries exploits to separate the components of crude oil.
* **Flame speed**: speed at which the flame front propagates through the fuel–air mixture.

---

(subsec_comparing_fuels)=
### Comparing fuels

A few examples show how much fuels differ in these properties. The first concerns sulphur: in a crude oil, the sulphur content grows with the boiling range of the fraction, from a few hundredths of a percent in the gasolines to more than 1 % in the diesel oil and about 3 % in the residue. Before desulphurization, diesel thus carries far more sulphur than gasoline, which is why, even if it may be cheaper, its polluting potential is larger.

:::{figure} 5_combustion_figs/comb_sulphur.svg
:name: fig-comb-sulphur
:width: 80%
:align: center

Sulphur content (% mass, logarithmic scale) of the fractions of a crude oil (Arabian light, whole crude 1.80 %), with the share of sulphur-bearing molecules in each fraction (in grey) and its distillation range.
:::

The second concerns the heating value. Hydrocarbons span a narrow band, between about 40 and 50 MJ/kg (lower heating value), with methane at the top: its high hydrogen content gives it a larger heating value than octane (gasoline) or dodecane (diesel). Alcohols have about half the heating value of hydrocarbons, since part of their mass is already oxygen. Hydrogen stands out: its heating value, 120 MJ/kg, is almost three times that of typical hydrocarbons, and its combustion yields only water, which is why it is so much in vogue nowadays as a clean energy carrier. Recall, however, that the heating value must be read together with the specific energy or with the gasoline equivalence: a fuel with a high heating value may still be expensive, or less convenient, for a given application.

:::{figure} 5_combustion_figs/comb_heating_values.svg
:name: fig-comb-heating-values
:width: 90%
:align: center

Lower (LHV) and higher (HHV) heating values of pure fuels at 25 °C and 1 atm, with the fuel as a gas and the products CO$_2$, H$_2$O and N$_2$, computed from the enthalpies of formation of the NASA Glenn database (nitromethane from the NIST WebBook). The heating values of the liquid fuels in the liquid state are lower by their enthalpy of vaporization (about 0.3 MJ/kg for isooctane).
:::

The third concerns the specific energy, which tells a different story. Per kilogram of stoichiometric air, almost every fuel releases nearly the same energy (about 3 MJ), because the energy released depends mainly on how much oxygen is consumed. Nitromethane is the striking exception: its heating value is only a quarter of that of gasoline, but it carries its own oxygen, so it needs very little air, and its specific energy more than doubles that of gasoline. That is why it is used as an additional propellant in racing cars, and it shows the interest of using different magnitudes to characterize fuels.

:::{figure} 5_combustion_figs/comb_specific_energy.svg
:name: fig-comb-specific-energy
:width: 95%
:align: center

(a) Lower heating value per kg of fuel and (b) specific energy per kg of stoichiometric air, $\text{LHV}/A_s$, both relative to isooctane (computed as in {numref}`fig-comb-heating-values`; $A_s$ is the stoichiometric air–fuel ratio).
:::

---

(subsec_fuel_labelling)=
### Fuel labelling

As for the most used hydrocarbons, gasoline and diesel, designations such as gasoline 95, gasoline 98 and the like are familiar to anyone who visits filling stations. Two remarks must be made about them.

The first is that, since **12 October 2018**, a harmonized set of fuel labels applies across the European Union (Directive 2014/94/EU, standard EN 16942), so that vehicles and filling stations identify fuels in the same way; the older designations are still in use, but strictly they are no longer the official ones.

* **Gasolines** are identified by a **circle** with the letter E followed by a number: the maximum content of bio-component (ethanol) in the gasoline. Thus E5, E10 and E85 denote gasolines with up to 5 %, 10 % and 85 % of ethanol, respectively. Ethanol is blended into gasoline for several reasons: it is a renewable fuel made from crops and sustainable residues, it helps reduce greenhouse-gas emissions, and it raises the octane number of the blend, allowing more efficient engines. Both reasons lie behind the European directive on fuel consumption, and vehicles made since 2000 are compatible with these blends. On the other hand, ethanol is corrosive and, even blended with gasoline, it can damage components of the vehicle; it yields fewer kilometres per litre than gasoline (lower heating value per litre), and its lubricating properties are poorer, which may lead to failures over time if the engine is not adapted (not a problem in current cars). In Spain, most gasoline cars can run on E5 or E10, but E85 is much less widespread: only the so-called flexible-fuel vehicles (FFV) are adapted to it.
* **Diesel** fuels are identified by a **square** with the letter B followed by the maximum percentage of biodiesel blended with the gas oil: B7 and B10 are approved, with up to 7 % and 10 % of biodiesel. Biodiesel comes from organic compounds rather than from crude oil, like the mineral diesel. In small amounts and in high-pressure systems (such as the reciprocating engines where it is used), it improves lubrication and extends the life of the injectors, which depend on the lubrication of the fuel; it also has a higher cetane number than mineral diesel, although a slightly lower heating value. The B7 and B10 blends are thus meant to have a positive environmental impact and to protect the engine, at the cost of a slightly lower heating value. The designation **XTL** refers to a paraffinic or synthetic diesel, not derived from crude oil but from other, renewable materials. It differs from biodiesel in its production and final composition: biodiesel is obtained by esterification of vegetable oils or animal fats, whereas XTL is obtained by hydrogenation. As with E85, not every diesel vehicle is adapted to XTL; using it in a non-adapted car may seize the injection pump, cause high pressures owing to the poorer lubrication, degrade rubber parts or attack copper-based metals.
* **Gaseous fuels** are identified by a **rhombus**, with letters that tell them apart: **LPG** (liquefied petroleum gas), used as an automotive fuel (autogas) but mostly as a domestic or industrial fuel and for power generation; **CNG** (compressed natural gas), used as a vehicle fuel because it is cheaper and cleaner than liquid hydrocarbons; **LNG** (liquefied natural gas), the liquid form of natural gas, mainly used to ease its transport, although its use as a fuel is growing; and **H2** (hydrogen), already used by some commercial car models.

:::{figure} 5_combustion_figs/comb_labels.svg
:name: fig-comb-labels
:width: 95%
:align: center

EU fuel labels (EN 16942): a circle with E and the maximum ethanol content for gasolines, a square with B and the maximum biodiesel content (or XTL, paraffinic diesel) for diesel fuels, and a rhombus for gaseous fuels.
:::

The second remark concerns the **quality index** of fuels: the **octane number** of gasolines and the **cetane number** of diesel fuels. What do they represent?

---

(subsec_octane_and_cetane)=
### Fuel quality: octane and cetane numbers

In a gasoline (spark-ignition) engine, normal combustion starts at the electrodes of the spark plug and progresses gradually through the mixture: a single flame front propagates across the chamber until it reaches the piston crown, and the unburned gases ahead of it (the end gas) are heated partly by the flame and partly by the compression caused by the expansion of the burned gases.

This process may be disturbed. If the end gas, compressed and heated ahead of the flame, reaches its auto-ignition conditions before the flame front arrives, it ignites spontaneously and almost all at once. The resulting pressure waves hit the walls and the piston violently and cause the characteristic metallic noise called **knock** (or **pinking**). Both normal combustion and knock are very fast (they last a few milliseconds), but knock is violent, whereas normal combustion, fast as it is, is smooth and gradual.

:::{figure} 5_combustion_figs/comb_knock.svg
:name: fig-comb-knock
:width: 100%
:align: center

Normal combustion, knock and pre-ignition in a spark-ignition engine, at three instants: in normal combustion a single flame front leaves the spark plug and sweeps the chamber; in knock, the end gas compressed ahead of the flame auto-ignites and launches pressure waves; in pre-ignition, a hot spot ignites the mixture before the spark. Right: conceptual cylinder-pressure traces against crank angle $\theta$ (not to scale; the normal trace in grey for reference): knock adds high-frequency oscillations, pre-ignition starts the pressure rise before the spark and peaks earlier and higher.
:::

**Pre-ignition** is a different phenomenon, although the two are often confused, since they are related. In knock, the mixture is ignited by the spark plug and only the end gas auto-ignites; in pre-ignition, the mixture ignites before the spark, at **hot spots** in the chamber (deposits, a spark plug of an unsuitable heat range…), so that the spark plug plays no part.

In gasoline engines, one of the reasons for knock or pre-ignition is a gasoline with a lower octane number than specified. The **octane number** measures the ability of a fuel to resist auto-ignition (knock) when compressed in the cylinder of an engine. It is measured in a C.F.R. engine, a single-cylinder engine whose compression ratio can be changed while it runs. Two reference hydrocarbons are used: **isooctane** (2,2,4-trimethylpentane), assigned an octane number of 100, and ***n*-heptane**, assigned 0. A fuel with octane number $X$ is one that, in the C.F.R. engine, knocks like a mixture of $X$ % isooctane and $(100-X)$ % *n*-heptane: an octane number of 98 means a fuel whose resistance to knock is equivalent to that of a mixture of 98 % isooctane and 2 % *n*-heptane. Three indicators of the octane number are used:

* The **RON** (*Research Octane Number*): the value usually displayed at filling stations in Europe; it reflects the behaviour of the fuel at low engine speed and temperature, similar to urban driving.
* The **MON** (*Motor Octane Number*): measured under more severe conditions (higher engine speed, preheated mixture, variable spark timing), representative of road driving.
* The **AKI** (*Anti-Knock Index*): the average of RON and MON, used in the United States and Canada.

:::{figure} 5_combustion_figs/comb_octane_refs.svg
:name: fig-comb-octane-refs
:width: 80%
:align: center

Reference fuels of the octane scale: *n*-heptane (ON = 0) and isooctane, 2,2,4-trimethylpentane (ON = 100), as skeletal formulas.
:::

:::{figure} 5_combustion_figs/comb_octane.svg
:name: fig-comb-octane
:width: 100%
:align: center

Research (RON, bars) and motor (MON, markers) octane numbers of pure compounds, with the references *n*-heptane (0) and isooctane (100) outlined and the pump grades 95 and 98 dashed (values from the table of examples of the Wikipedia article *Octane rating*; MON not listed for ethane and benzene; hydrogen: RON of at least 130). Linear alkanes knock readily, and more so the longer the chain; branching, aromatic rings and oxygen raise the octane number.
:::

*n*-heptane and isooctane are chosen as references because of their auto-ignition behaviour: *n*-heptane has one of the lowest minimum auto-ignition temperatures of the hydrocarbons (285 °C; some compounds have lower ones, but they are not as available), whereas isooctane has one of the highest. These temperatures correlate with the tendency of the pure hydrocarbons to auto-ignite, which is why they are taken as the limits of the scale.

:::{figure} 5_combustion_figs/comb_autoignition.svg
:name: fig-comb-autoignition
:width: 100%
:align: center

Minimum auto-ignition temperatures in air at atmospheric pressure (Van Tiggelen, 1968), with *n*-heptane (ON = 0) and isooctane (ON = 100) outlined; the values of the commercial fuels are orders of magnitude.
:::

In diesel engines, both the name and the meaning of the quality index differ. Diesel engines need no spark plug, since the mixture ignites by compression (precisely the opposite of what is sought in gasoline engines). Hence, the fuels sought are those that, once injected into the hot compressed air, ignite readily and develop a smooth, homogeneous flame front through the cylinder. The **cetane number** is the equivalent of the octane number: it measures the ability of a fuel to auto-ignite in a diesel (compression-ignition) engine, and it is related to the time elapsed between the injection of the fuel and the start of its auto-ignition (**ignition delay**).

* A **higher** cetane number means a **shorter** ignition delay and a more progressive pressure rise, so the engine runs more smoothly; efficiency and emissions improve, and cold starting is easier.
* A **lower** cetane number means a **longer** ignition delay, causing higher pressure peaks, with more noise and vibration.

The cetane number owes its name to the way it is determined, just like the octane number. Instead of isooctane and *n*-heptane, the reference hydrocarbons are **cetane** itself (*n*-hexadecane, C$_{16}$H$_{34}$), assigned a cetane number of 100, and **methylnaphthalene** (C$_{10}$H$_7$CH$_3$), assigned 0. A diesel fuel with cetane number $X$ has the same auto-ignition properties as a mixture of $X$ % cetane and $(100-X)$ % methylnaphthalene.


:::{figure} 5_combustion_figs/comb_cetane_refs.svg
:name: fig-comb-cetane-refs
:width: 90%
:align: center

Reference fuels of the cetane scale: cetane, *n*-hexadecane (CN = 100), and 1-methylnaphthalene (CN = 0), as skeletal formulas.
:::