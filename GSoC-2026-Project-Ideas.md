_Work in progress_

Tentative projects & Leads

* [Behavioral framework](#behavioral-framework) (Medium/Large) (@EwoutH/@quaquel)
* [Mesa-Geo Update](#geo-mesa-update) (Medium/Large) (@wang-boyu/@jackiekazil)
* [Mesa-LLM iteration to push to production](#Mesa-LLMs-iteration-to-push-to-production) (Medium) (@colinfrisch/@jackiekazil)
* [Meta Agents](#meta-agents) (Medium) (@tpike3/@EwoutH)
* [Mesa Examples Revival](#reviving-mesa-examples) (Small/Medium) (Jackie/@EwoutH)

More info:
- [Mesa's Google Summer of Code 2026 guide](https://github.com/mesa/mesa/wiki/Google-Summer-of-Code-2026)
- [GSoC 2026 ideas discussion](https://github.com/mesa/mesa/discussions/2927)

# Extended descriptions
## Behavioral framework
### Summary
This project evaluates how well Mesa currently supports building agent models based on established behavioral theories. The suggested approach is hands-on: implement example models, document what works and what doesn't, and identify improvements that would help the most users. When similar models exist in other ABM platforms, compare and learn from them.

### Motivation
Many agent-based models need agents with realistic behavioral patterns - animals balancing hunger and fear, people making economic decisions, or entities learning from experience. Theories like Belief-Desire-Intention (BDI), needs-based architectures, and reinforcement learning provide proven frameworks for this. But we don't have a clear picture of how well Mesa supports these patterns today. This project finds out through actual implementation rather than guesswork.

### Historical context
Mesa started with simple discrete time steps but has grown more capable. The DiscreteEventScheduler and DEVSimulator enable flexible timing and event-driven modeling. Recent discussions have explored continuous states ([#2529](https://github.com/projectmesa/mesa/discussions/2529)), tasks with duration and interruption ([#2526](https://github.com/projectmesa/mesa/discussions/2526)),  and a unified behavioral framework ([#2538](https://github.com/projectmesa/mesa/discussions/2538)). Experimental work on observables and signals ([PR #2547](https://github.com/projectmesa/mesa/pull/2547)) adds more building blocks. This project aims to move these discussions forward with practical experience.

### Overall goal
Produce a clear picture of what Mesa does well and where it falls short for behavioral modeling. Capture this in example models, tutorials, and documentation that help current users and guide future development. Optionally, propose and implement focused improvements that benefit multiple behavioral modeling approaches.

### Potential approaches
Pick two or three behavioral theories to explore. For each, build an example model in Mesa and document the experience: What was easy? What needed workarounds? What was genuinely hard? Good candidates include predator-prey with needs-based behavior, market agents using BDI reasoning, or learning agents using reinforcement approaches.

Where comparable models exist in NetLogo, GAMA, Agents.jl, or other platforms, study how they solve the same problems. What can Mesa learn from their approaches?

Based on what you find, you might propose targeted improvements: documentation, utility functions, or new components. Any additions should be justified by your implementation experience and useful across multiple behavioral theories, not just one narrow case.

### Possible outcomes
* Example models as PRs to mesa-examples
* Tutorials showing how to implement behavioral theories in Mesa
* Documentation of what works, what's awkward, and what's missing
* Comparisons with other ABM platforms
* Optionally, PRs introducing broadly useful building blocks for behavioral modeling

### Useful skills
Contributors should have solid Python programming experience and familiarity with object-oriented design patterns. Prior experience with agent-based modeling concepts is valuable, whether through Mesa or other platforms. Interest in behavioral theories from psychology, economics, or artificial intelligence will help in selecting and implementing meaningful examples. Experience with technical writing will support the documentation aspects of the project. Familiarity with other ABM platforms (NetLogo, GAMA, Agents.jl) is helpful for comparison work but not required.

### Getting Started
Read the linked discussions ([#2529](https://github.com/projectmesa/mesa/discussions/2529), [#2526](https://github.com/projectmesa/mesa/discussions/2526), [#2538](https://github.com/projectmesa/mesa/discussions/2538)) to understand current thinking. Explore Mesa's DEVS module and signals work. Try extending Wolf-Sheep with basic needs-based decisions to get hands-on experience. Look at mesa-examples to understand contribution patterns. Think about which behavioral theories interest you and what models would test Mesa effectively. Join the Mesa community on GitHub or chat to refine your ideas.

### Suggested size
- Medium (focused on evaluation & documentation)
- Large (evaluation, documentation and feature implementation)
### Mentors (committed)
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

## Reviving Mesa-examples
### Summary
After moving core examples to the main Mesa repository ([#2358](https://github.com/projectmesa/mesa/pull/2358)), the [mesa-examples](https://github.com/projectmesa/mesa-examples) repository needs a clear purpose and sustainable maintenance strategy. This project defines what mesa-examples should be, makes it attractive to contribute to and use, and sets up systems to keep examples working over time.

### Motivation
Mesa-examples contains dozens of user-contributed models showcasing different Mesa features and ABM techniques. But without the core examples driving regular maintenance, the repository risks bit rot: examples breaking silently as Mesa evolves, outdated patterns persisting, and contributors uncertain whether their PRs will be reviewed. Meanwhile, users struggle to find examples relevant to their needs or trust that what they find actually works. A healthy examples ecosystem benefits everyone: users get working code to learn from, contributors get their work showcased, and Mesa gets real-world validation of its features.

### Historical Context
Examples were originally part of the main Mesa repository, then split into mesa-examples to reduce maintenance burden and encourage community contributions. In late 2024, core "seminal" examples (Boltzmann Wealth, Wolf-Sheep, Schelling, etc.) were moved back to Mesa ([#2349](https://github.com/projectmesa/mesa/pull/2349), [#2358](https://github.com/projectmesa/mesa/pull/2358)) where they receive full CI testing and guaranteed compatibility. This left mesa-examples as a "show and tell gallery" of community models, but without clear guidelines, testing infrastructure, or maintenance commitments. The tracking issue [#2364](https://github.com/projectmesa/mesa/issues/2364) documents the integration work done for core examples; similar attention is now needed for the community repository.

### Overall Goal
Transform mesa-examples into a thriving community gallery where contributors want to share their models, users can easily find and run working examples, and maintenance stays manageable. This means defining clear standards, building infrastructure to catch breakage early, improving discoverability, and lowering barriers to contribution.

### Potential Approaches
Several questions need answers, and a good proposal might focus on one or more:

* **Keeping examples working:** How do we ensure examples don't silently break? Options include pinned dependencies (requirements.txt or environment.yml per example), version compatibility markers, automated weekly CI against Mesa releases, or compatibility matrices showing which examples work with which Mesa versions.
* **Making contribution attractive:** What would make someone want to contribute an example? Clear templates, fast PR reviews, recognition (featured examples, contributor credits), lower standards than core Mesa (working > perfect), or themed contribution drives could help.
* **Improving discoverability:** How do users find relevant examples? Better categorization (by feature, complexity, domain), search/filter on a documentation site, integration with Mesa docs, or a gallery page with screenshots and descriptions could address this.
* **Sustainable maintenance:** What level of maintenance is realistic? Options range from "best effort, use environment files" to "community maintainers for categories" to "automated PRs for simple fixes." The answer shapes everything else.

Consider studying how other projects handle community examples: NetLogo's Models Library, Julia's model zoo repositories, or scikit-learn's examples gallery all offer lessons.

### Possible Outcomes
Depending on the approach, outcomes might include:

- Clear contribution guidelines and templates for mesa-examples
- CI/CD infrastructure that tests examples against Mesa releases
- Per-example environment files or version compatibility markers
- Improved README and documentation with better categorization
- A gallery or catalog page making examples browsable
- Automated tools (bots, scripts) to help maintain examples
- Migration of examples to updated patterns or Mesa versions
- Analysis of what's working in other ABM example ecosystems

The specific deliverables should match the problems you choose to tackle.

### Useful skills
Python packaging and dependency management. Familiarity with CI/CD systems (GitHub Actions). Experience with Mesa or willingness to learn quickly. Technical writing for documentation and guidelines.

### Getting Started
Browse [mesa-examples](https://github.com/projectmesa/mesa-examples) and try running several examples: note what works, what breaks, and what's confusing. Read the original discussion in [#2330](https://github.com/projectmesa/mesa/discussions/2330) and the core examples integration ([#2349](https://github.com/projectmesa/mesa/pull/2349), [#2358](https://github.com/projectmesa/mesa/pull/2358)) to understand the history. Look at open PRs and issues in mesa-examples to see what contributors want and where things are stuck. Compare with example galleries in other projects. Then pick an angle that interests you and sketch a concrete plan.

### Suggested size
- Small (focused on specific aspect)
- Medium (more broad/integral approach)

_Large might also be possible in consultation mentors_
### Mentors (committed)
- Jackie Kazil (@jackiekazil) & Ewout ter Hoeven (@EwoutH)

Archive: 
Discussions: [Discussion #2927](https://github.com/mesa/mesa/discussions/2927) | [Matrix chat](https://matrix.to/#/#GSoC:matrix.org)
