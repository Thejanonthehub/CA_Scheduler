<p align="center">
  <img src="images/ca_scheduler_banner.png" alt="CA_Scheduler – automatic scheduling of Continuous Assessment dates" width="100%">
</p>

<h1 align="center">📅 CA_Scheduler</h1>

<p align="center">
  <b>Automatically schedules Continuous Assessment (CA) dates for lecturers, using a lecturer priority list and a limit on how many CAs can fall on the same day.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/input-CSV-2ea44f" alt="CSV input">
  <img src="https://img.shields.io/badge/output-CSV%20%2B%20JSON-orange" alt="CSV and JSON output">
  <img src="https://img.shields.io/badge/license-see%20LICENSE-lightgrey" alt="License">
</p>

<p align="center">
  <a href="#-the-problem">Problem</a> •
  <a href="#%EF%B8%8F-how-it-works">How it works</a> •
  <a href="#-input-format">Input</a> •
  <a href="#%EF%B8%8F-configuration">Configuration</a> •
  <a href="#-getting-started">Getting started</a> •
  <a href="#-project-structure">Structure</a> •
  <a href="#-roadmap">Roadmap</a>
</p>

---

## 🎯 The problem

Each course has several **Continuous Assessments (CAs)** during a semester.
When every lecturer picks dates independently, students can end up with too
many CAs on the same day.

**CA_Scheduler** collects the dates each lecturer requested (for example, from an
online form stored in a MySQL table and exported as CSV) and decides which
requests can be **booked** and which **clash**. It does this fairly and
predictably:

- 🥇 **Priority:** requests are handled in the lecturer order set by the administration.
- 🚦 **Daily limit:** no more than `due` CAs are booked on the same date.
- 📄 **Clear output:** every requested date is marked *✓ booked* or *Sorry, The date is already booked*.

---

## ⚙️ How it works

<p align="center">
  <img src="images/ca_booking_rule.png" alt="Booking rule example: three CAs request 6 March 2023, the first two in priority order are booked" width="100%">
</p>

1. **Read the settings** from `config.txt`: the daily limit `due`, the lecturer priority list `p_l` and the input file path `fl1`.
2. **Reorder the requests** so that rows follow the priority list, and save them as `new_data.csv`.
3. **Count the requests** for every unique date.
4. **Book the dates:**
   - if a date is requested by **`due` or fewer** CAs → all are booked ✅
   - if it is requested by **more than `due`** CAs → the first `due` in priority order are booked ✅ and the rest are refused ❌
5. **Save the results** to `confirmed_dates.csv` and `out.json`, and print the final table.

```mermaid
flowchart LR
    CFG["⚙️ config.txt<br/><sub>due · p_l · fl1</sub>"] --> INIT["init.py<br/><sub>read settings</sub>"] --> CONF["config.py<br/><sub>settings → variables</sub>"]
    IN["📥 test_data.csv<br/><sub>lecturer requests</sub>"] --> FE["fe_tr2.py<br/><sub>load & analyse</sub>"]
    CONF --> FE
    FE --> ORD["cr_dc.py<br/><sub>sort by priority</sub>"] --> ND["📄 new_data.csv"]
    ND --> FE
    FE --> DB["date_booking.py<br/><sub>apply booking rule</sub>"]
    DB --> OUT1["📄 confirmed_dates.csv"]
    DB --> OUT2["🧾 out.json"]
    DB --> OUT3["🖥️ printed table"]
```

### 📊 Sample output

<p align="center">
  <img src="images/ca_sample_output.png" alt="First two rows of confirmed_dates.csv, showing booked and clashing dates" width="100%">
</p>

---

## 📥 Input format

The input CSV (`fl1` in `config.txt`) has **one row per lecturer–course pair**:

| Column | Example | Meaning |
|:--|:--|:--|
| `ID` | `DE001ETEC23032` | lecturer code + course code (see below) |
| `1st` … `5th` | `2023-01-10` | requested CA dates (leave empty if fewer than 5) |
| `Flexible` | `"1,2,3"` | which CAs can be moved |
| `Hard` | `"4,5"` | which CAs are fixed |

**How an `ID` is built:**

<table align="center">
  <tr>
    <td align="center"><b>DE001</b><br><sub>lecturer code · 5 characters</sub></td>
    <td align="center">➕</td>
    <td align="center"><b>ETEC23032</b><br><sub>course code · 9 characters</sub></td>
  </tr>
</table>

The first five characters are matched against the priority list `p_l` to decide the processing order.

<details>
<summary><b>📄 Example input rows</b> (click to expand)</summary>

```csv
ID,1st,2nd,3rd,4th,5th,Flexible,Hard
DE001ETEC23032,2023-01-10,2023-03-06,2023-04-02,2023-05-01,2023-06-10,"1,2,3","4,5"
DE001ETEC21053,2023-01-11,2023-03-06,2023-04-13,2023-05-03,2023-06-20,"4,5","1,2,3"
```
</details>

---

## 🛠️ Configuration

All settings are in `main/config.txt` (a two-column `variable_name,value` file):

| Variable | Default | Meaning | Used by the scheduler |
|:--|:--|:--|:-:|
| `due` | `2` | maximum number of CAs booked on the same date | ✅ |
| `p_l` | `VL001,DE001,TR002,…` | lecturer priority list, highest first | ✅ |
| `fl1` | path to `test_data.csv` | input CSV file | ✅ |
| `no_CA_t` | `5` | number of CAs (theory) | 🔜 |
| `no_CA_l` | `3` | number of CAs (lab) | 🔜 |
| `no_CA_p` | `1` | number of CAs (practical) | 🔜 |
| `max_CA` | `5` | maximum CAs per course | 🔜 |
| `sem_month` | `6` | semester length (months) | 🔜 |
| `start_date` · `start_month` · `start_year` | `1` · `12` · `2022` | semester start date | 🔜 |

<sub>✅ = used by the current booking logic · 🔜 = read from the file, reserved for future features</sub>

---

## 🚀 Getting started

**1. Download the project**

```bash
git clone https://github.com/<your-username>/CA_Scheduler.git
cd CA_Scheduler
```

**2. Install the required libraries**

```bash
pip install pandas numpy
```

**3. Point the program to your files**

In `main/config.txt`, set `fl1` to the full path of your input CSV, for example:

```text
fl1,"/path/to/CA_Scheduler/main/csv_files/test_data.csv"
```

> ⚠️ `main/csv_gn.py` also contains the full path to `test_data.csv`. Update it to the same location.

**4. Run it** (from inside the `main` folder, so it can find `config.txt`):

```bash
cd main
python main.py
```

When asked, type **`1`** and press Enter. The program prints the input table, then the scheduled result.

### 📤 Output files

| File | Contents |
|:--|:--|
| `new_data.csv` | input rows reordered by lecturer priority |
| `confirmed_dates.csv` | each requested date marked *✓ booked* or *already booked* |
| `out.json` | the same results as a JSON object, ready for a web front-end |

---

## 🧩 Project structure

```mermaid
flowchart TD
    M["▶️ main.py<br/><sub>entry point</sub>"]
    FE["📥 fe_tr2.py<br/><sub>loads input, unique dates<br/>& request counts</sub>"]
    DB["📅 date_booking.py<br/><sub>booking rule</sub>"]
    CF["⚙️ config.py + init.py<br/><sub>read config.txt</sub>"]
    CD["🔀 cr_dc.py<br/><sub>sort by priority</sub>"]
    TR["🧰 test_r.py<br/><sub>helper functions</sub>"]
    CG["📄 csv_gn.py<br/><sub>write CSV</sub>"]
    CJ["🧾 cr_json.py<br/><sub>write JSON</sub>"]
    M --> FE & DB
    FE --> CF & CD
    DB --> FE & TR & CG & CJ
```

```
CA_Scheduler/
├── main/
│   ├── main.py               # ▶️ entry point – run this file
│   ├── config.txt            # ⚙️ administrator settings
│   ├── init.py               # reads config.txt
│   ├── config.py             # turns the settings into Python variables
│   ├── fe_tr2.py             # 📥 loads the input CSV, finds unique dates & counts requests
│   ├── cr_dc.py              # 🔀 reorders rows by lecturer priority → new_data.csv
│   ├── date_booking.py       # 📅 applies the booking rule
│   ├── test_r.py             # 🧰 helpers (text → list, padding empty cells)
│   ├── csv_gn.py             # 📄 writes confirmed_dates.csv
│   ├── cr_json.py            # 🧾 writes out.json
│   ├── new_data.csv          # generated: reordered input
│   ├── confirmed_dates.csv   # generated: scheduling result
│   ├── out.json              # generated: scheduling result (JSON)
│   └── csv_files/
│       ├── test_data.csv     # sample lecturer requests
│       ├── cc_cn.csv         # course codes & names (1st year, 1st semester, 2018/19)
│       ├── DAC_lec.csv       # Department of Applied Computing lecturer codes
│       └── README.md
├── images/                   # 🖼️ README graphics
├── LICENSE
└── README.md
```

<sub>📝 The files in <code>csv_files/</code> are for testing only.</sub>

---

## 🗺️ Roadmap

- [x] Priority-based booking with a daily CA limit
- [x] CSV and JSON output
- [ ] Use the **Flexible / Hard** columns to suggest new dates for movable CAs that clash
- [ ] Use the semester settings (`start_date`, `sem_month`, `no_CA_*`) to check that dates fall inside the semester
- [ ] Use relative file paths so the project runs on any computer without editing paths
- [ ] Connect directly to the MySQL form data and add a web front-end

---

## 📜 License

This project is released under the terms in the [LICENSE](LICENSE) file.

<p align="center">
  <br>
  Made with ❤️ and Python &nbsp;·&nbsp; ⭐ Star this repo if you found it useful!
</p>
