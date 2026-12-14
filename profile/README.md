# Centro de Estudios de Transporte — UCA

We're a transportation-research group at Universidad Católica Argentina. Our current focus:
replacing the manual workflow civil engineers use for intersection traffic-safety analysis —
fly a drone over an intersection, manually count vehicles from the footage, hand-build a VISSIM
simulation from those counts, then run it through SSAM for conflict analysis — with a computer
vision pipeline that extracts real vehicle trajectories directly from the drone video.

**TraTrac has been selected for presentation at a civil engineering congress** — the trajectory
data it extracts from real aerial footage has held up to that scrutiny.

## What we're building

Four repos, one pipeline:

| Repo | What it does |
| --- | --- |
| [**TraTrac**](https://github.com/CentroEstudiosTransporteUCA/TraTrac) | The trajectory-extraction engine. Detects and tracks vehicles in nadir drone video, projects them into real-world metric coordinates, and exports [SSAM](https://highways.dot.gov/safety/rsa/ssam/surrogate-safety-assessment-model-ssam)-compatible `.trj` files — the same input format the manual VISSIM workflow produces, generated directly from real footage instead. |
| [**URBAn**](https://github.com/CentroEstudiosTransporteUCA/URBAn) | The civil-engineer-facing desktop app. Wraps TraTrac's pipeline in a UI a traffic engineer can drive without touching a terminal or a config file. |
| [**FloCo**](https://github.com/CentroEstudiosTransporteUCA/FloCo) | The flow counter. Turns TraTrac's extracted trajectories into the entry/exit and turning-movement counts engineers currently have to produce by hand. |
| [**VisCo**](https://github.com/CentroEstudiosTransporteUCA/VisCo) | The simulation-configuration tool. Derives a PTV Vissim (Wiedemann 99) configuration from real trajectories extracted by TraTrac, so the German defaults no longer have to be tuned by hand, and reports how far each parameter can be trusted given the data. |

Active planning and task tracking for all four lives in our
[Traffic Analysis Pipeline project board](https://github.com/orgs/CentroEstudiosTransporteUCA/projects/1).

## License

All four repos are licensed GPL-3.0 — see each repo's `LICENSE`.
