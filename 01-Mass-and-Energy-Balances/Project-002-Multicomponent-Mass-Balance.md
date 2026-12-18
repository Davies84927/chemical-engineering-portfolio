
# Project 002: Multi-Component Mass Balance

## 1. Project Overview
This project investigates a continuous mixing process involving sodium hydroxide, sodium chloride and water.

## 2. Engineering Objective
Determine the unknown feed flow rate and total product flow rate using component mass balances.

## 3. Given Data

Feed A:
- Flow rate: 500 kg/h
- NaOH: 20 wt%
- NaCl: 0 wt%
- Water: 80 wt%

Feed B:
- Flow rate: Unknown
- NaOH: 0 wt%
- NaCl: 20 wt%
- Water: 80 wt%

Product:
- NaOH: 10 wt%
- NaCl: 10 wt%
- Water: 80 wt%

## 4. Assumptions
- Steady-state operation.
- No chemical reactions.
- No evaporation or material losses.
- Complete mixing.
- No accumulation.

## 5. Governing Equations

NaOH balance:

FA*xA_NaOH + FB*xB_NaOH = P*xP_NaOH

NaCl balance:

FA*xA_NaCl + FB*xB_NaCl = P*xP_NaCl

Water balance:

FA*xA_water + FB*xB_water = P*xP_water

## 6. Calculations

NaOH balance:

500(0.20) + FB(0) = P(0.10)

P = 1000 kg/h

NaCl balance:

500(0) + FB(0.20) = 1000(0.10)

FB = 500 kg/h

Water balance:

500(0.80) + 500(0.80) = 1000(0.80)

800 = 800 kg/h

## 7. Final Results

| Parameter | Result |
|---|---:|
| Feed A | 500 kg/h |
| Feed B | 500 kg/h |
| Product | 1000 kg/h |
| NaOH in product | 100 kg/h |
| NaCl in product | 100 kg/h |
| Water in product | 800 kg/h |

## 8. Degrees of Freedom

Unknown variables = 2

Independent component equations = 2

DOF = 2 - 2 = 0

The problem is exactly solvable.

## 9. Conclusion

The required Feed B flow rate is 500 kg/h.

The total product flow rate is 1000 kg/h.

The final product contains 10 wt% NaOH, 10 wt% NaCl and 80 wt% water.

## 10. Project Limitations
This is an educational steady-state mass balance. No experimental validation, equipment sizing or industrial operating validation has been performed.
