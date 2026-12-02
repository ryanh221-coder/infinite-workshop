# The Infinite Workshop | v0.4: Modular Engineering

An incremental invention and production-management browser game. No dependencies or installation required.

[Play on GitHub Pages](https://ryanh221-coder.github.io/infinite-workshop/) if Pages is enabled. To run locally, download the repository ZIP and extract index.html, workshop-expansion.js and workshop-modular.js into the same directory, then open index.html.

## The core loop

Gather or purchase raw materials, design inventions with three independently chosen components, and preview their five functional properties. Each slot has different weights, so the best materials depend on the purpose of the invention. Build, install, sell, or commission working designs. New successful combinations earn insight. Refine raw resources and research new blueprints to unlock powered extraction and automated refinement.

## v0.2: Materials science

Research Materials science after Thermal engineering. Visit the Laboratory and combine two samples with one of three processing techniques: thermal treatment, compression, or layer bonding. Research notes contain clues. Successful experiments unlock new materials and repeatable production recipes; six materials can be discovered, with later materials requiring earlier discoveries and core technologies. New discoveries award insight. Research Metrology to calibrate powered machines in the Production workspace, trading specialization for cost: speed, extra output, or reduced power draw.

## v0.3: Industrial workshop

Research Production planning after Mechanical automation. Set per-machine stock targets, review estimated material balances per minute, and save viable designs at the Design bench. Queue saved plans; construction waits for available inputs and credits. Systems engineering adds repeating construction, and Industrial logistics expands queue capacity from five to twenty. A finished batch may slightly exceed a stock target. Stop repeat production if you need to preserve materials or funds.

Complete five one-time engineering projects by delivering stored (not installed) inventions that meet performance specifications along with material stockpiles. Rewards improve extraction, refining, construction cost, power capacity, and commission revenue. Projects take the lowest-quality eligible stored inventions first.

## v0.4: Modular engineering

Research Modular engineering after Precision machining. The Components workspace contains three areas:

- **Component shop:** Machine an individual part for a specific invention and slot from one material and 3 credits (5 seconds). Assemble three compatible recovered parts into a new invention for the normal construction credit cost, without consuming fresh raw materials. Reclaim spare parts into raw materials.
- **Machine inspector:** Preview all five property changes before replacing an individual component for 5 credits. The replacement must meet the invention's functional thresholds. The original component is returned to storage. Novel successful combinations register patents. Disassemble uninstalled inventions into three reusable parts; fitted modules return to storage.
- **Module foundry:** Research Standardized interfaces after Electromagnetism to unlock an initial socket on generators, extractors and fabricators. Research Advanced module design after Advanced fabrication for a second socket and five additional module types. Modules cost materials and credits to manufacture and can be removed freely or installed for 5 credits. Identical module types cannot occupy two sockets on the same machine.

Eight functional modules: low-friction bearing (25% shorter cycles), reduction gearbox (40% shorter cycles, +1 power draw), power regulator (-1 draw), reinforced winding (+2 generation), precision governor (15% shorter cycles, -1 draw), pulse accelerator (50% shorter cycles, +2 draw), capacitor bank (+4 generation), adaptive manifold (20% shorter cycles). Cycle modifiers multiply and are rounded to whole seconds with a two-second minimum; power consumption has a minimum of one for powered production machines. Existing calibration effects continue to apply. Power protection switches off machines when supply is insufficient.

Module effects apply to production estimates and online/offline simulation. Component and module fabrication share a separate single-job station. Reusable parts are typed to a specific blueprint and slot; modules can move between compatible machine types. Standard construction and saved production plans remain available.

## Current content

17 materials, 7 invention types, 14 technologies (6 core, 5 specialist and 3 modular), 8 repeatable commissions, 5 engineering projects, 3 experimental processing techniques, 6 discoverable material recipes, 3 machine calibration modes, 9 workspaces, 24 vector illustrations, patent archive, saved production plans and construction queues, reusable components, eight module types, retrofit comparisons and disassembly.

## Saves and offline operation

Existing v0.1 and v0.3 saves migrate automatically; the original save key is retained and new state is initialized. Export a backup before updating. Offline operation simulates the production network and queued construction in one-second increments for up to one hour; this is a bounded approximation, not real-time background execution. Production waits for power, materials and funds.

## Testing and limitations

67 automated integration assertions passed against the JavaScript with a mock DOM. Coverage includes migration, basic construction, all core and specialist technologies, all six experimental materials, calibration, stock targets, queues and repeat builds, all five project requirements and rewards, automated refining, eight workspace renderers, offline extraction and save reload. An additional 87 v0.4 integration assertions passed with a mock DOM, covering legacy migration, component fabrication, valid and rejected retrofits, parts recovery and assembly, module fabrication and compatibility, socket limits, power and cycle effects, online and offline upgraded production, workspace rendering and save reload. Project feasibility was verified using a stocked test state; normal-play pacing, full browser interaction, commercial graphics, balance, and native PC packaging remain outstanding.

## Source

- index.html: base simulation, UI and saves.
- workshop-expansion.js: materials laboratory, specialist research, machine calibration, production planning, offline simulation and engineering projects.

- workshop-modular.js: component fabrication, modular research, machine retrofits, disassembly, interchangeable modules and inspector UI.
