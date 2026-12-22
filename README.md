# Madad | Capstone Project

My capstone project for the **Modern Data Engineering (Madad)** workshop, SDAIA Academy AE-306. I am a trainee, and this repository is where I record what I built and learned over the three days.

## The problem

An order fulfilment team receives event records for its orders: CREATED, SHIPPED and DELIVERED. The records are not always clean:

- the same event can arrive twice,
- a record can be missing its event ID or have a type that is not allowed,
- an event can happen before the decision time but arrive after it.

The team wants to know: **at 09:00 UTC, what did we actually know about each order?**

## Who benefits

- **Fulfilment team:** a snapshot of what was known about each order at follow-up time.
- **Data and quality team:** being able to trace any record back to the file it came from.
- **Analytics and modelling team:** order features they can trust later on.

## Scope

I build a small Mini-Lakehouse: raw files go to **Bronze**, then **Silver**, then **Gold**.
I do not train a model, build an interface or deploy anything to production. The data is synthetic and is created by the notebook itself.

## Architecture

```
initial.jsonl (batch, Day 1)    arrivals_01, arrivals_02 (stream, Day 3)
      |                               |
      +---------------+---------------+
                      v
Bronze (Delta)   what did we receive?       <- Day 1 / Day 3
                      |
                      v
Silver (Delta)   which events can we trust? <- Day 2 / Day 3
                      |                        (bad records -> quarantine, resends -> replay audit)
                      v
Gold (Delta)     what did we know at 09:00? <- Day 2 / Day 3
```

Tools: Google Colab (CPU), PySpark 4.0.1 and Delta Lake 4.0.0.

## How to run it from scratch

1. Open [`notebooks/Madad.ipynb`](notebooks/Madad.ipynb) in Google Colab and pick a **CPU** runtime.
2. Run the two **Setup** cells and wait for `Setup OK`.
3. Run each day's section in order: Day 1, then Day 2, then Day 3.
4. If the runtime restarts, run Setup and the earlier days again, because the tables are temporary.

No API key, GPU or Docker is needed. The first run needs internet to download Spark and Delta.

## My results

| Day | What I did | My result |
| --- | --- | --- |
| 1 · Land | Loaded `initial.jsonl` into Delta Bronze, keeping the original JSON text (`payload`) and the file name (`source_file`). Answered the same question with ETL and with ELT. | 12 arrivals in Bronze. Both ETL and ELT returned **O1, O2, O3**. |
| 2 · Validate | Applied the data rules, sent bad records to quarantine with a reason, kept the exact resend out of Silver, and published Gold at 09:00 UTC. Then I tested a broken batch where O1 is delivered before it is shipped. | 12 = 9 valid events + 2 quarantined (A11 missing_key, A12 unknown_event_type) + 1 replay (A10). 5 Gold rows. The broken batch stopped with `delivery_before_shipment: O1`, Gold did not change, and after the fix only 10 November was rebuilt while 11 November stayed the same. |
| 3 · Stream | Read two new files with Spark Structured Streaming, ran it again with the same checkpoint, updated Silver and Gold, and compared the result with a separate batch read. | 2 + 3 new arrivals, then **0** on the rerun. 17 arrivals = 12 unique events + 3 quarantined (A17 unknown_warehouse is the new one) + 2 replays (A10, A16). Still 5 Gold rows; only O5 changed, from 1 to 2 known events. Batch and streaming match, and so do bulk and single order. |

**Where to see the evidence** (all in [`notebooks/Madad.ipynb`](notebooks/Madad.ipynb)):

- Day 1: the outputs of the two code cells under "Ingest a batch into Bronze", and my note "ETL vs ELT: what I saw".
- Day 2: the outputs under "Validate, Silver and Gold". The last cell shows the expected failure and the recovery.
- Day 3: the first cell shows the 0 new rows on the rerun, and the second prints my quality report.
- Self-check: the last cell has the report, **65 / 65** automatic technical points. This is a self-check, not my final grade.

**The 09:00 rule:** an event counts in the snapshot only if both its event time and its arrival time are strictly before 09:00. In my run, O3's shipment E06 arrived at exactly 09:00, so it was left out and O3 shows only 1 known event.

**Why A16 is not a second event:** A16 came in a new file, so Bronze kept it. But it repeats E04 with the same business fields, so Silver kept one E04 and A16 went to the replay audit.

**Why E15 is not in the 09:00 snapshot:** the O2 delivery happened at 08:55 but arrived at 10:05. It is a valid event, so it is in Silver, but at 09:00 nobody knew about it yet.

## Limits

- This is a small training example with synthetic data, not a production system.
- The Day 1 comparison shows that ETL and ELT run in a different order. It does not measure speed.
- The stream reads local files that I add in the notebook. It is not a live service like Kafka.
- The tables and the checkpoint are temporary. They are lost when the Colab runtime resets, so everything has to be run again from Setup.

## Credit

- **Teaching reference:** [SDAIA Academy AE-306, Modern Data Engineering](https://sdaiaacademy.github.io/ae-306/).
- **Starter notebook and synthetic data:** the workshop repository [almiyead-rgb/madad-ae306-data-engineering-labs](https://github.com/almiyead-rgb/madad-ae306-data-engineering-labs), prepared by Meaad Al-Marri.

This project is my implementation of the Madad workshop, which is based on the AE-306 reference. The code cells come from the starter notebook, and the results come from my own run.
