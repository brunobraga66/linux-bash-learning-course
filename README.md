<div align="center">

<img src="./assets/readme-header.svg" alt="Linux &amp; Bash Learning Course — Developer Learning Series, Volume 10; 100 exercises, 13 modules, 10 full projects, 103 PDF pages" width="1080">

[**Practice workbook (PDF)**](./Linux_Bash_Practice_Workbook.pdf) &nbsp;·&nbsp; [Course roadmap](#02--course-roadmap) &nbsp;·&nbsp; [Getting started](#03--getting-started) &nbsp;·&nbsp; [Exercise index](#06--exercise-index) &nbsp;·&nbsp; [Resources](./resources/)

</div>

---

## 01 / Overview

Build confidence with Linux commands, shell scripting, text processing, robust automation and disposable local operations labs.

This repository is part of my personal learning portfolio. The aim is to build, test and refine independent solutions, using fictional engineering examples rather than production systems.

| Study format | Environment | Workbook |
| :--- | :--- | :--- |
| Self-paced · English | Bash / Linux | [103-page PDF](./Linux_Bash_Practice_Workbook.pdf) |

### Practice workbook

The offline edition contains all 100 exercises, a clickable module index, hints and expected results where provided, space for notes and test evidence, and a resource guide.

**[Open the workbook](./Linux_Bash_Practice_Workbook.pdf)** · [Download PDF](https://github.com/brunobraga66/linux-bash-learning-course/raw/main/Linux_Bash_Practice_Workbook.pdf) · [Download course ZIP](https://github.com/brunobraga66/linux-bash-learning-course/archive/refs/heads/main.zip)

## 02 / Course roadmap

| No. | Module | Exercises | Stage |
| :---: | :--- | :---: | :--- |
| 01 | [Terminal Fundamentals](./exercises/01_Terminal_Fundamentals/) | 01–06 | Foundation |
| 02 | [Files and Permissions](./exercises/02_Files_and_Permissions/) | 07–11 | Foundation |
| 03 | [Text Processing](./exercises/03_Text_Processing/) | 12–16 | Foundation |
| 04 | [Shell Fundamentals](./exercises/04_Shell_Fundamentals/) | 17–21 | Core practice |
| 05 | [Conditions and Loops](./exercises/05_Conditions_and_Loops/) | 22–26 | Core practice |
| 06 | [Functions and Robustness](./exercises/06_Functions_and_Robustness/) | 27–31 | Core practice |
| 07 | [Processes and System](./exercises/07_Processes_and_System/) | 32–36 | Core practice |
| 08 | [Automation](./exercises/08_Automation/) | 37–40 | Core practice |
| 09 | [Projects](./exercises/09_Projects/) | 41–44 | Core practice |
| 10 | [Advanced Shell](./exercises/10_Advanced_Shell/) | 45–60 | Advanced practice |
| 11 | [Reliability and Operations](./exercises/11_Reliability_and_Operations/) | 61–75 | Advanced practice |
| 12 | [Data and Automation](./exercises/12_Data_and_Automation/) | 76–90 | Advanced practice |
| 13 | [Full Projects](./exercises/13_Full_Projects/) | 91–100 | Capstone |

## 03 / Getting started

```bash
git clone https://github.com/brunobraga66/linux-bash-learning-course.git
cd linux-bash-learning-course
```

Use a Linux terminal with Bash and core utilities. Create a disposable directory using `mktemp -d` before experimenting. Write scripts in `solutions/` and run with `bash path/to/exercise.sh`.

## 04 / Study workflow

| Step | Practice |
| :---: | :--- |
| 01 | Read the task in `exercises/` and identify the expected result. |
| 02 | Write an independent implementation in the matching `solutions/` file. |
| 03 | Use `resources/` where the exercise specifies an input. |
| 04 | Test normal, boundary and invalid cases; record the results. |
| 05 | Refactor for clarity and commit the improvement. |

```text
linux-bash-learning-course/
├── assets/       # README visual identity
├── exercises/    # Original task statements and hints
├── solutions/    # Independent implementations and working copies
├── resources/    # Fictional datasets and practice assets
├── Linux_Bash_Practice_Workbook.pdf
└── README.md
```

[Browse solutions](./solutions/) · [Resource guide](./resources/README.md)

## 05 / Full projects

Exercises 91–100 combine multiple skills into larger practical deliverables with acceptance criteria. Selected projects:

| No. | Project |
| :---: | :--- |
| 91 | [Production reporting CLI](./exercises/13_Full_Projects/ex91.sh) |
| 94 | [Data validator](./exercises/13_Full_Projects/ex94.sh) |
| 100 | [Automation suite](./exercises/13_Full_Projects/ex100.sh) |

[Browse all ten full projects](./exercises/13_Full_Projects/)

## 06 / Exercise index

Expand a module to browse every exercise. The original task files remain the reference.

<details>
<summary><strong>01 / Terminal Fundamentals</strong> · 6 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 01 | [Working directory](./exercises/01_Terminal_Fundamentals/ex01.sh) |
| 02 | [List files](./exercises/01_Terminal_Fundamentals/ex02.sh) |
| 03 | [Directories](./exercises/01_Terminal_Fundamentals/ex03.sh) |
| 04 | [Create files](./exercises/01_Terminal_Fundamentals/ex04.sh) |
| 05 | [Read file](./exercises/01_Terminal_Fundamentals/ex05.sh) |
| 06 | [Copy move](./exercises/01_Terminal_Fundamentals/ex06.sh) |

</details>

<details>
<summary><strong>02 / Files and Permissions</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 07 | [Find](./exercises/02_Files_and_Permissions/ex07.sh) |
| 08 | [Permissions](./exercises/02_Files_and_Permissions/ex08.sh) |
| 09 | [File info](./exercises/02_Files_and_Permissions/ex09.sh) |
| 10 | [Symlink](./exercises/02_Files_and_Permissions/ex10.sh) |
| 11 | [Cleanup](./exercises/02_Files_and_Permissions/ex11.sh) |

</details>

<details>
<summary><strong>03 / Text Processing</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 12 | [Grep](./exercises/03_Text_Processing/ex12.sh) |
| 13 | [Sort](./exercises/03_Text_Processing/ex13.sh) |
| 14 | [Unique](./exercises/03_Text_Processing/ex14.sh) |
| 15 | [Cut](./exercises/03_Text_Processing/ex15.sh) |
| 16 | [Awk](./exercises/03_Text_Processing/ex16.sh) |

</details>

<details>
<summary><strong>04 / Shell Fundamentals</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 17 | [Variables](./exercises/04_Shell_Fundamentals/ex17.sh) |
| 18 | [Arguments](./exercises/04_Shell_Fundamentals/ex18.sh) |
| 19 | [Input](./exercises/04_Shell_Fundamentals/ex19.sh) |
| 20 | [Arithmetic](./exercises/04_Shell_Fundamentals/ex20.sh) |
| 21 | [Exit status](./exercises/04_Shell_Fundamentals/ex21.sh) |

</details>

<details>
<summary><strong>05 / Conditions and Loops</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 22 | [Condition](./exercises/05_Conditions_and_Loops/ex22.sh) |
| 23 | [Menu](./exercises/05_Conditions_and_Loops/ex23.sh) |
| 24 | [For](./exercises/05_Conditions_and_Loops/ex24.sh) |
| 25 | [While](./exercises/05_Conditions_and_Loops/ex25.sh) |
| 26 | [Accumulator](./exercises/05_Conditions_and_Loops/ex26.sh) |

</details>

<details>
<summary><strong>06 / Functions and Robustness</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 27 | [Function](./exercises/06_Functions_and_Robustness/ex27.sh) |
| 28 | [Validation](./exercises/06_Functions_and_Robustness/ex28.sh) |
| 29 | [Temp files](./exercises/06_Functions_and_Robustness/ex29.sh) |
| 30 | [Pipeline errors](./exercises/06_Functions_and_Robustness/ex30.sh) |
| 31 | [Logging](./exercises/06_Functions_and_Robustness/ex31.sh) |

</details>

<details>
<summary><strong>07 / Processes and System</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 32 | [Processes](./exercises/07_Processes_and_System/ex32.sh) |
| 33 | [Background](./exercises/07_Processes_and_System/ex33.sh) |
| 34 | [Signal](./exercises/07_Processes_and_System/ex34.sh) |
| 35 | [Disk usage](./exercises/07_Processes_and_System/ex35.sh) |
| 36 | [Environment](./exercises/07_Processes_and_System/ex36.sh) |

</details>

<details>
<summary><strong>08 / Automation</strong> · 4 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 37 | [Archive](./exercises/08_Automation/ex37.sh) |
| 38 | [Checksum](./exercises/08_Automation/ex38.sh) |
| 39 | [Backup](./exercises/08_Automation/ex39.sh) |
| 40 | [Schedule](./exercises/08_Automation/ex40.sh) |

</details>

<details>
<summary><strong>09 / Projects</strong> · 4 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 41 | [Log report](./exercises/09_Projects/ex41.sh) |
| 42 | [Production report](./exercises/09_Projects/ex42.sh) |
| 43 | [Health report](./exercises/09_Projects/ex43.sh) |
| 44 | [Toolkit](./exercises/09_Projects/ex44.sh) |

</details>

<details>
<summary><strong>10 / Advanced Shell</strong> · 16 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 45 | [Quoting](./exercises/10_Advanced_Shell/ex45.sh) |
| 46 | [Arrays](./exercises/10_Advanced_Shell/ex46.sh) |
| 47 | [Associative arrays](./exercises/10_Advanced_Shell/ex47.sh) |
| 48 | [Parameter expansion](./exercises/10_Advanced_Shell/ex48.sh) |
| 49 | [Command substitution](./exercises/10_Advanced_Shell/ex49.sh) |
| 50 | [Here document](./exercises/10_Advanced_Shell/ex50.sh) |
| 51 | [Redirection](./exercises/10_Advanced_Shell/ex51.sh) |
| 52 | [Pipeline](./exercises/10_Advanced_Shell/ex52.sh) |
| 53 | [Process substitution](./exercises/10_Advanced_Shell/ex53.sh) |
| 54 | [Find safely](./exercises/10_Advanced_Shell/ex54.sh) |
| 55 | [xargs](./exercises/10_Advanced_Shell/ex55.sh) |
| 56 | [Regular expressions](./exercises/10_Advanced_Shell/ex56.sh) |
| 57 | [Options](./exercises/10_Advanced_Shell/ex57.sh) |
| 58 | [Return codes](./exercises/10_Advanced_Shell/ex58.sh) |
| 59 | [Subshell](./exercises/10_Advanced_Shell/ex59.sh) |
| 60 | [Portable script](./exercises/10_Advanced_Shell/ex60.sh) |

</details>

<details>
<summary><strong>11 / Reliability and Operations</strong> · 15 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 61 | [Strict mode](./exercises/11_Reliability_and_Operations/ex61.sh) |
| 62 | [Traps](./exercises/11_Reliability_and_Operations/ex62.sh) |
| 63 | [Signals](./exercises/11_Reliability_and_Operations/ex63.sh) |
| 64 | [Lock file](./exercises/11_Reliability_and_Operations/ex64.sh) |
| 65 | [Atomic output](./exercises/11_Reliability_and_Operations/ex65.sh) |
| 66 | [Logging](./exercises/11_Reliability_and_Operations/ex66.sh) |
| 67 | [Retries](./exercises/11_Reliability_and_Operations/ex67.sh) |
| 68 | [Timeout](./exercises/11_Reliability_and_Operations/ex68.sh) |
| 69 | [Dry run](./exercises/11_Reliability_and_Operations/ex69.sh) |
| 70 | [Checksum](./exercises/11_Reliability_and_Operations/ex70.sh) |
| 71 | [Disk report](./exercises/11_Reliability_and_Operations/ex71.sh) |
| 72 | [Permissions audit](./exercises/11_Reliability_and_Operations/ex72.sh) |
| 73 | [Test harness](./exercises/11_Reliability_and_Operations/ex73.sh) |
| 74 | [Regression test](./exercises/11_Reliability_and_Operations/ex74.sh) |
| 75 | [Shellcheck](./exercises/11_Reliability_and_Operations/ex75.sh) |

</details>

<details>
<summary><strong>12 / Data and Automation</strong> · 15 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 76 | [CSV total](./exercises/12_Data_and_Automation/ex76.sh) |
| 77 | [Group totals](./exercises/12_Data_and_Automation/ex77.sh) |
| 78 | [Daily totals](./exercises/12_Data_and_Automation/ex78.sh) |
| 79 | [Quality](./exercises/12_Data_and_Automation/ex79.sh) |
| 80 | [Invalid data](./exercises/12_Data_and_Automation/ex80.sh) |
| 81 | [Log severity](./exercises/12_Data_and_Automation/ex81.sh) |
| 82 | [Log filter](./exercises/12_Data_and_Automation/ex82.sh) |
| 83 | [Config](./exercises/12_Data_and_Automation/ex83.sh) |
| 84 | [Inventory](./exercises/12_Data_and_Automation/ex84.sh) |
| 85 | [Path listing](./exercises/12_Data_and_Automation/ex85.sh) |
| 86 | [Join](./exercises/12_Data_and_Automation/ex86.sh) |
| 87 | [Export](./exercises/12_Data_and_Automation/ex87.sh) |
| 88 | [Backup fixture](./exercises/12_Data_and_Automation/ex88.sh) |
| 89 | [Report pipeline](./exercises/12_Data_and_Automation/ex89.sh) |
| 90 | [Schedule design](./exercises/12_Data_and_Automation/ex90.sh) |

</details>

<details>
<summary><strong>13 / Full Projects</strong> · 10 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 91 | [Production reporting CLI](./exercises/13_Full_Projects/ex91.sh) |
| 92 | [Log analysis toolkit](./exercises/13_Full_Projects/ex92.sh) |
| 93 | [Backup utility](./exercises/13_Full_Projects/ex93.sh) |
| 94 | [Data validator](./exercises/13_Full_Projects/ex94.sh) |
| 95 | [System report](./exercises/13_Full_Projects/ex95.sh) |
| 96 | [Configuration checker](./exercises/13_Full_Projects/ex96.sh) |
| 97 | [Inventory reporting](./exercises/13_Full_Projects/ex97.sh) |
| 98 | [Job runner](./exercises/13_Full_Projects/ex98.sh) |
| 99 | [Deployment checklist](./exercises/13_Full_Projects/ex99.sh) |
| 100 | [Automation suite](./exercises/13_Full_Projects/ex100.sh) |

</details>

## 07 / Developer Learning Series

Independent software development courses in my learning portfolio. Volume numbers follow the published workbooks.

| Vol. | Course | Environment |
| :---: | :--- | :--- |
| 01 | [Python](https://github.com/brunobraga66/python-learning-course) | Python 3 |
| 02 | [C#](https://github.com/brunobraga66/csharp-learning-course) | .NET 10 |
| 06 | [SQL](https://github.com/brunobraga66/sql-learning-course) | PostgreSQL 15+ |
| 08 | [Algorithms & Data Structures](https://github.com/brunobraga66/algorithms-and-data-structures-learning-course) | Python 3 |
| 09 | [Structured Text](https://github.com/brunobraga66/structured-text-learning-course) | IEC 61131-3 |
| 10 | **Linux & Bash** · Current course | Bash / Linux |
| 11 | [Docker](https://github.com/brunobraga66/docker-learning-course) | Docker / Compose |
| 12 | [Git & GitHub](https://github.com/brunobraga66/git-learning-course) | Git |

---

<div align="center">

**Learn. Build. Test. Improve.**

Personal learning portfolio · [@brunobraga66](https://github.com/brunobraga66)

</div>
