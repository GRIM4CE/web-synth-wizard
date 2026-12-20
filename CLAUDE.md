# CLAUDE.md

## Project Overview

Web Synth Wizard is a browser-based synthesizer built with Vue 3 and the Web Audio API. It features a 16-step sequencer, VCO (oscillator), VCF (filter), and VCA (amplifier) modules modeled after classic analog synths.

## Tech Stack

- **Framework:** Vue 3 (Composition API) + TypeScript
- **Build:** Vite 5
- **Styling:** SCSS with responsive mixins
- **Testing:** Vitest + Vue Test Utils (jsdom)
- **Linting:** ESLint + Prettier
- **Deployment:** AWS Amplify

## Commands

```bash
npm run dev          # Start dev server on port 4000
npm run build        # Type-check + production build
npm run test:unit    # Run tests in watch mode
npm run test:unit -- --run  # Single test run
npm run type-check   # Vue + TypeScript type checking
npm run lint         # ESLint with auto-fix
npm run format       # Prettier formatting
```

## How work moves

Record `docs/adr/0001-ticketed-agent-workflow.md` has the reasoning.

1. **Plan.** Work starts as a ticket in the Web Synth Wizard (`WSYN`) team in Linear, through the `plan-tickets` skill. Write no code until the owner approves the ticket. A fix the owner asks for directly in chat needs no ticket.
2. **Build, check and review.** The `deliver-ticket` skill takes one ready ticket to an open pull request, with the `stickler` agent as reviewer.
3. **Merge.** Only the owner merges into `main`. The one exception is small Dependabot updates, which GitHub merges once the checks pass (`docs/adr/0002-dependabot-auto-merge.md`).

Commit, push and open a pull request only when the owner asks. Asking for a ticket to be delivered is that ask.

### Done means

- `npm run lint` leaves no file changed, and `npm run type-check`, `npm run test:unit -- --run` and `npm run build` pass.
- A change to the audio graph or a control was heard and measured with the `verify` skill.
- A changed screen was looked at in a browser at phone and desktop width.
- A decision that is costly to undo has a record in `docs/adr/`.
- The report says which checks ran, and what was not checked.

### Private details

This repository is public, and so is everything in its tickets' pull requests. Keep out: private email addresses, phone numbers and home addresses, keys and tokens (an analytics site key that the browser must see is the one exception), hostnames of private machines, local paths and vault paths, colleagues' names, and any usage figure from the analytics dashboard.

### Notes

Plans, research and lessons go in the project's Obsidian vault, through the owner's global `obsidian-vault` and `log-improvement` skills and this project's own `retrospective` skill. Decisions go in `docs/adr/`. `CLAUDE.local.md`, which Git ignores, says where the vault is.

That vault is the only one this project may open. Never read, search or change another project's vault; ask the owner to bring over what is needed.

Global skills name no project. A rule starts here, and moves to them only when a second project needs it too and the owner says yes.

## Architecture

### Audio Graph

```
OscillatorNode (VCO 1, + optional detuned VCO 2/3) → GainNode (VCA) → tremolo →
BiquadFilterNode (VCF) → FX chain (delay / reverb / compressor, user-orderable) →
master out → AudioContext.destination
```

### Key Directories

- `src/composables/` — Core audio logic (singleton state via module-level refs)
  - `useAudioContext.ts` — Public API aggregating all composables
  - `useAudioContextManager.ts` — AudioContext, GainNode, FilterNode initialization and shared state
  - `useSequencer.ts` — 16-step sequencer with setTimeout-based scheduling
  - `useVCO.ts` — Oscillator creation and note quantization
  - `usePhysicalVoice.ts` — physical modeling AudioWorklet, the VCO's "voice" engine: three Rings-style resonator models (inharmonic Karplus-Strong string, sympathetic strings, modal filter bank)
  - `useEnvelope.ts` — ADSR envelope generators for VCA and VCF
  - `useRecorder.ts` — WAV export: AudioWorklet tap on the master output, encoded via `src/utils/wavEncoder.ts`
- `src/components/` — Vue components for each synth module
- `src/types/` — TypeScript type definitions
- `src/utils/` — Musical note config and helper functions
- `docs/adr/` — Decision records, indexed in `docs/adr/README.md`
- `.claude/` — The workflow's skills (`plan-tickets`, `deliver-ticket`, `retrospective`, `verify`), the `stickler` review agent, and the settings that refuse merges into `main`

### State Pattern

All audio state is declared at module scope in `useAudioContextManager.ts` (singleton). Composables return Vue refs that are shared across all components importing `useAudioContext()`.

### Envelope Values

ADSR envelope timing parameters (`attack`, `decay`, `release`) are stored in **milliseconds** everywhere: type definitions (`src/types/index.d.ts`), default values (`useAudioContextManager.ts`), and UI slider ranges. They must be divided by 1000 to convert to seconds before passing to Web Audio API scheduling methods (`setValueAtTime`, `exponentialRampToValueAtTime`). This conversion happens in `useEnvelope.ts`.

## Code Style

- No semicolons
- Single quotes
- 2-space indentation
- 100-char line width
- No trailing commas
- Vue Composition API with `<script setup>` pattern

## Pull Requests

Always create PRs as **ready for review** (not draft). Every PR targets `main` and must pass the `check` job in `.github/workflows/ci.yml`.

## Browser Support

Targets Firefox for best Web Audio API compatibility. Requires `AudioContext` support.
