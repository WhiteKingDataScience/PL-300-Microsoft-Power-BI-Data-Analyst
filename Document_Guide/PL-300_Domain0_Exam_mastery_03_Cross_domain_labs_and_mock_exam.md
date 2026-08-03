# PL-300 Domain 0 - Lab, case study và mock exam xuyên domain

> **Phiên bản đã hiệu chỉnh:** 09/08/2026  
> **Phạm vi:** Dùng sau các file `PL-300_Domain1` đến `PL-300_Domain4`  
> **Căn cứ:** Microsoft PL-300 Skills Measured có hiệu lực từ **20/04/2026**  
> **Mục đích:** Củng cố kiến thức nâng cao, luyện scenario, thực hành hands-on và thi thử — **không cam kết một tỷ lệ điểm cụ thể**

> [!IMPORTANT]
> PL-300 sử dụng **scaled score**; điểm đậu chính thức là **700/1000**, không đồng nghĩa phải đúng 70% số câu.  
> Tính năng, giao diện và licensing Power BI có thể tiếp tục thay đổi. Hãy dùng các liên kết Microsoft Learn ở cuối tài liệu để kiểm tra sát ngày thi.

> [!NOTE]
> Deployment pipelines, Git integration/PBIP và một số chi tiết Dataflows Gen2 là kiến thức mở rộng giúp hiểu scenario thực tế, nhưng **không phải bullet riêng** trong blueprint PL-300 hiện hành. Học bốn domain/objective chính và các skill trọng tâm trước; chỉ học phần mở rộng khi đã đạt readiness gate.

---

# MỤC LỤC

1. [Power BI Copilot & AI Features — 2026 Verified](#1-power-bi-copilot--ai-features--2026-verified)
2. [Advanced DAX Patterns](#2-advanced-dax-patterns)
3. [Visual Selection Master Class](#3-visual-selection-master-class)
4. [Deployment Pipelines & ALM](#4-deployment-pipelines--alm)
5. [Fabric Integration, Direct Lake & Dataflows Gen2](#5-fabric-integration-direct-lake--dataflows-gen2)
6. [Real-World Scenario Case Studies](#6-real-world-scenario-case-studies)
7. [Hands-On Mastery Labs](#7-hands-on-mastery-labs)
8. [Full Mock Exam — 60 Questions](#8-full-mock-exam--60-questions)
9. [Last-Minute Review & Readiness Gate](#9-last-minute-review--readiness-gate)
10. [Official Microsoft Sources](#10-official-microsoft-sources)

---

# 1. POWER BI COPILOT & AI FEATURES — 2026 VERIFIED

## 1.1 Vì sao chủ đề này quan trọng?

Skills outline hiện hành nêu rõ các nhiệm vụ:

- tạo narrative visual bằng Copilot;
- dùng Copilot để tạo hoặc đề xuất nội dung cho report page;
- dùng Copilot để tóm tắt semantic model;
- sử dụng AI visuals.

Không nên ước lượng rằng đề chắc chắn có một số câu Copilot cố định. Microsoft chỉ công bố domain và objective, không công bố số câu cho từng tính năng.

## 1.2 Điều kiện sử dụng Copilot

### Yêu cầu cốt lõi

- Tổ chức có **paid Fabric capacity F2 trở lên**, **Power BI Premium capacity P1 trở lên**, hoặc dùng **Fabric Copilot capacity** cho trải nghiệm hỗ trợ.
- Trial capacity và free SKU không đáp ứng yêu cầu.
- Copilot/Azure OpenAI phải được bật theo **effective tenant/capacity settings** của scenario; standalone Copilot còn có tenant-level requirement riêng.
- Capacity phải ở region được hỗ trợ.
- Với Power BI Desktop, nếu không có Fabric Copilot capacity, người dùng cần đăng nhập và có quyền **Admin, Member hoặc Contributor** trên ít nhất một workspace gắn với paid F2+/P1+ capacity đã bật Copilot.
- Pro hoặc PPU **đơn lẻ** không thay thế yêu cầu capacity tổ chức cho Copilot.

> [!NOTE]
> Một số trải nghiệm Copilot đã General Availability, trong khi một số agent hoặc trải nghiệm độc lập vẫn Preview. Trong đề thi, hãy đọc chính xác scenario thay vì giả định toàn bộ Copilot là Preview hoặc toàn bộ đã GA.

## 1.3 Các khả năng Copilot liên quan PL-300

| Khả năng | Mục đích | Điều cần kiểm tra |
|---|---|---|
| Create/Suggest Report Page | Tạo hoặc gợi ý nội dung trang report | Semantic model phải được chuẩn bị tốt; luôn review kết quả |
| Create Narrative | Viết tóm tắt và insight bằng ngôn ngữ tự nhiên | Kiểm tra filter context và độ chính xác |
| DAX Assistance | Hỗ trợ tạo/giải thích DAX | Validate logic, data type, edge cases |
| Summarize Semantic Model | Tóm tắt dữ liệu/model | Tên table, column, measure và descriptions phải rõ |
| Report Copilot/Agents | Hỏi đáp và khám phá dữ liệu | Phụ thuộc experience, permissions và capacity |

### Nguyên tắc thi

1. Copilot không thay thế data modeling tốt.
2. Output AI cần được kiểm tra.
3. RLS và quyền truy cập dữ liệu vẫn phải được tôn trọng.
4. Không học thuộc một danh sách ngôn ngữ cố định; language support thay đổi theo từng experience và thời điểm.
5. Nếu prompt tiếng Việt hoạt động trong một môi trường, điều đó không tự động chứng minh mọi Copilot experience hỗ trợ tiếng Việt chính thức.

## 1.4 AI Visuals — phân biệt rõ

| Visual/Feature | Mục đích chính | Khi nào dùng |
|---|---|---|
| **Key Influencers** | Xác định yếu tố liên quan mạnh đến một kết quả | “Điều gì ảnh hưởng churn cao/thấp?” |
| **Decomposition Tree** | Phân rã measure theo các dimension theo đường do user chọn | Root-cause exploration linh hoạt |
| **Smart Narrative / Copilot Narrative** | Tạo văn bản mô tả insight | Executive summary |
| **Anomaly Detection** | Phát hiện điểm bất thường trong time series | Theo dõi KPI theo thời gian |
| **Q&A** | Hỏi dữ liệu bằng ngôn ngữ tự nhiên | Chỉ nên học để nhận diện; đang trên lộ trình sunset |

> [!WARNING]
> Power BI Q&A experiences được Microsoft thông báo sẽ ngừng vào **tháng 12/2026**. Vẫn cần nhận diện vì tài liệu/tenant hiện tại có thể còn dùng, nhưng không nên đầu tư sâu hơn Copilot.

### Key Influencers vs Decomposition Tree

| Tiêu chí | Key Influencers | Decomposition Tree |
|---|---|---|
| Câu hỏi | Yếu tố nào có liên hệ/ảnh hưởng mạnh? | Metric được phân rã ở đâu và theo chiều nào? |
| Output | Danh sách influencers/segments | Cây phân cấp tương tác |
| Điều khiển đường phân tích | Hạn chế hơn | User tự chọn dimension hoặc AI split |
| Use case điển hình | Churn, satisfaction, conversion | Sales → Region → Product → Store |

### Câu hỏi mẫu

**Tình huống:** Bạn muốn người dùng tự chọn thứ tự phân tích doanh thu qua Region, Product và Salesperson, đồng thời có thể dùng AI split.

A. Key Influencers  
B. Decomposition Tree  
C. Smart Narrative  
D. Q&A  

**Đáp án:** B — Decomposition Tree.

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
- ✅ Có thể giúp biểu thức dễ đọc và dễ bảo trì hơn; không nên mặc định rằng luôn nhanh hơn IF lồng nhau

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
// REMOVEFILTERS/ALL: bỏ filter trên dimension được chỉ định
% of All Products =
DIVIDE(
    [Sales],
    CALCULATE([Sales], REMOVEFILTERS(Products))
)

// ALLEXCEPT: giữ lại filter trên các column được chỉ định trong cùng table
% of Category Context =
DIVIDE(
    [Sales],
    CALCULATE(
        [Sales],
        ALLEXCEPT(Products, Products[Category])
    )
)

// ALLSELECTED: giữ selection bên ngoài visual và bỏ row/column context bên trong visual
% of Visible Products =
DIVIDE(
    [Sales],
    CALCULATE(
        [Sales],
        ALLSELECTED(Products[ProductName])
    )
)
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
Fiscal Year =
YEAR('Date'[Date]) +
IF(MONTH('Date'[Date]) >= 7, 1, 0)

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


## 2.5 Context Checklist — phần thường quyết định đúng/sai

| Khái niệm | Ý nghĩa |
|---|---|
| **Row context** | Đánh giá từng row, thường gặp ở calculated column và iterator |
| **Filter context** | Filter từ visual, slicer, relationship và `CALCULATE` |
| **Context transition** | `CALCULATE` chuyển row context hiện tại thành filter context |
| **Iterator** | Hàm như `SUMX`, `AVERAGEX` đánh giá expression theo từng row |

### Quy tắc thực hành

- Calculated column được tính lúc refresh và lưu trong model.
- Measure được tính tại query time theo filter context.
- Dùng `DIVIDE()` thay cho `/` khi cần xử lý mẫu số 0 an toàn.
- Dùng `VAR` để tránh lặp expression và tăng khả năng đọc/debug.
- Không dùng `FILTER(BigFact, ...)` theo thói quen nếu boolean predicate đơn giản trong `CALCULATE` đã đủ.

---

# 3. VISUAL SELECTION MASTER CLASS

## 3.1 Bảng Decision Tree Chọn Visual

```mermaid
graph TD
    A[Mục đích?] -->|So sánh categories| B[Số lượng categories?]
    A -->|Xu hướng thời gian| C[Line Chart]
    A -->|Tỷ lệ/Phần trăm| D[Bar/100% Stacked hoặc Pie/Donut khi rất ít nhóm]
    A -->|Phân phối| E[Histogram/Box Plot]
    A -->|Mối quan hệ| F[Scatter Chart]
    
    B -->|Ít <10| G[Column Chart]
    B -->|Nhiều ≥10| H[Bar Chart]
    B -->|Tên dài| H
```

## 3.2 Combo Charts — Hay Bị Hỏi Trong Thi

### Line and Stacked Column Chart / Line and Clustered Column Chart:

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
- Có thể dùng cho hai measure cùng hoặc khác đơn vị, nhưng chỉ bật secondary axis khi thật sự cần và phải ghi nhãn rõ
- Luôn label rõ trục trái/phải

## 3.3 Small Multiples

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


## 3.4 Visual Calculation vs Measure

| Nhu cầu | Nên dùng |
|---|---|
| Logic nghiệp vụ tái sử dụng trên nhiều report/visual | Measure trong semantic model |
| Running sum, moving average, rank chỉ phục vụ một visual | Visual calculation |
| Giá trị cố định theo row dùng để slicer/sort/relationship | Calculated column |
| Áp dụng YTD/LY/YoY cho nhiều measure | Calculation group |

## 3.5 Azure Maps và custom visual

- Với thiết kế bản đồ mới, ưu tiên **Azure Maps**.
- Đặt đúng Data Category cho Country, State, City, Postal Code, Latitude và Longitude.
- Radar/Spider, Box Plot và nhiều Histogram implementation thường là custom visual; không chọn custom visual khi built-in visual đáp ứng yêu cầu và scenario nhấn mạnh governance.

---

# 4. DEPLOYMENT PIPELINES & ALM

## 4.1 Application Lifecycle Management

Mẫu ba môi trường:

```text
Development → Test → Production
```

Mỗi stage nên có:

- workspace riêng;
- data source/parameter phù hợp môi trường;
- nhóm quyền riêng;
- quy trình kiểm thử và phê duyệt;
- App được phát hành từ Production.

## 4.2 Deployment Pipelines

### Licensing và workspace

Deployment pipelines là Premium feature và được hỗ trợ trong các môi trường phù hợp, bao gồm:

- Power BI Premium capacity;
- Microsoft Fabric capacity;
- Premium Per User (PPU), với các giới hạn truy cập và licensing của PPU.

> [!IMPORTANT]
> Khẳng định “PPU không hỗ trợ deployment pipelines” là **sai**. PPU hỗ trợ deployment pipelines. Với PPU workspace, người truy cập content thường cũng cần PPU.

### Quy trình chuẩn

1. Phát triển trong Development.
2. So sánh thay đổi giữa các stage.
3. Deploy sang Test.
4. Kiểm thử chức năng, dữ liệu, RLS, refresh và performance.
5. Dùng deployment rules/parameters cho connection khác nhau.
6. Deploy sang Production.
7. Update/Publish App từ Production.
8. Thực hiện smoke test sau deploy.

### Khi chỉ có Pro/shared capacity

Bạn vẫn có thể:

- duy trì Dev/Test/Prod workspaces;
- publish PBIX/PBIP thủ công hoặc dùng automation phù hợp;
- quản lý source control bên ngoài;

nhưng không có trải nghiệm Power BI Deployment Pipelines tiêu chuẩn nếu workspace không dùng license/capacity hỗ trợ.

## 4.3 Git integration và PBIP

Git integration không đồng nghĩa deployment pipeline:

- Git phục vụ version control và collaboration.
- Deployment pipeline phục vụ promotion giữa stages.
- PBIP giúp tách project thành file text-friendly hơn PBIX.
- Hỗ trợ Git phụ thuộc loại workspace/capacity và cấu hình tenant hiện hành.

### Trap mẫu

**Tình huống:** Công ty có PPU cho tất cả developers và testers. Họ muốn dùng deployment pipelines mà không mua capacity riêng.

A. Không thể vì PPU không hỗ trợ pipelines  
B. Có thể dùng deployment pipelines trong PPU workspaces  
C. Chỉ có thể dùng My Workspace  
D. Phải chuyển toàn bộ model sang DirectQuery  

**Đáp án:** B.

---

# 5. FABRIC INTEGRATION, DIRECT LAKE & DATAFLOWS GEN2

## 5.1 Fabric components liên quan PL-300

| Component | Vai trò |
|---|---|
| **OneLake** | Logical data lake thống nhất của Fabric |
| **Lakehouse** | Lưu Delta tables/files, hỗ trợ Spark và SQL analytics endpoint |
| **Warehouse** | Trải nghiệm data warehouse trên Fabric |
| **Dataflow Gen2** | Low-code ingestion và transformation bằng Power Query Online |
| **Pipeline** | Orchestration nhiều activity |
| **Direct Lake semantic model** | Truy vấn Delta tables trong OneLake với VertiPaq |

PL-300 tập trung vào góc nhìn Power BI Data Analyst; không cần học sâu Spark/Notebook như một Data Engineer.

## 5.2 Direct Lake — hiểu đúng về refresh

| Tiêu chí | Import | DirectQuery | Direct Lake |
|---|---|---|---|
| Data copy | Import vào model | Không import toàn bộ | Đọc Delta tables trong OneLake và tải column vào memory khi cần |
| Query engine | VertiPaq | Nguồn dữ liệu | VertiPaq |
| Độ mới | Theo refresh | Query nguồn | Theo automatic update/framing gần nhất |
| Hiệu năng | Thường rất nhanh | Phụ thuộc nguồn | Thường gần Import, tùy capacity/model |
| Hệ sinh thái | Nhiều nguồn | Connector hỗ trợ DQ | Fabric/OneLake |

### Framing

Refresh Direct Lake không copy lại toàn bộ dữ liệu như Import. Nó thực hiện **framing**: cập nhật metadata/reference tới phiên bản Delta/Parquet mới nhất. Automatic updates thường được bật mặc định, nhưng dữ liệu hiển thị gắn với lần framing thành công gần nhất; không nên mô tả đơn giản là “không bao giờ cần refresh”.

### DirectQuery fallback

Trong một số Direct Lake on SQL scenarios, query có thể fallback sang DirectQuery. Khi đó hiệu năng và độ mới có thể khác Direct Lake thuần túy.

### Trap mẫu

SQL Server on-premises không trở thành Direct Lake chỉ vì có gateway hoặc Premium. Muốn Direct Lake, dữ liệu phải nằm trong Fabric/OneLake theo kiến trúc được hỗ trợ.

## 5.3 Dataflows Gen2 và Dataflow Gen1

> [!NOTE]
> Dataflow Gen1 đang ở trạng thái legacy và không nhận đầu tư tính năng mới như Gen2.

| Tiêu chí | Dataflow Gen1 | Dataflow Gen2 |
|---|---|---|
| Nền tảng chính | Power BI/Power Platform dataflows | Microsoft Fabric Data Factory |
| Authoring | Power Query Online | Power Query Online + diagram/destination experience |
| Destination | Managed storage/ADLS tùy loại | Nhiều destination cấu hình được |
| Destination ví dụ | Power BI analytical dataflow storage | Lakehouse, Warehouse, Azure SQL, ADLS Gen2, KQL DB, Fabric SQL DB, Snowflake... |
| Use case | Tái sử dụng transformation cho Power BI | Ingest/transform/load vào Fabric và external destinations |

Không nên học thuộc rằng Dataflow Gen2 luôn chạy bằng “Fabric Spark” hoặc chỉ ghi “Delta Parquet”; implementation và destination đa dạng hơn.

### Khi nên dùng Dataflow

- nhiều report/model dùng chung logic chuẩn hóa;
- cần centralize Power Query Online;
- cần load kết quả vào destination;
- cần tách data preparation khỏi PBIX.

### Khi Power Query trong Desktop có thể đủ

- một report duy nhất;
- transformation đơn giản;
- không cần reuse/governance;
- không có Fabric capacity phù hợp.

---

# 6. REAL-WORLD SCENARIO CASE STUDIES

## Case Study 1 — Retail access theo vùng/cửa hàng

### Yêu cầu

- HQ xem toàn bộ.
- Regional Manager xem các cửa hàng trong vùng.
- Store Manager chỉ xem cửa hàng của mình.
- Consumer chỉ đọc report qua App.

### Thiết kế đề xuất

```text
DimUserAccess
- UserUPN
- StoreID

DimStore
- StoreID
- Region

FactSales
- StoreID
- DateKey
- ProductKey
- SalesAmount
```

Relationships:

```text
DimUserAccess (*) → (1) DimStore (1) → (*) FactSales
```

RLS filter trên `DimUserAccess`:

```dax
DimUserAccess[UserUPN] = USERPRINCIPALNAME()
```

### Điểm phải nhớ

- Relationship phải truyền filter đúng hướng đến FactSales.
- Store Manager trong workspace phải là **Viewer**, không phải Contributor.
- Admin/Member/Contributor không bị RLS hạn chế.
- App audience kiểm soát content nào được hiển thị, **không thay thế RLS**.
- Với HQ, có thể dùng một mapping row cho tất cả store hoặc một role/thiết kế phù hợp khác.
- Guest B2B cần kiểm tra giá trị thực tế của `USERPRINCIPALNAME()`.

### Câu hỏi

Store Manager thấy dữ liệu cửa hàng khác dù đã nằm trong RLS role. Nguyên nhân có khả năng cao nhất trong các lựa chọn?

A. Report có slicer  
B. Store Manager là Contributor trong workspace  
C. Semantic model dùng Import  
D. App có nhiều audience  

**Đáp án:** B.

---

## Case Study 2 — Financial reporting theo fiscal year

### Yêu cầu

- Fiscal year bắt đầu 01/04.
- Cần FYTD và so sánh cùng kỳ.
- Account balance là semi-additive theo thời gian.

### Date table

```dax
DimDate =
ADDCOLUMNS(
    CALENDAR(DATE(2020, 1, 1), DATE(2030, 12, 31)),
    "Fiscal Year",
        YEAR([Date]) + IF(MONTH([Date]) >= 4, 1, 0),
    "Fiscal Month",
        IF(MONTH([Date]) >= 4, MONTH([Date]) - 3, MONTH([Date]) + 9),
    "Fiscal Quarter",
        "FQ" & ROUNDUP(
            DIVIDE(
                IF(MONTH([Date]) >= 4, MONTH([Date]) - 3, MONTH([Date]) + 9),
                3
            ),
            0
        )
)
```

```dax
Revenue FYTD =
TOTALYTD(
    [Revenue],
    DimDate[Date],
    "3/31"
)
```

### Semi-additive balance

```dax
Ending Balance =
VAR LastVisibleDate =
    MAX(DimDate[Date])
RETURN
    CALCULATE(
        SUM(FactBalance[Balance]),
        DimDate[Date] = LastVisibleDate
    )
```

Nếu không phải ngày nào cũng có snapshot, cân nhắc `LASTNONBLANKVALUE` hoặc tìm ngày cuối có dữ liệu.

---

## Case Study 3 — Manufacturing monitoring

### Thiết kế

- DirectQuery cho dữ liệu vận hành cần độ mới cao.
- Import/aggregation cho phân tích lịch sử.
- Automatic page refresh cho trang DirectQuery/Direct Lake.
- Gauge/KPI/Card được pin lên dashboard nếu cần data alert.
- Subscription cho bản chụp theo lịch.
- Với cảnh báo near-real-time phức tạp trong Fabric, cân nhắc Real-Time Intelligence/Activator ngoài phạm vi cốt lõi PL-300.

### Điểm phải sửa so với tài liệu cũ

- Data alert **không nên được học là “Import mode only”**.
- Alert chỉ đặt trên dashboard tile hỗ trợ như gauge, KPI, card và được đánh giá khi dữ liệu tile refresh.
- Automatic page refresh:
  - Import: không hỗ trợ.
  - Shared capacity: fixed interval thường có minimum cao hơn, change detection không hỗ trợ.
  - Dedicated capacity: có thể cho interval ngắn và change detection theo cấu hình admin.
- “15 phút” không tự động hợp lệ ở mọi workspace; phải xét capacity và admin settings.

---

# 7. HANDS-ON MASTERY LABS

Các lab dưới đây biến kiến thức 00–05 thành kỹ năng thao tác. Không nên đăng ký thi nếu chưa tự hoàn thành phần lớn mà không nhìn hướng dẫn.

## Lab 1 — Power Query, profiling và folding

1. Kết nối một relational source và một file.
2. Bật Column quality, distribution và profile.
3. Chuyển profiling từ 1.000 row sang entire dataset khi phù hợp.
4. Lọc row và bỏ column càng sớm càng tốt.
5. Merge, Append, Reference và Duplicate ít nhất một lần.
6. Kiểm tra View Native Query/Query Plan ở các step có thể.
7. Tạo parameter cho server/database.
8. Tắt Enable Load cho staging query.

**Pass:** Giải thích được step nào fold, step nào có thể phá folding và vì sao.

## Lab 2 — Star schema và date role

1. Tạo DimDate liên tục, unique, không blank.
2. Mark as Date Table.
3. Tạo 1:* single-direction relationships.
4. Tạo inactive relationship cho ShipDate.
5. Viết measure dùng `USERELATIONSHIP`.
6. Ẩn technical key khỏi report authoring experience.

**Pass:** Không có ambiguous path; giải thích được grain của từng table.

## Lab 3 — DAX measure pack

Tạo tối thiểu:

- Revenue
- Cost
- Profit
- Margin %
- Orders
- Customers
- Average Order Value
- Revenue YTD/FYTD
- Revenue LY
- YoY %
- Rank within selected products
- % of selected total
- Ending balance
- Sales by Ship Date

**Pass:** Measure phản ứng đúng với slicer và bạn giải thích được filter context.

## Lab 4 — Report usability

Tạo ba trang:

1. Executive Overview
2. Product/Region Analysis
3. Customer/Order Drillthrough

Bắt buộc có:

- theme;
- conditional formatting;
- custom tooltip;
- bookmark toggle;
- sync slicer;
- edit interactions;
- drillthrough button;
- mobile layout;
- alt text và tab order;
- một visual calculation;
- một AI visual phù hợp.

## Lab 5 — Service, App và refresh

1. Publish vào team workspace.
2. Tạo App với ít nhất hai audience.
3. Cấu hình scheduled refresh.
4. Mô tả rõ khi nào gateway cần/không cần.
5. Pin KPI lên dashboard.
6. Cấu hình data alert nếu tenant cho phép.
7. Cấu hình subscription.
8. Cấp Build permission cho một test user và giải thích tác dụng.

## Lab 6 — RLS validation

1. Tạo static RLS.
2. Tạo dynamic RLS với mapping table.
3. Gán user/security group vào role trong Service.
4. Test as role.
5. Test một Viewer, một Contributor và một user không thuộc role.
6. Kiểm tra guest B2B nếu môi trường có.
7. Ghi lại expected result và actual result.

**Pass:** Viewer thấy đúng row; Contributor không được dùng làm consumer RLS.

---

# 8. FULL MOCK EXAM — 60 QUESTIONS

## Hướng dẫn làm bài

- **Thời gian mô phỏng:** 100 phút.
- **Số câu:** 60.
- **Điểm mục tiêu luyện tập:** từ 80% trở lên và không domain nào dưới 75%.
- **Điểm đậu chính thức:** 700/1000 scaled score; không quy đổi trực tiếp thành 42/60.
- Làm toàn bộ câu hỏi trước khi mở Answer Key.
- Không tra tài liệu trong lượt đầu; lượt hai có thể luyện kỹ năng tìm Microsoft Learn.

> Mock exam này là tài liệu luyện tập, không phải câu hỏi chính thức của Microsoft.
> Phân bố chữ cái đáp án không được hiệu chỉnh như psychometric exam; tuyệt đối không đoán theo pattern A/B/C/D. Hãy tự xáo trộn option nếu làm lại lần hai.

---

## DOMAIN 1: PREPARE THE DATA (15 questions)

### Question 1

Bạn cần merge SQL Server nội bộ với Excel nội bộ trong Power Query và gặp `Formula.Firewall`. Cách xử lý nào bảo mật nhất?

A. Đặt mọi nguồn thành Public  
B. Tắt toàn bộ privacy checks  
C. Phân loại đúng nguồn và đặt mức privacy tương thích, ví dụ Organizational nếu cả hai thực sự là dữ liệu nội bộ  
D. Hard-code credentials vào M code

---

### Question 2

Bạn có table với 10 million rows. Khi profiling, bạn thấy Column Quality hiển thị 0% errors. Tuy nhiên, user báo có invalid values. Nguyên nhân là gì?

A. Column profiling bị disabled  
B. Profiling chỉ dựa trên first 1,000 rows (default)  
C. Data type sai  
D. Query folding không hoạt động

---

### Question 3

Bạn đã tạo parameter `ServerName` để chuyển Dev/Test/Prod. Bước tiếp theo là gì?

A. Dùng parameter trong `Source` step, ví dụ `Sql.Database(ServerName, DatabaseName)`  
B. Tạo measure tham chiếu parameter  
C. Chỉ publish parameter lên Service  
D. Restart Desktop

---

### Question 4

Điểm khác biệt chính giữa Reference và Duplicate Query là gì?

A. Reference tạo query mới phụ thuộc output của query gốc; Duplicate sao chép steps tại thời điểm tạo và sau đó độc lập  
B. Reference luôn bảo đảm source chỉ chạy một lần  
C. Duplicate không thể Enable Load  
D. Reference không thể thêm transform mới

---

### Question 5

Fact table có 50 triệu row nhưng business chỉ cần daily totals. Giải pháp nào thường tối ưu nhất?

A. Import toàn bộ rồi dùng calculated column  
B. Aggregate tại source hoặc trong Power Query trước khi load, đồng thời duy trì query folding nếu có thể  
C. Tạo 50 triệu measure  
D. Chỉ hide các row chi tiết

---

### Question 6

DirectQuery mode có hạn chế nào sau đây?

A. Không hỗ trợ relationships  
B. Không hỗ trợ tất cả Power Query transformations  
C. Không hỗ trợ measures  
D. Không hỗ trợ slicers

---

### Question 7

Bạn cần merge 2 tables: Orders (10K rows) và Customers (1K rows). Join type nào để giữ TẤT CẢ orders, kể cả các order không có customer match?

A. Inner Join  
B. Left Outer Join  
C. Right Outer Join  
D. Full Outer Join

---

### Question 8

Unpivot transformation hữu ích trong trường hợp nào?

A. Chuyển đổi tall table sang wide table  
B. Chuyển đổi wide table (nhiều columns) sang tall table (ít columns, nhiều rows)  
C. Aggregate dữ liệu  
D. Filter rows

---

### Question 9

Query Folding là gì và tại sao quan trọng với DirectQuery?

A. Compression technique cho data model  
B. Pushing transformations back to data source for better performance  
C. Combining multiple queries into one  
D. Caching mechanism

---

### Question 10

Bạn muốn disable loading cho intermediate query chỉ dùng cho transformations. Cách nào ĐÚNG?

A. Delete query sau khi transform  
B. Right-click query → uncheck "Enable Load"  
C. Set query privacy level private  
D. Hide query từ Report view

---

### Question 11

Hai table cần relationship dựa trên `OrderID + ProductID`. Power BI relationship chuẩn dùng một column ở mỗi phía. Bạn nên làm gì?

A. Chọn đồng thời hai column trong hộp thoại relationship  
B. Tạo một composite/surrogate key nhất quán ở cả hai table, ưu tiên trong source hoặc Power Query, rồi tạo relationship trên key đó  
C. Bật bidirectional filtering  
D. Dùng measure làm relationship key

---

### Question 12

Web API dùng API key dưới dạng query parameter. Cách nào tránh hard-code secret trong M?

A. Ghi key vào custom column  
B. Dùng `Web.Contents(..., [ApiKeyName="api_key"])`, chọn Web API authentication và nhập giá trị key trong credential dialog  
C. Đặt key trong report title  
D. Luôn cần gateway

---

### Question 13

Bạn đổi một text column chứa ngày theo locale `dd/MM/yyyy` sang Date và nhận nhiều import errors. Bước xử lý phù hợp nhất là gì?

A. Dùng Change Type → Using Locale với locale phù hợp, sau đó kiểm tra/replace hoặc loại row lỗi theo yêu cầu  
B. Tắt query folding  
C. Chuyển toàn bộ column thành Binary  
D. Đặt Privacy Level = Public

---

### Question 14

Remove Errors transformation làm gì?

A. Sửa lỗi tự động  
B. Xóa rows có giá trị error  
C. Replace errors với null  
D. Highlight errors

---

### Question 15

Transposing data làm gì?

A. Sort data  
B. Rotate data: rows become columns và columns become rows  
C. Filter data  
D. Aggregate data

---

## DOMAIN 2: MODEL THE DATA (15 questions)

### Question 16

Bạn dùng một custom date table cho time intelligence. Điều kiện nào đúng nhất?

A. Date column phải unique, không null, liên tục trong khoảng cần phân tích; sau đó Mark as Date Table bằng date column phù hợp  
B. Chỉ cần đặt tên table là Date  
C. Phải có bidirectional relationship  
D. Date column phải là Text

---

### Question 17

Role-playing dimension là gì?

A. Dimension với security roles  
B. Single physical table đóng nhiều logical roles (ví dụ: Date table cho OrderDate và ShipDate)  
C. Dimension với calculated columns  
D. Dimension trong multiple languages

---

### Question 18

Relationship cardinality 1:* nghĩa là gì?

A. One-to-One  
B. One-to-Many  
C. Many-to-Many  
D. Many-to-One

---

### Question 19

Cross-filter direction "Both" có nhược điểm gì?

A. Chậm hơn single direction  
B. Có thể tạo ambiguous paths và performance issues  
C. Không hỗ trợ calculated columns  
D. Chỉ hoạt động với Import mode

---

### Question 20

Calculated Column vs Measure: Khi nào dùng Calculated Column?

A. Khi cần aggregation dynamic theo context  
B. Khi cần giá trị cố định per row, dùng trong slicers/filters  
C. Khi cần tính toán complex DAX  
D. Khi cần optimize memory

---

### Question 21

Hàm CALCULATE làm gì?

A. Tính tổng simple aggregation  
B. Modify filter context rồi evaluate expression  
C. Tạo calculated columns  
D. Iterate qua table

---

### Question 22

TOTALYTD vs SAMEPERIODLASTYEAR khác nhau thế nào?

A. TOTALYTD tính từ đầu năm đến nay, SAMEPERIODLASTYEAR shift dates về năm trước  
B. TOTALYTD cho quarters, SAMEPERIODLASTYEAR cho years  
C. TOTALYTD nhanh hơn  
D. Không khác nhau

---

### Question 23

Semi-additive measure là gì?

A. Measure chỉ aggregate một phần data  
B. Measure không thể sum across all dimensions (ví dụ: balance sheets)  
C. Measure với VAR statement  
D. Measure calculate một lần

---

### Question 24

Signature đầy đủ của `RANKX` theo thứ tự nào?

A. `RANKX(table, expression, [value], [order], [ties])`  
B. `RANKX(expression, table, order, ties)`  
C. `RANKX(table, order, expression)`  
D. `RANKX(value, table, ties)`

---

### Question 25

Calculation Groups dùng để làm gì và có thể tạo ở đâu?

A. Áp dụng calculation item như YTD/LY/YoY cho nhiều explicit measure; có thể tạo trong Model view của Power BI Desktop hoặc dùng external tools/TMDL  
B. Thay thế toàn bộ relationship  
C. Tạo RLS group  
D. Chỉ sắp xếp measure folder

---

### Question 26

VAR trong DAX có lợi ích gì?

A. Làm code dài hơn  
B. Cache intermediate results, improve readability và performance  
C. Tạo variables global  
D. Không có lợi ích

---

### Question 27

Performance Analyzer metric nào chỉ thời gian DAX query execution?

A. Visual Display  
B. DAX Query  
C. Other  
D. Data Refresh

---

### Question 28

Hide column có tác dụng gì?

A. Giảm memory usage  
B. Ẩn khỏi user nhưng vẫn tồn tại trong model  
C. Xóa column khỏi model  
D. Prevent column từ being used in relationships

---

### Question 29

Sort by Column property dùng khi nào?

A. Khi muốn sort theo alphabetical  
B. Khi sort order không theo giá trị column (ví dụ: month names sort by month number)  
C. Khi muốn hide column  
D. Khi create hierarchy

---

### Question 30

Data Category property quan trọng cho loại data nào?

A. Numeric data  
B. Geographic data (Country, City, Latitude, Longitude)  
C. Date data  
D. Text data

---

## DOMAIN 3: VISUALIZE & ANALYZE (15 questions)

### Question 31

Visual nào TỐT NHẤT để hiển thị xu hướng doanh thu theo thời gian?

A. Pie Chart  
B. Line Chart  
C. Scatter Chart  
D. Gauge Chart

---

### Question 32

Conditional Formatting có thể áp dụng cho gì?

A. Chỉ background colors  
B. Background colors, font colors, data bars, icons  
C. Chỉ numeric columns  
D. Chỉ measures

---

### Question 33

Slicer type nào cho phép chọn date range nhanh?

A. List Slicer  
B. Dropdown Slicer  
C. Between Slicer (cho numeric/date ranges)  
D. Tile Slicer

---

### Question 34

Bookmark dùng để làm gì?

A. Lưu trạng thái report (filters, visibility, sort) để navigation  
B. Export data  
C. Share report  
D. Print report

---

### Question 35

Custom Tooltip khác standard tooltip thế nào?

A. Hiển thị nhiều thông tin hơn với thiết kế tùy chỉnh  
B. Chỉ hiển thị measure values  
C. Không thể format  
D. Chỉ hoạt động với bar charts

---

### Question 36

Edit Interactions setting "None" làm gì?

A. Prevent visual từ being filtered/highlighted bởi slicers/other visuals  
B. Disable all interactions permanently  
C. Hide visual  
D. Lock visual position

---

### Question 37

Sync Slicers feature dùng khi nào?

A. Khi muốn slicer áp dụng cho multiple pages  
B. Khi muốn duplicate slicers  
C. Khi muốn hide slicers  
D. Khi muốn lock slicer selections

---

### Question 38

Drillthrough navigation khác Drill Down thế nào?

A. Drillthrough chuyển đến detail page, Drill Down expand hierarchy trong cùng visual  
B. Drillthrough nhanh hơn  
C. Drill Down chỉ cho tables  
D. Không khác nhau

---

### Question 39

Mobile Layout feature làm gì?

A. Tự động resize report cho mobile  
B. Cho phép design riêng layout cho mobile devices  
C. Export report thành mobile app  
D. Optimize cho tablets

---

### Question 40

Accessibility feature nào QUAN TRỌNG NHẤT cho screen readers?

A. Alt Text cho visuals  
B. Color themes  
C. Font sizes  
D. Page backgrounds

---

### Question 41

Automatic Page Refresh hỗ trợ storage mode nào trong scenario thông dụng?

A. Import only  
B. DirectQuery, Direct Lake và một số mixed/live connection scenarios; không hỗ trợ visual chỉ dựa trên Import table  
C. Chỉ Excel  
D. Chỉ paginated report

---

### Question 42

Paginated Report khác Power BI Report thế nào?

A. Paginated Reports pixel-perfect, print-friendly, table-based; Power BI Reports interactive, visual-centric  
B. Paginated Reports nhanh hơn  
C. Power BI Reports chỉ cho desktop  
D. Không khác nhau

---

### Question 43

Decomposition Tree visual hữu ích cho gì?

A. Hiển thị hierarchical data với user-selected drill path  
B. Show key influencers  
C. Display narratives  
D. Answer natural language queries

---

### Question 44

Forecasting trong Power BI yêu cầu gì?

A. Categorical data  
B. Time series data với continuous dates  
C. Multiple measures  
D. Premium license

---

### Question 45

Anomaly Detection phát hiện gì?

A. Data quality errors  
B. Unexpected patterns/variations trong time series data  
C. Security breaches  
D. Performance issues

---

## DOMAIN 4: MANAGE & SECURE (15 questions)

### Question 46

Workspace roles nào có thể chỉnh sửa content?

A. Chỉ Viewer  
B. Contributor, Member và Admin  
C. Chỉ Contributor  
D. Viewer và Contributor

---

### Question 47

App distribution khác Share report thế nào?

A. App đóng gói nhiều reports/dashboards, controlled navigation; Share chỉ 1 item  
B. App miễn phí  
C. Share an toàn hơn  
D. Không khác nhau

---

### Question 48

Data Alert chuẩn của Power BI được cấu hình ở đâu?

A. Trên mọi report visual trong Desktop  
B. Trên dashboard tile hỗ trợ như gauge, KPI hoặc card; alert được đánh giá khi dữ liệu tile refresh  
C. Chỉ trên paginated report  
D. Chỉ trên DirectQuery report page

---

### Question 49

Scheduled Refresh frequency tối đa cho Pro license?

A. 1 lần/ngày  
B. 8 lần/ngày  
C. 48 lần/ngày  
D. Unlimited

---

### Question 50

Gateway loại nào cần cho enterprise scheduled refresh?

A. Personal Gateway  
B. Standard (Enterprise) Gateway  
C. Cloud Gateway  
D. Không cần gateway

---

### Question 51

Pattern dynamic RLS phổ biến nhất để lọc theo định danh đăng nhập là gì?

A. So sánh mapping column với `USERPRINCIPALNAME()` và bảo đảm relationship truyền filter đúng  
B. Dùng `CURRENTUSER()`  
C. Dùng report title  
D. Chỉ dùng App audience

---

### Question 52

RLS áp dụng cho workspace role nào?

A. Admin  
B. Member  
C. Contributor  
D. Viewer

---

### Question 53

Sensitivity Labels dùng để làm gì?

A. Classify và protect data based on sensitivity  
B. Color-code reports  
C. Tag items cho search  
D. Organize workspaces

---

### Question 54

Promoted và Certified khác nhau thế nào?

A. Promoted là self-endorsement của content owner/người có quyền phù hợp; Certified là endorsement chính thức do người được tổ chức ủy quyền thực hiện  
B. Certified chỉ dành cho DirectQuery  
C. Promoted tự động bật RLS  
D. Không có khác biệt

---

### Question 55

Publish to Web feature có rủi ro gì?

A. Chậm performance  
B. Data trở thành public, accessible bởi anyone với link  
C. Chỉ hoạt động với Import mode  
D. Không có rủi ro

---

### Question 56

Lineage view trong Power BI Service hiển thị gì?

A. Dependencies giữa semantic models, reports, dashboards  
B. Data quality metrics  
C. User activity logs  
D. Cost analysis

---

### Question 57

Khi nào cần On-premises Data Gateway?

A. Kết nối cloud data sources  
B. Kết nối on-premises data sources từ Power BI Service  
C. Connect đến Excel files  
D. Không bao giờ cần

---

### Question 58

Deployment Pipelines được hỗ trợ trong lựa chọn nào?

A. Chỉ Power BI Pro shared workspace  
B. Premium/Fabric capacity và Premium Per User (PPU) workspace phù hợp  
C. Chỉ My Workspace  
D. Chỉ Power BI Report Server

---

### Question 59

Bạn muốn một analyst tạo report mới từ semantic model nhưng không sửa semantic model. Quyền nào cần cấp?

A. Build permission  
B. Workspace Admin  
C. Reshare only  
D. Sensitivity label

---

### Question 60

Subscription feature gửi gì?

A. Link đến report  
B. Snapshot của report/dashboard qua email  
C. Data export  
D. Notification alerts

---

# ANSWER KEY & EXPLANATIONS

### Question 1 — C

Privacy level phải phản ánh độ nhạy thực tế. Không nên đổi thành Public hoặc tắt privacy chỉ để hết lỗi.


### Question 2 — B

Mặc định Power Query chỉ profile 1,000 rows đầu. Phải click "Column profiling based on entire dataset" để scan toàn bộ data.


### Question 3 — A

Parameter phải được tham chiếu trong Power Query source/transform step; chỉ tạo parameter chưa làm connection thay đổi.


### Question 4 — A

Reference giúp tái sử dụng logic, nhưng Power Query không bảo đảm caching hay chỉ truy vấn source một lần; evaluation phụ thuộc dependency và engine.


### Question 5 — B

Giảm granularity trước khi load làm model nhỏ hơn. Nếu chi tiết vẫn cần cho use case khác, phải thiết kế aggregation/composite model phù hợp.


### Question 6 — B

DirectQuery có hạn chế về transformations (một số operations không fold được về source). Import mode hỗ trợ đầy đủ transformations hơn.


### Question 7 — B

Left Outer Join giữ tất cả rows từ left table (Orders), matching rows từ right table (Customers), nulls cho non-matches.


### Question 8 — B

Unpivot chuyển columns thành rows (normalize data), ví dụ: Jan/Feb/Mar columns → Month column + Value column.


### Question 9 — B

Query folding dịch M code thành native SQL query, thực hiện ở source thay vì Power BI → faster, especially với DirectQuery.


### Question 10 — B

"Enable Load" OFF giữ query trong Power Query để reference nhưng không load vào model → tiết kiệm memory.


### Question 11 — B

Relationship được định nghĩa giữa một column ở mỗi table. Key ghép phải được materialize nhất quán; cần tránh collision và data type không phù hợp.


### Question 12 — B

`ApiKeyName` chứa tên parameter, không chứa secret. Nếu API yêu cầu custom header, có thể dùng `Headers`, nhưng cần quản lý credential/secret an toàn theo connector và môi trường.


### Question 13 — A

Lỗi import thường đến từ format/locale hoặc giá trị không hợp lệ. Phải xác định nguyên nhân trước khi xóa row.


### Question 14 — B

Remove Errors xóa hoàn toàn rows chứa error values. Alternatives: Replace Errors (replace với value khác).


### Question 15 — B

Transpose hoán đổi rows/columns (matrix transpose). Useful khi headers nằm trong rows cần đưa lên columns.


### Question 16 — A

Mark as Date Table xác nhận custom date table và column ngày hợp lệ; relationship với fact vẫn cần được cấu hình đúng.


### Question 17 — B

Role-playing dimension dùng 1 table cho nhiều relationships (active + inactive), dùng USERELATIONSHIP() để activate inactive relationships.


### Question 18 — B

1:* (One-to-Many) là phổ biến nhất: 1 row trong dimension table khớp nhiều rows trong fact table.


### Question 19 — B

Bi-directional filtering có thể gây ambiguity trong query paths và performance degradation. Nên dùng single direction khi possible.


### Question 20 — B

Calculated columns computed at refresh time, stored per row → good for filtering/slicing. Measures computed at query time → dynamic aggregations.


### Question 21 — B

CALCULATE là hàm quan trọng nhất DAX: thay đổi filter context rồi tính expression trong context mới.


### Question 22 — A

TOTALYTD = Year-to-date accumulation. SAMEPERIODLASTYEAR = Same date range but previous year.


### Question 23 — B

Semi-additive measures (như Account Balance) không thể sum across time — phải dùng LASTDATE/LASTNONBLANK để lấy giá trị cuối period.


### Question 24 — A

Tham số `value` là optional nhưng nằm trước `order` và `ties`.


### Question 25 — A

Calculation groups dùng `SELECTEDMEASURE()` và giúp giảm số lượng measure lặp lại. Không còn đúng khi nói chỉ tạo được bằng Tabular Editor.


### Question 26 — B

VAR lưu intermediate result trong phạm vi expression, cải thiện readability/debug và có thể tránh tính lại expression; dùng khi làm code rõ hơn.


### Question 27 — B

Performance Analyzer breakdown: DAX Query (time running DAX), Visual Display (rendering), Other (misc).


### Question 28 — B

Hide chỉ ẩn khỏi Field List, column vẫn trong model và tốn memory. Để save memory phải Remove trong Power Query.


### Question 29 — B

Sort by Column cho phép sort column A theo values của column B (ví dụ: "January" sort theo 1, "February" sort theo 2).


### Question 30 — B

Data Category (Country, City, State, Latitude, Longitude) giúp Map visuals recognize và plot correctly.


### Question 31 — B

Line charts ideal cho time series trends. Pie charts cho proportions, scatter cho relationships, gauge cho KPIs.


### Question 32 — B

Conditional Formatting hỗ trợ: background color, font color, data bars, icons — dựa trên rules, scales, hoặc field values.


### Question 33 — C

Between slicer cho phép input min/max values, perfect cho date ranges hoặc numeric ranges.


### Question 34 — A

Bookmarks capture current state (filters, slicers, visual visibility, sort) → dùng cho navigation, toggle views, storytelling.


### Question 35 — A

Custom tooltips là report pages design riêng, hiển thị khi hover — rich formatting, multiple visuals, detailed info.


### Question 36 — A

Interaction = None means visual không phản ứng với filters/highlights từ slicer hoặc visual khác — useful cho reference visuals.


### Question 37 — A

Sync Slicers cho phép 1 slicer control filters across multiple pages — configure trong Sync Slicers pane (sync + visible options).


### Question 38 — A

Drillthrough = navigate to dedicated detail page với filters từ source visual. Drill Down = expand hierarchy levels (Year→Quarter→Month) trong cùng visual.


### Question 39 — B

Mobile Layout cho phép arrange visuals specifically cho phone screen orientation — separate từ desktop layout.


### Question 40 — A

Alt Text mô tả visual content cho screen readers — critical cho visually impaired users. Cũng cần tab order và accessible titles.


### Question 41 — B

Fixed interval/change detection còn phụ thuộc capacity. Shared capacity thường không hỗ trợ change detection và có minimum interval cao hơn dedicated capacity.


### Question 42 — A

Paginated Reports (.rdl) cho invoices, statements — precise layout, multi-page tables. Power BI Reports (.pbix) cho interactive dashboards.


### Question 43 — A

Decomposition Tree cho phép users tự chọn thứ tự drill down qua dimensions, với AI split gợi ý best next dimension.


### Question 44 — B

Forecasting cần time series (line chart với date axis), sufficient historical data, regular intervals. Không working với categorical data.


### Question 45 — B

Anomaly Detection (Analytics pane) dùng AI để identify points deviating từ expected pattern trong time series.


### Question 46 — B

Viewer là role đọc. Admin, Member và Contributor đều có quyền edit ở các mức khác nhau.


### Question 47 — A

Apps package multiple items với curated navigation, curated distribution. Share là ad-hoc sharing một item.


### Question 48 — B

Không nên học “Import mode only”. Visual từ streaming semantic model được pin từ report cũng có thể hỗ trợ; custom streaming tile tạo trực tiếp có giới hạn riêng.


### Question 49 — B

Pro = max 8 refreshes/day. PPU/Premium/Fabric capacity = tối đa 48 scheduled refreshes/day.


### Question 50 — B

Standard Gateway cho enterprise (multi-user, scheduled refresh, clustering). Personal Gateway chỉ cho individual, limited features.


### Question 51 — A

`USERNAME()` cũng tồn tại nhưng UPN thường phù hợp hơn trong Service. Phải kiểm tra giá trị thực tế, đặc biệt với guest B2B.


### Question 52 — D

Chỉ Viewer role bị enforce RLS. Admin/Member/Contributor bypass RLS (see all data).


### Question 53 — A

Sensitivity Labels (Microsoft Purview) classify data (Public, Internal, Confidential) và enforce protection policies.


### Question 54 — A

Certification cần governance process và authorized reviewers; endorsement không thay thế permission hoặc security.


### Question 55 — B

Publish to Web tạo public URL — ANYONE với link có thể access data. KHÔNG dùng cho sensitive/confidential data.


### Question 56 — A

Lineage view shows data flow: sources → semantic models → reports → dashboards — useful cho impact analysis và governance.


### Question 57 — B

Gateway bridge giữa Power BI Service (cloud) và on-premises data (SQL Server, files) cho scheduled refresh và DirectQuery.


### Question 58 — B

PPU hỗ trợ deployment pipelines. Quyền truy cập content trong PPU workspace vẫn chịu yêu cầu PPU.


### Question 59 — A

Build cho phép tạo content mới, Analyze in Excel và một số thao tác trên semantic model. Build không tự động bỏ qua RLS.


### Question 60 — B

Subscriptions gửi email theo lịch với snapshot và link; tùy loại content/license có thể hỗ trợ attachment và các tùy chọn khác.


# 9. LAST-MINUTE REVIEW & READINESS GATE

## 9.1 Ngày trước thi

### Chỉ ôn lại

- Storage modes và query folding.
- Star schema, relationship, Date table.
- `CALCULATE`, filter modifiers, time intelligence.
- Measure vs calculated column/table vs calculation group vs visual calculation.
- Visual selection, filter scope, drillthrough, bookmarks.
- Workspace/App/distribution.
- Refresh, gateway, Build permission.
- RLS roles và group membership.
- Data alert vs subscription.
- Copilot requirements.
- Các ghi chú sửa sai và cập nhật trong bộ file `PL-300_Domain*`.

### Không nên làm

- Học một chủ đề hoàn toàn mới.
- Làm nhiều mock liên tục đến khuya.
- Học thuộc đáp án mà không giải thích được.
- Dựa vào một số câu/điểm dự đoán cố định.

## 9.2 Chiến thuật phòng thi

1. Đọc từ khóa `MOST`, `FIRST`, `LEAST effort`, `MINIMUM required`, `Choose all`.
2. Xác định constraint trước khi nhìn đáp án.
3. Loại đáp án vi phạm license, storage mode, security hoặc scope.
4. Làm câu chắc trước; flag câu cần review.
5. Với case study, đọc câu hỏi rồi tìm đúng requirement trong case.
6. Không để trống vì Microsoft không phạt đoán.
7. Microsoft Learn có thể dùng trong role-based exam, nhưng timer vẫn chạy; chỉ tìm câu có giá trị cao bằng keyword ngắn.
8. Kiểm tra lại multi-select và câu hỏi có nhiều phần.

## 9.3 Readiness Gate

Chỉ nên đặt lịch khi đạt phần lớn các tiêu chí:

### Kiến thức

- [ ] Giải thích được mọi objective trong Skills Outline 20/04/2026.
- [ ] Không còn nhầm Dataset với Semantic Model trong ngữ cảnh hiện hành.
- [ ] Hiểu licensing/capacity của Copilot, deployment pipelines và refresh.
- [ ] Giải thích được vì sao ba đáp án sai trong câu scenario.

### Hands-on

- [ ] Hoàn thành sáu lab ở Phần 7.
- [ ] Tự xây một report từ data thô đến App/RLS.
- [ ] Đã dùng Power BI Desktop và Power BI Service.
- [ ] Đã test RLS bằng Viewer.
- [ ] Đã dùng Performance Analyzer và DAX Query View.

### Thi thử

- [ ] Mock 60 câu đạt ≥80% trong 100 phút.
- [ ] Không domain nào dưới 75%.
- [ ] Microsoft Practice Assessment đạt mức ổn định qua ít nhất hai lần cách nhau.
- [ ] Đã mở Exam Sandbox.
- [ ] Có error log phân loại lỗi: knowledge, reading, licensing, UI, DAX/modeling.

> Ngưỡng 75–80% là khuyến nghị tạo biên an toàn, không phải quy định đậu của Microsoft.

---

# 10. OFFICIAL MICROSOFT SOURCES

Các liên kết nên kiểm tra trước ngày thi:

- PL-300 Study Guide / Skills Measured:  
  https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300

- Certification page và Practice Assessment:  
  https://learn.microsoft.com/en-us/credentials/certifications/data-analyst-associate/

- Exam duration and experience:  
  https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience

- Exam scoring:  
  https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports

- Copilot overview and requirements:  
  https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction  
  https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-power-bi-desktop

- Deployment pipelines / PPU:  
  https://learn.microsoft.com/en-us/fabric/enterprise/powerbi/service-premium-per-user-faq

- Direct Lake:  
  https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview  
  https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-how-it-works

- Dataflow Gen2 destinations:  
  https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-data-destinations-and-managed-settings

- Automatic page refresh:  
  https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-automatic-page-refresh

- Data alerts:  
  https://learn.microsoft.com/en-us/power-bi/create-reports/service-set-data-alerts

- Scheduled refresh:  
  https://learn.microsoft.com/en-us/power-bi/connect-data/refresh-data

- RLS:  
  https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security

- Build permission:  
  https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-build-permissions

- Q&A retirement notice:  
  https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-q-and-a

- Web.Contents/API key:  
  https://learn.microsoft.com/en-us/powerquery-m/web-contents

---

# CHANGE LOG CỦA FILE 05

- Cập nhật theo Skills Measured có hiệu lực 20/04/2026.
- Bỏ cam kết “90%+”, “85%+” và “100% coverage”.
- Sửa Copilot capacity, tenant setting và trạng thái GA/Preview.
- Bổ sung Q&A retirement tháng 12/2026.
- Sửa Deployment Pipelines: **PPU có hỗ trợ**.
- Sửa Direct Lake: framing, automatic updates và fallback.
- Viết lại Dataflows Gen2 vs Gen1 theo destination hiện hành.
- Sửa Data Alerts: không còn mô tả “Import only”.
- Sửa Automatic Page Refresh theo storage mode/capacity.
- Sửa Reference Query: không bảo đảm source chỉ chạy một lần.
- Sửa composite key: relationship dùng một column mỗi phía.
- Sửa Web API key bằng `ApiKeyName`.
- Sửa `RANKX` signature.
- Sửa Calculation Groups: có UI trong Power BI Desktop.
- Sửa workspace role edit permissions.
- Sửa dynamic RLS và Build permission.
- Tách 60 câu hỏi khỏi Answer Key để có thể thi thử thật.
- Thêm sáu hands-on labs và Readiness Gate.

---

# LỜI KẾT

Bộ file `PL-300_Domain*` có thể dùng làm **hệ thống học tập chính** cho PL-300 khi kết hợp với:

1. thực hành Power BI Desktop và Service;
2. Microsoft Practice Assessment;
3. Exam Sandbox;
4. việc kiểm tra Microsoft Learn sát ngày thi.

Không có tài liệu nào bảo đảm đậu hoặc bảo đảm một tỷ lệ điểm. Tín hiệu sẵn sàng tốt nhất là: bạn thao tác được, giải thích được quyết định, và phân tích được vì sao các đáp án còn lại sai.
