# BioSim Demo Modules
 
Eleven example Custom Module configurations for the BioSim Module Configuration Interface (MCI). Load one, run **Test Module**, and see how a producer-consumer module behaves against the public starter missions.
 
> **These are demo values, not validated data.** Every number is a first-principles estimate with stated assumptions. They show what the MCI can express. They are not design recommendations or experimental results.
 
## How to use a demo module
 
1. Download a `.json` file from this folder (or `demo-modules-configs.zip` for all eleven).
2. Open the module builder: https://biosim.saladproject.org/challenge-submissions
3. Choose **Upload Configuration** and select the file.
4. Review the loaded flow rules, then click **Test Module** to run it against a starter mission.
## What is in each file
 
Each config uses the MCI schema v2 and defines, per module: hourly flow rules (inputs and outputs wired to habitat stores such as power, water, O2, CO2, H2, N2, food, biomass and dry waste), optional food products and inedible-biomass output, an optional activation condition (store level or cabin gas range), and supplementary entries.
 
Rates are fixed. A module can be switched on or off by its activation condition but does not adapt to anything else. Daily figures below are for a crew of 4.
 
| File | Module | Main points |
|---|---|---|
| `demo-mixed-crop-growth-chamber.json` | Mixed crop growth chamber | ~97.6 kW, ~362 m². Exceeds every public mission power budget. Large water use; inedible biomass output. |
| `demo-mushroom-cultivation.json` | Mushroom cultivation | Low power and water (placeholders). Produces dry waste. Low calories per kg. |
| `demo-fungal-mycoprotein-fermenter.json` | Fungal mycoprotein fermenter | Consumes O2, makes CO2, needs reactive nitrogen. Glucose assumed unlimited. |
| `demo-algae-photobioreactor.json` | Algae photobioreactor | ~28 kW from an assumed light efficiency. O2 output assumes nitrate feeding. |
| `demo-euglena-reactor.json` | Euglena reactor | Mixed autotroph/heterotroph; net effect on cabin air is small and assumption-sensitive. |
| `demo-gas-fermentation-protein.json` | Gas-fermentation protein | Needs a large H2 supply from the OGS. H2 safety limits are not modeled. |
| `demo-yeast-microfarm.json` | Yeast microfarm | Same carbon-balance model as the fungal fermenter, so not an independent estimate. |
| `demo-insect-rearing-system.json` | Insect rearing system | Small mass, high calorie density. Frass needs a sink. Crew acceptability not modeled. |
| `demo-cultivated-cell-protein.json` | Cultivated cell protein | Lowest-confidence module; power has no retrieved source. |
| `demo-artificial-photosynthesis-system.json` | Artificial photosynthesis | Mostly a CO2-to-O2 converter. Acetic acid output is recorded, not consumed. |
| `demo-food-fabricator.json` | Food fabricator | No calories and no food product. Adds processing load only. |
 
Per-module conditions and warnings are in `demo-module-warnings.txt`.
 
## Limitations
 
- **Supplementary inputs and outputs are recorded, not simulated.** Substrates, glucose, feed, heat, brine, acetic acid and additives appear in the config but the simulation never runs out of them or uses them.
- **No greenhouse or substrate store** exists in the public challenge habitat, and there is no water recycling.
- **Sources disagree.** Power estimates differ by up to about 5x between sources, and no single source is authoritative.
- **Several modules exceed the public starter-mission power budgets** (roughly 14.5–54 kW) and will brown out a small habitat. That is a result worth looking at, not a bug.
- **Crew size is fixed** in the schema, and a module's rates do not scale with it.
## Not included
 
This folder contains no scores or data from the Deep Space Food Challenge and no participant-derived or vendor-named presets.
 
## Contributing and feedback
 
Found a better source for a number, or want to add a module? Open an issue or pull request. Please cite the source for any changed rate.
 
## Acknowledgments
 
SALAD / Blue Marble Space Institute, Winston-Salem State University, NASA, and TRACLabs. Funding: WSSU fund no. 211586; NASA grant 80NSSC26K0023.
 
