# Madad | Capstone Project

Project for the Modern Data Engineering (Madad) workshop, 3 days, one notebook.

## The problem

A team follows customer orders. The system sends records when an order is created, shipped or delivered. Some records come twice, some are missing data, and some arrive late.

The question is: at 09:00 UTC, what did we know about each order?

This helps the team that follows the orders, and the data team that needs to trace a wrong record back to its file.

The project does not train a model or build an app. The data is not real, the notebook creates it.

## How the data moves

```
JSON files -> Bronze -> Silver -> Gold
```

- **Bronze:** everything that arrived, not changed.
- **Silver:** only correct events, each one once. Bad records go to quarantine and repeated ones go to the replay audit.
- **Gold:** one row for each order at 09:00.

Tools: Google Colab, PySpark, Delta Lake.

## How to run it

1. Open [notebooks/Madad.ipynb](notebooks/Madad.ipynb) in Google Colab with a CPU runtime.
2. Run the two setup cells and wait for `Setup OK`.
3. Run Day 1, then Day 2, then Day 3.

If Colab restarts, run everything again from the start.

## Results

| Day | Result |
| --- | --- |
| 1 | 12 records in Bronze. ETL and ELT both gave O1, O2 and O3. |
| 2 | 12 = 9 good + 2 quarantined + 1 repeated. Gold has 5 rows. The wrong batch was stopped (`delivery_before_shipment: O1`) and Gold did not change. |
| 3 | 2 + 3 new records, then 0 when run again. 17 = 12 good + 3 quarantined + 2 repeated. Gold still has 5 rows. Batch and streaming gave the same result. |

The outputs are in the notebook under each day. The self-check report (65 / 65) is in the last cell. It is not the final grade.

- **A16** repeats E04, so it is kept in Bronze but not counted again in Silver.
- **E15** happened at 08:55 but arrived at 10:05, so it is in Silver but not in the 09:00 rows.

## Limits

- Small practice data, not a real system.
- The streaming reads files inside Colab, it is not live.
- The tables are deleted when Colab restarts.

## Credit

- Reference: [SDAIA Academy AE-306](https://sdaiaacademy.github.io/ae-306/)
- The starter notebook, code and data are from the [Madad workshop repository](https://github.com/almiyead-rgb/madad-ae306-data-engineering-labs) by Meaad Al-Marri.
