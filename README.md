# Dairy Supply Chain Network Design

A team course project in Supply Chain Management at Sharif University of Technology. We used anyLogistix and Excel to compare warehouse locations, evaluate a production network serving Iran and Azerbaijan, and test inventory and transportation policies.

## Results

| Phase | Question | Result from the saved output |
| --- | --- | --- |
| 1. Warehouse location | How did two warehouse strategies serve demand across 30 Iranian cities? | Within 200 km, the distance-based strategy covered **100% of modeled demand**, compared with **90.3%** for the eight-warehouse strategy. |
| 2. Network optimization | What happened when milk production moved from Shiraz to Isfahan? | The model objective increased by **$336,402 (0.19%)**. The longest modeled shipping leg was **1,771.55 km** in both scenarios. |
| 3. Simulation and routing | How did the modeled yogurt network operate over 180 days, and what delivery routes did the routing experiment generate? | The simulation recorded a total cost of **1,396,363** in the dashboard's cost units. The separate routing run exported **831 shipment records**. |

## Files and verification

### 1. Warehouse location

- [Initial scenario](phase-1-warehouse-location/initial-scenario.xlsx), [eight-warehouse configuration](phase-1-warehouse-location/eight-warehouse-scenario.xlsx), and [distance-based configuration](phase-1-warehouse-location/distance-based-scenario.xlsx)
- [Excel analysis](phase-1-warehouse-location/warehouse-analysis.xlsx) with product flows and demand coverage. Open the second Persian-labeled question tab (`خواسته دوم`) for the coverage-by-distance table.

### 2. Network optimization

| Scenario | anyLogistix input | Saved result | Objective, USD |
| --- | --- | --- | ---: |
| Base case | [Input workbook](phase-2-network-optimization/baseline-input.xlsx) | [Output workbook](phase-2-network-optimization/baseline-results.xlsx) | 181,326,702.40 |
| Milk production consolidated in Isfahan | [Input workbook](phase-2-network-optimization/isfahan-consolidation-input.xlsx) | [Output workbook](phase-2-network-optimization/isfahan-consolidation-results.xlsx) | 181,663,104.22 |

The revised scenario closes the Shiraz plant and assigns domestic and export milk production to Isfahan. The objective is the sum of the signed values in `All 12` (Objective Members) in each output workbook. Subtract the two totals before rounding to recover the reported difference. The maximum shipping distance comes from the `Distance` column in `All 0` (Product Flows). See the [Excel scenario analysis](phase-2-network-optimization/network-analysis.xlsx) for the original team calculations.

### 3. Simulation and routing

- **Simulation** — [Scenario settings](phase-3-simulation-and-routing/simulation-input.xlsx), [simulation dashboard](phase-3-simulation-and-routing/simulation-results.xlsx), and [fleet-size sensitivity results](phase-3-simulation-and-routing/fleet-size-sensitivity.csv). The dashboard captures total cost, production-line utilization, peak inventory and transportation costs. The fleet-size output recorded the same total cost at every tested setting. That result applies to the settings in the saved run.
- **Transportation optimization** — [Scenario settings](phase-3-simulation-and-routing/routing-input.xlsx), [generated shipment paths](phase-3-simulation-and-routing/routing-paths.xlsx), and [path segments](phase-3-simulation-and-routing/routing-segments.xlsx) with distances and costs.

The `.xlsx` scenario files are anyLogistix exports. Use the matching experiment type to open or import each configuration. Excel or another spreadsheet viewer can inspect the saved inputs and results. The figures describe the saved course-model runs under their project assumptions.
