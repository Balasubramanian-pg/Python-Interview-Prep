# StrataScratch PySpark Interview Questions Master Repository

Welcome to the definitive collection of **PySpark Interview Questions from StrataScratch**, formatted as structured, modular Markdown guides for Data Engineers, Data Scientists, and Big Data Analysts.

Every question contains the full problem statement, input schemas, sample data previews, step-by-step interview strategy, idiomatic **PySpark DataFrame API solution**, alternative **PySpark SQL solution**, and performance optimization notes.

---

## 📊 Repository Statistics

| Metric | Count | Description |
| :--- | :--- | :--- |
| **Total Coding Challenges** | **139** | Real-world interview questions scraped from StrataScratch |
| 🟢 **Easy Problems** | **32** | Foundational DataFrames, filtering, basic group-bys |
| 🟡 **Medium Problems** | **47** | Window functions, multi-table joins, date math, text parsing |
| 🔴 **Hard Problems** | **60** | Complex window framing, retention rates, consecutive sequences, self-joins |
| 📘 **Theory & Architecture Guides** | **6** | In-depth guides covering Catalyst, Tungsten, Shuffling, Joins, Memory |

---

## 📁 Repository Structure

```text
P:\Pyspark\
├── README.md                                  # Master index and PySpark cheat-sheet
├── 01_Easy\                                   # 32 Easy-level interview questions
├── 02_Medium\                                 # 47 Medium-level interview questions
├── 03_Hard\                                   # 60 Hard-level interview questions
└── 04_PySpark_Theory_Concepts\                # Core architecture & theory interview guides
    ├── 01_Spark_Architecture_and_Execution_Model.md
    ├── 02_Transformations_vs_Actions_and_Lazy_Evaluation.md
    ├── 03_Catalyst_Optimizer_and_Tungsten_Engine.md
    ├── 04_Shuffling_Partitioning_and_Memory_Management.md
    ├── 05_Join_Strategies_Broadcast_vs_SortMerge.md
    └── 06_Window_Functions_and_Complex_Aggregations.md
```

---

## 📘 PySpark Core Theory & Architecture Guides

Essential reading for senior data engineering technical rounds:

1. [**01. Spark Architecture & Execution Model**](004%20Pyspark%20Theory%20Concepts/01.%20Spark%20Architecture%20And%20Execution%20Model/README.md) - Driver, Executors, Cluster Managers, Py4J Bridge, Jobs, Stages, and Tasks.
2. [**02. Transformations vs. Actions & Lazy Evaluation**](004%20Pyspark%20Theory%20Concepts/02.%20Transformations%20Vs%20Actions%20And%20Lazy%20Evaluation/README.md) - Narrow vs. Wide dependencies, DAG compilation, Lineage graph, fault recovery.
3. [**03. Catalyst Optimizer & Project Tungsten**](004%20Pyspark%20Theory%20Concepts/03.%20Catalyst%20Optimizer%20And%20Tungsten%20Engine/README.md) - 4-stage optimization, predicate pushdown, projection pruning, off-heap memory, WSCG.
4. [**04. Shuffling, Partitioning & Memory Management**](004%20Pyspark%20Theory%20Concepts/04.%20Shuffling%20Partitioning%20And%20Memory%20Management/README.md) - Shuffle mechanics, `repartition` vs. `coalesce`, data skew, key salting, Spark unified memory pool.
5. [**05. Join Strategies: Broadcast vs. Sort-Merge**](004%20Pyspark%20Theory%20Concepts/05.%20Join%20Strategies%20Broadcast%20Vs%20SortMerge/README.md) - Broadcast Hash Join (BHJ), Sort-Merge Join (SMJ), Shuffle Hash Join (SHJ), Cartesian joins.
6. [**06. Window Functions & Complex Aggregations**](004%20Pyspark%20Theory%20Concepts/06.%20Window%20Functions%20And%20Complex%20Aggregations/README.md) - Window framing (`rowsBetween` vs. `rangeBetween`), `dense_rank` vs. `rank`, `lead` / `lag`, rolling averages.

---

## 🏢 Questions by Company Tag

<details>
<summary><b>Click to expand questions by Company (15 Companies)</b></summary>


### Tech Industry (73 Questions)
- [`[2000]` **Variable Vs Fixed Rates**](003%20Hard/2000.%20Variable%20Vs%20Fixed%20Rates/README.md) — *Hard* (Data Transformation & Analytics)
- [`[2001]` **Share Of Loan Balance**](001%20Easy/2001.%20Share%20Of%20Loan%20Balance/README.md) — *Easy* (Window Functions & Ranking)
- [`[2002]` **Submission Types**](003%20Hard/2002.%20Submission%20Types/README.md) — *Hard* (Data Transformation & Analytics)
- [`[2003]` **Recent Refinance Submissions**](003%20Hard/2003.%20Recent%20Refinance%20Submissions/README.md) — *Hard* (Joins & Relational Data)
- [`[2012]` **Viewers Turned Streamers**](003%20Hard/2012.%20Viewers%20Turned%20Streamers/README.md) — *Hard* (Data Transformation & Analytics)
- [`[2018]` **Inactive Free Users**](003%20Hard/2018.%20Inactive%20Free%20Users/README.md) — *Hard* (Date & Time Analytics)
- [`[2019]` **Top 2 Users With Most Calls**](003%20Hard/2019.%20Top%202%20Users%20With%20Most%20Calls/README.md) — *Hard* (Data Transformation & Analytics)
- [`[2024]` **Unique Users Per Client Per Month**](001%20Easy/2024.%20Unique%20Users%20Per%20Client%20Per%20Month/README.md) — *Easy* (Aggregations & Grouping)
- [`[2029]` **Most Popular Client For Calls**](003%20Hard/2029.%20Most%20Popular%20Client%20For%20Calls/README.md) — *Hard* (Joins & Relational Data)
- [`[2032]` **Signups By Billing Cycle**](002%20Medium/2032.%20Signups%20By%20Billing%20Cycle/README.md) — *Medium* (Joins & Relational Data)
- [`[2033]` **Find The Most Profitable Location**](003%20Hard/2033.%20Find%20The%20Most%20Profitable%20Location/README.md) — *Hard* (Data Transformation & Analytics)
- [`[2039]` **Products Report Summary**](002%20Medium/2039.%20Products%20Report%20Summary/README.md) — *Medium* (Joins & Relational Data)
- [`[2050]` **Daily Active Users**](001%20Easy/2050.%20Daily%20Active%20Users/README.md) — *Easy* (Aggregations & Grouping)
- [`[2051]` **Monthly Active Users**](002%20Medium/2051.%20Monthly%20Active%20Users/README.md) — *Medium* (Aggregations & Grouping)
- [`[2058]` **Total Shipment Weight**](001%20Easy/2058.%20Total%20Shipment%20Weight/README.md) — *Easy* (Window Functions & Ranking)
- [`[2059]` **Player With Longest Streak**](003%20Hard/2059.%20Player%20With%20Longest%20Streak/README.md) — *Hard* (Date & Time Analytics)
- [`[2060]` **Manager Of The Largest Department**](003%20Hard/2060.%20Manager%20Of%20The%20Largest%20Department/README.md) — *Hard* (Data Transformation & Analytics)
- [`[2072]` **Active Users Per Platform**](001%20Easy/2072.%20Active%20Users%20Per%20Platform/README.md) — *Easy* (Aggregations & Grouping)
- [`[2075]` **Homework Results**](003%20Hard/2075.%20Homework%20Results/README.md) — *Hard* (Data Transformation & Analytics)
- [`[2097]` **Premium Accounts**](002%20Medium/2097.%20Premium%20Accounts/README.md) — *Medium* (Joins & Relational Data)
- [`[2099]` **Election Results**](002%20Medium/2099.%20Election%20Results/README.md) — *Medium* (Joins & Relational Data)
- [`[2102]` **Flags Per Video**](002%20Medium/2102.%20Flags%20Per%20Video/README.md) — *Medium* (Aggregations & Grouping)
- [`[2104]` **User With Most Approved Flags**](002%20Medium/2104.%20User%20With%20Most%20Approved%20Flags/README.md) — *Medium* (Joins & Relational Data)
- [`[2125]` **Process A Refund**](002%20Medium/2125.%20Process%20A%20Refund/README.md) — *Medium* (Joins & Relational Data)
- [`[2126]` **Account Registrations**](002%20Medium/2126.%20Account%20Registrations/README.md) — *Medium* (Aggregations & Grouping)
- [`[2150]` **Customers Who Purchased The Same Product**](002%20Medium/2150.%20Customers%20Who%20Purchased%20The%20Same%20Product/README.md) — *Medium* (Joins & Relational Data)
- [`[2160]` **Oregon's Prior Month's Sales**](001%20Easy/2160.%20Oregon%20S%20Prior%20Month%20S%20Sales/README.md) — *Easy* (Joins & Relational Data)
- [`[9610]` **Find Students At Median Writing**](002%20Medium/9610.%20Find%20Students%20At%20Median%20Writing/README.md) — *Medium* (Date & Time Analytics)
- [`[9613]` **Find The Date With The Highest Opening Stock Price**](002%20Medium/9613.%20Find%20The%20Date%20With%20The%20Highest%20Opening%20Stock%20Price/README.md) — *Medium* (Aggregations & Grouping)
- [`[9614]` **Find The Average Difference Between Booking And Check-in Dates**](001%20Easy/9614.%20Find%20The%20Average%20Difference%20Between%20Booking%20And%20Ch/README.md) — *Easy* (Aggregations & Grouping)
- [`[9615]` **Solo Apartment Search**](001%20Easy/9615.%20Solo%20Apartment%20Search/README.md) — *Easy* (Aggregations & Grouping)
- [`[9650]` **Top 10 Songs 2010**](002%20Medium/9650.%20Top%2010%20Songs%202010/README.md) — *Medium* (Date & Time Analytics)
- [`[9653]` **Macbookpro User Event Count**](001%20Easy/9653.%20Macbookpro%20User%20Event%20Count/README.md) — *Easy* (Aggregations & Grouping)
- [`[9669]` **Count The Number Of Speakers Per Each Language**](001%20Easy/9669.%20Count%20The%20Number%20Of%20Speakers%20Per%20Each%20Language/README.md) — *Easy* (Joins & Relational Data)
- [`[9672]` **Count The Unique Origin Airports**](001%20Easy/9672.%20Count%20The%20Unique%20Origin%20Airports/README.md) — *Easy* (Data Transformation & Analytics)
- [`[9680]` **Most Profitable Companies**](003%20Hard/9680.%20Most%20Profitable%20Companies/README.md) — *Hard* (Data Transformation & Analytics)
- [`[9712]` **Find The First And Last Times The Maximum Score Was Awarded**](002%20Medium/9712.%20Find%20The%20First%20And%20Last%20Times%20The%20Maximum%20Score%20Wa/README.md) — *Medium* (Aggregations & Grouping)
- [`[9762]` **Find The Day Of The Week That Most People Check In**](002%20Medium/9762.%20Find%20The%20Day%20Of%20The%20Week%20That%20Most%20People%20Check%20In/README.md) — *Medium* (Aggregations & Grouping)
- [`[9782]` **Customer Revenue In March**](002%20Medium/9782.%20Customer%20Revenue%20In%20March/README.md) — *Medium* (Aggregations & Grouping)
- [`[9845]` **April Admin Employees**](001%20Easy/9845.%20April%20Admin%20Employees/README.md) — *Easy* (Joins & Relational Data)
- [`[9847]` **Workers By Department Since April**](001%20Easy/9847.%20Workers%20By%20Department%20Since%20April/README.md) — *Easy* (Joins & Relational Data)
- [`[9870]` **Highest Salary**](002%20Medium/9870.%20Highest%20Salary/README.md) — *Medium* (Aggregations & Grouping)
- [`[9881]` **Titanic Survivors And Non-survivors**](002%20Medium/9881.%20Titanic%20Survivors%20And%20Non%20Survivors/README.md) — *Medium* (Joins & Relational Data)
- [`[9892]` **Second Highest Salary**](002%20Medium/9892.%20Second%20Highest%20Salary/README.md) — *Medium* (Window Functions & Ranking)
- [`[9895]` **Duplicate Emails**](001%20Easy/9895.%20Duplicate%20Emails/README.md) — *Easy* (Aggregations & Grouping)
- [`[9897]` **Highest Salary In Department**](003%20Hard/9897.%20Highest%20Salary%20In%20Department/README.md) — *Hard* (Joins & Relational Data)
- [`[9900]` **Median Salary**](003%20Hard/9900.%20Median%20Salary/README.md) — *Hard* (Data Transformation & Analytics)
- [`[9908]` **Customer Orders And Details**](003%20Hard/9908.%20Customer%20Orders%20And%20Details/README.md) — *Hard* (Data Transformation & Analytics)
- [`[9909]` **Highest Number Of Orders**](002%20Medium/9909.%20Highest%20Number%20Of%20Orders/README.md) — *Medium* (Joins & Relational Data)
- [`[9913]` **Order Details**](001%20Easy/9913.%20Order%20Details/README.md) — *Easy* (Joins & Relational Data)
- [`[9915]` **Highest Cost Orders**](001%20Easy/9915.%20Highest%20Cost%20Orders/README.md) — *Easy* (Joins & Relational Data)
- [`[9924]` **Email Preference Missing**](001%20Easy/9924.%20Email%20Preference%20Missing/README.md) — *Easy* (Aggregations & Grouping)
- [`[10005]` **Hour Of Highest Gas Expense**](001%20Easy/10005.%20Hour%20Of%20Highest%20Gas%20Expense/README.md) — *Easy* (Aggregations & Grouping)
- [`[10006]` **Find The Averag Distance Traveled In Each Hour**](001%20Easy/10006.%20Find%20The%20Averag%20Distance%20Traveled%20In%20Each%20Hour/README.md) — *Easy* (Aggregations & Grouping)
- [`[10026]` **Aroma-based Winery Search.**](003%20Hard/10026.%20Aroma%20Based%20Winery%20Search/README.md) — *Hard* (Aggregations & Grouping)
- [`[10042]` **Top 3 Wineries In The World**](003%20Hard/10042.%20Top%203%20Wineries%20In%20The%20World/README.md) — *Hard* (String & Text Processing)
- [`[10128]` **Abigail Breslin Nominations**](001%20Easy/10128.%20Abigail%20Breslin%20Nominations/README.md) — *Easy* (Date & Time Analytics)
- [`[10148]` **Find The Top 5 Cities With The Most 5 Star Businesses**](003%20Hard/10148.%20Find%20The%20Top%205%20Cities%20With%20The%20Most%205%20Star%20Busines/README.md) — *Hard* (Window Functions & Ranking)
- [`[10161]` **Ranking Hosts By Beds**](002%20Medium/10161.%20Ranking%20Hosts%20By%20Beds/README.md) — *Medium* (Window Functions & Ranking)
- [`[10164]` **Total Adwords Earnings**](001%20Easy/10164.%20Total%20Adwords%20Earnings/README.md) — *Easy* (Aggregations & Grouping)
- [`[10167]` **Total Number Of Housing Units**](001%20Easy/10167.%20Total%20Number%20Of%20Housing%20Units/README.md) — *Easy* (Date & Time Analytics)
- [`[10170]` **Gende With Most Doctor Appointments**](001%20Easy/10170.%20Gende%20With%20Most%20Doctor%20Appointments/README.md) — *Easy* (Aggregations & Grouping)
- [`[10172]` **Best Selling Item**](003%20Hard/10172.%20Best%20Selling%20Item/README.md) — *Hard* (Joins & Relational Data)
- [`[10176]` **Bikes Last Used**](001%20Easy/10176.%20Bikes%20Last%20Used/README.md) — *Easy* (Aggregations & Grouping)
- [`[10183]` **Total Cost Of Orders**](001%20Easy/10183.%20Total%20Cost%20Of%20Orders/README.md) — *Easy* (Joins & Relational Data)
- [`[10283]` **Find The Top-ranked Songs For The Past 30 Years.**](002%20Medium/10283.%20Find%20The%20Top%20Ranked%20Songs%20For%20The%20Past%2030%20Years/README.md) — *Medium* (Date & Time Analytics)
- [`[10303]` **Top Percentile Fraud**](003%20Hard/10303.%20Top%20Percentile%20Fraud/README.md) — *Hard* (Window Functions & Ranking)
- [`[10308]` **Salaries Differences**](001%20Easy/10308.%20Salaries%20Differences/README.md) — *Easy* (Joins & Relational Data)
- [`[10310]` **Class Performance**](003%20Hard/10310.%20Class%20Performance/README.md) — *Hard* (Data Transformation & Analytics)
- [`[10315]` **Cities With The Most Expensive Homes**](002%20Medium/10315.%20Cities%20With%20The%20Most%20Expensive%20Homes/README.md) — *Medium* (Filtering & Conditional Logic)
- [`[10318]` **New Products**](002%20Medium/10318.%20New%20Products/README.md) — *Medium* (Joins & Relational Data)
- [`[10353]` **Workers With The Highest Salaries**](001%20Easy/10353.%20Workers%20With%20The%20Highest%20Salaries/README.md) — *Easy* (Joins & Relational Data)
- [`[10354]` **Most Profitable Companies**](003%20Hard/10354.%20Most%20Profitable%20Companies/README.md) — *Hard* (Data Transformation & Analytics)

### Meta / Facebook (20 Questions)
- [`[2004]` **Number Of Comments Per User In Past 30 Days**](003%20Hard/2004.%20Number%20Of%20Comments%20Per%20User%20In%20Past%2030%20Days/README.md) — *Hard* (Data Transformation & Analytics)
- [`[2005]` **Share Of Active Users**](003%20Hard/2005.%20Share%20Of%20Active%20Users/README.md) — *Hard* (Aggregations & Grouping)
- [`[2006]` **Users Activity Per Month Day**](001%20Easy/2006.%20Users%20Activity%20Per%20Month%20Day/README.md) — *Easy* (Aggregations & Grouping)
- [`[2007]` **Rank Variance Per Country**](003%20Hard/2007.%20Rank%20Variance%20Per%20Country/README.md) — *Hard* (Filtering & Conditional Logic)
- [`[2062]` **Questions In Second Quarter**](003%20Hard/2062.%20Questions%20In%20Second%20Quarter/README.md) — *Hard* (Data Transformation & Analytics)
- [`[9781]` **Processed Ticket Rate By Type**](002%20Medium/9781.%20Processed%20Ticket%20Rate%20By%20Type/README.md) — *Medium* (Joins & Relational Data)
- [`[9791]` **Views Per Keyword**](003%20Hard/9791.%20Views%20Per%20Keyword/README.md) — *Hard* (Data Transformation & Analytics)
- [`[10046]` **Top 5 States With 5 Star Businesses**](003%20Hard/10046.%20Top%205%20States%20With%205%20Star%20Businesses/README.md) — *Hard* (Window Functions & Ranking)
- [`[10049]` **Reviews Of Categories**](002%20Medium/10049.%20Reviews%20Of%20Categories/README.md) — *Medium* (Aggregations & Grouping)
- [`[10061]` **Popularity Of Hack**](001%20Easy/10061.%20Popularity%20Of%20Hack/README.md) — *Easy* (Date & Time Analytics)
- [`[10065]` **Find Whether The Number Of Seniors Works At Meta Facebook**](002%20Medium/10065.%20Find%20Whether%20The%20Number%20Of%20Seniors%20Works%20At%20Meta%20F/README.md) — *Medium* (Joins & Relational Data)
- [`[10087]` **Find All Posts Which Were Reacted To With A Heart**](002%20Medium/10087.%20Find%20All%20Posts%20Which%20Were%20Reacted%20To%20With%20A%20Heart/README.md) — *Medium* (Joins & Relational Data)
- [`[10134]` **Spam Posts**](002%20Medium/10134.%20Spam%20Posts/README.md) — *Medium* (Data Transformation & Analytics)
- [`[10284]` **Popularity Percentage**](003%20Hard/10284.%20Popularity%20Percentage/README.md) — *Hard* (Aggregations & Grouping)
- [`[10285]` **Acceptance Rate By Date**](002%20Medium/10285.%20Acceptance%20Rate%20By%20Date/README.md) — *Medium* (Joins & Relational Data)
- [`[10295]` **Most Active Users On Messenger**](003%20Hard/10295.%20Most%20Active%20Users%20On%20Messenger/README.md) — *Hard* (Data Transformation & Analytics)
- [`[10296]` **Meta/facebook Accounts**](002%20Medium/10296.%20Meta%20Facebook%20Accounts/README.md) — *Medium* (Aggregations & Grouping)
- [`[10297]` **Comments Distribution**](003%20Hard/10297.%20Comments%20Distribution/README.md) — *Hard* (Joins & Relational Data)
- [`[10352]` **Users By Average Session Time**](003%20Hard/10352.%20Users%20By%20Average%20Session%20Time/README.md) — *Hard* (Window Functions & Ranking)
- [`[10548]` **Top Actor Ratings By Genre**](003%20Hard/10548.%20Top%20Actor%20Ratings%20By%20Genre/README.md) — *Hard* (Window Functions & Ranking)

### Airbnb (9 Questions)
- [`[9624]` **Accommodates-to-bed Ratio**](003%20Hard/9624.%20Accommodates%20To%20Bed%20Ratio/README.md) — *Hard* (Date & Time Analytics)
- [`[9628]` **Reviews Bins On Reviews Number**](003%20Hard/9628.%20Reviews%20Bins%20On%20Reviews%20Number/README.md) — *Hard* (Date & Time Analytics)
- [`[9632]` **Host Popularity Rental Prices**](002%20Medium/9632.%20Host%20Popularity%20Rental%20Prices/README.md) — *Medium* (Aggregations & Grouping)
- [`[9633]` **City With Most Amenities**](003%20Hard/9633.%20City%20With%20Most%20Amenities/README.md) — *Hard* (Aggregations & Grouping)
- [`[9636]` **Cheapest Neighborhoods With Real Beds And Internet**](003%20Hard/9636.%20Cheapest%20Neighborhoods%20With%20Real%20Beds%20And%20Internet/README.md) — *Hard* (Filtering & Conditional Logic)
- [`[9642]` **Find The Number Of Unique Properties**](003%20Hard/9642.%20Find%20The%20Number%20Of%20Unique%20Properties/README.md) — *Hard* (Data Transformation & Analytics)
- [`[10073]` **Favorite Host Nationality**](002%20Medium/10073.%20Favorite%20Host%20Nationality/README.md) — *Medium* (Data Transformation & Analytics)
- [`[10078]` **Matching Similar Hosts And Guests**](002%20Medium/10078.%20Matching%20Similar%20Hosts%20And%20Guests/README.md) — *Medium* (Joins & Relational Data)
- [`[10159]` **Ranking Most Active Guests**](002%20Medium/10159.%20Ranking%20Most%20Active%20Guests/README.md) — *Medium* (Window Functions & Ranking)

### Salesforce (8 Questions)
- [`[2052]` **User Growth Rate**](003%20Hard/2052.%20User%20Growth%20Rate/README.md) — *Hard* (Data Transformation & Analytics)
- [`[2053]` **Retention Rate**](003%20Hard/2053.%20Retention%20Rate/README.md) — *Hard* (Window Functions & Ranking)
- [`[2054]` **Consecutive Days**](003%20Hard/2054.%20Consecutive%20Days/README.md) — *Hard* (Window Functions & Ranking)
- [`[2063]` **Change Of Currency Exchange Rates**](003%20Hard/2063.%20Change%20Of%20Currency%20Exchange%20Rates/README.md) — *Hard* (Date & Time Analytics)
- [`[9905]` **Highest Target Under Manager**](001%20Easy/9905.%20Highest%20Target%20Under%20Manager/README.md) — *Easy* (Aggregations & Grouping)
- [`[10077]` **Income By Title And Gender**](002%20Medium/10077.%20Income%20By%20Title%20And%20Gender/README.md) — *Medium* (Joins & Relational Data)
- [`[10182]` **Number Of Streets Per Zip Code**](002%20Medium/10182.%20Number%20Of%20Streets%20Per%20Zip%20Code/README.md) — *Medium* (Aggregations & Grouping)
- [`[10319]` **Monthly Percentage Difference**](003%20Hard/10319.%20Monthly%20Percentage%20Difference/README.md) — *Hard* (Window Functions & Ranking)

### Google (7 Questions)
- [`[9794]` **Words With Two Vowels**](003%20Hard/9794.%20Words%20With%20Two%20Vowels/README.md) — *Hard* (Data Transformation & Analytics)
- [`[9814]` **Counting Instances In Text**](003%20Hard/9814.%20Counting%20Instances%20In%20Text/README.md) — *Hard* (Aggregations & Grouping)
- [`[9817]` **Count Occurrences Of Words In Drafts**](002%20Medium/9817.%20Count%20Occurrences%20Of%20Words%20In%20Drafts/README.md) — *Medium* (Date & Time Analytics)
- [`[9818]` **File Contents Shuffle**](003%20Hard/9818.%20File%20Contents%20Shuffle/README.md) — *Hard* (Data Transformation & Analytics)
- [`[9823]` **Common Letters**](003%20Hard/9823.%20Common%20Letters/README.md) — *Hard* (Data Transformation & Analytics)
- [`[10068]` **User Email Labels**](002%20Medium/10068.%20User%20Email%20Labels/README.md) — *Medium* (Data Transformation & Analytics)
- [`[10351]` **Activity Rank**](002%20Medium/10351.%20Activity%20Rank/README.md) — *Medium* (Window Functions & Ranking)

### Amazon (4 Questions)
- [`[2057]` **Weight For First Shipment**](003%20Hard/2057.%20Weight%20For%20First%20Shipment/README.md) — *Hard* (Date & Time Analytics)
- [`[2136]` **Customer Tracking**](003%20Hard/2136.%20Customer%20Tracking/README.md) — *Hard* (Window Functions & Ranking)
- [`[10322]` **Finding User Purchases**](002%20Medium/10322.%20Finding%20User%20Purchases/README.md) — *Medium* (Window Functions & Ranking)
- [`[10553]` **Finding Purchases**](002%20Medium/10553.%20Finding%20Purchases/README.md) — *Medium* (Window Functions & Ranking)

### Lyft (3 Questions)
- [`[2079]` **City With Most Customers**](003%20Hard/2079.%20City%20With%20Most%20Customers/README.md) — *Hard* (Filtering & Conditional Logic)
- [`[10004]` **Find All Lyft Rides Which Happened On Rainy Days Before Noon**](001%20Easy/10004.%20Find%20All%20Lyft%20Rides%20Which%20Happened%20On%20Rainy%20Days%20B/README.md) — *Easy* (Date & Time Analytics)
- [`[10324]` **Distances Traveled**](003%20Hard/10324.%20Distances%20Traveled/README.md) — *Hard* (Data Transformation & Analytics)

### Microsoft (3 Questions)
- [`[10299]` **Finding Updated Records**](001%20Easy/10299.%20Finding%20Updated%20Records/README.md) — *Easy* (Window Functions & Ranking)
- [`[10300]` **Premium Vs Freemium**](002%20Medium/10300.%20Premium%20Vs%20Freemium/README.md) — *Medium* (Joins & Relational Data)
- [`[10301]` **Expensive Projects**](003%20Hard/10301.%20Expensive%20Projects/README.md) — *Hard* (Data Transformation & Analytics)

### DoorDash (2 Questions)
- [`[2035]` **Avg Order Cost During Rush Hours**](003%20Hard/2035.%20Avg%20Order%20Cost%20During%20Rush%20Hours/README.md) — *Hard* (Date & Time Analytics)
- [`[2036]` **Lowest Revenue Generated Restaurants**](003%20Hard/2036.%20Lowest%20Revenue%20Generated%20Restaurants/README.md) — *Hard* (Filtering & Conditional Logic)

### Uber (2 Questions)
- [`[2049]` **Total Order Per Status Per Service**](003%20Hard/2049.%20Total%20Order%20Per%20Status%20Per%20Service/README.md) — *Hard* (Data Transformation & Analytics)
- [`[10302]` **Distance Per Dollar**](003%20Hard/10302.%20Distance%20Per%20Dollar/README.md) — *Hard* (Date & Time Analytics)

### LinkedIn (2 Questions)
- [`[2055]` **Average Customers Per City**](003%20Hard/2055.%20Average%20Customers%20Per%20City/README.md) — *Hard* (Data Transformation & Analytics)
- [`[10304]` **Risky Projects**](003%20Hard/10304.%20Risky%20Projects/README.md) — *Hard* (Data Transformation & Analytics)

### Netflix (2 Questions)
- [`[2163]` **Sorting Movies By Duration Time**](002%20Medium/2163.%20Sorting%20Movies%20By%20Duration%20Time/README.md) — *Medium* (Date & Time Analytics)
- [`[10171]` **Find The Genre Of The Person With The Most Number Of Oscar Winnings**](003%20Hard/10171.%20Find%20The%20Genre%20Of%20The%20Person%20With%20The%20Most%20Number/README.md) — *Hard* (Joins & Relational Data)

### City of Los Angeles (2 Questions)
- [`[10090]` **Find The Percentage Of Shipable Orders**](002%20Medium/10090.%20Find%20The%20Percentage%20Of%20Shipable%20Orders/README.md) — *Medium* (Window Functions & Ranking)
- [`[10142]` **No Order Customers**](002%20Medium/10142.%20No%20Order%20Customers/README.md) — *Medium* (Joins & Relational Data)

### ESPN (1 Questions)
- [`[9942]` **Largest Olympics**](003%20Hard/9942.%20Largest%20Olympics/README.md) — *Hard* (Aggregations & Grouping)

### Yelp (1 Questions)
- [`[10060]` **Top Cool Votes**](002%20Medium/10060.%20Top%20Cool%20Votes/README.md) — *Medium* (Data Transformation & Analytics)

</details>

---

## 🎯 Questions by Category / Pattern

<details>
<summary><b>Click to expand questions by Pattern & Topic ({len(categories)} Categories)</b></summary>


### Joins & Relational Data (33 Questions)
- [`[2003]` **Recent Refinance Submissions**](003%20Hard/2003.%20Recent%20Refinance%20Submissions/README.md) — *Hard* (Tech Industry)
- [`[2029]` **Most Popular Client For Calls**](003%20Hard/2029.%20Most%20Popular%20Client%20For%20Calls/README.md) — *Hard* (Tech Industry)
- [`[2032]` **Signups By Billing Cycle**](002%20Medium/2032.%20Signups%20By%20Billing%20Cycle/README.md) — *Medium* (Tech Industry)
- [`[2039]` **Products Report Summary**](002%20Medium/2039.%20Products%20Report%20Summary/README.md) — *Medium* (Tech Industry)
- [`[2097]` **Premium Accounts**](002%20Medium/2097.%20Premium%20Accounts/README.md) — *Medium* (Tech Industry)
- [`[2099]` **Election Results**](002%20Medium/2099.%20Election%20Results/README.md) — *Medium* (Tech Industry)
- [`[2104]` **User With Most Approved Flags**](002%20Medium/2104.%20User%20With%20Most%20Approved%20Flags/README.md) — *Medium* (Tech Industry)
- [`[2125]` **Process A Refund**](002%20Medium/2125.%20Process%20A%20Refund/README.md) — *Medium* (Tech Industry)
- [`[2150]` **Customers Who Purchased The Same Product**](002%20Medium/2150.%20Customers%20Who%20Purchased%20The%20Same%20Product/README.md) — *Medium* (Tech Industry)
- [`[2160]` **Oregon's Prior Month's Sales**](001%20Easy/2160.%20Oregon%20S%20Prior%20Month%20S%20Sales/README.md) — *Easy* (Tech Industry)
- [`[9669]` **Count The Number Of Speakers Per Each Language**](001%20Easy/9669.%20Count%20The%20Number%20Of%20Speakers%20Per%20Each%20Language/README.md) — *Easy* (Tech Industry)
- [`[9781]` **Processed Ticket Rate By Type**](002%20Medium/9781.%20Processed%20Ticket%20Rate%20By%20Type/README.md) — *Medium* (Meta / Facebook)
- [`[9845]` **April Admin Employees**](001%20Easy/9845.%20April%20Admin%20Employees/README.md) — *Easy* (Tech Industry)
- [`[9847]` **Workers By Department Since April**](001%20Easy/9847.%20Workers%20By%20Department%20Since%20April/README.md) — *Easy* (Tech Industry)
- [`[9881]` **Titanic Survivors And Non-survivors**](002%20Medium/9881.%20Titanic%20Survivors%20And%20Non%20Survivors/README.md) — *Medium* (Tech Industry)
- [`[9897]` **Highest Salary In Department**](003%20Hard/9897.%20Highest%20Salary%20In%20Department/README.md) — *Hard* (Tech Industry)
- [`[9909]` **Highest Number Of Orders**](002%20Medium/9909.%20Highest%20Number%20Of%20Orders/README.md) — *Medium* (Tech Industry)
- [`[9913]` **Order Details**](001%20Easy/9913.%20Order%20Details/README.md) — *Easy* (Tech Industry)
- [`[9915]` **Highest Cost Orders**](001%20Easy/9915.%20Highest%20Cost%20Orders/README.md) — *Easy* (Tech Industry)
- [`[10065]` **Find Whether The Number Of Seniors Works At Meta Facebook**](002%20Medium/10065.%20Find%20Whether%20The%20Number%20Of%20Seniors%20Works%20At%20Meta%20F/README.md) — *Medium* (Meta / Facebook)
- [`[10077]` **Income By Title And Gender**](002%20Medium/10077.%20Income%20By%20Title%20And%20Gender/README.md) — *Medium* (Salesforce)
- [`[10078]` **Matching Similar Hosts And Guests**](002%20Medium/10078.%20Matching%20Similar%20Hosts%20And%20Guests/README.md) — *Medium* (Airbnb)
- [`[10087]` **Find All Posts Which Were Reacted To With A Heart**](002%20Medium/10087.%20Find%20All%20Posts%20Which%20Were%20Reacted%20To%20With%20A%20Heart/README.md) — *Medium* (Meta / Facebook)
- [`[10142]` **No Order Customers**](002%20Medium/10142.%20No%20Order%20Customers/README.md) — *Medium* (City of Los Angeles)
- [`[10171]` **Find The Genre Of The Person With The Most Number Of Oscar Winnings**](003%20Hard/10171.%20Find%20The%20Genre%20Of%20The%20Person%20With%20The%20Most%20Number/README.md) — *Hard* (Netflix)
- [`[10172]` **Best Selling Item**](003%20Hard/10172.%20Best%20Selling%20Item/README.md) — *Hard* (Tech Industry)
- [`[10183]` **Total Cost Of Orders**](001%20Easy/10183.%20Total%20Cost%20Of%20Orders/README.md) — *Easy* (Tech Industry)
- [`[10285]` **Acceptance Rate By Date**](002%20Medium/10285.%20Acceptance%20Rate%20By%20Date/README.md) — *Medium* (Meta / Facebook)
- [`[10297]` **Comments Distribution**](003%20Hard/10297.%20Comments%20Distribution/README.md) — *Hard* (Meta / Facebook)
- [`[10300]` **Premium Vs Freemium**](002%20Medium/10300.%20Premium%20Vs%20Freemium/README.md) — *Medium* (Microsoft)
- [`[10308]` **Salaries Differences**](001%20Easy/10308.%20Salaries%20Differences/README.md) — *Easy* (Tech Industry)
- [`[10318]` **New Products**](002%20Medium/10318.%20New%20Products/README.md) — *Medium* (Tech Industry)
- [`[10353]` **Workers With The Highest Salaries**](001%20Easy/10353.%20Workers%20With%20The%20Highest%20Salaries/README.md) — *Easy* (Tech Industry)

### Aggregations & Grouping (33 Questions)
- [`[2005]` **Share Of Active Users**](003%20Hard/2005.%20Share%20Of%20Active%20Users/README.md) — *Hard* (Meta / Facebook)
- [`[2006]` **Users Activity Per Month Day**](001%20Easy/2006.%20Users%20Activity%20Per%20Month%20Day/README.md) — *Easy* (Meta / Facebook)
- [`[2024]` **Unique Users Per Client Per Month**](001%20Easy/2024.%20Unique%20Users%20Per%20Client%20Per%20Month/README.md) — *Easy* (Tech Industry)
- [`[2050]` **Daily Active Users**](001%20Easy/2050.%20Daily%20Active%20Users/README.md) — *Easy* (Tech Industry)
- [`[2051]` **Monthly Active Users**](002%20Medium/2051.%20Monthly%20Active%20Users/README.md) — *Medium* (Tech Industry)
- [`[2072]` **Active Users Per Platform**](001%20Easy/2072.%20Active%20Users%20Per%20Platform/README.md) — *Easy* (Tech Industry)
- [`[2102]` **Flags Per Video**](002%20Medium/2102.%20Flags%20Per%20Video/README.md) — *Medium* (Tech Industry)
- [`[2126]` **Account Registrations**](002%20Medium/2126.%20Account%20Registrations/README.md) — *Medium* (Tech Industry)
- [`[9613]` **Find The Date With The Highest Opening Stock Price**](002%20Medium/9613.%20Find%20The%20Date%20With%20The%20Highest%20Opening%20Stock%20Price/README.md) — *Medium* (Tech Industry)
- [`[9614]` **Find The Average Difference Between Booking And Check-in Dates**](001%20Easy/9614.%20Find%20The%20Average%20Difference%20Between%20Booking%20And%20Ch/README.md) — *Easy* (Tech Industry)
- [`[9615]` **Solo Apartment Search**](001%20Easy/9615.%20Solo%20Apartment%20Search/README.md) — *Easy* (Tech Industry)
- [`[9632]` **Host Popularity Rental Prices**](002%20Medium/9632.%20Host%20Popularity%20Rental%20Prices/README.md) — *Medium* (Airbnb)
- [`[9633]` **City With Most Amenities**](003%20Hard/9633.%20City%20With%20Most%20Amenities/README.md) — *Hard* (Airbnb)
- [`[9653]` **Macbookpro User Event Count**](001%20Easy/9653.%20Macbookpro%20User%20Event%20Count/README.md) — *Easy* (Tech Industry)
- [`[9712]` **Find The First And Last Times The Maximum Score Was Awarded**](002%20Medium/9712.%20Find%20The%20First%20And%20Last%20Times%20The%20Maximum%20Score%20Wa/README.md) — *Medium* (Tech Industry)
- [`[9762]` **Find The Day Of The Week That Most People Check In**](002%20Medium/9762.%20Find%20The%20Day%20Of%20The%20Week%20That%20Most%20People%20Check%20In/README.md) — *Medium* (Tech Industry)
- [`[9782]` **Customer Revenue In March**](002%20Medium/9782.%20Customer%20Revenue%20In%20March/README.md) — *Medium* (Tech Industry)
- [`[9814]` **Counting Instances In Text**](003%20Hard/9814.%20Counting%20Instances%20In%20Text/README.md) — *Hard* (Google)
- [`[9870]` **Highest Salary**](002%20Medium/9870.%20Highest%20Salary/README.md) — *Medium* (Tech Industry)
- [`[9895]` **Duplicate Emails**](001%20Easy/9895.%20Duplicate%20Emails/README.md) — *Easy* (Tech Industry)
- [`[9905]` **Highest Target Under Manager**](001%20Easy/9905.%20Highest%20Target%20Under%20Manager/README.md) — *Easy* (Salesforce)
- [`[9924]` **Email Preference Missing**](001%20Easy/9924.%20Email%20Preference%20Missing/README.md) — *Easy* (Tech Industry)
- [`[9942]` **Largest Olympics**](003%20Hard/9942.%20Largest%20Olympics/README.md) — *Hard* (ESPN)
- [`[10005]` **Hour Of Highest Gas Expense**](001%20Easy/10005.%20Hour%20Of%20Highest%20Gas%20Expense/README.md) — *Easy* (Tech Industry)
- [`[10006]` **Find The Averag Distance Traveled In Each Hour**](001%20Easy/10006.%20Find%20The%20Averag%20Distance%20Traveled%20In%20Each%20Hour/README.md) — *Easy* (Tech Industry)
- [`[10026]` **Aroma-based Winery Search.**](003%20Hard/10026.%20Aroma%20Based%20Winery%20Search/README.md) — *Hard* (Tech Industry)
- [`[10049]` **Reviews Of Categories**](002%20Medium/10049.%20Reviews%20Of%20Categories/README.md) — *Medium* (Meta / Facebook)
- [`[10164]` **Total Adwords Earnings**](001%20Easy/10164.%20Total%20Adwords%20Earnings/README.md) — *Easy* (Tech Industry)
- [`[10170]` **Gende With Most Doctor Appointments**](001%20Easy/10170.%20Gende%20With%20Most%20Doctor%20Appointments/README.md) — *Easy* (Tech Industry)
- [`[10176]` **Bikes Last Used**](001%20Easy/10176.%20Bikes%20Last%20Used/README.md) — *Easy* (Tech Industry)
- [`[10182]` **Number Of Streets Per Zip Code**](002%20Medium/10182.%20Number%20Of%20Streets%20Per%20Zip%20Code/README.md) — *Medium* (Salesforce)
- [`[10284]` **Popularity Percentage**](003%20Hard/10284.%20Popularity%20Percentage/README.md) — *Hard* (Meta / Facebook)
- [`[10296]` **Meta/facebook Accounts**](002%20Medium/10296.%20Meta%20Facebook%20Accounts/README.md) — *Medium* (Meta / Facebook)

### Data Transformation & Analytics (31 Questions)
- [`[2000]` **Variable Vs Fixed Rates**](003%20Hard/2000.%20Variable%20Vs%20Fixed%20Rates/README.md) — *Hard* (Tech Industry)
- [`[2002]` **Submission Types**](003%20Hard/2002.%20Submission%20Types/README.md) — *Hard* (Tech Industry)
- [`[2004]` **Number Of Comments Per User In Past 30 Days**](003%20Hard/2004.%20Number%20Of%20Comments%20Per%20User%20In%20Past%2030%20Days/README.md) — *Hard* (Meta / Facebook)
- [`[2012]` **Viewers Turned Streamers**](003%20Hard/2012.%20Viewers%20Turned%20Streamers/README.md) — *Hard* (Tech Industry)
- [`[2019]` **Top 2 Users With Most Calls**](003%20Hard/2019.%20Top%202%20Users%20With%20Most%20Calls/README.md) — *Hard* (Tech Industry)
- [`[2033]` **Find The Most Profitable Location**](003%20Hard/2033.%20Find%20The%20Most%20Profitable%20Location/README.md) — *Hard* (Tech Industry)
- [`[2049]` **Total Order Per Status Per Service**](003%20Hard/2049.%20Total%20Order%20Per%20Status%20Per%20Service/README.md) — *Hard* (Uber)
- [`[2052]` **User Growth Rate**](003%20Hard/2052.%20User%20Growth%20Rate/README.md) — *Hard* (Salesforce)
- [`[2055]` **Average Customers Per City**](003%20Hard/2055.%20Average%20Customers%20Per%20City/README.md) — *Hard* (LinkedIn)
- [`[2060]` **Manager Of The Largest Department**](003%20Hard/2060.%20Manager%20Of%20The%20Largest%20Department/README.md) — *Hard* (Tech Industry)
- [`[2062]` **Questions In Second Quarter**](003%20Hard/2062.%20Questions%20In%20Second%20Quarter/README.md) — *Hard* (Meta / Facebook)
- [`[2075]` **Homework Results**](003%20Hard/2075.%20Homework%20Results/README.md) — *Hard* (Tech Industry)
- [`[9642]` **Find The Number Of Unique Properties**](003%20Hard/9642.%20Find%20The%20Number%20Of%20Unique%20Properties/README.md) — *Hard* (Airbnb)
- [`[9672]` **Count The Unique Origin Airports**](001%20Easy/9672.%20Count%20The%20Unique%20Origin%20Airports/README.md) — *Easy* (Tech Industry)
- [`[9680]` **Most Profitable Companies**](003%20Hard/9680.%20Most%20Profitable%20Companies/README.md) — *Hard* (Tech Industry)
- [`[9791]` **Views Per Keyword**](003%20Hard/9791.%20Views%20Per%20Keyword/README.md) — *Hard* (Meta / Facebook)
- [`[9794]` **Words With Two Vowels**](003%20Hard/9794.%20Words%20With%20Two%20Vowels/README.md) — *Hard* (Google)
- [`[9818]` **File Contents Shuffle**](003%20Hard/9818.%20File%20Contents%20Shuffle/README.md) — *Hard* (Google)
- [`[9823]` **Common Letters**](003%20Hard/9823.%20Common%20Letters/README.md) — *Hard* (Google)
- [`[9900]` **Median Salary**](003%20Hard/9900.%20Median%20Salary/README.md) — *Hard* (Tech Industry)
- [`[9908]` **Customer Orders And Details**](003%20Hard/9908.%20Customer%20Orders%20And%20Details/README.md) — *Hard* (Tech Industry)
- [`[10060]` **Top Cool Votes**](002%20Medium/10060.%20Top%20Cool%20Votes/README.md) — *Medium* (Yelp)
- [`[10068]` **User Email Labels**](002%20Medium/10068.%20User%20Email%20Labels/README.md) — *Medium* (Google)
- [`[10073]` **Favorite Host Nationality**](002%20Medium/10073.%20Favorite%20Host%20Nationality/README.md) — *Medium* (Airbnb)
- [`[10134]` **Spam Posts**](002%20Medium/10134.%20Spam%20Posts/README.md) — *Medium* (Meta / Facebook)
- [`[10295]` **Most Active Users On Messenger**](003%20Hard/10295.%20Most%20Active%20Users%20On%20Messenger/README.md) — *Hard* (Meta / Facebook)
- [`[10301]` **Expensive Projects**](003%20Hard/10301.%20Expensive%20Projects/README.md) — *Hard* (Microsoft)
- [`[10304]` **Risky Projects**](003%20Hard/10304.%20Risky%20Projects/README.md) — *Hard* (LinkedIn)
- [`[10310]` **Class Performance**](003%20Hard/10310.%20Class%20Performance/README.md) — *Hard* (Tech Industry)
- [`[10324]` **Distances Traveled**](003%20Hard/10324.%20Distances%20Traveled/README.md) — *Hard* (Lyft)
- [`[10354]` **Most Profitable Companies**](003%20Hard/10354.%20Most%20Profitable%20Companies/README.md) — *Hard* (Tech Industry)

### Window Functions & Ranking (19 Questions)
- [`[2001]` **Share Of Loan Balance**](001%20Easy/2001.%20Share%20Of%20Loan%20Balance/README.md) — *Easy* (Tech Industry)
- [`[2053]` **Retention Rate**](003%20Hard/2053.%20Retention%20Rate/README.md) — *Hard* (Salesforce)
- [`[2054]` **Consecutive Days**](003%20Hard/2054.%20Consecutive%20Days/README.md) — *Hard* (Salesforce)
- [`[2058]` **Total Shipment Weight**](001%20Easy/2058.%20Total%20Shipment%20Weight/README.md) — *Easy* (Tech Industry)
- [`[2136]` **Customer Tracking**](003%20Hard/2136.%20Customer%20Tracking/README.md) — *Hard* (Amazon)
- [`[9892]` **Second Highest Salary**](002%20Medium/9892.%20Second%20Highest%20Salary/README.md) — *Medium* (Tech Industry)
- [`[10046]` **Top 5 States With 5 Star Businesses**](003%20Hard/10046.%20Top%205%20States%20With%205%20Star%20Businesses/README.md) — *Hard* (Meta / Facebook)
- [`[10090]` **Find The Percentage Of Shipable Orders**](002%20Medium/10090.%20Find%20The%20Percentage%20Of%20Shipable%20Orders/README.md) — *Medium* (City of Los Angeles)
- [`[10148]` **Find The Top 5 Cities With The Most 5 Star Businesses**](003%20Hard/10148.%20Find%20The%20Top%205%20Cities%20With%20The%20Most%205%20Star%20Busines/README.md) — *Hard* (Tech Industry)
- [`[10159]` **Ranking Most Active Guests**](002%20Medium/10159.%20Ranking%20Most%20Active%20Guests/README.md) — *Medium* (Airbnb)
- [`[10161]` **Ranking Hosts By Beds**](002%20Medium/10161.%20Ranking%20Hosts%20By%20Beds/README.md) — *Medium* (Tech Industry)
- [`[10299]` **Finding Updated Records**](001%20Easy/10299.%20Finding%20Updated%20Records/README.md) — *Easy* (Microsoft)
- [`[10303]` **Top Percentile Fraud**](003%20Hard/10303.%20Top%20Percentile%20Fraud/README.md) — *Hard* (Tech Industry)
- [`[10319]` **Monthly Percentage Difference**](003%20Hard/10319.%20Monthly%20Percentage%20Difference/README.md) — *Hard* (Salesforce)
- [`[10322]` **Finding User Purchases**](002%20Medium/10322.%20Finding%20User%20Purchases/README.md) — *Medium* (Amazon)
- [`[10351]` **Activity Rank**](002%20Medium/10351.%20Activity%20Rank/README.md) — *Medium* (Google)
- [`[10352]` **Users By Average Session Time**](003%20Hard/10352.%20Users%20By%20Average%20Session%20Time/README.md) — *Hard* (Meta / Facebook)
- [`[10548]` **Top Actor Ratings By Genre**](003%20Hard/10548.%20Top%20Actor%20Ratings%20By%20Genre/README.md) — *Hard* (Meta / Facebook)
- [`[10553]` **Finding Purchases**](002%20Medium/10553.%20Finding%20Purchases/README.md) — *Medium* (Amazon)

### Date & Time Analytics (17 Questions)
- [`[2018]` **Inactive Free Users**](003%20Hard/2018.%20Inactive%20Free%20Users/README.md) — *Hard* (Tech Industry)
- [`[2035]` **Avg Order Cost During Rush Hours**](003%20Hard/2035.%20Avg%20Order%20Cost%20During%20Rush%20Hours/README.md) — *Hard* (DoorDash)
- [`[2057]` **Weight For First Shipment**](003%20Hard/2057.%20Weight%20For%20First%20Shipment/README.md) — *Hard* (Amazon)
- [`[2059]` **Player With Longest Streak**](003%20Hard/2059.%20Player%20With%20Longest%20Streak/README.md) — *Hard* (Tech Industry)
- [`[2063]` **Change Of Currency Exchange Rates**](003%20Hard/2063.%20Change%20Of%20Currency%20Exchange%20Rates/README.md) — *Hard* (Salesforce)
- [`[2163]` **Sorting Movies By Duration Time**](002%20Medium/2163.%20Sorting%20Movies%20By%20Duration%20Time/README.md) — *Medium* (Netflix)
- [`[9610]` **Find Students At Median Writing**](002%20Medium/9610.%20Find%20Students%20At%20Median%20Writing/README.md) — *Medium* (Tech Industry)
- [`[9624]` **Accommodates-to-bed Ratio**](003%20Hard/9624.%20Accommodates%20To%20Bed%20Ratio/README.md) — *Hard* (Airbnb)
- [`[9628]` **Reviews Bins On Reviews Number**](003%20Hard/9628.%20Reviews%20Bins%20On%20Reviews%20Number/README.md) — *Hard* (Airbnb)
- [`[9650]` **Top 10 Songs 2010**](002%20Medium/9650.%20Top%2010%20Songs%202010/README.md) — *Medium* (Tech Industry)
- [`[9817]` **Count Occurrences Of Words In Drafts**](002%20Medium/9817.%20Count%20Occurrences%20Of%20Words%20In%20Drafts/README.md) — *Medium* (Google)
- [`[10004]` **Find All Lyft Rides Which Happened On Rainy Days Before Noon**](001%20Easy/10004.%20Find%20All%20Lyft%20Rides%20Which%20Happened%20On%20Rainy%20Days%20B/README.md) — *Easy* (Lyft)
- [`[10061]` **Popularity Of Hack**](001%20Easy/10061.%20Popularity%20Of%20Hack/README.md) — *Easy* (Meta / Facebook)
- [`[10128]` **Abigail Breslin Nominations**](001%20Easy/10128.%20Abigail%20Breslin%20Nominations/README.md) — *Easy* (Tech Industry)
- [`[10167]` **Total Number Of Housing Units**](001%20Easy/10167.%20Total%20Number%20Of%20Housing%20Units/README.md) — *Easy* (Tech Industry)
- [`[10283]` **Find The Top-ranked Songs For The Past 30 Years.**](002%20Medium/10283.%20Find%20The%20Top%20Ranked%20Songs%20For%20The%20Past%2030%20Years/README.md) — *Medium* (Tech Industry)
- [`[10302]` **Distance Per Dollar**](003%20Hard/10302.%20Distance%20Per%20Dollar/README.md) — *Hard* (Uber)

### Filtering & Conditional Logic (5 Questions)
- [`[2007]` **Rank Variance Per Country**](003%20Hard/2007.%20Rank%20Variance%20Per%20Country/README.md) — *Hard* (Meta / Facebook)
- [`[2036]` **Lowest Revenue Generated Restaurants**](003%20Hard/2036.%20Lowest%20Revenue%20Generated%20Restaurants/README.md) — *Hard* (DoorDash)
- [`[2079]` **City With Most Customers**](003%20Hard/2079.%20City%20With%20Most%20Customers/README.md) — *Hard* (Lyft)
- [`[9636]` **Cheapest Neighborhoods With Real Beds And Internet**](003%20Hard/9636.%20Cheapest%20Neighborhoods%20With%20Real%20Beds%20And%20Internet/README.md) — *Hard* (Airbnb)
- [`[10315]` **Cities With The Most Expensive Homes**](002%20Medium/10315.%20Cities%20With%20The%20Most%20Expensive%20Homes/README.md) — *Medium* (Tech Industry)

### String & Text Processing (1 Questions)
- [`[10042]` **Top 3 Wineries In The World**](003%20Hard/10042.%20Top%203%20Wineries%20In%20The%20World/README.md) — *Hard* (Tech Industry)

</details>

---

## 📑 Complete Master Problem Index

| ID | Title | Difficulty | Company | Category | Solution Link |
| :---: | :--- | :---: | :--- | :--- | :---: |
| `2000` | **Variable Vs Fixed Rates** | 🔴 `Hard` | Tech Industry | Data Transformation & Analytics | [View Solution](003%20Hard/2000.%20Variable%20Vs%20Fixed%20Rates/README.md) |
| `2001` | **Share Of Loan Balance** | 🟢 `Easy` | Tech Industry | Window Functions & Ranking | [View Solution](001%20Easy/2001.%20Share%20Of%20Loan%20Balance/README.md) |
| `2002` | **Submission Types** | 🔴 `Hard` | Tech Industry | Data Transformation & Analytics | [View Solution](003%20Hard/2002.%20Submission%20Types/README.md) |
| `2003` | **Recent Refinance Submissions** | 🔴 `Hard` | Tech Industry | Joins & Relational Data | [View Solution](003%20Hard/2003.%20Recent%20Refinance%20Submissions/README.md) |
| `2004` | **Number Of Comments Per User In Past 30 Days** | 🔴 `Hard` | Meta / Facebook | Data Transformation & Analytics | [View Solution](003%20Hard/2004.%20Number%20Of%20Comments%20Per%20User%20In%20Past%2030%20Days/README.md) |
| `2005` | **Share Of Active Users** | 🔴 `Hard` | Meta / Facebook | Aggregations & Grouping | [View Solution](003%20Hard/2005.%20Share%20Of%20Active%20Users/README.md) |
| `2006` | **Users Activity Per Month Day** | 🟢 `Easy` | Meta / Facebook | Aggregations & Grouping | [View Solution](001%20Easy/2006.%20Users%20Activity%20Per%20Month%20Day/README.md) |
| `2007` | **Rank Variance Per Country** | 🔴 `Hard` | Meta / Facebook | Filtering & Conditional Logic | [View Solution](003%20Hard/2007.%20Rank%20Variance%20Per%20Country/README.md) |
| `2012` | **Viewers Turned Streamers** | 🔴 `Hard` | Tech Industry | Data Transformation & Analytics | [View Solution](003%20Hard/2012.%20Viewers%20Turned%20Streamers/README.md) |
| `2018` | **Inactive Free Users** | 🔴 `Hard` | Tech Industry | Date & Time Analytics | [View Solution](003%20Hard/2018.%20Inactive%20Free%20Users/README.md) |
| `2019` | **Top 2 Users With Most Calls** | 🔴 `Hard` | Tech Industry | Data Transformation & Analytics | [View Solution](003%20Hard/2019.%20Top%202%20Users%20With%20Most%20Calls/README.md) |
| `2024` | **Unique Users Per Client Per Month** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/2024.%20Unique%20Users%20Per%20Client%20Per%20Month/README.md) |
| `2029` | **Most Popular Client For Calls** | 🔴 `Hard` | Tech Industry | Joins & Relational Data | [View Solution](003%20Hard/2029.%20Most%20Popular%20Client%20For%20Calls/README.md) |
| `2032` | **Signups By Billing Cycle** | 🟡 `Medium` | Tech Industry | Joins & Relational Data | [View Solution](002%20Medium/2032.%20Signups%20By%20Billing%20Cycle/README.md) |
| `2033` | **Find The Most Profitable Location** | 🔴 `Hard` | Tech Industry | Data Transformation & Analytics | [View Solution](003%20Hard/2033.%20Find%20The%20Most%20Profitable%20Location/README.md) |
| `2035` | **Avg Order Cost During Rush Hours** | 🔴 `Hard` | DoorDash | Date & Time Analytics | [View Solution](003%20Hard/2035.%20Avg%20Order%20Cost%20During%20Rush%20Hours/README.md) |
| `2036` | **Lowest Revenue Generated Restaurants** | 🔴 `Hard` | DoorDash | Filtering & Conditional Logic | [View Solution](003%20Hard/2036.%20Lowest%20Revenue%20Generated%20Restaurants/README.md) |
| `2039` | **Products Report Summary** | 🟡 `Medium` | Tech Industry | Joins & Relational Data | [View Solution](002%20Medium/2039.%20Products%20Report%20Summary/README.md) |
| `2049` | **Total Order Per Status Per Service** | 🔴 `Hard` | Uber | Data Transformation & Analytics | [View Solution](003%20Hard/2049.%20Total%20Order%20Per%20Status%20Per%20Service/README.md) |
| `2050` | **Daily Active Users** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/2050.%20Daily%20Active%20Users/README.md) |
| `2051` | **Monthly Active Users** | 🟡 `Medium` | Tech Industry | Aggregations & Grouping | [View Solution](002%20Medium/2051.%20Monthly%20Active%20Users/README.md) |
| `2052` | **User Growth Rate** | 🔴 `Hard` | Salesforce | Data Transformation & Analytics | [View Solution](003%20Hard/2052.%20User%20Growth%20Rate/README.md) |
| `2053` | **Retention Rate** | 🔴 `Hard` | Salesforce | Window Functions & Ranking | [View Solution](003%20Hard/2053.%20Retention%20Rate/README.md) |
| `2054` | **Consecutive Days** | 🔴 `Hard` | Salesforce | Window Functions & Ranking | [View Solution](003%20Hard/2054.%20Consecutive%20Days/README.md) |
| `2055` | **Average Customers Per City** | 🔴 `Hard` | LinkedIn | Data Transformation & Analytics | [View Solution](003%20Hard/2055.%20Average%20Customers%20Per%20City/README.md) |
| `2057` | **Weight For First Shipment** | 🔴 `Hard` | Amazon | Date & Time Analytics | [View Solution](003%20Hard/2057.%20Weight%20For%20First%20Shipment/README.md) |
| `2058` | **Total Shipment Weight** | 🟢 `Easy` | Tech Industry | Window Functions & Ranking | [View Solution](001%20Easy/2058.%20Total%20Shipment%20Weight/README.md) |
| `2059` | **Player With Longest Streak** | 🔴 `Hard` | Tech Industry | Date & Time Analytics | [View Solution](003%20Hard/2059.%20Player%20With%20Longest%20Streak/README.md) |
| `2060` | **Manager Of The Largest Department** | 🔴 `Hard` | Tech Industry | Data Transformation & Analytics | [View Solution](003%20Hard/2060.%20Manager%20Of%20The%20Largest%20Department/README.md) |
| `2062` | **Questions In Second Quarter** | 🔴 `Hard` | Meta / Facebook | Data Transformation & Analytics | [View Solution](003%20Hard/2062.%20Questions%20In%20Second%20Quarter/README.md) |
| `2063` | **Change Of Currency Exchange Rates** | 🔴 `Hard` | Salesforce | Date & Time Analytics | [View Solution](003%20Hard/2063.%20Change%20Of%20Currency%20Exchange%20Rates/README.md) |
| `2072` | **Active Users Per Platform** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/2072.%20Active%20Users%20Per%20Platform/README.md) |
| `2075` | **Homework Results** | 🔴 `Hard` | Tech Industry | Data Transformation & Analytics | [View Solution](003%20Hard/2075.%20Homework%20Results/README.md) |
| `2079` | **City With Most Customers** | 🔴 `Hard` | Lyft | Filtering & Conditional Logic | [View Solution](003%20Hard/2079.%20City%20With%20Most%20Customers/README.md) |
| `2097` | **Premium Accounts** | 🟡 `Medium` | Tech Industry | Joins & Relational Data | [View Solution](002%20Medium/2097.%20Premium%20Accounts/README.md) |
| `2099` | **Election Results** | 🟡 `Medium` | Tech Industry | Joins & Relational Data | [View Solution](002%20Medium/2099.%20Election%20Results/README.md) |
| `2102` | **Flags Per Video** | 🟡 `Medium` | Tech Industry | Aggregations & Grouping | [View Solution](002%20Medium/2102.%20Flags%20Per%20Video/README.md) |
| `2104` | **User With Most Approved Flags** | 🟡 `Medium` | Tech Industry | Joins & Relational Data | [View Solution](002%20Medium/2104.%20User%20With%20Most%20Approved%20Flags/README.md) |
| `2125` | **Process A Refund** | 🟡 `Medium` | Tech Industry | Joins & Relational Data | [View Solution](002%20Medium/2125.%20Process%20A%20Refund/README.md) |
| `2126` | **Account Registrations** | 🟡 `Medium` | Tech Industry | Aggregations & Grouping | [View Solution](002%20Medium/2126.%20Account%20Registrations/README.md) |
| `2136` | **Customer Tracking** | 🔴 `Hard` | Amazon | Window Functions & Ranking | [View Solution](003%20Hard/2136.%20Customer%20Tracking/README.md) |
| `2150` | **Customers Who Purchased The Same Product** | 🟡 `Medium` | Tech Industry | Joins & Relational Data | [View Solution](002%20Medium/2150.%20Customers%20Who%20Purchased%20The%20Same%20Product/README.md) |
| `2160` | **Oregon's Prior Month's Sales** | 🟢 `Easy` | Tech Industry | Joins & Relational Data | [View Solution](001%20Easy/2160.%20Oregon%20S%20Prior%20Month%20S%20Sales/README.md) |
| `2163` | **Sorting Movies By Duration Time** | 🟡 `Medium` | Netflix | Date & Time Analytics | [View Solution](002%20Medium/2163.%20Sorting%20Movies%20By%20Duration%20Time/README.md) |
| `9610` | **Find Students At Median Writing** | 🟡 `Medium` | Tech Industry | Date & Time Analytics | [View Solution](002%20Medium/9610.%20Find%20Students%20At%20Median%20Writing/README.md) |
| `9613` | **Find The Date With The Highest Opening Stock Price** | 🟡 `Medium` | Tech Industry | Aggregations & Grouping | [View Solution](002%20Medium/9613.%20Find%20The%20Date%20With%20The%20Highest%20Opening%20Stock%20Price/README.md) |
| `9614` | **Find The Average Difference Between Booking And Check-in Dates** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/9614.%20Find%20The%20Average%20Difference%20Between%20Booking%20And%20Ch/README.md) |
| `9615` | **Solo Apartment Search** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/9615.%20Solo%20Apartment%20Search/README.md) |
| `9624` | **Accommodates-to-bed Ratio** | 🔴 `Hard` | Airbnb | Date & Time Analytics | [View Solution](003%20Hard/9624.%20Accommodates%20To%20Bed%20Ratio/README.md) |
| `9628` | **Reviews Bins On Reviews Number** | 🔴 `Hard` | Airbnb | Date & Time Analytics | [View Solution](003%20Hard/9628.%20Reviews%20Bins%20On%20Reviews%20Number/README.md) |
| `9632` | **Host Popularity Rental Prices** | 🟡 `Medium` | Airbnb | Aggregations & Grouping | [View Solution](002%20Medium/9632.%20Host%20Popularity%20Rental%20Prices/README.md) |
| `9633` | **City With Most Amenities** | 🔴 `Hard` | Airbnb | Aggregations & Grouping | [View Solution](003%20Hard/9633.%20City%20With%20Most%20Amenities/README.md) |
| `9636` | **Cheapest Neighborhoods With Real Beds And Internet** | 🔴 `Hard` | Airbnb | Filtering & Conditional Logic | [View Solution](003%20Hard/9636.%20Cheapest%20Neighborhoods%20With%20Real%20Beds%20And%20Internet/README.md) |
| `9642` | **Find The Number Of Unique Properties** | 🔴 `Hard` | Airbnb | Data Transformation & Analytics | [View Solution](003%20Hard/9642.%20Find%20The%20Number%20Of%20Unique%20Properties/README.md) |
| `9650` | **Top 10 Songs 2010** | 🟡 `Medium` | Tech Industry | Date & Time Analytics | [View Solution](002%20Medium/9650.%20Top%2010%20Songs%202010/README.md) |
| `9653` | **Macbookpro User Event Count** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/9653.%20Macbookpro%20User%20Event%20Count/README.md) |
| `9669` | **Count The Number Of Speakers Per Each Language** | 🟢 `Easy` | Tech Industry | Joins & Relational Data | [View Solution](001%20Easy/9669.%20Count%20The%20Number%20Of%20Speakers%20Per%20Each%20Language/README.md) |
| `9672` | **Count The Unique Origin Airports** | 🟢 `Easy` | Tech Industry | Data Transformation & Analytics | [View Solution](001%20Easy/9672.%20Count%20The%20Unique%20Origin%20Airports/README.md) |
| `9680` | **Most Profitable Companies** | 🔴 `Hard` | Tech Industry | Data Transformation & Analytics | [View Solution](003%20Hard/9680.%20Most%20Profitable%20Companies/README.md) |
| `9712` | **Find The First And Last Times The Maximum Score Was Awarded** | 🟡 `Medium` | Tech Industry | Aggregations & Grouping | [View Solution](002%20Medium/9712.%20Find%20The%20First%20And%20Last%20Times%20The%20Maximum%20Score%20Wa/README.md) |
| `9762` | **Find The Day Of The Week That Most People Check In** | 🟡 `Medium` | Tech Industry | Aggregations & Grouping | [View Solution](002%20Medium/9762.%20Find%20The%20Day%20Of%20The%20Week%20That%20Most%20People%20Check%20In/README.md) |
| `9781` | **Processed Ticket Rate By Type** | 🟡 `Medium` | Meta / Facebook | Joins & Relational Data | [View Solution](002%20Medium/9781.%20Processed%20Ticket%20Rate%20By%20Type/README.md) |
| `9782` | **Customer Revenue In March** | 🟡 `Medium` | Tech Industry | Aggregations & Grouping | [View Solution](002%20Medium/9782.%20Customer%20Revenue%20In%20March/README.md) |
| `9791` | **Views Per Keyword** | 🔴 `Hard` | Meta / Facebook | Data Transformation & Analytics | [View Solution](003%20Hard/9791.%20Views%20Per%20Keyword/README.md) |
| `9794` | **Words With Two Vowels** | 🔴 `Hard` | Google | Data Transformation & Analytics | [View Solution](003%20Hard/9794.%20Words%20With%20Two%20Vowels/README.md) |
| `9814` | **Counting Instances In Text** | 🔴 `Hard` | Google | Aggregations & Grouping | [View Solution](003%20Hard/9814.%20Counting%20Instances%20In%20Text/README.md) |
| `9817` | **Count Occurrences Of Words In Drafts** | 🟡 `Medium` | Google | Date & Time Analytics | [View Solution](002%20Medium/9817.%20Count%20Occurrences%20Of%20Words%20In%20Drafts/README.md) |
| `9818` | **File Contents Shuffle** | 🔴 `Hard` | Google | Data Transformation & Analytics | [View Solution](003%20Hard/9818.%20File%20Contents%20Shuffle/README.md) |
| `9823` | **Common Letters** | 🔴 `Hard` | Google | Data Transformation & Analytics | [View Solution](003%20Hard/9823.%20Common%20Letters/README.md) |
| `9845` | **April Admin Employees** | 🟢 `Easy` | Tech Industry | Joins & Relational Data | [View Solution](001%20Easy/9845.%20April%20Admin%20Employees/README.md) |
| `9847` | **Workers By Department Since April** | 🟢 `Easy` | Tech Industry | Joins & Relational Data | [View Solution](001%20Easy/9847.%20Workers%20By%20Department%20Since%20April/README.md) |
| `9870` | **Highest Salary** | 🟡 `Medium` | Tech Industry | Aggregations & Grouping | [View Solution](002%20Medium/9870.%20Highest%20Salary/README.md) |
| `9881` | **Titanic Survivors And Non-survivors** | 🟡 `Medium` | Tech Industry | Joins & Relational Data | [View Solution](002%20Medium/9881.%20Titanic%20Survivors%20And%20Non%20Survivors/README.md) |
| `9892` | **Second Highest Salary** | 🟡 `Medium` | Tech Industry | Window Functions & Ranking | [View Solution](002%20Medium/9892.%20Second%20Highest%20Salary/README.md) |
| `9895` | **Duplicate Emails** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/9895.%20Duplicate%20Emails/README.md) |
| `9897` | **Highest Salary In Department** | 🔴 `Hard` | Tech Industry | Joins & Relational Data | [View Solution](003%20Hard/9897.%20Highest%20Salary%20In%20Department/README.md) |
| `9900` | **Median Salary** | 🔴 `Hard` | Tech Industry | Data Transformation & Analytics | [View Solution](003%20Hard/9900.%20Median%20Salary/README.md) |
| `9905` | **Highest Target Under Manager** | 🟢 `Easy` | Salesforce | Aggregations & Grouping | [View Solution](001%20Easy/9905.%20Highest%20Target%20Under%20Manager/README.md) |
| `9908` | **Customer Orders And Details** | 🔴 `Hard` | Tech Industry | Data Transformation & Analytics | [View Solution](003%20Hard/9908.%20Customer%20Orders%20And%20Details/README.md) |
| `9909` | **Highest Number Of Orders** | 🟡 `Medium` | Tech Industry | Joins & Relational Data | [View Solution](002%20Medium/9909.%20Highest%20Number%20Of%20Orders/README.md) |
| `9913` | **Order Details** | 🟢 `Easy` | Tech Industry | Joins & Relational Data | [View Solution](001%20Easy/9913.%20Order%20Details/README.md) |
| `9915` | **Highest Cost Orders** | 🟢 `Easy` | Tech Industry | Joins & Relational Data | [View Solution](001%20Easy/9915.%20Highest%20Cost%20Orders/README.md) |
| `9924` | **Email Preference Missing** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/9924.%20Email%20Preference%20Missing/README.md) |
| `9942` | **Largest Olympics** | 🔴 `Hard` | ESPN | Aggregations & Grouping | [View Solution](003%20Hard/9942.%20Largest%20Olympics/README.md) |
| `10004` | **Find All Lyft Rides Which Happened On Rainy Days Before Noon** | 🟢 `Easy` | Lyft | Date & Time Analytics | [View Solution](001%20Easy/10004.%20Find%20All%20Lyft%20Rides%20Which%20Happened%20On%20Rainy%20Days%20B/README.md) |
| `10005` | **Hour Of Highest Gas Expense** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/10005.%20Hour%20Of%20Highest%20Gas%20Expense/README.md) |
| `10006` | **Find The Averag Distance Traveled In Each Hour** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/10006.%20Find%20The%20Averag%20Distance%20Traveled%20In%20Each%20Hour/README.md) |
| `10026` | **Aroma-based Winery Search.** | 🔴 `Hard` | Tech Industry | Aggregations & Grouping | [View Solution](003%20Hard/10026.%20Aroma%20Based%20Winery%20Search/README.md) |
| `10042` | **Top 3 Wineries In The World** | 🔴 `Hard` | Tech Industry | String & Text Processing | [View Solution](003%20Hard/10042.%20Top%203%20Wineries%20In%20The%20World/README.md) |
| `10046` | **Top 5 States With 5 Star Businesses** | 🔴 `Hard` | Meta / Facebook | Window Functions & Ranking | [View Solution](003%20Hard/10046.%20Top%205%20States%20With%205%20Star%20Businesses/README.md) |
| `10049` | **Reviews Of Categories** | 🟡 `Medium` | Meta / Facebook | Aggregations & Grouping | [View Solution](002%20Medium/10049.%20Reviews%20Of%20Categories/README.md) |
| `10060` | **Top Cool Votes** | 🟡 `Medium` | Yelp | Data Transformation & Analytics | [View Solution](002%20Medium/10060.%20Top%20Cool%20Votes/README.md) |
| `10061` | **Popularity Of Hack** | 🟢 `Easy` | Meta / Facebook | Date & Time Analytics | [View Solution](001%20Easy/10061.%20Popularity%20Of%20Hack/README.md) |
| `10065` | **Find Whether The Number Of Seniors Works At Meta Facebook** | 🟡 `Medium` | Meta / Facebook | Joins & Relational Data | [View Solution](002%20Medium/10065.%20Find%20Whether%20The%20Number%20Of%20Seniors%20Works%20At%20Meta%20F/README.md) |
| `10068` | **User Email Labels** | 🟡 `Medium` | Google | Data Transformation & Analytics | [View Solution](002%20Medium/10068.%20User%20Email%20Labels/README.md) |
| `10073` | **Favorite Host Nationality** | 🟡 `Medium` | Airbnb | Data Transformation & Analytics | [View Solution](002%20Medium/10073.%20Favorite%20Host%20Nationality/README.md) |
| `10077` | **Income By Title And Gender** | 🟡 `Medium` | Salesforce | Joins & Relational Data | [View Solution](002%20Medium/10077.%20Income%20By%20Title%20And%20Gender/README.md) |
| `10078` | **Matching Similar Hosts And Guests** | 🟡 `Medium` | Airbnb | Joins & Relational Data | [View Solution](002%20Medium/10078.%20Matching%20Similar%20Hosts%20And%20Guests/README.md) |
| `10087` | **Find All Posts Which Were Reacted To With A Heart** | 🟡 `Medium` | Meta / Facebook | Joins & Relational Data | [View Solution](002%20Medium/10087.%20Find%20All%20Posts%20Which%20Were%20Reacted%20To%20With%20A%20Heart/README.md) |
| `10090` | **Find The Percentage Of Shipable Orders** | 🟡 `Medium` | City of Los Angeles | Window Functions & Ranking | [View Solution](002%20Medium/10090.%20Find%20The%20Percentage%20Of%20Shipable%20Orders/README.md) |
| `10128` | **Abigail Breslin Nominations** | 🟢 `Easy` | Tech Industry | Date & Time Analytics | [View Solution](001%20Easy/10128.%20Abigail%20Breslin%20Nominations/README.md) |
| `10134` | **Spam Posts** | 🟡 `Medium` | Meta / Facebook | Data Transformation & Analytics | [View Solution](002%20Medium/10134.%20Spam%20Posts/README.md) |
| `10142` | **No Order Customers** | 🟡 `Medium` | City of Los Angeles | Joins & Relational Data | [View Solution](002%20Medium/10142.%20No%20Order%20Customers/README.md) |
| `10148` | **Find The Top 5 Cities With The Most 5 Star Businesses** | 🔴 `Hard` | Tech Industry | Window Functions & Ranking | [View Solution](003%20Hard/10148.%20Find%20The%20Top%205%20Cities%20With%20The%20Most%205%20Star%20Busines/README.md) |
| `10159` | **Ranking Most Active Guests** | 🟡 `Medium` | Airbnb | Window Functions & Ranking | [View Solution](002%20Medium/10159.%20Ranking%20Most%20Active%20Guests/README.md) |
| `10161` | **Ranking Hosts By Beds** | 🟡 `Medium` | Tech Industry | Window Functions & Ranking | [View Solution](002%20Medium/10161.%20Ranking%20Hosts%20By%20Beds/README.md) |
| `10164` | **Total Adwords Earnings** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/10164.%20Total%20Adwords%20Earnings/README.md) |
| `10167` | **Total Number Of Housing Units** | 🟢 `Easy` | Tech Industry | Date & Time Analytics | [View Solution](001%20Easy/10167.%20Total%20Number%20Of%20Housing%20Units/README.md) |
| `10170` | **Gende With Most Doctor Appointments** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/10170.%20Gende%20With%20Most%20Doctor%20Appointments/README.md) |
| `10171` | **Find The Genre Of The Person With The Most Number Of Oscar Winnings** | 🔴 `Hard` | Netflix | Joins & Relational Data | [View Solution](003%20Hard/10171.%20Find%20The%20Genre%20Of%20The%20Person%20With%20The%20Most%20Number/README.md) |
| `10172` | **Best Selling Item** | 🔴 `Hard` | Tech Industry | Joins & Relational Data | [View Solution](003%20Hard/10172.%20Best%20Selling%20Item/README.md) |
| `10176` | **Bikes Last Used** | 🟢 `Easy` | Tech Industry | Aggregations & Grouping | [View Solution](001%20Easy/10176.%20Bikes%20Last%20Used/README.md) |
| `10182` | **Number Of Streets Per Zip Code** | 🟡 `Medium` | Salesforce | Aggregations & Grouping | [View Solution](002%20Medium/10182.%20Number%20Of%20Streets%20Per%20Zip%20Code/README.md) |
| `10183` | **Total Cost Of Orders** | 🟢 `Easy` | Tech Industry | Joins & Relational Data | [View Solution](001%20Easy/10183.%20Total%20Cost%20Of%20Orders/README.md) |
| `10283` | **Find The Top-ranked Songs For The Past 30 Years.** | 🟡 `Medium` | Tech Industry | Date & Time Analytics | [View Solution](002%20Medium/10283.%20Find%20The%20Top%20Ranked%20Songs%20For%20The%20Past%2030%20Years/README.md) |
| `10284` | **Popularity Percentage** | 🔴 `Hard` | Meta / Facebook | Aggregations & Grouping | [View Solution](003%20Hard/10284.%20Popularity%20Percentage/README.md) |
| `10285` | **Acceptance Rate By Date** | 🟡 `Medium` | Meta / Facebook | Joins & Relational Data | [View Solution](002%20Medium/10285.%20Acceptance%20Rate%20By%20Date/README.md) |
| `10295` | **Most Active Users On Messenger** | 🔴 `Hard` | Meta / Facebook | Data Transformation & Analytics | [View Solution](003%20Hard/10295.%20Most%20Active%20Users%20On%20Messenger/README.md) |
| `10296` | **Meta/facebook Accounts** | 🟡 `Medium` | Meta / Facebook | Aggregations & Grouping | [View Solution](002%20Medium/10296.%20Meta%20Facebook%20Accounts/README.md) |
| `10297` | **Comments Distribution** | 🔴 `Hard` | Meta / Facebook | Joins & Relational Data | [View Solution](003%20Hard/10297.%20Comments%20Distribution/README.md) |
| `10299` | **Finding Updated Records** | 🟢 `Easy` | Microsoft | Window Functions & Ranking | [View Solution](001%20Easy/10299.%20Finding%20Updated%20Records/README.md) |
| `10300` | **Premium Vs Freemium** | 🟡 `Medium` | Microsoft | Joins & Relational Data | [View Solution](002%20Medium/10300.%20Premium%20Vs%20Freemium/README.md) |
| `10301` | **Expensive Projects** | 🔴 `Hard` | Microsoft | Data Transformation & Analytics | [View Solution](003%20Hard/10301.%20Expensive%20Projects/README.md) |
| `10302` | **Distance Per Dollar** | 🔴 `Hard` | Uber | Date & Time Analytics | [View Solution](003%20Hard/10302.%20Distance%20Per%20Dollar/README.md) |
| `10303` | **Top Percentile Fraud** | 🔴 `Hard` | Tech Industry | Window Functions & Ranking | [View Solution](003%20Hard/10303.%20Top%20Percentile%20Fraud/README.md) |
| `10304` | **Risky Projects** | 🔴 `Hard` | LinkedIn | Data Transformation & Analytics | [View Solution](003%20Hard/10304.%20Risky%20Projects/README.md) |
| `10308` | **Salaries Differences** | 🟢 `Easy` | Tech Industry | Joins & Relational Data | [View Solution](001%20Easy/10308.%20Salaries%20Differences/README.md) |
| `10310` | **Class Performance** | 🔴 `Hard` | Tech Industry | Data Transformation & Analytics | [View Solution](003%20Hard/10310.%20Class%20Performance/README.md) |
| `10315` | **Cities With The Most Expensive Homes** | 🟡 `Medium` | Tech Industry | Filtering & Conditional Logic | [View Solution](002%20Medium/10315.%20Cities%20With%20The%20Most%20Expensive%20Homes/README.md) |
| `10318` | **New Products** | 🟡 `Medium` | Tech Industry | Joins & Relational Data | [View Solution](002%20Medium/10318.%20New%20Products/README.md) |
| `10319` | **Monthly Percentage Difference** | 🔴 `Hard` | Salesforce | Window Functions & Ranking | [View Solution](003%20Hard/10319.%20Monthly%20Percentage%20Difference/README.md) |
| `10322` | **Finding User Purchases** | 🟡 `Medium` | Amazon | Window Functions & Ranking | [View Solution](002%20Medium/10322.%20Finding%20User%20Purchases/README.md) |
| `10324` | **Distances Traveled** | 🔴 `Hard` | Lyft | Data Transformation & Analytics | [View Solution](003%20Hard/10324.%20Distances%20Traveled/README.md) |
| `10351` | **Activity Rank** | 🟡 `Medium` | Google | Window Functions & Ranking | [View Solution](002%20Medium/10351.%20Activity%20Rank/README.md) |
| `10352` | **Users By Average Session Time** | 🔴 `Hard` | Meta / Facebook | Window Functions & Ranking | [View Solution](003%20Hard/10352.%20Users%20By%20Average%20Session%20Time/README.md) |
| `10353` | **Workers With The Highest Salaries** | 🟢 `Easy` | Tech Industry | Joins & Relational Data | [View Solution](001%20Easy/10353.%20Workers%20With%20The%20Highest%20Salaries/README.md) |
| `10354` | **Most Profitable Companies** | 🔴 `Hard` | Tech Industry | Data Transformation & Analytics | [View Solution](003%20Hard/10354.%20Most%20Profitable%20Companies/README.md) |
| `10548` | **Top Actor Ratings By Genre** | 🔴 `Hard` | Meta / Facebook | Window Functions & Ranking | [View Solution](003%20Hard/10548.%20Top%20Actor%20Ratings%20By%20Genre/README.md) |
| `10553` | **Finding Purchases** | 🟡 `Medium` | Amazon | Window Functions & Ranking | [View Solution](002%20Medium/10553.%20Finding%20Purchases/README.md) |

---

## 💡 PySpark Interview Quick Reference Cheat-Sheet

### 1. Essential Boilerplate Imports
```python
import pyspark
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window

spark = SparkSession.builder.appName("StrataScratchPractice").getOrCreate()
```

### 2. Window Functions Template
```python
# Ranking top record per group
window_spec = Window.partitionBy("department_id").orderBy(F.col("salary").desc())

top_earners = df.withColumn("rank", F.dense_rank().over(window_spec)) \
                .filter(F.col("rank") == 1)

# Lead & Lag (consecutive days or changes)
lead_lag_spec = Window.partitionBy("user_id").orderBy("event_date")

df_diff = df.withColumn("prev_date", F.lag("event_date", 1).over(lead_lag_spec)) \
            .withColumn("day_gap", F.datediff(F.col("event_date"), F.col("prev_date")))
```

### 3. Conditional Aggregations
```python
# Pivot-free department comparison
df_dept_max = df.agg(
    F.max(F.when(F.col("department") == "marketing", F.col("salary"))).alias("mkt_max"),
    F.max(F.when(F.col("department") == "engineering", F.col("salary"))).alias("eng_max")
).select(
    F.abs(F.col("mkt_max") - F.col("eng_max")).alias("salary_difference")
)
```

### 4. Efficient Broadcast Joins
```python
# Broadcast smaller lookup table to avoid shuffle
result_df = large_df.join(F.broadcast(small_dim_df), on="store_id", how="left")
```

### 5. Final Output Conversion
```python
# StrataScratch platform grader checks against Pandas DataFrames
result_pandas_df = result_df.toPandas()
```
