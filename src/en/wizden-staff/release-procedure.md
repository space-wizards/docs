# Release Procedures

This page describes how our [releases](https://docs.spacestation14.com/en/general-development/codebase-info/releases.html) are handled in practice. We follow a monthly release cycle, where each month a release candidate is made on the staging branch. It goes through a review period where we also apply any necessary hotfixes or adjustments, and concludes with the publish of a new stable version at the end of the month. The contents of each stable version do not actually line up with the calendar months, but for convenience we refer to them by the months in which they were scheduled to be published.

```admonish info "Example"
>For example, the December release (`wizards-2026-12-v1`) is published on December 27th, but contains merges from November 19th to December 17th.  
>It is still the "December release" even if the publish is delayed until January 2.  
>If a subsequent stable hotfix is necessary in January before the next monthly release, it would be `wizards-2026-12-v2`.  
```

The release process is carried out by the Maintainers (mostly the Content Maintainers) and Producers (primarily the Release Coordinator)
>Release Coordinator (RC for short) is an informal, temporary role that the Producer team selects for each release cycle.  
>Most of the Producer team's tasks during the release procedure can be done by any one person, but repeatedly determining and communicating who will be that person for each step would just overcomplicate things. It is basically just "the producer who stands in front and does the things this time". The RC will keep track of and ensure the execution of all important steps, and serve as a central point of contact and organization for the release.  
>If necessary, the RC role can be handed over temporarily or for the rest of the duration of the release, in case the current RC cannot fully operate due to any problems. Having someone who can properly dedicate time to the release coordination is of utmost importance.

The dates, specified throughout this document, can be deviated from, if deemed necessary by the Producers. But they give baseline expectations for the schedule, and help determine when some part of the process should be considered overdue.

![Release process timeline](../assets/images/wizden-staff/publish-timeline.png)

## Weeks 0-2 of cycle – No tasks

Weeks 0-2 of the release cycle contain no special events related to our new release; PRs are merged to master, and important ones that should be included in the next release can be added to the Milestone. Because the release candidate is on the staging branch, Maintainers can merge to master during most of the release cycle without risk of disruption. Some caution should be exercised in the days right before a staging cutoff (see below).

[Hotfixes to the stable branch](https://docs.spacestation14.com/en/wizden-staff/maintainer/hotfix-procedure.html) can be made during any part of the release cycle, **and should have priority over release-related activities.**

>Why is there (sometimes) a Week 0?  
>The anchor for the entire schedule is that we put the Maintainer Meeting on the 3rd Saturday of the month.  
>That is Week 3 for the purposes of this procedure, and all other dates are determined from there.  
>But if the month started on a day after Thursday, then our "Week 3" will actually be the fourth week of the month.  
>In that case the first week of the month is Week 0, by our schedule.  
>This is unimportant, because there are no scheduled steps in the release cycle before Week 3.

## Week 3 of cycle – Release activities begin
No later than Week 3 Monday, the RC is chosen by the Producers.

The RC should start by creating a new instance of [the checklist](https://outline.spacestation14.com/settings/templates/release-check-list-Qacv6vN8XM) and should keep it up to date throughout the release process.

The checklist is a tool to make sure nothing is missed and to make it easier for other member of the team (everyone can see checklist current state) to follow along with the process. It does not take precedence over the release procedure described in this document, nor is it's completion mandatory for the release procedure to be completed successfully.

## Week 3 of cycle - Monday 19:00 UTC - Final stretch for merges

Going forward until staging cutoff, some discretion with merges should be exercised. Huge changes merged right before cutoff might result in unexpected code or balance issues that would immediately need to be hotfixed on the staging branch.

The Release Coordinator sends a reminder to all Maintainers about the upcoming release schedule, and identifies themselves as the RC for this release. This also serves as a last reminder for Maintainers to add any required Pull Requests to the Milestones as soon as possible. You can use the following message as a template to make the announcement:

>@Content Maintainer @Engine Maintainer Hello everyone, preparations for the <YYYY-MM> release begin this week. If you have any open PRs that you really need in this release, make sure it's been added to the current milestones so we can track it.  
>Please be mindful of what you merge in the next few days, to avoid potentially having to hotfix the release candidate. If possible, large or complex PRs should not be merged right before staging cutoff.  
>  
>Staging Cutoff - Thursday 19:00 UTC  
>Maintainer Meeting - Saturday 19:00 UTC  
>Release Publish - next week Sunday 19:00 UTC

Remember to put the correct date in the `<YYYY-MM>` bit.

Bonus points if you replace the UTC date-times in the message with [discord timestamps](https://sesh.fyi/timestamp/)

From this point until staging cutoff, the Producers track any remaining (or newly appearing) items inside release Milestone, and coordinate with people, who are assigned to them, or otherwise relevant Maintainers to get them reviewed and merged before cutoff.

## Week 3 of cycle - Thursday 19:00 UTC - Prepare the new release candidate

### 0. Review Milestones
The RC and Producers take a final look at the items in the release Milestone to identify any unmerged PRs.
* P1 (or less important) PRs should either:
   * be left out of the current release
   * delay staging cutoff until they are merged (if the PR is expected to be merged very shortly)
   * be ignored until after staging cutoff, then either merged directly to staging via hotfix rules or left out of the current release
* P3⁄4 PRs are release blockers, and must be merged before we can publish. This can be done by either:
   * delaying the staging cutoff (if the PR is expected to be merged very shortly)
   * merging the PR directly to staging **after** the cutoff via [hotfix rules](https://docs.spacestation14.com/en/wizden-staff/maintainer/hotfix-procedure.html)
* P0 PRs follow the [hotfix procedure](https://docs.spacestation14.com/en/wizden-staff/maintainer/hotfix-procedure.html), and should only be relevant here if they do not impact the current stable branch. Treat those PRs similarly to P3/4, with the difference that if they end up merged directly to staging, immediately also merge staging back to master so the fix deploys to the test server(s) as soon as possible.

### 1. Cut the staging branch

The RC creates the new release candidate. Run the [Rotate release milestone](https://github.com/space-wizards/space-station-14/actions/workflows/rotate-release-milestone.yml) workflow to update the staging branch, close the current Milestone tracker and generate the one for the NEXT release.

```admonish warning "Example"
> e.x. During the December release (wizards-2026-12-v1), run this workflow with January's version tag: "wizards-2027-01-v1"
```

What's really important here is that the date is in the title in the 'YYYY-MM' pattern. The script looks through open milestones and closes the one that matches this format.

* it merges `master` into `staging` with a merge commit and pushes it - the **oldest** commit in the update is `staging` right before that merge, the **newest** is the `master` commit that was merged in;
* it prints the commit range, the compare URL, the full list of commits (PRs) in that range, and a ready-to-paste Release Review Thread skeleton into the run summary (top of the run page)
* it closes latest release milestone that is still open, and opens a new one with the provided name

>If you need to do it manually:
>```
>git switch master
>git pull upstream master
>git rev-parse HEAD
>```
>Note down the displayed hash - the **newest** commit in the update
>
>```
>git switch staging
>git pull upstream staging
>git rev-parse HEAD
>```
>Note down the displayed hash - the **oldest** commit in the update
>
>```
>git merge master
>git push upstream staging
>```
>Go to https://github.com/space-wizards/space-station-14/milestones and close the current milestone, then create new one.

The staging branch is now the release candidate. Further merges into staging should only be done for the delayed items from this release Milestone, and follow the [Hotfix Procedure](https://docs.spacestation14.com/en/wizden-staff/maintainer/hotfix-procedure.html). The Maintainer Meeting may also call votes for some changes or reverts, these are described later.

### 2. Create the Outline doc and open the Release Review Thread

1. RC creates the upcoming Maintainer Meeting doc from the [template](https://outline.spacestation14.com/doc/20xx-xx-xx-maintainer-meeting-template-Pb5bwE11Ma).

   ((Change proc to create the main meeting for next month?, so staff can add topics and blockers in advance?))
   
2. RC creates the discord Release Review Thread in #maint-reviews, titled `YYYY-MM Release Review Thread`. Copy the skeleton from the cutoff workflow run summary: fill in the release date and the link to the Outline doc.
   > Manual setup:
   > * Title format: "YYYY-MM Release Review Thread"
   > * List the current commit range: <`oldest commit hash`> - <`newest commit hash`>
   > * Link the current commit range: `https://github.com/space-wizards/space-station-14/compare/<oldest commit hash>...<newest commit hash>`
   > * link the Maintainer Meeting doc you just opened

### 3. Add the list of Feature Changes to the Outline doc
To avoid constant votes and discussion threads throughout the month for every merge, we do not require full maintainer team review of every PR. But to still maintain team cohesion over these decisions, the feature changes in the release candidate are presented to one last review. A shortened list is created from the release's merges so that maintainers can save some time by not looking at merges with little or no player facing changes.

1. Make a formatted list of all merged PRs in the current release

   The summary of the finished "Rotate release milestone" workflow should contain the full list.

   > Alternatively, use this git command to get a raw list of all the merged PRs in this release: `git log --reverse --oneline b0387..71ac5` where `b0387` and `71ac5` are the oldest and newest commit hashes printed by the cutoff run summary. Note that **the very first line of this list must be deleted**, as that is actually the last merge of the previous release cycle, and we already reviewed it then.

   > Alternatively, use [this script](https://discord.com/channels/310555209753690112/909229454449078333/1350070411571757086) to generate the correctly formatted string for each PR

   No matter which method was used, the list must then be manually sorted and trimmed. The RC or a delegate checks the entire list one by one, and decides for every PR whether they can be skipped from the maintainer team review. Many bugfixes, internal refactors with no player-facing effects, and tiny changes like just fixing a stray pixel or minor UI tweaks do not need further review from the team. All other player facing changes, or bugfixes which can be argued to have notable gameplay-changing potential, must be included.

2. Add all these relevant PRs to the appropriate section of the Maintainer Meeting doc

3. Notify Maintainers in the discord 'Release Review Thread' that the meeting doc and review list are available.

>@Content Maintainer PR Review list is up, please go over the list and leave any notes you have. Reminder to please use the 'BLOCKER' keyword for PRs that you view as problematic and wish to revert or change before release.  
>Make sure to add yourself to the 'finished reviewing' section after looking at all of the items on the list.  
>As always, Maintainers are welcome to give the full unfiltered commit list a check to make sure we did not miss anything that should have been included. The full list is available on github, see the pinned post.

4. If we are doing a community update, the Community Team should be notified about the upcoming release.

>@Community Team please take a look at our new milestone <put link PR search with milestone in filter> and pick things for release notes!

## Until the Meeting - Review PRs in list

1. Maintainers and Producers add topics that need discussion to the Outline doc

2. Maintainers review the feature changes  
    Add any concerns/comments you have directly to the doc, you can also respond to other notes. 

    >BLOCKER items
    >
    >If something is unfinished/broken/etc. enough that Maintainers/Producers think it should not be in the current release (in its current state), add a note starting with "BLOCKER", followed by the concern or reasoning. You can further add what hotfix/conditions you think could salvage the PR in question for the current release, or if it should just be reverted outright.
    >
    >Using this unambiguous tag will help us have a smoother meeting and make the later vote/hotfix/revert process easier to decide.
    >If you do not mark your comment with BLOCKER, we will still go over it during the meeting but it will be treated as a "non-binding" lesser concern/suggestion/idea/future feature, not something that demands a vote. (If you will be at the meeting, you will still be able to change this to a BLOCKER then)
    >
    >Two such objections are required for a PR to go to a revert vote (see later in 'Feature Reviews, Revert votes' section).

    Blocker PRs, bugs and critical problems of other nature should be listed in Maintainer meeting document and be clearly visible.
    
    Once you finished reviewing, add yourself to the "finished reviewing" list in the doc.

3. Producers establish ahead of time who will be leading the maintainer meeting (facilitation of meeting, moving from topic-to-topic, calling out for participants to voice opinions, etc - referred as "host" role later on), who will record and take notes/update the doc during the meeting (split roles for more efficiency, when possible).

#### In Absentia

These comments also serve as the best way for staff who can't make it to the meeting to engage with the revert process in a fair way. If you can't show up but have a concern, leave a BLOCKER note along with your concern/reason/considerations; the meeting will not remove tags just because you are not there to argue for them. (Although if no one else seconds it before or during the meeting, then it will still not go to a vote)

## Week 3 Saturday 19:00 UTC - Maintainer Meeting

Ping all Maintainers on discord 1 hour before the meeting

>@Maintainer  meeting in 1 hour

Unless staff shows up on the hour, consider sending a second ping at that time.

>@Maintainer Maintainer meeting is starting!

Usually the Maintainer Meeting goes through Topics, then Feature Review, and ends with answering community questions.
Only the Feature Review part will be detailed in this procedure.

*Keep an eye on chat during the meeting for input by staff members who aren't on voice or don't want to interrupt.*

### Feature Reviews, Revert votes
The host of the meeting will go through any PRs that have comments and determine for each if they are just observations that might warrant some action in the future, or BLOCKERS which necessitate a vote (if they also get seconded). Other staff present may then speak for or against the concern or the PR.

If at least two Maintainers oppose a PR or want to change it, there will be a vote after the meeting. Decide and document **now** what the vote options will be. The default options should be "Keep PR" vs "Revert PR" for simplicity, but might be more specific options. Preferably the vote should always be only between two options. If the PR's author is present during the meeting, they may be consulted to hear their reasoning.

The Producers will run the votes once the meeting is over

### Hotfix votes
Optionally, some SIMPLE/straightforward changes to the PR may be suggested. Such as tweaking numbers to something **specific**, not just "it should do less damage", removing some specific, concrete part, or fixing a well-defined bug/issue. It should be discussed **who** will/might write this fix, not just hope that someone will start writing it afterward. It does not need to be set in stone or a volunteer from the meeting, but we should have some idea at least. The final deadline for the fix should be chosen right away.  
The vote should also specify what should happen to the feature if the voted changes do not get completed in time. This should probably mean a revert (otherwise the fix could just have waited until after the release).

```admonish warning "Reminder"
> All votes, whether for revert or hotfix, are RELEASE BLOCKERS. If some issue is minor enough that we could just release with it, then it might be better to just address it in the next release or hotfix it after release through the regular hotfix procedure.
```

### Evaluate active Feedback Pop-Up
Feedback Pop-Ups is a feature that allows us to request players ingame to provide feedback for specific topics/PRs. As part of the meeting, go through the current active `FeedbackPopup` protoypes in `Resources/Prototypes/FeedbackPopup/feedbackpopups.yml` and evaluate which should be removed, remain on master, or provided to the stable servers.

*No action is required* to have a pop-up remain only on the testing server, as the `PopupOrigin` property being set to `wizden_master` ensures it does not show on the stable servers. If a pop-up should be made visible on the stable servers, change the property to `wizden_master wizden_stable`.

## Right after the Meeting
Producers immediately start votes for blocked PRs. Open a Discourse thread in Internal/Maintainers and put all votes in it. Copy the summary of the situation from the meeting notes for anyone who was not present at the Meeting. The recording might not yet be available for review before votes have to be cast.

The votes should run for 2 days, so that every Maintainer can get their chance to vote. Each vote should have only two options plus Abstain: such as Keep/Revert/Abstain, Hotfix/Revert/Abstain, or Keep/Hotfix/Abstain. Abstain votes will not have any effect on the outcome; they merely serve to indicate that someone has seen the vote but is not participating.
>Binary votes leave no requirement for interpretation when they finish, so we don't need to have the Maintainer team assembled for closing up the release. Whoever is there can enact the results, even if alone, with no special pressure or responsibility for making "the correct call", since it has already been determined by (the best available) consensus.

Afterwards, link vote topics in Discord Release Review thread:
>@Content Maintainer @Engine Maintainer: Votes for reverts/hotfixes are up. Please make sure to leave a vote; it will be closed in 2 days.

## Week 4 - Before Release
Blocker issues are chased and resolved by Producers and Maintainers.

If any votes were started, work on their Revert or Hotifx PRs might begin before the vote has officially concluded, but they may not be merged before that time.

When the votes run out, the results are immediately evaluated and actioned by the Producers.
Each Maintainer vote counts the same, but in the case of a tie, Lead Maintainer votes decide. If it's still a tie, the Release Coordinator uses their own judgement, but should take the cautious option and consider the vote to mean REVERT or HOTFIX, as applicable.

* If a vote's result is KEEP, the PR is no longer considered a blocker even if we want to fix or adjust it later.
* If a vote's result is REVERT, create a PR to revert the feature from Staging. This does not require multiple Maintainer approvals - it already has approval from the vote.
* If a vote's result is HOTFIX and the hotfix was already completed and approved, merge it now. Note that while the concept of the fix has been approved by the vote, it might still be a good idea to have multiple Maintainers look at it before merging, depending on complexity and ambiguity.  
* If a vote's result is HOTFIX, and the hotfix is not yet completed or approved, Producers are tasked with ensuring that it gets completed before publish.

If any such action had to be taken, check if the changelog needs to be updated as well.
```admonish warning "Reminder"
> The Changelog of the stable version is updated at publish time, from the changelog entries on each merged PR.
> If a PR that was merged during this release cycle has to be reverted, add no changelog to the revert PR. Instead, remove the changelog entry from the original PR.
> If a PR that was merged during this release is altered, add no changelog to the hotfix PR. Instead, check to original PR's changelog and if necessary, reword it.
```
## Week 4 - Sunday, 19:00 UTC - The Official Release Time

If at Publish time some Blockers still remain, the RC consults any available Producers or Maintainers and decides whether the Blockers can be resolved on the spot (such as by entirely reverting a PR that was supposed to be changed) or if it is necessary to enter a Delay. It should be noted that complex/heavy fixes are highly discouraged, as the 'staging' branch does not have any testing servers.

If no blockers remain, go to The Release.

## Delay
If some Blockers remain and were severe enough to warrant Delaying the entire release, the RC should reach out to the participating teams to resolve the situation and go to Release as soon as possible.

## The Release

### 1. Merge Staging into Stable

Do not create a PR.
Use either [Myra's script](https://gist.github.com/VasilisThePikachu/762b90187a5f9a0cca3249cc335cab31)
or plain git:

```
git checkout staging
git pull upstream staging
git checkout stable
git pull upstream stable
git merge staging
git push upstream stable
```

### 2. Run Publish

Go to [github's web GUI](https://github.com/space-wizards/space-station-14/actions/workflows/publish.yml) and run the workflow with the stable branch. The release version tag must be provided and follows the format specified at the beginning (e.g. `wizards-2026-12-v1`)

![runpublish.png](../assets/images/wizden-staff/runpublish.png)


Make sure that the publish workflow finishes green, and check the changelog Discord channel to make sure new updates are published.

// TODO - need to add steps that will create a GitHub release record for the new release, ideally without any additional manual actions


### 3. Merge stable into master

The workflow should automatically create a backmerge PR for stable into master. It will be named "Stable to master sync after publish {version tag}".
You can merge this PR by yourself immediately without any additional approvals, but **DO NOT SQUASH IT**.

If there are merge conflicts at this step, note that you could publish stable before you get bogged down fixing the conflict for master, so the publish tests can run meanwhile.


### 4. (Recommended) Confirm that each server actually receives the new release after their next restart
Some servers in the past have failed to pull in the update due to unknown networking reasons. If this happens, contact the infra team to restart the afflicted server.

### 5. Announce that the release is out and all work on it is finished

Notify maintainers that all work related to the release is finished.

>@Content Maintainer @Engine Maintainer Release '<version>' has been completed; it's out on the CDN. If you notice any critical problems, please share them and make sure to prioritize hotfixes or reverts over other kinds of work.

The Release Coordinator is freed from their contract and may now touch grass. Producers and Maintainers monitor the success of the publish, paying extra attention to Admin and Downstream feedback. But any subsequent work falls under the regular maintainer or hotfix procedures, and is beyond the scope of this policy.