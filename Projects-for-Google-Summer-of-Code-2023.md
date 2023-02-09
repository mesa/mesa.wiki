# GSOC ideas to select from


The ideas below are in no particular order, but open to discussion. We should discuss which one or two we would like to pitch. 

* **Ability for jupyter interactions.** This has been a long standing desire to have as a part of Mesa. There have been a couple of discussions and attempts around this, but nothing that has solidified. We believe it will make it far easier to do Mesa GUI everywhere, because in the context of research ecosystem, Jupyter instances are far more ubiquitous than Heroku-like web hosting services.
  
* Engineering advisor leads: @rht

* Related:
    * https://github.com/projectmesa/mesa/issues/1393
    * https://github.com/projectmesa/mesa/issues/1263 

* **Integrate a reinforcement learning library into Mesa.** One of the first reinforcement learning models was the ABM El Farol Bar model. Multi-Agent RL (MARL) is a fundamental way to develop agent behaviors to uncover the dynamics of complex systems. Mesa would like an extension that allows users to easily integrate Python's reinforcement learning libraries (e.g. KerasRL, OpenAIbaselines, Open AI Gym, TFAgents etc) into agent evolution. 
   
  * There are a few Python MARL frameworks worth comparing to: 
    * https://github.com/Farama-Foundation/PettingZoo
    * https://github.com/mohammadasghari/dqn-multi-agent-rl 
    * https://github.com/instadeepai/Mava 
  * Engineering advisor leads: @boyu @jackiekazil @tpike3 
  * Related: https://github.com/projectmesa/mesa/discussions/1042 

* **Implement a Cythonized Mesa.** @rht and @tortar have been working on a version on an experiment of this. In early trials there have been some speed improvements in one example, but this needs a more holistic look at and testing. 
  * Expected outcome: a 100% API compatible (or close to it) Cython version of Mesa's space.py and time.py
  * Difficulty: moderate
  * Engineering advisor lead: @rht 
  * Proposed student @tortar
  * Helpful experience:
    * Knowledge of Cython
    * Profiling CPython/Cython code in general
  * Initial example: https://github.com/rht/mesa-perf 
  * Related: 
    * https://github.com/projectmesa/mesa/search?q=Cython&type=discussions
    * https://github.com/projectmesa/mesa/issues/882
    * https://github.com/projectmesa/mesa/issues/798 


# Additional Ideas

These ideas were pitched, but did not make the top 3. They can be considered if you are interested in them.  

Engineering advisor lead: @tpike3

* **Pure python front end** -  The idea is to have an pure python front end option( e.g. dash, plotly, matplotlib, bokeh etc). The concern is if users wanted to alter their interactive but weren't proficient then they would have more capability to do so. 
     - Must be able to plot agents and landscape items (e.g. walls) dynamically. This should include changing agents being able to change colors as well as tooltips to provide agent information is user mouse overs agent.
     - Must allow for multiple types of graphic visualizations (histograms, line plots etc). That dynamically update based on data collection form the model. 
    -  Must allow user to select where items, such as plots and landscape, go in model visualization
    -  Must allow for users to start, stop and reset model form the interface
    -  Can allow for parameter entry and reset of model.    

* **Cacheable Models for Replay** The idea is to extend the cacheable start from @logende. More information: https://github.com/projectmesa/mesa/issues/1393 
    - Identify and store critical dynamics of model (critical dynamics can be identified by modeler)
    - Be able to quickly (i.e. there is not a compute time) reply cached model to demonstrate key findings

* **Network based scheduler** Create an activation regime based on a network approach that allows for multiple levels of gent processinf. 
     - A substantive start is multi-level mesa which needs to refactor of [multi-level mesa](https://github.com/projectmesabehaviors/multilevel_mesa))
    - One approach is to use hypergraphs to create agent activation regimes. The concept is a network acts if links in that network are stimulated, resulting in agent action. 
    - A detailed description of this idea is available through [arxiv - Multi-Level Mesa](https://arxiv.org/ftp/arxiv/papers/1904/1904.08315.pdf)  

* **A rich ecosystem of data pipelines** Create data pipelines to help develop more rigorous models faster
    - ABMs are often more effective if they are calibrated to existing realities. A robust ecosystem of data pipelines that can allow users to feed ABMs of interest may prove critical in advancing ABMs as a research tool. 
    - A journal article outlining these ideas is available through the [Simulation Journal - Growing the Simulation Ecosystem](https://arxiv.org/abs/2104.02809). This article describes two prototypes of this ideas with two binder-linked repositories. (1) [synthetic population creation](https://github.com/projectmesadata/syntheticpopulation) and (2) [cropyield](https://github.com/projectmesadata/cropyield).
