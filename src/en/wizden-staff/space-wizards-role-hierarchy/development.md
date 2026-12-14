# Development

# Areas of Responsibility

The Development branch of Wizard’s Den handles the majority of coding and development for Space Station 14, as well as infrastructure upkeep. This branch is split up between SS14 and Engine maintainers who overlap through the two directors of this branch.

![Org Chart](../../assets/images/wizden-staff/WizdenOrgChart.png)

# Roles

## Content Director

The Content Director manages the Content side of the game development, the proverbial “Space Station 14” as a game.

## Technical Director

The Technical Director manages the Engine and infrastructure parts of the game development. They are responsible for Robust Toolbox as well as any services that DevOps provides.  

## Wiki Manager / Wiki Lead

The Wiki Manager and Wiki Lead roles are the staff responsible for the Space Station 14 Wiki. This involves ensuring the wiki is up to date with the latest information and of high quality. 

## SS14 Maintainer / Lead SS14 Maintainer / Trial SS14 Maintainer

The SS14 Maintainer role is responsible for the development of Space Station 14 as a game with the space-station-14 Content repository. The SS14 Maintainer and Lead SS14 Maintainer roles are collective roles with sub-roles within them, each sub-role having a corresponding Lead role. The Trial SS14 Maintainer role is shared across all trials.

Being an SS14 Maintainer comes with some responsibilities:

* Reviewing and merging pull requests
* Ensuring quality code and design of game features and system
* Assisting contributors with area knowledge

The SS14 Maintainer role contains the following sub-roles:

### Art Maintainer

The Art Maintainer role has final merge permissions on any PRs to the repo that include changes or additions to sprites or lobby backgrounds.

### Audio Maintainer

The Audio Maintainer role has final merge permissions on any PRs to the repo that include changes or additions to audio files. 

### UI Maintainer

The UI Maintainer role has final merge permissions on any PRs to the repo that include changes or additions to UI. 

### Mapping Maintainer

The Map Maintainer role has final merge permissions on any PRs to the repo which add, or tweak existing maps. 

### Content Maintainer

The Content Maintainer role is responsible for design and code submissions to the repo, and have merge permissions for PRs not related to any of the other Maintainer sub-roles. Some Content Maintainers may specialize in code, while others may specialize in design, and some may do both. 

Of note is the Workgroup system, which may grant additional responsibilities to a Content Maintainer. 

## Producer / Lead Producer

The Producer and Lead Producer roles are the staff responsible for facilitating development across the entire organization. They are responsible for ensuring releases happen on time, that projects are properly tracked and coordinating features between developers. Whereas Directors manage the policies and procedures of the organization, and Leads assist their respective teams, Producers are the ones actioning the day-to-day tasks.

It’s worth making the distinction that producers track tasks, but don’t decide tasks. They might bring up tasks that are necessary to prioritize (such as key features, blocking bugs) but as a volunteer project, it is still up to individual developers what to work on.

Producers, and underlying roles, are shared between the Content Director and Technical Director.

### Triager

A Triager is a non-staff position scoped to sorting and evaluating GitHub issues and pull requests. This is a important task to ensure SS14 Maintainers can easily work with pull requests that are suitable for them. 

## Docs Assurance

The Docs Assurance role is a cross-org role meant to assist with the quality of our documentation, both internal and external. They can be called on by any team of the org to help with ensuring that text is correct, easily legible and suits the intended format. The Docs Assurance role does not make decisions in terms of design; their duty is ensuring policy, procedure and design documentation reads well. 

## Quality Assurance

The Quality Assurance role is a staff role targeting manual testing of game features and builds. While we pride ourselves on having a robust CI/CD pipeline, due to the immersive sim-aspect of our game, it is only natural that certain bugs will not be revealed unless the game goes through thorough testing. QA works together with Producers, Testers and Triagers in ensuring that there are people testing the game and that the issues they find are properly tracked, replicated and up to date. 

## Engine Maintainer / Lead Engine Maintainer / Trial Engine Maintainer

The Engine Maintainer role has final merge permissions on any PRs which are directed towards the Robust Toolbox engine or submodules.

## DevOps / DevOps Lead

The DevOps role is responsible for the upkeep of core infrastructure services, as well as the management of development tools and sites. 

## CI/CD Assurance

The CI/CD Assurance role is responsible for ensuring that repository tests run as they should and monitoring for “heistentests”, as well as any necessary Github actions. It’s key to note that while CI/CD Assurance monitors these tests, they are *not* the people responsible for fixing them, just that they are accurately tracked and run.

## Security Team

The Security Team role is responsible for dealing with security issues in the codebase. This role works closed-off from the rest of development to ensure there are no security leaks that may jeopardize the safety of player information. They also assist the BEAM Team with admin queries. 

## Non-Staff Roles

### Wiki Editor

A Wiki Editor is a non-staff position for any person who assists with editing the wiki.

### Map Owner

A Map Owner is a non-staff position for any contributor who is currently actively maintaining a map in the game. Merge conflicts are very easy to occur with map files, which is why Map Owners are deferred to when making changes to maps, and should be asked if there’s any current work in progress before new work is done on a map.

### Contributor

A Contributor is a non-staff position for any person who has contributed content to any of the GitHub repositories.  

### Tester

A Tester is a non-staff position for those who assist Quality Assurance in finding bugs and issues with game builds. Not every player is a Tester; this is a position specifically for those who work together with QA.
