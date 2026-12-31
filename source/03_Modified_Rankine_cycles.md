(sec_rankine_modifications)=
## Modified Rankine Cycles: Reheat and Regeneration

We have previously established that increasing the boiler pressure improves efficiency but introduces a dangerous side effect: **excessive moisture** (wetness) in the final stages of the turbine.

How can we utilize high pressures to gain efficiency without destroying turbine blades with water droplets? The text presents two primary pathways to solve this and further optimize the cycle: **Reheating** and **Regeneration**.

---

(subsec_rankine_reheated)=
### The reheated Rankine cycle

To handle the moisture problem caused by high pressure, one might initially suggest simply superheating the steam to *extremely* high temperatures before the turbine. While this raises the average heat-addition temperature, it is practically impossible due to **metallurgical limits** (materials melt or fail).

The practical engineering solution is the **reheat cycle**.

**How it works:**
instead of expanding the steam in one continuous drop from boiler pressure to condenser pressure, the expansion is split into two (or more) stages:
1.  **High-Pressure expansion:** steam expands in a high-pressure turbine until it reaches an intermediate pressure.
2.  **Reheating:** the steam is sent back to the boiler (or a dedicated heat exchanger) where it is reheated at constant pressure, typically back to the inlet temperature of the first turbine.
3.  **Low-pressure expansion:** the reheated steam expands in a second turbine down to the condenser pressure.

:::{figure} 4_steam_cycles_figs/steam_reheat_plant.svg
:name: fig-steam-reheat-plant
:width: 70%
:align: center

Ideal Rankine cycle with reheating: the steam expands in the high-pressure turbine (3–4), is reheated in the boiler at constant pressure (4–5) and expands again in the low-pressure turbine (5–6).
:::

**Thermodynamic impact:**
the inclusion of states 5 and 6 (in the $T-s$ diagram) shifts the expansion process to the right, significantly reducing the moisture content at the final exit.

:::{figure} 4_steam_cycles_figs/steam_reheat_ts.svg
:name: fig-steam-reheat-ts
:width: 65%
:align: center

$T-s$ diagram of the reheat cycle, computed for water (15 MPa, 600 °C; reheating at 4 MPa back to 600 °C; 10 kPa): the expansion ends at $x_6$ = 0.896, instead of $x$ = 0.804 for a single expansion from state 3, and $\eta_\text{th}$ = 0.450.
:::

The energy equations are adjusted to account for the two stages:

* **Total Heat Input ($q_{\text{in}}$):** includes the primary boiler heat plus the reheat energy.

    $$q_{\text{in}} = q_{\text{primary}} + q_{\text{reheat}} = (h_{\text{primary,out}} - h_{\text{pump,out}}) + (h_{\text{reheat,out}} - h_{\text{reheat,in}})$$

* **Net Turbine Work ($w_{\text{turb,out}}$):** sum of work from both turbines.

    $$w_{\text{turb,out}} = w_{\text{turb,I}} + w_{\text{turb,II}} = (h_{\text{inlet,I}} - h_{\text{outlet,I}}) + (h_{\text{inlet,II}} - h_{\text{outlet,II}})$$

:::{note}
**THE RULE OF DIMINISHING RETURNS**

A single reheat stage can improve cycle efficiency by **4% to 5%** by raising the average temperature of heat addition. One might think: why not add 10 reheat stages?

As the number of stages increases, the expansion and reheat processes approximate an **isothermal** (constant temperature) process at the maximum cycle temperature, which is ideal. However, the efficiency gain from a second stage is only half that of the first, and a third stage offers half that of the second.

**Practical Limit:** because of this rapid diminishing return and the complexity of piping/pressure drops, power plants rarely exceed **two stages** of reheat, and double-reheat is usually reserved for supercritical plants.
:::

---

(subsec_rankine_regeneration_)=
### The regenerative Rankine cycle

If we examine the Ideal Rankine $T-s$ diagram, we see a flaw: the "feedwater" (the liquid leaving the pump) enters the boiler at a relatively low temperature. This means a significant portion of the heat transfer occurs just to bring this cold liquid up to boiling point. This **lowers the average temperature** of heat addition, dragging down efficiency.

**The solution: regeneration**
To fix this, we pre-heat the feedwater (the water leaving the pump) *before* it enters the main boiler.

While we could use a separate heat exchanger, the most practical method is to **bleed (extract) steam** from various points in the turbine. This extracted steam, which could have produced more work, is instead used to heat the feedwater in a device called a **Regenerator** or **Feedwater Heater (FWH)**.

**Benefits of regeneration:**
1.  **Increases thermal efficiency:** raises the average feedwater temperature entering the boiler.
2.  **Deaeration:** helps remove air from the water, preventing corrosion in the boiler.
3.  **Flow control:** reduces the volume of steam passing through the final, large blades of the low-pressure turbine (since some mass was extracted earlier).

There are two main types of Feedwater Heaters: **open** and **closed**.

---

(subsec_rankine_open_fwh)=
### Open feedwater heaters (O-FWH or direct mixing)

An **O-FWH** is essentially a mixing chamber.
* **Process:** extracted steam mixes directly with the cold feedwater from the pump.
* **Ideal outcome:** the mixture leaves the heater as **saturated liquid** at the heater's pressure.

:::{figure} 4_steam_cycles_figs/steam_ofwh_plant.svg
:name: fig-steam-ofwh-plant
:width: 70%
:align: center

Regenerative Rankine cycle with one open feedwater heater (OFW): a fraction $y$ of the steam is extracted from the turbine (6) and mixed with the feedwater coming from pump 1 (2); the mixture leaves as saturated liquid (3) and pump 2 sends it to the boiler (4).
:::

**Analyzing Mass Flow:**
in regenerative cycles, the mass flow rate is not constant throughout the entire loop. We analyze based on **1 kg** of steam flowing through the boiler.
* Let $y$ be the fraction of steam extracted for the heater.
* Then $(1 - y)$ is the fraction that continues to the condenser.

:::{figure} 4_steam_cycles_figs/steam_ofwh_ts.svg
:name: fig-steam-ofwh-ts
:width: 65%
:align: center

$T-s$ diagram of the cycle with an open feedwater heater, per kg of steam through the boiler, computed for water (15 MPa, 600 °C; extraction at 1.2 MPa; 10 kPa): $y$ = 0.227 and $\eta_\text{th}$ = 0.463. The pump rises 1–2 and 3–4 are not exaggerated.
:::

**Energy Analysis (per unit mass of boiler steam):**
* **Heat Input:** $q_{\text{in}} = h_{\text{turb,in}} - h_{\text{boiler,in}}$
* **Heat Rejection:** $q_{\text{out}} = (1 - y)(h_{\text{turb,exit}} - h_{\text{cond,exit}})$
* **Turbine Work:**

    $$w_{\text{turb}} = (h_{\text{in}} - h_{\text{extract}}) + (1-y)(h_{\text{extract}} - h_{\text{exit}})$$

* **Pump Work:** we now have two pumps (one before the mixer, one after).

:::{tip}
**OPTIMIZING HEATERS**

Efficiency increases as we add more heaters. Large power plants may use up to **8 feedwater heaters**. The limit is economic: you stop adding heaters when the fuel savings no longer cover the cost of the equipment.
:::

---

(subsec_rankine_closed_fwh)=
### Closed feedwater heaters (C-FWH)

In a **C-FWH**, the streams **do not mix**. It functions like a standard shell-and-tube heat exchanger.
* **Process:** hot extracted steam flows over tubes carrying the cold feedwater.
* **Pressure:** because they don't mix, the two streams can be at different pressures.

**Ideal vs. Real:**
* *Ideal:* feedwater is heated to the exact exit temperature of the extracted steam.
* *Real:* feedwater leaves slightly cooler than the steam (due to finite heat transfer capability).

:::{figure} 4_steam_cycles_figs/steam_cfwh_plant.svg
:name: fig-steam-cfwh-plant
:width: 70%
:align: center

Regenerative Rankine cycle with one closed feedwater heater (CFW): the extracted steam (7) condenses in the shell without mixing with the feedwater (2–9). Here the condensate (3) is pumped forward into the feedwater line through a mixing chamber (M), the alternative to throttling it backwards through a trap.
:::

**Handling the Condensate:**
after the extracted steam condenses in the shell, it must go somewhere. It is usually routed through a **trap**—a throttling device that drops the pressure (keeping enthalpy constant) and dumps the fluid into a lower-pressure line or the condenser.

:::{figure} 4_steam_cycles_figs/steam_cfwh_ts.svg
:name: fig-steam-cfwh-ts
:width: 65%
:align: center

$T-s$ diagram of the cycle with a closed feedwater heater, computed for water (15 MPa, 600 °C; extraction at 1.2 MPa; 10 kPa; ideal heater, so that the feedwater leaves at the condensate temperature, $T_9 = T_3$): $y$ = 0.225 and $\eta_\text{th}$ = 0.463.
:::

---

(subsec_rankine_fwh_comparison)=
### Comparison and real systems

| Feature | Open feedwater heater | Closed feedwater heater |
| :--- | :--- | :--- |
| **Complexity** | Simple, cheap. | Complex (internal tubing), expensive. |
| **Heat Transfer** | Excellent (direct mixing). | Less efficient (indirect). |
| **Pump Needs** | Requires a pump for each heater (pressure changes at mix). | No separate pumps needed (pressures are independent). |
| **Outcome** | Deaerates water effectively. | Requires separate deaeration. |

**Real-World Application:**

Modern steam power plants rarely choose just one. They typically use a **combination** of open and closed heaters to balance cost, efficiency, and deaeration needs.

:::{figure} 4_steam_cycles_figs/steam_rr_plant.svg
:name: fig-steam-rr-plant
:width: 75%
:align: center

Power plant combining reheating with one closed and one open feedwater heater (15 MPa, 600 °C; reheating at 4 MPa; extractions at 4 MPa and 0.5 MPa; 10 kPa; after Çengel and Boles, example 10-6).
:::

:::{figure} 4_steam_cycles_figs/steam_rr_ts.svg
:name: fig-steam-rr-ts
:width: 65%
:align: center

$T-s$ diagram of that plant, computed for water; the inset enlarges the states that crowd together at 4 MPa and 15 MPa.
:::

---

(subsec_modified_rankine_closure)=
### Conceptual closure

* **Reheat cycles** solve the "wet steam" problem caused by high boiler pressures. By reheating steam between turbine stages, we keep the expansion line in the dry region and improve efficiency by approximating isothermal heat addition.
* **Regenerative cycles** solve the "cold feedwater" problem. By using extracted steam to pre-heat the water, we raise the average temperature of heat addition.
* **Mass fraction ($y$):** in regenerative cycles, math becomes dependent on mass fractions, as flow rates differ in different parts of the loop.
* **Open vs. closed:** open heaters mix fluids (efficient but need pumps); Closed heaters exchange heat through walls (simpler piping, less efficient heat transfer).
* **The modern standard:** a typical large-scale power plant combines **supercritical pressures**, **multiple reheat stages**, and **multiple feedwater heaters** (regenerators) to maximize thermal efficiency.
