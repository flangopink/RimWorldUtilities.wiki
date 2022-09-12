## Bullets with random effects & Explosion patterns
Adds comps and classes of bullets with customizable chances of effects happening and projectiles with explosion patterns.

***
**Dependencies: [Harmony](https://steamcommunity.com/workshop/filedetails/?id=2009463077)**
***

### `Projectile_RandomHediffBullet` - Hediff with chance
```xml
<ThingDef Class="CustomAmmo.ThingDef_RandomHediffBullet" ParentName="BaseBullet">
    <defName>Test_Bullet_Hediff</defName>
    ...
    <thingClass>CustomAmmo.Projectile_RandomHediffBullet</thingClass>
    <Hediffs>
      <li>
        <HediffToAdd>Test_SlowDown_I</HediffToAdd>
        <AddHediffChance>0.75</AddHediffChance>   <!-- 75% chance -->
        <AddHediffSeverity>1</AddHediffSeverity>  <!-- use any number if no severity or stages -->
      </li>
      <li>
        <HediffToAdd>Test_SlowDown_II</HediffToAdd>
        <AddHediffChance>0.25</AddHediffChance>   <!-- 25% chance -->
        <AddHediffSeverity>1</AddHediffSeverity>
      </li>
    </Hediffs>
</ThingDef>
```

***

### `Projectile_RandomAPBullet` - Armor penetration with chance
```xml
<ThingDef Class="CustomAmmo.ThingDef_RandomAPBullet" ParentName="BaseBullet">
    <defName>Test_Bullet_AP</defName>
    ...
    <thingClass>CustomAmmo.Projectile_RandomAPBullet</thingClass>
      <AP>
        <li>
          <APChance>0.75</APChance>
          <APValue>0.20</APValue> <!-- 75% chance for 20% AP -->
	</li>
	<li>
          <APChance>0.25</APChance>
          <APValue>0.40</APValue> <!-- 25% chance for 40% AP -->
        </li>
      </AP>
</ThingDef>
```

***

### `Projectile_RandomExtraBullet` - Extra DamageDef or a chance to set on fire
```xml
<ThingDef Class="CustomAmmo.ThingDef_RandomExtraBullet" ParentName="BaseBullet">
    <defName>Test_Bullet_Extra</defName>
    ...
    <thingClass>CustomAmmo.Projectile_RandomExtraBullet</thingClass>
    <thingClass>CustomAmmo.Projectile_RandomExtraBullet</thingClass>
    <Extras>
      <li>
        <AddExtraChance>0.75</AddExtraChance>
        <ExtraDamage>
          <def>BurnRanged</def>
          <amount>5</amount>
          <armorPenetration>-1</armorPenetration> <!--   -1 means game decides   -->
        </ExtraDamage>
      </li>
      <li>
        <AddExtraChance>0.25</AddExtraChance>
        <SetOnFire>true</SetOnFire>
        <FireSize>0.5</FireSize>
        <IgnoreShields>false</IgnoreShields>
        <!-- <AffectedShields> -->
        <!--   <li>Apparel_DampeningBelt_Primitive</li>   	--> <!--  An example of adding a check for modded shields as well      		    -->
        <!--   <li>Apparel_DampeningBelt_Regular</li>     	--> <!--  BUT this will not check whether the shield is broken or not (Energy = 0)  -->
        <!--   <li>Apparel_DampeningBelt_Advanced</li>    	-->
        <!--   <li>Apparel_DampeningBelt_Glitterworld</li> 	--> <!--  This would require making a patch or checking for shield from every mod   -->
        <!-- </AffectedShields> -->
      </li>
</ThingDef>
```

***

### `Projectile_ExplosiveShaped` - Explosive projectile with a shape

Works best with 3x3 explosions (Radius = 1.9)

`<ExplosionShape>` Settings:
* Normal - Default
* Star - X shape
* Ring - All cells except the impact cell
* RandomAdjacent - Impact cell + 1 random cell around it

Example:
```xml
<ThingDef Class="CustomAmmo.ThingDef_ProjectileExplosiveShaped" ParentName="BaseBullet">
  <defName>Test_Bullet_ExplStar</defName>
  ...
  <projectile>
    ...
    <explosionRadius>1.9</explosionRadius> <!-- Use 1.9 for 3x3, not 2 -->
    ...
  </projectile>
  <thingClass>CustomAmmo.Projectile_ExplosiveShaped</thingClass>
  <ExplosionShape>Star</ExplosionShape>
</ThingDef>
```