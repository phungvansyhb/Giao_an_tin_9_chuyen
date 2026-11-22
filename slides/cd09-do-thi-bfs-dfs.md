---
theme: default
title: "CĐ 09: Đồ Thị Cơ Bản (BFS / DFS)"
highlighter: shiki
transition: none
colorSchema: light
layout: cover
---

<div class="brutal-badge">CHUYÊN ĐỀ 09 • BUỔI 24–26</div>

# ĐỒ THỊ CƠ BẢN: DFS & BFS

<div class="brutal-card">
  <strong>TRỌNG TÂM:</strong> Danh sách kề • DFS đếm thành phần liên thông • BFS tìm đường đi ngắn nhất &amp; Loang trên lưới 2D
</div>

---

# 1. BIỂU DIỄN ĐỒ THỊ & DFS (DÙNG STACK)

<div class="brutal-card brutal-card-yellow">
  <strong>MẸO PYTHON:</strong> Dùng <code>adj = [[] for _ in range(n + 1)]</code> (<code>O(V + E)</code>). Viết DFS bằng <code>stack</code> tránh tràn đệ quy khi <code>V = 10⁵</code>!
</div>

```python
def count_components(n: int, adj: list[list[int]]) -> int:
    vis = [False] * (n + 1)
    comps = 0
    for s in range(1, n + 1):
        if not vis[s]:
            comps += 1
            stack = [s]; vis[s] = True
            while stack:
                u = stack.pop()
                for v in adj[u]:
                    if not vis[v]:
                        vis[v] = True; stack.append(v)
    return comps
```

---

# 2. BFS & ĐƯỜNG ĐI NGẮN NHẤT KHÔNG TRỌNG SỐ

<div class="brutal-grid-2">
<div class="brutal-card brutal-card-cyan">
  <h3>TÍNH CHẤT VÀNG</h3>
  <p>Trên đồ thị không trọng số, lần đầu BFS chạm tới <code>v</code> chính là <strong>đường đi ngắn nhất</strong>!</p>
</div>
<div class="brutal-warn">
  <h3>CẤU TRÚC HÀNG ĐỢI</h3>
  <p>LUÔN dùng <code>collections.deque</code> (<code>popleft()</code> là <code>O(1)</code>).</p>
  <p>KHÔNG dùng <code>list.pop(0)</code>!</p>
</div>
</div>

```python
from collections import deque

def bfs(n: int, adj: list[list[int]], s: int) -> list[int]:
    dist = [-1] * (n + 1); dist[s] = 0
    q = deque([s])
    while q:
        u = q.popleft()
        for v in adj[u]:
            if dist[v] == -1:
                dist[v] = dist[u] + 1; q.append(v)
    return dist
```

---

# 3. LOANG TRÊN LƯỚI 2D (GRID BFS)

```python
dirs = [(-1, 0), (1, 0), (0, -1), (0, 1)]
# Kiểm tra biên trước khi vào ô (nr, nc):
if 0 <= nr < m and 0 <= nc < n and not vis[nr][nc] and grid[nr][nc] != '#':
    vis[nr][nc] = True   # ĐÁNH DẤU NGAY KHI ĐẨY VÀO QUEUE!
    q.append((nr, nc))
```

<div class="brutal-card">
  <h3>BÀI TẬP THỰC HÀNH</h3>
  <ol>
    <li><strong>[Cơ bản]</strong> Đếm thành phần liên thông; đếm số đảo trên lưới <code>M × N</code>.</li>
    <li><strong>[Khá]</strong> Tìm số bước ít nhất thoát khỏi mê cung từ <code>S</code> đến <code>E</code>.</li>
    <li><strong>[Nâng cao]</strong> Kiểm tra đồ thị hai phía (Bipartite); Multi-source BFS.</li>
  </ol>
</div>
