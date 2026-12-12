CGS SHIELD ADD-ON (for CGS MechCore)
====================================
Energy shield for any MechCore mech. Lives in this add-on; MechCore is not edited.
It plugs in through BFA_MechExtension (modded class), MechCore's add-on hook.

SETUP ON A MECH
  1. Mech prefab > Add Component > CGS_MechShieldComponent.
  2. Hull hit zone class must be BFA_MechHitZone (all MechCore sample mechs already are).
  3. Bubble > Center: Set class > PointInfo, move it to the middle of the mech.
     Bubble > Radius: big enough to cover the whole mech.
  4. Optional look: Bubble Prefab = a prefab with only a MeshObject (sphere, see-through
     shield material; no physics, no RplComponent). Bubble Model Radius = its radius at scale 1.
  5. Optional: hit / break / restore particles and sounds (pick any .ptc / .acp).

HOW IT WORKS
  - While up, it soaks hull damage from everything: MechCore weapons, vanilla RPGs, tanks, mines.
  - Damage Types: shield cost per point of KINETIC / EXPLOSIVE / ENERGY / EMP damage (set on each
    MechCore weapon part: Damage Kind) and Other (non-MechCore weapons). EMP 3 = drains fast.
  - Bleed Through: fraction that always reaches the hull.
  - Knocked down -> waits Broken Delay, recharges, comes back up at Reactivate At.
  - MechCore hitscan beams from outside stop at the bubble surface; the mech's own guns and
    anyone standing inside fire freely.
  - The cockpit HUD shows SHIELD xx% / SHIELD DOWN.
  - Scripts: other mods can read CGS_MechShieldComponent.Find(mech).GetShield01() / IsUp().

Pattern credit: M.A.W.S. Sci-Fi Expansion Pack documentation (example code pattern).
