# Contributor instructions

Read README.md, docs/requirements.md, docs/architecture.md, docs/heatmap.md, docs/research.md and ROADMAP.md before implementing. These documents are the current design baseline, not proof of implemented features.

- Work in small reviewable increments, build and test each change. Keep CPU reference model and deterministic tests for GPU algorithm parity.
- Do not invent Windows API behavior or claim physical hardware tests were executed remotely. Record experiments and actual output; label assumptions.
- Native C++20/D3D11/HLSL and C#/.NET UI are proposed, not irreversible. Resolve feasibility before committing to complex architecture. Avoid unnecessary dependencies and AI models.
- Prefer standalone functions/modules with clear ownership and short explanations. Do not add one-use abstraction without reason.
- Never persist screenshots, typed input, secrets, personal paths or serials in repository/logs. No telemetry or cloud requirement. No proprietary OEM source/binaries in this public project.
- Do not touch firmware, disable vendor protection, inject into other processes or bypass protected capture/anti-cheat. Default to observe-only; explicit enable for experimental overlays. Fail open by removing the overlay and reporting loss of protection.
- All exposure metrics are estimates. Never promise lifespan or label a heatmap as actual measured degradation.
- Keep UI and engine independently testable; use synthetic inputs and mocked hardware in CI. Hardware validation must be recorded separately.
- Update roadmap and docs with implemented status, tests, blockers, and decisions. Avoid declaring untested work complete.

## Local development environment (initial owner inventory)
Windows 11, AORUS MASTER 16, HDR, hybrid/Optimus; PowerShell and ripgrep installed. .NET 10 SDK and ilspycmd were used/requested during prior GiMATE research; verify installed versions locally before relying on them. Native MSVC/Windows SDK/CMake availability not yet established. ILSpy is only useful for separate managed OEM research, not a runtime dependency of OLED.
