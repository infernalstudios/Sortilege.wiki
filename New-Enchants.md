[< Back to homepage](Home)

# New Enchantments

Sortilege adds enchantments for staffs, armor, weapons, and item preservation. It also extends several vanilla enchantments with new high-level benefits.

Every Sortilege enchantment may be disabled individually through the configuration.

## Staff enchantments

Staff enchantments can be applied to Sortilege staffs and compatible staffs registered by integrations.

| Enchantment | Maximum level | Rarity | Effect |
|---|---:|---|---|
| Potency | V | Common | Adds 1 staff damage per level. |
| Stability | V | Common | Adds 2 blocks of staff range per level. |
| Chaining | III | Common | Adds 1 piercing target per level. |
| Wisdom | III | Uncommon | Reduces the staff's firing cost by 25% per level. |
| Focus | V | Uncommon | Reduces staff cooldown by 5% per level. |
| Push | II | Uncommon | Launches struck targets in the direction of the beam. |
| Pull | II | Uncommon | Pulls struck targets back along the beam. |
| Brazier | II | Uncommon | Sets struck targets on fire for 4 seconds per level. |
| Blizzard | II | Uncommon | Freezes struck targets. Extinguishing an already-burning target also briefly Withers it. |
| Blast | II | Uncommon | Strikes nearby creatures around the beam's impact point. Higher levels increase the radius. |
| Blitz | II | Uncommon | Forces struck targets downward and inflicts Weakness and Slowness. |
| Blessing | II | Uncommon | Deals additional damage to undead and can heal living targets. |
| Bonk | I | Rare | Allows the staff to function as a melee weapon. |
| Curse of Ignorance | I | Rare curse | Makes the staff consume experience when used. |

### Incompatible staff enchantments

The following pairs cannot appear together:

- **Wisdom** and **Focus**
- **Push** and **Pull**

Only one elemental enchantment may be placed on a staff. The elemental enchantments are:

- Brazier
- Blizzard
- Blast
- Blitz
- Blessing

### Blessing behavior

By default, Blessing:

- Deals 50% additional damage per level to undead.
- Heals non-hostile living targets rather than damaging them.
- Damages hostile non-undead creatures normally.

When `alternate_blessing` is disabled, Blessing only damages undead; other living targets are healed.

## Armor and weapon enchantments

### Magic Protection

**Maximum level:** IV  
**Rarity:** Common  
**Applies to:** Armor

Magic Protection reduces damage recognized as magical.

Each level provides 3 points of protection against:

- Damage in the conventional `c:is_magic` damage-type tag.
- Damage recognized by Minecraft as witch-resistant magic damage.

Magic Protection is normally incompatible with Protection, Fire Protection, and Blast Protection. It remains compatible with Feather Falling.

Set `magic_protection_compatibility` to `true` to allow it alongside the other Protection enchantments.

When `extended_magic_protection` is enabled, each combined level of Magic Protection worn gives a **5% chance to avoid an incoming attack entirely**.

### Arcane

**Maximum level:** I  
**Rarity:** Uncommon  
**Applies to:** Weapons

Arcane converts the player's weapon attack into magic damage.

Arcane is incompatible with Fire Aspect.

This can allow a weapon to interact with magic vulnerabilities, magic resistance, and damage-type tags rather than ordinary physical attack rules.

### Soulbound

**Maximum level:** I  
**Rarity:** Rare  
**Applies to:** Most unstackable items

A Soulbound item remains in the player's inventory after death.

Soulbound may be placed on an item when all of the following are true:

- Its maximum stack size is 1.
- It is not food.
- It is not a bucket.
- It is not a block item.
- It is not in `#sortilege:soulbind_blacklist`.

Soulbound can also be applied in a Smithing Table:

| Smithing slot | Ingredient |
|---|---|
| Template | Lapis Lazuli |
| Base | An eligible item |
| Addition | Echo Shard |

The smithing addition accepts anything in:

```text
#sortilege:is_soulbind_material
```

Echo Shards are the default Soulbinding material.

### Curse of Storytelling

**Maximum level:** I  
**Rarity:** Rare treasure curse  
**Applies to:** Vanishable items

The Curse of Storytelling prevents the player from intentionally dropping the enchanted item.

Its name may be displayed in dark aqua rather than the normal curse color by enabling `alternate_storytelling_curse`.

## Extended vanilla enchantments

Sortilege can give several vanilla enchantments a final, decisive benefit.

| Enchantment | Default threshold | Extended effect |
|---|---:|---|
| Feather Falling | IV | Completely prevents fall damage while worn on the boots. |
| Unbreaking | III | Makes the enchanted item completely unbreakable. |
| Fire Protection | IV | Wearing level IV on every armor piece grants complete fire-damage immunity. |
| Bane of Arthropods | Enabled at every level | Applies Slowness for `0.5 × (level + 1)` seconds. |

Set the relevant numerical threshold to `-1` to disable the extended Feather Falling, Unbreaking, or Fire Protection benefit.

The `#sortilege:unbreakable` item tag can also make selected items completely unbreakable without requiring Unbreaking III.

## Configuration

```json
{
  "enchanting": {
    "magic_protection_compatibility": false,
    "extended_feather_falling": 4,
    "extended_unbreaking": 3,
    "extended_magic_protection": true,
    "extended_fire_protection": 4,
    "extended_bane_of_arthropods": true,
    "alternate_blessing": true,
    "alternate_storytelling_curse": false,

    "enabled_enchants": {
      "potency": true,
      "stability": true,
      "chaining": true,
      "focus": true,
      "wisdom": true,
      "push": true,
      "pull": true,
      "brazier": true,
      "blizzard": true,
      "blast": true,
      "blitz": true,
      "blessing": true,
      "bonk": true,
      "ignorance_curse": true,

      "magic_protection": true,
      "arcane": true,
      "soulbound": true,
      "storytelling_curse": true
    }
  }
}
```

Setting an entry in `enabled_enchants` to `false` prevents that Sortilege enchantment from being registered.
