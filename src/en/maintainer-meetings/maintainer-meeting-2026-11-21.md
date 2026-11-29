# 2026-11-21 Maintainer Meeting

## Maintainers In Attendance

* Fildrance
* Errant
* SlamBamActionman
* aada
* Nem

(add youtube link when there is one)

https://nextcloud.spacestation14.com/apps/files/files/00018898?dir=/Staff/Meeting%20recordings

# Topics

## Updating Freezes & Restrictions (Slam)

Our “Freezes & Restrictions” section is quite outdated. I wanna update it, but I also wanna make sure that every Maintainer in attendance can give it a thumbs up. You can find the relevant internal forum thread here: <https://forum.spacestation14.com/t/updating-freezes-restrictions/29432>

* No issues noted
* Respritening still pending discussion/vote

## Design Documentation (Slam)

One must imagine game designers happy.

Our current Design Doc process does not work. Docs are not getting merged because when that happens they are perceived as being carved in stone, which in turn makes reviews an exercise in dreadful perfectionism. Contributors don’t want to write docs because they don’t get reviewed or bikeshedded into hell. The docs we end up getting either don’t get implemented or if they do, implementation often deviates from the document (which is fine, but makes the document a bad reference point).

I’ve put forwards a design doc process here that tries to get around these issues by being playtest-focused; design docs should start as a playtest document, get evaluated via that playtest, and then (if feature approved) updated to act as a reference document once implementation is finished.

Internal thread here: <https://forum.spacestation14.com/t/design-docs-burning-skeleton-gif/29191>

 ![Proposed Design Doc flow](https://outline.spacestation14.com/api/files.get?sig=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJrZXkiOiJ1cGxvYWRzLzc4MzUyOTg5LWY0ZmQtNDNlMi04YjJiLTEyNmU4MWFkNmJiYi9lNzJlMTY0Yi0zZTkyLTQyODMtODBkZi00MTVkMTAyZDMwNTIvaW1hZ2UucG5nIiwidHlwZSI6ImF0dGFjaG1lbnQiLCJpYXQiOjE3OTU5OTA5ODUsImV4cCI6MTc5NjU5NTc4NX0.JNmYeQbt0WbmEbnmEcfbIiCNdnESR6LxAy4jVPodNsk " =2196x465")

* `Errant`: What happens if there is still dissent during release review, doesn't this make the design doc moot? Alternatively, does a design doc make maintainer consensus irrelevant? 
  * Area expert participation should reduce occurence of conflicts 
  * Pass docs through a maintainer meeting before they are accepted? 
  * Addresses the issue but might cause long delay with getting docs through 
    * **Action: Address it on forum**
  * **Action:** **Forum: "Could we have or set up systems to swap out maintainers if people go on break or otherwise stall out on stuff?"**

# Release Blockers

* None, wow

# I read through the PR list:

* Errant
* Nem
* aada

# PR List

134 merges, 44 to validate

* [42684](https://github.com/space-wizards/space-station-14/pull/42684) Readd the NT quark
  * `Errant`: Don’t we have a freeze on adding event shuttles? This PR states that the Quark was accidentally removed, but looking at said PR, this does not appear to be the case, it is specifically mentioned as becoming admin only.
* [46430](https://github.com/space-wizards/space-station-14/pull/46430) ERT Loadout Fill Fixes
* [45708](https://github.com/space-wizards/space-station-14/pull/45708) Carps love chomping on steel ❤️👄
* [46526](https://github.com/space-wizards/space-station-14/pull/46526) Fix defibrillator to act consistently for alive/critical UBC patient
* [46317](https://github.com/space-wizards/space-station-14/pull/46317) Added power cells to the exosuit fabricator.
* [46564](https://github.com/space-wizards/space-station-14/pull/46564) Change door bolting functions
* [46573](https://github.com/space-wizards/space-station-14/pull/46573) Renamed Syndicate Winter Coats + Updated Descriptions
* [46280](https://github.com/space-wizards/space-station-14/pull/46280) Fix for industrial reagent grinder duping
* [46411](https://github.com/space-wizards/space-station-14/pull/46411) Better Suffixes for airlocks in entity menu and small QOL improvments
* [46514](https://github.com/space-wizards/space-station-14/pull/46514) Chem bottles & Mayo fits in chemmaster/dispense/borghands etc.
* [45704](https://github.com/space-wizards/space-station-14/pull/45704) Fixes leporazine insufficiently warming cold people
* [44153](https://github.com/space-wizards/space-station-14/pull/44153) Fix dragon carps not being able to speak
  * `Errant`: Vote? I’m not completely convinced that we HAVE to revert this, but we definitely should talk about it. It’s a non-trivial change thematically, and probably has some balance implications too (dragon carps can now coordinate much better, pass intel to the dragon, etc. Does dragon need a buff? I don’t know, we should check). Furthermore, the reasons for the change are that it’s fun, and that it was like this in 13. The first argument feels overly general and could be applied to almost any proposed change. It also raises the question of why just dragon carps  specifically, if talking critters are better? As for the second, we never quite decided one way or the other if “this is how 13 did it” is a reason for us to follow or not, but it feels very strange to make a change like this after years just because 13 did it
  * `Nem`: Agree with Errant. I don't think the justification is there.
  * **Action: Errant start vote**
  * Possibility of giving carp their own language down the line so they can talk to each other but not the player? Not relevant/feasible right now
* [46321](https://github.com/space-wizards/space-station-14/pull/46321) Fix: add color clamping to markings that need it
* [43825](https://github.com/space-wizards/space-station-14/pull/43825) Added uranium and tranq drum mags to emaged autolathe and emaged seclathe
* [46607](https://github.com/space-wizards/space-station-14/pull/46607) Make pyrocotton an ignition source
* [46617](https://github.com/space-wizards/space-station-14/pull/46617) Prevent Fleshtomb on rotten corpses
* [46568](https://github.com/space-wizards/space-station-14/pull/46568) Sushi update october
* [46373](https://github.com/space-wizards/space-station-14/pull/46373) Add wizard stamp to wizard's den
* [45916](https://github.com/space-wizards/space-station-14/pull/45916) Added Revamped Cog station
  * `Errant`: Shouldn’t we have changelog for adding a map to rotation?
    * It’s not in rotation, no action needed
* [44141](https://github.com/space-wizards/space-station-14/pull/44141) Attacking with ignition sources can ignite doused targets
* [46044](https://github.com/space-wizards/space-station-14/pull/46044) Examinable stamina damage
* [46620](https://github.com/space-wizards/space-station-14/pull/46620) Hike Habitat Real Version
  * `Errant`: Shouldn’t we have changelog for adding a map to rotation?
    * It’s not in rotation, no action needed
* [46589](https://github.com/space-wizards/space-station-14/pull/46589) New Aloe Mutations: Aloe Ignis and Dragon Tail
  * `Nem`: Not a fan of this being a single approval to add two new plants, a new medical chem and a new medical topical
    * **Action: Slam will talk to Pok**
* [46580](https://github.com/space-wizards/space-station-14/pull/46580) Make the amongus icon no longer crew
* [45185](https://github.com/space-wizards/space-station-14/pull/45185) Give the Syndicate Assault Borg a screwdriver
* [46566](https://github.com/space-wizards/space-station-14/pull/46566) Update UIs to show dates in year-month-day format
* [46121](https://github.com/space-wizards/space-station-14/pull/46121) Added Radial ItemSlots Menu to the Janitorial Trolley
* [46471](https://github.com/space-wizards/space-station-14/pull/46471) reverting stash size shrinkage, but preventing recursive secret stashing (along with stashing wrapped items)
* [46644](https://github.com/space-wizards/space-station-14/pull/46644) Minor fixes for default chameleon outfit
* [46673](https://github.com/space-wizards/space-station-14/pull/46673) Simplify guidebook's happiness recipe ratio for better readability
* [46660](https://github.com/space-wizards/space-station-14/pull/46660) Allow drawing liquids from mop buckets and janitorial trolleys with syringes
* [44766](https://github.com/space-wizards/space-station-14/pull/44766) Some ice crust changes
* [46575](https://github.com/space-wizards/space-station-14/pull/46575) Nerf Cak and Bread Dogs Into the Ground Because They Deserve It
* [46725](https://github.com/space-wizards/space-station-14/pull/46725) Reduce paper mass significantly
* [46738](https://github.com/space-wizards/space-station-14/pull/46738) Make Tesla Coils and Grounding Rods have circular collision shapes
* [46788](https://github.com/space-wizards/space-station-14/pull/46788) PR template reminder for breaking changes
* [46795](https://github.com/space-wizards/space-station-14/pull/46795) Consistent attack range for wide swings
* [46794](https://github.com/space-wizards/space-station-14/pull/46794) Prevent multiple ingestion events from taking place
* [46787](https://github.com/space-wizards/space-station-14/pull/46787) Increase uncuff timeout
* [46751](https://github.com/space-wizards/space-station-14/pull/46751) Rushed metabolism status effect
* [46799](https://github.com/space-wizards/space-station-14/pull/46799) Reward fleshtomb slightly more
* [46817](https://github.com/space-wizards/space-station-14/pull/46817) Most-of changeling objectives check for changelings to compete with
* [46821](https://github.com/space-wizards/space-station-14/pull/46821) Following changelings is now better
* [46809](https://github.com/space-wizards/space-station-14/pull/46809) Changeling tips
  * `Errant`: I have an issue with the joke tip “The Head of Security is a Changeling!“. Do we have any other tooltips that are just (satirical) misinformation? At least it should just be a suggestion that they *may* be, not a statement.
    * **Action: fix it on master, not urgent**


Bonus topic:

 See if we can get this PR through on staging? <https://github.com/space-wizards/space-station-14/pull/46828>

**Action: Fildrance to take a look**

# Question Time!

* Wiki? Yes, no, or maybe.
  * Long term yes, dev ops team has been busy recently with other stuff
  * Dev ops team are furries. Important to log.
* When does Peperos gets to be a maintainer
  * Just a week away
* skeleton removal
  * ~~Removing their skeletons kills people~~
  * Skeletons are too “DAGD-syndrome prone”
  * No active plans to remove skeletons, as far as we know?
  * Find some way to make them be more “minor crime” than “red eyes, kill mode”
  * Whitelists?
    * Players who go murderhobo with a skeleton are probably not new, so this would not likely help
  * Check their ghostrole text to change framing?
* how hard would it be to bring the mapping editor from starlight fork?
  * Depends on their licence and getting someone to review it
* Are there currently any discussions around new ghost roles? It seems to be community sentiment that they’re ass and being RR’d sucks because of that.
  * Not right now. Past ghost roles were sometimes well received, but turned out to not contribute much to the game
* Tracking each merged PR via github milestones. Automation will put them on the milestone. (This is kind of an abuse of the milestones feature, but, hey we are the bosses here not github)
  * Why is this in questiontime and not a meeting topic :3 
  * The idea needs some more development
  * Long technical discussion that I am not going to transcribe from voice when this came out of the blue
  * Would be useful to be able to better track which PR gets included in what release
  * Concernt that Milestones are not exactly discoverable
* Is vibecoding still against rules?
  * Yes. We do not allow LLM generated code

Releases since the last non-squashed PR: 0 **😢**
