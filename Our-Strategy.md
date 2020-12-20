Our idea leans on a couple of main principles :
1. The agent's starting node is being determined by the most valuable pokemon. which means, each agent is placed on the source node of the chosen pokemon's edge.
2. The pokemon's edge is calculated from its position by the "triangle inequality" concept. which means, if the distance from u to v is close enough to the distance from u to pokemon p + distance from p to v than p lies on edge: (u,v).
3. By using our self implemented Dijkstra's algorithm, each agent calculated the shortest path to the closest pokemon and marked it as a "handled" pokemon, so other agents wont choose the same target.
4. The moment an agent collects its target, step 3 will be repeated.
5. We added a nice feature which marks pokemons popped in the way of an agent after step 3.

the project structure: 
engine: get the user input, creates the threads and start them.
Myclient: the actual code described above
Frame: creates the graphics (repaint by graphics thread)