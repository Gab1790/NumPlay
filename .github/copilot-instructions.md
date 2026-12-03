# Balatro for NumWorks N0120

When modifying the Balatro port in `games/balatro/`, keep these constraints in mind:

- Target the NumWorks N0120 and its ARM Cortex-M7 processor. RAM and the space available for `.nwa` applications are limited under Epsilon and Upsilon.
- Do not introduce dynamic allocations during the game loop, including `new`, `malloc`, `std::vector`, or dynamically resized `std::string`. Prefer fixed-size static arrays, enums, and compact fields such as `uint8_t` and `uint16_t`.
- Avoid adding large pixel or bitmap arrays unless necessary. Reuse existing sprites with RGB recoloring or draw with geometric primitives instead.
- Keep changes within `games/balatro/` where possible. Preserve the global NumPlay build and the standalone `Balatro.nwa` target.
- Before finalizing changes, build and check the standalone app with `make` and `make check` from `games/balatro/` when available. Review the generated `.nwa` size and avoid unnecessary growth.
