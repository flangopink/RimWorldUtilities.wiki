## Equipment with abilities

An updated version of [Ogliss's AbilitiesExtended](https://github.com/Ogliss/OgsTools/wiki/AbilitiesExtended).
This allows for abilities to be tied to apparel/equipment and makes casting shooting verbs possible.

***
**Dependencies: [Harmony](https://steamcommunity.com/workshop/filedetails/?id=2009463077)**
***

### `CompProperties_AbilityItem`

Comp for granting an ability when equipping the apparel/weapon:
```xml
<!-- YourApparel.xml -->
<comps>
  <li Class="AbilitiesExtended.CompProperties_AbilityItem">
    <Abilities>
      <li>XCOM_Ability_Rocket</li> <!-- Make sure abilities are of type EquipmentAbilityDef -->
      <li>XCOM_Ability_Grapple</li>
    </Abilities>
  </li> 
</comps>
```

```diff
! Note: As of writing this page, CompProperties_AbilityItem only works with non-psycast EquipmentAbilityDef items.
```
***
### Examples
Apparel-mounted rocket launcher ability:
```xml
<!-- YourAbilities.xml -->
<AbilitiesExtended.EquipmentAbilityDef Name="GauntletAbilityBase" Abstract="true">
    <defName>XCOM_Ability_Rocket</defName>
    <displayGizmoWhileUndrafted>False</displayGizmoWhileUndrafted>
    <disableGizmoWhileUndrafted>False</disableGizmoWhileUndrafted>
    ...
    <abilityClass>AbilitiesExtended.EquipmentAbility</abilityClass>
    <cooldown>80</cooldown>
    ...
    <verbProperties Class="AbilitiesExtended.VerbProperties_EquipmentAbility">
        <verbClass>AbilitiesExtended.Verb_ShootEquipment</verbClass> <!-- For shooting abilities -->
        <!-- regular gun properties here -->
    </verbProperties>
    <comps>
	<li Class="CompProperties_EffectWithDest">
	    <compClass>AbilitiesExtended.CompAbilityEffect_Shoot</compClass> <!-- For shooting abilities -->
	    <psychic>false</psychic>
	    <goodwillImpact>0</goodwillImpact>
	    <screenShakeIntensity>0</screenShakeIntensity>
	    <clamorRadius>0</clamorRadius>
	 </li>
    </comps>
</AbilitiesExtended.EquipmentAbilityDef>
```

***

Apparel-mounted grappling hook ability:
```xml
<!-- YourAbilities.xml -->
<AbilitiesExtended.EquipmentAbilityDef>
    <defName>XCOM_Ability_Grapple</defName>
    <displayGizmoWhileUndrafted>False</displayGizmoWhileUndrafted>
    <disableGizmoWhileUndrafted>False</disableGizmoWhileUndrafted>
    <warmupStartSound>Dash_Whoosh</warmupStartSound>
    ...
    <abilityClass>AbilitiesExtended.EquipmentAbility</abilityClass>
    <cooldown>50</cooldown>
    ...
    <verbProperties Class="AbilitiesExtended.VerbProperties_EquipmentAbility">
	<verbClass>AbilitiesExtended.Verb_UseEquipment</verbClass> <!-- For any other abilities -->
	<hasStandardCommand>true</hasStandardCommand>
	<warmupTime>0.1</warmupTime>
	<range>8.9</range>
        <requireLineOfSight>true</requireLineOfSight>
	<targetParams>
	    <canTargetPawns>true</canTargetPawns>
	    <canTargetLocations>true</canTargetLocations>
	</targetParams>
    </verbProperties>
    <comps>
	<li Class="AbilitiesExtended.CompProperties_AbilityDash">
	    <compClass>AbilitiesExtended.CompAbilityEffect_Dash</compClass>
	    <psychic>false</psychic>
	    <goodwillImpact>0</goodwillImpact>
	    <screenShakeIntensity>0</screenShakeIntensity>
	    <clamorRadius>0</clamorRadius>
	    <rope>true</rope>
        </li>
    </comps>
</AbilitiesExtended.EquipmentAbilityDef>
```