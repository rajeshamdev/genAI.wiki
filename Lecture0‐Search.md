
**Definitions**

**Agent:** An entity that perceives its environment and acts upon that environment. `Car` is an example in driving directions.

**State:** configuration of the agent and its environment.

**Initial state:** The state in which the agent begins.

**Actions:** choices that can be made in any given state. ACTIONS(s) returns the set of actions that can be executed in state _s_.

**Transition Model:** A description of what state results from performing any applicable action in any state.
RESULT(s, a) returns the state resulting from performing action "**_a_**" in state "**_s_**"

**State space:**  The set of all states reachable from the initial state by any sequence of actions.

**Goal test:** A way to determine whether a give state is a goal state.

**Path cost:** numerical cost associated with a given path.

**Seartch Problems:**
 * initial state
 * actions
 * transition model
 * goal tets
 * path cost function.

**Solution:** some sequence of actions that leads from the initial state to a goal state.

**Optimal sotution:** A solution that has the lowest path cost among all solutions.

**Node:** is a data structure that keeps track of:
* a state
* a parent (node that generated this node)
* an action (action applied to parent to get node)
* a path cost (from initial state to node)

**Frontier:** All of the nodes that we can explore next that we have not yet explored.

**Approach**

* start with a frontier that contains the initial state
* start with an empty explored set
* Repeat:
    * If the frontier is empty, then no solution
    * Remove a node from the frontier
    * if the node contains the goal state, return the solution
    * Add node to the explored set
    * Expand node, add resulting nodes to the frontier if they are not already in the frontier or the explored set.



**Depth-First Search (DFS)**: Search algorithm that always expands the deepest node in the frontier. In this case, frontier is _**stack data struct**_ (which is LIFO).


**Breadth-First Search (DFS)**: Search algorithm that always expands the shallowest node in the frontier. In this case, the frontier is _**queue data struct**_ (FIFO).

**Two questions to ask on these algorithms**:
1. Will it find the solution?
1. Is it a good solution?

**DFS**:
 1. DFS will find a solution if the *_states_* space (num of nodes to be explored) is finite.
 1. Not necessarily a good solution. DFS might find a solution that may not be optimal (so the path cost could be higher).

**BFS**:
 1. DFS will explore more number of nodes
 1. Good solution. DFS might find an optimal solution (so the path cost could be lower).






