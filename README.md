# Fictional Rocketry Expansion

![A nuclear-powered ship firing its engine above a cratered red world](https://raw.githubusercontent.com/wiki/gabo463/Fictional-Rocketry-Expansion/images/cover.jpg)

 Adds 30 speculative rocket engines: 14 chemical and 16 nuclear. Some extend real engine families, some are based on concepts that were studied but never flown, and the rest are invented.

It is built mainly for Realism Overhaul and RP-1, and also works in the stock game.

## Installation

1. Install all of the dependencies below.
2. Install any of the supported mods you want to use.
3. Copy `GameData/FictionalRocketryExpansion` into the `GameData` folder of your KSP install.

To update, delete the old `FictionalRocketryExpansion` folder before copying the new one.

## Dependencies

- [Module Manager](https://github.com/sarbian/ModuleManager)
- [Waterfall](https://github.com/post-kerbin-mining-corporation/Waterfall)
- [B9PartSwitch](https://github.com/blowfishpro/B9PartSwitch)
- [Resurfaced](https://github.com/Tantares/Resurfaced)
- [Shabby](https://github.com/KSPModdingLibs/Shabby), which also needs [Harmony](https://github.com/KSPModdingLibs/HarmonyKSP)
- [Community Resource Pack](https://github.com/UmbraSpaceIndustries/CommunityResourcePack)
- [Cryo Tanks](https://github.com/post-kerbin-mining-corporation/CryoTanks) (not needed with Realism Overhaul)

This mod does not include any tanks. Cryo Tanks covers liquid hydrogen and methane. In a non-RO game, the CO-100 and NTW-100 also need tanks from another mod for liquid carbon monoxide and water.

## Supported mods

These are optional.

| Mod | What it adds |
| --- | --- |
| Realism Overhaul | Realistic engine configs, with TestFlight or TestLite reliability data |
| RP-1 | Tech tree placement, costs and unlock costs |
| SystemHeat | Reactor waste heat for the nuclear engines (needs radiators) |
| VAB Organizer | Sorts the engines into the right categories |

## Engines

These are the stock game values. Realism Overhaul uses its own configs. Where an engine has two modes, both are shown.

### Chemical

![A crewed lander touching down on a rocky moon with a red planet behind it](https://raw.githubusercontent.com/wiki/gabo463/Fictional-Rocketry-Expansion/images/lander.jpg)

| Engine | Propellants | Vacuum thrust (kN) | Vacuum ISP (s) | Role |
| --- | --- | --- | --- | --- |
| BE-5 | Methalox | 4000 | 345 | Heavy reusable boosters, successor to the BE-4 |
| FFSC-3300 | Methalox | 3300 | 355 | Full-flow staged combustion booster engine |
| TPE-3000 | Methane, hydrogen and oxygen / hydrolox | 3000 / 1200 | 330 / 362 | Tripropellant, switches to hydrolox during ascent |
| AS-1500 | Methalox | 1500 | 350 | Aerospike for single-stage and reusable vehicles |
| EM-1200 | Methalox | 1200 | 335 | Low-cost reusable booster engine |
| RDA-1000 | Methalox | 1000 | 368 | Experimental rotating detonation aerospike |
| HL-200 | Hydrolox | 200 | 364 | Heavy cargo landers |
| ML-120 | Methalox | 120 | 365 | Mars landers and ascent vehicles |
| CO-100 | Carbon monoxide and oxygen | 100 | 270 | Mars hoppers fuelled from the atmosphere |
| TL-50 | Methalox | 50 | 335 | Final descent of large lunar landers |
| SL-45 | Hypergolic | 45 | 318 | Pressure-fed crewed ascent stages |
| OME-M | Methalox | 30 | 360 | Orbital maneuvering |
| OME-S | Hypergolic | 30 | 340 | Orbital maneuvering |
| OME-H | Hydrolox | 10 | 348 | Orbital maneuvering for depots and cryogenic stages |

### Nuclear

All use hydrogen unless noted. Most are meant for use in space and perform poorly at sea level.

| Engine | Type | Vacuum thrust (kN) | Vacuum ISP (s) | Notes |
| --- | --- | --- | --- | --- |
| YaRD-140 | Solid core | 140 | 880 | Also generates electricity between burns |
| YaRD-150K | Solid core | 150 / 555 | 925 / 576 | Oxygen injection for high thrust |
| YaRD-250 | Solid core | 250 | 860 | Fast start for short, hard burns |
| YaRD-300D | Solid core | 300 / 120 | 840 / 950 | High-thrust and high-ISP modes |
| CNR-110 | Solid core | 110 | 905 | Main and maneuvering engine in one, throttles to 5% |
| CNR-220 | Solid core | 220 | 870 | Long life, for reusable tugs |
| RD-0420 | Solid core | 450 | 960 | Fast Mars transfers |
| NTP-450 | Solid core | 450 | 1000 | Fast crewed Mars transfers |
| NTR-M | Solid core | 110 / 158 | 920 / 610 | Runs on hydrogen or methane |
| NTW-100 | Solid core | 100 / 43 | 370 / 850 | Runs on water or hydrogen |
| NTA-350 | Solid core aerospike | 350 / 1050 | 900 / 632 | Works at sea level, oxygen injection for liftoff |
| Dumbo | Solid core | 200 | 810 | Los Alamos folded-flow concept from the 1950s |
| LARS | Liquid core | 220 | 1550 | Based on a 1991 Brookhaven proposal |
| DCNR | Droplet core | 300 | 1900 | Based on University of Florida studies |
| PCR-500 | Open cycle gas core | 500 | 2200 | Descended from NASA Lewis cavity reactor studies |
| RD-0490 | Open cycle gas core | 400 | 2400 | Seven cavities, each with its own nozzle |

## Realism Overhaul and RP-1

Each engine has at least one upgraded config. The mod also adds speculative upgrades to existing engines, if you have a part that uses them:

- **United States:** F-1C, J-2SR, J-2XR, NERVA-IR
- **Russia:** RD-175, RD-191R, RD-0146V
- **Europe:** RZ.2-Mk5, RZ20-Mk3, HM-7C, Viking-7

## Roadmap

See the [roadmap](https://github.com/gabo463/Fictional-Rocketry-Expansion/wiki/Roadmap) for engines being considered for future updates.

## Credits and license

- The plumes are modified from Waterfall templates (many by Zorg) and Realism Overhaul's ROWaterfall. The files in the `Waterfall` folder are licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [its license file](GameData/FictionalRocketryExpansion/Waterfall/LICENSE.txt) for details.

## Reporting problems

Open an [issue](https://github.com/gabo463/Fictional-Rocketry-Expansion/issues) with your `KSP.log`, your mod list and the steps to reproduce the problem.
