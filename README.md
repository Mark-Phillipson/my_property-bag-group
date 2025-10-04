## my_property bag group — Company of Heroes 2 mod

This repository contains a mod for Company of Heroes 2 that enhances the British infantry squads (Tommies and Sappers) with demolition capabilities and other small adjustments.

## What this mod does
- Adds the ability for both the British Sapper squad and the Tommy squad to plant a timed demolition charge (a demo/charge device similar to the Soviet combat engineer ability).
- The implementation was copied from the Soviet `combat_engineer_squad` implementation and adapted into the British squad blueprints.

These changes let Sappers and Tommies place a demo charge entity (`ebps/props/demo_charge`) with a short recharge and a munitions cost.

## Files changed (high level)
- `instances/sbps/races/british/soldiers/sapper_squad/sapper_squad_mp.xml` — added `sbpextensions\squad_plant_demolition_ext` to enable planting demolition charges.
- `instances/sbps/races/british/soldiers/tommy_squad/tommy_squad_mp.xml` — added `sbpextensions\squad_plant_demolition_ext` to enable planting demolition charges.

Reference (source used)
- `instances/sbps/races/soviet/soldiers/combat_engineer_squad/combat_engineer_squad.xml` — used as the source example for `squad_plant_demolition_ext`.

Important notes / assumptions
- The demo entity reference (`ebps\props\demo_charge`) and the UI icon (`Icons_abilities_ability_soviet_demo_charge`) were copied from the Soviet implementation. If you prefer British-themed icons/entities, update these references.
- The UI/localisation keys (numeric locstring IDs) were copied unchanged. You may want to replace those with British-specific locstrings and update `locale/` entries.
- Cost and balance: the demo charge uses 90 munitions and a 10s recharge (copied from the source). Tweak values for balance as needed.

## How to test locally
1. Ensure your mod is packaged or installed where COH2 will load it (your normal mod workflow). This repository contains the `.mod` and `.sga` artifacts typically used by COH2.
2. Start COH2 with the mod enabled and spawn or recruit a British Sapper squad and a Tommy squad in a skirmish or custom map.
3. Verify the following in-game:
   - The Sapper and Tommy squads have a demolition/plant demolition ability (hotkey X, or the ability button depending on UI).
   - Placing the charge costs munitions (should be ~90) and the charge spawns as `demo_charge` prop.
   - The recharge time is approximately 10 seconds and placement rules (parallel placement / place anywhere) behave as expected.
4. If anything is missing (icon, no ability button, wrong entity), check the XML entries listed above and confirm the referenced assets exist in the mod or base game.

Optional quick verification (XML check)
- You can run any XML validation or text checks you normally use. There are no syntax errors reported by the simple project scan performed while updating files.

## Next recommended changes
- Replace Soviet icon and locstring IDs with British equivalents (update `locale/english/english.ucs` or add new locstrings).
- Optionally add a British demo prop variant (an entity under `ebps/props`) if you want a unique visual.
- Adjust cost and recharge for balance testing (suggested quick tweaks: 60–120 munitions, 6–15s recharge).
- Add a UI ability definition if you want the demolition action to appear differently (e.g., separate ability with tailored icon/tooltip).

## Want me to do more?
- I can swap the UI icons/locstrings to British ones, add a British demo entity, or tweak the cost/recharge and then run another validation pass.
- Tell me which of the above you'd like next and I will implement it.

---
Generated: October 4, 2025
