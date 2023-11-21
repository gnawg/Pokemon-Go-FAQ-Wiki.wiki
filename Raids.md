# General Info
For general info about how raids work, try checking these references:
- https://pokemongo.fandom.com/wiki/Raid_Battle
- https://bulbapedia.bulbagarden.net/wiki/Raid_Battle_(GO)
- https://serebii.net/pokemongo/raidbattles.shtml

# Raid Counters
_aka: "What should I power up?" "How do I beat this boss" "Is this pokemon good for raids?"_
## Quick references
- https://www.pokebattler.com/raids
  - Pokebattler suggests counters for each raid based on simulated raids. 
  - By default, it will only show the best possible moveset for each species and form. You can switch the mode from "Grouped" to "Single" to see individual. This is useful for seeing how important a legacy move is
- https://gamepress.gg/pokemongo/comprehensive-dps-spreadsheet\
- [Teban54 Analyses](https://docs.google.com/spreadsheets/d/1tomlZD9_sgiNrzxSFjSXmgB3b9xtWrrQLavgGUHjv0k/)
  - Teban54 analyzes raid attackers by type, since the super-effective type damage bonuses are typically large enough to dictate what attackers are the strongest for any raid boss.

## Basic assumptions
Two common metrics that are used as proxies for raid performance are DPS (Damage per Second) and TDO (Total Damage Output -- how much damage it can deal before it faints).

Because raids are against a timer, dealing damage quickly is critical -- a faster clear time means more balls/mega energy, and the ability to even finish more challenging raid situations. This means attack is the most important stat. Bulk matters primarily in terms of surviving long enough to successfully use a charged attack.

Some players may be interested in preserving potions and revives, especially if they live in more remote regions where pokestops are sparse. A bulkier attacker may experience fewer faints, assuming they still have enough DPS to complete the raid.

A Pokemon with amazing DPS might still have low practical performance if it faints before it can use a charged attack. The time to revive a party and rejoin the battle can also matter. Similarly, a Pokemon with great TDO can be tanks that survive a long time, but deal less damage than a party of more fragile alternatives.

A common compromise metric is DPS^3*TDO, which serves as a quick calculation that results in a ranking reasonably close to more detailed simulation results.

## Is my pokemon good for raids?
You can check one of the references at the top of this section to see if it's a good candidate for a particular raid boss, or for its types.

In general: species/form, level, and moveset are the most important aspects to consider for a raid attacker.

### I have a hundo / 4*. Is this good for raids? Are IVs important?
See general info about IVs:
- https://bulbapedia.bulbagarden.net/wiki/Stat_(GO)
- https://pokemongo.fandom.com/wiki/Combat_Power#Individual_Values

Briefly: it matters relatively little in terms of raid performance, but it may make you personally happy to use high IV Pokemon in your raids.

For a more detailed explanation, [consider Machamp](https://bulbapedia.bulbagarden.net/wiki/List_of_Pok%C3%A9mon_by_base_stats_(GO)): a usable, but not top-tier Fighting-type attacker. Machamp has an attack base stat of 207. With a perfect attack IV, that becomes 222 -- a 7.2% increase from  a nundo to a hundo. This is a pretty small number, which decreases with higher base attack stats -- that is, stronger attackers are often less affected by IV differences.

### I have a shadow pokemon -- is a 0% shadow really better than a perfect IV non-shadow?
See general info about Shadow Pokemon:
- https://bulbapedia.bulbagarden.net/wiki/Shadow_Pok%C3%A9mon_(GO)
- https://serebii.net/pokemongo/shadowpokemon.shtml

Shadow pokemon deal and receive +20% damage. Since raids are mostly about dealing damage quickly, this means the shadow form of a good raid attacker will usually do better, although some of the more fragile glass cannons can become too fragile, and perform more poorly.

### What's a dual-role/double-duty attacker? I saw someone talk about switching fast moves -- what's that about?
Some pokemon are strong as two types for raid teams. At time of writing, (Shadow) Mamoswine, for example, is a strong ice and ground-type attacker. You could teach it Avalanche and High Horsepower as it's two charged moves, and use Fast TMs to switch between ice and ground fast moves when you need to. Since Fast TMs are used less, this is a very accessible strategy for most players.