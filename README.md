def insertion_sort(arr):
    comparisons = 0

    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1

        while j >= 0:
            comparisons += 1
            if arr[j] > key:
                arr[j + 1] = arr[j]
                j -= 1
            else:
                break

        arr[j + 1] = key

    return comparisons


# 🔹 TEST CASE
arr = [5, 2, 9, 1, 5, 6]

print("Original:", arr)
comp = insertion_sort(arr)
print("Sorted:", arr)
print("Comparisons:", comp)



def merge_sort(arr):
    comparisons = 0

    if len(arr) > 1:
        mid = len(arr) // 2
        L = arr[:mid]
        R = arr[mid:]

        comparisons += merge_sort(L)
        comparisons += merge_sort(R)

        i = j = k = 0

        while i < len(L) and j < len(R):
            comparisons += 1
            if L[i] < R[j]:
                arr[k] = L[i]
                i += 1
            else:
                arr[k] = R[j]
                j += 1
            k += 1

        while i < len(L):
            arr[k] = L[i]
            i += 1
            k += 1

        while j < len(R):
            arr[k] = R[j]
            j += 1
            k += 1

    return comparisons


# 🔹 TEST CASE
arr = [38, 27, 43, 3, 9, 82, 10]

print("Original:", arr)
comp = merge_sort(arr)
print("Sorted:", arr)
print("Comparisons:", comp)








def heapify(arr, n, i):
    largest = i
    left = 2*i + 1
    right = 2*i + 2
    comparisons = 0

    if left < n:
        comparisons += 1
        if arr[left] > arr[largest]:
            largest = left

    if right < n:
        comparisons += 1
        if arr[right] > arr[largest]:
            largest = right

    if largest != i:
        arr[i], arr[largest] = arr[largest], arr[i]
        comparisons += heapify(arr, n, largest)

    return comparisons

def heap_sort(arr):
    n = len(arr)
    comparisons = 0

    for i in range(n//2 - 1, -1, -1):
        comparisons += heapify(arr, n, i)

    for i in range(n-1, 0, -1):
        arr[i], arr[0] = arr[0], arr[i]
        comparisons += heapify(arr, i, 0)

    return comparisons


# 🔹 TEST CASE
arr = [12, 11, 13, 5, 6, 7]

print("Original:", arr)
comp = heap_sort(arr)
print("Sorted:", arr)
print("Comparisons:", comp)







def partition(arr, low, high):
    pivot = arr[high]
    i = low - 1
    comparisons = 0

    for j in range(low, high):
        comparisons += 1
        if arr[j] < pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]

    arr[i+1], arr[high] = arr[high], arr[i+1]
    return i+1, comparisons


def quick_sort(arr, low, high):
    comparisons = 0

    if low < high:
        pi, c = partition(arr, low, high)
        comparisons += c
        comparisons += quick_sort(arr, low, pi-1)
        comparisons += quick_sort(arr, pi+1, high)

    return comparisons


# 🔹 TEST CASE
arr = [10, 7, 8, 9, 1, 5]

print("Original:", arr)
comp = quick_sort(arr, 0, len(arr)-1)
print("Sorted:", arr)
print("Comparisons:", comp)







def add(A, B):
    return [[A[i][j] + B[i][j] for j in range(len(A))] for i in range(len(A))]

def sub(A, B):
    return [[A[i][j] - B[i][j] for j in range(len(A))] for i in range(len(A))]

def strassen(A, B):
    n = len(A)

    if n == 1:
        return [[A[0][0] * B[0][0]]]

    mid = n // 2

    A11 = [row[:mid] for row in A[:mid]]
    A12 = [row[mid:] for row in A[:mid]]
    A21 = [row[:mid] for row in A[mid:]]
    A22 = [row[mid:] for row in A[mid:]]

    B11 = [row[:mid] for row in B[:mid]]
    B12 = [row[mid:] for row in B[:mid]]
    B21 = [row[:mid] for row in B[mid:]]
    B22 = [row[mid:] for row in B[mid:]]

    M1 = strassen(add(A11, A22), add(B11, B22))
    M2 = strassen(add(A21, A22), B11)
    M3 = strassen(A11, sub(B12, B22))
    M4 = strassen(A22, sub(B21, B11))
    M5 = strassen(add(A11, A12), B22)
    M6 = strassen(sub(A21, A11), add(B11, B12))
    M7 = strassen(sub(A12, A22), add(B21, B22))

    C11 = add(sub(add(M1, M4), M5), M7)
    C12 = add(M3, M5)
    C21 = add(M2, M4)
    C22 = add(sub(add(M1, M3), M2), M6)

    result = []
    for i in range(mid):
        result.append(C11[i] + C12[i])
    for i in range(mid):
        result.append(C21[i] + C22[i])

    return result


# 🔹 TEST CASE
A = [[1, 2], [3, 4]]
B = [[5, 6], [7, 8]]

print("Matrix A:", A)
print("Matrix B:", B)

result = strassen(A, B)

print("Result:")
for row in result:
    print(row)






def count_sort(arr):
    max_val = max(arr)
    count = [0] * (max_val + 1)

    for num in arr:
        count[num] += 1

    sorted_arr = []
    for i in range(len(count)):
        sorted_arr.extend([i] * count[i])

    return sorted_arr


# 🔹 TEST CASE
arr = [4, 2, 2, 8, 3, 3, 1]

print("Original:", arr)
sorted_arr = count_sort(arr)
print("Sorted:", sorted_arr)








from collections import deque

def bfs(graph, start):
    visited = set()
    queue = deque([start])

    while queue:
        node = queue.popleft()

        if node not in visited:
            print(node, end=" ")
            visited.add(node)

            for neighbor in graph[node]:
                queue.append(neighbor)


# 🔹 TEST CASE
graph = {
    0: [1, 2],
    1: [2],
    2: [0, 3],
    3: [3]
}

print("BFS Traversal:")
bfs(graph, 2)





def dfs(graph, node, visited=None):
    if visited is None:
        visited = set()

    if node not in visited:
        print(node, end=" ")
        visited.add(node)

        for neighbor in graph[node]:
            dfs(graph, neighbor, visited)


# 🔹 TEST CASE
graph = {
    0: [1, 2],
    1: [2],
    2: [0, 3],
    3: [3]
}

print("DFS Traversal:")
dfs(graph, 2)





def prim(graph):
    n = len(graph)
    selected = [False] * n
    selected[0] = True

    print("Edge : Weight")

    for _ in range(n - 1):
        minimum = float('inf')
        x = y = 0

        for i in range(n):
            if selected[i]:
                for j in range(n):
                    if not selected[j] and graph[i][j]:
                        if minimum > graph[i][j]:
                            minimum = graph[i][j]
                            x, y = i, j

        print(x, "-", y, ":", graph[x][y])
        selected[y] = True


# 🔹 TEST CASE
graph = [
    [0, 2, 0, 6, 0],
    [2, 0, 3, 8, 5],
    [0, 3, 0, 0, 7],
    [6, 8, 0, 0, 9],
    [0, 5, 7, 9, 0]
]

prim(graph)







def dijkstra(graph, src):
    n = len(graph)
    dist = [float('inf')] * n
    dist[src] = 0
    visited = [False] * n

    for _ in range(n):
        min_dist = float('inf')
        u = -1

        for i in range(n):
            if not visited[i] and dist[i] < min_dist:
                min_dist = dist[i]
                u = i

        visited[u] = True

        for v in range(n):
            if graph[u][v] and not visited[v]:
                dist[v] = min(dist[v], dist[u] + graph[u][v])

    print("Shortest distances from node", src, ":", dist)


# 🔹 TEST CASE
graph = [
    [0, 1, 4, 0],
    [1, 0, 4, 2],
    [4, 4, 0, 3],
    [0, 2, 3, 0]
]

dijkstra(graph, 0)





def knapsack(W, wt, val, n):
    dp = [[0 for _ in range(W + 1)] for _ in range(n + 1)]

    for i in range(n + 1):
        for w in range(W + 1):
            if i == 0 or w == 0:
                dp[i][w] = 0
            elif wt[i-1] <= w:
                dp[i][w] = max(val[i-1] + dp[i-1][w-wt[i-1]],
                               dp[i-1][w])
            else:
                dp[i][w] = dp[i-1][w]

    return dp[n][W]


# 🔹 TEST CASE
val = [60, 100, 120]
wt = [10, 20, 30]
W = 50

print("Maximum value:", knapsack(W, wt, val, len(val)))







