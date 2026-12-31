---
title: "Stats"
tags: ["Mechanics", "System"]
---

# Stats





*This page is for stats that apply to bees. For stats that apply to the player, collecting pollen, and the [hive](hive.md), see [System Page](system-page.md).*

**Stats** (short for statistics) refer to the aspects of each bee that are the basis for how that bee performs. Certain stats increase with higher [levels](bond.md).

## Rarity

**Rarity** refers to how often bees of each category can be expected to be generated from eggs or [royal serum](royal-serum.md). Bees of greater rarity tend to be of higher stats and possessing their own unique ability, but rarity itself does not have any bearing on performance. An [Event](bees-event.md) tier of bees are acquired through their unique obtainment method.

## Color

**Color** affects a bee's ability to gather [pollen](pollen.md) from [flowers](flowers.md), improving their Gather Amount by 50% when collecting from flowers of a matching color. Blue and Red are the only colors of bees that have this bonus. Colorless bees do not experience any boost to Gather Amount, even from white flowers.

## Bond

Main article: [Bond](bond.md)

**[Bond](bond.md)** is a stat to determine if a bee has enough "experience" to level up. The following methods can affect experience:

* Sweets
* Collecting Pollen
* Bond from battle
* Belly Rub
* Digging in to the [Beesmas Feast](beesmas-feast.md) during Beesmas.

## Energy

Main article: [Energy](energy.md)

**Energy** represents the number of times a bee will gather pollen from a flower and attack [mobs](mobs.md) before returning to the [hive](hive.md) to rest (30 seconds to fully recharge upon entering the hive)

* Spawning [Ability Tokens](ability-tokens.md) does not cost a bee any energy
* The energy of all bees in a swarm can be increased with stacks of *[Polar Power](buffs-debuffs.md#from-npcs)* from [Chef Penny](chef-penny.md)'s quests, or from an energy [mutation](mutation.md)
* Energy is increased by 5% for each level above 1
* Resetting yourself will cause bees to go back to the hive, but they will not recharge their energy
* An *energy reset* can be achieved by reseting again when bees are inside of the hive after a prior reset

The formula for energy is: \(energy=baseEnergy\times (1+0.05\times (level-1))\times polarPower+energyMutation\), where *baseEnergy* is the bee's base energy, *level* is its level, *polarPower* is the player's Polar Power multiplier and *energyMutation* is the energy from the bee's mutation.

## Speed

**Speed**, short for **Bee Movespeed**, is how fast a bee moves and performs actions (contrary to its name). Speed indrectly affects all basic processes of a bee such as:

* Gathering
* Attacking
* Sipping nectar in a planter
* Converting at hive.

Bees move at approximately 1.5 times their move speed when not close to their owner and 0.5 of their move speed when returning to the hive to rest. The speed of all bees in a swarm can be increased by [Blessed](blessed-bee.md) [Shinobi Bee's](shinobi-bee.md) hive bonus, [Beesmas Cheer](ability-tokens.md#beesmas-cheer), [Playtime Badge](badges.md#playtime-badges), [oil](sunflower-oil.md), [mega smoothies](mega-smoothie.md), and activating [Coconut Rush](passive-abilities.md#coconut-rush).

The formula for Bee Movespeed is: \(speed=baseSpeed\times (1+0.03\times (level-1))\times (1+shinobiBonus+playtimeBonus)\), where *baseSpeed* is the bee's base movespeed, *level* is its level, *shinobiBonus* is the Blessed Shinobi Bee hive bonus and *playtimeBonus* is the Playtime Badge bonus.

## Attack

**Attack** is how much damage the bee will do when fighting mobs. Attack remains constant at all levels, but can be boosted through various accessories, [items](items.md), [amulets](amulet.md), certain [blessed hive bonuses](blessed-bee.md#list-of-hive-bonuses) and ability tokens. Blessed bees have 50% more attack.

The formula for a bee's Attack is: \(attack=(baseAttack+attackBuffs)\times attackMultiplier\), times 1.5 if the bee is blessed. *baseAttack* is the bee's base attack damage, *attackBuffs* is the flat attack from buffs and *attackMultiplier* is the player's attack multiplier.

## Gather Amount

**Gather Amount** describes how much pollen a bee will collect from a flower and how quickly it does so. The amount collected increases by 10% for each level above 1. Gather amount may be increased with; amulets, certain Blessed Bee bonuses, [Gamepasses,](robux-shop.md) or items.

The formula for Gather Amount is: \(gather=baseGather\times (1+0.1\times (level-1))\times blessedMultiplier\), where *baseGather* is the bee's base gather amount, *level* is its level and *blessedMultiplier* is the bonus for being blessed.

## Production Amount

**Production Amount** describes how much pollen a bee will convert into [honey](honey.md) at the hive and how quickly it does so. The amount converted increases by 10% for each level above 1.

The formula for Production Amount is: \(production=(baseProduction+productionBonus)\times (1+0.1\times (level-1))\times conversionRate\times blessedMultiplier\), where *baseProduction* is the bee's base production amount, *productionBonus* is the flat production amount from other sources, *level* is its level, *conversionRate* is the player's conversion rate and *blessedMultiplier* is the bonus for being blessed.

## Mutations

Main article: [Mutation](mutation.md)

**Mutations** are a bonus granted through feeding sourberries to a bee when they are under the **radioactive** effect. Mutations can grant bonus:

* Attack
* Convert Amount
* Gather Amount
* Energy
* Bee Ability Rate
* Bee Movespeed
* Critical Chance
* Instant Conversion

## Blessed

Main article: Blessed Bees

**Blessed** is a bonus granted through feeding a bee's favourite sweet, [Blessing Sweet](blessing-sweet.md), [Gingerbread Cubs](gingerbread-cub.md), or [Aged Gingerbread Bears](aged-gingerbread-cub.md). This stat grants:

* Multiplier to gather amount, convert amount, and bee attack all together by 1.5x
* Ability to spawn - [[Rally](ability-tokens.md)] tokens
* A blessed hive bonus (only once for each bee)
* A blessed ability (if the bee has one)
* A new appearance
