# Verification and validation plan

Status: proposed acceptance criteria; no test has yet been executed.

**Verification:** assess whether equations and numerical algorithms are implemented correctly. **Validation:** assess how well a model describes real observations for a defined use. v1.0 targets verification; experimental validation is not claimed.

## Test matrix

| ID | Test | Expected behavior | Initial acceptance target |
|---|---|---|---|
| M01 | Vector cross product and dot product | Orthogonality and known scalar values | Relative/absolute tolerance 1e-12 for well-scaled fixtures |
| M02 | Quaternion identity and inverse rotation | Round-trip recovers known vector | Relative/absolute tolerance 1e-12 |
| M03 | Invalid inertia or non-finite input | Deterministic rejection | All invalid fixtures rejected |
| D01 | Zero angular velocity, zero moment | No change in attitude or velocity | Absolute state error below 1e-12 for short exact-zero case |
| D02 | Rotation about a principal axis | Constant angular velocity and analytical orientation | Attitude error below 1e-6 rad at 1 s for RK4, dt=0.001 s, rate 1 rad/s |
| D03 | Spherical inertia, zero moment | Constant body angular velocity | Relative drift below 1e-10 for a short, well-scaled case |
| D04 | Asymmetric torque-free rigid body | Constant energy and inertial angular momentum | Relative drift below 1e-6 over 10 s for selected well-scaled fixture, RK4 dt=0.001 s |
| N01 | Step refinement on a smooth known solution | Euler first order; RK4 fourth order in asymptotic region | Observed slopes 0.8–1.2 and 3.5–4.5 respectively, away from roundoff |
| N02 | Unit quaternion after accepted step | Norm preserved by projection | Absolute norm error below 1e-12 |
| I01 | Output schema and metadata | Complete finite rows, correct units, monotonic time | All schema checks pass |
| I02 | Final partial step | Final time equals requested duration | Within scale-aware floating-point tolerance |
| R01 | Repeated experiment | Equivalent numerical results with same build/configuration | Compare numerical columns within declared tolerance; ignore volatile metadata |

Targets are provisional engineering choices, not measured accuracy. Fix the full numerical fixtures in the test suite before collecting results. Report failures transparently and revise tolerances only with numerical justification. Do not use relative error alone for quantities near zero.

## Convergence protocol

Use a sequence of decreasing time steps, a fixed final time, and a known solution. Compare errors using the same norm across runs. A log-log plot of error versus time step is useful for identifying an asymptotic regime. Record error floors caused by roundoff instead of fitting a slope through them.

## Suggested experiment report

1. Research question and assumptions.
2. Input configuration, units and reference frames.
3. Numerical method, step size and output interval.
4. Analytical reference or independent implementation.
5. Error metrics, convergence plots and invariant histories.
6. Interpretation, limitations and reproducibility instructions.

Independent Python comparison may help detect coding mistakes, but a shared mathematical error can affect both implementations. Analytical benchmarks remain essential. Future experimental work requires approved datasets, uncertainty estimates and an agreed validation domain.

## Release gate

A v1.0 release requires a reproducible build, passing automated tests, a documented numerical verification report, at least three reproducible mechanics examples and known limitations. If any requirement is unmet, keep the release pre-1.0 and document the blocker.
