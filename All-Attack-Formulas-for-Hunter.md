Here you can find a list of all formulas for Classic Hunter as we currently know. Will adjust formulas if something is determined to be different.

* [Ranged Attacks](https://github.com/watchyoursixx/classic-hunter/wiki/All-Attack-Formulas-for-Hunter#ranged-attacks)
* [Melee Attacks](https://github.com/watchyoursixx/classic-hunter/wiki/All-Attack-Formulas-for-Hunter#melee-attacks)
  * [White hits]()
  * [Yellow hits]()
* [Spells with Static Damage]()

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

(AmmoDPS * WeaponSpeed + (RAP/14 * WeaponSpeed + Scope + AverageWeaponDamage))

**Aimed shot**

(AmmoDPS * WeaponSpeed + (RAP/14 * 2.8 + Scope + AverageWeaponDamage + AimedShotBonus))

**Multi-shot**

GSMod * BarrageMod * (AmmoDPS * WeaponSpeed + (RAP/14 * 2.8 + Scope + AverageWeaponDamage + MultiShotBonus))

**Scatter Shot**

(AmmoDPS * WeaponSpeed + (RAP/14 * WeaponSpeed + Scope + AverageWeaponDamage)) * 0.5

**Arcane shot**

(RankDmg + SpellPower * 1.5/3.5)

**Serpent Sting**

(RankDmg + SpellPower * 15/15) divide by 5 to get per tick damage

**Volley**

(RankDmg + SpellPower * 1/3)

Melee Attacks
---

White hits
---

Yellow hits
---

Spells with Static Damage
---