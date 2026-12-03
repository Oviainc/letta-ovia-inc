## Ovia Inc Letta fork

Picture note: this repository holds no image files of its own in its tree, so no picture is shown here. No unrelated or invented image was uploaded to fill the slot.

This repository is a fork of [letta-ai/letta](https://github.com/letta-ai/letta), held in the Ovia Inc collection for evaluation. Modifications by Ovia Inc: this header (Ovia section, Story, and reference note), first added in short form on November 10, 2026 and expanded to the full standard on December 3, 2026. Upstream code and content are otherwise unchanged from the fork point, except where a later commit says so. All credit for the project belongs to the upstream authors and contributors; the licence is Apache-2.0, as recorded in the upstream repository.

### What this is

Letta is a platform for stateful agents: agents with advanced memory that can learn and improve over time. It grew out of the MemGPT line of work on giving models an operating system style memory hierarchy. The current upstream README records a change of shape: active development now centres on the letta-code repository, which carries the agent harness, the interactive terminal interface, the App Server, channels, and the runtime, while this repository carries the project entry point, the getting started path through the Letta Code tool and the Agent SDK, and the historical source on its archive branch.

### Story

Letta began in October 2023 as the home of MemGPT, and the core idea has stayed constant through the rename: an agent should carry state across sessions, with memory managed as a hierarchy rather than pasted into a prompt each time. We forked letta-ai/letta on November 10, 2026 and hold it on the memory shelf. Letta and Mem0 mark the two poles of agent memory: a platform that makes the agent itself stateful, against a layer added underneath any agent. Holding both keeps the comparison honest when a build has to choose. The fork snapshot stands at the current upstream main, and the upstream move of active source to letta-code is part of what we evaluate: where the platform line goes next, and what this repository remains responsible for.

### What we evaluate

- Memory hierarchy in practice: how state is stored, recalled, and carried across sessions, against the memory layer approach held beside it on the shelf.
- Self improvement claims in practice: what changes as an agent runs, what evidence a run leaves, and how a team would review that change.
- Platform shape: the App Server and the Agent SDK as build surfaces, and the channels route for reaching agents outside a terminal.
- The letta-code transition: what moved, what stayed in this repository, and what that split means for a build that starts from this fork point.
- Fit with AI agents, context engineering, BI and data, and virtual production work where an agent has to remember prior work instead of restarting from zero.

### OVIA en français

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines. Letta est une plateforme pour des agents avec état : des agents dotés d'une mémoire avancée qui peuvent apprendre et s'améliorer avec le temps, issue des travaux MemGPT sur une hiérarchie de mémoire de style système d'exploitation. Nous évaluons Letta sur l'étagère mémoire, comme le pôle plateforme de la mémoire des agents, en regard de la couche mémoire tenue à côté. Le développement actif en amont se concentre maintenant sur le dépôt letta-code, point que cette évaluation suit de près. Le crédit du projet revient aux auteurs en amont et la licence Apache-2.0 est préservée.

### OVIA en español

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio. Letta es una plataforma para agentes con estado: agentes con memoria avanzada que pueden aprender y mejorar con el tiempo, surgida de la línea MemGPT sobre una jerarquía de memoria de estilo sistema operativo. Evaluamos Letta en el estante de memoria, como el polo plataforma de la memoria de agentes, frente a la capa de memoria que se guarda al lado. El desarrollo activo original se concentra ahora en el repositorio letta-code, punto que esta evaluación sigue de cerca. El crédito del proyecto corresponde a los autores originales y se conserva la licencia Apache-2.0.

### Modifications and sync

Ovia modifications are documentation only: this header, expanded on December 3, 2026 from the short fork note that stood here before. Sync status on December 3, 2026: ahead by 1 documentation commit and behind upstream by 0 commits, verified by cross repository compare. The fork point is still the current upstream main, so no sync was needed in this pass.

---

# Letta

Build stateful agents with memory that can learn and improve over time.

Letta (f.k.a. MemGPT) is actively developed. The current source code lives in [`letta-ai/letta-code`](https://github.com/letta-ai/letta-code), which includes the agent harness, interactive terminal UI, App Server, channels, and the runtime used by the desktop and web apps.

## Get started

Install Letta from npm:

```bash
npm install -g @letta-ai/letta-code
```

Launch the interactive terminal UI:

```bash
letta
```

Run the App Server for local or self-hosted agents:

```bash
letta server
```

You can also use Letta through:

- [chat.letta.com](https://chat.letta.com) in your browser, including on mobile
- [Slack, Telegram, Discord, and custom channels](https://docs.letta.com/letta-code/channels)
- the [Letta Agent SDK](https://docs.letta.com/letta-agent-sdk/overview) for building agents into TypeScript applications
- [Letta Cloud](https://github.com/letta-ai/letta-code#letta-cloud) for keeping agent memory, identity, and conversations available across computers

See the [Letta documentation](https://docs.letta.com) for current installation, development, and deployment instructions.

## Historical source

The [`archive`](https://github.com/letta-ai/letta/tree/archive) branch contains the retired Letta V1 API server. Existing tags and releases remain available for reproducibility, but active projects should use the [current source](https://github.com/letta-ai/letta-code).
