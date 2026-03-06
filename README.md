# Data-structure-partical-program-18
BFS program:

graph = {
'A':['B','C'],
'B':['A','D','E'],
'C':['A','F'],
'D':[],
'E':[],
'F':[]
}

visited=[]
queue=[]

def bfs(v):
    visited.append(v)
    queue.append(v)

    while queue:
        s=queue.pop(0)
        print s,

        for n in graph[s]:
            if n not in visited:
                visited.append(n)
                queue.append(n)

bfs('A')
