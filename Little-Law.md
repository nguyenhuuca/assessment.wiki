
---

### 1. Công thức Little’s Law

$$
L = \lambda \times W
$$

Trong đó:

* **L (Load / Concurrency)** = số lượng request trung bình đang được hệ thống xử lý (số request “in flight”).
* **λ (lambda / Arrival rate)** = tốc độ đến của request, tức là **TPS (Transactions Per Second)**.
* **W (Wait / Service time)** = thời gian trung bình mỗi request được xử lý (latency).

---

### 2. Ví dụ với hệ thống

 **50 TPS**, **p99 = 70 ms (0.07 giây)**.

* λ = 50 request/s
* W = 0.07 s

$$
L = 50 \times 0.07 = 3.5
$$

👉 Nghĩa là **trung bình hệ thống chỉ “ôm” khoảng 3–4 request cùng lúc**.

---

### 3. Ý nghĩa

* Con số này **nhỏ** → hệ thống bạn còn rất nhiều headroom để tăng tải.
* Nếu bạn tăng lên **200 TPS với W ≈ 0.07s**, thì:


$$
L = 200\times 0.07 = 14
$$



  tức là chỉ cần xử lý đồng thời khoảng 14 request, vẫn còn khá nhẹ nhàng với server hiện đại.

---

Bạn có muốn mình minh họa thêm **biểu đồ quan hệ L–λ–W** (concurrency tăng thế nào khi tăng TPS hoặc latency) để bạn dễ hình dung không?



Dưới Đây là biểu đồ minh họa **Little’s Law**:

<img width="857" height="484" alt="image" src="https://github.com/user-attachments/assets/7ff1d403-0d91-4ae2-801f-65be98628e06" />


* Trục X: **TPS (λ)** – số giao dịch/giây.
* Trục Y: **Concurrency (L)** – số request trung bình hệ thống phải xử lý đồng thời.
* Ba đường thể hiện ba mức latency (W): **70 ms, 150 ms, 300 ms**.

👉 Thấy rằng:

* Với **50 TPS, 70 ms** → concurrency chỉ \~3.5 (rất nhẹ).
* Nếu tăng **200 TPS, 70 ms** → concurrency \~14 (vẫn nhẹ).
* Nhưng nếu latency tăng (ví dụ 300 ms) thì với 200 TPS → concurrency vọt lên 60, tức là hệ thống phải giữ nhiều request cùng lúc → áp lực CPU/DB/I/O tăng mạnh.


