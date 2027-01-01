<!--
  Front page of the public Zull4h/msim-releases repo. Edit it here, in msim-codebase:
  .github/workflows/publish-changelog.yml copies this file and images/ there on every push to main that changes them.
-->

<div align="center">

<img src="images/icon.png" width="112" alt="">

# MSIM

**Raidbots-style World of Warcraft sims on your own PC.**<br>
Quick Sim, Top Gear and Droptimizer on top of SimulationCraft: no queue, no account, no upload.

[![Latest release](https://img.shields.io/github/v/release/Zull4h/msim-releases?label=release&color=e2b24c)](https://github.com/Zull4h/msim-releases/releases/latest) [![Downloads](https://img.shields.io/github/downloads/Zull4h/msim-releases/total?color=4b8fe0)](https://github.com/Zull4h/msim-releases/releases) ![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-555)

### [⬇ Download the latest installer](https://github.com/Zull4h/msim-releases/releases/latest)

</div>

## Top Gear: which of your items to wear

Tries every legal combination of your equipped, bag and Great Vault items, plus items you add by name at any
upgrade level. Something only counts as an upgrade if it beats the error margin. The winning set is shown slot
by slot, with the new items marked.

![Top Gear: the best set slot by slot, with the new items marked](images/top-gear.png)

## Droptimizer: which boss to kill first

Ranks this season's raid, Mythic+, Delve and Prey drops for your character, by difficulty and upgrade level,
and sums them up per boss: the best drop, the expected value of a kill and a priority.

![Droptimizer: the best drop and what each boss is worth](images/droptimizer.png)

## Quick Sim: where your damage comes from

Your DPS with a full report: damage by ability, DPS over the fight with Bloodlust and cooldowns, buff uptimes.

![Quick Sim: damage by ability](images/quick-sim-abilities.png)

![Quick Sim: DPS over the fight with Bloodlust and cooldowns](images/quick-sim-timeline.png)

## And also

- **History**: every finished run stays on your disk, to reopen any time.
- **Stays out of the way**: choose the threads and priority, pause or cancel, and let it slow down by itself
  while the game is running.

## Getting started

1. Download `MSIM_x.y.z_x64-setup.exe` from the [latest release](https://github.com/Zull4h/msim-releases/releases/latest)
   and run it.
2. In the game, install the [SimulationCraft addon](https://www.curseforge.com/wow/addons/simulationcraft),
   type `/simc` and copy the text.
3. Paste it into MSIM and start a Quick Sim, Top Gear or Droptimizer.

On first start MSIM downloads the official SimulationCraft build (~115 MB) and the item data (~3 MB).
After that sims run offline. MSIM updates itself: a new version shows up in the top bar.

## Questions

<details>
<summary><b>Windows says "Windows protected your PC"</b></summary>
<br>
The installer isn't signed with a paid code-signing certificate, so SmartScreen doesn't know it yet.
Click <i>More info</i> → <i>Run anyway</i>. Updates are signed and checked by the app itself before they install.
</details>

<details>
<summary><b>Is my data sent anywhere?</b></summary>
<br>
No. There are no accounts, no server and no telemetry. Your characters and reports stay in
<code>%APPDATA%\dev.msim.app</code>. MSIM only downloads: SimulationCraft, item data, and icons and
tooltips when they are shown.
</details>

<details>
<summary><b>How fast is it?</b></summary>
<br>
It depends on your CPU. A Quick Sim takes seconds; a Top Gear of a few hundred combinations, a few minutes.
MSIM sims the combinations in stages and drops the clearly worse ones early, so precision goes where it matters.
</details>

<details>
<summary><b>What's not supported yet?</b></summary>
<br>
Retail only, one character per run, interface in English and Russian. Sockets on Droptimizer drops are simmed empty.
</details>

## Credits

MSIM runs [SimulationCraft](https://github.com/simulationcraft/simc) (GPL-3.0), downloaded unmodified from its
official server. Item and loot data come from [Raidbots](https://www.raidbots.com)' public data, tooltips from
[Wowhead](https://www.wowhead.com). World of Warcraft and its names and art belong to Blizzard Entertainment.
MSIM is not affiliated with any of them.

<sub>Bug or idea? [Open an issue](https://github.com/Zull4h/msim-releases/issues).</sub>
