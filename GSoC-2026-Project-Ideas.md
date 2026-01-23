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
This project invites contributors to systematically evaluate Mesa's current capabilities for implementing complex agent behaviors grounded in established behavioral theories. Rather than immediately building new infrastructure, the focus is on understanding what Mesa can already do well, where friction exists, and what targeted improvements would benefit the broadest range of users. Through creating example models, documenting findings, and comparing approaches with other ABM platforms, this project will produce both practical resources for the Mesa community and a roadmap for future development.

#### Motivation
Agent-based modeling often requires agents with sophisticated behavioral patterns—animals balancing survival needs, humans making economic decisions, or entities learning from experience. Behavioral theories from psychology, economics, and AI provide well-established frameworks for modeling such behaviors, including Belief-Desire-Intention (BDI), needs-based architectures, stimulus-response patterns, and reinforcement learning approaches like SARSA. However, it remains unclear how effectively Mesa supports implementing these theories in practice. Modelers currently lack guidance on which behavioral patterns Mesa handles gracefully, which require workarounds, and which are genuinely difficult to express. This project addresses that gap by producing concrete evidence through implementation rather than speculation.

#### Historical context
Mesa has evolved significantly from its origins as a simple discrete-time step framework. The introduction of the DiscreteEventScheduler and DEVSimulator opened possibilities for flexible timing and event-driven modeling. Recent community discussions have explored deeper behavioral concepts: continuous states that change smoothly over time rather than in discrete jumps ([[#2529](https://github.com/projectmesa/mesa/discussions/2529)](https://github.com/projectmesa/mesa/discussions/2529)), task-based modeling with durations, interruptions, and priorities ([[#2526](https://github.com/projectmesa/mesa/discussions/2526)](https://github.com/projectmesa/mesa/discussions/2526)), and a unified behavioral framework integrating state management, decision systems, and action execution ([[#2538](https://github.com/projectmesa/mesa/discussions/2538)](https://github.com/projectmesa/mesa/discussions/2538)). Experimental work on observables and signals ([[PR #2547](https://github.com/projectmesa/mesa/pull/2547)](https://github.com/projectmesa/mesa/pull/2547)) provides additional foundations. This project builds on these discussions by grounding them in practical implementation experience.

#### Overall goal
The primary goal is to produce a clear, evidence-based understanding of Mesa's strengths and limitations for behavioral modeling. This understanding should be captured in documentation, tutorials, and example models that serve both current users seeking to implement behavioral theories and future developers considering Mesa enhancements. A secondary goal is identifying one or more focused improvements—whether documentation, utility functions, or new building blocks—that would provide high value across multiple behavioral modeling approaches.

#### Potential approaches
Contributors have flexibility in how they structure their investigation, but a natural starting point is selecting two or three behavioral theories to explore in depth. For each theory, the contributor would attempt to implement a representative model in Mesa, documenting the experience: What patterns emerged naturally? What required awkward workarounds? What proved genuinely difficult or impossible? Example models might include a predator-prey simulation with needs-based behavior (hunger, fear, fatigue influencing decisions), a market model with BDI agents pursuing goals through deliberative reasoning, or a learning environment where agents adapt through reinforcement.

Where comparable implementations exist in other ABM frameworks (NetLogo, GAMA, Agents.jl, or domain-specific platforms), contributors should study and compare approaches. What abstractions do other platforms provide? How do Mesa implementations compare in terms of code clarity, performance, and expressiveness? These comparisons should inform recommendations rather than simply cataloging differences.

Based on implementation experience, contributors may propose and potentially implement targeted improvements to Mesa. These might range from documentation and tutorials to utility classes or patterns that simplify common behavioral modeling tasks. Any proposed additions should be justified by concrete evidence from the implementation work and designed to benefit users across multiple behavioral theories rather than serving narrow use cases.

#### Possible outcomes
A successful project could produce several types of contributions. Example models submitted as PRs to mesa-examples would provide templates for behavioral modeling approaches. Documentation in the form of tutorials or guides would help users understand how to implement various behavioral theories in Mesa. Discussion posts synthesizing findings would inform the Mesa development roadmap. Comparative analyses with other platforms would help users choose appropriate tools and help developers identify valuable features. Optionally, one or more PRs to Mesa core or mesa-examples could introduce building blocks—perhaps utilities for state management, decision-making patterns, or task coordination—that emerged as broadly useful during the investigation. The specific balance among these outcomes should reflect what the contributor discovers during their work.

#### Skills eequired
Contributors should have solid Python programming experience and familiarity with object-oriented design patterns. Prior experience with agent-based modeling concepts is valuable, whether through Mesa or other platforms. Interest in behavioral theories from psychology, economics, or artificial intelligence will help in selecting and implementing meaningful examples. Experience with technical writing will support the documentation aspects of the project. Familiarity with other ABM platforms (NetLogo, GAMA, Agents.jl) is helpful for comparison work but not required.

#### Getting Started
Begin by reading the linked discussions ([[#2529](https://github.com/projectmesa/mesa/discussions/2529)](https://github.com/projectmesa/mesa/discussions/2529), [[#2526](https://github.com/projectmesa/mesa/discussions/2526)](https://github.com/projectmesa/mesa/discussions/2526), [[#2538](https://github.com/projectmesa/mesa/discussions/2538)](https://github.com/projectmesa/mesa/discussions/2538)) to understand the community's current thinking on behavioral modeling. Explore Mesa's existing capabilities, particularly the experimental DEVS module and signals/observables work. Implement a simple behavioral model—perhaps extending the classic Wolf-Sheep model with basic needs-based decision making—to get hands-on experience with current Mesa patterns. Review the mesa-examples repository to understand existing model styles and contribution patterns. Consider which behavioral theories interest you most and what kinds of models would effectively test Mesa's capabilities. Engaging with the Mesa community through GitHub discussions or the Mesa chat will help refine your proposal and connect you with mentors familiar with these topics.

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
