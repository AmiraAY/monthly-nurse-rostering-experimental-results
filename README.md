# French Monthly Nurse Rostering with SCIP, Choco and CP-SAT: Complete Experimental Results

Authors: Amira Mastouri (IMT Atlantique, LS2N, UMR CNRS 6004, and ASYS, Nantes, France), Odile Bellenguez and Charles Prud'homme (IMT Atlantique, LS2N, UMR CNRS 6004, Nantes, France).

Supplementary material for the article *French Monthly Nurse Rostering: Coverage Maximization while considering Absences* (under review). It gives the characteristics of the 96 instances and every run of the main and performance variability experiments of the article.

## Files

| File | Content |
|---|---|
| `data/instance_characteristics.csv` | One row per instance (96 rows). |
| `results/main_experiment_results.csv` | One row per run of the main experiment (672 rows). |
| `results/main_experiment_progress.csv` | One row per improvement of the incumbent or of the upper bound during these runs (5,200 rows). |
| `results/variability_experiment_results.csv` | One row per run of the performance variability experiment (1,470 rows). |
| `results/automata_sizes.csv` | One row per instance and automaton posted by the CP formulations (672 rows). |
| `Finite_Automata_for_French_Nurse_Rostering_Constraints.pdf` | Research report on the automata of the CP formulations. |

The CSV files are linked by `instance_id`, and the results files also by `configuration`.

Format: CSV, UTF-8, comma-separated, `.` as decimal separator. Times are in seconds (`_s`), durations in minutes (`_min`) and rates in percent (`_pct`, rounded to 4 decimals). An empty cell means that the value does not apply or that the solver does not report it. It never stands for zero.

**Research report.** The report gives the construction, correctness and size of the automata that the CP formulations post for Constraints 2.2 to 2.4 of the article (daily rest, rolling rest hours and rolling rest days, called Rules 1 to 3 in the report), and how several of them are combined into a single automaton (formulations `Few`, `Sum-Few` and `Mono`). Its Section 8 summarizes the sizes of these automata on the 96 instances, and `results/automata_sizes.csv` gives them per instance and automaton (for Rules 1 and 2, Table 4 of the report gives the automata unfolded over their windows, whereas the CSV file gives them as built). The columns `automata_states` and `automata_transitions` of the results files give their totals per instance and formulation. The report has been submitted to the HAL open archive and is provided here until it is publicly available there.

## Experimental setting

**Both experiments.**

- Each run was allocated 10 cores and 20 GB of memory on a Linux server with an Intel Xeon Gold 6230 CPU (2.10 GHz, 20 cores, 40 threads, 27.5 MB L3 cache). The models are built in Java 25 and solved through the solvers' Java interfaces.
- Time limit: 600 s of wall-clock time per run. Run times exclude model construction.
- No random seed was set: every run uses the solver's default seed.

| Solver | Version | Cores | Settings |
|---|---|---|---|
| SCIP | 10.0, bundled with OR-Tools 9.15 | 1 | Default parameters. |
| CP-SAT | 9.15 | 8 | `num_workers: 8`, other parameters at their defaults. It receives the MILP model through the OR-Tools linear solver interface. |
| Choco | 6.0.2 | 1 | `pickOnDom` heuristic, Luby restarts and nogood recording. Redundant constraints bound the objective. |

A **configuration** is a solver with a formulation: `SCIP-MILP` and `CP-SAT-MILP` for the MILP model, `Choco-F` and `CP-SAT-F` for the CP formulations, where `F` is `Multi`, `Sum`, `Few`, `Sum-Few` or `Mono` (Table 1 of the article).

**Main experiment.** SCIP-MILP, CP-SAT-MILP and the five Choco configurations, one run each on the 96 instances: 672 runs.

**Performance variability experiment.** Each configuration ran 10 times with identical settings on each of its instances: 1,470 runs.

- 18 medium-difficulty instances: the two- and five-week instances that at least one configuration solved to optimality in 20 to 30 s in a preliminary experiment (one run per instance, 900 s, 12 CP-SAT workers; not included). Eight configurations: SCIP-MILP, CP-SAT-MILP, Choco-Mono and CP-SAT with the five CP formulations.
- 3 harder instances, which CP-SAT-MILP proved optimal in more than 60 s in the preliminary experiment. CP-SAT-MILP only.

## Columns

### `data/instance_characteristics.csv`

| Column | Description |
|---|---|
| `instance_id` | `<scenario_id>-W<weeks>`, e.g. `SC20-W5`. |
| `scenario_id` | `SC01` to `SC32`, numbered by increasing number of agents. The three instances of a scenario have the same agents and work shifts; they differ in horizon and absences. |
| `horizon_weeks` | Planning horizon: 1, 2 or 5 weeks. |
| `n_agents` | Number of agents. |
| `n_shifts` | Number of shifts, i.e., distinct (start time, end time, working duration) of the tasks: those of the work tasks and those of the absence tasks. |
| `n_work_shifts` | Number of work shifts, i.e., shifts of the work tasks. It is the same for the three instances of a scenario. |
| `shortest_shift_min`, `longest_shift_min` | Shortest and longest working duration of a work shift. |
| `n_work_tasks` | Work tasks: one per work shift and day with a positive requirement. |
| `n_work_requirements` | Work requirements: the sum of the requirements of the work tasks. Absences are not included. It is the maximum number of covered work requirements. |
| `n_fixed_absence_assignments` | Assignments of agents to absence tasks, fixed in advance. Absence tasks are paid leave, days off on public holidays and training; they count as working time. A public-holiday task can be fixed to several agents. Their number is a constant added to the objective of the models; it is subtracted from all values of the results files, which count work requirements only. |
| `absence_rate_pct` | 100 × (total duration of the absence tasks, summed over their agents) / (maximum working time of the agents over the horizon, i.e., `horizon_weeks` × the sum of the weekly limits of the agents, a weekly limit being an agent's maximum weekly working time). |
| `workload_rate_pct` | 100 × (required working time, i.e., the sum over the work tasks of requirement × working duration) / (maximum working time of the agents over the horizon − total duration of the absence tasks). Above 100%, full coverage is impossible. |
| `peak_workload_rate_pct` | Highest weekly workload rate: the maximum over the weeks of 100 × (required working time of the week) / (sum of the weekly limits of the agents − duration of the absence tasks of the week). Above 100%, full coverage is impossible. |
| `peak_week` | Week of the peak workload rate (1-based; the first one on a tie). |
| `capacity_bound` | Optimal number of covered work requirements under Constraints 1.1–1.5 and 2.1: the capacity bound of the article. |
| `optimum` | Optimal number of covered work requirements under all the constraints. |

The capacity bound was computed exactly with CP-SAT (8 workers), outside the experiments and on another machine: at most 1.1 s per instance, except 15 s for SC27-W5.

The optimum of 92 instances is the value proven optimal in the main experiment (`results/main_experiment_results.csv`). The four others were proven optimal only in longer runs on the same server, made just to obtain the proof and not included here:

| Instance | Optimum | Run |
|---|---|---|
| SC15-W5 | 232 | CP-SAT-MILP, 12 workers, 900 s limit: proven in 772 s. Also proven in 5 of the 10 runs of the performance variability experiment. |
| SC16-W5 | 254 | CP-SAT-MILP, 12 workers, 900 s limit: proven in 757 s. |
| SC27-W5 | 473 | CP-SAT-MILP: proven in longer runs of 22h in total. |
| SC29-W5 | 503 | CP-SAT-Sum-Few, 12 workers, 900 s limit: proven in 665 s. |

### `results/main_experiment_results.csv`

| Column | Description |
|---|---|
| `instance_id` | Instance. |
| `solver` | `SCIP`, `CP-SAT` or `Choco`. |
| `model` | `MILP` or `CP`: the model of Section 4.1 or 4.2 of the article. |
| `formulation` | `MILP`, or a CP formulation: `Multi`, `Sum`, `Few`, `Sum-Few` or `Mono`. |
| `configuration` | Configuration, e.g. `CP-SAT-MILP` or `Choco-Mono`. |
| `status` | `optimal`: optimality proven within the time limit of 600 s. `time_limited`: time limit reached; the run returned a roster without proving its optimality. |
| `covered_work_requirements` | Work requirements covered by the returned roster, i.e., its number of work assignments. Fixed absence assignments are not counted. |
| `coverage_rate_pct` | 100 × `covered_work_requirements` / `n_work_requirements`. |
| `upper_bound` | Final upper bound proven by the solver on the covered work requirements. SCIP's bound can be fractional. |
| `gap_to_optimum_pct` | Gap, as in the article: 100 × (`optimum` − `covered_work_requirements`) / `optimum`, with `optimum` from `data/instance_characteristics.csv`. It is 0 when the roster is optimal, even if the run did not prove it. |
| `run_time_s` | Wall-clock solving time. Time-limited runs log 600.001 to 600.339 s; the article counts them as 600 s. |
| `core_time_s` | Core time, as in the article: `run_time_s` multiplied by the number of cores used, 8 for CP-SAT and 1 for SCIP and Choco (see the solver table above). |
| `time_to_final_roster_s` | Time at which the final roster was found, i.e., at which the incumbent first reached `covered_work_requirements`, from the solver's log. SCIP logs it to 0.1 s (1 s from 100 s on), so it can exceed `run_time_s` by up to 0.5 s. |
| `model_construction_time_s` | Time to build the model, not included in `run_time_s`. |
| `nodes` | Search nodes: SCIP (total over its restarts) and Choco. Empty for CP-SAT. |
| `choco_propagations`, `choco_fails`, `choco_backtracks`, `choco_restarts` | Choco's search statistics. |
| `choco_search_time_s` | Search time measured by Choco. |
| `solved_model_variables`, `solved_model_constraints` | Size of the model as solved: after presolve for SCIP and CP-SAT; as posted for Choco, which has no presolve, with the automata decomposed and the redundant constraints included. |
| `automata_states`, `automata_transitions` | CP formulations only: total states and transitions of the distinct automata of the formulation, each counted once. All the agents of an instance share them. They are the minimal automata of the research report; the automata built in the runs give the same constraints once unrolled. Each total is the sum of the rows of `results/automata_sizes.csv` for the instance and formulation. |
| `cpsat_final_bound_worker` | CP-SAT only: the subsolver that produced the final upper bound, i.e., the one that proved optimality, if any, otherwise the one of the last bound improvement. |

### `results/main_experiment_progress.csv`

Each row is an improvement of the incumbent or of the upper bound during a run of the main experiment.

| Column | Description |
|---|---|
| `instance_id`, `configuration` | The run. |
| `series` | `incumbent`: a new best roster. `upper_bound`: a new upper bound. |
| `time_s` | Solver time of the improvement, from the solver's log. |
| `value` | Work requirements covered by the incumbent, or the upper bound on them, as in `covered_work_requirements`. |

The last incumbent and upper bound of a run equal its `covered_work_requirements` and `upper_bound`. Choco reports its upper bound only at the end of the search, so each Choco run has a single `upper_bound` row.

In every CP-SAT-MILP run, the first upper bounds exceed `n_work_requirements`, usually during the first 0.2 s (at most 4 s): CP-SAT's initial bound is the number of assignment variables after presolve, as if every agent were assigned to every task they are eligible for, and its workers then tighten it.

### `results/variability_experiment_results.csv`

The columns of `main_experiment_results.csv`, plus:

| Column | Description |
|---|---|
| `instance_set` | `medium-difficulty` (18 instances), or `harder-fastest`, `harder-fully-covered`, `harder-slowest` (CP-SAT-MILP only): the fastest, the only fully covered and the slowest of the harder instances in the preliminary experiment. |
| `run_id` | Repetition, 1 to 10. |
| `roster_id` | Two runs of the same instance return the same roster, i.e., the same (agent, work task) assignments, if and only if they have the same `roster_id`. |
| `mean_differing_work_assignments_pct` | Mean, over the 9 other runs of the same instance and configuration, of the percentage of the work assignments of this run that the other run does not contain: 100 × (`covered_work_requirements` − shared (agent, work task) assignments) / `covered_work_requirements`. Absences are fixed, so rosters are compared on their work assignments only. 0 if all 10 runs return the same roster. |

Time-limited runs log 600.001 to 602.528 s.

### `results/automata_sizes.csv`

One row per instance and automaton (96 instances, 7 automata). The sizes are those of the automata built as in the research report: Algorithms 1 to 4 for the automata of a single rule, and the minimized intersection of its Section 7 for the combined automata. They depend only on the instance, not on the solver.

| Column | Description |
|---|---|
| `instance_id` | Instance. |
| `automaton` | Automaton, named after its notation in the research report, without its parameters (see below). |
| `formulations` | CP formulations that post the automaton, separated by `;`. `Sum` and `Sum-Few` express condition (i) of Rule 3 by linear constraints instead of an automaton. |
| `states`, `transitions` | Number of states and of defined transitions of the automaton. |

The automata express the three rules of the research report, which are Constraints 2.2 to 2.4 of the article. With the parameter values of the 96 instances:

- **Rule 1, daily rest:** at least 11 consecutive hours of rest between two working shifts on consecutive days.
- **Rule 2, rolling rest hours:** every window of 7 consecutive days contains at least 36 consecutive hours of rest, measured around a rest day of the window.
- **Rule 3, rolling rest days:** every window of 2 consecutive weeks contains (i) at least 4 rest days and (ii) a block of 2 consecutive rest days including a Sunday.

| `automaton` | Expresses | Report | Article |
|---|---|---|---|
| `Pi_1` | Rule 1 | $\Pi^{1}_{\underline{h}}$ | $\Pi^{2.2}_{\underline{h}}$ |
| `Pi_2` | Rule 2 | $\Pi^{2}_{\hat{h}}$ | $\Pi^{2.3}_{\hat{h}}$ |
| `Pi_3(i)` | Condition (i) of Rule 3 | $\Pi^{3}_{\underline{w},\underline{d}}$ | $\Pi^{2.4}_{\underline{w},\underline{d}}$ |
| `Pi_3(ii)` | Condition (ii) of Rule 3 | $\Pi^{3}_{\underline{w},\underline{k},i}$ | $\Pi^{2.4}_{\underline{w},\underline{k},i}$ |
| `Psi_1+2` | Rules 1 and 2 combined | $\Psi^{1,2}$ | $\Psi^{2.2,2.3}$ |
| `Psi_1+2+3(ii)` | Rules 1, 2 and condition (ii) of Rule 3 combined | $\Psi^{1,2,3(ii)}$ | $\Psi^{2.2,2.3,2.4(ii)}$ |
| `Psi_1+2+3` | Rules 1 to 3 combined | $\Psi^{1,2,3}$ | $\Psi^{2.2,2.3,2.4}$ |

## License

All files of this repository (data, results and research report) are licensed under the [Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/) (CC BY-NC 4.0); see `LICENSE`. You may share and adapt them for non-commercial purposes, provided you cite the article and this repository.
