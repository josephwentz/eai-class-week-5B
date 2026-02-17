# Problem 3.4 Commentary


TASK 3: 

From the first use of tell_percept, the agent is able to tell 
that the adjacent squares are safe, since there is no rumbling
or creaking on (1, 1).

The second use of tell_percept shows that there is creaking 
at (2, 1). From this, the agent is not able to tell where the 
damaged floor is. The damage could either be at (3, 1) or 
(2, 2), so z3_entails returns a False for either "safe" or 
"not safe" checks. This is expected from the script's 
description in the problem.

The third use of tell_percept shows that there is rumbling but
no creaking. From this, the agent can tell that (2, 2) is safe,
but (1, 3) and (3, 1) are not. 


TASK 5:

The agent was able to retrieve the package and make it back to 
the exit. It took 23 steps and received a reward of 978 points.


TASK 6: 

The agent will get stuck or act conservatively if it cannot 
determine for sure that the path to the goal is safe. One 
example of this is if both (1, 2) and (2, 1) are both rumbling 
or both creaking. The agent would not be able to tell where 
the obstacle is, so it wouldn't move.