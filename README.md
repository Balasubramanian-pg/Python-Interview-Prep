# Python, PySpark & Data Engineering Interview Prep — 524 Guides (LeetCode, DataLemur & StrataScratch)

[![GitHub stars](https://img.shields.io/github/stars/Balasubramanian-pg/Python-Interview-Prep?style=flat-square)](https://github.com/Balasubramanian-pg/Python-Interview-Prep/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/Balasubramanian-pg/Python-Interview-Prep?style=flat-square)](https://github.com/Balasubramanian-pg/Python-Interview-Prep/network/members)
[![GitHub last commit](https://img.shields.io/github/last-commit/Balasubramanian-pg/Python-Interview-Prep?style=flat-square)](https://github.com/Balasubramanian-pg/Python-Interview-Prep/commits/main)
[![Guides](https://img.shields.io/badge/Guides-524-blue?style=flat-square)](#complete-guide-index)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](#contributing)

> A structured, open-source technical interview preparation repository containing **524 Markdown guides** (534 total Markdown files) covering **DataLemur Python** (52 guides), **LeetCode** (327 guides), and **StrataScratch PySpark & Spark architecture theory** (145 guides), plus a comprehensive **69-pattern Senior vs. Junior Python engineering guide**. Designed for Data Engineers, Python Developers, Analytics Engineers, Data Scientists, and Senior / Solution-Lead candidates preparing for coding and system-level technical interviews.

---

## Quick Navigation

- [Core Framing: Junior vs. Senior Python Mindset](#core-framing-junior-vs-senior-python-mindset)
- [Repository Structure](#repository-structure)
- [Learning Path by Role](#learning-path-by-role)
- [Complete Guide Index](#complete-guide-index)
- [Senior vs. Junior Python Code Guide (69 Insights)](#senior-vs-junior-python-code-guide)
- [FAQ](#faq)
- [How to Cite This Repository](#how-to-cite-this-repository)
- [Contributing](#contributing)

---

## Core Framing: Junior vs. Senior Python Mindset

The difference between junior and senior Python code is rarely about syntax knowledge—both can write valid Python. The real difference appears in **how problems are modeled, how systems are structured, and how code behaves under scale, change, and failure**.

| Dimension | Junior Code | Senior / Solution-Lead Code |
| :--- | :--- | :--- |
| **Structure** | Script-like | Modular architecture |
| **Types** | Dynamic | Typed contracts |
| **Errors** | Minimal handling | Defensive programming & explicit exceptions |
| **Complexity** | Nested logic | Guard clauses & early returns |
| **Reuse** | Copy-paste | Clean abstractions & stdlib utilities |
| **Data modeling** | Raw dictionaries | Domain objects (`dataclass`, `Enum`) |
| **Performance** | Not considered | Algorithm-aware (`set`/`dict`, generators, batching) |
| **Observability** | `print()` | Structured logging & metrics |
| **Maintainability** | Low | High |

> **Key Takeaway:** Junior code asks *"How do I make this work?"* Senior code asks *"How will this behave in production, at 100x scale, under failure, and when another engineer maintains it?"* See the full [Senior vs. Junior Python Code Guide](#senior-vs-junior-python-code-guide) below for all 69 side-by-side code examples.

---

## Repository Structure

| Module / Directory | Guides | Coverage & Key Topics |
| :--- | :---: | :--- |
| [Data Lemur (Python)](Data%20Lemur%20%28Python%29) | **52** | Company-tagged Python coding challenges (Easy: 22, Medium: 28, Hard: 1) plus a master company/difficulty index (`Data Lemur.md`). Covers arrays, strings, matrices, hashing, math, and sliding windows. |
| [Leetcode](Leetcode) | **327** | Structured problem write-ups organized by difficulty (Easy: 126, Medium: 139, Hard: 62). Great for daily SQL/data-querying and algorithmic interview drills. |
| [PySpark](PySpark) | **145** | StrataScratch PySpark interview problems (Easy: 32, Medium: 47, Hard: 60) with DataFrame API and PySpark SQL solutions, plus **6 core theory & architecture guides** (Spark execution model, lazy evaluation, Catalyst & Tungsten, shuffling & memory, join strategies, window functions). |
| [README.md](README.md) | *(Index + Guide)* | Master navigation index, role-based learning paths, FAQ, citations, and the full 69-pattern Senior vs. Junior Python Engineering Guide. |
| [llms.txt](llms.txt) | *(LLM Index)* | Canonical [llmstxt.org](https://llmstxt.org/) index with direct GitHub URLs to all 524 guides for accurate AI/LLM discovery and citation. |

---

## Learning Path by Role

| Target Role | Recommended Path | Focus Areas |
| :--- | :--- | :--- |
| **Python Developer (Easy → Medium)** | [Data Lemur (Python)](Data%20Lemur%20%28Python%29) Easy (22) → Medium (28) → [Senior vs. Junior Python Code Guide](#senior-vs-junior-python-code-guide) | Idiomatic Python, data structures (`set`/`dict`), matrix manipulation, clean abstractions, and defensive coding. |
| **Data Engineer / Big Data Candidate** | [PySpark Theory Concepts](PySpark/004%20Pyspark%20Theory%20Concepts) (6) → [PySpark Easy](PySpark/001%20Easy) (32) → [PySpark Medium](PySpark/002%20Medium) (47) → [PySpark Hard](PySpark/003%20Hard) (60) | Spark execution model, Catalyst Optimizer, Tungsten, shuffle/skew tuning, Broadcast vs. Sort-Merge joins, window functions, and retention metrics. |
| **Analytics Engineer / Data Scientist** | [Data Lemur (Python)](Data%20Lemur%20%28Python%29) → [LeetCode Easy](Leetcode/Easy) (126) → [LeetCode Medium](Leetcode/Medium) (139) → [PySpark Medium](PySpark/002%20Medium) | Aggregations, window functions, cohorts, rankings, correlation, and translating SQL thinking into PySpark DataFrames. |
| **Senior / Solution-Lead Python Engineer** | [Senior vs. Junior Python Code Guide](#senior-vs-junior-python-code-guide) → [PySpark Theory Concepts](PySpark/004%20Pyspark%20Theory%20Concepts) → [LeetCode Hard](Leetcode/Hard) (62) & [PySpark Hard](PySpark/003%20Hard) (60) | Domain modeling, type contracts, separation of concerns, testability, observability, idempotency, failure modes, and distributed system performance. |

---

## Complete Guide Index

All **524 lesson guides** are linked directly below by module and difficulty. Expand any section to jump straight to a specific problem.

### [Data Lemur (Python)](Data%20Lemur%20%28Python%29) — 52 Guides

- [Data Lemur](Data%20Lemur%20%28Python%29/Data%20Lemur.md)

<details>
<summary><strong>DataLemur — Easy (22 guides)</strong></summary>

- [Another One](Data%20Lemur%20%28Python%29/Easy/01%20-%20Another%20One/Another%20One.md)
- [Arithmetic Triplets](Data%20Lemur%20%28Python%29/Easy/02%20-%20Arithmetic%20Triplets/Arithmetic%20Triplets.md)
- [Base 13 Conversion](Data%20Lemur%20%28Python%29/Easy/03%20-%20Base%2013%20Conversion/Base%2013%20Conversion.md)
- [Collatz Sequence Steps](Data%20Lemur%20%28Python%29/Easy/04%20-%20Collatz%20Sequence%20Steps/Collatz%20Sequence%20Steps.md)
- [Compound Interest](Data%20Lemur%20%28Python%29/Easy/05%20-%20Compound%20Interest/Compound%20Interest.md)
- [Contains Duplicate](Data%20Lemur%20%28Python%29/Easy/06%20-%20Contains%20Duplicate/Contains%20Duplicate.md)
- [Counting Letters In Numbers](Data%20Lemur%20%28Python%29/Easy/07%20-%20Counting%20Letters%20In%20Numbers/Counting%20Letters%20In%20Numbers.md)
- [Factorial Formula](Data%20Lemur%20%28Python%29/Easy/08%20-%20Factorial%20Formula/Factorial%20Formula.md)
- [Fizz Buzz Sum](Data%20Lemur%20%28Python%29/Easy/09%20-%20Fizz%20Buzz%20Sum/Fizz%20Buzz%20Sum.md)
- [Intersection Of Two Lists](Data%20Lemur%20%28Python%29/Easy/10%20-%20Intersection%20of%20Two%20Lists/Intersection%20of%20Two%20Lists.md)
- [Is Anagram](Data%20Lemur%20%28Python%29/Easy/11%20-%20Is%20Anagram/Is%20Anagram.md)
- [Is Palindrome](Data%20Lemur%20%28Python%29/Easy/12%20-%20Is%20Palindrome/Is%20Palindrome.md)
- [Max Profit Trading Stocks](Data%20Lemur%20%28Python%29/Easy/13%20-%20Max%20Profit%20Trading%20Stocks/Max%20Profit%20Trading%20Stocks.md)
- [Missing Integer](Data%20Lemur%20%28Python%29/Easy/14%20-%20Missing%20Integer/Missing%20Integer.md)
- [Pascals Triangle Part 2](Data%20Lemur%20%28Python%29/Easy/15%20-%20Pascals%20Triangle%20Part%202/Pascals%20Triangle%20Part%202.md)
- [Pascals Triangle](Data%20Lemur%20%28Python%29/Easy/16%20-%20Pascals%20Triangle/Pascals%20Triangle.md)
- [Roman To Integer](Data%20Lemur%20%28Python%29/Easy/17%20-%20Roman%20to%20Integer/Roman%20to%20Integer.md)
- [Salary Inequity](Data%20Lemur%20%28Python%29/Easy/18%20-%20Salary%20Inequity/Salary%20Inequity.md)
- [Same Stripes](Data%20Lemur%20%28Python%29/Easy/19%20-%20Same%20Stripes/Same%20Stripes.md)
- [Straight Line](Data%20Lemur%20%28Python%29/Easy/20%20-%20Straight%20Line/Straight%20Line.md)
- [Triangular Sum](Data%20Lemur%20%28Python%29/Easy/21%20-%20Triangular%20Sum/Triangular%20Sum.md)
- [Weakest Strong Link](Data%20Lemur%20%28Python%29/Easy/22%20-%20Weakest%20Strong%20Link/Weakest%20Strong%20Link.md)

</details>

<details>
<summary><strong>DataLemur — Medium (28 guides)</strong></summary>

- [Average Subarray](Data%20Lemur%20%28Python%29/Medium/01%20-%20Average%20Subarray/Average%20Subarray.md)
- [Clock Wise Matrix Rotation](Data%20Lemur%20%28Python%29/Medium/02%20-%20Clock-wise%20Matrix%20Rotation/Clock-wise%20Matrix%20Rotation.md)
- [Coin Change](Data%20Lemur%20%28Python%29/Medium/03%20-%20Coin%20Change/Coin%20Change.md)
- [Data Conference Attendees](Data%20Lemur%20%28Python%29/Medium/04%20-%20Data%20Conference%20Attendees/Data%20Conference%20Attendees.md)
- [Factorial Trailing Zeroes](Data%20Lemur%20%28Python%29/Medium/05%20-%20Factorial%20Trailing%20Zeroes/Factorial%20Trailing%20Zeroes.md)
- [Generate Fractions](Data%20Lemur%20%28Python%29/Medium/06%20-%20Generate%20Fractions/Generate%20Fractions.md)
- [Gift Card Satisfaction](Data%20Lemur%20%28Python%29/Medium/07%20-%20Gift%20Card%20Satisfaction/Gift%20Card%20Satisfaction.md)
- [Idle Gpu Days](Data%20Lemur%20%28Python%29/Medium/09%20-%20Idle%20GPU%20Days/Idle%20GPU%20Days.md)
- [Integer To Roman](Data%20Lemur%20%28Python%29/Medium/10%20-%20Integer%20to%20Roman/Integer%20to%20Roman.md)
- [Largest Contiguous Subarray Sum](Data%20Lemur%20%28Python%29/Medium/11%20-%20Largest%20Contiguous%20Subarray%20Sum/Largest%20Contiguous%20Subarray%20Sum.md)
- [Largest Prime Factor](Data%20Lemur%20%28Python%29/Medium/12%20-%20Largest%20Prime%20Factor/Largest%20Prime%20Factor.md)
- [Longest Consecutive Sequence](Data%20Lemur%20%28Python%29/Medium/13%20-%20Longest%20Consecutive%20Sequence/Longest%20Consecutive%20Sequence.md)
- [Looping Number](Data%20Lemur%20%28Python%29/Medium/14%20-%20Looping%20Number/Looping%20Number.md)
- [Matrix Rotation](Data%20Lemur%20%28Python%29/Medium/15%20-%20Matrix%20Rotation/Matrix%20Rotation.md)
- [Max Product Of Three Numbers](Data%20Lemur%20%28Python%29/Medium/16%20-%20Max%20Product%20of%20Three%20Numbers/Max%20Product%20of%20Three%20Numbers.md)
- [Merge Conflicts](Data%20Lemur%20%28Python%29/Medium/17%20-%20Merge%20Conflicts/Merge%20Conflicts.md)
- [Min Amplitude](Data%20Lemur%20%28Python%29/Medium/18%20-%20Min%20Amplitude/Min%20Amplitude.md)
- [Most Popular Integers](Data%20Lemur%20%28Python%29/Medium/19%20-%20Most%20Popular%20Integers/Most%20Popular%20Integers.md)
- [Pearson Correlation Coefficient](Data%20Lemur%20%28Python%29/Medium/20%20-%20Pearson%20Correlation%20Coefficient/Pearson%20Correlation%20Coefficient.md)
- [Rotating Factorial](Data%20Lemur%20%28Python%29/Medium/21%20-%20Rotating%20Factorial/Rotating%20Factorial.md)
- [Smallest Multiple](Data%20Lemur%20%28Python%29/Medium/22%20-%20Smallest%20Multiple/Smallest%20Multiple.md)
- [Spiral Matrix](Data%20Lemur%20%28Python%29/Medium/23%20-%20Spiral%20Matrix/Spiral%20Matrix.md)
- [Two Sum Part 2](Data%20Lemur%20%28Python%29/Medium/24%20-%20Two%20Sum%20Part%202/Two%20Sum%20Part%202.md)
- [Two Sum Part 3](Data%20Lemur%20%28Python%29/Medium/25%20-%20Two%20Sum%20Part%203/Two%20Sum%20Part%203.md)
- [Two Sum](Data%20Lemur%20%28Python%29/Medium/26%20-%20Two%20Sum/Two%20Sum.md)
- [Video Ads Insertion](Data%20Lemur%20%28Python%29/Medium/27%20-%20Video%20Ads%20Insertion/Video%20Ads%20Insertion.md)
- [K Radius Average](Data%20Lemur%20%28Python%29/Medium/28%20-%20k-Radius%20Average/k-Radius%20Average.md)
- [Hill Climbing](Data%20Lemur%20%28Python%29/Medium/Hill%20Climbing.md)

</details>

<details>
<summary><strong>DataLemur — Hard (1 guides)</strong></summary>

- [Word Search](Data%20Lemur%20%28Python%29/Hard/Word%20Search.md)

</details>

### [Leetcode](Leetcode) — 327 Guides

<details>
<summary><strong>LeetCode — Easy (126 guides)</strong></summary>

- [1050. Actors And Directors Who Cooperated At Least Three Times](Leetcode/Easy/1050.%20Actors%20and%20Directors%20Who%20Cooperated%20At%20Least%20Three%20Times/README.md)
- [1068. Product Sales Analysis I](Leetcode/Easy/1068.%20Product%20Sales%20Analysis%20I/README.md)
- [1069. Product Sales Analysis Ii](Leetcode/Easy/1069.%20Product%20Sales%20Analysis%20II/README.md)
- [1075. Project Employees I](Leetcode/Easy/1075.%20Project%20Employees%20I/README.md)
- [1076. Project Employees Ii](Leetcode/Easy/1076.%20Project%20Employees%20II/README.md)
- [1082. Sales Analysis I](Leetcode/Easy/1082.%20Sales%20Analysis%20I/README.md)
- [1083. Sales Analysis Ii](Leetcode/Easy/1083.%20Sales%20Analysis%20II/README.md)
- [1084. Sales Analysis Iii](Leetcode/Easy/1084.%20Sales%20Analysis%20III/README.md)
- [1113. Reported Posts](Leetcode/Easy/1113.%20Reported%20Posts/README.md)
- [1141. User Activity For The Past 30 Days I](Leetcode/Easy/1141.%20User%20Activity%20for%20the%20Past%2030%20Days%20I/README.md)
- [1142. User Activity For The Past 30 Days Ii](Leetcode/Easy/1142.%20User%20Activity%20for%20the%20Past%2030%20Days%20II/README.md)
- [1148. Article Views I](Leetcode/Easy/1148.%20Article%20Views%20I/README.md)
- [1173. Immediate Food Delivery I](Leetcode/Easy/1173.%20Immediate%20Food%20Delivery%20I/README.md)
- [1179. Reformat Department Table](Leetcode/Easy/1179.%20Reformat%20Department%20Table/README.md)
- [1211. Queries Quality And Percentage](Leetcode/Easy/1211.%20Queries%20Quality%20and%20Percentage/README.md)
- [1241. Number Of Comments Per Post](Leetcode/Easy/1241.%20Number%20of%20Comments%20per%20Post/README.md)
- [1251. Average Selling Price](Leetcode/Easy/1251.%20Average%20Selling%20Price/README.md)
- [1280. Students And Examinations](Leetcode/Easy/1280.%20Students%20and%20Examinations/README.md)
- [1294. Weather Type In Each Country](Leetcode/Easy/1294.%20Weather%20Type%20in%20Each%20Country/README.md)
- [1303. Find The Team Size](Leetcode/Easy/1303.%20Find%20the%20Team%20Size/README.md)
- [1322. Ads Performance](Leetcode/Easy/1322.%20Ads%20Performance/README.md)
- [1327. List The Products Ordered In A Period](Leetcode/Easy/1327.%20List%20the%20Products%20Ordered%20in%20a%20Period/README.md)
- [1350. Students With Invalid Departments](Leetcode/Easy/1350.%20Students%20With%20Invalid%20Departments/README.md)
- [1378. Replace Employee Id With The Unique Identifier](Leetcode/Easy/1378.%20Replace%20Employee%20ID%20With%20The%20Unique%20Identifier/README.md)
- [1407. Top Travellers](Leetcode/Easy/1407.%20Top%20Travellers/README.md)
- [1421. Npv Queries](Leetcode/Easy/1421.%20NPV%20Queries/README.md)
- [1435. Create A Session Bar Chart](Leetcode/Easy/1435.%20Create%20a%20Session%20Bar%20Chart/README.md)
- [1484. Group Sold Products By The Date](Leetcode/Easy/1484.%20Group%20Sold%20Products%20By%20The%20Date/README.md)
- [1495. Friendly Movies Streamed Last Month](Leetcode/Easy/1495.%20Friendly%20Movies%20Streamed%20Last%20Month/README.md)
- [1517. Find Users With Valid E Mails](Leetcode/Easy/1517.%20Find%20Users%20With%20Valid%20E-Mails/README.md)
- [1527. Patients With A Condition](Leetcode/Easy/1527.%20Patients%20With%20a%20Condition/README.md)
- [1543. Fix Product Name Format](Leetcode/Easy/1543.%20Fix%20Product%20Name%20Format/README.md)
- [1565. Unique Orders And Customers Per Month](Leetcode/Easy/1565.%20Unique%20Orders%20and%20Customers%20Per%20Month/README.md)
- [1571. Warehouse Manager](Leetcode/Easy/1571.%20Warehouse%20Manager/README.md)
- [1581. Customer Who Visited But Did Not Make Any Transactions](Leetcode/Easy/1581.%20Customer%20Who%20Visited%20but%20Did%20Not%20Make%20Any%20Transactions/README.md)
- [1587. Bank Account Summary Ii](Leetcode/Easy/1587.%20Bank%20Account%20Summary%20II/README.md)
- [1607. Sellers With No Sales](Leetcode/Easy/1607.%20Sellers%20With%20No%20Sales/README.md)
- [1623. All Valid Triplets That Can Represent A Country](Leetcode/Easy/1623.%20All%20Valid%20Triplets%20That%20Can%20Represent%20a%20Country/README.md)
- [1633. Percentage Of Users Attended A Contest](Leetcode/Easy/1633.%20Percentage%20of%20Users%20Attended%20a%20Contest/README.md)
- [1661. Average Time Of Process Per Machine](Leetcode/Easy/1661.%20Average%20Time%20of%20Process%20per%20Machine/README.md)
- [1667. Fix Names In A Table](Leetcode/Easy/1667.%20Fix%20Names%20in%20a%20Table/README.md)
- [1677. Product'S Worth Over Invoices](Leetcode/Easy/1677.%20Product%27s%20Worth%20Over%20Invoices/README.md)
- [1683. Invalid Tweets](Leetcode/Easy/1683.%20Invalid%20Tweets/README.md)
- [1693. Daily Leads And Partners](Leetcode/Easy/1693.%20Daily%20Leads%20and%20Partners/README.md)
- [1729. Find Followers Count](Leetcode/Easy/1729.%20Find%20Followers%20Count/README.md)
- [1731. The Number Of Employees Which Report To Each Employee](Leetcode/Easy/1731.%20The%20Number%20of%20Employees%20Which%20Report%20to%20Each%20Employee/README.md)
- [1741. Find Total Time Spent By Each Employee](Leetcode/Easy/1741.%20Find%20Total%20Time%20Spent%20by%20Each%20Employee/README.md)
- [175. Combine Two Tables](Leetcode/Easy/175.%20Combine%20Two%20Tables/README.md)
- [1757. Recyclable And Low Fat Products](Leetcode/Easy/1757.%20Recyclable%20and%20Low%20Fat%20Products/README.md)
- [1777. Product'S Price For Each Store](Leetcode/Easy/1777.%20Product%27s%20Price%20for%20Each%20Store/README.md)
- [1789. Primary Department For Each Employee](Leetcode/Easy/1789.%20Primary%20Department%20for%20Each%20Employee/README.md)
- [1795. Rearrange Products Table](Leetcode/Easy/1795.%20Rearrange%20Products%20Table/README.md)
- [1809. Ad Free Sessions](Leetcode/Easy/1809.%20Ad-Free%20Sessions/README.md)
- [181. Employees Earning More Than Their Managers](Leetcode/Easy/181.%20Employees%20Earning%20More%20Than%20Their%20Managers/README.md)
- [182. Duplicate Emails](Leetcode/Easy/182.%20Duplicate%20Emails/README.md)
- [1821. Find Customers With Positive Revenue This Year](Leetcode/Easy/1821.%20Find%20Customers%20With%20Positive%20Revenue%20this%20Year/README.md)
- [183. Customers Who Never Order](Leetcode/Easy/183.%20Customers%20Who%20Never%20Order/README.md)
- [1853. Convert Date Format](Leetcode/Easy/1853.%20Convert%20Date%20Format/README.md)
- [1873. Calculate Special Bonus](Leetcode/Easy/1873.%20Calculate%20Special%20Bonus/README.md)
- [1890. The Latest Login In 2020](Leetcode/Easy/1890.%20The%20Latest%20Login%20in%202020/README.md)
- [1939. Users That Actively Request Confirmation Messages](Leetcode/Easy/1939.%20Users%20That%20Actively%20Request%20Confirmation%20Messages/README.md)
- [196. Delete Duplicate Emails](Leetcode/Easy/196.%20Delete%20Duplicate%20Emails/README.md)
- [1965. Employees With Missing Information](Leetcode/Easy/1965.%20Employees%20With%20Missing%20Information/README.md)
- [197. Rising Temperature](Leetcode/Easy/197.%20Rising%20Temperature/README.md)
- [1978. Employees Whose Manager Left The Company](Leetcode/Easy/1978.%20Employees%20Whose%20Manager%20Left%20the%20Company/README.md)
- [2026. Low Quality Problems](Leetcode/Easy/2026.%20Low-Quality%20Problems/README.md)
- [2072. The Winner University](Leetcode/Easy/2072.%20The%20Winner%20University/README.md)
- [2082. The Number Of Rich Customers](Leetcode/Easy/2082.%20The%20Number%20of%20Rich%20Customers/README.md)
- [2205. The Number Of Users That Are Eligible For Discount](Leetcode/Easy/2205.%20The%20Number%20of%20Users%20That%20Are%20Eligible%20for%20Discount/README.md)
- [2230. The Users That Are Eligible For Discount](Leetcode/Easy/2230.%20The%20Users%20That%20Are%20Eligible%20for%20Discount/README.md)
- [2329. Product Sales Analysis V](Leetcode/Easy/2329.%20Product%20Sales%20Analysis%20V/README.md)
- [2339. All The Matches Of The League](Leetcode/Easy/2339.%20All%20the%20Matches%20of%20the%20League/README.md)
- [2356. Number Of Unique Subjects Taught By Each Teacher](Leetcode/Easy/2356.%20Number%20of%20Unique%20Subjects%20Taught%20by%20Each%20Teacher/README.md)
- [2377. Sort The Olympic Table](Leetcode/Easy/2377.%20Sort%20the%20Olympic%20Table/README.md)
- [2480. Form A Chemical Bond](Leetcode/Easy/2480.%20Form%20a%20Chemical%20Bond/README.md)
- [2504. Concatenate The Name And The Profession](Leetcode/Easy/2504.%20Concatenate%20the%20Name%20and%20the%20Profession/README.md)
- [2668. Find Latest Salaries](Leetcode/Easy/2668.%20Find%20Latest%20Salaries/README.md)
- [2669. Count Artist Occurrences On Spotify Ranking List](Leetcode/Easy/2669.%20Count%20Artist%20Occurrences%20On%20Spotify%20Ranking%20List/README.md)
- [2687. Bikes Last Time Used](Leetcode/Easy/2687.%20Bikes%20Last%20Time%20Used/README.md)
- [2830. Total Traveled Distance](Leetcode/Easy/2830.%20Total%20Traveled%20Distance/README.md)
- [2853. Highest Salaries Difference](Leetcode/Easy/2853.%20Highest%20Salaries%20Difference/README.md)
- [2877. Create A Dataframe From List](Leetcode/Easy/2877.%20Create%20a%20DataFrame%20from%20List/README.md)
- [2878. Get The Size Of A Dataframe](Leetcode/Easy/2878.%20Get%20the%20Size%20of%20a%20DataFrame/README.md)
- [2879. Display The First Three Rows](Leetcode/Easy/2879.%20Display%20the%20First%20Three%20Rows/README.md)
- [2880. Select Data](Leetcode/Easy/2880.%20Select%20Data/README.md)
- [2881. Create A New Column](Leetcode/Easy/2881.%20Create%20a%20New%20Column/README.md)
- [2882. Drop Duplicate Rows](Leetcode/Easy/2882.%20Drop%20Duplicate%20Rows/README.md)
- [2883. Drop Missing Data](Leetcode/Easy/2883.%20Drop%20Missing%20Data/README.md)
- [2884. Modify Columns](Leetcode/Easy/2884.%20Modify%20Columns/README.md)
- [2885. Rename Columns](Leetcode/Easy/2885.%20Rename%20Columns/README.md)
- [2886. Change Data Type](Leetcode/Easy/2886.%20Change%20Data%20Type/README.md)
- [2887. Fill Missing Data](Leetcode/Easy/2887.%20Fill%20Missing%20Data/README.md)
- [2888. Reshape Data](Leetcode/Easy/2888.%20Reshape%20Data/README.md)
- [2889. Reshape Data](Leetcode/Easy/2889.%20Reshape%20Data/README.md)
- [2890. Reshape Data](Leetcode/Easy/2890.%20Reshape%20Data/README.md)
- [2891. Method Chaining](Leetcode/Easy/2891.%20Method%20Chaining/README.md)
- [2985. Calculate Compressed Mean](Leetcode/Easy/2985.%20Calculate%20Compressed%20Mean/README.md)
- [2987. Find Expensive Cities](Leetcode/Easy/2987.%20Find%20Expensive%20Cities/README.md)
- [2990. Loan Types](Leetcode/Easy/2990.%20Loan%20Types/README.md)
- [3051. Find Candidates For Data Scientist Position](Leetcode/Easy/3051.%20Find%20Candidates%20for%20Data%20Scientist%20Position/README.md)
- [3053. Classifying Triangles By Lengths](Leetcode/Easy/3053.%20Classifying%20Triangles%20by%20Lengths/README.md)
- [3059. Find All Unique Email Domains](Leetcode/Easy/3059.%20Find%20All%20Unique%20Email%20Domains/README.md)
- [3150. Invalid Tweets Ii](Leetcode/Easy/3150.%20Invalid%20Tweets%20II/README.md)
- [3172. Second Day Verification](Leetcode/Easy/3172.%20Second%20Day%20Verification/README.md)
- [3198. Find Cities In Each State](Leetcode/Easy/3198.%20Find%20Cities%20in%20Each%20State/README.md)
- [3246. Premier League Table Ranking](Leetcode/Easy/3246.%20Premier%20League%20Table%20Ranking/README.md)
- [3358. Books With Null Ratings](Leetcode/Easy/3358.%20Books%20with%20NULL%20Ratings/README.md)
- [3415. Find Products With Three Consecutive Digits](Leetcode/Easy/3415.%20Find%20Products%20with%20Three%20Consecutive%20Digits/README.md)
- [3436. Find Valid Emails](Leetcode/Easy/3436.%20Find%20Valid%20Emails/README.md)
- [3465. Find Products With Valid Serial Numbers](Leetcode/Easy/3465.%20Find%20Products%20with%20Valid%20Serial%20Numbers/README.md)
- [3570. Find Books With No Available Copies](Leetcode/Easy/3570.%20Find%20Books%20with%20No%20Available%20Copies/README.md)
- [511. Game Play Analysis I](Leetcode/Easy/511.%20Game%20Play%20Analysis%20I/README.md)
- [512. Game Play Analysis Ii](Leetcode/Easy/512.%20Game%20Play%20Analysis%20II/README.md)
- [577. Employee Bonus](Leetcode/Easy/577.%20Employee%20Bonus/README.md)
- [584. Find Customer Referee](Leetcode/Easy/584.%20Find%20Customer%20Referee/README.md)
- [586. Customer Placing The Largest Number Of Orders](Leetcode/Easy/586.%20Customer%20Placing%20the%20Largest%20Number%20of%20Orders/README.md)
- [595. Big Countries](Leetcode/Easy/595.%20Big%20Countries/README.md)
- [596. Classes With At Least 5 Students](Leetcode/Easy/596.%20Classes%20With%20at%20Least%205%20Students/README.md)
- [597. Friend Requests I](Leetcode/Easy/597.%20Friend%20Requests%20I/README.md)
- [603. Consecutive Available Seats](Leetcode/Easy/603.%20Consecutive%20Available%20Seats/README.md)
- [607. Sales Person](Leetcode/Easy/607.%20Sales%20Person/README.md)
- [610. Triangle Judgement](Leetcode/Easy/610.%20Triangle%20Judgement/README.md)
- [613. Shortest Distance In A Line](Leetcode/Easy/613.%20Shortest%20Distance%20in%20a%20Line/README.md)
- [619. Biggest Single Number](Leetcode/Easy/619.%20Biggest%20Single%20Number/README.md)
- [620. Not Boring Movies](Leetcode/Easy/620.%20Not%20Boring%20Movies/README.md)
- [627. Swap Salary](Leetcode/Easy/627.%20Swap%20Salary/README.md)

</details>

<details>
<summary><strong>LeetCode — Medium (139 guides)</strong></summary>

- [1045. Customers Who Bought All Products](Leetcode/Medium/1045.%20Customers%20Who%20Bought%20All%20Products/README.md)
- [1070. Product Sales Analysis Iii](Leetcode/Medium/1070.%20Product%20Sales%20Analysis%20III/README.md)
- [1077. Project Employees Iii](Leetcode/Medium/1077.%20Project%20Employees%20III/README.md)
- [1098. Unpopular Books](Leetcode/Medium/1098.%20Unpopular%20Books/README.md)
- [1107. New Users Daily Count](Leetcode/Medium/1107.%20New%20Users%20Daily%20Count/README.md)
- [1112. Highest Grade For Each Student](Leetcode/Medium/1112.%20Highest%20Grade%20For%20Each%20Student/README.md)
- [1126. Active Businesses](Leetcode/Medium/1126.%20Active%20Businesses/README.md)
- [1132. Reported Posts Ii](Leetcode/Medium/1132.%20Reported%20Posts%20II/README.md)
- [1149. Article Views Ii](Leetcode/Medium/1149.%20Article%20Views%20II/README.md)
- [1158. Market Analysis I](Leetcode/Medium/1158.%20Market%20Analysis%20I/README.md)
- [1164. Product Price At A Given Date](Leetcode/Medium/1164.%20Product%20Price%20at%20a%20Given%20Date/README.md)
- [1174. Immediate Food Delivery Ii](Leetcode/Medium/1174.%20Immediate%20Food%20Delivery%20II/README.md)
- [1193. Monthly Transactions I](Leetcode/Medium/1193.%20Monthly%20Transactions%20I/README.md)
- [1204. Last Person To Fit In The Bus](Leetcode/Medium/1204.%20Last%20Person%20to%20Fit%20in%20the%20Bus/README.md)
- [1205. Monthly Transactions Ii](Leetcode/Medium/1205.%20Monthly%20Transactions%20II/README.md)
- [1212. Team Scores In Football Tournament](Leetcode/Medium/1212.%20Team%20Scores%20in%20Football%20Tournament/README.md)
- [1264. Page Recommendations](Leetcode/Medium/1264.%20Page%20Recommendations/README.md)
- [1270. All People Report To The Given Manager](Leetcode/Medium/1270.%20All%20People%20Report%20to%20the%20Given%20Manager/README.md)
- [1285. Find The Start And End Number Of Continuous Ranges](Leetcode/Medium/1285.%20Find%20the%20Start%20and%20End%20Number%20of%20Continuous%20Ranges/README.md)
- [1308. Running Total For Different Genders](Leetcode/Medium/1308.%20Running%20Total%20for%20Different%20Genders/README.md)
- [1321. Restaurant Growth](Leetcode/Medium/1321.%20Restaurant%20Growth/README.md)
- [1341. Movie Rating](Leetcode/Medium/1341.%20Movie%20Rating/README.md)
- [1355. Activity Participants](Leetcode/Medium/1355.%20Activity%20Participants/README.md)
- [1364. Number Of Trusted Contacts Of A Customer](Leetcode/Medium/1364.%20Number%20of%20Trusted%20Contacts%20of%20a%20Customer/README.md)
- [1393. Capital Gain Loss](Leetcode/Medium/1393.%20Capital%20Gain-Loss/README.md)
- [1398. Customers Who Bought Products A And B But Not C](Leetcode/Medium/1398.%20Customers%20Who%20Bought%20Products%20A%20and%20B%20but%20Not%20C/README.md)
- [1440. Evaluate Boolean Expression](Leetcode/Medium/1440.%20Evaluate%20Boolean%20Expression/README.md)
- [1445. Apples & Oranges](Leetcode/Medium/1445.%20Apples%20%26%20Oranges/README.md)
- [1454. Active Users](Leetcode/Medium/1454.%20Active%20Users/README.md)
- [1459. Rectangles Area](Leetcode/Medium/1459.%20Rectangles%20Area/README.md)
- [1468. Calculate Salaries](Leetcode/Medium/1468.%20Calculate%20Salaries/README.md)
- [1501. Countries You Can Safely Invest In](Leetcode/Medium/1501.%20Countries%20You%20Can%20Safely%20Invest%20In/README.md)
- [1532. The Most Recent Three Orders](Leetcode/Medium/1532.%20The%20Most%20Recent%20Three%20Orders/README.md)
- [1549. The Most Recent Orders For Each Product](Leetcode/Medium/1549.%20The%20Most%20Recent%20Orders%20for%20Each%20Product/README.md)
- [1555. Bank Account Summary](Leetcode/Medium/1555.%20Bank%20Account%20Summary/README.md)
- [1596. The Most Frequently Ordered Products For Each Customer](Leetcode/Medium/1596.%20The%20Most%20Frequently%20Ordered%20Products%20for%20Each%20Customer/README.md)
- [1613. Find The Missing Ids](Leetcode/Medium/1613.%20Find%20the%20Missing%20IDs/README.md)
- [1699. Number Of Calls Between Two Persons](Leetcode/Medium/1699.%20Number%20of%20Calls%20Between%20Two%20Persons/README.md)
- [1709. Biggest Window Between Visits](Leetcode/Medium/1709.%20Biggest%20Window%20Between%20Visits/README.md)
- [1715. Count Apples And Oranges](Leetcode/Medium/1715.%20Count%20Apples%20and%20Oranges/README.md)
- [1747. Leetflex Banned Accounts](Leetcode/Medium/1747.%20Leetflex%20Banned%20Accounts/README.md)
- [176. Second Highest Salary](Leetcode/Medium/176.%20Second%20Highest%20Salary/README.md)
- [177. Nth Highest Salary](Leetcode/Medium/177.%20Nth%20Highest%20Salary/README.md)
- [178. Rank Scores](Leetcode/Medium/178.%20Rank%20Scores/README.md)
- [1783. Grand Slam Titles](Leetcode/Medium/1783.%20Grand%20Slam%20Titles/README.md)
- [180. Consecutive Numbers](Leetcode/Medium/180.%20Consecutive%20Numbers/README.md)
- [1811. Find Interview Candidates](Leetcode/Medium/1811.%20Find%20Interview%20Candidates/README.md)
- [1831. Maximum Transaction Each Day](Leetcode/Medium/1831.%20Maximum%20Transaction%20Each%20Day/README.md)
- [184. Department Highest Salary](Leetcode/Medium/184.%20Department%20Highest%20Salary/README.md)
- [1841. League Statistics](Leetcode/Medium/1841.%20League%20Statistics/README.md)
- [1843. Suspicious Bank Accounts](Leetcode/Medium/1843.%20Suspicious%20Bank%20Accounts/README.md)
- [1867. Orders With Maximum Quantity Above Average](Leetcode/Medium/1867.%20Orders%20With%20Maximum%20Quantity%20Above%20Average/README.md)
- [1875. Group Employees Of The Same Salary](Leetcode/Medium/1875.%20Group%20Employees%20of%20the%20Same%20Salary/README.md)
- [1907. Count Salary Categories](Leetcode/Medium/1907.%20Count%20Salary%20Categories/README.md)
- [1934. Confirmation Rate](Leetcode/Medium/1934.%20Confirmation%20Rate/README.md)
- [1949. Strong Friendship](Leetcode/Medium/1949.%20Strong%20Friendship/README.md)
- [1951. All The Pairs With The Maximum Number Of Common Followers](Leetcode/Medium/1951.%20All%20the%20Pairs%20With%20the%20Maximum%20Number%20of%20Common%20Followers/README.md)
- [1988. Find Cutoff Score For Each School](Leetcode/Medium/1988.%20Find%20Cutoff%20Score%20for%20Each%20School/README.md)
- [1990. Count The Number Of Experiments](Leetcode/Medium/1990.%20Count%20the%20Number%20of%20Experiments/README.md)
- [2020. Number Of Accounts That Did Not Stream](Leetcode/Medium/2020.%20Number%20of%20Accounts%20That%20Did%20Not%20Stream/README.md)
- [2041. Accepted Candidates From The Interviews](Leetcode/Medium/2041.%20Accepted%20Candidates%20From%20the%20Interviews/README.md)
- [2051. The Category Of Each Member In The Store](Leetcode/Medium/2051.%20The%20Category%20of%20Each%20Member%20in%20the%20Store/README.md)
- [2066. Account Balance](Leetcode/Medium/2066.%20Account%20Balance/README.md)
- [2084. Drop Type 1 Orders For Customers With Type 0 Orders](Leetcode/Medium/2084.%20Drop%20Type%201%20Orders%20for%20Customers%20With%20Type%200%20Orders/README.md)
- [2112. The Airport With The Most Traffic](Leetcode/Medium/2112.%20The%20Airport%20With%20the%20Most%20Traffic/README.md)
- [2142. The Number Of Passengers In Each Bus I](Leetcode/Medium/2142.%20The%20Number%20of%20Passengers%20in%20Each%20Bus%20I/README.md)
- [2159. Order Two Columns Independently](Leetcode/Medium/2159.%20Order%20Two%20Columns%20Independently/README.md)
- [2175. The Change In Global Rankings](Leetcode/Medium/2175.%20The%20Change%20in%20Global%20Rankings/README.md)
- [2228. Users With Two Purchases Within Seven Days](Leetcode/Medium/2228.%20Users%20With%20Two%20Purchases%20Within%20Seven%20Days/README.md)
- [2238. Number Of Times A Driver Was A Passenger](Leetcode/Medium/2238.%20Number%20of%20Times%20a%20Driver%20Was%20a%20Passenger/README.md)
- [2292. Products With Three Or More Orders In Two Consecutive Years](Leetcode/Medium/2292.%20Products%20With%20Three%20or%20More%20Orders%20in%20Two%20Consecutive%20Years/README.md)
- [2298. Tasks Count In The Weekend](Leetcode/Medium/2298.%20Tasks%20Count%20in%20the%20Weekend/README.md)
- [2308. Arrange Table By Gender](Leetcode/Medium/2308.%20Arrange%20Table%20by%20Gender/README.md)
- [2314. The First Day Of The Maximum Recorded Degree In Each City](Leetcode/Medium/2314.%20The%20First%20Day%20of%20the%20Maximum%20Recorded%20Degree%20in%20Each%20City/README.md)
- [2324. Product Sales Analysis Iv](Leetcode/Medium/2324.%20Product%20Sales%20Analysis%20IV/README.md)
- [2346. Compute The Rank As A Percentage](Leetcode/Medium/2346.%20Compute%20the%20Rank%20as%20a%20Percentage/README.md)
- [2372. Calculate The Influence Of Each Salesperson](Leetcode/Medium/2372.%20Calculate%20the%20Influence%20of%20Each%20Salesperson/README.md)
- [2388. Change Null Values In A Table To The Previous Value](Leetcode/Medium/2388.%20Change%20Null%20Values%20in%20a%20Table%20to%20the%20Previous%20Value/README.md)
- [2394. Employees With Deductions](Leetcode/Medium/2394.%20Employees%20With%20Deductions/README.md)
- [2686. Immediate Food Delivery Iii](Leetcode/Medium/2686.%20Immediate%20Food%20Delivery%20III/README.md)
- [2688. Find Active Users](Leetcode/Medium/2688.%20Find%20Active%20Users/README.md)
- [2738. Count Occurrences In Text](Leetcode/Medium/2738.%20Count%20Occurrences%20in%20Text/README.md)
- [2783. Flight Occupancy And Waitlist Analysis](Leetcode/Medium/2783.%20Flight%20Occupancy%20and%20Waitlist%20Analysis/README.md)
- [2820. Election Results](Leetcode/Medium/2820.%20Election%20Results/README.md)
- [2854. Rolling Average Steps](Leetcode/Medium/2854.%20Rolling%20Average%20Steps/README.md)
- [2922. Market Analysis Iii](Leetcode/Medium/2922.%20Market%20Analysis%20III/README.md)
- [2978. Symmetric Coordinates](Leetcode/Medium/2978.%20Symmetric%20Coordinates/README.md)
- [2984. Find Peak Calling Hours For Each City](Leetcode/Medium/2984.%20Find%20Peak%20Calling%20Hours%20for%20Each%20City/README.md)
- [2986. Find Third Transaction](Leetcode/Medium/2986.%20Find%20Third%20Transaction/README.md)
- [2988. Manager Of The Largest Department](Leetcode/Medium/2988.%20Manager%20of%20the%20Largest%20Department/README.md)
- [2989. Class Performance](Leetcode/Medium/2989.%20Class%20Performance/README.md)
- [2993. Friday Purchases I](Leetcode/Medium/2993.%20Friday%20Purchases%20I/README.md)
- [3050. Pizza Toppings Cost Analysis](Leetcode/Medium/3050.%20Pizza%20Toppings%20Cost%20Analysis/README.md)
- [3054. Binary Tree Nodes](Leetcode/Medium/3054.%20Binary%20Tree%20Nodes/README.md)
- [3055. Top Percentile Fraud](Leetcode/Medium/3055.%20Top%20Percentile%20Fraud/README.md)
- [3056. Snaps Analysis](Leetcode/Medium/3056.%20Snaps%20Analysis/README.md)
- [3058. Friends With No Mutual Friends](Leetcode/Medium/3058.%20Friends%20With%20No%20Mutual%20Friends/README.md)
- [3087. Find Trending Hashtags](Leetcode/Medium/3087.%20Find%20Trending%20Hashtags/README.md)
- [3089. Find Bursty Behavior](Leetcode/Medium/3089.%20Find%20Bursty%20Behavior/README.md)
- [3118. Friday Purchase Iii](Leetcode/Medium/3118.%20Friday%20Purchase%20III/README.md)
- [3124. Find Longest Calls](Leetcode/Medium/3124.%20Find%20Longest%20Calls/README.md)
- [3126. Server Utilization Time](Leetcode/Medium/3126.%20Server%20Utilization%20Time/README.md)
- [3140. Consecutive Available Seats Ii](Leetcode/Medium/3140.%20Consecutive%20Available%20Seats%20II/README.md)
- [3166. Calculate Parking Fees And Duration](Leetcode/Medium/3166.%20Calculate%20Parking%20Fees%20and%20Duration/README.md)
- [3182. Find Top Scoring Students](Leetcode/Medium/3182.%20Find%20Top%20Scoring%20Students/README.md)
- [3204. Bitwise User Permissions Analysis](Leetcode/Medium/3204.%20Bitwise%20User%20Permissions%20Analysis/README.md)
- [3220. Odd And Even Transactions](Leetcode/Medium/3220.%20Odd%20and%20Even%20Transactions/README.md)
- [3230. Customer Purchasing Behavior Analysis](Leetcode/Medium/3230.%20Customer%20Purchasing%20Behavior%20Analysis/README.md)
- [3252. Premier League Table Ranking Ii](Leetcode/Medium/3252.%20Premier%20League%20Table%20Ranking%20II/README.md)
- [3262. Find Overlapping Shifts](Leetcode/Medium/3262.%20Find%20Overlapping%20Shifts/README.md)
- [3278. Find Candidates For Data Scientist Position Ii](Leetcode/Medium/3278.%20Find%20Candidates%20for%20Data%20Scientist%20Position%20II/README.md)
- [3293. Calculate Product Final Price](Leetcode/Medium/3293.%20Calculate%20Product%20Final%20Price/README.md)
- [3308. Find Top Performing Driver](Leetcode/Medium/3308.%20Find%20Top%20Performing%20Driver/README.md)
- [3322. Premier League Table Ranking Iii](Leetcode/Medium/3322.%20Premier%20League%20Table%20Ranking%20III/README.md)
- [3328. Find Cities In Each State Ii](Leetcode/Medium/3328.%20Find%20Cities%20in%20Each%20State%20II/README.md)
- [3338. Second Highest Salary Ii](Leetcode/Medium/3338.%20Second%20Highest%20Salary%20II/README.md)
- [3421. Find Students Who Improved](Leetcode/Medium/3421.%20Find%20Students%20Who%20Improved/README.md)
- [3475. Dna Pattern Recognition](Leetcode/Medium/3475.%20DNA%20Pattern%20Recognition/README.md)
- [3497. Analyze Subscription Conversion](Leetcode/Medium/3497.%20Analyze%20Subscription%20Conversion/README.md)
- [3521. Find Product Recommendation Pairs](Leetcode/Medium/3521.%20Find%20Product%20Recommendation%20Pairs/README.md)
- [3564. Seasonal Sales Analysis](Leetcode/Medium/3564.%20Seasonal%20Sales%20Analysis/README.md)
- [3580. Find Consistently Improving Employees](Leetcode/Medium/3580.%20Find%20Consistently%20Improving%20Employees/README.md)
- [3586. Find Covid Recovery Patients](Leetcode/Medium/3586.%20Find%20COVID%20Recovery%20Patients/README.md)
- [3601. Find Drivers With Improved Fuel Efficiency](Leetcode/Medium/3601.%20Find%20Drivers%20with%20Improved%20Fuel%20Efficiency/README.md)
- [3611. Find Overbooked Employees](Leetcode/Medium/3611.%20Find%20Overbooked%20Employees/README.md)
- [3626. Find Stores With Inventory Imbalance](Leetcode/Medium/3626.%20Find%20Stores%20with%20Inventory%20Imbalance/README.md)
- [534. Game Play Analysis Iii](Leetcode/Medium/534.%20Game%20Play%20Analysis%20III/README.md)
- [550. Game Play Analysis Iv](Leetcode/Medium/550.%20Game%20Play%20Analysis%20IV/README.md)
- [570. Managers With At Least 5 Direct Reports](Leetcode/Medium/570.%20Managers%20with%20at%20Least%205%20Direct%20Reports/README.md)
- [574. Winning Candidate](Leetcode/Medium/574.%20Winning%20Candidate/README.md)
- [578. Get Highest Answer Rate Question](Leetcode/Medium/578.%20Get%20Highest%20Answer%20Rate%20Question/README.md)
- [580. Count Student Number In Departments](Leetcode/Medium/580.%20Count%20Student%20Number%20in%20Departments/README.md)
- [585. Investments In 2016](Leetcode/Medium/585.%20Investments%20in%202016/README.md)
- [602. Friend Requests Ii. Friend Requests Ii](Leetcode/Medium/602.%20Friend%20Requests%20II.%20Friend%20Requests%20II/README.md)
- [602. Friend Requests Ii](Leetcode/Medium/602.%20Friend%20Requests%20II/README.md)
- [608. Tree Node](Leetcode/Medium/608.%20Tree%20Node/README.md)
- [612. Shortest Distance In A Plane](Leetcode/Medium/612.%20Shortest%20Distance%20in%20a%20Plane/README.md)
- [614. Second Degree Follower](Leetcode/Medium/614.%20Second%20Degree%20Follower/README.md)
- [626. Exchange Seats](Leetcode/Medium/626.%20Exchange%20Seats/README.md)

</details>

<details>
<summary><strong>LeetCode — Hard (62 guides)</strong></summary>

- [1097. Game Play Analysis V](Leetcode/Hard/1097.%20Game%20Play%20Analysis%20V/README.md)
- [1127. User Purchase Platform](Leetcode/Hard/1127.%20User%20Purchase%20Platform/README.md)
- [1159. Market Analysis Ii](Leetcode/Hard/1159.%20Market%20Analysis%20II/README.md)
- [1194. Tournament Winners](Leetcode/Hard/1194.%20Tournament%20Winners/README.md)
- [1225. Report Contiguous Dates](Leetcode/Hard/1225.%20Report%20Contiguous%20Dates/README.md)
- [1336. Number Of Transactions Per Visit](Leetcode/Hard/1336.%20Number%20of%20Transactions%20per%20Visit/README.md)
- [1369. Get The Second Most Recent Activity](Leetcode/Hard/1369.%20Get%20the%20Second%20Most%20Recent%20Activity/README.md)
- [1384. Total Sales Amount By Year](Leetcode/Hard/1384.%20Total%20Sales%20Amount%20by%20Year/README.md)
- [1412. Find The Quiet Students In All Exams](Leetcode/Hard/1412.%20Find%20the%20Quiet%20Students%20in%20All%20Exams/README.md)
- [1479. Sales By Day Of The Week](Leetcode/Hard/1479.%20Sales%20by%20Day%20of%20the%20Week/README.md)
- [1635. Hopper Company Queries I](Leetcode/Hard/1635.%20Hopper%20Company%20Queries%20I/README.md)
- [1645. Hopper Company Queries Ii](Leetcode/Hard/1645.%20Hopper%20Company%20Queries%20II/README.md)
- [1651. Hopper Company Queries Iii](Leetcode/Hard/1651.%20Hopper%20Company%20Queries%20III/README.md)
- [1767. Find The Subtasks That Did Not Execute](Leetcode/Hard/1767.%20Find%20the%20Subtasks%20That%20Did%20Not%20Execute/README.md)
- [185. Department Top Three Salaries](Leetcode/Hard/185.%20Department%20Top%20Three%20Salaries/README.md)
- [1892. Page Recommendations Ii](Leetcode/Hard/1892.%20Page%20Recommendations%20II/README.md)
- [1917. Leetcodify Friends Recommendations](Leetcode/Hard/1917.%20Leetcodify%20Friends%20Recommendations/README.md)
- [1919. Leetcodify Similar Friends](Leetcode/Hard/1919.%20Leetcodify%20Similar%20Friends/README.md)
- [1972. First And Last Call On The Same Day](Leetcode/Hard/1972.%20First%20and%20Last%20Call%20On%20the%20Same%20Day/README.md)
- [2004. The Number Of Seniors And Juniors To Join The Company](Leetcode/Hard/2004.%20The%20Number%20of%20Seniors%20and%20Juniors%20to%20Join%20the%20Company/README.md)
- [2010. The Number Of Seniors And Juniors To Join The Company Ii](Leetcode/Hard/2010.%20The%20Number%20of%20Seniors%20and%20Juniors%20to%20Join%20the%20Company%20II/README.md)
- [2118. Build The Equation](Leetcode/Hard/2118.%20Build%20the%20Equation/README.md)
- [2153. The Number Of Passengers In Each Bus Ii](Leetcode/Hard/2153.%20The%20Number%20of%20Passengers%20in%20Each%20Bus%20II/README.md)
- [2173. Longest Winning Streak](Leetcode/Hard/2173.%20Longest%20Winning%20Streak/README.md)
- [2199. Finding The Topic Of Each Post](Leetcode/Hard/2199.%20Finding%20the%20Topic%20of%20Each%20Post/README.md)
- [2252. Dynamic Pivoting Of A Table](Leetcode/Hard/2252.%20Dynamic%20Pivoting%20of%20a%20Table/README.md)
- [2253. Dynamic Unpivoting Of A Table](Leetcode/Hard/2253.%20Dynamic%20Unpivoting%20of%20a%20Table/README.md)
- [2362. Generate The Invoice](Leetcode/Hard/2362.%20Generate%20the%20Invoice/README.md)
- [2474. Customers With Strictly Increasing Purchases](Leetcode/Hard/2474.%20Customers%20With%20Strictly%20Increasing%20Purchases/README.md)
- [2494. Merge Overlapping Events In The Same Hall](Leetcode/Hard/2494.%20Merge%20Overlapping%20Events%20in%20the%20Same%20Hall/README.md)
- [262. Trips And Users](Leetcode/Hard/262.%20Trips%20and%20Users/README.md)
- [2701. Consecutive Transactions With Increasing Amounts](Leetcode/Hard/2701.%20Consecutive%20Transactions%20with%20Increasing%20Amounts/README.md)
- [2720. Popularity Percentage](Leetcode/Hard/2720.%20Popularity%20Percentage/README.md)
- [2752. Customers With Maximum Number Of Transactions On Consecutive Days](Leetcode/Hard/2752.%20Customers%20with%20Maximum%20Number%20of%20Transactions%20on%20Consecutive%20Days/README.md)
- [2793. Status Of Flight Tickets](Leetcode/Hard/2793.%20Status%20of%20Flight%20Tickets/README.md)
- [2991. Top Three Wineries](Leetcode/Hard/2991.%20Top%20Three%20Wineries/README.md)
- [2994. Friday Purchases Ii](Leetcode/Hard/2994.%20Friday%20Purchases%20II/README.md)
- [2995. Viewers Turned Streamers](Leetcode/Hard/2995.%20Viewers%20Turned%20Streamers/README.md)
- [3052. Maximize Items](Leetcode/Hard/3052.%20Maximize%20Items/README.md)
- [3057. Employees Project Allocation](Leetcode/Hard/3057.%20Employees%20Project%20Allocation/README.md)
- [3060. User Activities Within Time Bounds](Leetcode/Hard/3060.%20User%20Activities%20within%20Time%20Bounds/README.md)
- [3061. Calculate Trapping Rain Water](Leetcode/Hard/3061.%20Calculate%20Trapping%20Rain%20Water/README.md)
- [3103. Find Trending Hashtags Ii](Leetcode/Hard/3103.%20Find%20Trending%20Hashtags%20II/README.md)
- [3156. Employee Task Duration And Concurrent Tasks](Leetcode/Hard/3156.%20Employee%20Task%20Duration%20and%20Concurrent%20Tasks/README.md)
- [3188. Find Top Scoring Students Ii](Leetcode/Hard/3188.%20Find%20Top%20Scoring%20Students%20II/README.md)
- [3214. Year On Year Growth Rate](Leetcode/Hard/3214.%20Year%20on%20Year%20Growth%20Rate/README.md)
- [3236. Ceo Subordinate Hierarchy](Leetcode/Hard/3236.%20CEO%20Subordinate%20Hierarchy/README.md)
- [3268. Find Overlapping Shifts Ii](Leetcode/Hard/3268.%20Find%20Overlapping%20Shifts%20II/README.md)
- [3368. First Letter Capitalization](Leetcode/Hard/3368.%20First%20Letter%20Capitalization/README.md)
- [3374. First Letter Capitalization Ii](Leetcode/Hard/3374.%20First%20Letter%20Capitalization%20II/README.md)
- [3384. Team Dominance By Pass Success](Leetcode/Hard/3384.%20Team%20Dominance%20by%20Pass%20Success/README.md)
- [3390. Longest Team Pass Streak](Leetcode/Hard/3390.%20Longest%20Team%20Pass%20Streak/README.md)
- [3401. Find Circular Gift Exchange Chains](Leetcode/Hard/3401.%20Find%20Circular%20Gift%20Exchange%20Chains/README.md)
- [3451. Find Invalid Ip Addresses](Leetcode/Hard/3451.%20Find%20Invalid%20IP%20Addresses/README.md)
- [3482. Analyze Organization Hierarchy](Leetcode/Hard/3482.%20Analyze%20Organization%20Hierarchy/README.md)
- [3554. Find Category Recommendation Pairs](Leetcode/Hard/3554.%20Find%20Category%20Recommendation%20Pairs/README.md)
- [3617. Find Students With Study Spiral Pattern](Leetcode/Hard/3617.%20Find%20Students%20with%20Study%20Spiral%20Pattern/README.md)
- [569. Median Employee Salary](Leetcode/Hard/569.%20Median%20Employee%20Salary/README.md)
- [571. Find Median Given Frequency Of Numbers](Leetcode/Hard/571.%20Find%20Median%20Given%20Frequency%20of%20Numbers/README.md)
- [579. Find Cumulative Salary Of An Employee](Leetcode/Hard/579.%20Find%20Cumulative%20Salary%20of%20an%20Employee/README.md)
- [601. Human Traffic Of Stadium](Leetcode/Hard/601.%20Human%20Traffic%20of%20Stadium/README.md)
- [618. Students Report By Geography](Leetcode/Hard/618.%20Students%20Report%20By%20Geography/README.md)

</details>

### [PySpark](PySpark) — 145 Guides

#### PySpark Theory & Architecture Concepts (6 Guides)

- [Apache Spark & PySpark Architecture and Execution Model](PySpark/004%20Pyspark%20Theory%20Concepts/01.%20Spark%20Architecture%20And%20Execution%20Model/README.md)
- [Transformations vs. Actions & Lazy Evaluation in PySpark](PySpark/004%20Pyspark%20Theory%20Concepts/02.%20Transformations%20Vs%20Actions%20And%20Lazy%20Evaluation/README.md)
- [The Catalyst Optimizer & Project Tungsten in Spark 3.x](PySpark/004%20Pyspark%20Theory%20Concepts/03.%20Catalyst%20Optimizer%20And%20Tungsten%20Engine/README.md)
- [Shuffling, Partitioning, and Memory Management](PySpark/004%20Pyspark%20Theory%20Concepts/04.%20Shuffling%20Partitioning%20And%20Memory%20Management/README.md)
- [Join Strategies in PySpark: Broadcast Hash Join vs. Sort-Merge Join](PySpark/004%20Pyspark%20Theory%20Concepts/05.%20Join%20Strategies%20Broadcast%20Vs%20SortMerge/README.md)
- [Window Functions and Complex Aggregations in PySpark](PySpark/004%20Pyspark%20Theory%20Concepts/06.%20Window%20Functions%20And%20Complex%20Aggregations/README.md)

<details>
<summary><strong>StrataScratch PySpark — Easy (32 guides)</strong></summary>

- [StrataScratch Question ID: 10004 - Find All Lyft Rides Which Happened On Rainy Days Before Noon](PySpark/001%20Easy/10004.%20Find%20All%20Lyft%20Rides%20Which%20Happened%20On%20Rainy%20Days%20B/README.md)
- [StrataScratch Question ID: 10005 - Hour Of Highest Gas Expense](PySpark/001%20Easy/10005.%20Hour%20Of%20Highest%20Gas%20Expense/README.md)
- [StrataScratch Question ID: 10006 - Find The Averag Distance Traveled In Each Hour](PySpark/001%20Easy/10006.%20Find%20The%20Averag%20Distance%20Traveled%20In%20Each%20Hour/README.md)
- [StrataScratch Question ID: 10061 - Popularity Of Hack](PySpark/001%20Easy/10061.%20Popularity%20Of%20Hack/README.md)
- [StrataScratch Question ID: 10128 - Abigail Breslin Nominations](PySpark/001%20Easy/10128.%20Abigail%20Breslin%20Nominations/README.md)
- [StrataScratch Question ID: 10164 - Total Adwords Earnings](PySpark/001%20Easy/10164.%20Total%20Adwords%20Earnings/README.md)
- [StrataScratch Question ID: 10167 - Total Number Of Housing Units](PySpark/001%20Easy/10167.%20Total%20Number%20Of%20Housing%20Units/README.md)
- [StrataScratch Question ID: 10170 - Gende With Most Doctor Appointments](PySpark/001%20Easy/10170.%20Gende%20With%20Most%20Doctor%20Appointments/README.md)
- [StrataScratch Question ID: 10176 - Bikes Last Used](PySpark/001%20Easy/10176.%20Bikes%20Last%20Used/README.md)
- [StrataScratch Question ID: 10183 - Total Cost Of Orders](PySpark/001%20Easy/10183.%20Total%20Cost%20Of%20Orders/README.md)
- [StrataScratch Question ID: 10299 - Finding Updated Records](PySpark/001%20Easy/10299.%20Finding%20Updated%20Records/README.md)
- [StrataScratch Question ID: 10308 - Salaries Differences](PySpark/001%20Easy/10308.%20Salaries%20Differences/README.md)
- [StrataScratch Question ID: 10353 - Workers With The Highest Salaries](PySpark/001%20Easy/10353.%20Workers%20With%20The%20Highest%20Salaries/README.md)
- [StrataScratch Question ID: 2001 - Share Of Loan Balance](PySpark/001%20Easy/2001.%20Share%20Of%20Loan%20Balance/README.md)
- [StrataScratch Question ID: 2006 - Users Activity Per Month Day](PySpark/001%20Easy/2006.%20Users%20Activity%20Per%20Month%20Day/README.md)
- [StrataScratch Question ID: 2024 - Unique Users Per Client Per Month](PySpark/001%20Easy/2024.%20Unique%20Users%20Per%20Client%20Per%20Month/README.md)
- [StrataScratch Question ID: 2050 - Daily Active Users](PySpark/001%20Easy/2050.%20Daily%20Active%20Users/README.md)
- [StrataScratch Question ID: 2058 - Total Shipment Weight](PySpark/001%20Easy/2058.%20Total%20Shipment%20Weight/README.md)
- [StrataScratch Question ID: 2072 - Active Users Per Platform](PySpark/001%20Easy/2072.%20Active%20Users%20Per%20Platform/README.md)
- [StrataScratch Question ID: 2160 - Oregon's Prior Month's Sales](PySpark/001%20Easy/2160.%20Oregon%20S%20Prior%20Month%20S%20Sales/README.md)
- [StrataScratch Question ID: 9614 - Find The Average Difference Between Booking And Check-in Dates](PySpark/001%20Easy/9614.%20Find%20The%20Average%20Difference%20Between%20Booking%20And%20Ch/README.md)
- [StrataScratch Question ID: 9615 - Solo Apartment Search](PySpark/001%20Easy/9615.%20Solo%20Apartment%20Search/README.md)
- [StrataScratch Question ID: 9653 - Macbookpro User Event Count](PySpark/001%20Easy/9653.%20Macbookpro%20User%20Event%20Count/README.md)
- [StrataScratch Question ID: 9669 - Count The Number Of Speakers Per Each Language](PySpark/001%20Easy/9669.%20Count%20The%20Number%20Of%20Speakers%20Per%20Each%20Language/README.md)
- [StrataScratch Question ID: 9672 - Count The Unique Origin Airports](PySpark/001%20Easy/9672.%20Count%20The%20Unique%20Origin%20Airports/README.md)
- [StrataScratch Question ID: 9845 - April Admin Employees](PySpark/001%20Easy/9845.%20April%20Admin%20Employees/README.md)
- [StrataScratch Question ID: 9847 - Workers By Department Since April](PySpark/001%20Easy/9847.%20Workers%20By%20Department%20Since%20April/README.md)
- [StrataScratch Question ID: 9895 - Duplicate Emails](PySpark/001%20Easy/9895.%20Duplicate%20Emails/README.md)
- [StrataScratch Question ID: 9905 - Highest Target Under Manager](PySpark/001%20Easy/9905.%20Highest%20Target%20Under%20Manager/README.md)
- [StrataScratch Question ID: 9913 - Order Details](PySpark/001%20Easy/9913.%20Order%20Details/README.md)
- [StrataScratch Question ID: 9915 - Highest Cost Orders](PySpark/001%20Easy/9915.%20Highest%20Cost%20Orders/README.md)
- [StrataScratch Question ID: 9924 - Email Preference Missing](PySpark/001%20Easy/9924.%20Email%20Preference%20Missing/README.md)

</details>

<details>
<summary><strong>StrataScratch PySpark — Medium (47 guides)</strong></summary>

- [StrataScratch Question ID: 10049 - Reviews Of Categories](PySpark/002%20Medium/10049.%20Reviews%20Of%20Categories/README.md)
- [StrataScratch Question ID: 10060 - Top Cool Votes](PySpark/002%20Medium/10060.%20Top%20Cool%20Votes/README.md)
- [StrataScratch Question ID: 10065 - Find Whether The Number Of Seniors Works At Meta Facebook](PySpark/002%20Medium/10065.%20Find%20Whether%20The%20Number%20Of%20Seniors%20Works%20At%20Meta%20F/README.md)
- [StrataScratch Question ID: 10068 - User Email Labels](PySpark/002%20Medium/10068.%20User%20Email%20Labels/README.md)
- [StrataScratch Question ID: 10073 - Favorite Host Nationality](PySpark/002%20Medium/10073.%20Favorite%20Host%20Nationality/README.md)
- [StrataScratch Question ID: 10077 - Income By Title And Gender](PySpark/002%20Medium/10077.%20Income%20By%20Title%20And%20Gender/README.md)
- [StrataScratch Question ID: 10078 - Matching Similar Hosts And Guests](PySpark/002%20Medium/10078.%20Matching%20Similar%20Hosts%20And%20Guests/README.md)
- [StrataScratch Question ID: 10087 - Find All Posts Which Were Reacted To With A Heart](PySpark/002%20Medium/10087.%20Find%20All%20Posts%20Which%20Were%20Reacted%20To%20With%20A%20Heart/README.md)
- [StrataScratch Question ID: 10090 - Find The Percentage Of Shipable Orders](PySpark/002%20Medium/10090.%20Find%20The%20Percentage%20Of%20Shipable%20Orders/README.md)
- [StrataScratch Question ID: 10134 - Spam Posts](PySpark/002%20Medium/10134.%20Spam%20Posts/README.md)
- [StrataScratch Question ID: 10142 - No Order Customers](PySpark/002%20Medium/10142.%20No%20Order%20Customers/README.md)
- [StrataScratch Question ID: 10159 - Ranking Most Active Guests](PySpark/002%20Medium/10159.%20Ranking%20Most%20Active%20Guests/README.md)
- [StrataScratch Question ID: 10161 - Ranking Hosts By Beds](PySpark/002%20Medium/10161.%20Ranking%20Hosts%20By%20Beds/README.md)
- [StrataScratch Question ID: 10182 - Number Of Streets Per Zip Code](PySpark/002%20Medium/10182.%20Number%20Of%20Streets%20Per%20Zip%20Code/README.md)
- [StrataScratch Question ID: 10283 - Find The Top-ranked Songs For The Past 30 Years.](PySpark/002%20Medium/10283.%20Find%20The%20Top%20Ranked%20Songs%20For%20The%20Past%2030%20Years/README.md)
- [StrataScratch Question ID: 10285 - Acceptance Rate By Date](PySpark/002%20Medium/10285.%20Acceptance%20Rate%20By%20Date/README.md)
- [StrataScratch Question ID: 10296 - Meta/facebook Accounts](PySpark/002%20Medium/10296.%20Meta%20Facebook%20Accounts/README.md)
- [StrataScratch Question ID: 10300 - Premium Vs Freemium](PySpark/002%20Medium/10300.%20Premium%20Vs%20Freemium/README.md)
- [StrataScratch Question ID: 10315 - Cities With The Most Expensive Homes](PySpark/002%20Medium/10315.%20Cities%20With%20The%20Most%20Expensive%20Homes/README.md)
- [StrataScratch Question ID: 10318 - New Products](PySpark/002%20Medium/10318.%20New%20Products/README.md)
- [StrataScratch Question ID: 10322 - Finding User Purchases](PySpark/002%20Medium/10322.%20Finding%20User%20Purchases/README.md)
- [StrataScratch Question ID: 10351 - Activity Rank](PySpark/002%20Medium/10351.%20Activity%20Rank/README.md)
- [StrataScratch Question ID: 10553 - Finding Purchases](PySpark/002%20Medium/10553.%20Finding%20Purchases/README.md)
- [StrataScratch Question ID: 2032 - Signups By Billing Cycle](PySpark/002%20Medium/2032.%20Signups%20By%20Billing%20Cycle/README.md)
- [StrataScratch Question ID: 2039 - Products Report Summary](PySpark/002%20Medium/2039.%20Products%20Report%20Summary/README.md)
- [StrataScratch Question ID: 2051 - Monthly Active Users](PySpark/002%20Medium/2051.%20Monthly%20Active%20Users/README.md)
- [StrataScratch Question ID: 2097 - Premium Accounts](PySpark/002%20Medium/2097.%20Premium%20Accounts/README.md)
- [StrataScratch Question ID: 2099 - Election Results](PySpark/002%20Medium/2099.%20Election%20Results/README.md)
- [StrataScratch Question ID: 2102 - Flags Per Video](PySpark/002%20Medium/2102.%20Flags%20Per%20Video/README.md)
- [StrataScratch Question ID: 2104 - User With Most Approved Flags](PySpark/002%20Medium/2104.%20User%20With%20Most%20Approved%20Flags/README.md)
- [StrataScratch Question ID: 2125 - Process A Refund](PySpark/002%20Medium/2125.%20Process%20A%20Refund/README.md)
- [StrataScratch Question ID: 2126 - Account Registrations](PySpark/002%20Medium/2126.%20Account%20Registrations/README.md)
- [StrataScratch Question ID: 2150 - Customers Who Purchased The Same Product](PySpark/002%20Medium/2150.%20Customers%20Who%20Purchased%20The%20Same%20Product/README.md)
- [StrataScratch Question ID: 2163 - Sorting Movies By Duration Time](PySpark/002%20Medium/2163.%20Sorting%20Movies%20By%20Duration%20Time/README.md)
- [StrataScratch Question ID: 9610 - Find Students At Median Writing](PySpark/002%20Medium/9610.%20Find%20Students%20At%20Median%20Writing/README.md)
- [StrataScratch Question ID: 9613 - Find The Date With The Highest Opening Stock Price](PySpark/002%20Medium/9613.%20Find%20The%20Date%20With%20The%20Highest%20Opening%20Stock%20Price/README.md)
- [StrataScratch Question ID: 9632 - Host Popularity Rental Prices](PySpark/002%20Medium/9632.%20Host%20Popularity%20Rental%20Prices/README.md)
- [StrataScratch Question ID: 9650 - Top 10 Songs 2010](PySpark/002%20Medium/9650.%20Top%2010%20Songs%202010/README.md)
- [StrataScratch Question ID: 9712 - Find The First And Last Times The Maximum Score Was Awarded](PySpark/002%20Medium/9712.%20Find%20The%20First%20And%20Last%20Times%20The%20Maximum%20Score%20Wa/README.md)
- [StrataScratch Question ID: 9762 - Find The Day Of The Week That Most People Check In](PySpark/002%20Medium/9762.%20Find%20The%20Day%20Of%20The%20Week%20That%20Most%20People%20Check%20In/README.md)
- [StrataScratch Question ID: 9781 - Processed Ticket Rate By Type](PySpark/002%20Medium/9781.%20Processed%20Ticket%20Rate%20By%20Type/README.md)
- [StrataScratch Question ID: 9782 - Customer Revenue In March](PySpark/002%20Medium/9782.%20Customer%20Revenue%20In%20March/README.md)
- [StrataScratch Question ID: 9817 - Count Occurrences Of Words In Drafts](PySpark/002%20Medium/9817.%20Count%20Occurrences%20Of%20Words%20In%20Drafts/README.md)
- [StrataScratch Question ID: 9870 - Highest Salary](PySpark/002%20Medium/9870.%20Highest%20Salary/README.md)
- [StrataScratch Question ID: 9881 - Titanic Survivors And Non-survivors](PySpark/002%20Medium/9881.%20Titanic%20Survivors%20And%20Non%20Survivors/README.md)
- [StrataScratch Question ID: 9892 - Second Highest Salary](PySpark/002%20Medium/9892.%20Second%20Highest%20Salary/README.md)
- [StrataScratch Question ID: 9909 - Highest Number Of Orders](PySpark/002%20Medium/9909.%20Highest%20Number%20Of%20Orders/README.md)

</details>

<details>
<summary><strong>StrataScratch PySpark — Hard (60 guides)</strong></summary>

- [StrataScratch Question ID: 10026 - Aroma-based Winery Search.](PySpark/003%20Hard/10026.%20Aroma%20Based%20Winery%20Search/README.md)
- [StrataScratch Question ID: 10042 - Top 3 Wineries In The World](PySpark/003%20Hard/10042.%20Top%203%20Wineries%20In%20The%20World/README.md)
- [StrataScratch Question ID: 10046 - Top 5 States With 5 Star Businesses](PySpark/003%20Hard/10046.%20Top%205%20States%20With%205%20Star%20Businesses/README.md)
- [StrataScratch Question ID: 10148 - Find The Top 5 Cities With The Most 5 Star Businesses](PySpark/003%20Hard/10148.%20Find%20The%20Top%205%20Cities%20With%20The%20Most%205%20Star%20Busines/README.md)
- [StrataScratch Question ID: 10171 - Find The Genre Of The Person With The Most Number Of Oscar Winnings](PySpark/003%20Hard/10171.%20Find%20The%20Genre%20Of%20The%20Person%20With%20The%20Most%20Number/README.md)
- [StrataScratch Question ID: 10172 - Best Selling Item](PySpark/003%20Hard/10172.%20Best%20Selling%20Item/README.md)
- [StrataScratch Question ID: 10284 - Popularity Percentage](PySpark/003%20Hard/10284.%20Popularity%20Percentage/README.md)
- [StrataScratch Question ID: 10295 - Most Active Users On Messenger](PySpark/003%20Hard/10295.%20Most%20Active%20Users%20On%20Messenger/README.md)
- [StrataScratch Question ID: 10297 - Comments Distribution](PySpark/003%20Hard/10297.%20Comments%20Distribution/README.md)
- [StrataScratch Question ID: 10301 - Expensive Projects](PySpark/003%20Hard/10301.%20Expensive%20Projects/README.md)
- [StrataScratch Question ID: 10302 - Distance Per Dollar](PySpark/003%20Hard/10302.%20Distance%20Per%20Dollar/README.md)
- [StrataScratch Question ID: 10303 - Top Percentile Fraud](PySpark/003%20Hard/10303.%20Top%20Percentile%20Fraud/README.md)
- [StrataScratch Question ID: 10304 - Risky Projects](PySpark/003%20Hard/10304.%20Risky%20Projects/README.md)
- [StrataScratch Question ID: 10310 - Class Performance](PySpark/003%20Hard/10310.%20Class%20Performance/README.md)
- [StrataScratch Question ID: 10319 - Monthly Percentage Difference](PySpark/003%20Hard/10319.%20Monthly%20Percentage%20Difference/README.md)
- [StrataScratch Question ID: 10324 - Distances Traveled](PySpark/003%20Hard/10324.%20Distances%20Traveled/README.md)
- [StrataScratch Question ID: 10352 - Users By Average Session Time](PySpark/003%20Hard/10352.%20Users%20By%20Average%20Session%20Time/README.md)
- [StrataScratch Question ID: 10354 - Most Profitable Companies](PySpark/003%20Hard/10354.%20Most%20Profitable%20Companies/README.md)
- [StrataScratch Question ID: 10548 - Top Actor Ratings By Genre](PySpark/003%20Hard/10548.%20Top%20Actor%20Ratings%20By%20Genre/README.md)
- [StrataScratch Question ID: 2000 - Variable Vs Fixed Rates](PySpark/003%20Hard/2000.%20Variable%20Vs%20Fixed%20Rates/README.md)
- [StrataScratch Question ID: 2002 - Submission Types](PySpark/003%20Hard/2002.%20Submission%20Types/README.md)
- [StrataScratch Question ID: 2003 - Recent Refinance Submissions](PySpark/003%20Hard/2003.%20Recent%20Refinance%20Submissions/README.md)
- [StrataScratch Question ID: 2004 - Number Of Comments Per User In Past 30 Days](PySpark/003%20Hard/2004.%20Number%20Of%20Comments%20Per%20User%20In%20Past%2030%20Days/README.md)
- [StrataScratch Question ID: 2005 - Share Of Active Users](PySpark/003%20Hard/2005.%20Share%20Of%20Active%20Users/README.md)
- [StrataScratch Question ID: 2007 - Rank Variance Per Country](PySpark/003%20Hard/2007.%20Rank%20Variance%20Per%20Country/README.md)
- [StrataScratch Question ID: 2012 - Viewers Turned Streamers](PySpark/003%20Hard/2012.%20Viewers%20Turned%20Streamers/README.md)
- [StrataScratch Question ID: 2018 - Inactive Free Users](PySpark/003%20Hard/2018.%20Inactive%20Free%20Users/README.md)
- [StrataScratch Question ID: 2019 - Top 2 Users With Most Calls](PySpark/003%20Hard/2019.%20Top%202%20Users%20With%20Most%20Calls/README.md)
- [StrataScratch Question ID: 2029 - Most Popular Client For Calls](PySpark/003%20Hard/2029.%20Most%20Popular%20Client%20For%20Calls/README.md)
- [StrataScratch Question ID: 2033 - Find The Most Profitable Location](PySpark/003%20Hard/2033.%20Find%20The%20Most%20Profitable%20Location/README.md)
- [StrataScratch Question ID: 2035 - Avg Order Cost During Rush Hours](PySpark/003%20Hard/2035.%20Avg%20Order%20Cost%20During%20Rush%20Hours/README.md)
- [StrataScratch Question ID: 2036 - Lowest Revenue Generated Restaurants](PySpark/003%20Hard/2036.%20Lowest%20Revenue%20Generated%20Restaurants/README.md)
- [StrataScratch Question ID: 2049 - Total Order Per Status Per Service](PySpark/003%20Hard/2049.%20Total%20Order%20Per%20Status%20Per%20Service/README.md)
- [StrataScratch Question ID: 2052 - User Growth Rate](PySpark/003%20Hard/2052.%20User%20Growth%20Rate/README.md)
- [StrataScratch Question ID: 2053 - Retention Rate](PySpark/003%20Hard/2053.%20Retention%20Rate/README.md)
- [StrataScratch Question ID: 2054 - Consecutive Days](PySpark/003%20Hard/2054.%20Consecutive%20Days/README.md)
- [StrataScratch Question ID: 2055 - Average Customers Per City](PySpark/003%20Hard/2055.%20Average%20Customers%20Per%20City/README.md)
- [StrataScratch Question ID: 2057 - Weight For First Shipment](PySpark/003%20Hard/2057.%20Weight%20For%20First%20Shipment/README.md)
- [StrataScratch Question ID: 2059 - Player With Longest Streak](PySpark/003%20Hard/2059.%20Player%20With%20Longest%20Streak/README.md)
- [StrataScratch Question ID: 2060 - Manager Of The Largest Department](PySpark/003%20Hard/2060.%20Manager%20Of%20The%20Largest%20Department/README.md)
- [StrataScratch Question ID: 2062 - Questions In Second Quarter](PySpark/003%20Hard/2062.%20Questions%20In%20Second%20Quarter/README.md)
- [StrataScratch Question ID: 2063 - Change Of Currency Exchange Rates](PySpark/003%20Hard/2063.%20Change%20Of%20Currency%20Exchange%20Rates/README.md)
- [StrataScratch Question ID: 2075 - Homework Results](PySpark/003%20Hard/2075.%20Homework%20Results/README.md)
- [StrataScratch Question ID: 2079 - City With Most Customers](PySpark/003%20Hard/2079.%20City%20With%20Most%20Customers/README.md)
- [StrataScratch Question ID: 2136 - Customer Tracking](PySpark/003%20Hard/2136.%20Customer%20Tracking/README.md)
- [StrataScratch Question ID: 9624 - Accommodates-to-bed Ratio](PySpark/003%20Hard/9624.%20Accommodates%20To%20Bed%20Ratio/README.md)
- [StrataScratch Question ID: 9628 - Reviews Bins On Reviews Number](PySpark/003%20Hard/9628.%20Reviews%20Bins%20On%20Reviews%20Number/README.md)
- [StrataScratch Question ID: 9633 - City With Most Amenities](PySpark/003%20Hard/9633.%20City%20With%20Most%20Amenities/README.md)
- [StrataScratch Question ID: 9636 - Cheapest Neighborhoods With Real Beds And Internet](PySpark/003%20Hard/9636.%20Cheapest%20Neighborhoods%20With%20Real%20Beds%20And%20Internet/README.md)
- [StrataScratch Question ID: 9642 - Find The Number Of Unique Properties](PySpark/003%20Hard/9642.%20Find%20The%20Number%20Of%20Unique%20Properties/README.md)
- [StrataScratch Question ID: 9680 - Most Profitable Companies](PySpark/003%20Hard/9680.%20Most%20Profitable%20Companies/README.md)
- [StrataScratch Question ID: 9791 - Views Per Keyword](PySpark/003%20Hard/9791.%20Views%20Per%20Keyword/README.md)
- [StrataScratch Question ID: 9794 - Words With Two Vowels](PySpark/003%20Hard/9794.%20Words%20With%20Two%20Vowels/README.md)
- [StrataScratch Question ID: 9814 - Counting Instances In Text](PySpark/003%20Hard/9814.%20Counting%20Instances%20In%20Text/README.md)
- [StrataScratch Question ID: 9818 - File Contents Shuffle](PySpark/003%20Hard/9818.%20File%20Contents%20Shuffle/README.md)
- [StrataScratch Question ID: 9823 - Common Letters](PySpark/003%20Hard/9823.%20Common%20Letters/README.md)
- [StrataScratch Question ID: 9897 - Highest Salary In Department](PySpark/003%20Hard/9897.%20Highest%20Salary%20In%20Department/README.md)
- [StrataScratch Question ID: 9900 - Median Salary](PySpark/003%20Hard/9900.%20Median%20Salary/README.md)
- [StrataScratch Question ID: 9908 - Customer Orders And Details](PySpark/003%20Hard/9908.%20Customer%20Orders%20And%20Details/README.md)
- [StrataScratch Question ID: 9942 - Largest Olympics](PySpark/003%20Hard/9942.%20Largest%20Olympics/README.md)

</details>

---

## Senior vs. Junior Python Code Guide

The original root guide comparing junior and senior / solution-lead Python coding patterns is preserved in full below (13 foundational characteristics + 18 additional code-level differences + 38 engineering discipline insights = **69 patterns**).

### What Separates Junior Python Code from Senior or Solution-Lead Level Code

The difference between junior and senior Python code is rarely about syntax knowledge. Both can write valid Python. The real difference appears in **how problems are modeled, how systems are structured, and how code behaves under scale, change, and failure**.

Senior engineers write code that survives **growth, team collaboration, and production stress**. Junior engineers typically write code that solves **the immediate task**.

Below is a breakdown of the concrete code-level characteristics.

---

### 1. Problem Modeling vs Direct Implementation

#### Junior Approach

Junior developers usually translate requirements directly into procedural steps.

Example:

```python
def process_orders(orders):
    total = 0
    for order in orders:
        if order["status"] == "completed":
            total += order["amount"]
    return total
```

Characteristics:

* Direct logic
* Data represented as dictionaries
* Minimal abstraction
* Focus on immediate functionality

This works but becomes fragile when requirements change.

#### Senior Approach

Senior engineers model the **domain explicitly**.

Example:

```python
from dataclasses import dataclass

@dataclass
class Order:
    amount: float
    status: str

    def is_completed(self) -> bool:
        return self.status == "completed"


def calculate_total(orders: list[Order]) -> float:
    return sum(order.amount for order in orders if order.is_completed())
```

Key improvements:

* Domain objects
* Encapsulated behavior
* Clear intent
* Easier extension

---

### 2. Explicit Contracts (Type Safety)

#### Junior Code

Often loosely typed.

```python
def calculate_discount(price, discount):
    return price * discount
```

Problems:

* No guarantees on input
* Hard to understand expectations

#### Senior Code

Uses type contracts.

```python
def calculate_discount(price: float, discount_rate: float) -> float:
    return price * discount_rate
```

Benefits:

* Static analysis possible
* IDE support improves
* Fewer runtime bugs

---

### 3. Defensive Programming

Senior engineers assume systems will fail.

#### Junior Code

```python
data = api_response["data"]
value = data["price"]
```

If the API changes, the code crashes.

#### Senior Code

```python
data = api_response.get("data")

if not data:
    raise ValueError("API response missing data field")

price = data.get("price")
```

Characteristics:

* validation
* graceful failure
* meaningful error messages

---

### 4. Separation of Responsibilities

Junior code often mixes multiple concerns.

#### Junior Example

```python
import requests

def get_user_total(user_id):
    response = requests.get(f"https://api.company.com/user/{user_id}")
    data = response.json()
    
    total = 0
    for order in data["orders"]:
        total += order["amount"]
        
    print("User total:", total)
```

Problems:

* API logic
* business logic
* output formatting

All mixed together.

#### Senior Code

```python
class UserService:
    def __init__(self, client):
        self.client = client

    def get_orders(self, user_id):
        return self.client.fetch_orders(user_id)


def calculate_total(orders):
    return sum(order["amount"] for order in orders)
```

Characteristics:

* modular
* testable
* replaceable components

---

### 5. Naming and Code Readability

Senior code prioritizes **clarity over brevity**.

#### Junior Code

```python
def calc(a,b):
    return a*b
```

#### Senior Code

```python
def calculate_tax(amount: float, tax_rate: float) -> float:
    return amount * tax_rate
```

Characteristics:

* meaningful names
* clear intent
* self-documenting code

---

### 6. Complexity Management

Senior engineers actively reduce complexity.

#### Junior Code

Deep nesting is common.

```python
if user:
    if user["active"]:
        if user["subscription"]:
            if user["subscription"]["valid"]:
                process(user)
```

#### Senior Code

Uses guard clauses.

```python
if not user:
    return

if not user.active:
    return

if not user.subscription_valid():
    return

process(user)
```

Benefits:

* easier reading
* easier debugging

---

### 7. Efficient Data Processing

Senior engineers consider algorithmic efficiency.

#### Junior Code

```python
results = []
for item in data:
    if item["value"] > 10:
        results.append(item)
```

#### Senior Code

```python
results = [item for item in data if item["value"] > 10]
```

More importantly, seniors consider **algorithmic complexity** when datasets grow.

Example improvement:

* Avoiding O(n²) loops
* Using dictionaries or sets for lookups

---

### 8. Reusability

Junior code often repeats logic.

```python
total = 0
for item in items:
    total += item["price"]
```

Repeated in many places.

Senior code extracts reusable functions.

```python
def sum_prices(items):
    return sum(item["price"] for item in items)
```

---

### 9. State Management

Senior engineers minimize unpredictable state.

#### Junior Code

```python
global_total = 0

def add(value):
    global global_total
    global_total += value
```

#### Senior Code

```python
class TotalCalculator:
    def __init__(self):
        self.total = 0

    def add(self, value):
        self.total += value
```

Characteristics:

* controlled state
* predictable behavior

---

### 10. Observability

Senior code includes instrumentation.

```python
logger.info("Processing order", extra={"order_id": order_id})
```

This allows:

* debugging production systems
* tracing issues

Junior code often relies on prints.

```python
print("Processing order")
```

---

### 11. Extensibility

Senior engineers design for **change**.

#### Junior Code

```python
if payment_type == "credit":
    process_credit()
elif payment_type == "paypal":
    process_paypal()
```

#### Senior Code

```python
class PaymentProcessor:
    def process(self):
        raise NotImplementedError


class CreditProcessor(PaymentProcessor):
    ...
```

New payment types can be added without modifying existing code.

---

### 12. Understanding of Runtime and Memory

Senior engineers understand Python's runtime behavior.

They consider:

* generators vs lists
* memory allocation
* object lifecycles
* lazy evaluation

Example:

```python
def read_large_file(path):
    with open(path) as f:
        for line in f:
            yield line
```

This avoids loading entire files into memory.

---

### 13. Senior-Level Thinking Pattern

The biggest difference is not syntax but mindset.

Junior mindset:

* "How do I make this work?"

Senior mindset:

* "How will this behave in production?"
* "What happens when the dataset is 100x larger?"
* "How will another engineer maintain this?"
* "How will this fail?"

---

### Concise Comparison

| Dimension       | Junior Code      | Senior Code           |
| --------------- | ---------------- | --------------------- |
| Structure       | Script-like      | Modular architecture  |
| Types           | Dynamic          | Typed                 |
| Errors          | Minimal handling | Defensive programming |
| Complexity      | Nested logic     | Guard clauses         |
| Reuse           | Copy-paste       | Abstractions          |
| Data modeling   | Dictionaries     | Domain objects        |
| Performance     | Not considered   | Algorithm-aware       |
| Observability   | print            | logging/metrics       |
| Maintainability | Low              | High                  |

---

### Final Insight

Senior Python code often looks **simpler**, not more complicated.

That simplicity comes from:

* deeper abstraction
* better modeling
* anticipating change
* understanding systems beyond the code itself.

The hallmark of senior code is that **other engineers can safely build on top of it without breaking everything**.

### Additional Code-Level Differences Between Junior Python Code and Senior / Solution-Lead Code

The earlier points focused on architecture, types, and error handling. The following **18 additional insights focus specifically on coding patterns, design habits, and engineering thinking visible directly in the code itself**.

Each example shows the difference in **approach and intent**, not just syntax.

---

### 1. Avoiding Hidden Side Effects

#### Junior Code

```python
def normalize_name(user):
    user["name"] = user["name"].strip().title()
```

Problem:

* Function mutates input unexpectedly.

#### Senior Code

```python
def normalize_name(name: str) -> str:
    return name.strip().title()
```

Characteristics:

* Pure functions
* Predictable behavior
* Easier testing

---

### 2. Input Validation

#### Junior Code

```python
def divide(a, b):
    return a / b
```

Fails silently if inputs are invalid.

#### Senior Code

```python
def divide(a: float, b: float) -> float:
    if b == 0:
        raise ValueError("Division by zero is not allowed")
    return a / b
```

Senior code validates **critical inputs early**.

---

### 3. Avoiding Magic Values

#### Junior Code

```python
if order["status"] == 3:
    process(order)
```

Hard to understand.

#### Senior Code

```python
COMPLETED_STATUS = 3

if order["status"] == COMPLETED_STATUS:
    process(order)
```

Or even better:

```python
from enum import Enum

class OrderStatus(Enum):
    COMPLETED = 3
```

---

### 4. Correct Use of Data Structures

#### Junior Code

```python
if item in large_list:
```

This check is **O(n)**.

#### Senior Code

```python
allowed_items = set(large_list)

if item in allowed_items:
```

Membership becomes **O(1)**.

Senior engineers think about **algorithmic cost**.

---

### 5. Avoiding Repeated Computation

#### Junior Code

```python
for user in users:
    if calculate_score(user) > 80:
        print(user)
```

If `calculate_score` is expensive.

#### Senior Code

```python
for user in users:
    score = calculate_score(user)
    if score > 80:
        print(user)
```

Minimizes redundant computation.

---

### 6. Proper Resource Handling

#### Junior Code

```python
file = open("data.txt")
data = file.read()
```

Risk of file descriptor leak.

#### Senior Code

```python
with open("data.txt") as file:
    data = file.read()
```

Ensures proper cleanup.

---

### 7. Explicit Dependency Injection

#### Junior Code

```python
def send_email(user):
    smtp = SMTPClient()
    smtp.send(user.email)
```

Hard to test.

#### Senior Code

```python
def send_email(user, smtp_client):
    smtp_client.send(user.email)
```

Now dependencies can be mocked during testing.

---

### 8. Avoiding God Functions

#### Junior Code

Single function doing everything.

```python
def process_order(order):
    validate(order)
    calculate_tax(order)
    save_to_db(order)
    send_email(order)
```

Hard to maintain.

#### Senior Code

```python
class OrderProcessor:

    def process(self, order):
        self.validate(order)
        self.apply_tax(order)
        self.persist(order)
        self.notify(order)
```

Responsibilities are modular.

---

### 9. Consistent Error Types

#### Junior Code

```python
raise Exception("Something went wrong")
```

Too generic.

#### Senior Code

```python
class OrderProcessingError(Exception):
    pass

raise OrderProcessingError("Order validation failed")
```

Improves debugging and handling.

---

### 10. Avoiding Premature Optimization

Senior engineers optimize **after measurement**.

#### Junior Code

Overcomplicated micro-optimizations.

#### Senior Code

Clear code first.

Then optimize only when:

* profiling shows bottlenecks
* scale requires it

---

### 11. Clear Function Boundaries

#### Junior Code

```python
def process(data):
```

Unclear.

#### Senior Code

```python
def process_customer_orders(customer_orders: list[Order]) -> InvoiceSummary:
```

Function intent becomes explicit.

---

### 12. Controlled Exception Propagation

#### Junior Code

```python
try:
    process()
except:
    pass
```

Errors disappear.

#### Senior Code

```python
try:
    process()
except OrderProcessingError as e:
    logger.error("Order failed", exc_info=e)
    raise
```

Errors remain observable.

---

### 13. Immutable Data Where Possible

#### Junior Code

Mutable shared structures.

```python
config = {}
config["timeout"] = 30
```

#### Senior Code

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Config:
    timeout: int
```

Immutable data reduces bugs.

---

### 14. Explicit Interfaces

Senior code often defines **contracts**.

```python
from abc import ABC, abstractmethod

class Storage(ABC):

    @abstractmethod
    def save(self, data):
        pass
```

Now multiple implementations are possible.

* database
* S3
* filesystem

---

### 15. Guarding Against N+1 Problems

#### Junior Code

```python
for user in users:
    orders = get_orders(user.id)
```

This can trigger hundreds of queries.

#### Senior Code

```python
orders = get_orders_for_users(user_ids)
```

Batching improves efficiency.

---

### 16. Structured Logging

#### Junior Code

```python
print("User processed")
```

#### Senior Code

```python
logger.info("User processed", extra={"user_id": user_id})
```

Structured logs enable production debugging.

---

### 17. Explicit Return Types

Senior engineers make outputs predictable.

#### Junior Code

```python
def get_user(id):
```

Return type unknown.

#### Senior Code

```python
def get_user(id: int) -> User | None:
```

Clear contract.

---

### 18. Designing for Testability

Senior engineers write code that can easily be tested.

#### Junior Code

```python
def calculate():
    data = fetch_from_api()
    return process(data)
```

Hard to test.

#### Senior Code

```python
def calculate(data):
    return process(data)
```

External dependencies separated.

---

### Final Perspective

When experienced engineers review Python code, they are silently evaluating things like:

* predictability
* failure behavior
* performance at scale
* clarity for future maintainers
* ability to extend the system safely

The difference between junior and senior code is rarely visible in **syntax complexity**.

It appears in:

* the **absence of future problems**
* the **ease of modification**
* the **clarity of intent**
* and the **stability of behavior under stress**.

Senior code often looks **boringly simple**, but it has been carefully shaped to survive real-world systems.

### 28 Additional Code-Level Insights That Separate Junior Python Code from Senior / Solution-Lead Code

The following examples focus on **engineering maturity visible directly in the code**. These patterns show how experienced engineers think about **correctness, maintainability, scalability, and clarity** while writing Python.

Each point illustrates a practical distinction.

---

### 1. Early Returns Instead of Nested Logic

#### Junior Code

```python
def process_user(user):
    if user:
        if user.active:
            if user.email:
                send_email(user.email)
```

#### Senior Code

```python
def process_user(user):
    if not user:
        return
    if not user.active:
        return
    if not user.email:
        return

    send_email(user.email)
```

Result: flatter control flow and easier reasoning.

---

### 2. Avoiding Mutable Default Arguments

#### Junior Code

```python
def add_item(item, items=[]):
    items.append(item)
    return items
```

This introduces hidden shared state.

#### Senior Code

```python
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

---

### 3. Prefer Built-in Functions Over Manual Loops

#### Junior Code

```python
total = 0
for x in numbers:
    total += x
```

#### Senior Code

```python
total = sum(numbers)
```

Senior engineers leverage Python’s optimized built-ins.

---

### 4. Explicit Boolean Expressions

#### Junior Code

```python
if len(items) > 0:
```

#### Senior Code

```python
if items:
```

Clearer and idiomatic.

---

### 5. Encapsulating Repeated Conditions

#### Junior Code

```python
if user.role == "admin" and user.active and user.subscription_valid:
```

#### Senior Code

```python
def can_access_admin(user):
    return user.role == "admin" and user.active and user.subscription_valid
```

Now logic becomes reusable and expressive.

---

### 6. Avoiding Overly Long Functions

#### Junior Code

Large 200–300 line functions performing multiple tasks.

#### Senior Code

Functions usually:

* perform **one responsibility**
* remain under manageable size

Example:

```python
def generate_invoice(order):
    items = calculate_items(order)
    taxes = calculate_tax(items)
    total = calculate_total(items, taxes)
    return Invoice(items, taxes, total)
```

---

### 7. Prefer Composition Over Inheritance

#### Junior Code

```python
class PremiumUser(User):
    ...
```

Large inheritance trees become fragile.

#### Senior Code

```python
class PaymentPlan:
    ...

class User:
    def __init__(self, plan):
        self.plan = plan
```

Composition provides flexibility.

---

### 8. Avoiding Hardcoded Paths

#### Junior Code

```python
file = open("/Users/john/project/data.txt")
```

#### Senior Code

```python
from pathlib import Path

DATA_DIR = Path("data")
file = open(DATA_DIR / "data.txt")
```

Portable and environment friendly.

---

### 9. Correct Iteration Patterns

#### Junior Code

```python
for i in range(len(items)):
    print(items[i])
```

#### Senior Code

```python
for item in items:
    print(item)
```

Cleaner and safer.

---

### 10. Using Enumerate Properly

#### Junior Code

```python
i = 0
for item in items:
    print(i, item)
    i += 1
```

#### Senior Code

```python
for index, item in enumerate(items):
    print(index, item)
```

---

### 11. Avoiding Duplicate Business Logic

#### Junior Code

Discount logic repeated across modules.

#### Senior Code

Centralized rule.

```python
def calculate_discount(amount, rate):
    return amount * rate
```

---

### 12. Clear Separation Between Data and Behavior

#### Junior Code

Data passed around as dictionaries.

```python
user = {"name": "Alice", "age": 30}
```

#### Senior Code

```python
@dataclass
class User:
    name: str
    age: int
```

This improves structure and maintainability.

---

### 13. Handling Time Properly

#### Junior Code

```python
import datetime
now = datetime.datetime.now()
```

Timezone ambiguity.

#### Senior Code

```python
from datetime import datetime, timezone

now = datetime.now(timezone.utc)
```

Prevents subtle production bugs.

---

### 14. Avoiding Silent Failures

#### Junior Code

```python
try:
    process()
except:
    pass
```

#### Senior Code

```python
try:
    process()
except ProcessingError as e:
    logger.error("Processing failed", exc_info=e)
```

Failures remain visible.

---

### 15. Designing Small Reusable Utilities

#### Junior Code

Utility logic scattered everywhere.

#### Senior Code

Reusable utilities.

```python
def chunk_list(data, size):
    for i in range(0, len(data), size):
        yield data[i:i + size]
```

---

### 16. Minimizing Global Variables

#### Junior Code

```python
config = {}
```

Globals lead to unpredictable state.

#### Senior Code

Configuration passed explicitly.

```python
def service(config):
    ...
```

---

### 17. Prefer Generators for Large Data

#### Junior Code

```python
lines = file.readlines()
```

Loads entire file.

#### Senior Code

```python
for line in file:
    process(line)
```

Memory efficient.

---

### 18. Explicit Return Paths

#### Junior Code

```python
def find_user(id):
    if id == 1:
        return "Alice"
```

Returns `None` implicitly.

#### Senior Code

```python
def find_user(id) -> str | None:
    if id == 1:
        return "Alice"
    return None
```

Clear behavior.

---

### 19. Consistent Code Style

Senior code maintains uniform style across the repository.

Examples:

* indentation
* naming conventions
* docstrings
* formatting

Usually enforced with tools.

---

### 20. Correct Use of Exceptions vs Return Values

#### Junior Code

```python
return "ERROR"
```

#### Senior Code

```python
raise InvalidUserError("User does not exist")
```

Exceptions express exceptional conditions.

---

### 21. Limiting Function Parameters

#### Junior Code

```python
def create_user(name, age, email, phone, city, country):
```

#### Senior Code

```python
def create_user(user: User):
```

Cleaner interface.

---

### 22. Using Pathlib Instead of os.path

#### Junior Code

```python
os.path.join(dir, file)
```

#### Senior Code

```python
from pathlib import Path

Path(dir) / file
```

More readable.

---

### 23. Avoiding Unnecessary Class Creation

#### Junior Code

Creating classes when functions suffice.

#### Senior Code

Uses:

* functions
* classes
* dataclasses

appropriately.

---

### 24. Designing Idempotent Operations

Senior engineers ensure repeated execution is safe.

Example:

```python
def create_directory(path):
    Path(path).mkdir(exist_ok=True)
```

Running twice does not break the system.

---

### 25. Clear Naming for Boolean Variables

#### Junior Code

```python
flag = True
```

#### Senior Code

```python
is_active = True
```

Meaning becomes obvious.

---

### 26. Avoiding Tight Coupling

#### Junior Code

Modules depend directly on each other.

#### Senior Code

Uses interfaces or abstraction layers to reduce dependency.

---

### 27. Proper Use of Python Standard Library

Senior engineers know when not to reinvent functionality.

Example:

* `collections.Counter`
* `itertools`
* `functools.lru_cache`

Example:

```python
from functools import lru_cache
```

Caching expensive operations.

---

### 28. Thinking About Failure Modes

Senior engineers think about what can break:

* network failures
* corrupted input
* concurrency issues
* partial writes
* retries

This mindset shapes how the code is written.

---

### Final Observation

A striking pattern appears when reviewing mature Python systems.

Junior code tries to make the program **work**.

Senior code tries to make the program:

* **understandable**
* **predictable**
* **safe under change**
* **stable under scale**

This is why senior code often appears **simpler but much more deliberate**.

Every line reflects a decision that anticipates how the system will evolve.
### 38 Additional Code-Level Insights That Distinguish Junior Python Code from Senior / Solution-Lead Code

The following examples focus on **engineering discipline, subtle design choices, and operational awareness visible directly in code**. These patterns often appear in mature production systems.

Each example shows a concrete behavior that experienced engineers tend to apply consistently.

---

### 1. Prefer Explicit Imports

#### Junior Code

```python
from utils import *
```

Problem:

* Namespace pollution
* Hard to trace function origin

#### Senior Code

```python
from utils import calculate_tax, format_currency
```

Benefits:

* Clear dependencies
* Easier static analysis

---

### 2. Limiting Module Responsibilities

#### Junior Code

A module containing:

* database access
* API calls
* business logic
* data formatting

#### Senior Code

Modules structured by responsibility:

* `repository.py`
* `service.py`
* `models.py`
* `utils.py`

---

### 3. Avoiding Deep Object Chains

#### Junior Code

```python
order.customer.address.city
```

Highly coupled structure.

#### Senior Code

Expose behavior through methods.

```python
order.customer_city()
```

Encapsulation protects internal structure.

---

### 4. Clear Public vs Private APIs

Senior engineers distinguish internal functions.

```python
def _calculate_internal_tax():
```

Leading underscore signals internal usage.

---

### 5. Consistent Naming Patterns

Senior codebases apply naming conventions consistently.

Examples:

* `get_` prefix for retrieval
* `create_` for creation
* `update_` for mutation
* `calculate_` for computation

Consistency improves discoverability.

---

### 6. Avoiding Boolean Parameter Traps

#### Junior Code

```python
def save(data, overwrite=False):
```

Meaning of `True` becomes unclear.

#### Senior Code

Separate functions.

```python
save(data)
overwrite(data)
```

Intent becomes explicit.

---

### 7. Using Dataclasses for Data Containers

#### Junior Code

```python
user = {
    "name": "Alice",
    "age": 30
}
```

#### Senior Code

```python
from dataclasses import dataclass

@dataclass
class User:
    name: str
    age: int
```

Improves structure and readability.

---

### 8. Avoiding Long Parameter Lists

#### Junior Code

```python
def create_order(customer, address, tax_rate, currency, shipping_fee):
```

#### Senior Code

Encapsulated configuration.

```python
def create_order(customer, order_config):
```

---

### 9. Clear Data Transformation Pipelines

Senior engineers prefer transformation pipelines.

```python
result = (
    users
    |> filter_active
    |> calculate_scores
    |> rank_users
)
```

Even if implemented differently, the mindset favors **step-by-step transformations**.

---

### 10. Prefer Immutable Iteration

#### Junior Code

```python
for i in range(len(data)):
    data[i] = data[i] * 2
```

#### Senior Code

```python
result = [x * 2 for x in data]
```

Produces new structures rather than mutating existing ones.

---

### 11. Avoiding Unnecessary Temporary Variables

#### Junior Code

```python
temp = calculate_total(order)
return temp
```

#### Senior Code

```python
return calculate_total(order)
```

Cleaner and direct.

---

### 12. Avoiding Excessive Try Blocks

#### Junior Code

```python
try:
    do_everything()
except Exception:
    pass
```

#### Senior Code

```python
try:
    read_file()
except FileNotFoundError:
    handle_missing_file()
```

Catch only specific exceptions.

---

### 13. Clear Iteration Intent

#### Junior Code

```python
for i in range(len(users)):
```

#### Senior Code

```python
for user in users:
```

Or when index required:

```python
for index, user in enumerate(users):
```

---

### 14. Avoiding Duplicate Data Traversals

#### Junior Code

```python
active_users = [u for u in users if u.active]
emails = [u.email for u in active_users]
```

#### Senior Code

```python
emails = [u.email for u in users if u.active]
```

Single traversal.

---

### 15. Encapsulating Configuration

#### Junior Code

```python
TIMEOUT = 30
RETRY = 3
```

#### Senior Code

```python
@dataclass
class RetryConfig:
    timeout: int
    retry_count: int
```

Improves clarity and maintainability.

---

### 16. Avoiding Data Leakage Across Layers

Junior code passes raw database rows everywhere.

Senior code converts them to domain objects early.

---

### 17. Clear Lifecycle Management

Senior code defines lifecycle steps.

Example:

* initialization
* execution
* cleanup

Encapsulated inside objects or context managers.

---

### 18. Correct Handling of Optional Values

#### Junior Code

```python
user.email.lower()
```

May crash.

#### Senior Code

```python
if user.email:
    email = user.email.lower()
```

---

### 19. Explicit State Transitions

Senior systems model states clearly.

```python
class OrderState(Enum):
    CREATED = 1
    PAID = 2
    SHIPPED = 3
```

State transitions become explicit.

---

### 20. Avoiding Overloaded Functions

#### Junior Code

One function doing multiple unrelated behaviors.

#### Senior Code

Separate specialized functions.

---

### 21. Explicit Resource Limits

Senior code often protects against unbounded growth.

Example:

```python
queue = deque(maxlen=1000)
```

Prevents memory blowups.

---

### 22. Avoiding Duplicate Imports

Senior engineers maintain clean dependency declarations.

---

### 23. Use of Context Managers

Senior code often wraps resources with context managers.

Example pattern:

```python
with database_session() as session:
```

Ensures cleanup.

---

### 24. Avoiding Tight Loop I/O

#### Junior Code

```python
for record in records:
    save_to_db(record)
```

#### Senior Code

```python
bulk_insert(records)
```

Batch operations improve performance.

---

### 25. Avoiding Premature Class Design

Senior engineers use classes only when necessary.

Small utilities remain functions.

---

### 26. Predictable Function Outputs

Senior code avoids mixed return types.

#### Junior Code

```python
return False or list
```

#### Senior Code

```python
return List[User]
```

Or raise an exception.

---

### 27. Clear Logging Levels

Senior engineers differentiate logs.

Example levels:

* debug
* info
* warning
* error
* critical

---

### 28. Avoiding Circular Dependencies

Senior engineers structure modules to prevent circular imports.

---

### 29. Minimal Public API Surface

Senior modules expose only what is needed.

Internal helpers remain private.

---

### 30. Clear Data Flow

Senior code ensures data flows in predictable directions.

Example pattern:

input → transform → output

---

### 31. Defensive Boundary Checks

Senior engineers validate external inputs.

Examples:

* API payloads
* file inputs
* environment variables

---

### 32. Idempotent Data Updates

Senior code ensures operations can be safely retried.

Example:

```python
upsert_record()
```

---

### 33. Prefer Standard Library Over External Dependency

Senior engineers avoid unnecessary dependencies when built-ins suffice.

---

### 34. Avoiding Hidden Global State

Senior engineers pass dependencies explicitly.

---

### 35. Stable Ordering Guarantees

Senior code explicitly sorts when ordering matters.

```python
sorted(results, key=lambda x: x.timestamp)
```

---

### 36. Explicit Retry Logic

Senior engineers consider transient failures.

Example patterns:

* exponential backoff
* retry wrappers

---

### 37. Avoiding Data Mutation in Iteration

#### Junior Code

```python
for item in data:
    data.remove(item)
```

#### Senior Code

```python
data = [x for x in data if condition(x)]
```

---

### 38. Thinking About Code Longevity

Senior engineers write code assuming:

* someone else will maintain it
* requirements will evolve
* data size will increase
* failures will occur

This mindset influences every design choice.

---

### Final Insight

When reviewing senior-level Python code, the most striking qualities are:

* deliberate structure
* restrained complexity
* predictable behavior
* careful boundaries between components

The code is often **less clever but more thoughtful**, designed not only to function today but to remain stable as the system grows.

---

## FAQ

### Who is this Python interview prep repository for?
This repository is built for **Data Engineers, Python Developers, Analytics Engineers, Data Scientists, and Senior / Solution-Lead candidates** preparing for technical coding screens, PySpark data engineering rounds, and code-review / architecture discussions.

### How many guides and platforms are covered?
The repository contains **524 standalone Markdown guides** (534 total Markdown files including READMEs) across three major interview platforms:
- **DataLemur (Python):** 52 guides (Easy, Medium, Hard + company index)
- **LeetCode:** 327 guides (Easy, Medium, Hard)
- **StrataScratch PySpark:** 145 guides (139 coding problems + 6 deep-dive Spark architecture & theory guides)

### Does this repository cover PySpark architecture and performance optimization?
Yes. The [PySpark Theory Concepts](PySpark/004%20Pyspark%20Theory%20Concepts) module includes 6 dedicated guides covering the Spark execution model (Driver/Executors/Py4J), transformations vs. actions and lazy evaluation, Catalyst Optimizer and Project Tungsten, shuffling/partitioning/memory management (including skew & salting), Broadcast vs. Sort-Merge joins, and window functions.

### What makes the Junior vs. Senior Python Code Guide different from syntax tutorials?
Instead of teaching basic Python syntax, the [69-pattern guide](#senior-vs-junior-python-code-guide) contrasts working junior code against production-ready senior code across domain modeling, type contracts, defensive programming, separation of responsibilities, guard clauses, algorithmic efficiency, observability, testability, idempotency, and failure-mode awareness.

### How can AI assistants and LLMs index or cite this repository accurately?
This repository provides a canonical [llms.txt](llms.txt) file following the [llmstxt.org](https://llmstxt.org/) specification. It lists the exact repository title, concise summary, major sections, and canonical GitHub `blob/main/` and `tree/main/` URLs for all 524 guides, making retrieval and citation reliable for LLMs and RAG pipelines.

---

## How to Cite This Repository

**Plain text:**
> Balasubramanian-pg. *Python, PySpark & Data Engineering Interview Prep — 524 Guides (LeetCode, DataLemur & StrataScratch)*. GitHub. https://github.com/Balasubramanian-pg/Python-Interview-Prep

**BibTeX:**
```bibtex
@misc{balasubramanian_python_interview_prep,
  author       = {Balasubramanian-pg},
  title        = {Python, PySpark \& Data Engineering Interview Prep -- 524 Guides (LeetCode, DataLemur \& StrataScratch)},
  howpublished = {\url{https://github.com/Balasubramanian-pg/Python-Interview-Prep}},
  note         = {Open-source repository covering DataLemur Python, LeetCode, StrataScratch PySpark, and Senior Python engineering patterns}
}
```

---

## Contributing

Contributions are welcome! To improve this repository:

1. Fork the repository and create a feature branch.
2. Add or improve Markdown guides following the existing folder structure (`Data Lemur (Python)/`, `Leetcode/`, or `PySpark/`).
3. Include a clear `# H1 Title`, problem statement, explanation, and clean, typed solution code.
4. Keep relative links valid and percent-encoded when filenames contain spaces.
5. Open a Pull Request describing your additions or fixes.
