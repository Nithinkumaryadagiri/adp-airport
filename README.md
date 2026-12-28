# Airport Passenger Flow Forecasting and Capacity Simulation

Synthetic learning project for Groupe ADP Data Scientist Intern. No real employer data.

## Architecture

```mermaid
flowchart LR
 A[Synthetic data] --> B[Validation and cleaning]
 B --> C[Modelling and scoring]
 C --> D[Evaluation and monitoring]
 D --> E[Review dashboard and alerts]
```

## What it does

- Modelled synthetic passenger arrivals by terminal, hour and flight bank, forecasting queues and staffing pressure with uncertainty intervals for planners.
- Simulated check in and security capacity scenarios, comparing waiting time, throughput and cost trade offs under disruption assumptions.
- Validated forecasts on held out days and reported error by peak period, so operational teams know when predictions need caution.

## Run

`python3 main.py` and `python3 -m pytest -q`

## Metrics and monitoring

Data completeness, score distribution, alert rate, segment error, drift and human review outcomes are tracked. Limitations and failure modes are documented before any operational use.
