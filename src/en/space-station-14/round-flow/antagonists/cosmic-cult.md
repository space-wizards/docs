# 🌌 Cosmic Cult Design Document

| Designers | Implemented | GitHub Links |
|-----------|-------------|--------------|
| Kazne     | :hammer_and_wrench: TODO | <https://github.com/space-wizards/space-station-14/pull/45664> |


## Overview & Design Philosophy

The Cosmic Cult is a new spin on the "Cult" antagonist formulae, functioning as a team-based Stealth Conversion Antagonist.

The design philosophy for Cosmic Cult is designed to encourage and reward teamwork, as well as passively dis-incentivizing the Cult from excessively exercising harmful action towards the crew. In addition, players must be able to make individualistic mistakes without compromising the playability of the round or gamemode for the rest of the participants.

## Story Theming & Thematic Rules

`"thinking of ending things"`is the ideological undercurrent of the Cosmic Cult. Not to be confused with suicidal ideation or blanket nihilism, it's more of a chthonic apathy towards the mundanity of reality's continued existence. The viral notion of "I'm bored, let me skip to the credits." As it's more of a viral idea that propagates Cosmic Cult rather than something that mechanically "hacks" or forcibly rewires a biological brain, this influence can infect anything.

**Things that are Cosmic Cult themed must conform to the following rules:**

* Never try to explain/reveal what the driving force behind the Cosmic Cult is. Explaining this would violate the lovecraftian mystique - some questions simply must never have an answer!
* Further expanding upon Rule 1, Cosmic Cult must not be granulated down into hard logic (e.g. explaining/asserting the exact material composition/makeup of Malign Floors.)
* Utilize the theming keywords `Vacuous`, `Entropic`,  `Astral`, or `Malign` in a player-facing way. Cosmic Cult utilizes keywording to passively teach players what items, entities, or objects "belong" to Cosmic Cult.
* Non-cult players may not ever gain use of Cosmic Cult items or objects that are able to cause harm to others or be overtly beneficial for the crew. Only explicitly "Harmless" Cosmic Cult objects may come into possession of the crew.
* Utilize or reference the Cosmic Cult's narrative flavorings (e.g. "The curtains must fall".)

## Stealth Design Rationale & Crew VS Cult

Crew players are unable to forcibly reveal or uncover the cultist status of cultists. It's this way for two reasons;

* 1: Crew players would and will, at the most readily available opportunity, leverage revealment methods/mechanics to hamper or destroy antagonist progress. (Players want to win! In other news, fork found in kitchen.)
* 2: Being on the receiving end of a forceful reveal feels quite bad and can come with a sensation of diminished agency or control over your antag status, which is extra anachronistic for an antagonist whose first two hallmarks are "Stealth" and "Conversion".

With that in mind, cultists' antag status is revealed through wholly voluntary means or by the making of gameplay mistakes that results in their discovery.

As the crew cannot forcibly reveal cultists, Crew Players' attention is intended to be fixated on denying the cultists' resources and control, as well as capitalizing on misplays or mistakes that individual cultists make. This also helps to narrow the mental to-do list for players, reducing mental load and allowing for a more focused gameplay experience.

## Conversion Process

Cosmic Cult's conversion process is designed to minimize player frustration at "unfairness", seeking to provide ample counterplay and push-pull opportunities for both Cultists and Crew.

To convert players, Cosmic Cultists play a game of tag. Conversion is enabled through one of the cultists' starting abilities, "Shunt Subjectivity". This ability has a DoAfter - albeit a very short one - to prevent it from working on players that are moving around, and to prevent "Instant Stun" unpleasantness. Should players have a good internet connection and lightning reflexes, it's even possible to "dodge" the Shunt if you're anticipating it, though extensive testing has informed that no players do so with 100% reliability.

Upon being shunted, the Victim Player will appear as a Wisp in The Cosmic Dark, a pocket dimension exclusive to Cosmic Cult gameplay. Their body remains limp back on the station. Victims are tasked with evading capture, moving their wisp-form away from cultists in pursuit. Cultists are tasked with capturing the wisp by grabbing it before it disappears. Doing so will convert the victim.

Should the wisp evade capture, it will automatically dissipate after a duration, the victim's mind returning to their body.

Throughout this entire process, the victim remains able to maneuver an entity their mind is affixed to, despite debilitation, thus granting the player a much stronger feeling of remaining in control over their fate.

Cultists need either travel to The Cosmic Dark through the use of another starting ability, "Astral Shift" in order to pursue the victim they shunted, or have a fellow cultist teammate already lying in wait within The Cosmic Dark to act as the pursuer/capturer before the victim is shunted.

When a player is converted into a Cosmic Cultist, they automatically gain a bump of personal progress, scaling with current round progression. This is to ensure that players don't feel like they have an unfair progression disadvantage compared to roundstart cultists, and helps to unify our expectation of player power across the round.

Players with Mindshields cannot be converted until Stage 3. For information on Stage 3, refer to the **Roundflow Outline**.

## Roundflow Outline

During a round of Cosmic Cult, the round is subject to an overarching scaling timer that stratifies the round into three distinct "Stages" and a "Final Showdown" phase. This timer scales around the `Auto-call Shift Change Shuttle time`, so that this gamemode's roundflow is more easily accommodated in downstreams with longer or shorter round times.

As stages progress, cultists will gain access to more and more powerful abilities, culminating with the Cosmic Cult exclusive weapons and armor becoming available during the "Final Showdown" phase, where volunteering Crew face off against the Cosmic Cultists.

All Cosmic Cult Rounds start at Stage 1.

During stage 1, the gameplay environment is relatively mundane and identical to regular gameplay. Cultist players will begin the round with a preset selection of starting abilities.

During stage 2, the gameplay environment is altered. An event initiates, spawning a contestable gameplay objective across the station - a "Malign Rift".

For the rest of the round, Rifts will continue to spawn every so often. This event may occur outside of Cosmic Cult rounds, in order to prevent players from immediately knowing that the round is Cosmic Cult. Crew players are tasked with purging Malign Rifts utilizing APEs, which grants the science departments points upon purge. Cultist players are incentivized to sneakily capture Malign Rifts. Doing so will Empower the cultist, improving all of their Cosmic Abilities, and also grant them access to an Additional one-time-use ability that forces Silicons to be Cult-Aligned.

During Stage 3, the gameplay environment is further altered. An additional contestable gameplay objective begins to spawn across the station - an "Entropic Stigma". Crew players are able to destroy Entropic Stigma. Cultist players are able to harvest a Entropic Stigma. Doing so will Reveal that player, visually marking them as a Cosmic Cultist. Harvested Stigma can be used to gain access to the Cosmic Cultists' exclusive weapons and armor.

When the Final Showdown begins, all cultists are Revealed as Cosmic Cultists and transported to The Cosmic Dark. At the same time, several Vacuous Breaches will open up on the station, allowing crew to voluntarily travel to The Cosmic Dark. Both cultists and crew will have a short time to organize. During this time, The Cosmic Dark is segmented, keeping the Crew and Cultists separated. After the preparation time elapses, The Cosmic Dark opens up, and the crew is tasked with fully eliminating the Cosmic Cult. Cultists cannot leave The Cosmic Dark during the Final Showdown. Crew can leave and return from The Cosmic Dark through any available Vacuous Breaches.

The Cultists can win the Final Showdown by surviving until the time runs out, at which point they win the round. The Crew can win the Final Showdown by eliminating all cultists before the time runs out. Upon doing so, an un-recallable evacuation shuttle is automatically called.

## Cultist Progression

Cultist players are able to gain progression in the gamemode in multiple ways:

* By simply using "Siphon Entropy" on Crew players. This awards "personal progression", is undetectable, and is the most "relaxed"/low-investment method of gaining progression. It also serves as an excellent way to reliably progress for players who aren't confident in their skills, or for those players who don't like playing Antag, but have been converted against their will.
* By capturing the Wisp of a Shunt victim in The Cosmic Dark as part of the Conversion Process.
* By shunting a Crew player into The Cosmic Dark as part of the Conversion process. Progression can only be gained once from Conversion. *(e.g. a player who both shunts a victim and captures their wisp will only receive one progression increase, whereas if two players cooperate, with one shunting and another capturing, both players each gain progression increases. This is designed as such to encourage player cooperation, as it's both an easier way to convert players and optimal for progression gain.)*
* By harvesting an Entropic Stigma on the Station.
* By delivering a harvested Entropic Stigma to one of the Malign Fonts in The Cosmic Dark.

Once players' progression reaches a threshold, they are given an on-screen (EUI) pop-up, informing them that their influence has grown, and that they're eligible to gain power from The Monument in The Cosmic Dark.

**Whenever progression is awarded to players through either Siphoning or Conversion, the overarching scaling timer that stratifies the round into stages has its scaling incremented to bring the next stage closer.**

## The Cosmic Dark

The Cosmic Dark is a separate map that all cosmic cultists can access through the use of "Astral Shift", one of their starting abilities. Construction is disabled in The Cosmic Dark, as its playspace should not be able to be altered by players.

Cultists can return to the station early at any point by using a temporarily available "return" action. Cultists traveling to The Cosmic Dark with Astral Shift cannot drop or throw items, and are rather interaction-restricted. Cultists who have Astral Shifted cannot remain in The Cosmic Dark for more than a short time. This is to ensure players are predominantly present in the Station's playspace, as it is the main playspace and should not be extensively strayed from.

During the Final Showdown, all cultists are forcibly transported to The Cosmic Dark, and can no longer leave it. At this point, items can now be dropped and thrown within its playspace, though construction remains permanently disabled.

Crew players can freely travel to and from The Cosmic Dark by means of Vacuous Breaches, which become available during the Final Showdown.

The map features The Monument at its center, and several Malign Fonts scattered around. The area has "gaps" that cultists may freely walk over, but act as impassable obstacles for crew.

When Cultists or Wisps travel to the map by means of Astral Shift or as victims of Shunt Subjectivity, they arrive around the central area around The Monument.

To prevent stalling and "unfun" tactics, the inner walls of the map do not occlude, preventing players from hiding.

## The Monument

The Monument is a large structure located at the center of The Cosmic Dark. Cultists with enough "personal progression" are instructed that they are eligible to visit The Monument to gain additional power.

Interacting with The Monument while eligible will award a randomized Influence that the cultist does not already possess\*. Influences have different weighting, with some rarer than others. The pool of available Influences expands each time the round progresses to the next stage. Some Influences are passive buffs, while others are active abilities.

If further gameplay expansion to Cosmic Cult is desired in the future, adding additional Influences to the pool is an excellent avenue, as it's directly driven by randomization, one of Space Station 14's defining drivers of gameplay variety.

\**Players will always have a small chance of gaining Astral Aegis, acting as a fail-safe should the pool of Influences be exhausted. Astral Aegis is a stacking buff that can be gained multiple times, with each acquisition adding more stacks.*

## Armor & Weapons

Combat against Cosmic Cult is intended to be asymmetric. Cultists are meant to be predominantly powerful through Melee Weapons and their Influence Powers, and should have little to no ranged opportunities.

Cult armor & weapons cannot be picked up and used by Crew players. They can, however, drag it around.

Cult armor and weapons are acquired by delivering a harvested Entropic Stigma to one of the Malign Fonts within The Cosmic Dark. When the Final Showdown begins, all activated Malign Fonts will transform into plinths with an Armor and a randomized Cult Weapon placed atop them.

A limited amount of Malign Fonts exist, as not all cultists need be equipped with cult gear. If all Malign Fonts are activated, and there are enough cultists to use all the gear, the cult would be overwhelmingly well-positioned to win the round. Gear acquisition is to be balanced around the expectation that not all Malign Fonts will be activated, as we should not expect "flawless" gameplay, nor is "flawless" gameplay a reliable metric in a game driven by randomization.

If further gameplay expansion to Cosmic Cult is desired in the future, the addition of additional Weapons or Armor to the pool is a solid avenue.
