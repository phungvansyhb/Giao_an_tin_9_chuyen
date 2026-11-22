# Chuyên Đề 9: Đồ Thị Cơ Bản — BFS & DFS (Buổi 24 – 26)

> **Mục tiêu chuyên đề**: Biết mô hình hóa bài toán thực tế thành đồ thị hoặc lưới 2D; thành thạo DFS/BFS để đếm thành phần liên thông và tìm đường đi ngắn nhất không trọng số.

---

## Buổi 24: Biểu Diễn Đồ Thị & Thuật Toán DFS

### 1. Kiến thức trọng tâm
- Danh sách kề `adj = [[] for _ in range(n + 1)]` (tối ưu bộ nhớ $O(V + E)$).
- **DFS** (Tìm kiếm theo chiều sâu): đệ quy hoặc dùng Stack.
- Ứng dụng: Kiểm tra liên thông, đếm số thành phần liên thông, kiểm tra chu trình cơ bản.

### 2. Ví dụ minh họa: Đếm thành phần liên thông bằng DFS (dùng Stack tránh tràn đệ quy)
```python
def count_components(n: int, adj: list[list[int]]) -> int:
    visited = [False] * (n + 1)
    comps = 0
    for start in range(1, n + 1):
        if not visited[start]:
            comps += 1
            stack = [start]
            visited[start] = True
            while stack:
                u = stack.pop()
                for v in adj[u]:
                    if not visited[v]:
                        visited[v] = True
                        stack.append(v)
    return comps
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Cho đồ thị vô hướng $N$ đỉnh, $M$ cạnh. Đếm số thành phần liên thông.
2. **[Khá]** Tìm đường đi từ đỉnh $S$ đến đỉnh $T$ bằng DFS và in ra đường đi.
3. **[Nâng cao]** Kiểm tra đồ thị có phải **Đồ thị hai phía (Bipartite)** không (tô 2 màu).

---

## Buổi 25: Thuật Toán BFS & Đường Đi Ngắn Nhất Không Trọng Số

### 1. Kiến thức trọng tâm
- **BFS** (Tìm kiếm theo chiều rộng): Dùng `collections.deque` ($O(1)$ cho `popleft()`).
- Tính chất vàng: Trên đồ thị không trọng số, lần đầu tiên BFS chạm tới đỉnh $v$ chính là **đường đi ngắn nhất** từ $S$ đến $v$!

### 2. Ví dụ minh họa: BFS tìm khoảng cách ngắn nhất từ $S$
```python
from collections import deque

def bfs_shortest(n: int, adj: list[list[int]], s: int) -> list[int]:
    dist = [-1] * (n + 1)
    dist[s] = 0
    q = deque([s])
    while q:
        u = q.popleft()
        for v in adj[u]:
            if dist[v] == -1:
                dist[v] = dist[u] + 1
                q.append(v)
    return dist
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Tìm khoảng cách ngắn nhất từ đỉnh $S$ tới mọi đỉnh khác.
2. **[Khá]** Tìm đường đi ngắn nhất từ $S$ đến $T$ và truy vết lại đường đi theo thứ tự từ điển nhỏ nhất.
3. **[Nâng cao]** Multi-source BFS: Tìm khoảng cách ngắn nhất từ mỗi ô đến ô gần nhất có giá trị `1`.

---

## Buổi 26: Loang Trên Lưới 2D (Grid BFS / DFS)

### 1. Kiến thức trọng tâm
- Mô hình hóa ma trận $M \times N$ thành đồ thị với 4 hướng (hoặc 8 hướng):
  `dirs = [(-1, 0), (1, 0), (0, -1), (0, 1)]`.
- Kiểm tra biên `0 <= nr < m and 0 <= nc < n` và chưa thăm / không phải vật cản.

### 2. Ví dụ minh họa: Đếm số đảo / vết dầu loang
```python
from collections import deque

def count_islands(grid: list[str]) -> int:
    m, n = len(grid), len(grid[0])
    vis = [[False] * n for _ in range(m)]
    dirs = [(-1, 0), (1, 0), (0, -1), (0, 1)]
    cnt = 0
    for r in range(m):
        for c in range(n):
            if grid[r][c] == '1' and not vis[r][c]:
                cnt += 1
                q = deque([(r, c)])
                vis[r][c] = True
                while q:
                    cr, cc = q.popleft()
                    for dr, dc in dirs:
                        nr, nc = cr + dr, cc + dc
                        if 0 <= nr < m and 0 <= nc < n and not vis[nr][nc] and grid[nr][nc] == '1':
                            vis[nr][nc] = True
                            q.append((nr, nc))
    return cnt
```

### 3. Bài tập phân hóa
1. **[Cơ bản]** Đếm số hòn đảo (vùng liên thông các ô `'1'`) trên lưới $M \times N$.
2. **[Khá]** Tìm số bước ít nhất để thoát khỏi mê cung từ `'S'` đến `'E'`.
3. **[Nâng cao]** Loang với trạng thái phụ (VD: được phép phá tối đa 1 bức tường).

### 4. Bẫy hay gặp
- Đánh dấu `visited` **khi lấy ra khỏi queue** thay vì **ngay khi đẩy vào queue** $\rightarrow$ đẩy trùng đỉnh nhiều lần gây TLE/MLE!
- Dùng `list.pop(0)` thay cho `deque.popleft()` làm BFS bị chậm thành $O(V^2)$.
