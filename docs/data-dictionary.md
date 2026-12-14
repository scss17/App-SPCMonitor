# Data dictionary

> Units marked *(assumed)* are inferred from typical value ranges and should be confirmed or changed before they're used in the UI.

## 1. Process parameters (per shot)

| Column | Abbr | Description | Unit | Distribution in simulator | Phase of cycle |
|---|---|---|---|---|---|
| `fill_time` | FT | Time to inject the melt into the cavities | s | lognormal | Fill |
| `recovery_time` | RT | Time for the screw to plasticize the next shot | s | lognormal | Recovery |
| `injection_pressure` | IP | Peak pressure during injection | psi *(assumed)* | lognormal | Fill |
| `holding_pressure` | HP | Pressure held after fill to pack the part | psi *(assumed)* | uniform | Pack/Hold |
| `cushion` | C | Melt left in front of the screw after hold | in *(assumed)* | lognormal | Pack/Hold |
| `nozzle_temp` | NT | Temperature of the machine nozzle | °F *(assumed)* | normal | Recovery |
| `block_temp` | BT | Temperature of the mold block (cooling water) | °C *(assumed)* | normal | Cooling |

## 2. Quality outcomes (per daily lens lot)

| Column | Abbr | Description | Type |
|---|---|---|---|
| `lenses_total` | Gross | Lenses cast in the lot | integer |
| `defects_bi` | BI | Lenses with **blister** | integer (0 to `lenses_total`) |
| `defects_bu` | BU | Lenses with **bubble** | integer |
| `defects_lt` | LT | Lenses with **loose top** | integer |
| `pct_bi`, `pct_bu`, `pct_lt` | %BI, %BU, %LT | `defects_x / lenses_total` | float 0–1 (derived) |

## 3. Identifiers and codes

| Field | Format | Example | Meaning |
|---|---|---|---|
| `date_code` | letter + day of year (3 digits) | `U228`, `V070` | Production day. Letter = year (`U` = 2018, `V` = 2019, …), number = day of year (228 = Aug 16) |
| `machine_id` | text | `IMM-A` | Injection-molding machine |
| `setup_id` | int | `1`, `2`, `3` | Machine configuration, which defines the spec limits |
| `gasket_model` | text | `M1`, `F3` | Gasket model produced |

## 4. Database tables (Phase 1–2)

### `machines`
| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `code` | text unique | e.g. `IMM-A` |
| `name` | text | Display name |

### `setups`
One row per setup and parameter, holding the spec limits.
| Column | Type | Notes |
|---|---|---|
| `id` | serial PK | |
| `setup_id` | int | 1–3 |
| `parameter` | enum | `fill_time`, `recovery_time`, … |
| `lsl`, `target`, `usl` | numeric | Specification limits (engineering) |

### `shots`
One row per machine cycle, written by the simulator (the "sensor").
| Column | Type | Notes |
|---|---|---|
| `id` | bigserial PK | |
| `machine_id` | FK → machines | |
| `setup_id` | int | |
| `ts` | timestamptz | Shot timestamp |
| `date_code` | text | Derived from `ts` |
| `fill_time` … `block_temp` | numeric | The 7 parameters |
| `fault` | text null | Injected fault label (`spike`, `shift`, `trend`, `variance`). Used only for evaluation; the SPC logic never reads it |

### `subgroups` (view)
| Column | Type | Notes |
|---|---|---|
| `machine_id`, `setup_id`, `parameter` | | |
| `subgroup_no` | int | Sequential, n = 10 shots |
| `x_bar` | numeric | Subgroup mean |
| `s` | numeric | Subgroup standard deviation |
| `start_ts`, `end_ts` | timestamptz | |

### `control_limits`
Phase I baseline, frozen once computed.
| Column | Type | Notes |
|---|---|---|
| `machine_id`, `setup_id`, `parameter` | | |
| `center_x`, `ucl_x`, `lcl_x` | numeric | X̄ chart |
| `center_s`, `ucl_s`, `lcl_s` | numeric | S chart |
| `n`, `computed_at` | | |

### `spc_events`
| Column | Type | Notes |
|---|---|---|
| `id` | bigserial PK | |
| `machine_id`, `setup_id`, `parameter`, `subgroup_no` | | |
| `chart` | enum | `xbar` or `s` |
| `rule` | int | Nelson rule 1–8 |
| `detected_at` | timestamptz | |
| `acknowledged` | bool | For the events panel |

### `lots` (Phase 3)
| Column | Type | Notes |
|---|---|---|
| `date_code` | text PK | |
| `lenses_total`, `defects_bi`, `defects_bu`, `defects_lt` | int | |
| `gasket_date_code` | text | Date code of the gaskets used (about 3 days earlier) |

## 5. Glossary

| Term | Definition |
|---|---|
| Shot | One injection cycle, which produces 4 gaskets |
| Subgroup | Consecutive shots grouped for the charts (n = 10) |
| LSL / USL | Lower / upper specification limit, set by engineering |
| LCL / UCL | Lower / upper control limit, calculated from the data (±3σ) |
| Pp / Ppk | Long-term process performance against the spec limits |
| Nelson rules | 8 tests that detect non-random patterns on a control chart |
