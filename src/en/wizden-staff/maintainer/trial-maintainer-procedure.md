# Trial Maintainer Procedure

This document explains core procedures, related to trial maintainers. Trial maintainers are the bridge from contributor to maintainer that allows us to promote talent. Even tho it involves providing limited permissions, trial maintainer role by itself should not be viewed as a **junior** staff member role - it is a procedure through which we try our best to ensure our team can work together and bring up cohasive design decisions. 

This document centers around things all sub-specialities have in common, which are core for all trial maintainers. Role of trial maintainer CAN have some specifics when we are talking about maintaining special areas (mapping, art, etc). For such cases navigate to of sub-departments documentation.


## Selection

Contributors interested in becoming a maintainer will make an application on the forums.


Content director holds right to reject troll/spam/poorly made applications on-spot (on a condition that if applicant would consider such rejection unjustified - they can appeal to Staff Managers with staff complaint).

Once an application is received, a maintainer internal topic on Discourse, linked to it, should be created in less then week. This should be done by Content Director. This activity can be delegated. We expect person who opens topic to follow through the rest of activities, related to application review.

After application review topic is created - its author should request following role-specific feedback on applicant:

1. Moderators are requested to check for any relevant notes
    1. Interpersonal issues
    2. Discussion issues
2.  Game admins are requested to check for any relevant notes
    1. Game bans
    2. Behavioral concerns
3. If already staff, a member of the SM team is DM’d
    1. Any SM actions that may be of relevance
4. People who are marked in application as the ones who can vouch for applicant
    1. Should leave thair perspective on applicant

// TODO: ask Crazybrain about workflow automation

The results of these checks should be added to the topic. After collecting it all - author for **application review topic** is expected to add poll for application evaluation. Created poll should be announced explicitly in #staff-announcements. Votes should be non-anonymous, they should provide ability to change votes until votes are closed, votes should be running for one week, and have following options:

* Accept
* Neutral
* Decline

Rules for reading votes are as follows: 
* If neutral is above 50% of the total, the vote fails.
* If decline exceeds 25% of the total, the vote fails.

Any maintainer voting to decline should leave a comment or DM to the Content Director explaining why. It does not need to be in-depth but will integrate into failure justification. 

As votes can be changed until closing, Directors can try mediate some solutions with maintainers who voted to decline application, if they would see such intervention needed (Goal of such activity is to find a solution for probable conflicts and problems, that would be fitting for all involved parties).

If a trial candidate is possibly a priority due to applying for an area, in which we lack critical expertise (and is high value/high skill candidate), a second vote is added to the topic as a simple yes/no. If this vote passes, the trial will be placed at the head of the queue and should be considered a priority pick.

If a vote fails, justification will be shared with the candidate on their application page, or via DM if the reasoning is sensitive. This feedback should be provided in as positive a way as possible. They may reapply after six months (Content Director have right to change this down to two months, if situation justifies it).

If a vote passes, the candidate is informed and added to the queue of trials.

The topic is then archived and hidden to ensure any sensitive feedback is kept private.

Trials gets picked from list of approved applications as a queue - oldest applied should get picked fist (with exception of priority picks, mentioned above). TODO: VOTE IF PICK OLDEST IS OKAY WITH EVERYONE!!!. Trials gets picked by a volunteering primary and secondary mentor. The primary mentor must match the same specialization as the trial. Any non-trial maintainer can be mentor.

Should the primary mentor become unavailable, the secondary mentor automatically becomes primary and a new secondary is recruited. Maintainers may be secondary mentors for as many trials as they feel comfortable supporting, but primary mentors must be one to one.

## Trial Process

Trial maintainers perform the function of full maintainers in respective area, with several restrictions:

* Trial maintainer PR approval does not count towards merge requirement, unless PR is also approved by non-trial maintainer.
* Due to technical limitations of github, upon being promoted to trial maintainer, all previous reviews of contributor would start looking like normal team member reviews - old reviews should be considered provisional until reviewed by a mentor
* Access to codermin and grafana are prohibited - ask devops or full maintainers for help if this is required 

Upon providing proper permissions to newly recruited Trial Maintainer, a private **mentoring thread** will be created for the trial and their mentors under #maintainers channel in discord. The primary mentor is responsible for linking them the procedures for maintainers and ensuring they are aware of them. This thread will be used to conduct reviews, answer questions privately and provide guidance.

As soon as possible, one or both of the mentors will hold a VC or real time chat with the new trial to directly demonstrate the process of reviewing and merging a PR. This is also the correct time to go over the provided documentation and ensure the trial is familiar with where to look for information.

At least once every week, the mentors will evaluate GitHub reviews, made by a trial, providing both guidance on the quality of the review and merging the PR if applicable. There is no need for full re-reviews, and mostly is done to check overall progress, highlight problems, test if there are any problems with design approaches. The primary mentor is expected to perform the bulk of the work, with the secondary briefly double checking and agreeing. Discussion between the mentors in case of disagreement should be settled in personal **mentoring thread** of trail maintainer.

If there are areas of weakness, the mentors should hold VCs or active conversations in **mentoring thread** with the trial and provide guidance.

## Graduation


To graduate, a trial must have proven themselves to be responsible and understand the correct process for reviewing and merging PRs as well as understanding the limitations of their own capabilities.

There is no maximum duration of a trial, but the nominal duration is two months. The trial must be at least a week with one weekly checkup.

Once the primary mentor feels that the trial is ready to graduate, they consult with the secondary mentor. If both mentors agree, an **__anonymous__** vote for all maintainers is then started with following options:

* Graduate
* Continue Mentoring
* Abstain

That runs for three days. Abstain votes have no effect.

Rules for reading votes are as follows: 
* If neutral is above 50% of the total, the vote fails.
* If "Continue Mentoring" exceeds 25% of the total, the vote fails.

After graduation, Trials should be encouraged to revisit any PRs they reviewed prior to being accepted as maintainers and ensure that they stand behind their input, or make corrections


## Failing

The key criteria for failing the trial period are:

* Breach of trust - breaking the trust that organization gave you by providing access to internal information and ability to represent it using code review and as a voice in public channels (examples - leaking information from private channels, getting involved in conflicts that reflect poorly on the organization, picking fights with colleagues, or undermining their work).
* Proven inability to work as part of a team - making deicisions based on judgement that splits too far from point of view team currently have (approving and actively encouraging contributors to participate in designs that are going against principles decidede by existing workgroups, or on which there were already official positions).
* Not giving a fuck about the project (careless attitude towards the things you approve, blatantly poor-quality testing, and similar issues).
* Missing for more then 2 months without prior notice of mentor

Said problems should be proven severe ENOUGH or systematical to serve as a reson to confirm trial failure. A failed trial is not inherently disqualifying a reapplication, but should be considered if they make a new application. They may reapply after six months.