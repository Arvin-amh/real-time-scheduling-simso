# Real-Time Scheduling Experiments in SimSo

SimSo experiments compare Earliest Deadline First and Rate Monotonic scheduling and inspect anomalies in two separate task configurations.

## What it does

- Models task timing and execution with EDF and Rate Monotonic policies.
- Provides multiple XML scenarios for replaying and comparing different scheduling cases.
- Uses Gantt-style timelines and missed-deadline behavior to explain the differences observed between configurations.

## Repository contents

- `Part1_EDF.xml` — Earliest Deadline First configuration.
- `Part1_RM.xml` — Rate Monotonic configuration.
- `Part2_Case1.xml` — First anomaly experiment.
- `Part2_Case2.xml` — Second anomaly experiment.
- `proj1_00000000.pdf` — Timeline screenshots and interpretation.

## Run or reproduce

Open each XML file in SimSo and run one scenario at a time. Compare the scheduling timeline, missed deadlines, and execution events with the technical report.

## Notes

The XML files are the executable simulation inputs. The project uses the SimSo scheduling engine.
