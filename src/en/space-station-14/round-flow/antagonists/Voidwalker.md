# Voidwalker

| Designers  | Implemented            | GitHub Links                                                 | Implementors |
|------------|------------------------|--------------------------------------------------------------|----------------|
| Toast | No | TBD | TBD

## Overview

Voidwalkers are a new midround antagonist that focuses on kidnapping and cursing members of the crew, they are extremely strong and versatile in space however they are very weak when on station.
The Voidwalker can phase through non-shocked windows and has other tools to spy on the crew. Crewmembers they kidnapped turn into voidlike versions of themselves, this comes with heavy debuffs for them.

## Background

A midround antagonist from TG station (and probably others, but this is the version im taking ideas from).

Currently on upstream, space is never really "dangerous", unless you randomly find a space dragon or ninja, the most
dangerous thing in space is meteors and space ticks, the voidwalker fixes that, it consistently hunts the outermost parts of the station
hunting for crewmembers to kidnap.

## Design Pillars

### Strong but counterable

The voidwalker should thrive in space combat, they should naturally have an advantage in space environments, however 
they should be able to be countered when faced with a security officer in the station, which encourages the player playing the 
voidwalker to take calculated tactical risks to kidnap targets.

Do's:

- Give the voidwalker counterplayable strengths, for example, it can phase through windows but they crew can shock some windows to prevent it's entry

Dont's
- Give it an escape that works everywhere, that would remove the risk of a bad plan/assault

### Ambush predator

Using the voidwalkers abilities, it should be relatively easy to subdue and kidnap alone targets, and it should struggle against groups of foes, 

Do's
- It should largely have abilities that only target 1 person
- Reward patience and positioning

Dont's
- Add crowd control to it's arsenal

### No killing

The voidwalker shouldn't ever be killing people, they should only be focused on kidnapping and terrorizing the crew.

Do's
- Give it abilities to capture targets, not damage: stuns, slows, curses, and telepathy

Dont's
- Give it an ability that can be used for killing

## Game mechanics

### Voidwalker Physiology

The voidwalker has an attribute that gives it's material body special properties, such as

- Regeneration in space

- Freely move through glass and grilles aslong as they are not shocked (can also drag people through windows)

### Special abilities

The voidwalker comes with a couple innate abilities to help them.

- Unsettle: When a crewmember is in your line of sight, after a do-after they will be stuns and slows an opponent temporarily.
- Cosmic Dash: Be able to dash quickly in space, useful for escapes 
- Space Camouflage: Whenever you're in space, you're slightly invisible and can move freely, if you are hit or hit something, you will be revealed for a bit
- Wall conversion: This ability can be used on any non-reinforced wall, and will convert it into void windows which you can walk through, useful for getting into the inner parts of the station
- As a space-borne creature, you have no use for speech. You may however communicate with your targets telepathically.

### Kidnapping

Voidwalkers can kidnap anyone who is crit and on a space tile (lattices count), it takes a doafter (preferably a bit long) and then they will be sent the void

The void dimension is a small creepy enviornment that the person is sent to while they get the voided effect (The person is also rejuvinated when they are sent there)

After being kidnapped, the person is then teleported back onto the station in a random spot (Non space tile)
### Voided trauma (curse)

People who have been kidnapped by the voidwalker will get cursed by it, the curse is heavily detrimental. (A voidwalker cannot kidnap someone twice unless they get cured)

Effects:

- A single hit will force them to sleep for a period of time.
- The target is pacified
- Fragile, takes a damage multiplier
- The target has a unique accent that is hard to understand
- The target gets *extremely* slow free space movement
- The voided trauma can be cured by science (doesn't *have* to be Science, but works for now; could also be Medical if it gets more complex gameplay)

### Loot

Successfully killing the voidwalker will drop the **Cosmic Skull**, which upon a do-after will grant the user a more stable variant of the Voided trauma.

### Stable voided
The variant of Voided trauma given by gazing into the cosmic skull

- You are still fragile to damage
- You gain barotrauma (pressure) immunity
- You are able to pass through (Unshocked) windows

### Aesthetics

The voidwalker is supposed to look like a cool space ghost (see https://wiki.tgstation13.org/Voidwalker for reference), mainly use darkish colors and purple for abilities and outlines.

## Game Design Rationale

Adding a new midround antagonist focused on disrupting the crew rather than murderboning is very unique I think.
The crew can have fun with the Voidwalker as they have to really think and work together to combat it, like shocking outside windows to prevent it's entry, or sticking together in groups to be able to fight the Voidwalker together.

And since the Voidwalker can actually harm the station in a pretty valuable way, rendering crewmates very weak, security actually has an incentive to hunt the Voidwalker down.

I think all of the Voidwalkers abilities play into the "ambush predator" goal for the antagonist, as none of them are geared towards dealing with groups of enemies

The Voidwalker is a pretty weak antagonist if they play like a dragon or other super aggressive antagonists, this makes the player think and take calculated tactical risks in order to kidnap crewmembers.

The Voidwalker comes in around the same time as antagonists like ninja and dragon, (so around 30-40 minutes is when it can begin to spawn)

## Playtesting

We probably need to use some C# files for the kidnapping and curse features, so we need a branch for that.

I think the biggest concern of mine is that the voidwalker would just kill people, but that can be solved mechanically (like a stasis mechanic when they crit someone)

### Scope of the playtest

For the playtest we would need

- Working Voidwalker ghostrole
- Kidnapping feature
- Voided Trauma curse
- Voidwalker Physiology and wall conversion ability.
