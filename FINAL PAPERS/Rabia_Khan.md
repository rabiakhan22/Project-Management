# NightRun: An Open-Source App for Safer Night Runs

Rabia Khan, Fall 2026, [LinkedIn](https://www.linkedin.com/in/rabiankhan)

## Introduction

I love running, and with classes, meetings, and everything else in my week, the time I actually have free to run is usually at night. A lot of nights, though, I would get my shoes on, get ready to go, and then talk myself out of it because I didn’t want to go alone. I would text friends to see if anyone wanted to come, and usually nobody was free at the same time. Sometimes I went anyway and spent the whole run second-guessing my route or sharing my location with someone. Sometimes I just stayed in.

What I eventually realized is that motivation was never the problem. I wanted to run. What was missing was other people to run with, and I knew I couldn’t be the only woman on campus dealing with this.

The data backs that up. In a 2016 Runner’s World survey of more than 2,500 women, 43% said they experienced harassment while running at least sometimes, compared to 4% of men (Time, 2016b), and 60% said potential threats discouraged them from running at night (Time, 2016a). When Runner’s World surveyed runners again in 2019, 84% of the women said they had experienced some form of harassment while running, 67% said they were at least sometimes worried about being physically attacked, and 16% said they had feared for their lives on a run (CBC News, 2019). The advice women usually get is “don’t run alone,” but nothing makes that easy. Popular apps like Strava and Nike Run Club are built for tracking miles, not for finding someone to run with tonight.

That gap is why I want to build NightRun. NightRun is an open-source app that matches women into small, verified running groups based on pace, schedule, and location, with live check-ins built in. In this paper I describe the project, its roadmap, and how I would manage it using three principles from this course: working open, community building, and agile development with strategy at multiple levels. I also discuss the technical debt and risks that come with building a safety app, and how I would manage them.

## Objectives

### Vision Statement

> For women who want to run at night but don’t feel safe alone, NightRun is an open-source app that matches nearby runners into small, verified groups by pace, schedule and location, with live check-ins built in, so an evening run means community and safety, not a choice between them.

The vision statement has three key parts. The target user is specific: women who want to run at night but don’t feel safe doing it alone. The solution is matching people into small, verified groups instead of a big public feed. And what separates NightRun from existing fitness apps is that safety and community are the core of the product, not add-on features. Everything else in this paper ties back to this statement.

### What NightRun Does

NightRun has three core features, and the MVP is intentionally limited to these three:

1. **Match.** A runner opens the app and says she wants to run around 8:30pm, at about a 10-minute mile, near campus. The app places her in a small group of three to six women nearby who want the same thing.
2. **Verify.** Before anyone can join a group, they complete ID and photo verification, because a safety app is only as safe as the people on it. After each run, members can rate the experience, which builds trust over time.
3. **Check in.** During the run, the group shares live location. Everyone checks in at the start and the finish, and if someone misses a check-in, her emergency contact gets an alert.

### Open Canvas

I first scoped NightRun using the Open Canvas. The Open Canvas comes out of Mozilla’s open leadership training, adapted from the Lean Canvas; what makes it different is that it assumes the project will be community-based and powered by volunteer contributions (Mozilla Foundation, n.d.). It also pushes you to define a Minimum Viable Product, and if a project doesn’t fit on the canvas, that’s a sign the scope is too big. Table 1 summarizes my canvas.

**Table 1.** NightRun Open Canvas summary.

| Section | NightRun |
| --- | --- |
| Problem | Women avoid running at night due to safety concerns; it’s hard to find runners with a matching pace and schedule on short notice; existing apps track runs but don’t help form groups |
| Solution | Real-time matching by pace, location and time; ID verification; live location and check-ins |
| Unique value proposition | Small, verified groups so an evening run means community and safety |
| Key metrics | Runs matched and completed per week, repeat usage, time-to-match, check-in completion rate |
| User profiles | Early adopters: college women at UIUC who already run; later, women 18–35 in active running communities |
| User channels | Campus running clubs, rec centers, student orgs, social media, local running stores |
| Resources required | Web app, verification service, maps API, design and development time |
| Contributor profiles | Developers, UX designers, campus ambassadors, safety advisors |
| Contributor channels | CS and design student orgs, hackathons, running clubs |

### Why Open Source?

For a safety app, I believe open source is essential, not optional. First, transparency: if I’m asking women to share their live location at night, they should be able to see exactly what the app does with that data. With open code, anyone can check. Second, other campuses or running clubs could fork NightRun and run their own version with their own routes and safety partners. Third, the people who feel this problem most, women runners, can directly shape what gets built. Finally, working open means the project doesn’t disappear when I graduate or step away, because the documentation, issues, and contributors keep it going.

## Vision Statement & Roadmap

NightRun’s first 12 weeks are planned as five phases, shown in the swimlane workflow map in Figure 1. The map has four lanes (project lead, dev team, run leads, and runners), so every step shows who owns it, and each phase ends in a milestone tied to a version number. The two feedback arrows show where runners’ input flows back to the dev team: after the demo, and after the pilot runs.

<table>
<tr><td><img src="Rabia_Khan_Workflow.png" width="800" alt="NightRun swimlane workflow map with lanes for project lead, dev team, run leads and runners across five phases over 12 weeks"></td></tr>
<tr><td><b>Figure 1.</b> NightRun swimlane workflow map: five phases over 12 weeks, with milestones tied to version numbers.</td></tr>
</table>

1. **Weeks 1–2, Discussion (milestone: scope set).** Runners fill out an interest survey, and the project lead runs a kickoff hackathon to gather ideas. The lead then sets the MVP scope and assigns roles. Any good idea that is out of scope becomes a GitHub issue for later instead of being lost or squeezed in.
2. **Weeks 3–4, Demo (v0.1).** The dev team builds a demo of matching and check-ins, and runners test it. Their feedback goes directly into Sprint 1.
3. **Weeks 5–7, Sprint 1 (v1.0).** The dev team builds V1 with the core safety features: verification, live location, and alerts. At the same time, the team recruits run leads, who set the safety rules for group runs.
4. **Weeks 8–10, Pilot and Sprint 2 (v1.1).** Run leads host weekly group runs at UIUC and runners join them. What the pilot reveals feeds into Sprint 2 for fixes and new features. If the pilot shows a safety problem, such as check-ins failing in a certain area, the fix doesn’t wait for the end of the sprint; it ships right away as a patch release.
5. **Weeks 11–12, Review (v2.0).** The project lead reviews the pilot results, the dev team builds V2, and NightRun opens to all UIUC runners.

### Strategy at Multiple Levels

To keep the roadmap connected to day-to-day work, I am using the three levels of organizational strategy from our planning and organizing lecture (Alicea, 2026a). Program-level strategy covers the long-term goals of the whole effort, unit-level strategy covers what each working group does to reach them, and functional-level strategy covers the day-to-day tasks. Table 2 shows how this applies to NightRun.

**Table 2.** Strategy at multiple levels for NightRun.

| Level | NightRun |
| --- | --- |
| Program | A NightRun chapter on every Big Ten campus; a trusted, open safety tool for women runners |
| Unit | Dev, design, community and safety teams each own sprint goals (e.g., the safety team signs off on the alert flow before v1.0.0) |
| Functional | GitHub issues with an owner, a label and a deadline (e.g., “Check-in alert doesn’t send when the phone is in low-power mode”) |

## Principle 1: Working Open

The first principle I am applying is working open. Everything about NightRun happens in public: the code, the decisions, and the roadmap, so anyone can see where the project stands and jump in.

### Version Control and Issue Tracking

All code lives in a public GitHub repository under an open-source license, with a README that explains the project and a CONTRIBUTING guide that tells a new person exactly how to get started. In class we saw that tracking tasks in spreadsheets or assigning them over email works for one person but becomes chaotic once multiple teams are involved (Alicea, 2026a). Instead, NightRun uses GitHub Issues as its ticketing system. Every bug or feature gets a unique issue number, an owner, and a team label, and its status and history are recorded automatically. For example, an issue might read: “Check-in alert doesn’t send if the phone is in low-power mode.” It would be labeled for the dev team and the safety team, assigned to a developer, linked to the pull request that fixes it, and closed only after the safety team confirms the fix.

### Semantic Versioning and Documentation

Releases follow semantic versioning, which is why each milestone in Figure 1 has a version number. The number itself tells people what changed: a major version for big or breaking changes, a minor version for new features, and a patch version for fixes (Preston-Werner, n.d.). This is especially useful during the campus pilot. When a runner sees v1.1.3, she knows it is a fix to v1.1, not a whole new app. Each release comes with a changelog.

Documentation is public too: meeting notes, progress reports, the roadmap, and the privacy policy. For a safety app, being open about how decisions get made is how you build trust. If someone wants to know why location data is deleted after each run, the answer should be in a document they can read, not in a private group chat.

### Automation, With a Human in the Loop

NightRun will also use automation to keep the project running smoothly. Bots can welcome first-time contributors, add labels to new issues, and run automated tests on every pull request, and GitHub’s Dependabot can flag outdated or vulnerable dependencies (GitHub, n.d.). This saves maintainers time and keeps quality consistent. But automation has a downside in open-source communities: too much of it can make a project feel cold or over-managed, and newcomers who only ever hear from a bot may not come back. So NightRun has two rules. A real person reviews any code that touches safety, verification, or location, and every first-time contributor gets a human reply, not just an automated one.

## Principle 2: Community Building

The second principle is community building. NightRun actually has two communities to build: the runners who use it and the contributors who build it. Both matter, because a matching app with no runners nearby doesn’t work, and an open-source project with no contributors stalls.

### Runners: Ambassadors and Trust Levels

For runners, I would start with campus ambassadors from running clubs and student organizations to seed the first groups at UIUC. Ambassadors already have running friends and credibility, so they can get the first groups going and give honest feedback during the pilot.

To scale safely, I would borrow the idea of trust levels from Discourse. Discourse uses trust levels to sandbox new users while they learn how a community works, and to give experienced users more abilities over time so the community can help moderate itself (Atwood, 2018). In NightRun, a new member would start with basic access, such as joining groups organized by others. After several completed runs with good ratings, she could create her own groups. Long-standing members with strong records could become run leads who help moderate and onboard new runners. This matters for a safety app because trust should be earned, not assumed, and because the only moderation that scales is moderation shared with the community.

### Contributors: Hackathons and a Learning Culture

For contributors, I would kick things off with a hackathon to recruit CS and design students, and later hold a hackathon at the start of each major version. The hackathon flow follows what we discussed in class: ideas get pitched, the team checks whether each one is worth pursuing, out-of-scope ideas become GitHub issues, and the team builds a demo and writes a short report afterward about what will keep the project going. Good first issues would be tagged in the repository so new contributors always have a clear, small place to start.

The design side of NightRun is also a draw for contributors. The check-in and alert flows need to work in one tap, in the dark, possibly while someone is out of breath. That is a real UX challenge, and framing it that way helps attract designers who want interesting problems.

### Safety Partners and Holistic Project Management

I would also bring in campus safety partners as advisors on the check-in and alert features. This connects to holistic project management, which emphasizes involving people at every level of an organization to get the input and commitment needed for lasting change (Solinger, 2004). For NightRun, that means the people closest to the problem, runners and campus safety staff, shape the product alongside developers instead of only being consulted at the end.

## Principle 3: Agile, Scrum, and Maker Culture

The third principle is agile development, specifically Scrum. Scrum is built on short, time-boxed sprints, regular reflection, and continuous improvement, which makes it a good fit for a small, fast-moving team (Drumond, n.d.). NightRun runs on two-week sprints. Each sprint starts with planning, where the team pulls issues from the backlog based on the roadmap, and ends with a review and a retrospective. Daily stand-ups are kept to 15 minutes and focus on blockers, not just status updates.

I chose agile because NightRun has a lot of uncertainty that only real use can resolve. I don’t know yet how women will actually use matching, which features they will trust, or where check-ins will fail. Agile lets the team ship a small version, learn from it, and adjust, instead of building the whole thing based on guesses. It also keeps the design and development teams working in parallel and checking in with each other often, which avoids having two sets of work that don’t fit together at the end.

### Maker Culture: The First Version Is Not Final

I am also borrowing from maker culture. Makers value openness and community, learn by doing, and accept that imperfection is part of the process (Craig, 2015). In class we discussed how the first version of a build is not the final one, and that it is normal for it to be rough and improve over time (Alicea, 2026b). For NightRun, this means the v1.0.0 launch is not the finish line. It is the point where we start learning from real women running real routes, which will teach us more than planning ever could.

### Avoiding Scope Creep

Agile can still go wrong if the team keeps adding features. In class we used Jurassic Park as an example of an ambitious vision that kept growing until it became unmanageable (Alicea, 2026b). NightRun avoids this by locking the MVP to its three core features. Any new idea, no matter how good, becomes a backlog issue and is considered after the pilot.

## Technical Debt and Risks

Technical debt is a metaphor Ward Cunningham introduced in 1992: shortcuts that save time now create extra work later, like interest on a loan (Fowler, 2019). Not all debt is bad. Taking on debt is reasonable as long as you understand it and have a plan to pay it back (Allman, 2012). Every project starts with some debt, so the goal for NightRun is to choose its debt on purpose. Table 3 summarizes the three types of debt from our course and how I would manage each.

**Table 3.** Technical debt in NightRun.

| Type | Where it shows up | How I would manage it |
| --- | --- | --- |
| Purposely-created | Building a progressive web app on Firebase to ship the MVP fast | Keep data logic in our own layer; log every shortcut as a GitHub issue |
| Obsolete | Maps or verification APIs get deprecated or change pricing | Choose mature, well-documented tools; Dependabot alerts |
| Unknown | Problems only real runs reveal, such as phones pausing location in the background | Pilot on one campus first; fixes ship as patch releases |

**Purposely-created debt.** I would build NightRun as a progressive web app using React and Firebase, with a third-party maps API and verification service. This gets the MVP out quickly and works on any phone without an app store, but it creates dependence on Firebase. To manage that, NightRun keeps its data logic in a separate layer so the backend could be swapped later, and every deliberate shortcut is logged as a GitHub issue so it isn’t forgotten.

**Obsolete debt.** Tools we depend on can change under us. Unity showed how this happens in 2023, when it announced a fee charged every time a game was installed, which angered developers who had built their games on the engine (NPR, 2023). After the backlash, Unity reversed course and dropped the fee for games built on current versions (TechCrunch, 2023). NightRun depends on outside services in the same way, so I would choose mature, well-documented tools and use Dependabot to flag outdated dependencies before they become a problem.

**Unknown debt.** Some problems won’t appear until real people use the app. For example, some phones pause location tracking when an app runs in the background, which could break check-ins. This is exactly why NightRun pilots on one campus before expanding, and why safety fixes ship immediately as patch releases.

### Other Risks

Two non-technical risks matter just as much. The first is privacy. NightRun handles the live location of women at night, which is extremely sensitive data. Location is only shared within the group, it is deleted after each run, and because the code is open, anyone can verify that. The second is density: matching fails if there aren’t enough runners nearby. Launching on one campus first, with ambassadors seeding the first groups, builds enough density before expanding.

## How People Can Get Involved

A project like NightRun only works if people want to join it, so every type of person should have a clear, low-effort way in:

- **Runners** can join a pilot run and tell us what feels safe and what doesn’t.
- **Developers** can pick up a “good first issue” on GitHub, such as matching, maps, or notifications.
- **Designers** can help build check-in and alert flows that work in one tap, in the dark.
- **Organizers** can become campus ambassadors and start a NightRun group in their club or student organization.

The goal is that nobody has to figure out how to contribute on their own; the door is already open.

## Conclusion

NightRun started from a problem I live with: wanting to run at night but not wanting to go alone. Survey data shows that many women share that fear, and existing apps don’t solve it. NightRun addresses it by matching women into small, verified groups with live check-ins, and it is open source because a safety app has to earn trust.

Working open, through a public repository, issue tracking, semantic versioning, public documentation, and careful automation, makes the project transparent and easy to join. Community building, through campus ambassadors, trust levels, hackathons, and safety partners, grows both the runners and the contributors the project depends on. Agile and Scrum, combined with strategy at multiple levels and a maker mindset, let a small team ship a first version quickly and improve it based on real runs. Managing technical debt on purpose, and planning for privacy and scope creep, keeps the project sustainable as it grows. Together, these principles give NightRun a realistic path from a 12-week pilot at UIUC to a tool that women on other campuses can adopt, adapt, and help build.

## References

Alicea, B. (2026a). *Tools for planning and organizing: Strategy at multiple levels and ticketing systems* [Lecture slides]. Integrative Project Management, University of Illinois Urbana-Champaign.

Alicea, B. (2026b). *Non-software engineering project challenges* [Lecture slides]. Integrative Project Management, University of Illinois Urbana-Champaign.

Allman, E. (2012). Managing technical debt. *ACM Queue*. https://queue.acm.org/detail.cfm?id=2168798

Atwood, J. (2018, June). Understanding Discourse trust levels. Discourse Blog. https://blog.discourse.org/2018/06/understanding-discourse-trust-levels/

CBC News. (2019). Why so many women feel unsafe when they run. https://www.cbc.ca/1.5289133

Craig, W. (2015, February 27). What is “maker culture,” and how can you put it to work? *Forbes*. https://www.forbes.com/sites/williamcraig/2015/02/27/what-is-maker-culture-and-how-can-you-put-it-to-work/

Drumond, C. (n.d.). What is Scrum? Atlassian. https://www.atlassian.com/agile/scrum

Fowler, M. (2019). Technical debt. https://martinfowler.com/bliki/TechnicalDebt.html

GitHub. (n.d.). About Dependabot. GitHub Docs. https://docs.github.com/en/code-security/dependabot

Mozilla Foundation. (n.d.). Develop an open project strategy with Open Canvas. Open Leadership Training Series. https://mozilla.github.io/open-leadership-training-series/articles/opening-your-project/develop-an-open-project-strategy-with-open-canvas

NPR. (2023, September 19). The video game industry is in uproar over a software pricing change. Here’s why. https://www.npr.org/2023/09/19/1200415400/unity-engine-price-video-games-developers

Preston-Werner, T. (n.d.). Semantic Versioning 2.0.0. https://semver.org

Solinger, T. (2004). The whole works. *PM Network, 18*(9), 24–30.

TechCrunch. (2023, September 22). Unity U-turns on controversial runtime fee and begs forgiveness. https://techcrunch.com/2023/09/22/unity-u-turns-on-controversial-runtime-fee-and-begs-forgiveness

Time. (2016a). Majority of female joggers experience harassment while running. https://time.com/4548022/women-jogging-harassment-study

Time. (2016b). Street harassment of women runners. https://time.com/4569800/street-harassment-runners
