# Trial Maintainer Procedure

Trial maintainers are the bridge from contributor to maintainer that allows us to promote talent. Even though it involves limited staff permissions and access, the trial maintainer role by itself should not be viewed as a **junior** staff member role - it is a procedure through which we ensure our expanding team can work together and make coherent design decisions. 

This document focuses on the common process for trial maintainers of any specialization. Trial maintainers may have additional requirements and procedures for special areas (mapping, art, etc). Refer to sub-department documentation.

## Selection

Contributors interested in becoming a maintainer will make an application on the forums.

The Content Director holds the right to reject troll/spam/poorly made applications. If the applicant disagrees with the dismissal of their application, they may appeal the decision through a staff complaint.

Once an application is received, a linked maintainer internal topic on Discourse must be created within one week. This should be done by Content Director but may be delegated to any qualified staff member. The person who creates the thread (the Thread Owner) is responsible for ensuring the performance of this process related to application review, voting and communication prior to acceptance.

After application review topic is created - its author must request the following role-specific feedback on the applicant:

1. Moderators are requested to check for any relevant notes
    1. Interpersonal issues
    2. Discussion issues
2.  Game admins are requested to check for any relevant notes
    1. Game bans
    2. Behavioral concerns
3. If already staff, a member of the SM team is DM’d
    1. Any SM actions that may be of relevance
4. References listed in the application are DM'd
    1. Should leave their perspective on applicant

// TODO: ask Crazybrain about workflow automation

The results of these checks should be added to the topic. After all relevant information is provided, the Thread Owner creates the poll for application evaluation. This poll should be announced explicitly in #staff-announcements with a maintainer ping. 
This poll must be 
* Non-anonymous
* Provide ability for voters to change their vote while the poll is open
* Run for one week
* Have these options
    * Accept
    * Neutral
    * Decline

* If neutral is above 50% of the total, the vote fails.
* If decline exceeds 25% of the total, the vote fails.

Any maintainer voting to decline should leave a comment or DM to the Content Director explaining why. It does not need to be in-depth but will integrate into failure justification. 

As votes can be changed during the voting period, the Content Director should facilitate comments to ensure the reasoning is well explained. This should inform the other voters and serve as a discussion point to address potential issues the concerned voter expresses.

If a trial candidate is possibly a priority due to applying for an area in which we lack critical expertise or is high value/high skill candidate, a second vote is added to the topic as a simple yes/no. If this vote passes, the trial will be placed at the head of the queue and should be considered a priority pick.

If a vote fails, justification will be shared with the candidate on their application page, or via DM if the reasoning is sensitive. This feedback should be provided in as positive a way as possible. They may reapply after six months, or a shorter period if the Content Director feels the deficiencies can be improved rapidly.

If a vote passes, the candidate is informed and added to the queue of trials.

The topic is then archived and hidden to ensure any sensitive feedback is kept private.

Trials are added to a list of approved applications as a queue - priority applicants, then the oldest applicant. Trials are selected by a volunteering primary and secondary mentor in queued order. The primary mentor must match the same specialization as the trial. Any non-trial maintainer may volunteer to be a mentor.

Should the primary mentor become unavailable, the secondary mentor automatically becomes primary and a new secondary is recruited. Maintainers may be secondary mentors for as many trials as they feel comfortable supporting, but primary mentors must be one to one.

## Trial Process

Trial maintainers perform the function of full maintainers in respective area, with several restrictions:

* Trial maintainer PR approval does not count towards merge requirement unless PR is also approved by non-trial maintainer.
* Once given trial maintainer GitHub permissions, any preexisting reviews will now show as a full approval. These must be revisited and do not count towards merge requirements.
* Access to codermin and grafana are prohibited.
    * Any activities requiring these tools must be facilitated by a full maintainer.

Upon onboarding a Trial Maintainer, a private mentoring thread under the `#maintainers` channel in discord will be created for the trial and their mentors. The primary mentor is responsible for linking them the procedures for maintainers and ensuring they are aware of them. This thread will be used to conduct reviews, answer questions privately and provide guidance.

As soon as possible, one or both of the mentors will hold a VC or real time chat with the new trial to directly demonstrate the process of reviewing and merging a PR. This is also the correct time to go over the provided documentation and ensure the trial is familiar with where to look for information.

At least once every week the mentors will evaluate GitHub reviews made by a trial, providing both guidance on the quality of the review and merging the PR if applicable. This does not require the mentor to fully review the PR themselves. This is done to check overall trial progress, highlight problems and determine if there are any problems with code comprehension or design knowledge. The primary mentor is expected to perform the bulk of the work, with the secondary briefly double checking and agreeing. Discussion between the mentors in case of disagreement should be settled in personal mentoring thread of trial maintainer.

If there are areas of weakness, the mentors should hold VCs or active conversations in mentoring thread with the trial and provide guidance.

## Graduation

To graduate, a trial must have proven themselves to be responsible and understand the correct process for reviewing and merging PRs as well as understanding the limitations of their own capabilities.

There is no maximum duration of a trial, but the nominal duration is two months. The trial must be at least a week with one weekly checkup.

Once the primary mentor feels that the trial is ready to graduate, they consult with the secondary mentor. If both mentors agree, an **__anonymous__** vote for all maintainers is then started with following options:

* Graduate
* Continue Mentoring
* Abstain

That runs for three days. Abstain votes have no effect.

* If neutral is above 50% of the total, the vote fails.
* If "Continue Mentoring" exceeds 25% of the total, the vote fails.

After graduation, the newly endorsed maintainer should be encouraged to revisit any PRs they reviewed prior to graduation and ensure that they stand behind their review and correct any deficiencies.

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
* Missing for more then 2 months without prior notice to their mentor

Any problems should prove sufficiently severe or persistent to serve as a reason to confirm trial failure. A failed trial is not inherently disqualifying a reapplication, but should be considered if they make a new application. They may reapply after six months.
