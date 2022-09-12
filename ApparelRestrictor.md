## Apparel/Weapons with requirements
An updated version of [Ogliss's ApparelRestrictor](https://github.com/Ogliss/OgsTools/wiki/ApparelRestrictor).
This allows for apparel and weapons to be available for equipping only if specific requirements are met.

***
**Dependencies: [Harmony](https://steamcommunity.com/workshop/filedetails/?id=2009463077)**
***

### `ApparelRestrictionDefExtension`
Settings:
* `<Any>`:
* * True - Allow item if any of the requirements are met
* * False - Must meet all requirements
* `<MustBeCapableOf>` - Pawn must be capable of X (Violence, Caring, etc)
* `<ApparelDefs>` - Pawn must be wearing _**any**_ of listed apparel
* `<HediffDefs>` - Pawn must have this hediff
* `<TraitDefs>` - Pawn must have this trait
* `<RaceDefs>` - Pawn must be this race
* `<SkillRequirements>` - Must have level X skill
* `<gender>` - None/Male/Female

Example:
```xml
<modExtensions>
    <li Class="ApparelRestrictor.ApparelRestrictionDefExtension">
        <Any>false</Any>
        <ApparelDefs>
            <li>XCOM_Apparel_EXOSuit</li>
            <li>XCOM_Apparel_WARSuit</li>
        </ApparelDefs>
        <MustBeCapableOf>
            <li>Violent</li>
        </MustBeCapableOf>
        <SkillRequirements>
          <li>
            <skill>Shooting</skill>
            <minLevel>8</minLevel>
          </li>
        </SkillRequirements>
    </li>
</modExtensions>
```