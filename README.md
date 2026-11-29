# OpenG7 Project Template

# OpenG7 BioEnergy Lab

![OpenG7 BioEnergy Lab — conceptual illustration of a biomimetic energy research laboratory](docs/cover.png)

> **From digital intelligence to physical intelligence.**  
> *De l’intelligence numérique à l’intelligence physique.*

**Project status:** Phase 0 — Concept and research foundation  
**Physical prototype:** Not yet built or validated  
**Research program:** BioEnergy Core V1 · Digital Sinus Node

*The cover is an artistic representation of the research vision. Any instruments, readings or performance figures depicted in it are illustrative, not experimental results.*

## Vision

OpenG7 BioEnergy Lab is a research and development initiative within the OpenG7 ecosystem dedicated to biomimetic energy systems, intelligent physical machines, embedded control and connected energy infrastructure.

The laboratory explores how principles observed in living systems can inspire engineered machines that harvest, convert, regulate, store and distribute energy while maintaining local autonomy and remaining observable under human supervision.

Our ambition is to connect scientific knowledge, software intelligence and physical engineering through a disciplined process of research, simulation, prototyping and experimental validation.

The immediate objective is to preserve the founding concept, research questions and architectural direction so the project can be resumed when resources and expertise become available.

## 1. Scientific inspiration — the autonomous heart

The human heart contains specialized pacemaker cells that spontaneously generate electrical impulses. Its conduction system coordinates the timing of muscular contractions, while the autonomic nervous system modulates cardiac activity according to the needs of the organism.

The heart does not require a separate command from the brain for each heartbeat. Its electrical and mechanical activity nevertheless depends on metabolic energy and suitable physiological conditions.

This suggests a research question:

> **Could a physical machine possess its own local rhythm, regulation and diagnostic mechanisms, while converting an identifiable external energy source into useful electrical energy?**

The aim is not to reproduce a biological heart literally. It is to explore transferable organizational principles: local signal generation, coordinated execution, feedback, resilience and supervision without continuous central control.

| Biological inspiration | Proposed engineering analogy |
| --- | --- |
| Sinoatrial node | Local timing and control signal generator |
| Atrioventricular node | Timing coordination and synchronization |
| Bundle of His and Purkinje fibers | Distribution of control signals |
| Cardiac muscle | Mechanical actuation or energy conversion mechanism |
| Cellular metabolism | Identifiable energy supply |
| Autonomic nervous system | Supervisory regulation |
| Homeostasis | Feedback and stability mechanisms |
| Electrocardiogram | Time-series telemetry |
| Secondary pacemaker sites | Fault tolerance and fallback mechanisms |

These are functional analogies, not claims of physical equivalence or evidence that biomimicry improves energy efficiency.

## 2. Scientific foundations

All research must respect conservation of energy, thermodynamics and the physical limits of the selected conversion process.

- Every energy conversion mechanism must have an identifiable energy input.
- Electrical oscillation is not an independent source of useful energy.
- Permanent magnets, resonant circuits and feedback loops cannot supply unlimited net energy.
- Conversion, storage, control and communication introduce losses or consume energy.
- Energy output, power, efficiency and autonomy must be measured under defined conditions.
- Hypotheses must be falsifiable; negative results must be preserved.

**Autonomy of control does not mean independence from an energy supply.** The laboratory does not pursue perpetual motion or energy creation from nothing.

## 3. First research program — BioEnergy Core V1

**Codename: Digital Sinus Node**

BioEnergy Core V1 is a proposed low-voltage experimental demonstrator. Its purpose is to investigate whether a locally controlled energy conversion system can deliver measurable electrical energy to a useful load or compatible storage system, while observing its own operating conditions.

The candidate architecture includes an external mechanical energy source, an electromagnetic generator, power conditioning, a compatible charge controller, protected battery storage, sensors and a local controller. A rotating mechanism and an oscillating mechanism are both candidates; neither has been selected.

The initial experiments should characterize the generator with a suitable test load before introducing battery charging. Battery storage is a later validation step, subject to an electrical safety review and component compatibility.

### Energy architecture

```mermaid
flowchart LR
    A[External energy source] --> B[Mechanical conversion]
    B --> C[Electrical generator]
    C --> D[Power conditioning]
    D --> E[Compatible charge controller]
    E --> F[Protected battery]
    F --> G[Useful load]
    D --> H[Local control and instrumentation supply]
```

### Control and telemetry architecture

```mermaid
flowchart LR
    S[Voltage, current and temperature sensors] --> N[Digital Sinus Node]
    N --> R[Deterministic local regulation]
    R --> M[Controlled conversion or power electronics]
    M --> S
    S --> P[Independent safety protections]
    P --> M
    N --> T[Telemetry gateway]
    T -. Optional future integration .-> O[OpenG7 supervision]
```

These diagrams describe candidate functional relationships, not validated wiring diagrams or component selections.

### Digital Sinus Node

The Digital Sinus Node is the proposed local control subsystem, named after its biological inspiration. It is not the energy source.

Its potential responsibilities include:

- Generating local timing and control signals where required.
- Acquiring sensor measurements and maintaining a time reference.
- Coordinating deterministic regulation and operating transitions.
- Detecting abnormal conditions and requesting safe responses.
- Publishing timestamped telemetry to an optional supervisory system.
- Maintaining safe local behavior when network connectivity is unavailable.

Possible implementations include electronic oscillators, microcontrollers, embedded state machines and deterministic control loops. An ESP32 is one candidate, not a selected requirement.

Critical electrical, mechanical and battery protections must not depend on an AI model, cloud service or remote connection. Local software regulation must not replace independent protective hardware where required.

## 4. Research directions

| Research area | Questions to investigate |
| --- | --- |
| Biomimicry | Which biological coordination and regulation principles are useful in engineered machines? |
| Energy harvesting | Which external sources are suitable for measurable, reproducible experiments? |
| Electromagnetic conversion | How do rotary and oscillating mechanisms compare under defined input conditions? |
| Energy storage | Which battery chemistry and charge management approach meet the requirements safely? |
| Embedded intelligence | Which local control architecture provides predictable behavior and fault recovery? |
| Telemetry | How can physical observations be captured, timestamped and interpreted reliably? |
| System efficiency | Can the useful output justify the energy consumed by conversion, control and instrumentation? |

Candidate energy sources include mechanical motion, wind, flowing water, vibrations, solar radiation and thermal gradients. These are research options, not selected technologies or guaranteed sources of usable power. The first experiment should use a controllable, measurable input where practical.

## 5. Initial research hypotheses

| ID | Hypothesis | Evidence required | Status |
| --- | --- | --- | --- |
| H1 | External mechanical energy can be converted into useful electrical output by the selected architecture. | Measured input and electrical output under a defined load. | Untested |
| H2 | Local control can regulate the demonstrator without a continuous cloud connection. | Recorded behavior during operation and network loss. | Untested |
| H3 | Generated energy can charge compatible battery storage safely. | Validated charging conditions, energy measurements and safety checks. | Untested |
| H4 | The machine may supply some or all of its instrumentation from harvested energy. | Complete energy balance over a defined duty cycle, including startup and standby. | Untested |
| H5 | Electrical and thermal measurements can support meaningful operational diagnostics. | Timestamped measurements and documented, reproducible test conditions. | Untested |
| H6 | Optional remote telemetry can coexist with safe local autonomy. | Communication and network-failure tests without loss of required local protections. | Untested |

Quantitative acceptance thresholds will be defined before experiments, once the source, components, test conditions and measurement uncertainty are known. No experimental result has been established for this project.

## 6. Measurement and energy accounting

The laboratory will evaluate the system using measurable physical quantities rather than visual indicators or theoretical claims alone.

| Quantity | Unit |
| --- | --- |
| Voltage | V |
| Current | A |
| Power | W |
| Energy | J or Wh |
| Temperature | °C |
| Frequency | Hz |
| Rotational speed | rpm |
| Mechanical torque | N·m |
| Efficiency | % |
| Battery state of charge (estimated where applicable) | % |

For simultaneous voltage and current measurements, instantaneous electrical power is `p(t) = v(t) × i(t)`. Electrical energy is the time integral of power. For alternating or pulsed signals, average active power must account for the actual waveforms and measurement method. For a rotary mechanical input, instantaneous shaft power is torque multiplied by angular velocity (in rad/s).

Conversion efficiency is the ratio of useful energy output to energy input across a defined system boundary and observation interval. The battery's initial and final stored energy must be accounted for where storage is involved.

A complete energy balance must account for external input, conversion losses, local control and telemetry consumption, useful output and changes in stored energy. Intermediate energy flows must not be double-counted.

Instrumentation autonomy must be demonstrated over a representative operating cycle, not inferred from an open-circuit voltage or momentary power reading.

## 7. Safety and responsible experimentation

**This repository is a research foundation, not a certified product or a construction-ready engineering specification.**

Early experiments should prioritize low-voltage, current-limited sources, appropriately rated components, protected battery systems, compatible charging equipment, thermal monitoring, guarded moving parts and a defined safe shutdown procedure.

Before physical testing, document the hazards, system limits, protective mechanisms, test procedure and abort criteria. Obtain appropriate technical review before assembling or energizing a prototype. Avoid mains-voltage experiments and custom battery packs in the initial program.

No experiments on living organisms are planned. The biological inspiration is conceptual.

Future AI-assisted analysis may help interpret telemetry or propose improvements, but safety-critical decisions and protections must remain grounded in deterministic, validated mechanisms and appropriate human oversight.

## 8. A future connection to the OpenG7 ecosystem

OpenG7 BioEnergy Lab is intended to remain an independent research repository. The following relationships are proposed, not implemented dependencies or confirmed funding arrangements.

| OpenG7 project | Potential relationship |
| --- | --- |
| `openg7-funding-platform` | Mobilization and traceability of resources for research and prototyping |
| `openg7-agent-runtime` | Assistance with analysis and operational supervision |
| `openg7-knowledge-core` | Preservation of scientific and experimental knowledge |
| `openg7-model-gateway` | Optional access to AI models for non-critical analysis |
| `openg7-ai-policy-engine` | Governance of future assisted or automated actions |
| `openg7-ai-evals` | Evaluation of AI-assisted diagnostic capabilities |

### From software engines to physical machines

A future physical demonstrator could expose a digital representation of its identity, health, measured power, energy stored, temperature, operating conditions and observations.

A supervisory interface inspired by the OpenG7 intelligent engine room could use that representation to distinguish measured, estimated, simulated, stale and unknown states. Requested commands must be distinguished from confirmed physical outcomes.

Local control and safety must remain independent of the supervisory interface. No remote actuation, IoT platform or digital twin implementation is part of the current phase.

## 9. Repository organization

The following is the intended repository structure. It is a documentation-first layout; directory names do not imply implemented systems or validated hardware.

```text
openg7-bioenergy-lab/
├── README.md
├── AGENTS.md                     # Instructions for future development agents
├── CONTRIBUTING.md               # Research and contribution conventions
├── SECURITY.md                   # Security reporting and scope
├── ROADMAP.md                    # Research phases
├── CHANGELOG.md                  # Documented project evolution
├── assets/
│   ├── branding/                 # Cover and visual identity
│   └── diagrams/                 # Conceptual illustrations
├── docs/
│   ├── vision.md
│   ├── project-status.md         # Resume the project here
│   ├── open-questions.md
│   ├── architecture/
│   ├── decisions/                # Architectural decision records
│   └── references/               # Verified scientific references
├── research/
│   ├── biomimicry/
│   ├── energy-conversion/
│   ├── energy-storage/
│   └── control-systems/
├── prototypes/
│   └── bioenergy-core-v1/
├── hardware/                     # Future designs and specifications
├── firmware/                     # Future embedded control
├── simulation/                   # Future models and datasets
├── telemetry/                    # Measurement and event contracts
├── safety/                       # Risk assessments and protection strategy
├── experiments/                  # Protocols, observations and results
└── tests/                        # Future validation suites
```

For future contributors and agents, the intended starting points are `AGENTS.md`, `docs/project-status.md`, `docs/open-questions.md` and `ROADMAP.md` once those files are established.

## 10. Research roadmap

| Phase | Objective | Status |
| --- | --- | --- |
| 0 | Establish vision, repository structure, hypotheses, safety foundations and research documentation. | Current |
| 1 | Review scientific literature and compare energy sources, conversion mechanisms and candidate components. | Planned |
| 2 | Model energy flows, losses and local control behavior. | Planned |
| 3 | Design and build a reviewed, instrumented low-voltage demonstrator. | Planned |
| 4 | Validate conversion, storage, stability, measurement uncertainty and protections. | Planned |
| 5 | Evaluate embedded regulation, fault handling and instrumentation autonomy. | Planned |
| 6 | Investigate connected supervision and optional OpenG7 integration. | Planned |

Progression depends on evidence, available resources and appropriate safety review, not artificial deadlines.

## 11. How to resume the project

The next research milestone, after the documentation foundation is complete, is to select a reproducible external energy input and define the simplest measurable conversion experiment.

Before committing to hardware or firmware:

1. Review the founding vision, current status and open questions.
2. Establish a verified reference bibliography.
3. Compare at least a simple rotary and a candidate oscillating architecture against a conventional baseline.
4. Define the input, test load, energy boundary, instrumentation and acceptance criteria.
5. Review hazards, protections and component compatibility.
6. Record the selected approach, assumptions and reasons in the decision log.

The first successful milestone should be a reproducible measurement of energy conversion under a defined load — not a claim of novel technology or full energy autonomy.

## 12. Scientific integrity and contributions

Research contributions should distinguish established scientific principles, proposed designs, untested hypotheses, simulations and measured results.

Experimental reports should retain protocols, raw observations, calibration information, uncertainties, anomalies, negative results and interpretations. Significant scientific claims should be supported by verifiable references or clearly identified as hypotheses.

The foundational concept is documented here; a verified bibliography and detailed experimental protocols are planned work. No performance estimates, purchases, component selections or experimental outcomes are claimed in this README.

Contributions may include literature review, engineering analysis, simulation design, measurement methodology, safety review and documentation. Review the repository's contribution and agent instructions when available. Do not submit secrets, unsafe construction instructions presented as validated, or fabricated measurements.

## 13. License and intellectual property

The licensing strategy for software, firmware, hardware designs, documentation and experimental data remains to be determined. No open-source or open-hardware license is granted by this README. Contributions and reuse must respect the applicable rights and any license explicitly adopted by the project.

## Résumé en français

OpenG7 BioEnergy Lab explore comment l’automatisme cardiaque et les mécanismes de régulation du vivant peuvent inspirer des machines physiques intelligentes capables de convertir une énergie externe, de la réguler, de la stocker et de communiquer leur état.

Le premier programme de recherche, **BioEnergy Core V1 — Digital Sinus Node**, vise à étudier un démonstrateur basse tension doté d’un contrôle local et d’une instrumentation énergétique. L’autonomie de commande ne doit jamais être confondue avec une production d’énergie sans source externe.

Le projet est actuellement au stade de la fondation documentaire. Aucun prototype n’a été validé et les choix de matériel, de source énergétique, de licence et d’architecture définitive restent ouverts.

---

**Observe nature. Formulate hypotheses. Experiment safely. Preserve evidence. Build useful capabilities.**

**OpenG7 BioEnergy Lab** — *From digital intelligence to physical intelligence.*