<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=30&pause=1000&color=FF6B35&center=true&vCenter=true&width=600&lines=🍕+Pizza+Sales+Analysis;SQL+%7C+MySQL+%7C+Data+Insights;Domino's+Data+Deep+Dive" alt="Typing SVG" />

<br/>

![SQL](https://img.shields.io/badge/SQL-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)
![Questions](https://img.shields.io/badge/Questions%20Solved-13-FF6B35?style=for-the-badge)
![Difficulty](https://img.shields.io/badge/Levels-Basic%20→%20Advanced-blueviolet?style=for-the-badge)

<br/>

> **An end-to-end SQL analysis of Domino's pizza sales data — uncovering revenue trends, bestsellers, and ordering patterns across 13 carefully crafted queries.**

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Questions Solved](#-questions-solved)
- [Key Insights](#-key-insights)
- [Tools Used](#️-tools-used)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Author](#-author)

---

## 🧠 Overview

This project dives deep into **Domino's pizza sales data** using **MySQL**, progressing through three tiers of complexity — from simple aggregations to advanced window functions and revenue contribution analysis.

```
🟢 Basic (5)  →  🟡 Intermediate (5)  →  🔴 Advanced (3)
```

Whether you're here to learn SQL or explore business insights from real-world sales data, this project has you covered.

---

## 🗃️ Dataset

The analysis is built on **4 relational tables**:

| Table | Description |
|-------|-------------|
| `orders` | Order IDs, dates, and timestamps |
| `order_details` | Line-item quantity per order |
| `pizzas` | Pizza ID, size, and price |
| `pizza_types` | Pizza name, category, and ingredients |

> Schema follows a classic star-schema layout — `order_details` sits at the center, joining orders and pizza metadata.

---

## ❓ Questions Solved

### 🟢 Basic — Foundations

| # | Question | Concept |
|---|----------|---------|
| 1 | Total number of orders placed | `COUNT` |
| 2 | Total revenue generated | `SUM`, `JOIN` |
| 3 | Highest priced pizza | `ORDER BY`, `LIMIT` |
| 4 | Most common pizza size ordered | `GROUP BY`, `COUNT` |
| 5 | Top 5 most ordered pizza types | `JOIN`, `GROUP BY`, `LIMIT` |

---

### 🟡 Intermediate — Going Deeper

| # | Question | Concept |
|---|----------|---------|
| 6 | Total quantity ordered per pizza category | Multi-table `JOIN` |
| 7 | Distribution of orders by hour of the day | `HOUR()`, `GROUP BY` |
| 8 | Category-wise distribution of pizzas | `JOIN`, `GROUP BY` |
| 9 | Average number of pizzas ordered per day | `Subquery`, `AVG` |
| 10 | Top 3 pizza types by revenue | `SUM`, `ORDER BY`, `LIMIT` |

---

### 🔴 Advanced — Business Intelligence

| # | Question | Concept |
|---|----------|---------|
| 11 | Percentage revenue contribution by pizza type | `SUM`, subquery, `ROUND` |
| 12 | Cumulative revenue over time | Window Function: `SUM() OVER` |
| 13 | Top 3 pizza types by revenue per category | Window Function: `RANK() OVER PARTITION BY` |

---

## 💡 Key Insights

```
📦  13 SQL queries  |  4 tables  |  3 difficulty levels
```

- 🕐 **Peak Order Hours** — Most orders cluster during lunch and dinner windows
- 📏 **Size Preference** — Large pizzas dominate order volumes
- 💰 **Revenue Leaders** — A small subset of pizza types drive the majority of revenue
- 📈 **Cumulative Trends** — Revenue grows steadily, with visible spikes around weekends
- 🏆 **Category Champions** — Each pizza category has a clear top-seller identified via `RANK() OVER PARTITION BY`

---

## 🛠️ Tools Used

<div>

![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MySQL Workbench](https://img.shields.io/badge/MySQL%20Workbench-IDE-blue?style=flat-square&logo=mysql&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Version%20Control-181717?style=flat-square&logo=github&logoColor=white)

</div>

---

## 📁 Project Structure

```
📦 pizza-sales-sql-analysis/
├── 📂 dataset/
│   ├── orders.csv
│   ├── order_details.csv
│   ├── pizzas.csv
│   └── pizza_types.csv
├── 📂 queries/
│   ├── basic_queries.sql
│   ├── intermediate_queries.sql
│   └── advanced_queries.sql
├── 📂 screenshots/           ← Query output screenshots
└── README.md
```

---

## ▶️ How to Run

```bash
# 1. Clone this repository
git clone https://github.com/KartikSharma/pizza-sales-sql-analysis.git

# 2. Open MySQL Workbench

# 3. Create and select a database
CREATE DATABASE pizza_sales;
USE pizza_sales;

# 4. Import the dataset (from /dataset folder)
#    Use Table Data Import Wizard in Workbench

# 5. Run queries from /queries folder
#    Start with basic_queries.sql → intermediate → advanced
```

---

## 👨‍💻 Author

<div align="center">

**Kartik Sharma**

[![GitHub](https://img.shields.io/badge/GitHub-KartikSharma-181717?style=for-the-badge&logo=github)](https://github.com/KartikSharma)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/kartiksharma)

*If you found this project helpful, consider giving it a ⭐ — it means a lot!*

</div>

---

<div align="center">

Made with ❤️ and 🍕 by **Kartik Sharma**

</div>
