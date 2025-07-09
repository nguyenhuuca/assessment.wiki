<html>
<body>

<hr>
<h1>Biểu đồ A/I (Abstractness – Instability)</h1>
<h2>📘 1. Giới thiệu</h2>
<p>Biểu đồ A/I (hoặc <strong>A/I Chart</strong>, <strong>Instability–Abstractness Chart</strong>) được đề xuất bởi <strong>Robert C. Martin (Uncle Bob)</strong> trong sách <em>"Agile Software Development: Principles, Patterns and Practices"</em> (2002) để phân tích cấu trúc module hoặc package OOP dựa trên hai chỉ số:</p>
<ul>
<li>
<p><strong>Abstractness (A)</strong> – Mức độ trừu tượng</p>
</li>
<li>
<p><strong>Instability (I)</strong> – Mức độ bất ổn về thay đổi<br>
(<a href="https://stackoverflow.com/questions/1031135/what-is-abstractness-vs-instability-graph?utm_source=chatgpt.com" title="What is Abstractness vs. Instability Graph? - Stack Overflow">stackoverflow.com</a>, <a href="https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com" title="Software package metrics">en.wikipedia.org</a>)</p>
</li>
</ul>
<hr>
<h2>📏 2. Các chỉ số cơ bản</h2>
<h3>2.1 Afferent &amp; Efferent Coupling</h3>
<ul>
<li>
<p><strong>Afferent Coupling (Ca)</strong>: số package/module <strong>phụ thuộc đến package A</strong> (inbound)</p>
</li>
<li>
<p><strong>Efferent Coupling (Ce)</strong>: số package/module mà <strong>package A phụ thuộc vào</strong> (outbound)<br>
(<a href="https://go-architect.github.io/docs/analysis-tools/instability-and-abstractness/?utm_source=chatgpt.com" title="Instability &amp; Abstractness | Go Architect">go-architect.github.io</a>)</p>
</li>
</ul>
<hr>
<h3>2.2 Instability (I)</h3>
<pre><code>I = Ce / (Ce + Ca)
</code></pre>
<ul>
<li>
<p>Giá trị từ 0 đến 1</p>
</li>
<li>
<p><code inline="">I ≈ 0</code>: package <strong>ổn định</strong> (không phụ thuộc nhiều, bị nhiều module khác phụ thuộc)</p>
</li>
<li>
<p><code inline="">I ≈ 1</code>: package <strong>bất ổn</strong> (phụ thuộc nhiều, ít được người khác phụ thuộc)<br>
</p>
</li>
</ul>
<hr>
<h3>2.3 Abstractness (A)</h3>
<pre><code>A = Na / Nc
</code></pre>
<ul>
<li>
<p><code inline="">Na</code>: số lớp <strong>abstract/interface</strong> trong package</p>
</li>
<li>
<p><code inline="">Nc</code>: tổng số lớp (abstract + concrete) trong package</p>
</li>
<li>
<p>Giá trị từ 0 đến 1. <code inline="">A = 1</code> → tất cả là abstract. <code inline="">A = 0</code> → toàn concrete.<br>
(<a href="https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com" title="Software package metrics">en.wikipedia.org</a>)</p>
</li>
</ul>
<hr>
<h3>2.4 Distance từ <strong>Main Sequence</strong> (D)</h3>
<pre><code>D = | A + I - 1 |
</code></pre>
<ul>
<li>
<p>“Main Sequence” là đường <code inline="">A + I = 1</code></p>
</li>
<li>
<p><code inline="">D</code> đo khoảng cách package đến đường này:</p>
<ul>
<li>
<p><strong>Gần 0</strong> → thiết kế cân bằng (ổn định – abstract tương ứng)</p>
</li>
<li>
<p><strong>Tăng</strong> → có thể rơi vào:</p>
<ul>
<li>
<p><strong>Zone of Pain</strong> (đặc biệt unstable nhưng concrete)</p>
</li>
<li>
<p><strong>Zone of Uselessness</strong> (rất stable nhưng concrete, ít dùng)<br>
(<a href="https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com" title="Software package metrics">en.wikipedia.org</a>, <a href="https://www.odrotbohm.de/2024/09/the-instability-abstractness-relationsship-an-alternative-view/?utm_source=chatgpt.com" title="The Instability-Abstractness-Relationship — An Alternative View">odrotbohm.de</a>)</p>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🧠 3. Lý luận &amp; Giá trị thực tiễn</h2>
<h3>💬 Tại sao A + I ≈ 1?</h3>
<ul>
<li>
<p>Package <strong>ổn định (I thấp)</strong> nên phải <strong>trừu tượng cao (A cao)</strong> để có thể mở rộng mà không phá vỡ</p>
</li>
<li>
<p>Package <strong>concrete (A thấp)</strong> nên <strong>dễ sửa đổi (I cao)</strong> để không trở thành rào cản</p>
</li>
</ul>
<hr>
<h3>📊 Ứng dụng thực nghiệm</h3>
<ul>
<li>
<p>Nghiên cứu trên nhiều dự án Open-source (MySQL, các hệ thống Java) cho thấy các package gần Main Sequence thường:</p>
<ul>
<li>
<p>Ít lỗi hơn</p>
</li>
<li>
<p>Ít thay đổi hơn<br>
</p>
</li>
</ul>
</li>
<li>
<p>Một số đề xuất cải tiến metrics (cân nhắc trọng số phụ thuộc vào responsibility package)<br>
(<a href="https://www.computer.org/csdl/proceedings-article/compsac/2014/3575a364/12OmNqBbHEP?utm_source=chatgpt.com" title="Instability and Abstractness Metrics Based on Responsibility">computer.org</a>)</p>
</li>
</ul>
<hr>
<h2>◼️ 4. Các vùng trên A/I Chart</h2>

Vị trí trên đồ thị | Mô tả ngắn gọn
-- | --
Main Sequence | A + I ≈ 1 → cấu trúc cân bằng, lý tưởng
Zone of Pain | Concrete & Stable (A ≈ 0, I ≈ 0) → khó mở rộng, dễ hỏng khi thay đổi
Zone of Uselessness | Abstract & Unstable (A ≈ 1, I ≈ 1) → không có ai dùng, lãng phí tài nguyên
Zone hiệu quả | Gần đường Main Sequence, phù hợp với chức năng của package


<hr>
<h2>📚 7. Tài liệu/tham khảo</h2>
<ul>
<li>
<p>Robert C. Martin, <em>Agile Software Development: Principles, Patterns, and Practices</em> (2002) — chứa định nghĩa A, I, D và Main Sequence (<a href="https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com" title="Software package metrics">en.wikipedia.org</a>, <a href="https://www.odrotbohm.de/2024/09/the-instability-abstractness-relationsship-an-alternative-view/?utm_source=chatgpt.com" title="The Instability-Abstractness-Relationship — An Alternative View">odrotbohm.de</a>, <a href="https://aserebre.win.tue.nl/2IS55/2011-2012/11.pdf?utm_source=chatgpt.com" title="Software metrics (3)">aserebre.win.tue.nl</a>, <a href="https://arxiv.org/abs/1901.04217?utm_source=chatgpt.com" title="On the Diversity of Software Package Popularity Metrics: An Empirical Study of npm">arxiv.org</a>, <a href="https://overbring.com/blog/2024-05-01-uncle-bob-when-agile-fell-apart/?utm_source=chatgpt.com" title="What made Agile fall apart (according to Uncle Bob)">overbring.com</a>, <a href="https://gist.github.com/cedrickchee/55ecfbaac643bf0c24da6874bf4feb08?utm_source=chatgpt.com" title="Summary of &quot;Clean Code&quot; by Robert C. Martin · GitHub">gist.github.com</a>, <a href="https://cdn.bookey.app/files/pdf/book/en/agile-software-development--principles--patterns--and-practices.pdf?utm_source=chatgpt.com" title="Agile Software Development, Principles, Patterns, And Practices">cdn.bookey.app</a>)</p>
</li>
<li>
<p>JDepend (1996+) — tool áp dụng A/I metrics</p>
</li>
<li>
<p>Bài phân tích empirical: <em>“Software Package Metrics and their Impact on Software Evolution”</em> (2009) (<a href="https://aserebre.win.tue.nl/2IS55/2011-2012/11.pdf?utm_source=chatgpt.com" title="Software metrics (3)">aserebre.win.tue.nl</a>)</p>
</li>
<li>
<p>Khoá học/slide: <em>Software package metrics</em> (Univ. Colorado) </p>
</li>
<li>
<p>Bài blog phân tích cập nhật: <em>“The Instability‑Abstractness‑Relationship — An Alternative View”</em> (Sep 2024) (<a href="https://www.odrotbohm.de/2024/09/the-instability-abstractness-relationsship-an-alternative-view/?utm_source=chatgpt.com" title="The Instability-Abstractness-Relationship — An Alternative View">odrotbohm.de</a>)</p>
</li>
</ul>
<hr>
<blockquote>
<p><strong>Lưu ý</strong>: Các chỉ số này phù hợp áp dụng cho thiết kế hệ thống OOP theo kiến trúc module/package, không thích hợp dùng cho Functional Programming, nơi abstractness cần được định nghĩa lại.</p>
</blockquote>
<hr>
<p>Bạn có thể copy file này vào wiki. Nếu cần công thức Latex, biểu đồ mẫu, hoặc template Markdown mở rộng, mình hỗ trợ tiếp!</p></body></html><!--EndFragment-->
</body>
</html>Dưới đây là phiên bản *Markdown* tiếng Việt cho wiki Git của bạn về **A/I Chart (Abstractness và Instability)**, có tổng hợp kiến thức từ Uncle Bob và các nguồn học thuật:

---

# Biểu đồ A/I (Abstractness – Instability)

## 📘 1. Giới thiệu

Biểu đồ A/I (hoặc **A/I Chart**, **Instability–Abstractness Chart**) được đề xuất bởi **Robert C. Martin (Uncle Bob)** trong sách *"Agile Software Development: Principles, Patterns and Practices"* (2002) để phân tích cấu trúc module hoặc package OOP dựa trên hai chỉ số:

* **Abstractness (A)** – Mức độ trừu tượng
* **Instability (I)** – Mức độ bất ổn về thay đổi
  ([[stackoverflow.com](https://stackoverflow.com/questions/1031135/what-is-abstractness-vs-instability-graph?utm_source=chatgpt.com)][1], [[en.wikipedia.org](https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com)][2])

---

## 📏 2. Các chỉ số cơ bản

### 2.1 Afferent & Efferent Coupling

* **Afferent Coupling (Ca)**: số package/module **phụ thuộc đến package A** (inbound)
* **Efferent Coupling (Ce)**: số package/module mà **package A phụ thuộc vào** (outbound)
  ([[go-architect.github.io](https://go-architect.github.io/docs/analysis-tools/instability-and-abstractness/?utm_source=chatgpt.com)][3])

---

### 2.2 Instability (I)

```
I = Ce / (Ce + Ca)
```

* Giá trị từ 0 đến 1
* `I ≈ 0`: package **ổn định** (không phụ thuộc nhiều, bị nhiều module khác phụ thuộc)
* `I ≈ 1`: package **bất ổn** (phụ thuộc nhiều, ít được người khác phụ thuộc)


---

### 2.3 Abstractness (A)

```
A = Na / Nc
```

* `Na`: số lớp **abstract/interface** trong package
* `Nc`: tổng số lớp (abstract + concrete) trong package
* Giá trị từ 0 đến 1. `A = 1` → tất cả là abstract. `A = 0` → toàn concrete.
  ([[en.wikipedia.org](https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com)][2])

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
      ([[en.wikipedia.org](https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com)][2], [[odrotbohm.de](https://www.odrotbohm.de/2024/09/the-instability-abstractness-relationsship-an-alternative-view/?utm_source=chatgpt.com)][4])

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

* Một số đề xuất cải tiến metrics (cân nhắc trọng số phụ thuộc vào responsibility package)
  ([[computer.org](https://www.computer.org/csdl/proceedings-article/compsac/2014/3575a364/12OmNqBbHEP?utm_source=chatgpt.com)][5])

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

* Robert C. Martin, *Agile Software Development: Principles, Patterns, and Practices* (2002) — chứa định nghĩa A, I, D và Main Sequence ([[en.wikipedia.org](https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com)][2], [[odrotbohm.de](https://www.odrotbohm.de/2024/09/the-instability-abstractness-relationsship-an-alternative-view/?utm_source=chatgpt.com)][4], [[aserebre.win.tue.nl](https://aserebre.win.tue.nl/2IS55/2011-2012/11.pdf?utm_source=chatgpt.com)][6], [[arxiv.org](https://arxiv.org/abs/1901.04217?utm_source=chatgpt.com)][7], [[overbring.com](https://overbring.com/blog/2024-05-01-uncle-bob-when-agile-fell-apart/?utm_source=chatgpt.com)][8], [[gist.github.com](https://gist.github.com/cedrickchee/55ecfbaac643bf0c24da6874bf4feb08?utm_source=chatgpt.com)][9], [[cdn.bookey.app](https://cdn.bookey.app/files/pdf/book/en/agile-software-development--principles--patterns--and-practices.pdf?utm_source=chatgpt.com)][10])
* JDepend (1996+) — tool áp dụng A/I metrics
* Bài phân tích empirical: *“Software Package Metrics and their Impact on Software Evolution”* (2009) ([[aserebre.win.tue.nl](https://aserebre.win.tue.nl/2IS55/2011-2012/11.pdf?utm_source=chatgpt.com)][6])
* Khoá học/slide: *Software package metrics* (Univ. Colorado)&#x20;
* Bài blog phân tích cập nhật: *“The Instability‑Abstractness‑Relationship — An Alternative View”* (Sep 2024) ([[odrotbohm.de](https://www.odrotbohm.de/2024/09/the-instability-abstractness-relationsship-an-alternative-view/?utm_source=chatgpt.com)][4])

---

> **Lưu ý**: Các chỉ số này phù hợp áp dụng cho thiết kế hệ thống OOP theo kiến trúc module/package, không thích hợp dùng cho Functional Programming, nơi abstractness cần được định nghĩa lại.

---

Bạn có thể copy file này vào wiki. Nếu cần công thức Latex, biểu đồ mẫu, hoặc template Markdown mở rộng, mình hỗ trợ tiếp!

[1]: https://stackoverflow.com/questions/1031135/what-is-abstractness-vs-instability-graph?utm_source=chatgpt.com "What is Abstractness vs. Instability Graph? - Stack Overflow"
[2]: https://en.wikipedia.org/wiki/Software_package_metrics?utm_source=chatgpt.com "Software package metrics"
[3]: https://go-architect.github.io/docs/analysis-tools/instability-and-abstractness/?utm_source=chatgpt.com "Instability & Abstractness | Go Architect"
[4]: https://www.odrotbohm.de/2024/09/the-instability-abstractness-relationsship-an-alternative-view/?utm_source=chatgpt.com "The Instability-Abstractness-Relationship — An Alternative View"
[5]: https://www.computer.org/csdl/proceedings-article/compsac/2014/3575a364/12OmNqBbHEP?utm_source=chatgpt.com "Instability and Abstractness Metrics Based on Responsibility"
[6]: https://aserebre.win.tue.nl/2IS55/2011-2012/11.pdf?utm_source=chatgpt.com "Software metrics (3)"
[7]: https://arxiv.org/abs/1901.04217?utm_source=chatgpt.com "On the Diversity of Software Package Popularity Metrics: An Empirical Study of npm"
[8]: https://overbring.com/blog/2024-05-01-uncle-bob-when-agile-fell-apart/?utm_source=chatgpt.com "What made Agile fall apart (according to Uncle Bob)"
[9]: https://gist.github.com/cedrickchee/55ecfbaac643bf0c24da6874bf4feb08?utm_source=chatgpt.com "Summary of \"Clean Code\" by Robert C. Martin · GitHub"
[10]: https://cdn.bookey.app/files/pdf/book/en/agile-software-development--principles--patterns--and-practices.pdf?utm_source=chatgpt.com "Agile Software Development, Principles, Patterns, And Practices"