
# Project 006: Detailed Distillation Calculations

## 1. Objective

Perform material balances on an ethanol-water distillation
column and determine the distillate and bottoms flow rates,
component flow rates and ethanol recovery.

## 2. Given Data

| Parameter | Value |
|---|---:|
| Feed flow rate | 1000 kg/h |
| Feed ethanol concentration | 15 wt% |
| Feed water concentration | 85 wt% |
| Distillate ethanol concentration | 90 wt% |
| Bottoms ethanol concentration | 2 wt% |

## 3. Assumptions

1. Steady-state operation.
2. No accumulation.
3. No chemical reaction.
4. No material losses.
5. Ethanol and water are the only components.
6. Mass fractions are used throughout.

## 4. Calculate Feed Components

Ethanol entering:

mE,F = F × xF

= 1000 × 0.15

= 150 kg/h

Water entering:

mW,F = F × (1 - xF)

= 1000 × 0.85

= 850 kg/h

## 5. Calculate Distillate Flow Rate

Ethanol component balance:

F × xF = D × xD + B × xB

Overall balance:

F = D + B

Therefore:

D = F × (xF - xB) / (xD - xB)

Substitute:

D = 1000 × (0.15 - 0.02) / (0.90 - 0.02)

D = 130 / 0.88

D = 147.727 kg/h

## 6. Calculate Bottoms Flow Rate

B = F - D

B = 1000 - 147.727

B = 852.273 kg/h

## 7. Calculate Ethanol in Distillate

mE,D = D × xD

= 147.727 × 0.90

= 132.955 kg/h

## 8. Calculate Ethanol in Bottoms

mE,B = B × xB

= 852.273 × 0.02

= 17.045 kg/h

## 9. Calculate Water in Distillate

mW,D = D × (1 - xD)

= 147.727 × 0.10

= 14.773 kg/h

## 10. Calculate Water in Bottoms

mW,B = B × (1 - xB)

= 852.273 × 0.98

= 835.227 kg/h

## 11. Calculate Ethanol Recovery

Recovery = (Ethanol in distillate / Ethanol in feed) × 100

= (132.955 / 150) × 100

= 88.64%

## 12. Material Balance Verification

Ethanol balance:

150 = 132.955 + 17.045

Water balance:

850 = 14.773 + 835.227

Overall balance:

1000 = 147.727 + 852.273

All component and overall mass balances are satisfied.

## 13. Summary of Results

| Parameter | Result | Unit |
|---|---:|---|
| Feed flow rate | 1000.000 | kg/h |
| Ethanol in feed | 150.000 | kg/h |
| Water in feed | 850.000 | kg/h |
| Distillate flow rate | 147.727 | kg/h |
| Bottoms flow rate | 852.273 | kg/h |
| Ethanol in distillate | 132.955 | kg/h |
| Ethanol in bottoms | 17.045 | kg/h |
| Water in distillate | 14.773 | kg/h |
| Water in bottoms | 835.227 | kg/h |
| Ethanol recovery | 88.64 | % |

## 14. Engineering Interpretation

The distillation column receives 1000 kg/h of ethanol-water
mixture containing 15 wt% ethanol.

The calculated distillate flow rate is 147.727 kg/h,
with an ethanol concentration of 90 wt%.

The bottoms flow rate is 852.273 kg/h, containing 2 wt%
ethanol.

The calculated ethanol recovery is 88.64%.

## 15. Engineering Limitations

This project is a simplified material-balance study.

Actual distillation column design requires:

- Vapor-liquid equilibrium calculations.
- Relative volatility determination.
- Number of theoretical stages.
- Reflux ratio selection.
- Feed thermal condition.
- Column diameter and height.
- Pressure-drop calculations.
- Condenser and reboiler duties.
- Tray or packing selection.
- Hydraulic and mechanical design.

Ethanol and water form an azeotrope at atmospheric pressure.
The specified 90 wt% ethanol product is below the atmospheric
azeotropic composition, but actual achievable performance
depends on pressure and vapor-liquid equilibrium.

## 16. Conclusion

The material balance demonstrates how an ethanol-water
mixture can be separated into an ethanol-rich distillate
and a water-rich bottoms stream.

The calculated ethanol recovery is 88.64%.

Project classification: Educational engineering calculation.
Validation status: Analytical mass balances verified.
