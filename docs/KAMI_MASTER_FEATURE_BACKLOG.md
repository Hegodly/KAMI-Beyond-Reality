# KAMI — Beyond Reality: master feature backlog

Recovered November 26, 2026 from the original November 1 feature catalog, November 3 UI blueprint and later KAMI discussions. This is a requirements archive for the actual Windows UE5 / DX12 viewer, not a development shell or a claim of working code. The old catalog's integration statuses do not carry over to UE5. Checkboxes represent requirements to reconcile and verify, not proof that each item is absent.

## Implementation principles
- Preserve current successful world rendering, mesh decoding, parent registration, terrain, network transport and asset caches. Fix remaining furniture, sculpt maps, UV/texture assignment, transparency and PBR fidelity.
- Use native UE5 / DX12 paths. No OpenGL or old Black Dragon UI; honor applicable upstream licenses and required attribution.
- Keep rendering effects optional and reversible; measure actual rendered FPS separately from generated FPS. Aim for approximately 100 FPS where practical, GPU-heavy workloads and a roughly 500 MB installation, subject to hardware and engine constraints; not guarantees.
- Baseline target: Windows, RTX 5070-class GPU, 1440p default with optional 4K/8K; validate on additional GPUs. No 12K live mode.
- No built-in GShade/MXAO, bloom, legacy avatar lighting or retired native color grading. Historical entries that conflict with these decisions are retained below for traceability only, not implementation.
- Use verified in-world results, source/build tests, and untested status separately. Release decisions belong to the project owner.

## Original 121-entry catalog

### Interface & setup

- [ ] KAMI-001 — Fire Garden identity
- [ ] KAMI-002 — Workspaces tool hub
- [ ] KAMI-003 — Workspaces upper menu
- [ ] KAMI-004 — Four-edge control dock
- [ ] KAMI-005 — Control Deck preferences
- [ ] KAMI-006 — Graphics tab overhaul
- [ ] KAMI-007 — Larger window hit targets
- [ ] KAMI-008 — Live graphics preview
- [ ] KAMI-009 — Personal login music chooser
- [ ] KAMI-010 — Portable native feature packaging

### Graphics & materials

- [ ] KAMI-011 — Five distinct quality presets
- [ ] KAMI-012 — True 1440p world buffers
- [ ] KAMI-013 — Visible 4K / 8K rendering
- [ ] KAMI-014 — First-run GPU resolution selection
- [ ] KAMI-015 — World-buffer readout and fallback
- [ ] KAMI-016 — True PBR-off material route
- [ ] KAMI-017 — PBR preference restoration
- [ ] KAMI-018 — Neutral base image
- [ ] KAMI-019 — Neutral rendering fast path
- [ ] KAMI-020 — AO / HBAO controls
- [ ] KAMI-021 — Screen-space reflection controls
- [ ] KAMI-022 — Reflection-probe quality controls
- [ ] KAMI-023 — Native shadow filtering controls
- [ ] KAMI-024 — Preset-aware SMAA selection
- [ ] KAMI-025 — PBR near-field color bounce
- [ ] KAMI-026 — Dark Cinematic material response
- [ ] KAMI-027 — ALIVE adaptive response
- [ ] KAMI-028 — ALIVE frame-budget governor
- [ ] KAMI-029 — ALIVE material inspector
- [ ] KAMI-030 — ALIVE polished-metal profile
- [ ] KAMI-031 — ALIVE gemstone profile
- [ ] KAMI-032 — ALIVE living-skin profile
- [ ] KAMI-033 — ALIVE living-eyes profile
- [ ] KAMI-034 — ALIVE fabric / leather profiles
- [ ] KAMI-035 — ALIVE avatar skin / eye switches
- [ ] KAMI-036 — ALIVE local overrides
- [ ] KAMI-037 — Optional KAMI-FX shader pack

### Performance

- [ ] KAMI-038 — Reversible Performance Mode
- [ ] KAMI-039 — Smart auto-tuning
- [ ] KAMI-040 — Potato mode
- [ ] KAMI-041 — Crowd mode
- [ ] KAMI-042 — Automatic crowd detection
- [ ] KAMI-043 — Protect own avatar detail
- [ ] KAMI-044 — Distant-avatar budgets
- [ ] KAMI-045 — Adaptive shadow budget
- [ ] KAMI-046 — Adaptive reflection budget
- [ ] KAMI-047 — Adaptive particle budget
- [ ] KAMI-048 — Adaptive draw distance
- [ ] KAMI-049 — Smart texture / VRAM budget
- [ ] KAMI-050 — Background FPS setting
- [ ] KAMI-051 — 30-second scene benchmark
- [ ] KAMI-052 — Quality-locked benchmark tool
- [ ] KAMI-053 — Native hardware monitor
- [ ] KAMI-054 — Render Doctor
- [ ] KAMI-055 — Smart World budgets
- [ ] KAMI-056 — Graphics mode conflict handling
- [ ] KAMI-057 — GPU shader-cache control

### Avatars & movement

- [ ] KAMI-058 — Avatar Quality + FPS
- [ ] KAMI-059 — Friends-only avatar visibility
- [ ] KAMI-060 — Smart physics quality tiers
- [ ] KAMI-061 — Own-avatar physics priority
- [ ] KAMI-062 — Physics timestep stabilizer
- [ ] KAMI-063 — Offscreen physics reduction
- [ ] KAMI-064 — Physics near-distance control
- [ ] KAMI-065 — Physics performance monitor
- [ ] KAMI-066 — Wearable-physics diagnostics
- [ ] KAMI-067 — Follow Avatar
- [ ] KAMI-068 — Stop Following actions
- [ ] KAMI-069 — WASD walking / turning defaults
- [ ] KAMI-070 — Arrow-key movement defaults

### Camera & atmosphere

- [ ] KAMI-071 — Atmosphere mood presets
- [ ] KAMI-072 — Atmosphere intensity / fade
- [ ] KAMI-073 — Restore previous atmosphere
- [ ] KAMI-074 — Dark Cinematic lighting switch
- [ ] KAMI-075 — Cinematic A/B camera path
- [ ] KAMI-076 — Camera self-subject tracking
- [ ] KAMI-077 — Saved graphics profiles
- [ ] KAMI-078 — Region profile recall

### Creator tools

- [ ] KAMI-079 — Creator Studio mesh uploader
- [ ] KAMI-080 — Mesh Audit action
- [ ] KAMI-081 — Named mesh problem reports
- [ ] KAMI-082 — Blocking mesh preflight

### Inventory

- [ ] KAMI-083 — Smart Sort launcher
- [ ] KAMI-084 — Sort inventory by category
- [ ] KAMI-085 — Sort inventory by creator
- [ ] KAMI-086 — Sort inventory by store prefix
- [ ] KAMI-087 — Brand-folder grouping
- [ ] KAMI-088 — Demo Deleter
- [ ] KAMI-089 — Bounded inventory operations

### Messaging

- [ ] KAMI-090 — Kami Messenger native windows
- [ ] KAMI-091 — Session connection status
- [ ] KAMI-092 — Opt-in Kami receipt handshake
- [ ] KAMI-093 — Message-specific receipt matching
- [ ] KAMI-094 — iMessage-style chat bubbles
- [ ] KAMI-095 — Read-status footer
- [ ] KAMI-096 — Open and read notification
- [ ] KAMI-097 — Foreground / viewport receipt gate
- [ ] KAMI-098 — Stale / duplicate receipt protection
- [ ] KAMI-099 — Native messaging continuity

### Audio

- [ ] KAMI-100 — Audio Lab settings area
- [ ] KAMI-101 — Independent microphone mute
- [ ] KAMI-102 — Voice-triggered audio ducking
- [ ] KAMI-103 — World sound distance falloff
- [ ] KAMI-104 — Doppler strength control
- [ ] KAMI-105 — FMOD resampling quality
- [ ] KAMI-106 — Minimize-aware mute behavior
- [ ] KAMI-107 — Native voice-processing controls

### Recovery & safety

- [ ] KAMI-108 — Opt-in session snapshots
- [ ] KAMI-109 — Crash-restart recovery choice
- [ ] KAMI-110 — Optional camera snapshot storage
- [ ] KAMI-111 — Recovery save / restore / discard
- [ ] KAMI-112 — RLV safety foundation
- [ ] KAMI-113 — Emergency RLV block action

### Experimental renderer

- [ ] KAMI-114 — Native optical-flow frame generation
- [ ] KAMI-115 — Frame-generation safety bypasses
- [ ] KAMI-116 — Experimental FSR / XeSS modules
- [ ] KAMI-117 — Experimental DLSS / ray-AO modules
- [ ] KAMI-118 — Embedded DX12 foundation
- [ ] KAMI-119 — DX12 indexed geometry prototype
- [ ] KAMI-120 — Live SL-to-DX12 scene bridge
- [ ] KAMI-121 — Native DX12 scene preview

## Later requests and refinements
### Graphics / performance
- [ ] Complete native DX12 rendering; DLSS, FSR, XeSS, optical flow and frame generation with appropriate SDK support and fallback.
- [ ] Live glTF PBR, legacy material fallback and PBR on/off; correct face textures, alpha modes, normals, metallic/roughness and emissive maps.
- [ ] Volumetric lighting and fog, SSR, HRAO/HBAO, TAA/FXAA/SMAA, tone mapping, soft shadows, reflection probes and optional ray AO.
- [ ] Automatic graphics adjustment, presets, performance/potato/crowd modes, actual render-scale readout, adaptive texture/VRAM and cache budgets, 128 m draw-distance option.
- [ ] KAMI ALIVE material profiles: skin, eyes, polished metals, gemstones, fabric, leather, automatic response, material inspector, intensity, budget governor and saved local overrides. Physically accurate effects require validation.
### Original interface
- [ ] KAMI / Beyond Reality identity and Japanese Fire Garden; original iOS-27-inspired glass visual language without copying Apple assets; Midnight/Frost light and dark themes.
- [ ] Saved login (secure credential storage), World button, evidence-based scene/outfit/login progress percentage, retry/error handling, optional local Resident Evil-style original login music or user-provided audio.
- [ ] Workspaces, customizable four-edge dock, Control Deck, live graphics preview, movable/resizable windows, readable graphics panels, responsive layouts and persisted settings.
- [ ] People/friends/groups/nearby, profiles, avatar picker and inspectors, messages, notifications/history, inventory gallery/tree, outfits/wearables, build/editor tools, maps/minimap, places/search/destinations, EEP environment, marketplace/media browser, help/about.
- [ ] Accessible keyboard navigation, remapping, contrast, adjustable scaling, reduced motion, original icons, animated menus/toasts; preserve security/payment/permission confirmations.
### Avatar and world
- [ ] Actual avatar presence, placement, skeletal rendering, attachments, animations, inventory/outfits, movement and turning; Follow Avatar and Stop Following; Teleport to Avatar; Area Search.
- [ ] Viewer Used indicator only with legitimate, consented disclosure and current SL policy compliance; friends-only rendering, smart physics, own-avatar priority.
- [ ] World map, minimap, landmarks and teleportation; region/parcel scene streaming and recovery.
### KAMI Cinematic Camera 2.0 / Photo Studio
- [ ] Classic, Cinematic, Precision and Director presets (recovered design proposals).
- [ ] Original defaults: FOV 75°, sensitivity 50%, smoothing 15%, follow distance 4 m; collision, auto-recenter and head tracking on; camera shake off.
- [ ] Adaptive tracking, stabilization, roll, smooth transitions, A/B paths, self-subject tracking, saved graphics and region profiles.
- [ ] Photo Studio with high-resolution snapshots, lighting and atmosphere presets, weather integration.
### Creator Studio and inventory
- [ ] Mesh upload with audit/preflight and named diagnostics; material/texture editing, live PBR preview, script editor; preserve upload fees, permissions and SL restrictions.
- [ ] Smart Sort by creator/category/store prefix and bracketed brand names; protected folders, previews, bounded moves and undo-safe confirmations; Demo Deleter; outfits/attachments.
### KAMI Messenger / ALIVE messaging
- [ ] iMessage-inspired original bubbles; sent/delivered/read footer beneath the bubble only when supported by evidence.
- [ ] KAMI-to-KAMI opt-in handshake, open/read indicators, message-specific receipt matching, foreground/viewport gating, stale/duplicate protection. No fabricated delivery or read state.
- [ ] Standard direct/group IM, nearby chat, friends, history, voice and mute/block; privacy controls.
### Audio, recovery and safety
- [ ] Audio Lab: mic mute, ducking, spatial falloff, Doppler, high-quality resampling, minimize mute, voice controls and local soundtrack.
- [ ] Opt-in crash/session snapshots, camera restore, restore/discard, persistent bounded caches, missing object recovery and RLV safety foundation/emergency block (not a complete RLVa implementation).
### KAMI Weather (Aurora-inspired)
- [ ] Independent KamiWeatherSubsystem, local-only clear/rain/snow/storm/fog/wind/aurora modes, adjustable intensity and direction, smooth transitions and restore.
- [ ] Niagara GPU precipitation, splashes, lightning, thunder audio, indoor precipitation suppression, wetness/puddles, snow accumulation, optional footprints/ice.
- [ ] Performance scaling, bounded effects, optional disable, UI panel and Creator/Photo Studio integration. Respect SL environment and current third-party viewer policy; no shared parcel or simulator-state weather changes.
- [ ] See [weather feature request #5](https://github.com/Hegodly/KAMI-Beyond-Reality/issues/5).

## Suggested implementation sequence
1. Complete world rendering, furniture, sculpt geometry, texture accuracy and material fidelity; preserve current working baseline.
2. Avatars, movement, attachments and animation.
3. Inventory, messaging, teleportation and other core SL functionality.
4. Graphics and performance systems.
5. Original Liquid Glass-style UI.
6. ALIVE material profiles.
7. Creator Studio and Photo Studio.
8. Weather system.
9. Advanced camera, audio and recovery.

Sequence is a proposal, not a release restriction. Reconcile historical items with current UE5 source before implementing; do not import obsolete renderer code merely to match catalog entries.

## Acceptance and verification
For each feature record implementation path, dependencies, source/build results, actual in-world test evidence, regressions, and status (planned, partial, source-integrated, tested, verified in-world). Validate login/CAPS/EventQueue, agent and avatar placement, movement/turning, terrain, mesh/sculpt loading, texture/PBR/alpha, FPS/frame times/VRAM and UI. No checkbox may be marked verified solely because a source file exists or a build succeeds.
