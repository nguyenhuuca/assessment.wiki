# A/I Chart (Abstractness – Instability)

## 📘 1. Introduction

The A/I Chart (also known as **Instability–Abstractness Chart**) was introduced by **Robert C. Martin (Uncle Bob)** in his book *"Agile Software Development: Principles, Patterns and Practices"* (2002). It helps analyze the structure of modules or packages in object-oriented programming based on two metrics:

* **Abstractness (A)** – The degree of abstraction
* **Instability (I)** – The likelihood of change
  ([stackoverflow](https://stackoverflow.com/questions/1031135/what-is-abstractness-vs-instability-graph), [Wikipedia](https://en.wikipedia.org/wiki/Software_package_metrics))

---

## 🕥 2. Core Metrics

### 2.1 Afferent & Efferent Coupling

* **Afferent Coupling (Ca)**: Number of modules/packages **depending on package A** (inbound)
* **Efferent Coupling (Ce)**: Number of modules/packages that **package A depends on** (outbound)
  ([go-architect.github.io](https://go-architect.github.io/docs/analysis-tools/instability-and-abstractness))

### 2.2 Instability (I)

```
I = Ce / (Ce + Ca)
```

* Ranges from 0 to 1
* `I ≈ 0`: **Stable** package (few dependencies, many dependents)
* `I ≈ 1`: **Unstable** package (depends on many others, rarely used)

### 2.3 Abstractness (A)

```
A = Na / Nc
```

* `Na`: Number of abstract classes/interfaces
* `Nc`: Total number of classes (abstract + concrete)
* `A = 1` → all abstract, `A = 0` → all concrete

### 2.4 Distance from **Main Sequence** (D)

```
D = | A + I - 1 |
```

* Main Sequence line: `A + I = 1`
* `D` measures the distance from this ideal balance:

  * **D ≈ 0**: Balanced (ideal design)
  * **Higher D** → might be in:

    * **Zone of Pain** (stable and concrete)
    * **Zone of Uselessness** (abstract but unused)
      ([odrotbohm.de](https://www.odrotbohm.de/2024/09/the-instability-abstractness-relationsship-an-alternative-view/))

---

## 🧠 3. Reasoning and Practical Value

### 💬 Why A + I ≈ 1?

* **Stable package (I low)** should be **highly abstract (A high)** to allow extensions
* **Concrete package (A low)** should be **easy to change (I high)**

### 📊 Empirical Observations

* Studies on open-source projects (e.g., MySQL, Java systems) show that packages near the Main Sequence tend to:

  * Have fewer bugs
  * Be less frequently changed
    ([computer.org](https://www.computer.org/csdl/proceedings-article/compsac/2014/3575a364/12OmNqBbHEP))

---

## ◼️ 4. Zones in the A/I Chart

| Region                  | Description                                                       |
| ----------------------- | ----------------------------------------------------------------- |
| **Main Sequence**       | A + I ≈ 1 → balanced and maintainable design                      |
| **Zone of Pain**        | Stable & Concrete (A ≈ 0, I ≈ 0) → hard to change, inflexible     |
| **Zone of Uselessness** | Abstract & Unstable (A ≈ 1, I ≈ 1) → unused, over-engineered      |
| **Effective Zone**      | Close to Main Sequence, proper abstraction/stability for its role |

---

## 🧪 5. Example Table

Assume the following:

| Package | Na | Nc | Ca | Ce | A   | I     | A+I   | D     |
| ------- | -- | -- | -- | -- | --- | ----- | ----- | ----- |
| `core`  | 5  | 10 | 20 | 2  | 0.5 | 0.091 | 0.591 | 0.409 |
| `impl`  | 0  | 8  | 1  | 15 | 0   | 0.938 | 0.938 | 0.062 |

* `core`: leans toward **Zone of Pain**
* `impl`: almost ideal (Main Sequence)

---

## ✅ 6. Conclusion

| Attribute           | Summary                                                          |
| ------------------- | ---------------------------------------------------------------- |
| Official standard?  | ❌ No (not IEEE/ISO), but widely adopted by Uncle Bob's community |
| Logical foundation? | ✔️ Yes, based on modular design principles                       |
| Empirical support?  | ✔️ Yes, some research shows correlation with maintainability     |
| Use with care?      | ✔️ Yes, helpful but not an absolute rule                         |

---

## 📚 7. References

* Robert C. Martin, *Agile Software Development: Principles, Patterns, and Practices* (2002)
* [Wikipedia: Software Package Metrics](https://en.wikipedia.org/wiki/Software_package_metrics)
* [JDepend Tool](https://clarkware.com/software/JDepend.html) (1996+)
* [odrotbohm.de blog](https://www.odrotbohm.de/2024/09/the-instability-abstractness-relationsship-an-alternative-view/)
* [aserebre.win.tue.nl lecture PDF](https://aserebre.win.tue.nl/2IS55/2011-2012/11.pdf)
* [IEEE Paper: Software Package Metrics and Evolution](https://www.computer.org/csdl/proceedings-article/compsac/2014/3575a364/12OmNqBbHEP)

---

> ⚠️ Note: These metrics are best applied to modular OOP systems. For functional programming, the definitions of "abstraction" and "instability" may need to be adapted.





























































































































