## DamageDef and HediffDef immunities

Comps adding damage/hediff immunities to pawns, with an option to toggle text motes:
```xml
<comps>
  <li Class="Immunities.CompProperties_DamageImmunities">
    <throwText>true</throwText>
    <textColor>(255,200,200)</textColor>
    <textDuration>3</textDuration> <!-- In seconds -->
    <damageDefs>
      <li>AcidScratch</li>
      <li>AcidBurn</li>
    </damageDefs>
  </li>
  <li Class="Immunities.CompProperties_HediffImmunities">
    <throwText>true</throwText>
    <textColor>(0,255,0)</textColor>
    <textDuration>3</textDuration> <!-- In seconds -->
    <hediffDefs>
      <li>HedExt_Acid</li>
      <li>HedExt_AcidBurn</li>
    </hediffDefs>
  </li>
</comps>
```
Preview:

![vgy.me](https://i.vgy.me/OAdhxN.gif)