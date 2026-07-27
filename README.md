# Wind Hosting Capacity & N-1 Security Study

Quantifies how much wind generation a distribution feeder (CIGRE MV benchmark
network) can host before violating voltage/thermal limits, and whether
reactive power control or generation curtailment can resolve N-1 security
violations.

## Key findings
- Reactive power control improves voltage-limited hosting capacity by 467%,
  but reduces thermally-limited capacity by 10.5%.
- The network is not N-1 secure at full hosting capacity; a single-point
  curtailment scheme cannot resolve this because the binding constraint
  (a transformer) is electrically unconnected to the wind farm's own feeder.

## Tools
Python, pandapower, pandas, matplotlib

## Run it
pip install -r requirements.txt
jupyter notebook wind_hosting_capacity_n1_study.ipynb