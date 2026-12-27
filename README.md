# Truck Breakdown Calls Study 2026

**What breaks down on commercial trucks, where, and when: counts from 1,930 service requests to a 24/7 commercial truck breakdown dispatch line in the US and Canada, 2026-11-01 to 2026-12-26.**
By [Truck Repair Directory](https://truckrepairdirectory.com/). Count tables only: no call records, no transcripts, no personal data.

- **Find truck repair, towing and tire service:** [Truck Repair Directory](https://truckrepairdirectory.com/) · [FindTrucksService](https://findtrucksservice.com/) · [MTS Truck Service (24/7 dispatch)](https://mtstruckservice.com/)
- **Related open data:** [Commercial Truck Breakdown Guide on Hugging Face](https://huggingface.co/datasets/TruckRepairDirectory/commercial-truck-breakdown-guide) · [same guide on Kaggle](https://www.kaggle.com/datasets/truckrepairdirectory/commercial-truck-breakdown-guide) · [free Breakdown Guide Space](https://huggingface.co/spaces/TruckRepairDirectory/breakdown-guide)
- **Use in Claude / ChatGPT:** add the MCP server URL `https://truckrepairdirectory.com/mcp` as a custom connector ([developer page](https://truckrepairdirectory.com/developers/))

## Key findings

- **Problem:** Engine and mechanical 33.2% (590 of 1,777); Tires 24.1% (428 of 1,777); Air system and brakes 11.5% (205 of 1,777); Electrical and batteries 8.9% (159 of 1,777); Reefer unit 7.8% (138 of 1,777) of requests with a known category.
- **Will not start:** 9.8% (190 of 1,930) of all requests were for a vehicle that would not start or crank.
- **Vehicle:** Semi truck / tractor 53.1% (799 of 1,504); Trailer only (no tractor in the job) 18.0% (271 of 1,504); Straight or box truck 12.8% (192 of 1,504) of requests where the vehicle type was stated.
- **Right away:** 87.2% (944 of 1,083) of requests where it was clear needed help right away (vehicle down now); the rest wanted planned service.
- **Trailer:** the problem was on a trailer in 33.1% (392 of 1,183) of requests where it was clear.
- **Repair or tow:** callers asked for a repair at the vehicle in 82.5% (1,268 of 1,537) and for a tow in 4.6% (71 of 1,537) of requests where it was clear.
- **Where:** Highway or roadside 53.9% (568 of 1,054); Yard, shop or business site 24.4% (257 of 1,054); Truck stop or rest area 21.7% (229 of 1,054) of requests where the location type was stated.
- **Who calls:** Driver 60.4% (941 of 1,557); Fleet dispatcher or fleet office 24.3% (379 of 1,557); Owner-operator 15.2% (237 of 1,557) of requests where the caller type was clear.
- **When:** busiest hours (US Eastern time) were 10:00-10:59 (151 requests), 11:00-11:59 (150 requests), 12:00-12:59 (147 requests). 21.5% (414 of 1,930) came at night (20:00-05:59 ET) and 21.9% (422 of 1,930) on a weekend.
- **Where in North America:** most requests with a stated state or province came from California 91, Texas 85, New York 49, Indiana 45, Florida 42 (of 1,164).

Every share in this card and in the tables shows its base (the number it is a share of). Requests where a value was not clear are counted in their own row and left out of the base.

## Contents

All files are CSV. Columns: the group (or two groups for cross tables), `service_requests`, `share_pct` and `share_base` (`key_findings` uses `count`).

| File | Rows | What it is |
|---|---:|---|
| `key_findings.csv` | 12 | Headline numbers of the study, one per row, with share and base |
| `by_problem_category.csv` | 12 | Requests by problem category (tires, engine, air/brakes, electrical, reefer, trailer, towing, DOT inspection...) |
| `by_problem_flag.csv` | 2 | Requests where the vehicle would not start, or the engine was derated (flags, not exclusive) |
| `by_vehicle_type.csv` | 9 | Requests by vehicle type (semi truck, trailer only, straight/box truck, pickup, bus, RV...) |
| `by_caller_type.csv` | 4 | Requests by who called (driver, fleet dispatcher, owner-operator) |
| `by_urgency.csv` | 3 | Vehicle down now and needing help right away vs planned service |
| `by_trailer_involvement.csv` | 3 | Problem on a trailer vs on the truck itself |
| `by_service_requested.csv` | 5 | Repair at the vehicle vs tow, as asked by the caller |
| `by_vehicle_location.csv` | 4 | Where the vehicle was: highway/roadside, truck stop/rest area, yard/shop/business |
| `by_state_province.csv` | 59 | Requests by US state / Canadian province of the vehicle |
| `by_hour_et.csv` | 24 | Requests by hour of day (US Eastern time) |
| `by_weekday_et.csv` | 7 | Requests by day of week (US Eastern time) |
| `by_time_block_et.csv` | 4 | Day vs night and weekday vs weekend (US Eastern time) |
| `by_month.csv` | 2 | Requests by month |
| `problem_by_service_requested.csv` | 60 | Problem category x repair-at-vehicle vs tow |
| `problem_by_urgency.csv` | 36 | Problem category x needing help right away vs planned |
| `vehicle_by_problem.csv` | 108 | Vehicle type x problem category |

```python
from datasets import load_dataset
problems = load_dataset("TruckRepairDirectory/truck-breakdown-calls-study", "by_problem_category", split="train")
```

## How it was made

1. **Source:** the 26,083 recorded calls and web chats of a 24/7 commercial truck breakdown dispatch line (mobile repair, tire service and towing for trucks and trailers in the US and Canada), 2026-11-01 to 2026-12-26 (US Eastern time).
2. **Automatic labeling:** calls were transcribed automatically. Phone numbers, emails, card numbers and street addresses were masked, then large language models (Anthropic Claude) labeled each call with fixed lists: purpose, caller type, problem category, state or province, and in a second pass vehicle type, urgency, trailer, repair vs tow and location type. For 27 of the 2,210 counted calls only an automatic call summary was available instead of a full transcript.
3. **Selection:** only inbound calls and chats where a driver, dispatcher, owner-operator or other caller asked for service for a vehicle: 2,210 calls. Calls to or from repair shops, billing calls, follow-ups on existing jobs, wrong numbers and sales calls are not counted.
4. **Merging:** repeat calls from the same caller within 72 hours count as one service request: 1,930 requests. Time of day, weekday and month are those of the request's first call.
5. **Counting:** only counts were exported. Any count under 10 is shown as `<10` (and where only one cell in a table would be hidden, a second one is hidden too, so it cannot be worked out from the base).

Nothing that identifies a caller, a company or a vehicle left the source system: no phone numbers, names, company names, addresses, plates, VINs, exact times or call quotes. The published files passed an automated scan for phone numbers, emails, VINs, plates, money amounts, street addresses and our customer and shop name lists (0 hits).

## Limits

- One dispatch line, about eight weeks (983 requests in November 2026, 947 in December 1-26, 2026). Not a measure of all truck breakdowns: counts follow who called this line, which can depend on advertising, season and weather.
- Labels are automatic judgments from transcripts that can have errors. Hand checks of small samples found them mostly right but not perfect: read the shares as approximate.
- Many calls do not say the vehicle type, the state or whether it was urgent; those are counted as "not stated" / "not clear" and kept out of the share bases.
- "Repair vs tow" is what the caller asked for, not what was done on the job.
- No pricing, arrival-time or job-result data is in this study.

## Licence and citation

CC BY 4.0. Please credit **Truck Repair Directory (truckrepairdirectory.com)** and link to this page.

```bibtex
@misc{truckrepairdirectory_calls_study_2026,
  title        = {Truck Breakdown Calls Study 2026},
  author       = {Truck Repair Directory},
  year         = {2026},
  howpublished = {\url{https://huggingface.co/datasets/TruckRepairDirectory/truck-breakdown-calls-study}},
  note         = {truckrepairdirectory.com}
}
```

Also on Kaggle: [truckrepairdirectory/truck-breakdown-calls-study](https://www.kaggle.com/datasets/truckrepairdirectory/truck-breakdown-calls-study).

*Operated by MTS Mobile Truck Repair Service LLC.*
