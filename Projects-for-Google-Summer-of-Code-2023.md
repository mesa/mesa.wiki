# GSOC ideas to select from


The ideas below are in no particular order, but open to discussion. We should discuss which one or two we would like to pitch. 

* **Ability for jupyter interactions.** This has been a long standing desire to have as a part of Mesa. There have been a couple of discussions and attempts around this, but nothing that has solidified. We believe it will make it far easier to do Mesa GUI everywhere, because Jupyter instances are far more ubiquitous than Heroku-like web hosting services.
  * Engineering advisor leads: @rht
  * Related:
    * https://github.com/projectmesa/mesa/issues/1393
    * https://github.com/projectmesa/mesa/issues/1263 

* **Integrate a reinforcement learning library into Mesa.** This would probably be a MARL or pygmy integration, but maybe it is something else. More research needs to be done. 
  * There are a few Python frameworks worth comparing to: 
    * https://github.com/Farama-Foundation/PettingZoo
    * https://github.com/mohammadasghari/dqn-multi-agent-rl 
    * https://github.com/instadeepai/Mava 
  * Engineering advisor leads: @boyu @jackiekazil 
  * Related: https://github.com/projectmesa/mesa/discussions/1042 

* **Implement a Cythonized Mesa.** @rht and @tortar have been working on a version on an experiment of this. In early trials there have been some speed improvements in one example, but this needs a more holistic look at and testing. 

  * Engineering advisor lead: @rht 
  * Proposed student @tortar
  * Initial example: https://github.com/rht/mesa-perf 
  * Related: 
    * https://github.com/projectmesa/mesa/search?q=Cython&type=discussions
    * https://github.com/projectmesa/mesa/issues/882
    * https://github.com/projectmesa/mesa/issues/798 


# Additional Ideas

These ideas were pitched, but did not make the top 3. They can be considered if you are interested in them.  

Engineering advisor lead: @tpike3

* Pure python front end. The idea was to have an option so users could demo their model in python (dash, plotly, matplotlib, bokeh etc) so if they wanted to alter their interactive but weren't proficient as js then they would have more capability to do so. 
     - Must be able to plot agents and landscape items (e.g. walls) dynamically. This should include changing agents being able to change colors as well as tooltips to provide agent information is user mouse overs agent.
     - Must allow for multiple types of graphic visualizations (histograms, line plots etc). That dynamically update based on data collection form the model. 
    -  Must allow user to select where items, such as plots and landscape, go in model visualization
    -  Must allow for users to start, stop and reset model form the interface
    -  Can allow for parameter entry and rest of model.    
* Extend cacheable start from @logende. More information: https://github.com/projectmesa/mesa/issues/1393 
* Network based scheduler at multiple levels using hypergraphs (refactor of [multi-level mesa](https://github.com/projectmesabehaviors/multilevel_mesa))
* Create data pipelines for synthetic pop creation/ landscape etc [cropyield](https://github.com/projectmesadata/cropyield); [synthetic population](https://github.com/projectmesadata/syntheticpopulation)
* Replace/experience using Protocol buffers when passing messages between the front and back ends. An example can be found in [Streamlit](https://github.com/streamlit/streamlit/tree/develop/proto/streamlit/proto) which also uses Tornado.