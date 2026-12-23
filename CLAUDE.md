# Ball-Mill-Mechanoredox: session guide

Read this first in every session, and update it when the status changes. Status as of 2026-12-22, from the repository itself.

## What this is

High-throughput mechanoredox radical polymerization: a sealed 32-vial holder for a ball mill, and Science Jubilee code that dispenses solids and liquids. Maintainer: Chris Gould ([Clgould99](https://github.com/Clgould99)). Based on Gould's [UW Master's thesis, 2025](https://hdl.handle.net/1773/53933).

## Objectives

Let labs screen mechanoredox polymerizations in parallel, without a glovebox or costly equipment. Next steps are not written down in this repository. **Ask Lilo Pozzo or the maintainer before starting new work.**

## Status

- Active: last change 2026-12-17.
- Demonstration campaign (nBA / TFEA copolymers): 22 of 30 reactions polymerized. Failures are attributed to a poor seal and too little milling time.
- Extraction and filtration are still manual.

## Where things are

| Folder | Contents |
|---|---|
| `notebooks/` | Part 1: BaTiO3 suspension by pipette. Part 2: liquids by syringe |
| `config/` | Calibrated deck of the machine "Arnold", labware, tools |
| `hardware/` | Fusion 360 CAD, STL and SVG |
| `demo-campaign/` | Vial layout, amounts, results |

## Working here

`conda env create -f environment.yml`. Install [science-jubilee](https://github.com/machineagency/science-jubilee) in the same environment. The deck file is calibrated for one machine only.

## Known gaps

- README links a `CITATION.cff` that does not exist.
- README says `labware/`; the files are in `config/Labware/`.
- The clone command still has `<` and `>` placeholders, and it activates `ballmill` while `environment.yml` creates `science-jubilee`.

## Rules

- **Never move a real robot without a clear go-ahead for that run.** Test in simulation first. The person at the machine starts it, with a hand near the emergency stop.
- Never invent offsets, calibration values or concentrations. They are measured at the machine.
- Changes go through a branch and a pull request. The maintainer decides what is merged.
- Follow the group's [repository guide](https://github.com/pozzo-research-group/.github/blob/main/REPOSITORY_GUIDE.md). No passwords, raw data or large files.
- Licence is GPL-3.0. Do not change it.
