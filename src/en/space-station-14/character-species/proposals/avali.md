# Avali: A Bird-Like Playable Species

| Designers | Coders | GitHub Links |
|---|---|---|
| NoreUhh | NoreUhh + TBD | TBD/None |

## Overview

This proposal document aims to cover the Avali as a playable round-start species. The Avali are a small bird species found on many forks of Space Station 14.

## Background

The Avali are a widespread, round-start species on many downstream forks. As a result, the Avali have become a popular species choice for many players.

The Avali are available on many popular forks, including Starlight, RMC-14, and Harmony. However, each fork's iteration of Avali can differ slightly from the others. The goal of this document is to incorporate unique additions to Avali across different forks and combine them, and to implement some of our own additions, aiming to strengthen upstream by providing new and interesting player interactions with a new species that players can enjoy thematically.

Multiple times in the past, Avali have been proposed as a round-start species. However, in those proposals, the Avali were proposed to have over-powered traits and or include features that go against core design principles. For example, previously, Avali were proposed to have less maximum health than other species. This document's iteration of Avali aims to bring Avali upstream while steering clear of violating core design principles.


### Spriting


The spriting of the species varies from fork to fork and they can vary somewhat drastically. Here are two similar examples from existing downstream forks, (please forgive me for the gifs being slightly out of sync, it upsets me greatly).

<img width="359" height="361" alt="SL_Avali_Turnaround3" src="https://github.com/user-attachments/assets/3a7287a3-c856-4f61-b4cc-edb3035f0a46" /> 


<img width="361" height="361" alt="DeltaV_Avali_Turnaround" src="https://github.com/user-attachments/assets/bbbecd3e-a11b-4d18-9e7a-5fd10480f4db" /> 

The first example is spriting done on Starlight, using a more "digitigrade" style. On Starlight, hand-made spriting exists for most hardsuits in the game, excluding a few outliers. This also includes displacement mapping for clothing. The second image is spriting done on Delta-V, which uses a bipedal style. Unfortunately on most forks that use the bipedal version, they have zero displacement mapping or custom hardsuit sprites making clothing not fit them very well. A lacking element in most forks is the correct size of spriting, resulting in most forks making their Avali "too big". This is usually due to reliance on sprite scaling and mixels.

## Design Pillars

```  "Player Interaction"
1. Species Enforcing Player Interaction

Avali as a species should bring some unique features to the table that encourages other players on the station to interact with them in unique ways. These features aren't always connected to specific departments on the station, but the interactions with them should be heavily considered.

> Do: Encourage natural interactions with Avali players with fun or interesting features.

> Do not: Make interacting with Avali players feel like a chore or "forced".
```

```  "Unique Visuals"
2. Unique Visuals and Voices

Avali should be instantly recognizable at a glance with their unique visuals and voices. Their silhouette should be easily distinguishable from other species even when the majority of their character is obscured by clothing/gear.

> Do: Give Avali a unique voice that players can identify without visuals.

> Do not: Give Avali a generic silhouette that can be easily muddied by gear/clothing or mistaken for another species.
```

``` "Aesthetic/Theme"
3. Aesthetic and Theme

The Avali have a specific theme that should be loosely adhered to. In general, the Avali are smaller bird-like raptors that usually have higher pitched voices and colorful feathers. Their vocalizations and plumage are very similar to "singsongy" birds. Although many view Avali as "silly" due to their size and vocalization, they can be quite dangerous.

> Do: Incorporate lighter sounding emotes and fluffy feathery designs for their markings.

> Do not: Make Avali sound or look too grungy or similar to Vox.
```

## Game Mechanics & Features

1. Ammonia Blood and Saline Interaction
> Avali, like Vox, have ammonia blood running through their veins. This means they do not recover blood using saline. In fact, saline is dangerous to them. Instead a replacement chemical is used instead of saline to replenish their blood.
> (Possibly expanded to Vox)

2. Faster Metabolism
> One of the more unique differences between Avali and other species is the speed of their metabolism. In contrast to Arachnids, their metabolism is slightly faster instead of slightly slower, creating a double-edged sword situation.
> This also applies to their hunger as well.

3. Hollow Bones
> Avali, like many bird-like creatures, have hollow bones. This makes them more susceptible to brute damage. More specifically, piercing and blunt damage. It also means Avali tend to weigh less than other species. Similar to Dwarves, Avali will not shatter glass tables when vaulting onto them and can also be dragged more easily.

4. Feather Preening
> Avali build up preenable feathers over time. Avalis can choose to preen their feathers at any time which will drop a unique feather item. The color of the feather is dependent on the player themselves and the state in which the feather was acquired (combat or voluntary). These feathers can be worn as a cosmetic head item or used as a pen to write documents with. Other players can pluck an Avali's feathers with a short do-after.

> When struck in combat, whether it be getting shot, stabbed, bludgeoned, or burnt, the Avali can lose a feather or two. It is not guaranteed, but it is highly likely that during a scuffle with someone, the Avali will emit an audible "squawk" in pain, indicating that they have dropped a feather on the ground.

> When an Avali loses a feather, whether that be through preening or through combat, the Avali will gain a VERY BRIEF burst of movement speed.

## Game Design Rationale

### Player/Departmental Interaction
Feather preening is a feature of Avali that encourages players to interact with one another and gives players a little bit of agency. When playing as an Avali, you have the choice to preen your feathers, which means you are actively making a choice to either have a fun roleplay interaction with another player, or to have a slight boost in survivability for yourself. For example, you can choose to preen your feathers to get somewhere slightly faster, or to give another crewmember a writing utensil/fun cosmetic item. If you choose not to do either, then there is a very slight possibility that the brief movement speed buff could save your life if you find yourself in danger.

One thing to consider with security is that feathers can be used as a DNA marker. Leaving behind feathers at a crime scene could potentially be the reason for one's arrest if they are not careful.

The Avali having a slightly faster metabolism, creates some interesting interactions with both the service and medical department, as well as combat. There are upsides and downsides to this faster metabolism. For example, in terms of survivability, you will be able to process chemicals faster than other species, meaning you can heal damage quicker. This comes with the caveat of potentially being poisoned faster, giving you less time to react. Stimulants in your blood stream, like hyperzine, will also be less effective than other species since you process them faster without any benefit. We see a similar interaction with Arachnid characters benefiting from their slower metabolism speed with stimulants leading to longer presence in blood.

Since Avali have a faster metabolism, this also means they need to eat more food, resulting in more trips to the kitchen.

When it comes to the medical department, every shift will require a new chemical to be made alongside the normally made ones. It's important for medical staff to note what species a player is when being treated so that they know whether to use saline or the new replacement chemical for it. With the faster metabolism, overdoses can be more fatal, which means medical staff will want to pay more close attention to what they are injecting into their patients.

Avali have unique silhouettes, which makes them easily distinguishable from other crew mates at a glance, even if they are wearing lots of gear or clothing. Their voices are also very recognizable and easily distinct from other species' voices.

## Playtesting 

This feature would have to be implemented on an experimental branch. This allows players to create their own Avali characters so that they can test them round-start. This would require some full rounds being played with feedback requests from players to gauge how interested they are with the feature.

There are some uncertainties and concerns to keep in mind when implementing this playtest.
> Which version of downstream sprites should be used? Should new ones be created? Will they properly reflect the "smol" bird feeling?
> When porting from downstream, do new displacement maps need to be made? Will issues arise when resizing their sprites?

> How much will the increased vulnerability to brute damage affect combat? The increased metabolism speed?

> Fine-tuning feather preening to not be over-powered but also not lack-luster.

> Will players actually choose to play Avali because they are fun? 

> If required, what do we change the namem of the species to? Resomi? Something else? (Probably something else).
