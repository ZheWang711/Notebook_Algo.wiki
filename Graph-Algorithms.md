## Contents
* **[Adjancy-Map Data Structure](#adjancy-map-data-structure)**
* **[Min-Cut Problem](#min-cut-problem)**

----
## Adjancy-Map Data Structure
#### Concepts

![adjanbcy-map](https://raw.githubusercontent.com/ZheWang711/Notebook/master/static/graph-adjancy-map-high-qual.png)

Specifically, for each vertex v, we maintain a collection **I(v)**, called the *incidence collection of v*, whose entries are **edges incident to v**. In adjancy map, we use a hash-based map (*Python Dictionary*)  to implement *I(v)*.  
For each vertex v.
Let the **opposite endpoint** of each incident edge serve as a *key* in the map, with the **edge structure** serving as the *value*.    
#### Initialize  
```python
self._outgoing = {}    # only create second map for directed graph; use alias for undirected
self._incoming = {} if directed else self. outgoing
```
#### Insert Vertex
```python
self._outgoing[new_vertex] = {}
if self.isdirected:
    self._incoming[new_vertex] = {}
```
#### Insert Edge
```python
self._outgoing[tail][head] = new_edge
self._incoming[head][tail] = new_edge
```
#### Remove Edge
```python
del self._outgoing[tail][head]
del self._incoming[head][tail]
```
#### Remove Vertex
```Python
del self._outgoing[v]
for edge_map in self._outgoing.values:    # delete all edges coming towards v in self._outgoing
    if edge_map.get(v) is not None:
        del edge_map[v]
if self.isdirected:
    del self._incoming[v]
    for edge_map in self._incoming.values:    # delete all edges going out from v in self._incoming
        if edge_map.get(v) is not None:
            del edge_map[v]
```
#### Summary
* **Performance**

Assuming `m` is the number of **edges**, and `n` is the number of **vertices**.  

Operation | Rumming Time Complexity  
--- | :---:
Insert Vertex | O(1)
Insert Edge | O(1) exp.
Remove Vertex | O(d<sub>v</sub> )
Remove Edge | O(1) exp.

----
## Min Cut Problem

**Cut**:  A cut of graph (V, E) is a partition of V into two non-empty sets A and B.  

**Crossing Edges**: those edges with
* one endpoint in each of (A, B) [undirected]
* tail in A and head in B [directed]

**Problem**
* INPUT: An directed graph G = (V, E), woth parallel edges allowed
* GOAL: Compute a aut with fewest number of crossing edges
* Applications:
    * identify network bottlenecks / weakness
    * image segmentation
    * community detection in social networks

#### Karger's Random Contraction Algorithm
```
while there are more than 2 vertices:
  pick a remaining edge (u, v) uniformly at random
  merge (contract) u and v into a single vertexd
  remove self-loops
return cut represented by final 2 vertices
```
Full [implementation](https://github.com/ZheWang711/DataStructures_in_Python/blob/master/programming_home_3.py) in Python, using union-set to improve the performance.
* Using union-set to represent "large vertices".
* Maintain a list to remember vertices/sets that are not merged yet
* `merge`: when two vertices are mergering (randomly choosing 2 'vertices' from the vertices/sets list then *remove* them from the list) , `union` the corresponding vertices, then *add* the new vertex into the list.
* `remove self loop`: Maintain a variable to remember the number of 'eliminating' edges during merging process when two vertices are merging, the number of 'eliminating edges' is the count of edges crossing the two sets (one node in set A, the other node in set B)


#### Correncness Analysis  
> **Suppose:**  
Cut is (A, B) is one of the correct answer.  
**F** is the set of edges crossing A and B.  
**Si** is the event that an edge of *F* is is contracted in iteration i.
**k** is the number of edges crossing A and B.
**m** is the number of edges.
**n** is the number of vertices.

```
P[output is A and B] = P[never contracts an edge of F] = P[ S(1) and S(2) and ... and S(n-1)] 
```
##### Key Observation: 
` m >= 0.5 * k * n `  
Proof:  
1. Consider each vertex as a cut (i.e. cut{v}, cut{G-v}), since k is min cut number ,
then we have `degree[v] >= k` for each vertex v.  
2. The sum of degree for each vertex, SUM, in G, we have `SUM >= kn` and `SUM = 2 * m`  
3. Combine the 2 equations in *step 2*, we have `m >= 0.5 * k * n`, **QED.**

##### Probability of succeed
<img src="http://www.sciweavers.org/tex2img.php?eq=%26P%5B%20%5Coverline%7BS%281%29%7D%20%5D%20%3D%20%20%5Cfrac%7Bk%7D%7Bm%7D%20%20%5Cgeq%20%20%5Cfrac%7B2%7D%7Bn%7D%20%5C%5C%0A%26P%5B%20%5Coverline%7BS%281%29%7D%20%20%5Ccap%20%20%5Coverline%7BS%282%29%7D%20%20%5D%20%3D%20P%5B%20%5Coverline%7BS%282%29%7D%20%7C%20%20%5Coverline%7BS%281%29%7D%20%5D%3D%20%281%20-%20%20%5Cfrac%7Bk%7D%7B%5C%23%20%5C%3Aof%5C%3Aremaining%5C%3Aedges%7D%29P%5B%20%5Coverline%7BS%281%29%7D%20%5D%20%20%20%5Cgeq%20%20%281%20-%20%20%5Cfrac%7Bk%7D%7B%20%5Cfrac%7B1%7D%7B2%7Dk%28n-1%29%20%7D%20%29%28%5Cfrac%7B2%7D%7Bn%7D%29%3D%281%20-%20%20%5Cfrac%7B2%7D%7Bn-1%7D%20%29%281-%20%5Cfrac%7B2%7D%7Bn%7D%20%29%20%5C%5C%0A%26...%5C%5C%0A%26...%5C%5C%0A%26P%5B%20%5Coverline%7BS%281%29%7D%20%5Ccap%20%20%20%5Coverline%7BS%281%29%7D%20%5Ccap%20...%20%5Ccap%20%5Coverline%28S%28n-2%29%29%5D%20%5Cgeq%20%281-%20%5Cfrac%7B2%7D%7Bn%7D%20%29%281%20-%20%20%5Cfrac%7B2%7D%7Bn-1%7D%20%29...%281%20-%20%20%5Cfrac%7B2%7D%7Bn-%28n-3%29%7D%20%29%20%3D%20%5Cfrac%7B2%7D%7Bn%28n-1%29%7D%20%5Cgeq%20%5Cfrac%7B1%7D%7Bn%5E%7B2%7D%7D%5C%5C&bc=White&fc=Black&im=jpg&fs=18&ff=mathpazo&edit=0" align="center" border="0" alt="&P[ \overline{S(1)} ] =  \frac{k}{m}  \geq  \frac{2}{n} \\&P[ \overline{S(1)}  \cap  \overline{S(2)}  ] = P[ \overline{S(2)} |  \overline{S(1)} ]= (1 -  \frac{k}{\# \:of\:remaining\:edges})P[ \overline{S(1)} ]   \geq  (1 -  \frac{k}{ \frac{1}{2}k(n-1) } )(\frac{2}{n})=(1 -  \frac{2}{n-1} )(1- \frac{2}{n} ) \\&...\\&...\\&P[ \overline{S(1)} \cap   \overline{S(1)} \cap ... \cap \overline(S(n-2))] \geq (1- \frac{2}{n} )(1 -  \frac{2}{n-1} )...(1 -  \frac{2}{n-(n-3)} ) = \frac{2}{n(n-1)} \geq \frac{1}{n^{2}}\\" width="1115" height="192" />

**Summary**

Iteration Time | Pr[all fall]
--- | ---
n^2 | 1/e
n^2ln(n) | 1/n