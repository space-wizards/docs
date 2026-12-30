# Trial Maintainer Procedure

Trial maintainers are the bridge from contributor to maintainer that allows us to promote talent. Even though it involves limited staff permissions and access, the trial maintainer role by itself should not be viewed as a **junior** staff member role - it is a procedure through which we ensure our expanding team can work together and make coherent design decisions. 

This document focuses on the common process for trial maintainers of any specialization. Trial maintainers may have additional requirements and procedures for special areas (mapping, art, etc). Refer to sub-department documentation.

The key words "*must*", "*must not*", "*required*", "*shall*", "*shall not*", "*should*", "*should not*", "*recommended*", "*may*", and "*optional*" in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## Selection

Contributors interested in becoming a maintainer *must* submit an application on the forums.

The Content Director *may* reject troll, spam, or poorly made applications. If the applicant disagrees with the dismissal of their application, they *may* appeal the decision through a staff complaint.

Once an application is received, a linked maintainer internal topic on Discourse *must* be created expediently, which *should* be within one week. The Content Director *should* create the topic, but *may* delegate this task to any qualified staff member. The person who creates the thread (the Thread Owner) *must* ensure the performance of this process related to application review, voting and communication prior to acceptance.

After the application review topic is created, its author *must* request the following role-specific feedback on the applicant:

1. Moderators are requested to check for any relevant notes
    1. Interpersonal issues
    2. Discussion issues
2.  Game admins are requested to check for any relevant notes
    1. Game bans
    2. Behavioral concerns
3. If the applicant is already staff, a member of the SM team is DM’d
    1. Any SM actions that may be of relevance
4. References listed in the application *must* be direct-messaged
    1. Should provide their personal vouch (with any reservations) for the applicant

The results of these checks *should* be added to the topic. After all relevant information is provided, the Thread Owner *must* create the poll for application evaluation. This poll *should* be announced explicitly in `#staff-announcements` with a maintainer ping.
This poll *must* be:

* Non-anonymous
* Provide ability for voters to change their vote while the poll is open
* Run for one week
* Have these options
    * Accept
    * Neutral
    * Decline

TEMPLATE FOR VOTES (MAKE SURE TO PUT PROPER CLOSED DATE AND ENSURE VOTERS GROUP IS PROPER!)

```
[poll type=regular results=always public=true chartType=bar groups=maintainers close=2026-12-26T21:00:00.000Z]
# Do we accept this trial maintainer application?
* Accept
* Neutral
* Decline
[/poll]
```

* Neutral votes are converted to the Decline count at a rate of 0.1 per Neutral.
* If Decline exceeds 25% of the total, the vote *must* be counted as failed.

Any maintainer voting to decline *must* leave a comment or DM to the Content Director explaining why. It does not need to be in-depth but will integrate into failure justification.

As votes can be changed during the voting period, the Content Director *may* facilitate comments to ensure the reasoning is well explained. This should inform the other voters and serve as a discussion point to address potential issues the concerned voter expresses.

If a trial candidate is possibly a priority due to applying for an area in which we lack critical expertise or is a high-value/high-skill candidate, a second simple yes/no vote *must* be added to the topic. If this vote passes, the trial *must* be placed at the head of the queue and should be considered a priority pick.

If a vote fails, justification *must* be shared with the candidate on their application page, or via direct message if the reasoning is sensitive. This feedback *must* be provided in as positive a way as possible. They *may* reapply after six months, or after a shorter period if the Content Director determines that the deficiencies can be improved rapidly.

If a vote passes, the candidate *must* be informed that they are accepted, pending a mentor, and have been added to the queue of trials.

The topic *must* then be archived and hidden to ensure any sensitive feedback is kept private.

Trials *must* be added to a queue of approved applications, with priority applicants first and then the oldest applicant. Trials *must* be selected by a volunteering primary and secondary mentor in queued order. The primary mentor *must* match the same specialization as the trial, if it is possible. Any non-trial maintainer *may* volunteer to be a mentor.

If the primary mentor becomes unavailable, the secondary mentor automatically becomes primary and a new secondary *must* be recruited. Maintainers *may* be secondary mentors for as many trials as they feel comfortable supporting, but primary mentors *must* be limited to one trial at a time.

## Trial Process

Trial maintainers perform the function of full maintainers in respective area, with several restrictions:

* Trial maintainer PR approval *must not* count towards the merge requirement unless the PR is also approved by a non-trial maintainer.
* Once trial maintainer GitHub permissions are granted, any preexisting reviews will show as full approvals. These reviews *must* be revisited and *must not* count towards merge requirements.
* Access to codermin and Grafana is prohibited.
    * Any activities requiring these tools *must* be facilitated by a full maintainer.

Upon onboarding a Trial Maintainer, a private mentoring thread under the `#maintainers` Discord channel *must* be created for the trial and their mentors. The primary mentor *must* link the trial to the maintainer procedures and ensure they are aware of them. This thread *should* be used to conduct reviews, answer questions privately, and provide guidance.

As soon as possible, one or both mentors *must* hold a VC or real-time chat with the new trial to directly demonstrate the process of reviewing and merging a PR. This is also the correct time to go over the organization documentation and ensure the trial is familiar with where to look for information.

At least once every week, the mentors *must* evaluate GitHub reviews made by a trial, providing both guidance on the quality of the review and merging the PR if applicable. This does not require the mentor to fully review the PR themselves. This evaluation is intended to check overall trial progress, highlight problems, and determine whether there are any issues with code comprehension or design knowledge. The primary mentor is expected to perform the bulk of the work, with the secondary briefly double-checking and agreeing. Mentors *must* settle disagreements in the mentors private thread - 'Mentors Even More Secret Room'.

If there are areas of weakness, the mentors *should* hold voice or active conversations in the mentoring thread with the trial and provide guidance.

## Graduation

To graduate, a trial must have proven themselves to be responsible and understand the correct process for reviewing and merging PRs as well as understanding the limitations of their own capabilities.

There is no maximum duration of a trial, but the nominal duration is two months. The trial *must* last at least one week and include at least one weekly checkup.

Once the primary mentor feels that the trial is ready to graduate, they *must* consult with the secondary mentor. If both mentors agree, an **__anonymous__** vote for all maintainers *must* then be started with the following options:

* Graduate
* Continue Mentoring
* Abstain

TEMPLATE FOR VOTES (MAKE SURE TO PUT PROPER CLOSED DATE AND ENSURE VOTERS GROUP IS PROPER!)

```
[poll type=regular results=always public=false chartType=bar groups=maintainers close=2026-12-26T21:00:00.000Z]
# Do we graduate trial maintainer?
* Graduate
* Continue Mentoring
* Abstain
[/poll]
```

The vote *must* run for three days. Abstain votes have no effect.

* If Abstain is above 50% of the total, the vote *must* be counted as failed.
* If "Continue Mentoring" exceeds 25% of the total, the vote *must* be counted as failed.

After graduation, the newly endorsed maintainer *should* revisit any PRs they reviewed prior to graduation and ensure that they stand behind their review and correct any deficiencies.

## Failing

The key criteria for failing the trial period are:

* Breach of trust - the team places trust in trials while providing access to internal information and presentation as member of the organization during code review and in public channels. 
Examples of problematic behavior:
    * Leaking information from private channels
    * Conduct that reflect poorly on the organization
    * Picking fights with fellow staff or contributors
    * Undermining the work of staff or contributors
* Inability to work as part of a team - we are a team, first and foremost. We work together to make a coherent game. 
Examples of problematic behavior:
    * Making unilateral decisions based on judgement that is not aligned with team consensus 
    * Actively encouraging contributors to participate in designs that violate design pillars
    * Undermining workgroup authorities by approving or encouraging contributions against their decisions
* Lack of care
    * Unserious attitude towards reviewing and approving 
    * Blatantly poor-quality testing
* Missing for more than 2 months without prior notice to their mentor

Any problems should prove sufficiently severe or persistent to serve as a reason to confirm trial failure. A failed trial is not inherently disqualifying for a reapplication, but should be considered if they make a new application. They *may* reapply after six months.
