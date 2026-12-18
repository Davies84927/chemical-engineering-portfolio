
# Project 003: Continuous Process with Recycle and Purge

## 1. Project Overview
This project investigates a steady-state chemical reactor system involving fresh feed, recycle and purge streams.

## 2. Reaction
A -> B

The reaction has a 1:1 molar stoichiometric ratio.


## 3. Given Data

- Fresh feed: 100 kmol/h
- Reactant A: 90 mol%
- Inert I: 10 mol%
- Single-pass conversion: 40%
- Purge fraction: 10%
- Recycle fraction: 90%

## 4. Assumptions
- Steady-state operation.
- Inert gas does not react.
- Complete recovery of product B.
- No material losses other than purge.
- Recycle and purge have identical compositions.

## 5. Calculations

Fresh A:
100 * 0.90 = 90 kmol/h

Fresh inert:
100 * 0.10 = 10 kmol/h

Inert balance:
10 = 0.10 * RI

RI = 100 kmol/h

Reactant A balance:
RA = 90 + 0.90 * 0.60 * RA

0.46 * RA = 90

RA = 195.652 kmol/h

A reacted:
0.40 * 195.652 = 78.261 kmol/h

Unreacted A:
0.60 * 195.652 = 117.391 kmol/h

Product B:
78.261 kmol/h

Separator gas:
117.391 + 100 = 217.391 kmol/h

Recycle:
0.90 * 217.391 = 195.652 kmol/h

Purge:
0.10 * 217.391 = 21.739 kmol/h

## 6. Results

| Parameter | Flow rate |
|---|---:|
| A entering reactor | 195.652 kmol/h |
| Inert entering reactor | 100 kmol/h |
| A reacted | 78.261 kmol/h |
| Unreacted A | 117.391 kmol/h |
| Product B | 78.261 kmol/h |
| Recycle | 195.652 kmol/h |
| Purge | 21.739 kmol/h |

## 7. Overall Conversion

Overall conversion = Product B / Fresh A

= 78.261 / 90

= 86.96%

## 8. Mass Balance Verification

Reactant A:
90 = 78.261 + 11.739

Inert:
10 = 10

Overall:
100 = 78.261 + 21.739

All overall balances are satisfied.

## 9. Engineering Interpretation
Recycling improves overall reactant utilization, while purging prevents inert accumulation in the process loop.

## 10. Limitations
This is an idealized educational process model. Equipment sizing, energy balances, reaction kinetics, pressure drop and industrial validation are outside the scope of this project.

## 11. Project Status
Completed educational calculation. Not an industrially validated process design.
