 
# Project 005: Detailed Engineering Calculations
## Continuous Industrial Evaporation Process

---

## 1. Problem Statement

A sugar-processing plant uses a continuous evaporator to
concentrate a dilute sugar solution.

The feed contains 10 wt% sugar and 90 wt% water.
The required concentrated product contains 40 wt% sugar.

Determine:

1. Sugar entering the evaporator.
2. Water entering the evaporator.
3. Concentrated liquid product flow rate.
4. Water evaporation rate.
5. Percentage of feed water removed.
6. Sensible heat requirement.
7. Latent heat requirement.
8. Total evaporator heat duty.
9. Heating steam consumption.

---

## 2. Given Data

| Parameter | Symbol | Value | Unit |
|---|---|---:|---|
| Feed flow rate | F | 5000 | kg/h |
| Feed sugar fraction | xF | 0.10 | kg/kg |
| Product sugar fraction | xL | 0.40 | kg/kg |
| Feed temperature | TF | 25 | °C |
| Boiling temperature | Tb | 100 | °C |
| Feed heat capacity | Cp | 4.18 | kJ/kg.K |
| Water latent heat | λw | 2257 | kJ/kg |
| Steam latent heat | λs | 2200 | kJ/kg |

---

## 3. Assumptions

1. The evaporator operates at steady state.
2. Sugar is nonvolatile and does not evaporate.
3. No sugar is lost through the vapor outlet.
4. No heat is lost to the surroundings.
5. Feed heat capacity is constant.
6. Water boils at 100 °C.
7. No boiling-point elevation occurs.
8. Heating steam transfers its latent heat completely.
9. No sensible heating of the heating steam or condensate is included.

---

# PART A: MATERIAL BALANCE

## 4. Calculate Sugar Entering the Evaporator

The sugar mass flow rate is:

Sugar mass flow = Feed flow rate × Sugar mass fraction

Equation:

m_sugar = F × xF

Substitution:

m_sugar = 5000 kg/h × 0.10

Result:

m_sugar = 500 kg/h

Therefore, the sugar entering the evaporator is:

**500 kg/h**

---

## 5. Calculate Water Entering the Evaporator

The feed contains 90 wt% water.

Water mass fraction:

x_water = 1 - xF

x_water = 1 - 0.10

x_water = 0.90

Water entering:

m_water,in = F × x_water

m_water,in = 5000 × 0.90

**m_water,in = 4500 kg/h**

---

## 6. Calculate Concentrated Liquid Product Flow Rate

Sugar is nonvolatile, so all the sugar remains in the liquid product.

Sugar balance:

Sugar entering = Sugar leaving

F × xF = L × xL

Where:

L = concentrated liquid product flow rate.

Rearrange:

L = (F × xF) / xL

Substitute:

L = (5000 × 0.10) / 0.40

L = 500 / 0.40

**L = 1250 kg/h**

Therefore, the concentrated sugar solution product is:

**1250 kg/h**

---

## 7. Calculate Water Remaining in the Product

The concentrated product contains 40 wt% sugar.

Therefore, water fraction:

x_water,L = 1 - 0.40

x_water,L = 0.60

Water in product:

m_water,out = L × x_water,L

m_water,out = 1250 × 0.60

**m_water,out = 750 kg/h**

---

## 8. Calculate Water Evaporated

Total mass balance:

F = L + V

Where:

V = water vapor flow rate.

Rearrange:

V = F - L

Substitute:

V = 5000 - 1250

**V = 3750 kg/h**

Therefore, water evaporated is:

**3750 kg/h**

---

## 9. Verify the Material Balance

Total mass balance:

Input = Output

5000 = 1250 + 3750

5000 = 5000 kg/h

Component balance for sugar:

500 = 500 kg/h

Component balance for water:

4500 = 750 + 3750

4500 = 4500 kg/h

**Material balance error = 0 kg/h**

The material balance is satisfied.

---

## 10. Calculate Percentage of Feed Water Removed

Percentage water removed:

= (Water evaporated / Water entering) × 100

= (3750 / 4500) × 100

**= 83.33%**

The evaporator removes approximately 83.33% of the water entering with the feed.

---

# PART B: ENERGY BALANCE

## 11. Calculate Sensible Heat Requirement

Sensible heat is the energy required to raise the feed temperature
from 25 °C to its assumed boiling temperature of 100 °C.

Equation:

Qs = F × Cp × (Tb - TF)

Given:

F = 5000 kg/h

Cp = 4.18 kJ/kg.K

Tb = 100 °C

TF = 25 °C

Substitute:

Qs = 5000 × 4.18 × (100 - 25)

Qs = 5000 × 4.18 × 75

**Qs = 1,567,500 kJ/h**

Convert to kW:

Qs = 1,567,500 / 3600

**Qs = 435.42 kW**

---

## 12. Calculate Latent Heat Requirement

Latent heat is the energy needed to convert liquid water
into water vapor at the assumed boiling temperature.

Equation:

Ql = V × λw

Given:

V = 3750 kg/h

λw = 2257 kJ/kg

Substitute:

Ql = 3750 × 2257

**Ql = 8,463,750 kJ/h**

Convert to kW:

Ql = 8,463,750 / 3600

**Ql = 2351.04 kW**

---

## 13. Calculate Total Heat Duty

Total heat requirement:

Qtotal = Qs + Ql

Substitute:

Qtotal = 1,567,500 + 8,463,750

**Qtotal = 10,031,250 kJ/h**

Convert to kW:

Qtotal = 10,031,250 / 3600

**Qtotal = 2786.46 kW**

Therefore, the estimated heat duty is:

**2786.46 kW**

---

## 14. Calculate Heating Steam Consumption

Assume heating steam provides:

λs = 2200 kJ/kg

The heating steam consumption is calculated using:

Steam flow rate = Total heat duty / Steam latent heat

Equation:

ms = Qtotal / λs

Substitute:

ms = 10,031,250 / 2200

**ms = 4560.00 kg/h**

Therefore, estimated heating steam consumption is:

**4560 kg/h**

---

# PART C: ENGINEERING VERIFICATION

## 15. Verify the Energy Balance

Heat supplied by heating steam:

Qsteam = ms × λs

Qsteam = 4560.00 × 2200

Qsteam = 10,032,000 kJ/h

The slight difference from the calculated process heat duty is due to rounding the steam flow rate to 4560 kg/h.

Using the unrounded value:

ms = 10,031,250 / 2200

ms = 4560.795 kg/h

Qsteam = 4560.795 × 2200

Qsteam = 10,031,250 kJ/h

Therefore:

Qsteam = Qprocess

The ideal energy balance is satisfied.

---

## 16. Summary of Final Results

| Parameter | Result | Unit |
|---|---:|---|
| Feed flow rate | 5000 | kg/h |
| Sugar entering | 500 | kg/h |
| Water entering | 4500 | kg/h |
| Concentrated product | 1250 | kg/h |
| Sugar in product | 500 | kg/h |
| Water in product | 750 | kg/h |
| Water evaporated | 3750 | kg/h |
| Water removal | 83.33 | % |
| Sensible heat | 1,567,500 | kJ/h |
| Latent heat | 8,463,750 | kJ/h |
| Total heat duty | 10,031,250 | kJ/h |
| Total heat duty | 2786.46 | kW |
| Steam consumption | 4560.795 | kg/h |

---

## 17. Engineering Interpretation

The evaporator receives 5000 kg/h of dilute sugar solution
containing 10 wt% sugar.

It produces 1250 kg/h of concentrated sugar solution
containing 40 wt% sugar.

The process evaporates 3750 kg/h of water.

Approximately 83.33% of the incoming water is removed.

The estimated heat duty is 2786.46 kW.

The ideal heating steam requirement is approximately
4560.795 kg/h.

The latent heat requirement is greater than the sensible
heat requirement, showing that vaporization accounts for
most of the thermal energy demand.

---

## 18. Engineering Limitations

This calculation is a preliminary educational model.

Actual industrial evaporator design must consider:

- Boiling-point elevation.
- Heat losses.
- Temperature-dependent heat capacity.
- Steam pressure and saturation temperature.
- Condensate outlet conditions.
- Fouling and scaling.
- Heat-transfer coefficient.
- Heat-transfer surface area.
- Operating pressure and vacuum conditions.
- Multiple-effect evaporation and vapor recompression.

These factors can significantly affect actual energy consumption
and equipment sizing.

---

## 19. Conclusion

The material and energy balances demonstrate how a continuous
evaporator concentrates a dilute sugar solution.

The calculations provide a foundation for studying industrial
evaporator selection, equipment sizing, thermal efficiency,
and process optimization.

**Project classification:** Educational engineering calculation.
**Operating model:** Continuous steady-state evaporator.
**Validation status:** Analytical calculations with mass and
energy balance verification.
