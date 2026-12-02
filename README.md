# The Infinite Workshop | v0.3: Materials & Industry

An incremental invention and production-management browser game. No dependencies or installation required.

[Play on GitHub Pages](https://ryanh221-coder.github.io/infinite-workshop/) if Pages is enabled. To run locally, download the repository ZIP and extract index.html and workshop-expansion.js into the same directory, then open index.html.

## The core loop

Gather or purchase raw materials, design inventions with three independently chosen components, and preview their five functional properties. Each slot has different weights, so the best materials depend on the purpose of the invention. Build, install, sell, or commission working designs. New successful combinations earn insight. Refine raw resources and research new blueprints to unlock powered extraction and automated refinement.

## v0.2: Materials science

Research Materials science after Thermal engineering. Visit the Laboratory and combine two samples with one of three processing techniques: thermal treatment, compression, or layer bonding. Research notes contain clues. Successful experiments unlock new materials and repeatable production recipes; six materials can be discovered, with later materials requiring earlier discoveries and core technologies. New discoveries award insight. Research Metrology to calibrate powered machines in the Production workspace, trading specialization for cost: speed, extra output, or reduced power draw.

## v0.3: Industrial workshop

Research Production planning after Mechanical automation. Set per-machine stock targets, review estimated material balances per minute, and save viable designs at the Design bench. Queue saved plans; construction waits for available inputs and credits. Systems engineering adds repeating construction, and Industrial logistics expands queue capacity from five to twenty. A finished batch may slightly exceed a stock target. Stop repeat production if you need to preserve materials or funds.

Complete five one-time engineering projects by delivering stored (not installed) inventions that meet performance specifications along with material stockpiles. Rewards improve extraction, refining, construction cost, power capacity, and commission revenue. Projects take the lowest-quality eligible stored inventions first.

## Current content

17 materials, 7 invention types, 11 technologies (6 core and 5 specialist), 8 repeatable commissions, 5 engineering projects, 3 experimental processing techniques, 6 discoverable material recipes, 3 machine calibration modes, 8 workspaces, 24 vector illustrations, patent archive, saved production plans and construction queues.

## Saves and offline operation

Existing v0.1 saves migrate automatically; the original save key is retained and new state is initialized. Export a backup before updating. Offline operation simulates the production network and queued construction in one-second increments for up to one hour; this is a bounded approximation, not real-time background execution. Production waits for power, materials and funds.

## Testing and limitations

67 automated integration assertions passed against the JavaScript with a mock DOM. Coverage includes migration, basic construction, all core and specialist technologies, all six experimental materials, calibration, stock targets, queues and repeat builds, all five project requirements and rewards, automated refining, eight workspace renderers, offline extraction and save reload. Project feasibility was verified using a stocked test state; normal-play pacing, full browser interaction, commercial graphics, balance, and native PC packaging remain outstanding.

## Source

- index.html: base simulation, UI and saves.
- workshop-expansion.js: materials laboratory, specialist research, machine calibration, production planning, offline simulation and engineering projects.
