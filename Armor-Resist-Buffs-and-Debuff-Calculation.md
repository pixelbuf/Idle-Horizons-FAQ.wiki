# Buffs and Debuffs
In this game, **buffs** and **debuffs** play a crucial role in combat by modifying a character's or enemy's stats. Two primary defensive stats are **Armor** (for physical defense) and **Resist** (for magical defense). Below is an overview of how **buffs and debuffs** interact, how they stack, and important exceptions to keep in mind.

---

## General Rules

1. **Same-Type Effects Do Not Stack**  
  - If the **exact same** buff or debuff (by name/type) is applied to a target more than once, the new application will **not** stack additional effects.  
  - Instead, reapplying the same buff/debuff will **refresh its duration** (i.e., reset its timer).
  **Example**:  
  - Marty's ability shreds 85% Armor. A second Marty using the same shred on the same target would not increase the shred to 170%. Instead, it would only refresh the duration of the existing 85% shred.

2. **Exceptions – Charms**  
  - Some charms grant **X% amount of Armor/Resist shred** and are considered unique from each other.  
  - **Each separate charm** roll with different shred values **will stack** independently with other sources (including other charms).

---

## How Stacking Works

### Order of Percentage Buffs and Debuffs
- **Percentage buffs are always applied first, before percentage debuffs.**  
 - If you have 100 Armor and receive a **100% Armor buff**, your Armor goes to **200**.  
 - Another **50% Armor buff** does **not** multiply the 200 to 300. Instead, it adds 50% of the **base** (100), resulting in **250** total Armor.  
- Once your final buffed amount is determined, **percentage-based debuffs** are then applied multiplicatively to the **remaining** Armor/Resist.

### Multiplicative Stacking Explained
1. **Start with your current value** (after buffs). For example, 250 Armor.  
2. **Apply the first debuff** by taking a percentage of the remaining Armor/Resist.  
3. **Apply the second debuff** to the new value, again calculating the percentage of the remaining Armor/Resist.  
4. Repeat for any subsequent debuffs.

#### Example: Consecutive Armor Shreds
1. Enemy starts with **100 Armor**.  
2. The enemy is inflicted with a **20% Armor Shred**.  
  - New Armor = `100 * (1 - 0.20) = 80 effective armor`  
3. Another Armor Shred of **30%** is then applied.  
  - New Armor = `80 * (1 - 0.30) = 56 effective armor`

**Combined Calculation**: `100 * (1 - 0.20) * (1 - 0.30) = 56`

---

## Percentage Penetration (Attacker Buffs)
Unlike defensive shreds that stack multiplicatively, **percentage penetration buffs** on the attacker's side are **additive**. These are buffs that increase the attacker's ability to ignore a portion of the target's Armor or Resist.

### Examples of Additive Penetration
1. An attacker has two sources of Armor penetration:
  - First source grants **30% Armor penetration**
  - Second source grants **20% Armor penetration**
  - Total effect: `30% + 20% = 50% Armor penetration`

2. Multiple sources combine directly:
  - Base penetration: **15%**
  - Charm bonus: **25%**
  - Skill bonus: **35%**
  - Total effect: `15% + 25% + 35% = 75% penetration`

This makes penetration buffs particularly powerful when stacked, as each additional source adds its full value to your total penetration percentage. This can exceed 100%, with each additional percent causing damage amplification proportionate to the amount of armor/resist in the negatives.

---

## Flat Penetration: Always Applied Last
After **all percentage-based** buffs or debuffs have been applied, **flat armor and resist penetration** is calculated **last**.  
- This means if a target's effective Armor or Resist is reduced to a certain amount through multiplicative shreds, you then subtract any flat penetration from that remaining total.  

---

## TLDR
- **Buffs and Debuffs of the exact same type** do not stack; reapplying them **refreshes** their durations.  
- **Unique buffs/debuffs** (e.g., different charm shreds) **can stack**.  
- **Percentage buffs** are applied first (to the base stat), then **percentage debuffs** are applied multiplicatively.  
- **Resist/Armor buffs are additive; Resist/Armor debuffs are multiplicative.**  
