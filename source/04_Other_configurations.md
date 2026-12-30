(sec_other_configurations)=
## Other configurations: beyond the standard Rankine cycle

Having explored the ideal and real Rankine cycles, along with modifications like reheat and regeneration, we now turn to alternative configurations used in industry. These designs address specific needs, such as utilizing low-temperature heat sources or maximizing efficiency by combining different thermodynamic cycles.

---

(subsec_cogeneration)=
### Cogeneration

In the standard power cycles discussed so far, the sole objective is to convert heat into **work** (electricity), which is the most valuable form of energy. The remaining heat is rejected to the environment (lake, ocean, atmosphere) because its quality is considered too low to be useful.

However, many industries require massive inputs of heat energy, known as **process heat**.
* **Industries:** chemical, paper, oil refining, steel, food processing, and textiles.
* **Requirements:** steam typically between $5$ and $7\ \text{atm}$ and temperatures of $150\text{--}200 \ ^\circ\text{C}$.

**The thermodynamic problem:**
Traditionally, these industries burn fuel (coal, gas, oil) just to generate this low-temperature steam. This is highly inefficient because fuel combustion generates very high temperatures (high-quality energy), which is then immediately degraded to produce low-temperature steam (low-quality energy). Using high-quality potential to perform a low-quality task is a waste of exergy.

**The solution:**
Since these industries need both **electricity** and **process heat**, it makes sense to produce the electricity first and use the "waste" heat from that process to supply the factory floor.

**Definition:**
**Cogeneration** is the production of more than one form of useful energy (usually process heat + electricity) from a single energy source.

:::{figure} 4_steam_cycles_figs/steam_cogen.svg
:name: fig-steam-cogen
:width: 100%
:align: center

Cogeneration: (a) plant that only supplies process heat; (b) ideal cogeneration plant, where all the heat not converted into work goes to the process (illustrative figures: 120 kW in, 20 kW of work, 100 kW of process heat, negligible pump work); (c) cogeneration plant with an expansion valve, an extraction to the process heater and a condenser, so that power and process heat can follow the demand (7 MPa, 500 °C; 500 kPa; 5 kPa; after Çengel and Boles, example 10-8).
:::

---

(subsec_combined_cycle)=
### Combined cycle (gas-steam)

The relentless pursuit of higher thermal efficiency led engineers to combine different cycles. The most important configuration is the **combined gas-steam cycle**, which places a gas power cycle on top of a steam power cycle.

**The synergy:**
* **Gas cycle (Brayton):** operates at very high temperatures. Modern gas turbines handle inlet temperatures up to $1425 \ ^\circ\text{C}$ (thanks to ceramic coatings and blade cooling). However, they exhaust gas at relatively high temperatures ($>500 \ ^\circ\text{C}$), representing wasted potential.
* **Steam cycle (Rankine):** limited by metallurgical constraints to roughly $620\ ^\circ\text{C}$.

**How it works:**
Instead of wasting the hot exhaust from the gas turbine, it is routed into a heat exchanger that acts as the **boiler** (evaporator) for a steam cycle located "beneath" it.
1.  **Top:** gas turbine produces work and hot exhaust.
2.  **Bottom:** steam cycle uses that exhaust to boil water and produce more work.

:::{figure} 4_steam_cycles_figs/ccgt.svg
:name: fig-ccgt
:width: 85%
:align: center

Combined gas–steam cycle: the gas-turbine exhaust raises steam in a heat-recovery steam generator (HRSG), the only component shared by the gas cycle (Brayton, top) and the steam cycle (Rankine, bottom).
:::

**Result:**
The combined cycle utilizes the high-temperature capabilities of gas turbines and the heat-recovery capabilities of steam cycles. Thermal efficiencies can exceed **$60\%$**, significantly higher than either cycle operating alone.

:::{figure} 4_steam_cycles_figs/steam_combined_ts.svg
:name: fig-steam-combined-ts
:width: 90%
:align: center

Combined gas–steam cycle on a single $T-s$ chart: gas cycle (air as an ideal gas, pressure ratio 8, 300 K and 1300 K) and steam cycle (8 MPa, 400 °C, 10 kPa), each per kg of its own fluid, so the gas cycle is drawn on its own entropy scale. The exhaust, cooled from 445 °C to 177 °C in the HRSG (8–9), supplies the heating 2–3 of the steam (0.092 kg of steam per kg of air): $\eta_\text{th}$ = 0.448 for the gas cycle alone, 0.380 for the steam cycle alone and 0.582 for the combined cycle. The pump rise 1–2 is exaggerated.
:::

---

(subsec_working_fluid_characteristics)=
### Desirable characteristics of a working fluid

Water is the most common fluid because it is cheap and available, but it is not thermodynamically "ideal." An ideal working fluid would possess the following wish-list of properties:

1.  **High critical temperature:** this allows isothermal heat transfer at high temperatures (closer to Carnot efficiency).
2.  **Safe maximum pressure:** high temperatures should not require dangerously high pressures that stress materials.
3.  **Low triple point:** must be below the temperature of the surroundings to prevent the fluid from freezing during shutdowns or in cold condensers.
4.  **Manageable condenser pressure:** saturation pressure at ambient temperature should not be extremely low (vacuum). Pressures far below atmospheric allow air to leak into the system, which is detrimental.
5.  **High enthalpy of vaporization:** allows large heat transfer with low mass flow rates (smaller pumps/pipes).
6.  **"Inverted U" saturation dome:** the shape of the dome should encourage dry expansion, eliminating the need for reheat or excessive superheating to avoid moisture in the turbine.
7.  **Physical properties:** high thermal conductivity, non-toxic, chemically inert, and inexpensive.

---

(subsec_organic_rankine)=
### Organic Rankine cycle (ORC)

Since no single fluid is perfect, engineers select fluids based on the application. For **low-temperature heat sources** (waste industrial heat, geothermal, solar collectors), water is often poor because boiling it requires high temperatures or vacuum pressures.

**The solution:**
**Organic Rankine cycles** replace water with organic fluids (refrigerants, hydrocarbons).

**Advantages:**
* They boil at lower temperatures, making them perfect for recovering low-grade heat.
* **The saturation dome:** many organic fluids have a saturation dome shaped such that isentropic expansion naturally stays in the "dry" superheated region. This eliminates the risk of turbine blade erosion and removes the need for superheating.

:::{figure} 4_steam_cycles_figs/steam_orc_domes.svg
:name: fig-steam-orc-domes
:width: 95%
:align: center

Saturation domes on $T-s$ from 0 °C up to the critical point (CoolProp, each fluid with its default entropy reference): (a) water and the organic fluids to scale; (b) the organic fluids enlarged. The saturated-vapour line of water leans to the right as the temperature drops ($ds_g/dT<0$, wet expansion), whereas that of the organic fluids leans to the left ($ds_g/dT>0$), so their isentropic expansion stays in the superheated region.
:::

---

(subsec_binary_cycle)=
### Binary cycle

A **binary cycle** uses two Rankine loops with different fluids: one for high temperatures and one for lower temperatures.
* **Top cycle:** uses a fluid with a very high critical temperature (e.g., mercury, sodium, potassium).
* **Bottom cycle:** uses water.
* **Interface:** the condenser of the top cycle serves as the boiler for the bottom cycle.

:::{figure} 4_steam_cycles_figs/steam_binary_plant.svg
:name: fig-steam-binary-plant
:width: 85%
:align: center

Binary mercury–steam cycle: the heat exchanger is the condenser of the mercury (top) cycle and, at the same time, the boiler of the steam (bottom) cycle; the steam is then superheated in the furnace before entering its turbine.
:::

**The mercury example:**
Mercury has a critical temperature of $898 \ ^\circ\text{C}$ (excellent for high-temp heat absorption) and low critical pressure.
* *Why not use mercury alone?* At ambient temperatures ($32 \ ^\circ\text{C}$), mercury's saturation pressure is virtually zero ($0.07\ \text{Pa}$). Maintaining such a vacuum is impossible.
* *The fix:* use mercury only for the high-temperature loop. Condense it at roughly $237 \ ^\circ\text{C}$ (where its pressure is manageable), and use that heat to boil water for the bottom loop.

:::{figure} 4_steam_cycles_figs/steam_binary_ts.svg
:name: fig-steam-binary-ts
:width: 80%
:align: center

Binary cycle on $T-s$: real water dome and steam cycle (raised at 200 °C, superheated to 500 °C, condensed at 40 °C) and sketched mercury dome (critical point 898 °C) with the mercury cycle boiling at 510 °C and condensing at 237 °C, on its own entropy scale. The pump rises 1–2 and 5–6 are exaggerated.
:::

**Outcome:**
Binary cycles approximate the Carnot cycle more closely than a single water cycle, achieving efficiencies $>50\%$. However, due to the toxicity and cost of fluids like mercury, they have largely been superseded by **combined cycles** (gas-steam), which are safer and even more efficient.

---

(subsec_configurations_closure)=
### Conceptual closure

* **Cogeneration** stops the waste of low-grade heat by generating electricity *before* supplying process steam to industries, maximizing the total utility of the fuel.
* **Combined cycles** represent the current gold standard for efficiency ($>60\%$) by stacking a high-temp gas cycle on top of a medium-temp steam cycle.
* **Working fluids:** water is the standard, but **organic fluids** are superior for low-grade heat recovery (ORC), and liquid metals (mercury/sodium) were historically used in **binary cycles** to push temperature limits before gas turbines became dominant.
* **The goal:** every configuration—whether modifying the cycle layout or changing the fluid—aims to better match the heat source to the thermodynamic process, minimizing exergy destruction.
