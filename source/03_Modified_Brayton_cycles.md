(sec_brayton_modified_cycles)=
## Modified Brayton cycles: regeneration, intercooling, and reheating

The simple Brayton cycle provides the reference framework for gas-turbine analysis, but practical designs often incorporate additional devices in order to improve either **thermal efficiency** or **net specific work**. The most relevant modifications are **regeneration**, **intercooling** (during compression), and **reheating** (during expansion). These modifications are introduced here first in ideal terms and later contrasted with the main deviations observed in real cycles.

---

(subsec_brayton_regeneration)=
### Brayton cycle with regeneration

**Regeneration** is a strategy by which thermal energy contained in a hot stream is transferred to a colder stream within the cycle, so that the working fluid enters the combustor at a higher temperature. In practice, the regenerator is simply a **heat exchanger**. Regeneration is also central to the Stirling and Ericsson cycles.

In a Brayton cycle, the physical motivation is immediate: the turbine exhaust temperature is often significantly higher than the compressor discharge temperature. Therefore, part of the exhaust energy that would otherwise be rejected to the environment can be used to **preheat the compressed air** before heat addition.

:::{important}

**WHEN REGENERATION IS BENEFICIAL**

Regeneration improves the thermal efficiency only if the turbine exhaust is hotter than the compressor discharge: $T_4 > T_2$. If this condition is not met (typical at high pressure ratios), heat transfer would occur in the opposite direction and the cycle efficiency would decrease.

:::

The compressor outlet is heated from state $2$ to state $5$ in the regenerator, while the turbine exhaust is cooled accordingly. The maximum temperature the compressed air can reach is limited by the turbine exhaust inlet temperature $T_4$. Even for an ideal regenerator, $T_5$ cannot exceed $T_4$.

:::{figure} 2_gas_cycles_figs/plant_regen.svg
:name: fig-plant-regen
:width: 60%
:align: center

Brayton cycle with a regenerator: the turbine exhaust (4) preheats the compressed air (2 → 5) before the combustion chamber; the exhaust leaves at state 6.
:::

Neglecting kinetic and potential energy changes and assuming the regenerator is well insulated, the heat transferred to the compressed air is:

(eq_q_regen)=
$$
q_{\text{regen}} = h_5 - h_2 .
$$

For an ideal regenerator, the maximum possible preheating corresponds to:

(eq_q_regen_ideal)=
$$
q_{\text{regen,id}} = h_4 - h_2 .
$$

---

(subsec_regenerator_effectiveness)=
### Regenerator effectiveness

The degree to which a real regenerator approaches the ideal limit is measured by its **effectiveness** $\varepsilon$:

(eq_regen_effectiveness)=
$$
\varepsilon = \frac{h_5 - h_2}{h_4 - h_2}.
$$

Under the standard cold-air assumption ($c_p = \text{const.}$), this becomes:

(eq_regen_effectiveness_T)=
$$
\varepsilon
= \frac{T_5 - T_2}{T_4 - T_2}.
$$

A higher effectiveness implies stronger preheating and therefore a lower fuel requirement for reaching the desired turbine inlet temperature.

:::{figure} 2_gas_cycles_figs/regen_ts_pair.svg
:name: fig-regen-ts
:width: 100%
:align: center

$T-s$ diagrams of the regenerative cycle: (a) ideal regenerator ($\varepsilon = 1$, $T_5 = T_4$); (b) real regenerator ($\varepsilon < 1$), where 5′ marks the ideal outlet state. The dotted lines join states at equal temperature.
:::

:::{note}

**EFFECTIVENESS VS. PRACTICAL DESIGN**

High effectiveness usually requires a larger heat exchanger area, which increases size, cost, and typically the associated pressure drop. In practice, regenerator effectiveness values above $\varepsilon \approx 0.85$ are uncommon.

:::

---

(subsec_eta_brayton_regen)=
### Thermal efficiency with regeneration

The definition of thermal efficiency remains unchanged, but the heat input and heat rejection terms are modified because part of the heating is now provided by the regenerator rather than by combustion.

For an ideal Brayton cycle with an ideal regenerator, and under the standard cold-air assumption, the efficiency may be expressed as:

(eq_eta_brayton_regen)=
$$
\eta_{\text{th,Brayton,regen}} = 1 - \frac{q_{\text{out}}}{q_{\text{in}}}.
$$

In this configuration, the cycle efficiency becomes primarily dependent on:

- the pressure ratio $r_p$,
- the ratio between maximum and minimum cycle temperatures ($T_3/T_1$).

Qualitatively, regeneration is most effective for **low pressure ratios** and relatively moderate temperature ratios, precisely because the condition $T_4 > T_2$ is then more easily satisfied.

:::{figure} 2_gas_cycles_figs/eta_regen_rp.svg
:name: fig-eta-regen-rp
:width: 70%
:align: center

Efficiency against the pressure ratio without regeneration (solid) and with an ideal regenerator (dashed) for $T_1/T_3 = 1/5$, $1/4$ and $1/3$; the shaded band marks typical pressure ratios.
:::

---

(subsec_intercooling_reheating)=
### Brayton cycle with intercooling, reheating, and regeneration

The net specific work of a Brayton cycle is the difference between turbine work output and compressor work input. Therefore, it can be increased by:

- reducing compressor work,
- increasing turbine work,
- or doing both simultaneously.

#### Intercooling (multistage compression)

A direct way to reduce the compressor work is to split compression into multiple stages and cool the working fluid between stages (**intercooling**). As the number of stages increases, compression approaches a quasi-isothermal process carried out near the compressor inlet temperature. Since compression work depends strongly on specific volume, reducing temperature reduces specific volume and therefore reduces the required work input.

:::{figure} 2_gas_cycles_figs/plant_ic.svg
:name: fig-plant-ic
:width: 80%
:align: center

Brayton cycle with two-stage compression and intercooling.
:::

:::{figure} 2_gas_cycles_figs/ic_diagrams.svg
:name: fig-ic-diagrams
:width: 100%
:align: center

$T-s$ and $p-v$ diagrams of the ideal cycle with two-stage compression and intercooling (states as in the sketch), over the simple cycle (dashed grey).
:::

:::{figure} 2_gas_cycles_figs/sgt_intercooled.svg
:name: fig-sgt-intercooled
:width: 90%
:align: center

Intercooling in a gas turbine for power generation: the low-pressure compressor, intercooler and high-pressure compressor are driven by the high-pressure turbine (gas generator, one shaft), and a free power turbine drives the generator.
:::

#### Reheating (multistage expansion)

A direct way to increase turbine work is to split expansion into multiple stages and heat the working fluid between stages (**reheating**). As the number of stages increases, expansion approaches a quasi-isothermal process carried out near the maximum allowable temperature, which increases specific volume and therefore increases the obtainable work output.

:::{figure} 2_gas_cycles_figs/plant_rh.svg
:name: fig-plant-rh
:width: 80%
:align: center

Brayton cycle with two-stage expansion and reheating.
:::

:::{figure} 2_gas_cycles_figs/rh_diagrams.svg
:name: fig-rh-diagrams
:width: 100%
:align: center

$T-s$ and $p-v$ diagrams of the ideal cycle with two-stage expansion and reheating (states as in the sketch), over the simple cycle (dashed grey).
:::

These two ideas can be summarized through a single physical principle:

:::{important}

**DESIGN PRINCIPLE (SPECIFIC VOLUME EFFECT)**

For steady-flow compression and expansion, the magnitude of the work is strongly linked to the specific volume of the fluid.

- To reduce compressor work, compression should occur at the lowest possible specific
  volume (low temperature) $\Rightarrow$ intercooling.
- To increase turbine work, expansion should occur at the highest possible specific
  volume (high temperature) $\Rightarrow$ reheating.
  
:::

Intercooling decreases the compressor discharge temperature, and reheating increases the turbine exhaust temperature. Both trends tend to make regeneration more feasible and potentially more beneficial, leading to combined designs with **intercooling, reheating, and regeneration**.

---

(subsec_two_stage_brayton_layout)=
### Two-stage ideal layout with intercooling, reheating, and regeneration

A representative ideal configuration includes:

- two compressor stages with intercooling,
- a regenerator before the combustor,
- two turbine stages with reheating,
- and heat recovery through the regenerator from turbine exhaust.

:::{figure} 2_gas_cycles_figs/plant_full.svg
:name: fig-plant-full
:width: 100%
:align: center

Brayton cycle with intercooling, reheating and regeneration; states 1 to 10 as in the sequence below.
:::

A typical state sequence may be described as follows:

1. $1 \rightarrow 2$: first-stage isentropic compression,
2. $2 \rightarrow 3$: intercooling at constant pressure (often idealized as returning to $T_1$),
3. $3 \rightarrow 4$: second-stage isentropic compression,
4. $4 \rightarrow 5$: regeneration (preheating at constant pressure),
5. $5 \rightarrow 6$: primary heat addition (combustion) at constant pressure,
6. $6 \rightarrow 7$: first-stage isentropic expansion,
7. $7 \rightarrow 8$: reheating at constant pressure (often idealized as returning to $T_6$),
8. $8 \rightarrow 9$: second-stage isentropic expansion,
9. $9 \rightarrow 10$: exhaust cooling through the regenerator at constant pressure.

The cycle is then closed either by further cooling to state $1$ (closed-cycle idealization) or by discharge and renewal of the working fluid (typical open-cycle operation).

:::{figure} 2_gas_cycles_figs/full_diagrams.svg
:name: fig-full-diagrams
:width: 100%
:align: center

$T-s$ and $p-v$ diagrams of the ideal cycle with intercooling, reheating and regeneration ($r_p = 8$, $T_1 = 300$ K, $T_{\max} = 1300$ K); $q_{\text{regen}}$ passes from the exhaust (9 → 10) to the compressed air (4 → 5).
:::

---

(subsec_real_brayton_deviations)=
### Ideal vs. real Brayton cycles

Real Brayton cycles deviate from ideal predictions mainly due to:

1. **Irreversibilities in compression and expansion**  
   Compression and expansion are not isentropic. This motivates the definition of compressor and turbine **isentropic efficiencies**. In a $T\!-\!s$ diagram, real processes deviate toward higher entropy values, reducing the enclosed area and therefore decreasing the net work output.

   - Compressor irreversibility increases the work input required for a given pressure ratio and tends to reduce overall efficiency.
   - Turbine irreversibility reduces the work output for a given inlet state and also decreases efficiency.

2. **Pressure drops in heat addition and heat rejection devices**  
   In practice, pressure losses occur in combustion chambers, heat exchangers, regenerators, and exhaust systems.

   - Pressure drops upstream of the turbine reduce turbine work output.
   - Pressure drops at the exhaust side reduce the effective expansion capability and also reduce net power.

Both effects reduce the net specific work and typically require higher fuel input for the same useful power output.

:::{figure} 2_gas_cycles_figs/loss_all_pair.svg
:name: fig-loss-all
:width: 100%
:align: center

Real Brayton cycle with all the losses (isentropic efficiencies and pressure drops) over the ideal cycle (dashed grey): (a) $p-v$; (b) $T-s$.
:::

:::{figure} 2_gas_cycles_figs/loss_isen_pair.svg
:name: fig-loss-isen
:width: 100%
:align: center

Compression ($\eta_{\text{is,C}} = 0.80$) and expansion ($\eta_{\text{is,T}} = 0.85$) losses in the $T-s$ plane: irreversible processes dashed; pale green, net work; pale blue, heat rejected; red, heat no longer added (a) or extra heat rejected (b).
:::

:::{figure} 2_gas_cycles_figs/loss_dp_pair.svg
:name: fig-loss-dp
:width: 100%
:align: center

Pressure losses ($T-s$): (a) in the combustion chamber ($p_3 = 0.75\,p_2$, shown exaggerated for clarity); (b) in the exhaust ($p_4 = 1.25\,p_1$). The ideal cycle is dashed grey; the red strip is the extra heat rejected.
:::

---

(subsec_brayton_modified_conceptual_closure)=
### Conceptual closure

- Regeneration recovers part of the turbine exhaust energy to preheat compressed air.
- Regeneration is beneficial only if $T_4 > T_2$; otherwise it degrades performance.
- Regenerator effectiveness quantifies how close the device is to the ideal limit.
- Intercooling reduces compressor work; reheating increases turbine work.
- Intercooling and reheating often make regeneration more feasible.
- Real Brayton cycles deviate from ideal ones due to irreversibilities and pressure drops, which reduce net work and efficiency.
