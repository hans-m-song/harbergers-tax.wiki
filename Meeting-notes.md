## 01/05

### Agenda

* Determined actions - buying is the only action? - does choosing price affect action/count as a different action?
* Feedback/marks on proposal

### Notes

* **Consider**: PRALINE to compute the Nash equilibrium and prism games to verify strategy
* Chunk distribution -> optimal action for one distribution that may not be optimal for other distributions
* Several actions can result in the same distribution of chunks but reward may be different
* Reward -> based on action and starting state 
* Split scope into overall game and game for auction
* Objective function may change based on trade interval (e.g. trade interval > block interval) -> should represent the reward
* **Consider**: linear programming/optimisation vs simulation?

### Actionable

* Simplify game into most basic components - constants for as many variables as possible, limit to two participants and specify initial state
* Create state diagram of simplified model
* Look into prism game and praline (Maybe this? https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1160151/)
* **Consider**: determining relationships between
    * Starting price of share
    * Reward
    * Number of participants
    * Number of shares
    * Tax

## 08/05

### Agenda

* Simplified models
* State machines

### Notes

* **Consider**: does the model always trend towards a state or does is it unpredictable?
* **Consider**: ranges of tax, price, etc such that objective function is maximised? i.e. the Nash equilibrium exists?
* **Consider**: a Nash equilibrium is not guaranteed to exist

### Actionable

* Continue working on a simplified model, ensure all assumptions are documented, add another bidder
* Continue working on and record state diagrams