# Hi, I'm Minakus

Mechanical engineer and incoming MSc student in Energy. I write small, tested Python tools
that turn textbook gas turbine and propulsion hand calculations into reproducible scripts.
My MSc research is on gas turbine secondary air systems (that code is not public yet).

## Featured project

**[propulsion-toolkit](https://github.com/Minakus/propulsion-toolkit)**: U.S. Standard
Atmosphere 1976, 1D/2D compressible flow (isentropic, shocks, Fanno, Rayleigh,
method-of-characteristics nozzle), a 0D turbojet (Brayton) cycle and an ideal rocket
nozzle (c\*, C_F, I_sp), all from one command line.

- Pure Python standard library, no dependencies
- Checked against closed-form solutions and the published 1976 atmosphere layer table
- Assumptions, validity limits and open verification gaps are listed in the README

## How I write code

- Stateless functions in small, readable modules
- Calculations are tested against closed-form solutions or published tables
- Assumptions and validity limits are documented alongside the code

Questions or feedback: open an issue in the relevant repository.
