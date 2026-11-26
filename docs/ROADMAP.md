# Eight-week development roadmap

Proposed workload: 10–15 hours/week (80–120 hours total). Adjust around coursework, internship and research commitments. The scope is a small, verified rigid-body rotation library, not a complete 6-DOF flight simulator. For a new C++ developer, this may extend beyond eight weeks.

| Week | Engineering milestone | C++ learning | Exit criterion |
|---|---|---|---|
| 1 | Repository, CMake, minimal library/CLI and CI | Compilation, functions, namespaces, Git | Clean build and first CI test |
| 2 | Mathematical primitives and frame conventions | References, const, classes, RAII, Eigen | Math tests pass; quaternion convention documented |
| 3 | Rigid-body model and physical invariants | Value types, interfaces, error handling | Analytical principal-axis case works |
| 4 | Euler/RK4 and attitude kinematics | Generic functions, callable objects, STL | Integrator and quaternion tests pass |
| 5 | Generic torque-free examples and output | File streams, containers, separation of concerns | Reproducible CSV from documented cases |
| 6 | Time-step refinement and verification | Debugger, sanitizers, numerical diagnostics | Convergence and invariant report produced |
| 7 | CLI, input checks and metadata | Parsing, exceptions, test fixtures | Invalid inputs rejected; clean-user workflow |
| 8 | Documentation, review and candidate release | CMake targets, CI, profiling basics | Release gate reviewed; tag only if passed |

## Milestones and future scope

- **v0.1 — foundations:** build, linear algebra interfaces and initial tests.
- **v0.2 — mechanics:** generic rotational state and derivative, analytical checks.
- **v0.3 — numerical experiments:** integrators, attitude, diagnostics, output.
- **v1.0 — verified educational core:** documented tests, experiments and reproducible build.
- **v2.0 candidate:** research feasibility of passive six-degree-of-freedom modeling under advisor-defined assumptions; no implementation commitment.
- **v3.0 candidate:** research feasibility of aerodynamic-model uncertainty and experimental comparison using approved data.
- **v4.0 candidate:** visualization and analysis tooling for recorded or simulated educational experiments. Generic actuator dynamics and control-theory study can be considered separately on non-flight laboratory benches with supervision; this repository does not plan active rocket guidance, control integration or deployment.

## Research alignment

Before claiming the software as part of an undergraduate research project, confirm the official research question, equations, deliverables, authorship, data ownership and publication permissions with the advisor. Keep personal development and institutional work clearly distinguished until that alignment is confirmed.

## Definition of done for an issue

- Scope and physical assumptions stated.
- Implementation reviewed and testable.
- Relevant numerical or unit tests pass.
- Documentation and examples updated if the interface changes.
- Results and limitations reported without invented benchmarks.

## Priority rule

If the timeline slips, cut the graphical interface, additional integrators and performance optimization before cutting verification. The strongest portfolio evidence is a small correct solver with reproducible results, not a long list of unverified features.
