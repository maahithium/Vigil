# VIGIL — Autonomous astronaut health monitoring

**NASA Space Apps Challenge | Aerospace engineering and software prototype**

[Live simulation](https://maahithium.github.io/maahithium/vigil/) · [Build and tests](https://github.com/maahithium/Vigil/actions/workflows/verify.yml)

[Maahith Malhotra — engineering portfolio](https://github.com/maahithium)

VIGIL explores how a crew could interpret physiological and environmental telemetry during deep-space missions, where communication delays prevent immediate support from Earth. It is an interactive simulation, not a deployed clinical system or certified medical device. The briefing assistant uses scripted responses locally; it does not send telemetry or questions to an AI service.

## Engineering highlights

- **Telemetry modelling:** typed baseline references, health measurements, sensor freshness and mission scenarios.
- **Statistical analysis:** personalised z-scores, acceptable measurement ranges and direction-aware severity classification.
- **Multi-signal detection:** combines environmental CO₂ readings with sleep, reaction time and heart-rate variability to flag simulated risk.
- **Cognitive assessment:** interactive psychomotor vigilance testing, including reaction-time distributions, lapses and false starts.
- **Decision support:** scenario-specific explanations, procedural checklists and simulated reassessment.
- **Verification:** unit tests for mathematical calculations, missing readings, severity classification, cognitive assessments and multi-signal detection.

## Architecture

```mermaid
flowchart LR
    A[Synthetic mission telemetry] --> B[Typed baseline and scenario data]
    B --> C[Statistical and rule-based analysis]
    C --> D[Dashboard and explanations]
    D --> E[Simulated intervention]
    E --> F[Reassessment and feedback]
```

| Component | Implementation |
|---|---|
| Application state | [App.tsx](src/App.tsx) |
| Telemetry models | [health.ts](src/types/health.ts) |
| Mission scenarios | [scenarioData.ts](src/data/scenarioData.ts) |
| Analysis engine | [mathAndBaselines.ts](src/utils/mathAndBaselines.ts) |
| Unit tests | [mathAndBaselines.test.ts](src/utils/mathAndBaselines.test.ts) |
| Visual interface | [components](src/components/) |

## Demonstration

Start with the cabin CO₂ and cognitive-fatigue scenario. Inspect the synthetic readings, explore the contributing signals and follow the simulated intervention and reassessment. Other scenarios include nominal cruise, solar radiation, cardiovascular deconditioning, sensor dropout and immune-related changes.

## Technical approach

The baseline comparison uses the standard score

$$z = (x - \mu)/\sigma$$

where the observed measurement is compared with a simulated individual's baseline mean and standard deviation. The implementation distinguishes advisory deviations from out-of-range measurements, and handles missing individual measurements explicitly. These are illustrative prototype rules, not clinically validated thresholds.

## Technology

React, TypeScript, Vite, Tailwind CSS, Lucide React, Node.js test runner and tsx.

## Run locally

Use a maintained Node.js LTS release compatible with the Vite version in package.json.

```sh
git clone https://github.com/maahithium/Vigil.git
cd Vigil
npm ci
npm run dev
```

Open the local URL printed by Vite (the development script specifies port 3000).

```sh
npm run test
npm run lint
npm run build
```

The repository contains automated tests; test and build results should be verified in the target environment before deployment.

## Scope and limitations

- All mission scenarios and physiological data are synthetic.
- The project is a team engineering prototype; it is not affiliated with or endorsed by NASA beyond its stated challenge context.
- The numerical rules are illustrative and have not been independently validated for flight or clinical use.
- Do not use this software for medical decisions or real spacecraft operations.
- See [SECURITY.md](SECURITY.md) for credential handling guidance.

## Licence

[MIT](LICENSE).

### Reliability review (December 2026)

The committed dependency lock is verified with npm ci. Additional regression checks cover invalid statistical references, unknown freshness, non-finite comparisons and unavailable secondary signals. These checks protect the simulation's numerical and reporting contracts; they do not establish clinical thresholds or safety for operational use.
