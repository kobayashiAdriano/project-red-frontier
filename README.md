# Project Red Frontier

**A strictly first-person multiplayer survival game on a failed rural-utopia island, built on Unreal Engine 5.8 with a modular C++ plugin ecosystem.**

> **Please read this manifesto through to the end.** It explains what the project is, why it exists, how it is being built, and where it is heading. The source code stays private on purpose. This page describes the vision, the scope and the architecture at a high level only.

## What it is

Project Red Frontier is a multiplayer survival game played entirely in first person. It takes place on a rural island that was once meant to be a self-sufficient utopia and failed. A few of the original settlers remain. Outsiders have arrived since: invaders, bandits and traffickers who set up improvised operation rooms and warehouses to take the island for themselves.

The setting mixes a modern country feel, with farms, horses, brawls and shootouts, with simple masonry monuments left over from the utopian past and rough, makeshift structures put up by the invaders. There is no advanced technology. Food matters more than bullets. Farming, gathering and keeping yourself fed sit at the center of the survival loop, and combat grows out of scarcity and territory.

Alongside the open survival world, the game includes tactical PvP arena modes inspired by classic competitive shooters, with dedicated arenas and maps in that style planned as part of production.

The performance target is ambitious: keep the game as smooth and as beautiful as possible with up to **350 concurrent players** online.

## Why it is being built

Most survival games lean on either pure combat or pure crafting. Red Frontier puts food, land and community at the center, inside a setting that survival games rarely use: a rural, country-flavored world with a utopian backstory that collapsed. The goal is a world that feels lived in and contested, where building a base, tending crops and defending territory matter as much as winning a fight.

The technical goal matters just as much. A dense, player-built world with hundreds of players, persistent structures, resources, weather and combat puts heavy pressure on the server and the client. The project treats performance as a design requirement from the start, not something to fix at the end.

## How it is being built

I am a solo developer. I design the game and direct the work, and I build it by orchestrating AI coding and engineering workflows, with Grok as the coordinator and strong coding models doing the hands-on implementation under my direction.

The work is split into parallel fronts, such as gameplay systems, world generation, UI polish and performance. Each front is handled by an agent or command-line coding tool, and the results are reviewed and tested one after another, always watching frame rate and performance. The guiding rule is to refine and polish what already exists rather than rebuild it.

The codebase is organized as a set of modular C++ plugins on Unreal Engine 5.8. Each plugin owns one area of the game, which keeps systems separable, testable and easier to evolve.

## Core features and system scope

A recent full audit of the plugin ecosystem mapped ten C++ plugins. At a high level, they cover:

- **Procedural world generation.** Deterministic generation of terrain, mountains, rivers and hydrology, biomes, vegetation, monuments and resources, applied to the engine landscape and water systems, with persistent caching, editor preview and diagnostics, and a large suite of automated tests. This is the largest system in the project.
- **Modular base building.** Socket-based snapping of building pieces, placement and collision validation, build previews, instanced rendering for large numbers of pieces, server-authoritative placement and multiplayer replication. It includes territory claims with privileges and upkeep, structural stability and collapse, raids, farming plots, and a radial building menu.
- **Multiplayer inventory.** Stackable and unique items, equipment and protective gear, crafting, perishable items, storage containers, loot and death bags, quick slots, client-side responsiveness, and inventory interfaces.
- **Resource gathering.** Harvesting resources from the world, progressive damage to resource nodes, tool checks, loot drops, processing of animal carcasses, respawning of resources, and compact replication of depleted resources.
- **Interaction.** Detection and prioritization of interactive objects, client-server interaction handling, tool handling, data-driven configuration, and interaction UI.
- **Integration layer.** A shared layer that connects building, gathering, interaction and inventory so resources move consistently between them.
- **Visibility and performance management.** A spatial grid that tracks actors and moving objects and drives hiding and revealing of objects to cut client-side work in dense areas.
- **Weather and time.** A calendar with day and night, seasons and a lunar cycle, moving localized storms, temperature, humidity, visibility and per-biome effects, simulated with server authority and replicated to players, with a visual sky and weather integration.
- **Tactical PvP arenas.** Server-authoritative arena matches with four game modes, bomb plant and defuse, a per-match economy, weapon purchasing through cards with rarities and modifiers, utility items, spawn protection, team balancing, a scoreboard and match UI.
- **Hosting and networking.** Player-hosted listen servers, direct connection, host capacity telemetry and recommendations, graphics presets, and a diagnostics overlay.

Other parts of the game in active polish include the player-facing economy, such as the market and auction-house interface.

## Current direction

The game is in active development. The core systems exist and work inside the game at different levels of maturity, and the current phase is polish: improving what is already built, tightening multiplayer replication and persistence, improving the interface, and pushing performance toward the 350-player target. Production of tactical arenas and competitive-style maps is the next major content push.

The same plugin ecosystem is also being evaluated as a possible future asset-store product line, which is one reason the plugins are kept modular.

---

If you are reviewing this for the **Grok for Builders** selection or would like deeper technical details, private repository walkthroughs, or live demos, please reach out via the email on my application (or DM `@KMassaharo` on X).
