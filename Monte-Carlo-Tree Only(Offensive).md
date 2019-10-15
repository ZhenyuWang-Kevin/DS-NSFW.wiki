# Monte Carlo Tree Only(Offensive)
###Motivation
We plan to develop only Monte Carlo Tree algorithm for the offensive agent since the Alpha Go algorithm has failed. We decided to use the Monte Carlo Tree algorithm inside the Alpha Go algorithm to see the performance. As a result, only use this approach to implement Monte Carlo Tree seems not to satisfy our goal. The Pacman will return immediately after eating one food because of our evaluation function. Therefore, we decided to add one more method to combine with this approach 

### Advantages
1. Much easier to implement 


### Disadvantages
1. There may be a single branch leads to loss
2. The more depth, the more computational time.

### Future improvements
After finish the Monte Carlo Tree algorithm, we decided to combine it with A* search to 
implement our final offensive agent.