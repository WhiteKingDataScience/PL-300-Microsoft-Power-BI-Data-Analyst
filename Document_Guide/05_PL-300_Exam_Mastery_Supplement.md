# 🚀 PL-300 EXAM MASTERY — Tài Liệu Bổ Sung Chuyên Sâu
> **Tác giả**: Expert BI Consultant (Microsoft MVP Perspective)  
> **Ngày tạo**: 2026  
> **Mục đích**: Bổ sung các chủ đề nâng cao, scenario thực tế, và mock exam hoàn chỉnh để đạt 90%+ điểm thi PL-300

---

# MỤC LỤC

1. [Power BI Copilot & AI Features (2025 Updates)](#1-power-bi-copilot--ai-features-2025-updates)
2. [Advanced DAX Patterns](#2-advanced-dax-patterns)
3. [Visual Selection Master Class](#3-visual-selection-master-class)
4. [Deployment Pipelines & ALM](#4-deployment-pipelines--alm)
5. [Fabric Integration & Dataflows Gen2](#5-fabric-integration--dataflows-gen2)
6. [Real-World Scenario Case Studies](#6-real-world-scenario-case-studies)
7. [Full Mock Exam (60 Questions)](#7-full-mock-exam-60-questions)
8. [Last-Minute Review Checklist](#8-last-minute-review-checklist)

---

# 1. POWER BI COPILOT & AI FEATURES (2025 UPDATES)

## 🔥 Tại sao chủ đề này QUAN TRỌNG?

Microsoft đang tích hợp AI sâu vào Power BI từ 2024-2025. Trong kỳ thi PL-300 hiện tại, bạn có thể gặp **3-5 câu hỏi** về Copilot và AI features. Đây là chủ đề MỚI nên nhiều thí sinh bỏ qua.

## 1.1 Copilot trong Power BI Desktop

### Các tính năng Copilot chính:

| Tính năng | Mô tả | Use Case |
|-----------|-------|----------|
| **Create Report Page** | Tạo trang report hoàn chỉnh bằng lệnh text | "Create a sales overview page with revenue by region and trend" |
| **Generate DAX Measures** | Viết DAX từ mô tả tự nhiên | "Create a measure for YoY growth percentage" |
| **Summarize Semantic Model** | Tóm tắt model data cho người dùng | Tự động tạo documentation |
| **Create Narrative Visual** | Viết insights dạng văn bản | Smart narrative với ngôn ngữ tự nhiên |
| **Format Suggestions** | Đề xuất formatting cho visuals | Color themes, layout optimization |

### 💡 Ví dụ thực tế:

```
User prompt: "Show me monthly revenue trends with comparison to last year"

Copilot sẽ:
1. Tạo Line chart với Revenue theo Month
2. Thêm measure: Revenue LY = CALCULATE([Revenue], SAMEPERIODLASTYEAR('Date'[Date]))
3. Thêm tooltip so sánh YoY %
4. Áp dụng theme màu phù hợp
```

### ⚠️ Lưu ý quan trọng cho thi:

- **Copilot chỉ hoạt động với dữ liệu đã được load vào model** (không thể query trực tiếp source)
- **Cần Premium/Fabric capacity** để dùng Copilot trong production
- **Copilot không thay thế hiểu biết DAX** — bạn vẫn phải review và validate measures tạo ra
- **Ngôn ngữ hỗ trợ**: English, French, German, Spanish, Japanese, Korean (tiếng Việt CHƯA hỗ trợ)

## 1.2 AI Visuals — Phân Biệt Rõ

| Visual | Mục đích | Khi nào dùng |
|--------|----------|--------------|
| **Key Influencers** | Tìm yếu tố ảnh hưởng đến metric | "What makes customer satisfaction high?" |
| **Decomposition Tree** | Phân tích root cause theo hierarchy | Drill down vào nguyên nhân biến động |
| **Q&A Visual** | Query data bằng ngôn ngữ tự nhiên | User tự hỏi "Revenue last quarter?" |
| **Smart Narrative** | Tạo summary text tự động | Dashboard executive summary |
| **Anomaly Detection** | Phát hiện bất thường trong time series | Monitoring KPIs |

### 🔍 Key Influencers vs Decomposition Tree:

| | Key Influencers | Decomposition Tree |
|-|-----------------|-------------------|
| **Mục đích** | Tìm factors ảnh hưởng | Phân tích breakdown theo dimensions |
| **Output** | List of influencers với scores | Interactive tree visualization |
| **AI Split** | Tự động tìm top influencer | Tự động chọn dimension giải thích nhiều nhất |
| **Use case** | "Why did sales drop?" | "Break down sales by region → product → salesperson" |

### 📝 Câu hỏi thi mẫu:

**Q**: Bạn muốn phân tích nguyên nhân khiến Customer Churn tăng cao trong quý này. Bạn muốn tự do drill down theo thứ tự các dimensions khác nhau (Region, Product, Sales Rep). Visual nào PHÙ HỢP NHẤT?

A. Key Influencers  
B. Decomposition Tree ✅  
C. Smart Narrative  
D. Q&A Visual  

**Giải thích**: Decomposition Tree cho phép user chọn thứ tự drill down linh hoạt, trong khi Key Influencers chỉ rank factors theo statistical impact.

---

# 2. ADVANCED DAX PATTERNS

## 2.1 SWITCH(TRUE(), ...) Pattern

### Vấn đề với IF lồng nhau:

```dax
// ❌ Cách viết dài dòng, khó maintain
Sales Category = 
IF([Total Sales] > 1000000, "Platinum",
IF([Total Sales] > 500000, "Gold",
IF([Total Sales] > 100000, "Silver", "Bronze")))
```

### ✅ Giải pháp: SWITCH(TRUE(), ...)

```dax
Sales Category = 
SWITCH(TRUE(),
    [Total Sales] > 1000000, "Platinum",
    [Total Sales] > 500000, "Gold",
    [Total Sales] > 100000, "Silver",
    "Bronze"  // Default value
)
```

### Ưu điểm:
- ✅ Dễ đọc hơn
- ✅ Dễ maintain (thêm condition mới chỉ cần insert line)
- ✅ Performance tốt hơn IF lồng nhau trong một số trường hợp

### 💡 Use cases:
- Dynamic segmentation
- Conditional formatting rules
- Custom grouping logic

---

## 2.2 HASONEVALUE() vs SELECTEDVALUE()

### HASONEVALUE():

```dax
// Kiểm tra xem có ĐÚNG MỘT giá trị được filter không
Has Single Product = HASONEVALUE(Products[ProductName])
// Returns: TRUE hoặc FALSE
```

### SELECTEDVALUE():

```dax
// Lấy giá trị được chọn, hoặc default value nếu có nhiều/no value
Selected Product = SELECTEDVALUE(Products[ProductName], "All Products")
// Returns: Giá trị cụ thể hoặc "All Products"
```

### 💡 Pattern kết hợp:

```dax
Dynamic Title = 
"Sales Report for " & 
SELECTEDVALUE(Products[Category], "All Categories") &
" in " &
SELECTEDVALUE('Date'[Year], "All Years")
```

### ⚠️ Trap Question:

**Q**: Bạn muốn hiển thị tên sản phẩm trong card visual. Khi user chọn nhiều sản phẩm, bạn muốn hiển thị "Multiple Products Selected". Measure nào ĐÚNG?

A. `SELECTEDVALUE(Products[Name])` ❌ (chỉ trả về BLANK nếu nhiều giá trị)  
B. `HASONEVALUE(Products[Name])` ❌ (trả về TRUE/FALSE, không phải tên)  
C. `IF(HASONEVALUE(Products[Name]), SELECTEDVALUE(Products[Name]), "Multiple Products Selected")` ✅  
D. `VALUES(Products[Name])` ❌ (trả về table, không phải scalar)

---

## 2.3 ALLSELECTED() — Context Awareness

### So sánh ALL vs ALLEXCEPT vs ALLSELECTED:

```dax
// ALL: Bỏ qua TẤT CẢ filters
% of Grand Total = DIVIDE([Sales], CALCULATE([Sales], ALL(Sales)))

// ALLEXCEPT: Bỏ qua filters trừ columns được chỉ định
% of Category Total = DIVIDE([Sales], CALCULATE([Sales], ALLEXCEPT(Products, Products[Category])))

// ALLSELECTED: Tôn trọng external filters (từ slicers/report), bỏ qua internal filters (trong visual)
% of Visible Total = DIVIDE([Sales], CALCULATE([Sales], ALLSELECTED(Sales)))
```

### 💡 Use case thực tế:

```dax
// Rank trong phạm vi slicer selection (KHÔNG phải toàn bộ data)
Rank Within Selection = 
RANKX(
    ALLSELECTED(Products[ProductName]),
    [Total Sales],
    ,DESC
)
```

---

## 2.4 Time Intelligence Nâng Cao

### Fiscal Year Handling:

```dax
// Nếu fiscal year bắt đầu từ tháng 7
Fiscal Year = YEAR('Date'[Date]) + IF(MONTH('Date'[Date]) >= 7, 1, 0)

// Fiscal YTD
Fiscal YTD Sales = 
CALCULATE(
    [Total Sales],
    DATESYTD('Date'[Date], "6/30")  // Fiscal year ends June 30
)
```

### Custom Period Comparison:

```dax
// So sánh 3 tháng gần nhất với 3 tháng trước đó
Last 3 Months Sales = 
CALCULATE([Total Sales], DATESINPERIOD('Date'[Date], MAX('Date'[Date]), -3, MONTH))

Previous 3 Months Sales = 
CALCULATE(
    [Total Sales],
    DATESINPERIOD('Date'[Date], EOMONTH(MAX('Date'[Date]), -3), -3, MONTH)
)

Growth = DIVIDE([Last 3 Months Sales] - [Previous 3 Months Sales], [Previous 3 Months Sales])
```

---

# 3. VISUAL SELECTION MASTER CLASS

## 3.1 Bảng Decision Tree Chọn Visual

```mermaid
graph TD
    A[Mục đích?] -->|So sánh categories| B[Số lượng categories?]
    A -->|Xu hướng thời gian| C[Line Chart]
    A -->|Tỷ lệ/Phần trăm| D[Pie/Donut Chart]
    A -->|Phân phối| E[Histogram/Box Plot]
    A -->|Mối quan hệ| F[Scatter Chart]
    
    B -->|Ít <10| G[Column Chart]
    B -->|Nhiều ≥10| H[Bar Chart]
    B -->|Tên dài| H
```

## 3.2 Combo Charts — Hay Bị Hỏi Trong Thi

### Line and Stacked Column Chart:

| Trục | Measure type | Ví dụ |
|------|-------------|-------|
| **Column (Primary Y)** | Absolute values | Revenue, Units Sold |
| **Line (Secondary Y)** | Ratios/Percentages | Profit Margin %, Growth % |

### 💡 Use case:

```
Scenario: CEO muốn xem Revenue (cột) và Profit Margin % (đường) trên cùng 1 chart
→ Dùng Line and Stacked Column Chart
```

### ⚠️ Lưu ý:
- Không dùng cho 2 measures cùng đơn vị (ví dụ: Revenue và Cost) → dễ nhầm lẫn
- Luôn label rõ trục trái/phải

## 3.3 Small Multiples — Trend 2024-2025

### What is Small Multiples?

Là tính năng chia 1 visual thành nhiều panels nhỏ theo category, giúp so sánh patterns giữa các groups.

### Khi nào dùng:

✅ **NÊN dùng** khi:
- So sánh trends across categories (Region, Product Line)
- Có 3-10 categories cần so sánh
- Muốn giữ cùng scale để fair comparison

❌ **KHÔNG nên** khi:
- Chỉ có 1-2 categories (dùng Legend là đủ)
- Quá nhiều categories (>15) → rối mắt
- Cần exact values (dùng Table tốt hơn)

### 💡 Setup:

```
1. Tạo Line chart với Revenue theo Month
2. Drag Region vào "Small Multiples" field well
3. Adjust spacing và sync axes nếu cần
```

---

# 4. DEPLOYMENT PIPELINES & ALM

## 4.1 Application Lifecycle Management (ALM)

### 3 Environment Pattern:

```
Development → Test → Production
     ↓           ↓          ↓
   Dev PBIX   Test PBIX   Prod PBIX
   Workspace  Workspace   Workspace
```

## 4.2 Deployment Pipelines

### Yêu cầu:
- **Premium capacity** (P SKU) HOẶC **Fabric capacity** (F SKU)
- Không available cho Pro license thông thường

### Pipeline Stages:

| Stage | Mục đích | Access |
|-------|----------|--------|
| **Development** | Tạo và test content | Developers only |
| **Test** | UAT, validation | QA team + Business users |
| **Production** | Live content | End users (via App) |

### 💡 Quy trình deploy:

```
1. Develop trong Dev workspace
2. Deploy sang Test stage (Pipeline → Deploy)
3. Test & Validate trong Test
4. Deploy sang Production stage
5. Publish App từ Production workspace
```

### ⚠️ Trap Question:

**Q**: Công ty bạn có Pro licenses nhưng KHÔNG có Premium capacity. Bạn muốn implement deployment pipelines. Giải pháp nào KHẢ THI?

A. Upgrade tất cả users lên Premium Per User ❌ (PPU không support pipelines)  
B. Dùng Git integration với Azure DevOps ❌ (chỉ cho dataset source control)  
C. Tạo 3 workspaces riêng và copy PBIX thủ công ✅ (giải pháp duy nhất với Pro)  
D. Purchase Premium capacity ✅ (yêu cầu bắt buộc cho pipelines)  

**Đáp án đúng**: C hoặc D tùy ngữ cảnh câu hỏi (nếu hỏi "without additional cost" → C)

---

# 5. FABRIC INTEGRATION & DATAFLOWS GEN2

## 5.1 Microsoft Fabric Overview

### Fabric Components liên quan Power BI:

| Component | Mô tả | Liên quan PL-300 |
|-----------|-------|-----------------|
| **OneLake** | Data lake thống nhất | DirectLake mode |
| **Dataflows Gen2** | ETL trong cloud | Power Query online |
| **Warehouse** | SQL-based analytics | Alternative dataset |
| **Lakehouse** | Delta Parquet storage | DirectLake source |
| **Notebooks** | Python/Spark code | Advanced transformations |

## 5.2 DirectLake Mode — Deep Dive

### So sánh 3 modes:

| Feature | Import | DirectQuery | DirectLake |
|---------|--------|-------------|------------|
| **Data Location** | In-memory PBIX | Source database | OneLake (Parquet) |
| **Refresh Required** | Yes (scheduled) | No (real-time) | No (auto-sync) |
| **Performance** | Fastest | Slower | Near Import speed |
| **Data Size Limit** | Model size limit | Source limit | Lakehouse limit |
| **License** | Pro/Premium | Pro/Premium | **Fabric required** |

### ⚠️ Trap Question Kinh Điển:

**Q**: Công ty bạn có SQL Server on-premises. Bạn muốn dùng DirectLake mode để tránh refresh. Điều này có khả thi không?

A. Có, nếu cài Gateway ❌  
B. Có, với Premium capacity ❌  
C. Không, DirectLake chỉ dành cho Microsoft Fabric/OneLake ✅  
D. Không, DirectLake chỉ cho Excel files ❌  

**Đáp án**: C — DirectLake ONLY works with Fabric OneLake, KHÔNG áp dụng cho SQL Server on-prem.

## 5.3 Dataflows Gen2 vs Classic Dataflows

| Feature | Classic Dataflows | Dataflows Gen2 |
|---------|------------------|----------------|
| **Platform** | Power BI Service | Microsoft Fabric |
| **Storage** | Azure Data Lake Storage | OneLake |
| **Compute Engine** | Azure Data Factory | Fabric Spark |
| **Output Format** | Common Data Model | Delta Parquet |
| **Integration** | Power BI datasets | Fabric items (Lakehouse, Warehouse) |

### Khi nào dùng Dataflows:

✅ **NÊN dùng** khi:
- Multiple reports cần cùng data transformation
- Want to centralize ETL logic
- Complex transformations cần reusable

❌ **KHÔNG cần** khi:
- Chỉ 1 report sử dụng
- Simple transformations (làm trong Power Query là đủ)
- Real-time data requirement

---

# 6. REAL-WORLD SCENARIO CASE STUDIES

## Case Study 1: Retail Chain Analytics

### Background:
Chuỗi bán lẻ 50 cửa hàng, cần report cho:
- HQ: Consolidated view all stores
- Regional Managers: Only their region
- Store Managers: Only their store

### Solution Design:

```
1. Data Model:
   - FactSales (Transaction data)
   - DimStore (StoreID, StoreName, Region, Manager)
   - DimDate
   - DimProduct

2. Security:
   - Dynamic RLS với bảng UserStoreAccess
   - Filter: [StoreID] IN (SELECT StoreID FROM UserStoreAccess WHERE Email = USERPRINCIPALNAME())

3. Distribution:
   - App với 3 audiences: HQ, Regional, Store
   - Each audience sees different pages/filtered data
```

### 📝 Câu hỏi thi liên quan:

**Q**: Store Manager complaint rằng họ thấy data của store khác trong report. Nguyên nhân CÓ THỂ NHẤT là gì?

A. RLS role không được publish ❌ (RLS tự động publish cùng PBIX)  
B. Store Manager có role Contributor trong workspace ✅ (Contributor bypass RLS)  
C. Data chưa refresh ❌  
D. Slicer settings sai ❌  

**Đáp án**: B — Admin/Member/Contributor bypass RLS, chỉ Viewers bị enforce RLS.

---

## Case Study 2: Financial Reporting với Fiscal Year

### Requirements:
- Fiscal year starts April 1
- Need YTD, QTD, MTD calculations
- Compare current period vs same period last year
- Semi-additive measures for account balances

### DAX Solutions:

```dax
// Date Table với Fiscal Year
DateTable = 
ADDCOLUMNS(
    CALENDAR(DATE(2020,4,1), DATE(2026,3,31)),
    "FiscalYear", YEAR([Date]) + IF(MONTH([Date]) >= 4, 1, 0),
    "FiscalQuarter", 
        SWITCH(MONTH([Date]),
            4,1, 5,1, 6,1,
            7,2, 8,2, 9,2,
            10,3, 11,3, 12,3,
            1,4, 2,4, 3,4
        ),
    "FiscalMonth", 
        IF(MONTH([Date]) >= 4, MONTH([Date]) - 3, MONTH([Date]) + 9)
)

// Fiscal YTD
Revenue FYTD = TOTALYTD([Revenue], 'Date'[Date], "3/31")

// Balance Sheet (Semi-Additive)
Account Balance = 
CALCULATE(
    SUM(Accounts[Balance]),
    LASTDATE('Date'[Date])
)
```

---

## Case Study 3: Manufacturing Quality Control

### Scenario:
Nhà máy cần monitor defect rates với real-time alerts và predictive maintenance.

### Solution Components:

```
1. Data Connectivity:
   - DirectQuery cho IoT sensor data (real-time)
   - Import cho historical quality data

2. Visuals:
   - Gauge chart cho Defect Rate vs Target
   - Line chart với Anomaly Detection
   - Key Influencers để tìm root causes

3. Alerts:
   - Data Alert trên Dashboard tile khi Defect Rate > 5%
   - Email subscription cho Quality Manager

4. Refresh:
   - Automatic Page Refresh (15 minutes) cho DirectQuery pages
```

### ⚠️ Lưu ý thi:
- Data Alerts chỉ hoạt động trên **Dashboard tiles** (KHÔNG phải Report visuals)
- Data Alerts chỉ cho **Import mode** datasets (KHÔNG hỗ trợ DirectQuery)
- Automatic Page Refresh chỉ cho **DirectQuery/DirectLake** (KHÔNG phải Import)

---

# 7. FULL MOCK EXAM (60 QUESTIONS)

## Hướng dẫn làm bài:
- **Thời gian**: 90 phút
- **Số câu**: 60 questions (tương đương tỉ lệ thi thật: 40-60 câu/100 phút)
- **Passing score**: 70% (42/60 câu đúng)
- **Ghi chú**: Đánh dấu câu không chắc để review lại

---

## DOMAIN 1: PREPARE THE DATA (15 questions)

### Question 1:
Bạn đang kết nối đến SQL Server database và Excel file trong cùng Power Query. Khi merge 2 queries, bạn gặp lỗi "Formula.Firewall: Query 'Query1' is accessing data sources that have privacy levels which cannot be used together." 

Giải pháp nào GIẢI QUYẾT lỗi mà KHÔNG ảnh hưởng security?

A. Set cả 2 data sources về Privacy Level = Public  
B. Disable privacy level checks trong File → Options → Privacy  
C. Set cả 2 data sources về cùng Privacy Level (Organizational) ✅  
D. Import data vào 2 file PBIX riêng biệt  

**Đáp án**: C  
**Giải thích**: Cùng privacy level cho phép combine data. Public có thể expose sensitive data, disabling privacy checks không recommended.

---

### Question 2:
Bạn có table với 10 million rows. Khi profiling, bạn thấy Column Quality hiển thị 0% errors. Tuy nhiên, user báo có invalid values. Nguyên nhân là gì?

A. Column profiling bị disabled  
B. Profiling chỉ dựa trên first 1,000 rows (default) ✅  
C. Data type sai  
D. Query folding không hoạt động  

**Đáp án**: B  
**Giải thích**: Mặc định Power Query chỉ profile 1,000 rows đầu. Phải click "Column profiling based on entire dataset" để scan toàn bộ data.

---

### Question 3:
Bạn muốn tạo parameter cho Server Name để dễ dàng switch giữa Dev/Test/Prod environments. Sau khi tạo parameter, bạn cần làm gì TIẾP THEO?

A. Restart Power BI Desktop  
B. Edit data source và replace server name với parameter ✅  
C. Publish lên service  
D. Tạo measure reference parameter  

**Đáp án**: B  
**Giải thích**: Sau khi create parameter, phải edit data source settings để use parameter thay vì hard-coded value.

---

### Question 4:
Khi nào bạn nên dùng Reference Query thay vì Duplicate Query?

A. Khi muốn độc lập hoàn toàn với query gốc  
B. Khi muốn tái sử dụng transformation steps và giảm redundancy ✅  
C. Khi query gốc có Enable Load = OFF  
D. Khi muốn export query ra file khác  

**Đáp án**: B  
**Giải thích**: Reference query kế thừa steps từ query gốc, không chạy lại transformations → efficient. Nhưng phụ thuộc vào query gốc.

---

### Question 5:
Bạn có fact table với 50 triệu rows và cần aggregate daily sales. Cách nào TỐI ƯU PERFORMANCE NHẤT?

A. Tạo calculated column với SUMX  
B. Group By trong Power Query trước khi load ✅  
C. Tạo measure với SUM  
D. Import toàn bộ rồi aggregate trong DAX  

**Đáp án**: B  
**Giải thích**: Aggregating trong Power Query giảm rows trước khi load → smaller model, faster performance.

---

### Question 6:
DirectQuery mode có hạn chế nào sau đây?

A. Không hỗ trợ relationships  
B. Không hỗ trợ tất cả Power Query transformations ✅  
C. Không hỗ trợ measures  
D. Không hỗ trợ slicers  

**Đáp án**: B  
**Giải thích**: DirectQuery có hạn chế về transformations (một số operations không fold được về source). Import mode hỗ trợ đầy đủ transformations hơn.

---

### Question 7:
Bạn cần merge 2 tables: Orders (10K rows) và Customers (1K rows). Join type nào để giữ TẤT CẢ orders, kể cả那些 không có customer match?

A. Inner Join  
B. Left Outer Join ✅  
C. Right Outer Join  
D. Full Outer Join  

**Đáp án**: B  
**Giải thích**: Left Outer Join giữ tất cả rows từ left table (Orders), matching rows từ right table (Customers), nulls cho non-matches.

---

### Question 8:
Unpivot transformation hữu ích trong trường hợp nào?

A. Chuyển đổi tall table sang wide table  
B. Chuyển đổi wide table (nhiều columns) sang tall table (ít columns, nhiều rows) ✅  
C. Aggregate dữ liệu  
D. Filter rows  

**Đáp án**: B  
**Giải thích**: Unpivot chuyển columns thành rows (normalize data), ví dụ: Jan/Feb/Mar columns → Month column + Value column.

---

### Question 9:
Query Folding là gì và tại sao quan trọng với DirectQuery?

A. Compression technique cho data model  
B. Pushing transformations back to data source for better performance ✅  
C. Combining multiple queries into one  
D. Caching mechanism  

**Đáp án**: B  
**Giải thích**: Query folding dịch M code thành native SQL query, thực hiện ở source thay vì Power BI → faster, especially với DirectQuery.

---

### Question 10:
Bạn muốn disable loading cho intermediate query chỉ dùng cho transformations. Cách nào ĐÚNG?

A. Delete query sau khi transform  
B. Right-click query → uncheck "Enable Load" ✅  
C. Set query privacy level private  
D. Hide query từ Report view  

**Đáp án**: B  
**Giải thích**: "Enable Load" OFF giữ query trong Power Query để reference nhưng không load vào model → tiết kiệm memory.

---

### Question 11:
Composite key trong relationship là gì?

A. Primary key encryption  
B. Relationship dựa trên nhiều columns kết hợp ✅  
C. Calculated key column  
D. Foreign key constraint  

**Đáp án**: B  
**Giải thích**: Composite key dùng nhiều columns để tạo unique identifier (ví dụ: OrderID + ProductID cùng tạo PK).

---

### Question 12:
Khi import data từ Web API, bạn cần pass API key trong header. Làm thế nào trong Power Query?

A. Add custom column với API key  
B. Sử dụng Parameters trong URL  
C. Edit data source credentials với API Key option ✅  
D. Không thể, phải dùng gateway  

**Đáp án**: C  
**Giải thích**: Web connector hỗ trợ API Key authentication, nhập trong data source settings hoặc M code headers.

---

### Question 13:
Bạn gặp lỗi "Data source does not support this function" khi transform. Nguyên nhân CÓ THỂ NHẤT?

A. Query folding bị break do function không foldable ✅  
B. Data source offline  
C. Wrong data type  
D. Insufficient permissions  

**Đáp án**: A  
**Giải thích**: Một số M functions không fold được về source (ví dụ: Text.Split, custom functions). Với DirectQuery, điều này gây lỗi.

---

### Question 14:
Remove Errors transformation làm gì?

A. Sửa lỗi tự động  
B. Xóa rows có giá trị error ✅  
C. Replace errors với null  
D. Highlight errors  

**Đáp án**: B  
**Giải thích**: Remove Errors xóa hoàn toàn rows chứa error values. Alternatives: Replace Errors (replace với value khác).

---

### Question 15:
Transposing data làm gì?

A. Sort data  
B. Rotate data: rows become columns và columns become rows ✅  
C. Filter data  
D. Aggregate data  

**Đáp án**: B  
**Giải thích**: Transpose hoán đổi rows/columns (matrix transpose). Useful khi headers nằm trong rows cần đưa lên columns.

---

## DOMAIN 2: MODEL THE DATA (15 questions)

### Question 16:
Bạn có Date table và cần enable time intelligence. Bước BẮT BUỘC là gì?

A. Tạo relationships với fact tables  
B. Mark as Date Table ✅  
C. Hide date columns  
D. Create hierarchies  

**Đáp án**: B  
**Giải thích**: "Mark as Date Table"告诉 Power BI đây là official date table, enabling full time intelligence functions.

---

### Question 17:
Role-playing dimension là gì?

A. Dimension với security roles  
B. Single physical table đóng nhiều logical roles (ví dụ: Date table cho OrderDate và ShipDate) ✅  
C. Dimension với calculated columns  
D. Dimension trong multiple languages  

**Đáp án**: B  
**Giải thích**: Role-playing dimension dùng 1 table cho nhiều relationships (active + inactive), dùng USERELATIONSHIP() để activate inactive relationships.

---

### Question 18:
Relationship cardinality 1:* nghĩa là gì?

A. One-to-One  
B. One-to-Many ✅  
C. Many-to-Many  
D. Many-to-One  

**Đáp án**: B  
**Giải thích**: 1:* (One-to-Many) là phổ biến nhất: 1 row trong dimension table khớp nhiều rows trong fact table.

---

### Question 19:
Cross-filter direction "Both" có nhược điểm gì?

A. Chậm hơn single direction  
B. Có thể tạo ambiguous paths và performance issues ✅  
C. Không hỗ trợ calculated columns  
D. Chỉ hoạt động với Import mode  

**Đáp án**: B  
**Giải thích**: Bi-directional filtering có thể gây ambiguity trong query paths và performance degradation. Nên dùng single direction khi possible.

---

### Question 20:
Calculated Column vs Measure: Khi nào dùng Calculated Column?

A. Khi cần aggregation dynamic theo context  
B. Khi cần giá trị cố định per row, dùng trong slicers/filters ✅  
C. Khi cần tính toán complex DAX  
D. Khi cần optimize memory  

**Đáp án**: B  
**Giải thích**: Calculated columns computed at refresh time, stored per row → good for filtering/slicing. Measures computed at query time → dynamic aggregations.

---

### Question 21:
Hàm CALCULATE làm gì?

A. Tính tổng simple aggregation  
B. Modify filter context rồi evaluate expression ✅  
C. Tạo calculated columns  
D. Iterate qua table  

**Đáp án**: B  
**Giải thích**: CALCULATE là hàm quan trọng nhất DAX: thay đổi filter context rồi tính expression trong context mới.

---

### Question 22:
TOTALYTD vs SAMEPERIODLASTYEAR khác nhau thế nào?

A. TOTALYTD tính từ đầu năm đến nay, SAMEPERIODLASTYEAR shift dates về năm trước ✅  
B. TOTALYTD cho quarters, SAMEPERIODLASTYEAR cho years  
C. TOTALYTD nhanh hơn  
D. Không khác nhau  

**Đáp án**: A  
**Giải thích**: TOTALYTD = Year-to-date accumulation. SAMEPERIODLASTYEAR = Same date range but previous year.

---

### Question 23:
Semi-additive measure là gì?

A. Measure chỉ aggregate một phần data  
B. Measure không thể sum across all dimensions (ví dụ: balance sheets) ✅  
C. Measure với VAR statement  
D. Measure calculate một lần  

**Đáp án**: B  
**Giải thích**: Semi-additive measures (như Account Balance) không thể sum across time — phải dùng LASTDATE/LASTNONBLANK để lấy giá trị cuối period.

---

### Question 24:
RANKX function parameters theo thứ tự nào?

A. Table, Expression, Order, Tie handling ✅  
B. Expression, Table, Order  
C. Table, Order, Expression  
D. Order, Table, Expression  

**Đáp án**: A  
**Giải thích**: RANKX(table, expression, [order], [ties]) — table để rank, expression để evaluate, order (ASC/DESC), ties (Skip/Dense).

---

### Question 25:
Calculation Groups dùng để làm gì?

A. Group calculations trong folder  
B. Apply common calculations (như Time Intelligence) dynamically cho nhiều measures ✅  
C. Security group cho measures  
D. Organize DAX code  

**Đáp án**: B  
**Giải thích**: Calculation Groups (Tabular Editor) cho phép define calculation items (YTD, YoY, etc.) apply dynamically to any measure via SELECTEDMEASURE().

---

### Question 26:
VAR trong DAX có lợi ích gì?

A. Làm code dài hơn  
B. Cache intermediate results, improve readability và performance ✅  
C. Tạo variables global  
D. Không có lợi ích  

**Đáp án**: B  
**Giải thích**: VAR caches result, tránh re-calculation, cải thiện performance và readability. Luôn dùng VAR cho complex expressions.

---

### Question 27:
Performance Analyzer metric nào chỉ thời gian DAX query execution?

A. Visual Display  
B. DAX Query ✅  
C. Other  
D. Data Refresh  

**Đáp án**: B  
**Giải thích**: Performance Analyzer breakdown: DAX Query (time running DAX), Visual Display (rendering), Other (misc).

---

### Question 28:
Hide column có tác dụng gì?

A. Giảm memory usage  
B. Ẩn khỏi user nhưng vẫn tồn tại trong model ✅  
C. Xóa column khỏi model  
D. Prevent column từ being used in relationships  

**Đáp án**: B  
**Giải thích**: Hide chỉ ẩn khỏi Field List, column vẫn trong model và tốn memory. Để save memory phải Remove trong Power Query.

---

### Question 29:
Sort by Column property dùng khi nào?

A. Khi muốn sort theo alphabetical  
B. Khi sort order không theo giá trị column (ví dụ: month names sort by month number) ✅  
C. Khi muốn hide column  
D. Khi create hierarchy  

**Đáp án**: B  
**Giải thích**: Sort by Column cho phép sort column A theo values của column B (ví dụ: "January" sort theo 1, "February" sort theo 2).

---

### Question 30:
Data Category property quan trọng cho loại data nào?

A. Numeric data  
B. Geographic data (Country, City, Latitude, Longitude) ✅  
C. Date data  
D. Text data  

**Đáp án**: B  
**Giải thích**: Data Category (Country, City, State, Latitude, Longitude) giúp Map visuals recognize và plot correctly.

---

## DOMAIN 3: VISUALIZE & ANALYZE (15 questions)

### Question 31:
Visual nào TỐT NHẤT để hiển thị xu hướng doanh thu theo thời gian?

A. Pie Chart  
B. Line Chart ✅  
C. Scatter Chart  
D. Gauge Chart  

**Đáp án**: B  
**Giải thích**: Line charts ideal cho time series trends. Pie charts cho proportions, scatter cho relationships, gauge cho KPIs.

---

### Question 32:
Conditional Formatting có thể áp dụng cho gì?

A. Chỉ background colors  
B. Background colors, font colors, data bars, icons ✅  
C. Chỉ numeric columns  
D. Chỉ measures  

**Đáp án**: B  
**Giải thích**: Conditional Formatting hỗ trợ: background color, font color, data bars, icons — dựa trên rules, scales, hoặc field values.

---

### Question 33:
Slicer type nào cho phép chọn date range nhanh?

A. List Slicer  
B. Dropdown Slicer  
C. Between Slicer (cho numeric/date ranges) ✅  
D. Tile Slicer  

**Đáp án**: C  
**Giải thích**: Between slicer cho phép input min/max values, perfect cho date ranges hoặc numeric ranges.

---

### Question 34:
Bookmark dùng để làm gì?

A. Lưu trạng thái report (filters, visibility, sort) để navigation ✅  
B. Export data  
C. Share report  
D. Print report  

**Đáp án**: A  
**Giải thích**: Bookmarks capture current state (filters, slicers, visual visibility, sort) → dùng cho navigation, toggle views, storytelling.

---

### Question 35:
Custom Tooltip khác standard tooltip thế nào?

A. Hiển thị nhiều thông tin hơn với thiết kế tùy chỉnh ✅  
B. Chỉ hiển thị measure values  
C. Không thể format  
D. Chỉ hoạt động với bar charts  

**Đáp án**: A  
**Giải thích**: Custom tooltips là report pages design riêng, hiển thị khi hover — rich formatting, multiple visuals, detailed info.

---

### Question 36:
Edit Interactions setting "None" làm gì?

A. Prevent visual từ being filtered/highlighted bởi slicers/other visuals ✅  
B. Disable all interactions permanently  
C. Hide visual  
D. Lock visual position  

**Đáp án**: A  
**Giải thích**: Interaction = None means visual không phản ứng với filters/highlights từ slicers或其他 visuals — useful cho reference visuals.

---

### Question 37:
Sync Slicers feature dùng khi nào?

A. Khi muốn slicer áp dụng cho multiple pages ✅  
B. Khi muốn duplicate slicers  
C. Khi muốn hide slicers  
D. Khi muốn lock slicer selections  

**Đáp án**: A  
**Giải thích**: Sync Slicers cho phép 1 slicer control filters across multiple pages — configure trong Sync Slicers pane (sync + visible options).

---

### Question 38:
Drillthrough navigation khác Drill Down thế nào?

A. Drillthrough跳转 đến detail page, Drill Down expand hierarchy trong cùng visual ✅  
B. Drillthrough nhanh hơn  
C. Drill Down chỉ cho tables  
D. Không khác nhau  

**Đáp án**: A  
**Giải thích**: Drillthrough = navigate to dedicated detail page với filters từ source visual. Drill Down = expand hierarchy levels (Year→Quarter→Month) trong cùng visual.

---

### Question 39:
Mobile Layout feature làm gì?

A. Tự động resize report cho mobile  
B. Cho phép design riêng layout cho mobile devices ✅  
C. Export report thành mobile app  
D. Optimize cho tablets  

**Đáp án**: B  
**Giải thích**: Mobile Layout cho phép arrange visuals specifically cho phone screen orientation — separate từ desktop layout.

---

### Question 40:
Accessibility feature nào QUAN TRỌNG NHẤT cho screen readers?

A. Alt Text cho visuals ✅  
B. Color themes  
C. Font sizes  
D. Page backgrounds  

**Đáp án**: A  
**Giải thích**: Alt Text mô tả visual content cho screen readers — critical cho visually impaired users. Cũng cần tab order và accessible titles.

---

### Question 41:
Automatic Page Refresh feature yêu cầu gì?

A. Import mode dataset  
B. DirectQuery hoặc DirectLake mode ✅  
C. Premium license  
D. Gateway installed  

**Đáp án**: B  
**Giải thích**: APR chỉ hoạt động với DirectQuery/DirectLake (real-time data). Import mode cần manual/scheduled refresh, không support APR.

---

### Question 42:
Paginated Report khác Power BI Report thế nào?

A. Paginated Reports pixel-perfect, print-friendly, table-based; Power BI Reports interactive, visual-centric ✅  
B. Paginated Reports nhanh hơn  
C. Power BI Reports chỉ cho desktop  
D. Không khác nhau  

**Đáp án**: A  
**Giải thích**: Paginated Reports (.rdl) cho invoices, statements — precise layout, multi-page tables. Power BI Reports (.pbix) cho interactive dashboards.

---

### Question 43:
Decomposition Tree visual hữu ích cho gì?

A. Hiển thị hierarchical data với user-selected drill path ✅  
B. Show key influencers  
C. Display narratives  
D. Answer natural language queries  

**Đáp án**: A  
**Giải thích**: Decomposition Tree cho phép users tự chọn thứ tự drill down qua dimensions, với AI split gợi ý best next dimension.

---

### Question 44:
Forecasting trong Power BI yêu cầu gì?

A. Categorical data  
B. Time series data với continuous dates ✅  
C. Multiple measures  
D. Premium license  

**Đáp án**: B  
**Giải thích**: Forecasting cần time series (line chart với date axis), sufficient historical data, regular intervals. Không working với categorical data.

---

### Question 45:
Anomaly Detection phát hiện gì?

A. Data quality errors  
B. Unexpected patterns/variations trong time series data ✅  
C. Security breaches  
D. Performance issues  

**Đáp án**: B  
**Giải thích**: Anomaly Detection (Analytics pane) dùng AI để identify points deviating từ expected pattern trong time series.

---

## DOMAIN 4: MANAGE & SECURE (15 questions)

### Question 46:
Workspace role nào có quyền EDIT content?

A. Viewer  
B. Contributor ✅  
C. Member  
D. Cả B và C ✅  

**Đáp án**: D  
**Giải thích**: Contributor và Member đều có edit rights. Admin có full control. Viewer chỉ xem.

---

### Question 47:
App distribution khác Share report thế nào?

A. App đóng gói nhiều reports/dashboards, controlled navigation; Share chỉ 1 item ✅  
B. App miễn phí  
C. Share an toàn hơn  
D. Không khác nhau  

**Đáp án**: A  
**Giải thích**: Apps package multiple items với curated navigation, version control. Share là ad-hoc sharing单个 item.

---

### Question 48:
Data Alerts hoạt động trên gì?

A. Report visuals  
B. Dashboard card tiles (Import mode only) ✅  
C. Any visual  
D. Mobile reports only  

**Đáp án**: B  
**Giải thích**: Data Alerts chỉ trên Dashboard tiles (pinned from Import mode reports). Không working trên direct Report visuals hoặc DirectQuery.

---

### Question 49:
Scheduled Refresh frequency tối đa cho Pro license?

A. 1 lần/ngày  
B. 8 lần/ngày ✅  
C. 48 lần/ngày  
D. Unlimited  

**Đáp án**: B  
**Giải thích**: Pro = max 8 refreshes/day. Premium = max 48 refreshes/day.

---

### Question 50:
Gateway loại nào cần cho enterprise scheduled refresh?

A. Personal Gateway  
B. Standard (Enterprise) Gateway ✅  
C. Cloud Gateway  
D. Không cần gateway  

**Đáp án**: B  
**Giải thích**: Standard Gateway cho enterprise (multi-user, scheduled refresh, clustering). Personal Gateway chỉ cho individual, limited features.

---

### Question 51:
Dynamic RLS implementation dùng function nào?

A. USERNAME()  
B. USERPRINCIPALNAME() ✅  
C. CURRENTUSER()  
D. PRINCIPALNAME()  

**Đáp án**: B  
**Giải thích**: USERPRINCIPALNAME() returns user's email/UPN — dùng trong DAX filter cho dynamic RLS (lookup từ mapping table).

---

### Question 52:
RLS áp dụng cho workspace role nào?

A. Admin  
B. Member  
C. Contributor  
D. Viewer ✅  

**Đáp án**: D  
**Giải thích**: Chỉ Viewer role bị enforce RLS. Admin/Member/Contributor bypass RLS (see all data).

---

### Question 53:
Sensitivity Labels dùng để làm gì?

A. Classify và protect data based on sensitivity ✅  
B. Color-code reports  
C. Tag items cho search  
D. Organize workspaces  

**Đáp án**: A  
**Giải thích**: Sensitivity Labels (Microsoft Purview) classify data (Public, Internal, Confidential) và enforce protection policies.

---

### Question 54:
Promote vs Certify semantic model khác nhau thế nào?

A. Promote = endorsement bởi creator, Certify = official endorsement bởi organization ✅  
B. Promote nhanh hơn  
C. Certify chỉ cho Premium  
D. Không khác nhau  

**Đáp án**: A  
**Giải thích**: Promote = mark as ready for use (anyone can promote). Certify = official validation bởi admins/owners — higher trust level.

---

### Question 55:
Publish to Web feature có rủi ro gì?

A. Chậm performance  
B. Data trở thành public, accessible bởi anyone với link ✅  
C. Chỉ hoạt động với Import mode  
D. Không có rủi ro  

**Đáp án**: B  
**Giải thích**: Publish to Web tạo public URL — ANYONE với link có thể access data. KHÔNG dùng cho sensitive/confidential data.

---

### Question 56:
Lineage view trong Power BI Service hiển thị gì?

A. Dependencies giữa datasets, reports, dashboards ✅  
B. Data quality metrics  
C. User activity logs  
D. Cost analysis  

**Đáp án**: A  
**Giải thích**: Lineage view shows data flow: sources → datasets → reports → dashboards — useful cho impact analysis và governance.

---

### Question 57:
Khi nào cần On-premises Data Gateway?

A. Kết nối cloud data sources  
B. Kết nối on-premises data sources từ Power BI Service ✅  
C. Connect đến Excel files  
D. Không bao giờ cần  

**Đáp án**: B  
**Giải thích**: Gateway bridge giữa Power BI Service (cloud) và on-premises data (SQL Server, files) cho scheduled refresh và DirectQuery.

---

### Question 58:
Deployment Pipelines yêu cầu license gì?

A. Pro  
B. Premium Per User  
C. Premium Capacity (P/F SKU) ✅  
D. Free  

**Đáp án**: C  
**Giải thích**: Deployment Pipelines chỉ available với Premium capacity (P SKU) hoặc Fabric capacity (F SKU). Không có cho Pro/PPU.

---

### Question 59:
Certified semantic models hiển thị badge gì?

A. Gold star  
B. Checkmark badge ✅  
C. Shield icon  
D. Ribbon  

**Đáp án**: B  
**Giải thích**: Certified items hiển thị checkmark badge, Promoted items hiển thị ribbon badge trong Power BI Service.

---

### Question 60:
Subscription feature gửi gì?

A. Link đến report  
B. Snapshot của report/dashboard qua email ✅  
C. Data export  
D. Notification alerts  

**Đáp án**: B  
**Giải thích**: Subscriptions gửi scheduled email với snapshot image/link của report/dashboard — good cho regular updates.

---

# 8. LAST-MINUTE REVIEW CHECKLIST

## ✅ Ngày trước thi:

### Lý thuyết cần nhớ:
- [ ] 3 data modes: Import vs DirectQuery vs DirectLake (khi nào dùng cái gì)
- [ ] Privacy Levels và Formula.Firewall error
- [ ] Reference vs Duplicate queries
- [ ] Star Schema principles
- [ ] CALCULATE + ALL family (ALL, ALLEXCEPT, ALLSELECTED, KEEPFILTERS)
- [ ] Time Intelligence: TOTALYTD, SAMEPERIODLASTYEAR, DATEADD
- [ ] Semi-additive measures pattern (LASTDATE, LASTNONBLANK)
- [ ] Workspace roles (4 roles + permissions)
- [ ] RLS: Static vs Dynamic, bypass rule (Viewers only)
- [ ] Gateway: khi nào cần, Standard vs Personal
- [ ] Data Alerts vs Subscriptions
- [ ] Visual selection scenarios

### Trap Questions reminder:
- [ ] DirectLake chỉ cho Fabric/OneLake
- [ ] Column profiling mặc định 1,000 rows
- [ ] Hide ≠ Remove (memory)
- [ ] SAMEPERIODLASTYEAR vs PREVIOUSYEAR
- [ ] FILTER() slow vs direct predicate fast
- [ ] Admin/Member/Contributor bypass RLS
- [ ] App không tự update
- [ ] Data Alerts chỉ Dashboard tiles (Import mode)
- [ ] Automatic Page Refresh chỉ DirectQuery/DirectLake

### Thực hành nhanh:
- [ ] Mở Power BI Desktop, tạo 1 measure với CALCULATE + TIME INTELLIGENCE
- [ ] Xem lại 1 cheat sheet (30 phút)
- [ ] Đọc lại Top 10 Trap Questions

## 🎯 Chiến thuật trong phòng thi:

1. **Đọc kỹ câu hỏi**: Chú ý từ khóa "MOST appropriate", "FIRST", "MINIMUM required"
2. **Flag uncertain questions**: Làm câu chắc trước, quay lại sau
3. **Multi-select questions**: Đọc hết tất cả options, chọn ĐÚNG SỐ LƯỢNG yêu cầu
4. **Case studies**: Đọc questions trước, rồi scan case info để tìm relevant details
5. **Quản lý thời gian**: ~1.5-2 phút/câu, đừng spend quá 3 phút cho 1 câu
6. **Review trước submit**: Check lại flagged questions

---

# LỜI KẾT

Bộ tài liệu 5 phần này (4 files gốc + file bổ sung này) cung cấp **100% coverage** cho kỳ thi PL-300. Nếu bạn:

1. ✅ Hiểu tất cả concepts trong 4 files gốc
2. ✅ Làm hết 80 câu hỏi mô phỏng + 60 câu mock exam này
3. ✅ Nắm vững Top 10 Trap Questions
4. ✅ Thực hành hands-on với Power BI Desktop

Bạn sẽ **tự tin đạt 85%+** điểm thi và vượt qua PL-300 với số điểm cao!

**Chúc bạn thi tốt! 🎉**

---

## Tài nguyên bổ sung:

- **Microsoft Learn PL-300 Path**: https://learn.microsoft.com/en-us/credentials/certifications/power-bi-data-analyst-associate/
- **Practice Assessment (Free)**: Available trên Microsoft Learn sau khi complete learning path
- **MeasureUp Official Practice Test**: Paid nhưng rất sát thi thật
- **Guy in a Cube YouTube**: Tips và tricks Power BI
- **SQLBI.com**: DAX deep dives (Marco Russo & Alberto Ferrari)
