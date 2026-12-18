# Ball-Mill-Mechanoredox

Hardware, control code and analysis for a high-throughput (HTP) workflow for mechanoredox free radical polymerization. Mechanoredox uses mechanical energy from a ball mill and piezoelectric nanoparticles (barium titanate, BaTiO3) to initiate radical polymerization with almost no solvent. This project adapts the procedure of Zeitler, Chakma and Golder (*Chem. Sci.* 2022) to run on a [Science Jubilee](https://github.com/machineagency/science-jubilee) lab automation platform. It includes a 32-vial sealed reaction holder (4 rows x 8 columns) that replaces individual vial caps and removes the need for a glovebox, plus liquid- and solid-dispensing routines. It is meant for labs that want to screen mechanoredox polymerizations in parallel without specialized, high-cost equipment.


## Paper

Gould, C. [*Development of a High Throughput Methodology of a Mechanoredox Free Radical Polymerization Procedure*](https://hdl.handle.net/1773/53933). Master's thesis, University of Washington, 2025.

Method adapted from: Zeitler, S. M.; Chakma, P.; Golder, M. R. Diaryliodonium Salts Facilitate Metal-Free Mechanoredox Free Radical Polymerizations. *Chem. Sci.* **2022**, *13* (14), 4131-4138. [https://doi.org/10.1039/D2SC00313A](https://doi.org/10.1039/D2SC00313A)

## Workflow

1. **Dispense BaTiO3** as a water suspension (0.24:1 PNP to water) with a Science Jubilee pipette tool, then dry the vial holder overnight in a food dehydrator (20 h at 160 F).
2. **Dispense liquids** (monomers, initiator in DMF) through the pierceable EPDM seal using Jubilee syringe tools.
3. **Ball mill** the sealed holder (4.5 h; 3 h in the original single-vial procedure, increased because the new system gives fewer hard collisions).
4. **Extract and filter** (manual for now): acetone extraction, centrifuge, neutral alumina, cold methanol trituration.
5. **Characterize** by H-NMR (conversion) and GPC-MALS (molecular weight and dispersity).

## Hardware

| Part | Material / process |
| --- | --- |
| 32-vial holder (fits the standard Science Jubilee lab deck) | Delrin |
| Lid with sloped injection holes and top clamp | Formlabs Form 3B+, Rigid 10K resin |
| Gasket / pierceable septum | Laser-cut EPDM |
| Reaction vials | Custom stainless steel, machined from solid rod, rounded rim |
| Motion platform | Science Jubilee, built on the "Arnold" frame (Duke Vierra, University of Hawaii) |
| Tools | Opentrons P1000 pipette tool; 10 cc syringe tool (x3) |


## Install

Requires Python 3.11 and conda (or another environment manager).

```bash
# 1. Get this repository
git clone git@github.com:pozzo-research-group/<Ball-Mill-Mechanoredox>.git
cd <Ball-Mill-Mechanoredox>

# 2. Create the environment
conda env create -f environment.yml
conda activate ballmill

# 3. Install Science Jubilee
git clone https://github.com/machineagency/science-jubilee.git
pip install -e ./science-jubilee
```

To run on hardware you also need:
- A Jubilee on your network. Set its IP address in the notebook (`Machine(address=...)`).
- A calibrated lab automation deck, Opentrons P1000 pipette tool, and three 10 cc syringe tools ([Science Jubilee docs](https://github.com/machineagency/science-jubilee)).
- The labware files in `labware/` copied into your Science Jubilee labware folder.
- The parts in `hardware/` fabricated: Delrin holder, resin-printed lid and top clamp, laser-cut EPDM gasket, and stainless steel vials.

Install [Science Jubilee](https://github.com/machineagency/science-jubilee) following its documentation. A calibrated lab automation deck, pipette tool, and syringe tools are required to run the notebook on hardware.

## Acknowledgements

Pozzo Research Group (Dr. Lilo Pozzo), Golder Research Group (Dr. Matthew Golder, Dr. Sarah M. Zeitler), Machine Agency (Dr. Nadya Peek, Sonya Vasquez, Danli Luo, Blair Subbaraman), and Duke Vierra (University of Hawaii Manoa). Jubilee: Vasquez et al., *Proceedings of the 2020 CHI Conference on Human Factors in Computing Systems*.

## Maintainer

Chris Gould ([@<Clgould99>](https://github.com/<Clgould99>>)). Report problems via [GitHub Issues](https://github.com/pozzo-research-group/<Ball-Mill-Mechanoredox>/issues).

## Citation

See [`CITATION.cff`](CITATION.cff).