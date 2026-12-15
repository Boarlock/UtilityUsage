# Utility Usage

A RimWorld mod that adds a power-grid overview window, so you can see where your colony's electricity is being produced and consumed at a glance.

## Features

- A main-tab window summarizing every power network on the current map.
- Totals for power production, power consumption, and net usage (green when you're in surplus, red when you're not).
- Breakdowns grouped by building type, with expandable entries, for:
  - Producers
  - Consumers
  - Offline buildings
  - Batteries and their stored energy

## Building from source

This is the C# source for the mod. Building it requires references to RimWorld's managed assemblies (`Assembly-CSharp.dll`, UnityEngine modules); the project file's reference paths point at a local RimWorld install and will need adjusting for your machine.

## License

Licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](LICENSE) for the full text.
