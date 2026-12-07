# Production Line Balancing with Arena

Principles of Simulation coursework, School of Industrial Engineering, University of Tehran, spring 2026. A team project by Nima Ansaripour, Fatemeh Beheshti Pour and Radin Jafari.

We reconstructed a published manufacturing case in Arena to study how machine capacity, material handling and the mix of incoming parts affect assembly output. The practical question was whether relieving queues at individual machines would deliver enough matching parts to the assembly station to make the simulated operation profitable.

## Team Members
- Nima Ansaripour — [LinkedIn](https://www.linkedin.com/in/nima-ansaripour/) | [GitHub](https://github.com/nimvo-83)
- Fatemeh Beheshtipour — [LinkedIn](https://www.linkedin.com/in/fatemeh-beheshtipour/) | [GitHub](https://github.com/ghazal-bhshtpr)
- Radin Jafari — [LinkedIn](https://www.linkedin.com/in/radin-jafari-b2431a38b/)

## The production system

Two machining lines feed one assembly station. The first makes two components that share most operations, but only one requires drilling. The second makes a housing that must pass inspection before a forklift takes it to assembly. Each finished unit requires two parts of the first type, four of the second, two accepted housings and ten externally supplied parts. A busy upstream machine can therefore keep producing while assembly waits for a different component.

## Experiments and findings

We used the baseline model to locate queues and compare resource utilization. Bending and milling had the largest mean queues, about 251 and 249 parts respectively. The balanced configuration changed parallel machine capacities and combined grinding and inspection on the housing line. The Arena summaries cover ten replications of 6,720 minutes each.

| Measure (mean per replication) | Baseline | Balanced |
| --- | ---: | ---: |
| Finished units shipped | 78.2 | 303.9 |
| Arena profit output (€) | −47,956.20 | 127,394.40 |

These figures come from the [baseline summary](results/baseline-summary.pdf) and [balanced summary](results/balanced-summary.pdf). The course report gives 298.2 units in its balanced-results table and 308 in a later comparison. It also calculates an adjusted profit by subtracting additional fixed costs from a different Arena profit figure. The files do not establish which run produced each report figure, so the table above uses the two archived exports consistently.

In a separate OptQuest experiment, we varied eight machine and forklift counts while keeping processing times and arrival intervals fixed. The baseline search compared 864 configurations using one replication each. Two tied for the highest recorded profit objective (€71,667.50) and differed only in the number of forklifts on the first line. The team selected the configuration with one forklift. These single-run rankings give candidates for further testing and carry more sampling uncertainty than the ten-replication comparison.

## Files and use

- [Course report in Persian](project-report-fa.pdf) — model logic, input assumptions, cost calculations and comparisons with the published case.
- [Baseline model](models/baseline.doe) and [balanced model](models/balanced.doe) — original Arena model files. Open either in Arena and use Run → Go to simulate its saved configuration. The file metadata identifies Arena 14.00.
- [OptQuest workbook](results/optquest-scenarios.xlsx) — the first worksheet records the baseline resource combinations and profit objective. The second contains output from the balanced-model search.

## Case study

H. Zupan and N. Herakovic (2015), “Production line balancing with discrete event simulation: A case study,” *IFAC-PapersOnLine*, 48(3), 2305–2311. The paper supplies the manufacturing case and input data. The course project reconstructs the system in Arena and compares its behavior with the authors’ Plant Simulation results. [DOI](https://doi.org/10.1016/j.ifacol.2015.06.431)
