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

1. **Plan.** Work starts as a ticket in the Web Synth Wizard (`WSYN`) team in Linear, through the owner's shared `plan-tickets` skill. Write no code until the owner approves the ticket. A fix the owner asks for directly in chat needs no ticket. Each drafted ticket, once saved to Backlog, goes through two checks, in this order (`docs/definition-of-ready.md`):
   1. The shared `small-change` check, on the saved title and description. If it says `small`, the ticket meets the short checklist and gets the stamp comment, and the junior engineer review is skipped.
   2. Otherwise, a fresh shared `junior-engineer` agent, again after every revision, until it says Ready.
2. **Build, check and review.** The shared `deliver-ticket` skill takes one ready ticket to an open pull request, with the shared `stickler` agent as reviewer.
3. **Merge.** Only the owner merges into `main`. The one exception is small Dependabot updates, which GitHub merges once the checks pass (`docs/adr/0002-dependabot-auto-merge.md`).

Commit, push and open a pull request only when the owner asks. Asking for a ticket to be delivered is that ask.

### Ready means, for the synth

`docs/definition-of-ready.md` holds what a ticket must hold before it is built: the `plan-tickets` list, the synth's own rules, and the short path for small changes.

The pull request for a sound change gives the measured levels.

### Done means

- `npm run lint` leaves no file changed, and `npm run type-check`, `npm run test:unit -- --run` and `npm run build` pass.
- A change to the audio graph or a control was heard and measured with the `verify` skill.
- A changed screen was looked at in a browser at phone and desktop width.
- A decision that is costly to undo has a record in `docs/adr/`.
- The report says which checks ran, and what was not checked.

### Review

The shared `stickler` agent reads this section. Its words map to this project's tickets: each line under "Done when" is an acceptance criterion, "Why" holds the requirements, and "Not doing" is what is out of scope.

Run every command, unless the diff changes only words in Markdown. Then run none.

- `npm run type-check`, `npm run test:unit -- --run` and `npm run build-only`, at the same time.
- `npm run lint` on its own, then `git status --porcelain`. Lint fixes files in place, so a file it changed means the work was not linted, and is a finding.

Extra checks:

- A change to the audio graph or a control: drive the built app as the `verify` skill says, and measure the sound.
- A changed screen: look at screenshots at both **Widths**.
- Envelope times stay in milliseconds outside `useEnvelope.ts`, as "Envelope Values" says.
- No private detail is in the diff, as "Private details" says.
- Anything that sends data out of the browser sends only the fields the ticket names, to the place it names.
- If the ticket cannot be read, stop and say so. Do not judge the work without it.

List, but do not judge: a line only the live site can show.

### Private details

This repository is public, and so is everything in its tickets' pull requests. Keep out: private email addresses, phone numbers and home addresses, keys and tokens (an analytics site key that the browser must see is the one exception), hostnames of private machines, local paths and vault paths, colleagues' names, and any usage figure from the analytics dashboard.

### Notes

Plans, research and lessons go in the project's Obsidian vault, through the owner's shared `obsidian-vault`, `log-improvement` and `retrospective` skills. Decisions go in `docs/adr/`. `CLAUDE.local.md`, which Git ignores, says where the vault is.

That vault is the only one this project may open. Never read, search or change another project's vault; ask the owner to bring over what is needed.

Global skills name no project. A rule starts here, and moves to them only when a second project needs it too and the owner says yes.

## Shared skills

The owner's shared skills and the `stickler` and `junior-engineer` agents live in `~/.claude`, outside this repository, and serve every project. They read this project's facts from this table. Record `docs/adr/0003-shared-skills-and-scoped-access.md` has the reasoning.

| Fact | Here |
| --- | --- |
| **Linear team** | `WSYN` (Web Synth Wizard), and no other team |
| **New issues** | The `plan-tickets` skill, in its ticket layout. Create one in Backlog only after the owner approves the draft. It moves to Todo once it is ready and the owner approves it |
| **Planning skill** | `plan-tickets` |
| **Definition of ready** | `docs/definition-of-ready.md` |
| **Small changes** | "Small changes" in `docs/definition-of-ready.md`: the small-change checklist and the stamp |
| **TypeSafe key** | `TYPESAFE_API_KEY` in `~/.claude/.env`, the owner's shared file. This repository keeps no copy |
| **Audience** | Someone playing with the synth, the owner reading usage numbers, or an engineer reading the code |
| **Branch names** | `wsyn-<number>-<short-name>`. A cloud session that names its own branch uses that one, and names the ticket in the pull request |
| **Install** | `npm ci` |
| **Wording only** | A diff that changes nothing but words on the page or in Markdown |
| **After a merge** | Amplify deploys `main`. Confirm the live site shows the change. A ticket that changes nothing there needs no look |
| **Work log** | The ticket comments `deliver-ticket` writes: what blocked or changed the work, a failed Stickler round, and the pull request opening |
| **Process files** | `CLAUDE.md`, `docs/adr/`, `docs/definition-of-ready.md`, `.claude/`, `.mcp.json`, `.github/` |
| **Decisions folder** | `docs/adr/` |
| **Pull request base** | `main` |
| **Review folder** | `tmp/review/<issue id>/` in the main checkout, which Git ignores |
| **Review page** | None |
| **Seeded server** | `npm run dev`, which prints its URL. There is no seed data and no sign-in: a new browser profile starts with no saved presets |
| **End-to-end tests** | None. Playwright is not a dependency, so `create-screenshot-gallery` and `record-video-walkthrough` stop and say so |
| **Widths** | Phone 390 by 844, laptop 1280 by 800 |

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
- `.claude/` — The project's own `verify` skill and the settings that refuse merges into `main`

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
