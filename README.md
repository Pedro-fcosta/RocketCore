# RocketCore

**A C++ scientific computing framework for rigid-body rotational dynamics and educational aerospace simulation.**

![Language target](https://img.shields.io/badge/target-C%2B%2B20-blue)
![Status](https://img.shields.io/badge/status-design%20phase-orange)
![Scope](https://img.shields.io/badge/scope-research%20prototype-lightgrey)

[Português](README.pt-BR.md) · [Architecture](docs/ARCHITECTURE.md) · [Mathematical model](docs/MATHEMATICS.md) · [Verification](docs/VERIFICATION.md) · [Roadmap](docs/ROADMAP.md)

## Overview

RocketCore is a proposed open-source-oriented research framework designed to investigate three-dimensional rigid-body rotation through numerical simulation in modern C++. Its initial focus is attitude kinematics, angular velocity, inertia tensors, numerical integration and conservation laws. The long-term motivation is educational aerospace research, including passive experimental flight dynamics.

The project is being conceived alongside undergraduate research interests in rotational dynamics and aerodynamics. It is an independent student project, not an official deliverable or endorsed tool of any university, research group or company.

> **Project status:** pre-implementation. This repository contains a design and development plan, not a working solver. All capabilities listed below are planned unless explicitly marked otherwise. No experimental or numerical results have been produced by this repository yet.

## Research questions

- How does the distribution of mass influence the rotational motion of a rigid body?
- How do different integration methods and time steps affect numerical accuracy and conservation of physical invariants?
- How can quaternion-based attitude representation improve the robustness of numerical experiments?
- What are the trade-offs between computational cost, numerical error and reproducibility?

## Planned scope — v0.1 to v1.0

| Capability | Status |
|---|---|
| C++20 library and command-line interface | Planned |
| Vector, matrix and quaternion operations using Eigen | Planned |
| Constant-inertia rigid-body rotational dynamics | Planned |
| Torque-free motion and prescribed educational torque cases | Planned |
| Euler and classical fourth-order Runge–Kutta integrators | Planned |
| Quaternion normalization and diagnostic monitoring | Planned |
| CSV output and reproducible numerical experiments | Planned |
| Analytical benchmarks and conservation tests | Planned |
| Continuous integration and technical documentation | Planned |

The initial release is deliberately limited to standalone rigid-body mechanics. It will not include a complete flight model, propulsion design, flight-control software, targeting, actuator integration or hardware deployment. It is not intended for safety-critical or operational use.

## Proposed architecture

```mermaid
flowchart TD
    A[CLI / experiment configuration] --> B[Simulation runner]
    B --> C[Rotational dynamics]
    B --> D[Time integrator]
    D --> C
    C --> E[Mathematical primitives / Eigen]
    B --> F[Diagnostics]
    F --> E
    B --> G[CSV output and metadata]
    F --> G
```

The physics core remains independent of the command-line interface, file formats and plotting tools. See [Architecture](docs/ARCHITECTURE.md) for module responsibilities and proposed interfaces.

## Technology stack

| Technology | Purpose |
|---|---|
| C++20 | Scientific computing core |
| CMake / CTest | Build system and test execution |
| Eigen | Linear algebra and quaternion primitives |
| GoogleTest | Automated verification |
| GitHub Actions | Continuous integration |
| Python (optional) | Independent analysis and plotting |
| Doxygen (later) | API reference |

No database, web server, GPU or graphical interface is necessary for the initial release. Additional dependencies must solve a demonstrated need.

## Repository layout (planned)

```text
RocketCore/
├── CMakeLists.txt
├── include/rocketcore/
│   ├── math/
│   ├── dynamics/
│   ├── numerics/
│   ├── simulation/
│   └── diagnostics/
├── src/
├── apps/cli/
├── tests/
│   ├── unit/
│   └── verification/
├── examples/
├── benchmarks/
├── scripts/
├── docs/
├── .github/workflows/
├── README.md
└── README.pt-BR.md
```

## Build and execution

The commands below describe the intended developer workflow **after the implementation and CMake targets exist**. They are not executable against the current documentation-only repository.

Prerequisites: a C++20 compiler (GCC, Clang or MSVC), CMake 3.20+ and Git. Eigen and GoogleTest dependency provisioning will be documented in the first implementation milestone.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

Planned CLI: `rocketcore simulate --case examples/torque_free.json --output results/` (illustrative interface; subject to change).

## Scientific verification

The first release will be judged by mathematical correctness rather than the appearance of a simulation. Verification will cover principal-axis rotation, spherical inertia, torque-free invariants, quaternion norm, time-step refinement and integration-order checks. Each experiment should record its configuration, units, solver version, build metadata and numerical error.

See [Verification plan](docs/VERIFICATION.md) for acceptance criteria. Numerical verification alone does not constitute validation against experimental flight data.

## Roadmap

- **v0.1:** repository, build pipeline, math primitives and unit tests.
- **v0.2:** rotational equations and reference experiments.
- **v0.3:** integrators, attitude kinematics and diagnostics.
- **v1.0:** verified educational rotational-dynamics library, CLI and reproducible examples.
- **Future research:** assess passive 6-DOF simulation, aerodynamic-model uncertainty and visualization, subject to advisor review and separate scope definition.

The initial eight-week plan is in [Roadmap](docs/ROADMAP.md).

## References

See [References](docs/REFERENCES.md) for the proposed study and software documentation sources.

## Author

**Pedro Fernandes da Costa** — Mechanical Engineering undergraduate, CEFET/RJ (Itaguaí).

## License and research use

A source-code license has not yet been selected. No open-source permission is implied by public visibility alone. Confirm ownership, institutional requirements and the intended license before publishing or incorporating third-party code or research data.

Research prototype for education; not certified for operational aerospace applications. Do not commit confidential research, industrial data, or personally identifying experimental records without authorization.
