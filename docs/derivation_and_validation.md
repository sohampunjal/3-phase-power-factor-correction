# Mathematical Derivation & Validation Report

## 1. Delta-Connected Capacitor Bank Derivation
To correct a lagging industrial power factor from $\text{PF}_{\text{old}}$ to $\text{PF}_{\text{target}}$, the required 3-phase reactive power compensation is:

$$Q_C = Q_{\text{old}} - P_{\text{total}} \cdot \tan(\arccos(\text{PF}_{\text{target}}))$$

For a balanced 3-phase system, each phase handles one-third of the total reactive power (converted from kVAR to VAR):

$$Q_{\text{phase}} = \frac{Q_C \times 1000}{3}$$

Since capacitive reactance is $X_C = \frac{1}{2\pi f C_\Delta}$, the reactive power supplied by one capacitor is:

$$Q_{\text{phase}} = \frac{V_{\text{phase}}^2}{X_C} = V_{\text{phase}}^2 \cdot (2\pi f C_\Delta)$$

In a **Delta ($\Delta$)** connection, $V_{\text{phase}} = V_{LL}$. Equating the two expressions and solving for $C_\Delta$ gives:

$$C_\Delta = \frac{Q_C \times 1000}{3 \cdot (2\pi f) \cdot V_{LL}^2}$$

*(A Delta bank is preferred over a Star bank in industry because Star requires $3\times$ larger capacitance per phase for the same kVAR rating.)*

## 2. Sample Validation (415 V, 50 Hz Plant)
* **Loads:** 15 kW (0.75 PF), 10 kW (0.80 PF), 8 kW (0.70 PF), 5 kW (1.00 PF)
* **Total Active Power ($P$):** `38.00 kW`
* **Initial Reactive Power ($Q_{\text{old}}$):** `28.89 kVAR`
* **Target Reactive Power at 0.95 PF ($Q_{\text{new}}$):** `12.49 kVAR`
* **Required Compensation ($Q_C$):** `16.40 kVAR`
* **Calculated Delta Capacitance ($C_\Delta$):** `101.04 µF` per phase
* **Line Current Drop:** `66.41 A` → `55.65 A` (`16.2%` reduction)
