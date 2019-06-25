Here you can find a list of all formulas for Classic Hunter as we currently know. Will adjust formulas if something is determined to be different.

* [Ranged Attacks](https://github.com/watchyoursixx/classic-hunter/wiki/Attack-Formulas-for-Hunter#ranged-attacks)
* [Melee Attacks](https://github.com/watchyoursixx/classic-hunter/wiki/Attack-Formulas-for-Hunter#melee-attacks)
  * [White hits](https://github.com/watchyoursixx/classic-hunter/wiki/Attack-Formulas-for-Hunter#white-hits)
  * [Yellow hits](https://github.com/watchyoursixx/classic-hunter/wiki/Attack-Formulas-for-Hunter#yellow-hits)
* [Pet Autos and Abilities](https://github.com/watchyoursixx/classic-hunter/wiki/Attack-Formulas-for-Hunter/#pet-autos-and-abilities)

Ranged Attacks
---
List of referenced variables
* **WeaponSpeed** = Base speed of the weapon
* **SlayingMod**  = % bonus gained from Slaying talents
* **RAP**         = Ranged Attack Power
* **AverageWeaponDamage** = Low end damage + high end damage divided by 2
* **RWSMod** = Ranged weapon specialization talent
* **SaygeDamageMod** = Darkmoon faire Sayge's fortune of damage, 1-10% range
* **SilithystBuff** = Traces of Silithyst buff from Silithus
* **Scope** = Bonus damage from a scope
* **AimedShotBonus** = Damage added from Aimed Shot, 600 for max rank
* **MultiShotBonus** = Damage added from Multi-shot, 150 for max rank. Maybe modified by % multipliers
* **RankDmg** = Damage listed from the rank, 183 for Arcane shot max rank
* **SpellPower** = Damage gained for spells and effects

All attacks unless stated otherwise are multiplied by these: SlayingMod * RWSMod * SaygeDamageMod * SilithystBuff
In no particular order:

**Auto shot**

* (AmmoDPS * WeaponSpeed + (RAP/14 * WeaponSpeed + Scope + AverageWeaponDamage))

**Aimed shot**

* (AmmoDPS * WeaponSpeed + (RAP/14 * 2.8 + Scope + AverageWeaponDamage + AimedShotBonus))

**Multi-shot**

* GSMod * BarrageMod * (AmmoDPS * WeaponSpeed + (RAP/14 * 2.8 + Scope + AverageWeaponDamage + MultiShotBonus))

**Scatter Shot**

* (AmmoDPS * WeaponSpeed + (RAP/14 * WeaponSpeed + Scope + AverageWeaponDamage)) * 0.5

**Arcane shot**

* (RankDmg + SpellPower * 1.5/3.5)

**Serpent Sting**

* (RankDmg + SpellPower * 15/15) divide by 5 to get per tick damage

**Volley**

* (RankDmg + SpellPower * 1/3)

Melee Attacks
---
List of referenced variables
* **MHSwingSpeed** = Speed of the main hand
* **OHSwingSpeed** = Speed of the off hand
* **MHAverageDamage** = Low end damage plus high end damage divided by 2
* **mAP** = melee attack power
* **RaptorBonus** = Bonus damage added from raptor strike, 140 at max rank
* **WindfuryAP** = Bonus AP added for a windfury extra attack

All attacks unless stated otherwise are multiplied by these: SlayingMod * SaygeDamageMod * SilithystBuff 

White hits
---

**Main hand swing**

* (mAP/14 * MHSwingSpeed + MHAverageDamage)

**Off hand swing**

* (mAP/14 * OHSwingSpeed + OHAverageDamage)*0.5

**Windfury Proc**

* ((mAP + WindfuryAP)/14 * MHSwingSpeed + MHAverageDamage)


Yellow hits
---

**Raptor Strike**

* (mAP/14 * MHSwingSpeed + OHAverageDamage + RaptorBonus)

Pet Autos and Abilities
---
List of referenced variables
* **PetBaseDPS** = Base dps before AP is added
* **AP** = Attack Power
* **HappinessMod** = pet happiness, 75%, 100% or 125%
* **FamilyMod** = damage modifier based on pet family
* **UnleashedFury** = talent that increases pet damage
* **BestialWrath** = Talent ability that makes pet unstoppable and do 50% more damage
* **OrcCommandMod** = 5% bonus to pet damage
* **BeastMasterMod** = T0.5 Boots bonus 3% to pet damage
* **AQGearMod** = AQ20 set gear bonus 3% to pet damage
* **PetSwingSpeed** = Attack speed of pet


**Auto attack**
* (PetBaseDPS + AP/14)* HappinessMod * FamilyMod * UnleashedFury * BestialWrath * OrcCommandMod * BeastmasterMod * AQGearMod * PetSwingSpeed

**All other damaging abilities**
* RankDmg * HappinessMod * FamilyMod * UnleashedFury * BestialWrath * OrcCommandMod * BeastmasterMod * AQGearMod