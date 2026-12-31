# Truck Breakdowns by Interstate, 2017 to 2026

**Where commercial trucks break down and what fails: counts from 3,506 real roadside jobs in the US and Canada, matched to the interstate.**
By [Truck Repair Directory](https://truckrepairdirectory.com/). Full report with charts: https://truckrepairdirectory.com/reports/truck-breakdowns-by-interstate/

## Key findings

- **Busiest interstates in these records:** I-80 (237 jobs), I-95 (205), I-10 (188), I-40 (188), I-90 (136).
- **Tires** are the most common problem on 14 of the 16 busiest interstates. I-81 is led by engine, cooling and fuel problems, and I-15 by reefers.
- **Season:** tire problems peak in August (36% of jobs), reefer problems in June and July (18%), no-start and electrical in December (14%).

## Files

| File | What it is |
|---|---|
| `jobs_by_interstate.csv` | Interstates with 20 or more jobs: job count, top states, and jobs that mention each of 7 problems |
| `jobs_by_state.csv` | States and provinces with 10 or more jobs |
| `jobs_by_month.csv` | Calendar month, all years together, with the same 7 problems |

Problem columns: `tire`, `engine_cooling_fuel`, `reefer`, `tow_or_winch`, `no_start_electrical`, `air_brakes`, `axle_wheel`. One job can mention more than one problem, and some mention none. Problem counts under 5 are shown as `<5`.

## How it was made

1. Source: job notes from the dispatch team behind Truck Repair Directory, 2017 to 2026, read and matched by software.
2. Jobs in the same town in the same month are counted once, so the real number is higher.
3. 2,903 of the 3,506 jobs were within 25 miles of an interstate. In most records the interstate is not written down; for those we used the one closest to the town.
4. Problems come from words in the notes.

## Limits

These are the jobs one dispatch team was called for, not every breakdown on the road. A higher count can mean more trucks or more customers, not a more dangerous road. The number of saved records differs a lot by year, so do not use this data for year-to-year trends.

## Privacy

Counts only. No names, phone numbers, companies, addresses or job records.

## Use it live

- Find truck repair, towing and tire service: https://truckrepairdirectory.com/
- Free location lookup, no key: `https://truckrepairdirectory.com/api/v1/place?q=I-70 mile marker 172 PA`
- MCP server for Claude, ChatGPT and other AI assistants: `https://truckrepairdirectory.com/mcp`
- [Exit and mile marker lookup test](https://github.com/truckdirectory/truck-repair-api-examples/tree/main/benchmarks/exit-mile-marker)

## License

CC BY 4.0. Credit "Truck Repair Directory" with a link to https://truckrepairdirectory.com/reports/truck-breakdowns-by-interstate/
