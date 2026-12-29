# 2026-12-27 Maintainer Meeting

:::tip
Did you know you can hover over a GitHub link to see its issue / pull request?

:::


:::tip
`Slam`: Did you know that by the time this meeting is held, we will have a Content and Technical Director? Cool stuff!

:::


:::info
## Maintainers In Attendance

* SlamBamActionman
* Fildrance
* Errant
* Peperos
* Ada
* Nem
* ScarKy
* Notafet

:::

# Topics

## Information to contributors regarding new roles (Slam)

Slam ~~stealing the mic~~ saying hello to contributors and catching people up on some org news: new Directors, the new Producer role, and Trial Maintainers going active. 

### Meeting notes:

* Some old maintainers interested in returning (none named at this time)

## Lead Maintainers (Slam)

Content Maintainers are eligible to have a Lead role. This role would be responsible for ensuring management tasks within the team are completed and working with Producers to get that done. Essentially the person who has a good idea of what’s going on Content Maintainer-wise. 

We currently have Lead roles for Mapping and Producer. We will (if hiring and growth goes well) get UI, Audio and Art Leads as well, for the corresponding Maintainer positions.

Do we want this? Do we want to let Producers take the lead on this?


### Meeting notes:

* Overlap of Content Lead and Content Director?
* Fallback person for Content Director?\nShould be named by the director
* Q: Who approves stuff like Chat Refactor?
  * Tech director? Content Director?
  * Not directors, but maintainers with knowledge on that particular area. Core Maintainers?\nWe don’t want *every* complicated PR passed to the same few heavy lifters.
  * We would reach out to maintainers knowledgable about that area
    * Currently no real records of who’s knowledgeable about each area?
  * Involve downstreams

## Old P0 Issues (Errant)

We have ~~3~~ 1 issues classified as P0, that have been untouched for over a year. We should probably do something about them. Are they even still relevant?

* ShuttleSystem.FasterThanLight is not computing intersections properly [#41404](https://github.com/space-wizards/space-station-14/issues/41404)
* ~~Conveyors cause huge lag if there's a ton of items stuck on them~~ [~~#33861~~](https://github.com/space-wizards/space-station-14/issues/33861)
  * Not P0 anymore due to some improvements, but still needs fixing
* ~~Data dump tool fails with postgres error as it runs out of memory.~~ [~~#42707~~](https://github.com/space-wizards/space-station-14/issues/42707)
  * Not P0 anymore due to alternate/better tooling


### Meeting notes:

* Sometimes #41404 puts grids in the wrong place. 
  * Nem: That one is still very important. It kills rounds semi-regularly. 
  * Slam feels that it could be downgraded to P1, Errant/Fildrance objects. 
  * ScarKy0 says it is probably around once/twice per week it’s reported to admins. 
  * Slam feels we can follow procedure and downgrade it to P1.

## Comms => Intercomm changes testing (iaada)

From Dec. 4th - 11th we ran a test on Lizard where we reduced the headset's access to common (greencoms) to listen only, requiring the use of an intercom in order to talk on it. This is a change seen on several downstreams, mostly MRP. I saw a positive outcome in-game and a few admins commented agreeing on the forums, but it will support before we could follow through.

We changed a couple things midway. Players struggled to understand or notice the change so "Common" was renamed to "Intercom.” Captain, HoP, and reporter were given back full access but I didn’t see it used much (maybe just poor communication). Lastly a new "emergency beacon" item was added to the survival box to alert sec and med which I felt was promising.

Reception has been split down the middle; Forum and in-game polls both trend around 55/45 for/against. There are valid criticisms like it having a very strong effect on low pop, difficulty hearing about fun things happening around the station, and engineering selfishly hoarding access to Polly the Parrot.

* `Scar`: Adding bonus information I’ve observed as an admin. People were interacting with one another way more often instead of just shitposting over common. The flares were generally a good addition that was preventable in a way that matters (even if most people used them roundstart, but thats their loss)

  Is this something we will be bringing back, discussing further, or was this a one time test?

  Also hot take but this would pair well with that ancient PR that made the dots on the crew monitor be colored after the status of the person (even if it was OP, i feel like we can make the refreshrate like 5-10s  or smth for that)


### Meeting notes:

* Some things that were considered novel were e.g. reporters having common chat.
* Some stuff that were hard to tackle were e.g. it is hard to understand where action is happening (as reported by Maybe). Players will have a hard time reporting where things of interest happen. 
* PDA messaging would probably make a lot of benefit for this type of feature. /Fildrance 
* Could this be a player’s choice type of thing? Players get the ability to change the availability of Common in-round? 
* Low-pop vs high-pop. Low-pop is a lot more impacted. 
* How should we proceed forwards with this? Do we want to implement this today? Do we want to get supporting PRs/features first?
* Actionable: Slam will make an internal thread to summarize feedback and ideas on what should be done to make the feature viable. Staff can then vote on the path we want to take forwards.

## PDA Messaging (just news) (Fildrance)

Latest comms testing was interesting, but it could be more neat with PDA messaging. Asked Milon about it - he said he will be actually touching it, and probably rewriting his 2,5 year implementation from scratch, approx \~2 monts is his estimate, fingers crossed!

* `Scar`: **IF** Milon brings it to upstream first or considers doing so I think it would be good to prioritize reviewing it, partially due to importance and partially because it just is a good feature to allow easier one-on-one communication (assuming we log it properly and have some detective work allowed for it)


### Meeting notes:

Probably nice to discuss with downstreams as well! A bit uncertain how it will impact gameplay.

## Med systems works (just news) (Fildrance)

We are investigating our possible next steps for improving medical systems, big thanks for riccardi for all his hard work pulling out old rags of offmed and looking through it! There is nothing set in stone but we are **hopeful**, so far, that


1. We are not going to redo medical system from scratch AGAIN
2. All lessons learned so far will be used in further work
3. We will use offmed code, most likely, because it is actually there and quality is pretty much upstream-like
4. We are hopefully will have some meetings to talk about what to do next…
5. Help wanted! Medical is one of the core pillars of the game, from which everything stems, so please, if you feel confident, consider banging on medical workgroup door…


### Meeting notes:

How the Medical development is expected to progress:

Step 1: Breaking changes with adaptors for the old system.

Step 2: There will be two concurrent systems in the codebase.

Step 3: Will be a lot of balance stuff to make the new system feel same/better than the old system.

There is a board on Github for Medical, please check it out! Some status effects have already begun being ported. 


The design is taking a combination of Janet’s implementation and Jezithyr’s design work for how medical should go. 

Documentation is a bit all over the place. F.A.Q. for downstreams would be really nice to understand where development will be going. 

## Adding non-maintainers video guides for development on wiki (Fildrance)

John John asked if its okay to put a link to his videos for starting ss14 developers [(LINK)](https://www.youtube.com/playlist?list=PLdLPLEVFg5zs) on wiki - we PROBABLY could make a page with ‘recommended guides from third parties’.

pros: more stuff to learn from for newbies, + when you make mistake - its easier to see full process as video to find where you made mistake (for super-beginners)

cons: external resource reference (not under our control, reuploads an additions to playlists are technically possible, + can become stale (show methods that are obsolete, or later even show code that no longer works)

DO WE WANT TO HAVE A FULL MAINTAINERS VOTE FOR THIS IDEA?


### Meeting notes:

Could work; some concerns raised were that a finished video couldn’t have changes added, and that we’ve traditionally not linked to a lot of third-party stuff. Some similarities to submitting guides to the docs repo.

Probably can link John John’s videos though, as long as they are vetted and approved by the Maintainer team.

## New station - Hike Habitat and some new mapping innovations and testing atmospheric maps. (Peperos)

Cool and new station by sword_cat. Lowpop at max 20, similar to Packed, with breathable atmosphere, map light, shadows and roofs. [(#47068)](https://github.com/space-wizards/space-station-14/pull/47068)


### Meeting notes:

Feedback should be left in the Discord bug reporting channel, or the cartography Hike review thread.

More feedback is needed! Low-pop servers will be greatly appreciated here.

## Log access, Grafana access (Nem)

Maints currently do not have access to logs or the ability to work on grafana. 

This means that any in depth troubleshooting of bugs that is aided by access to logging, setting log levels on systems specifically to look for issues is impossible. Log spam issues will not be noticed or addressed and logging development as a whole is likely to atrophy.

Same goes for Grafana, without access to fix dashboards they are likely to sit unused indefinitely and cannot be expanded to support development needs.

* `Slam`: Might need to bring up with DevOps to confirm, though it is also dependent on the logs that one needs access to.


### Meeting notes:

Fildrance: One key problem is that all logs are put into one instance, which includes some stuff that should not be shared. Julian has said he’s looking into separating logs out, but other events have taken priority. Will likely be tackled in the near future.

* Poke devops

## Maintainer inactivity policy (Slam)

We need to establish an [inactivity policy for staff roles](https://outline.spacestation14.com/doc/inactivity-policy-nem-draft-suggestion-zqelDjyz15), and the key thing is defining what tasks count as someone being active. Producers are still being worked out, but Maintainers should be able to have something defined now. How do the following sound?

> * Reviewed a PR
> * Participated in a design discussion
> * Helped a contributor with a code/PR issue
> * Participating in a release review/participating in the maintainer meeting


\
### Meeting notes:

Errant suggested “Participating in a release review/participating in the maintainer meeting”, sounded good!

## Raptor Target (Nem)

Should Raptor be pointed at master?


### Meeting notes:

Low-pop Raptor on master could show design issues. Seems like retargetting would be fine, since it would be a low-pop version of Lizard that could do 

# Active Feedback Pop-ups

\n

* None

# Release Blockers

* ~~Major bugs~~
  * ~~Explosion light not disappearing~~ 
  * ~~Heavy lag on latest engine~~

    \

# I read through the PR list:

* Nem
* Slam
* Errant
* iaada
* Scar
* Peperos

# PR List 

(excluding bugfixes, small and medium refactors and mapping changes, text only changes or similar. 409 merges, 105 to review)

* [46848](https://github.com/space-wizards/space-station-14/pull/46848) Bonfire tweaks (#46848)
* [46792](https://github.com/space-wizards/space-station-14/pull/46792) Edible flesh structures (#46792)
* [45688](https://github.com/space-wizards/space-station-14/pull/45688) Add vending categories (#45688)
* [46748](https://github.com/space-wizards/space-station-14/pull/46748) Plants With Kudzu Grow Faster (#46748)
* [46856](https://github.com/space-wizards/space-station-14/pull/46856) Remove ignition from ignisol (#46856)
* [46852](https://github.com/space-wizards/space-station-14/pull/46852) Rename AKMS to AKM (#46852)
* [46869](https://github.com/space-wizards/space-station-14/pull/46869) updated descriptions of "lead" and "mold" and "vent crud" as to not cause misinformation. (#46869)
* [46753](https://github.com/space-wizards/space-station-14/pull/46753) Change ambu+ mention in zombie bundle's uplink description (#46753)
* [46860](https://github.com/space-wizards/space-station-14/pull/46860) Familiars in Round-End Player Manifest (#46860)
* [44670](https://github.com/space-wizards/space-station-14/pull/44670) New gas pipe colors in spray painter (#44670)
  * `Peperos`: I’m still not sure if the color is the best, but its better than nothing (still would be cooler to have color selection too)
* [46227](https://github.com/space-wizards/space-station-14/pull/46227) Purchasable Space Lube and Space Glue (#46227)
  * `Nem`: I’m still not happy about these being removed from the toy box as a bread and butter prank tool.
    * `ada`: I prefer clowns not having a guarantee in their prank box, but I think the problem is really a symptom of the inability to make your own reagents for this effect because of the hardcoded bottles.
* [46825](https://github.com/space-wizards/space-station-14/pull/46825) Items with stack plurals that are improper english or do not make sen… (#46825)
* [46790](https://github.com/space-wizards/space-station-14/pull/46790) Adds ways to get water/plastic bottle (#46790)
* [46883](https://github.com/space-wizards/space-station-14/pull/46883) Combat Gloves in HOS Locker (#46883)
  * `Slam`: Ada, roundstart equipment docs when? :71815a00-21e5-43a5-a581-fc81773e92d8:
    * `ada`: :crying_cat_face:\n

      # Side tangent, talking about the new doc repo. Fine to merge changes to it\n
* [46687](https://github.com/space-wizards/space-station-14/pull/46687) Botany Plants Guidebook Page (#46687)
* [46501](https://github.com/space-wizards/space-station-14/pull/46501) New Plants: Sunflowers, Solarflowers, Shadowflowers (#46501)
  * `Slam`: `Solarflowers have the ability to be "cracked" like a glowstick to glow for about 10-15 minutes.` We already are having admins have to step in and tell botanists to stop creating so many light entities. Doesn’t need a revert (?), but a high-priority issue to change it to just something else (and then another issue where we can optimize lighting logic to not calculate it for 200 objects in the same room).
    * `Peperos`: I would revert the pointlight.
    * **Action:** Create a high-priority issue that this should be changed. Possibly to reduce how the effect is activated (held/worn)?
* [46925](https://github.com/space-wizards/space-station-14/pull/46925) Fleshmend (#46925)
* [46720](https://github.com/space-wizards/space-station-14/pull/46720) single connection atmos devices can now be constructed on layers other than primary (#46720)
* [45267](https://github.com/space-wizards/space-station-14/pull/45267) Added contraband levels to items that were missing it (#45267)
* [43752](https://github.com/space-wizards/space-station-14/pull/43752) Add Claiming & State to Cargo Bounty Computer (#43752)
  * `Nem`: Dubious QoL as coordinating bounties was one of the primary uses of the supply channel and one of the only reasons to ever talk to a fellow cargo tech.
  * `Slam`: UI looks kinda cramped… but I am willing to give it a go. Miscommunication between who does what Cargo bounty wasn’t the fun kind of miscommunication. I think we’ll still see plenty of talk on the radio.
  * `Peperos`: That was quite a requested feature, its good imo
* [46923](https://github.com/space-wizards/space-station-14/pull/46923) Fix NavMapBeacons not showing without ConfigurableNavMapBeaconComponent (#46923)
* [46983](https://github.com/space-wizards/space-station-14/pull/46983) Ling Healthcare Detection TM (#46983)
* [47001](https://github.com/space-wizards/space-station-14/pull/47001) buff cooldown and range for screech (#47001)
* [46843](https://github.com/space-wizards/space-station-14/pull/46843) Supplybot dumping action (#46843)
* [46722](https://github.com/space-wizards/space-station-14/pull/46722) Changeling Horror Form Buff Pt 1 (#46722)
* [46375](https://github.com/space-wizards/space-station-14/pull/46375) Adds 'Puff' verb to the vape items (#46375)
* [46846](https://github.com/space-wizards/space-station-14/pull/46846) Examinable Solar Panels and `PowerSolarSystem` cleanup (#46846)
* [46319](https://github.com/space-wizards/space-station-14/pull/46319) Syndicate CHIMP handcannon purchase (#46319)
  * `Slam`: Seems to trivialize the objective for a 3 TC cost… But this is also the first time I’ve heard of it being a thing. Idk, gut feeling is negative towards it. 
* [46968](https://github.com/space-wizards/space-station-14/pull/46968) Standardize grenade timer length to match sound queues (#46968)
* [47037](https://github.com/space-wizards/space-station-14/pull/47037) Replace some bullet impact sound effects (#47037)
  * `Peperos`: I’m not a fan of the disabler ones, but its ok
* [47044](https://github.com/space-wizards/space-station-14/pull/47044) Decrease tile gun projectile speed (#47044)
* [47076](https://github.com/space-wizards/space-station-14/pull/47076) Fix reflect anomaly behavior mispredict (#47076)
* [46993](https://github.com/space-wizards/space-station-14/pull/46993) Chameleon Skin (#46993)
* [45649](https://github.com/space-wizards/space-station-14/pull/45649) Multi-stage metabolizers: limits are global, reverse order for multi-stage organs (#45649)
* [46377](https://github.com/space-wizards/space-station-14/pull/46377) Cargo Orders are now saved and attempted to be spawned periodically (#46377)
* [47087](https://github.com/space-wizards/space-station-14/pull/47087) Changeling Horror ignores devour limit (#47087)
* [46936](https://github.com/space-wizards/space-station-14/pull/46936) Fix for digestion chems working while dead (#46936)
* [46034](https://github.com/space-wizards/space-station-14/pull/46034) Move departmental medals to department heads' lockers + add a new service medal (#46034)
* [47074](https://github.com/space-wizards/space-station-14/pull/47074) added frag grenades to sci research for consistencys sake (#47074)
* [47046](https://github.com/space-wizards/space-station-14/pull/47046) Ignore pockets for the QuickEquip (#47046)
  * `Peperos`: Peak
* [45791](https://github.com/space-wizards/space-station-14/pull/45791) Reorder plasma and tritium fire reactions (#45791)
* [47106](https://github.com/space-wizards/space-station-14/pull/47106) Adjust air alarm thresholds (#47106)
* [47107](https://github.com/space-wizards/space-station-14/pull/47107) Disable refunds when buying guardian deck on Wiz Grimoire (#47107)
* [46098](https://github.com/space-wizards/space-station-14/pull/46098) Revive #42760. Sort sensors in the monitoring console in the same order as the crew manifest (#46098)
* [47114](https://github.com/space-wizards/space-station-14/pull/47114) Block some ling abilities while on fire (#47114)
* [47073](https://github.com/space-wizards/space-station-14/pull/47073) Gunshot sound effects pass (#47073)
  * `Peperos`: look at the 2nd pass
* [46957](https://github.com/space-wizards/space-station-14/pull/46957) Gave Admin Actions Sprites (#46957)
* [47123](https://github.com/space-wizards/space-station-14/pull/47123) Stable RR + Horrorform microbalance (#47123)
* [46155](https://github.com/space-wizards/space-station-14/pull/46155) Cleanup: Resolve most obsolete DamageChangedEvent warnings. (#46155)
* [46657](https://github.com/space-wizards/space-station-14/pull/46657) Minor fixes for CentComm Official (#46657)
* [44006](https://github.com/space-wizards/space-station-14/pull/44006) conveyor belt corner ported to wizden (#44006)
* [47124](https://github.com/space-wizards/space-station-14/pull/47124) A few new changeling sound effects. (#47124)
* [47040](https://github.com/space-wizards/space-station-14/pull/47040) Add mech entry sound (#47040)
* [47006](https://github.com/space-wizards/space-station-14/pull/47006) Doubled bloodstreams (#47006)
* [46961](https://github.com/space-wizards/space-station-14/pull/46961) Allow the makeshift laser to be crafted with small power cells (#46961)
* [47175](https://github.com/space-wizards/space-station-14/pull/47175) Clarify Ling Stuffs (#47175)
* [47150](https://github.com/space-wizards/space-station-14/pull/47150) Gunshot sound effects pass 2 (#47150)
  * `Peperos`: I’m not a fan of the laser weapons, they need another change
* [46736](https://github.com/space-wizards/space-station-14/pull/46736) Hitscan visuals moved to client (#46736)
* [47149](https://github.com/space-wizards/space-station-14/pull/47149) Ling Upgrades Part 1: Misc (#47149)
* [47187](https://github.com/space-wizards/space-station-14/pull/47187) Make dough recipes consistent (#47187)
* [47202](https://github.com/space-wizards/space-station-14/pull/47202) Admin PDA Health Analyzer BUFFS!!!!! (#47202)
* [47199](https://github.com/space-wizards/space-station-14/pull/47199) Fix Changeling Last Words (#47199)
* [46381](https://github.com/space-wizards/space-station-14/pull/46381) Reworks TEG thermodynamic efficiency (#46381)
* [41280](https://github.com/space-wizards/space-station-14/pull/41280) Add nanostraps to the Space Ninja + equipment tweaks (#41280)
* [40960](https://github.com/space-wizards/space-station-14/pull/40960) Add a kill limit objective to the Space Ninja antag (#40960)
* [47209](https://github.com/space-wizards/space-station-14/pull/47209) Prevent pacifists from attacking occupied vehicles and mechs (#47209)
* [47211](https://github.com/space-wizards/space-station-14/pull/47211) Service Borg Plant Analyzer (#47211)
* [46927](https://github.com/space-wizards/space-station-14/pull/46927) Rotatable cryopods (#46927)
* [46911](https://github.com/space-wizards/space-station-14/pull/46911) Genpop, Virology and Cloning station beacons (#46911)
  * `Nem`: We should discuss whether we should be adding prototypes for things not in the game. We carry a lot of cruft from removed concepts.
    * `Slam`: Virology, while not an active part of Medical gameplay, still tends to be an actively mapped location (if only because it has good vibes and future-proofing). Cloning is the least useful one, but still. I think these are fine. 
    * `ada`: I don’t think it’s a big deal. Prototypes should to be added separately from map PRs for the sake of downstreams, and even if they do go unused it’s not that concerning for this kind of entity to be left in the list.
    * `Peperos`: This is just QOL for mappers, a bunch of stuff like airlocks have a ton of protos just because there isn’t an easy way to select the access or the sprite for them. Even having stuff that isn’t in the game, but still is mapped, its just good to have.
* [46908](https://github.com/space-wizards/space-station-14/pull/46908) Allow Laser Weapon Beams to Go through Window Shutter, Like Regular Windows do (#46908)
* [47224](https://github.com/space-wizards/space-station-14/pull/47224) Ling Microbalance (#47224)
* [47068](https://github.com/space-wizards/space-station-14/pull/47068) Add Hike Habitat in to map rotation (#47068)
* [47195](https://github.com/space-wizards/space-station-14/pull/47195) Increase power drain on sirens. (#47195)
  * `Errant`: Would be neat if they had a way to keep the light flashing but without the (apparently more annoying) siren, at a lower power drain. To be able to keep the vibe going for longer, if the siren’s use is managed appropriately. 
* [47234](https://github.com/space-wizards/space-station-14/pull/47234) Add H.O.N.K. head part and custom construction sprites (#47234)
* [47070](https://github.com/space-wizards/space-station-14/pull/47070) Add mech equipment radial menu (#47070)
* [46298](https://github.com/space-wizards/space-station-14/pull/46298) AI can change default door interaction (#46298)
  * `Scar`: Truthfully great PR, but wouldnt it be better to allow for hotkey combinations for this instead? I guess just an implementation detail but we need to start worrying about action amounts.
* [47263](https://github.com/space-wizards/space-station-14/pull/47263) Add toggleable lights to mechs (#47263)
* [47267](https://github.com/space-wizards/space-station-14/pull/47267) port /tg/ mech light toggle sound (#47267)
* [47235](https://github.com/space-wizards/space-station-14/pull/47235) Make the suit sensor system only check the inventory's id slot (#47235)
* [47269](https://github.com/space-wizards/space-station-14/pull/47269) Emergency shuttle console sprite (#47269)
  * `Peperos`: I love this silly little sprite with a BIG BUTTON (im sad that it isn’t actually intractable)
* [47237](https://github.com/space-wizards/space-station-14/pull/47237) Make organs sellable again (#47237)
  * `Nem`: Brains must not be permitted to be sold as an RR method - needs to be fixed.
    * `Errant`: Does it make a *practical* difference, though? If you would be able to sell a brain, you could almost just as easily lose it somewhere already, never to be seen again
    * `Slam`: I do think Nem has a point; as long as an entity exists within the game, it’s discoverable, albeit unlikely. I have myself encountered random syndie implanters in chucked into space. People yeeted into space have been picked up by Salvagers. 
    * `ada`: If it’s truly a concern with how easily RR’ing a brain is by selling it, then of equal concern is how easy a brain can be eaten or feed to a mouse or cooked into a burger. 
* [47259](https://github.com/space-wizards/space-station-14/pull/47259) Disable cargo bounty print buttons during printing (#47259)
* [46447](https://github.com/space-wizards/space-station-14/pull/46447) Shutters can crush people, add door crushing sound (#46447)
  * `Peperos`: seems like this also allows crates and stuff to be crushed by airlocks now, which causes a bunch of crushing sounds to play. Also the sound just isn’t that great, doesn’t match the action well.
* [41347](https://github.com/space-wizards/space-station-14/pull/41347) add: round join panel is now visible in the character customization menu. (#41347)
* [47132](https://github.com/space-wizards/space-station-14/pull/47132) add singulo beacon and macrobomb to the dagd uplink. (#47132)
  * `Nem`: I don’t think these are really that fun or necessary but I’m not gonna start a fight over it.
    * `Peperos`: let have dagds have fun
* [47231](https://github.com/space-wizards/space-station-14/pull/47231) Make PTK cannons block bullets (#47231)
  * `Errant`: Shouldn’t this change rather be on ShuttleGunBase? We would want every other shuttle gun to collide when shot at, too
  * `Peperos`: I’m not sure if this was a proper fix for the problem that someone was just exploiting.
* [47020](https://github.com/space-wizards/space-station-14/pull/47020) Partial port of Carpmosia map votes (#47020)
  * `Nem`: I would like to run with this enabled post stable. Should have done it on lizard but forgot.
* [47274](https://github.com/space-wizards/space-station-14/pull/47274) Non gunshot gun sfx pass (#47274)
* [44349](https://github.com/space-wizards/space-station-14/pull/44349) Snap separated viewport to chat (#44349)
* [46266](https://github.com/space-wizards/space-station-14/pull/46266) Make Artifact Reagent Triggers Easier (#46266)
* [47255](https://github.com/space-wizards/space-station-14/pull/47255) Allow printing tech disks with alt click (#47255)
  * `Nem`: Not a fan of this at all - the tech disk printer being an end-game clickathon is a problem of its own and I don’t think making the clicking faster and easier is the correct approach.
  * `Slam`: Gut feeling says better option is to enter the number of disks you want to print and then it automatically prints the disks over time. 
  * `ada`: I don’t think printing tech disks is a gameloop we should keep and I don’t love encouraging it, but at least in the short term improving the UI to cut out the spam clicking altogether is preferable.
* [47347](https://github.com/space-wizards/space-station-14/pull/47347) Make arcade machines quieter. (#47347)
  * `Peperos`: Was this necessary?
* [44763](https://github.com/space-wizards/space-station-14/pull/44763) Tweak/add Salvage debris ambience (#44763)
* [47349](https://github.com/space-wizards/space-station-14/pull/47349) Prevent mech servicing while occupied (#47349)
* [46769](https://github.com/space-wizards/space-station-14/pull/46769) Add construction recipes for diagonal shuttle and directional/corner uranium windows (#46769)
* [40219](https://github.com/space-wizards/space-station-14/pull/40219) Mobs scatter all held items when gibbed (#40219)
  * `Nem`: Love the vibe, based on the videos might be a bit too much force on the scatter though.
    * `Errant`: If you try, they have apparently been tuned way down compared to what the video shows. Everything stays within an area smaller than 2x2 tiles. If anything, I think it should be boosted a bit
    * `Scar`: I love how “explosive” it feels, seeing an emagged recycler drift into a person through a wall and having them splatter across the room is amazing (no further context)
  * `Peperos`: Butchering creatures causes this as well which is… just strange, might need to be tweaked just for butchering
* [47270](https://github.com/space-wizards/space-station-14/pull/47270) Add power consumption while moving for mechs (#47270)
* [46742](https://github.com/space-wizards/space-station-14/pull/46742) Chance for Envelopes to Spawn in Filing Cabinets (#46742)
  * `Nem`: Good thought but envelopes should probably be craftable from paper.
  * `Slam`: Porky no loss doss?
* [46410](https://github.com/space-wizards/space-station-14/pull/46410) Remodels teg power ramping (#46410)
* [47379](https://github.com/space-wizards/space-station-14/pull/47379) Default space/map light color (#47379)
  * `Peperos`: i hate linear hacking… thank goodness Sloth fixed it
* [47346](https://github.com/space-wizards/space-station-14/pull/47346) Adjust Plant maximum heat temperature tolerance to above Humanoid Body temperature levels (#47346)
* [47417](https://github.com/space-wizards/space-station-14/pull/47417) Fix PA UI (#47417)
* [47369](https://github.com/space-wizards/space-station-14/pull/47369) Fix cutting bread and foods gibbing (#47369)
* [47357](https://github.com/space-wizards/space-station-14/pull/47357) Plant harvesting with slicing tools (#47357)
* [38371](https://github.com/space-wizards/space-station-14/pull/38371) Inserted item grinder visuals (#38371)
* [46815](https://github.com/space-wizards/space-station-14/pull/46815) Add a reagent that speeds up reagent metabolization while sleeping (#46815)
  * `aada`: Experimental PR that should be reverted. The sleeping condition turned out to be pretty hard to meet and ultimately would make healing slower even if the reagent was buffed.
  * **ACTION:** Scar reverts this PR so he gets to keep the status effect in code for Changeling purposes.

# Question Time!


Releases since the last non-squashed PR: 1


# Shitpost Corner

mrrrrp - UpAndLeaves (John Maintainer)