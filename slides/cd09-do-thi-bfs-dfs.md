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
  Danh sách kề • DFS đếm vùng liên thông • <u>BFS đường đi ngắn nhất</u>
</div>

---

# 1. WARM-UP: CHÀO HỎI & KHỞI ĐỘNG

<div class="brutal-card brutal-card-yellow">
  <ul>
    <li>Chào các em! Hôm nay lớp mình bước sang <u>Đồ thị (Graph)</u> — mô hình hóa mọi mạng lưới!</li>
    <li><strong>Hỏi nhanh:</strong> Bản đồ Google Maps tìm đường ngắn nhất dựa trên cấu trúc gì?</li>
  </ul>
</div>

---

# 2. LEAD-IN: TỪ MÊ CUNG ĐẾN ĐỒ THỊ

<div class="brutal-card brutal-card-cyan">
  <p>Mỗi ngã tư là một <strong>đỉnh (Vertex)</strong>, mỗi con đường là một <strong>cạnh (Edge)</strong>.</p>
  <p>👉 Để đi hết mê cung hoặc tìm đường ngắn nhất, ta có 2 thuật toán: <u>DFS</u> (đi sâu hết cỡ) và <u>BFS</u> (loang từng lớp).</p>
</div>

---

# 3. PRESENTATION (Ý 1): DFS BẰNG STACK (TRÁNH TRÀN ĐỆ QUY)

<div class="brutal-card">
  <p>Biểu diễn đồ thị bằng <u>Danh sách kề</u> <code>adj[u]</code> (<code>O(V + E)</code>).</p>
  <p>Dùng <code>stack</code> thay đệ quy giúp chạy an toàn với <code>V = 10⁵</code>!</p>
</div>

```python
def dfs_component(s: int, adj: list[list[int]], vis: list[bool]):
    stack = [s]; vis[s] = True
    while stack:
        u = stack.pop()
        for v in adj[u]:
            if not vis[v]:
                vis[v] = True; stack.append(v)
```

---

# 3. PRESENTATION (Ý 2): BFS & ĐƯỜNG ĐI NGẮN NHẤT

<div class="brutal-card brutal-card-lime">
  <p>Trên đồ thị không trọng số, lần đầu BFS chạm tới <code>v</code> chính là <u>đường đi ngắn nhất</u>!</p>
  <p><u>Bắt buộc:</u> Dùng <code>collections.deque</code> (không dùng <code>list.pop(0)</code>).</p>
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

# 3. PRESENTATION (Ý 3): LOANG TRÊN LƯỚI 2D

<div class="brutal-warn">
  <u>BẪY HAY GẶP:</u> Phải đánh dấu <code>vis[nr][nc] = True</code> <strong>NGAY KHI ĐẨY VÀO QUEUE</strong> (nếu đánh dấu lúc lấy ra sẽ bị đẩy trùng!).
</div>

```python
dirs = [(-1, 0), (1, 0), (0, -1), (0, 1)]  # 4 hướng: Lên, Xuống, Trái, Phải
for dr, dc in dirs:
    nr, nc = cr + dr, cc + dc
    if 0 <= nr < m and 0 <= nc < n and not vis[nr][nc] and grid[nr][nc] != '#':
        vis[nr][nc] = True
        q.append((nr, nc))
```

---

# 4. PRACTISE: BÀI TẬP CÓ HƯỚNG DẪN

<div class="brutal-card brutal-card-yellow">
  <p><strong>Bài toán:</strong> Cho lưới <code>M × N</code> gồm <code>'1'</code> (đất) và <code>'0'</code> (nước). Đếm <u>số hòn đảo</u>.</p>
  <ol>
    <li>Bước 1: Duyệt từng ô <code>(r, c)</code>; nếu là <code>'1'</code> và chưa thăm → tăng biến đếm.</li>
    <li>Bước 2: Gọi BFS/DFS loang hết toàn bộ vùng <code>'1'</code> liên thông với ô đó.</li>
  </ol>
</div>

---

# 5. PRODUCTION: HỌC SINH TỰ SUY LUẬN

<div class="brutal-card brutal-card-pink">
  <p><strong>Thử thách (20 phút tự làm):</strong></p>
  <p>Cho mê cung <code>M × N</code> có ô bắt đầu <code>'S'</code>, đích <code>'E'</code> và tường <code>'#'</code>. Tìm <u>số bước ít nhất</u> từ <code>S</code> đến <code>E</code> (hoặc <code>-1</code> nếu không đi được).</p>
</div>

<p>👉 Giáo viên kiểm tra điều kiện biên và cách lưu khoảng cách <code>dist[r][c]</code>.</p>

---

# 6. WRAP-UP: TÓM TẮT & BTVN

<div class="brutal-card brutal-card-lime">
  <ul>
    <li><u>Tóm tắt 1:</u> Đếm thành phần liên thông → DFS hoặc BFS đều được.</li>
    <li><u>Tóm tắt 2:</u> Đường đi ngắn nhất không trọng số → Bắt buộc dùng BFS + <code>deque</code>.</li>
  </ul>
</div>

<div class="brutal-card">
  <strong>BTVN:</strong> Kiểm tra đồ thị hai phía (tô 2 màu); Truy vết đường đi ngắn nhất từ <code>S → T</code>.
</div>
