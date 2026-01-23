_Work in progress_

Tentative projects & Leads

* Behavioral framework (Medium/Large) (@EwoutH/@quaquel)
* Mesa-Geo Update (Medium/Large) (@wang-boyu/@jackiekazil)
* Mesa-LLM iteration to push to production (Medium) (@colinfrisch/@jackiekazil)
* Meta Agents (Medium) (@tpike3/@EwoutH)
* Mesa Examples - GSoC contributor (Small/Medium) (Jackie/@EwoutH)

More info:
- [Mesa's Google Summer of Code 2026 guide](https://github.com/mesa/mesa/wiki/Google-Summer-of-Code-2026)
- [GSoC 2026 ideas discussion](https://github.com/mesa/mesa/discussions/2927)

## Extended descriptions
### Behavioral framework
#### Summary
This project evaluates how well Mesa currently supports building agent models based on established behavioral theories. The suggested approach is hands-on: implement example models, document what works and what doesn't, and identify improvements that would help the most users. When similar models exist in other ABM platforms, compare and learn from them.

#### Motivation
Many agent-based models need agents with realistic behavioral patterns—animals balancing hunger and fear, people making economic decisions, or entities learning from experience. Theories like Belief-Desire-Intention (BDI), needs-based architectures, and reinforcement learning provide proven frameworks for this. But we don't have a clear picture of how well Mesa supports these patterns today. This project finds out through actual implementation rather than guesswork.

#### Historical context
Mesa started with simple discrete time steps but has grown more capable. The DiscreteEventScheduler and DEVSimulator enable flexible timing and event-driven modeling. Recent discussions have explored continuous states ([#2529](https://github.com/projectmesa/mesa/discussions/2529)), tasks with duration and interruption ([#2526](https://github.com/projectmesa/mesa/discussions/2526)),  and a unified behavioral framework ([#2538](https://github.com/projectmesa/mesa/discussions/2538)). Experimental work on observables and signals ([PR #2547](https://github.com/projectmesa/mesa/pull/2547)) adds more building blocks. This project aims to move these discussions forward with practical experience.

#### Overall goal
Produce a clear picture of what Mesa does well and where it falls short for behavioral modeling. Capture this in example models, tutorials, and documentation that help current users and guide future development. Optionally, propose and implement focused improvements that benefit multiple behavioral modeling approaches.

#### Potential approaches
Pick two or three behavioral theories to explore. For each, build an example model in Mesa and document the experience: What was easy? What needed workarounds? What was genuinely hard? Good candidates include predator-prey with needs-based behavior, market agents using BDI reasoning, or learning agents using reinforcement approaches.

Where comparable models exist in NetLogo, GAMA, Agents.jl, or other platforms, study how they solve the same problems. What can Mesa learn from their approaches?

Based on what you find, you might propose targeted improvements: documentation, utility functions, or new components. Any additions should be justified by your implementation experience and useful across multiple behavioral theories, not just one narrow case.

#### Possible outcomes
* Example models as PRs to mesa-examples
* Tutorials showing how to implement behavioral theories in Mesa
* Documentation of what works, what's awkward, and what's missing
* Comparisons with other ABM platforms
* Optionally, PRs introducing broadly useful building blocks for behavioral modeling

#### Skills required
Contributors should have solid Python programming experience and familiarity with object-oriented design patterns. Prior experience with agent-based modeling concepts is valuable, whether through Mesa or other platforms. Interest in behavioral theories from psychology, economics, or artificial intelligence will help in selecting and implementing meaningful examples. Experience with technical writing will support the documentation aspects of the project. Familiarity with other ABM platforms (NetLogo, GAMA, Agents.jl) is helpful for comparison work but not required.

#### Getting Started
Read the linked discussions ([#2529](https://github.com/projectmesa/mesa/discussions/2529), [#2526](https://github.com/projectmesa/mesa/discussions/2526), [#2538](https://github.com/projectmesa/mesa/discussions/2538)) to understand current thinking. Explore Mesa's DEVS module and signals work. Try extending Wolf-Sheep with basic needs-based decisions to get hands-on experience. Look at mesa-examples to understand contribution patterns. Think about which behavioral theories interest you and what models would test Mesa effectively. Join the Mesa community on GitHub or chat to refine your ideas.

#### Suggested size
- Medium (focused on evaluation & documentation)
- Large (evaluation, documentation and feature implementation)
#### Mentors (committed)
- Ewout ter Hoeven (@EwoutH) & Jan Kwakkel (@quaquel)

## Geo Mesa Update 

* Size: (Medium/Large) 
* Leads: (@wang-boyu/@jackiekazil)

## Mesa LLMs iteration to push to production 

* Size: (Medium) 
* Leads: (@colinfrisch/@jackiekazil)

## Meta Agents 

* Size: (Medium) 
* Leads: (@tpike3/@EwoutH)

## Mesa Examples 

* Size: (Small/Medium) 
* Leads: (Jackie/@EwoutH)


Archive: 
Discussions: [Discussion #2927](https://github.com/mesa/mesa/discussions/2927) | [Matrix chat](https://matrix.to/#/#GSoC:matrix.org)
