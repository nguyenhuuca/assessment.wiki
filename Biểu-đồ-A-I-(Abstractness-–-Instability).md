---

# Biểu đồ A/I (Abstractness – Instability)

## 📘 1. Giới thiệu

Biểu đồ A/I (hoặc **A/I Chart**, **Instability–Abstractness Chart**) được đề xuất bởi **Robert C. Martin (Uncle Bob)** trong sách *"Agile Software Development: Principles, Patterns and Practices"* (2002) để phân tích cấu trúc module hoặc package OOP dựa trên hai chỉ số:

* **Abstractness (A)** – Mức độ trừu tượng
* **Instability (I)** – Mức độ bất ổn về thay đổi
  ([stackoverflow.com](https://stackoverflow.com/questions/1031135/what-is-abstractness-vs-instability-graph?utm_source=chatgpt.com), [en.wikipedia.org](https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com))

---

## 📏 2. Các chỉ số cơ bản

### 2.1 Afferent & Efferent Coupling

* **Afferent Coupling (Ca)**: số package/module **phụ thuộc đến package A** (inbound)
* **Efferent Coupling (Ce)**: số package/module mà **package A phụ thuộc vào** (outbound)
  ([go-architect.github.io](https://go-architect.github.io/docs/analysis-tools/instability-and-abstractness/?utm_source=chatgpt.com))

---

### 2.2 Instability (I)

```
I = Ce / (Ce + Ca)
```

* Giá trị từ 0 đến 1
* `I ≈ 0`: package **ổn định** (không phụ thuộc nhiều, bị nhiều module khác phụ thuộc)
* `I ≈ 1`: package **bất ổn** (phụ thuộc nhiều, ít được người khác phụ thuộc)
  ()

---

### 2.3 Abstractness (A)

```
A = Na / Nc
```

* `Na`: số lớp **abstract/interface** trong package
* `Nc`: tổng số lớp (abstract + concrete) trong package
* Giá trị từ 0 đến 1. `A = 1` → tất cả là abstract. `A = 0` → toàn concrete.
  ([en.wikipedia.org](https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com))

---

### 2.4 Distance từ **Main Sequence** (D)

```
D = | A + I - 1 |
```

* “Main Sequence” là đường `A + I = 1`
* `D` đo khoảng cách package đến đường này:

  * **Gần 0** → thiết kế cân bằng (ổn định – abstract tương ứng)
  * **Tăng** → có thể rơi vào:

    * **Zone of Pain** (đặc biệt unstable nhưng concrete)
    * **Zone of Uselessness** (rất stable nhưng concrete, ít dùng)
      ([en.wikipedia.org](https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com), [odrotbohm.de](https://www.odrotbohm.de/2024/09/the-instability-abstractness-relationsship-an-alternative-view/?utm_source=chatgpt.com))

---

## 🧠 3. Lý luận & Giá trị thực tiễn

### 💬 Tại sao A + I ≈ 1?

* Package **ổn định (I thấp)** nên phải **trừu tượng cao (A cao)** để có thể mở rộng mà không phá vỡ
* Package **concrete (A thấp)** nên **dễ sửa đổi (I cao)** để không trở thành rào cản

---

### 📊 Ứng dụng thực nghiệm

* Nghiên cứu trên nhiều dự án Open-source (MySQL, các hệ thống Java) cho thấy các package gần Main Sequence thường:

  * Ít lỗi hơn
  * Ít thay đổi hơn
    ()
* Một số đề xuất cải tiến metrics (cân nhắc trọng số phụ thuộc vào responsibility package)
  ([computer.org](https://www.computer.org/csdl/proceedings-article/compsac/2014/3575a364/12OmNqBbHEP?utm_source=chatgpt.com))

---

## ◼️ 4. Các vùng trên A/I Chart

| Vị trí trên đồ thị      | Mô tả ngắn gọn                                                             |
| ----------------------- | -------------------------------------------------------------------------- |
| **Main Sequence**       | A + I ≈ 1 → cấu trúc cân bằng, lý tưởng                                    |
| **Zone of Pain**        | Concrete & Stable (A ≈ 0, I ≈ 0) → khó mở rộng, dễ hỏng khi thay đổi       |
| **Zone of Uselessness** | Abstract & Unstable (A ≈ 1, I ≈ 1) → không có ai dùng, lãng phí tài nguyên |
| **Zone hiệu quả**       | Gần đường Main Sequence, phù hợp với chức năng của package                 |

---

## 🧪 5. Ví dụ minh hoạ

Giả sử bạn có các package:

| Package | Na | Nc | Ca | Ce | A   | I               | A+I   | D     |
| ------- | -- | -- | -- | -- | --- | --------------- | ----- | ----- |
| `core`  | 5  | 10 | 20 | 2  | 0.5 | 2/(2+20)=0.091  | 0.591 | 0.409 |
| `impl`  | 0  | 8  | 1  | 15 | 0   | 15/(15+1)=0.938 | 0.938 | 0.062 |

* `core`: hơi lệch vào **Zone of Pain**
* `impl`: nằm rất gần Main Sequence → thiết kế tốt

---

## ✅ 6. Kết luận

| Thuộc tính                 | Thực tế                                                    |
| -------------------------- | ---------------------------------------------------------- |
| Chuẩn chính thức?          | ❌ Không IEEE/ISO, nhưng được đề xuất mạnh mẽ bởi Uncle Bob |
| Cơ sở lý luận?             | ✔️ Rõ ràng, hợp lý                                         |
| Có bằng chứng thực nghiệm? | ✔️ Một số nghiên cứu xác nhận                              |
| Lưu ý khi áp dụng?         | Giúp định hướng, nhưng không phải tiêu chuẩn tuyệt đối     |

---

## 📚 7. Tài liệu/tham khảo

* Robert C. Martin, *Agile Software Development: Principles, Patterns, and Practices* (2002) — chứa định nghĩa A, I, D và Main Sequence ([en.wikipedia.org](https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com), [odrotbohm.de](https://www.odrotbohm.de/2024/09/the-instability-abstractness-relationsship-an-alternative-view/?utm_source=chatgpt.com), [aserebre.win.tue.nl](https://aserebre.win.tue.nl/2IS55/2011-2012/11.pdf?utm_source=chatgpt.com), [arxiv.org](https://arxiv.org/abs/1901.04217?utm_source=chatgpt.com), [overbring.com](https://overbring.com/blog/2024-05-01-uncle-bob-when-agile-fell-apart/?utm_source=chatgpt.com), [gist.github.com](https://gist.github.com/cedrickchee/55ecfbaac643bf0c24da6874bf4feb08?utm_source=chatgpt.com), [cdn.bookey.app](https://cdn.bookey.app/files/pdf/book/en/agile-software-development--principles--patterns--and-practices.pdf?utm_source=chatgpt.com))
* JDepend (1996+) — tool áp dụng A/I metrics
* Bài phân tích empirical: *“Software Package Metrics and their Impact on Software Evolution”* (2009) ([aserebre.win.tue.nl](https://aserebre.win.tue.nl/2IS55/2011-2012/11.pdf?utm_source=chatgpt.com))
* Khoá học/slide: *Software package metrics* (Univ. Colorado) ()
* Bài blog phân tích cập nhật: *“The Instability‑Abstractness‑Relationship — An Alternative View”* (Sep 2024) ([odrotbohm.de](https://www.odrotbohm.de/2024/09/the-instability-abstractness-relationsship-an-alternative-view/?utm_source=chatgpt.com))

---

> **Lưu ý**: Các chỉ số này phù hợp áp dụng cho thiết kế hệ thống OOP theo kiến trúc module/package, không thích hợp dùng cho Functional Programming, nơi abstractness cần được định nghĩa lại.

---
