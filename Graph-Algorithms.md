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
    * image sefmentation
    * community detection in social networks
