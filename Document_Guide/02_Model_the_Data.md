# 📊 PL-300 STUDY GUIDE — Phần 2: Model the Data (25–30%)

> **Bản hiệu chỉnh:** 03/08/2026  
> **Căn cứ:** Microsoft Learn — PL-300 skills measured có hiệu lực từ 20/04/2026  
> **Nguyên tắc cập nhật:** Giữ nguyên cấu trúc và phong cách tài liệu gốc; sửa nội dung lỗi thời, hiệu chỉnh câu hỏi sai và bổ sung ghi chú thi cần thiết.

> **Mục tiêu**: Nắm chắc toàn bộ kiến thức về Data Modeling, DAX, và tối ưu hóa hiệu suất model trong kỳ thi PL-300.

---

# MỤC LỤC

1. [Design and Implement a Data Model](#1-design-and-implement-a-data-model)
   - 1.1 Cấu hình Table và Column Properties
   - 1.2 Role-Playing Dimensions
   - 1.3 Cardinality và Cross-filter Direction
   - 1.4 Tạo Common Date Table
   - 1.5 Calculated Columns vs Calculated Tables — khi nào dùng
2. [Create Model Calculations by Using DAX](#2-create-model-calculations-by-using-dax)
   - 2.1 Single Aggregation Measures
   - 2.2 Hàm CALCULATE
   - 2.3 Time Intelligence Measures
   - 2.4 Basic Statistical Functions
   - 2.5 Semi-additive Measures
   - 2.6 Quick Measures
   - 2.7 Calculated Tables và Calculated Columns
   - 2.8 Calculation Groups
3. [Optimize Model Performance](#3-optimize-model-performance)
   - 3.1 Loại bỏ Rows và Columns không cần thiết
   - 3.2 Performance Analyzer và DAX Query View
   - 3.3 Giảm Granularity
4. [Câu hỏi thi mô phỏng (20 câu)](#4-câu-hỏi-thi-mô-phỏng)
5. [Cheat Sheet Tổng hợp Nhanh](#5-cheat-sheet-tổng-hợp-nhanh)

---

# 1. DESIGN AND IMPLEMENT A DATA MODEL

## 1.1 Cấu hình Table và Column Properties

### 🔑 Kiến thức cốt lõi

Cấu hình đúng properties cho tables và columns giúp Power BI hiểu ngữ nghĩa dữ liệu, cải thiện UX, và ngăn người dùng dùng sai dữ liệu.

### Table Properties quan trọng:

| Property | Vị trí | Tác dụng |
|---------|--------|---------|
| **Mark as Date Table** | Table Tools → Mark as Date Table | Kích hoạt Time Intelligence DAX đầy đủ |
| **Featured Table** | Table Tools → Featured Table | Hiển thị table trong Excel Data Types |
| **Table Description** | Properties pane | Mô tả cho người dùng end-user |

### Column Properties quan trọng:

| Property | Mô tả | Ví dụ |
|---------|-------|-------|
| **Data Type** | Kiểu dữ liệu cột | Text, Whole Number, Date, ... |
| **Format** | Định dạng hiển thị | $#,##0.00 cho tiền tệ |
| **Data Category** | Phân loại ngữ nghĩa địa lý | Country, City, Latitude, Longitude, URL, Image URL |
| **Summarize By** | Cách tổng hợp mặc định | Sum, Average, Count, None |
| **Sort by Column** | Cột khác để sắp xếp | Sắp xếp tháng theo số thay vì tên |
| **Hidden** | Ẩn/hiện trong Report view | Ẩn FK columns khỏi user |
| **Is Nullable** | Cho phép null không | Validation |
| **Description** | Mô tả cột | Hướng dẫn end-user |

### Data Category — Quan trọng với địa lý!

Khi cột chứa dữ liệu địa lý, phải đặt Data Category để Map visuals hoạt động đúng:

| Cột | Data Category |
|-----|---------------|
| Country name | **Country or Region** |
| State/Province | **State or Province** |
| City name | **City** |
| Zip/Postal Code | **Postal Code** |
| Latitude | **Latitude** |
| Longitude | **Longitude** |
| Địa chỉ đầy đủ | **Address** |
| Đường dẫn hình ảnh | **Image URL** |
| Đường dẫn web | **Web URL** |

### Sort by Column — Ví dụ điển hình:

Tháng thường được lưu dạng text ("January", "February", ...). Khi sort theo tên sẽ ra thứ tự alphabetical (April, August, ...) thay vì chronological.

**Giải pháp**: Tạo cột `MonthNumber` (1–12), sau đó:
```
Chọn cột [MonthName] → Column Tools → Sort by Column → [MonthNumber]
```

### Summarize By — Tránh lỗi phổ biến:

Cột ID (CustomerID, ProductID) nên đặt **Summarize By = None** để tránh Power BI tự tính tổng khi drag vào visual.

```
Chọn cột ID → Column Tools → Summarization → Don't Summarize
```

---

## 1.2 Role-Playing Dimensions

### 🔑 Kiến thức cốt lõi

**Role-Playing Dimension** là khi một dimension table (thường là Date) được dùng nhiều lần trong fact table với các vai trò khác nhau.

### Vấn đề:

Bảng `FactSales` có 3 cột ngày:
- `OrderDate` — ngày đặt hàng
- `ShipDate` — ngày giao hàng
- `DueDate` — ngày đến hạn

Nhưng bạn chỉ có **một** bảng `DimDate`. Power BI chỉ cho phép tạo **một active relationship** giữa `DimDate` và `FactSales` tại một thời điểm.

### Giải pháp 1: Inactive Relationships + USERELATIONSHIP()

Tạo 3 relationships nhưng chỉ một active:
- `DimDate[Date]` → `FactSales[OrderDate]` (**ACTIVE**)
- `DimDate[Date]` → `FactSales[ShipDate]` (inactive)
- `DimDate[Date]` → `FactSales[DueDate]` (inactive)

Dùng `USERELATIONSHIP()` trong measures để kích hoạt relationship không active:

```dax
// Sales by Ship Date
Sales by Ship Date =
CALCULATE(
    SUM(FactSales[Revenue]),
    USERELATIONSHIP(DimDate[Date], FactSales[ShipDate])
)

// Sales by Due Date
Sales by Due Date =
CALCULATE(
    SUM(FactSales[Revenue]),
    USERELATIONSHIP(DimDate[Date], FactSales[DueDate])
)
```

### Giải pháp 2: Tạo nhiều Date Tables (Role-Playing Tables)

Tạo các Date tables mới bằng cách **Reference** từ bảng Date gốc trong Power Query:
- `DimOrderDate` (reference từ DimDate, rename)
- `DimShipDate` (reference từ DimDate, rename)
- `DimDueDate` (reference từ DimDate, rename)

Mỗi bảng có một active relationship với FactSales.

**Ưu/nhược điểm:**

| | Inactive Relationships | Multiple Date Tables |
|-|----------------------|---------------------|
| **Model size** | ✅ Nhỏ hơn | ❌ Lớn hơn (3 copies) |
| **Dễ dùng trong DAX** | ❌ Phải dùng USERELATIONSHIP | ✅ Tự nhiên hơn |
| **Hierarchies** | ✅ Một hierarchy | ❌ Nhiều hierarchies trùng nhau |
| **Best Practice** | ✅ Được khuyến nghị | Chấp nhận được |

### 💡 Ví dụ thực tế:
Công ty logistics cần phân tích theo: ngày đặt hàng, ngày lấy hàng, ngày giao hàng. Tạo 3 inactive relationships từ `DimDate` đến `FactShipments`, dùng `USERELATIONSHIP()` trong từng measure.

---

## 1.3 Cardinality và Cross-filter Direction

### 🔑 Kiến thức cốt lõi

### Cardinality (Lực quan hệ):

| Loại | Ký hiệu | Mô tả | Ví dụ |
|------|---------|-------|-------|
| **One-to-Many (1:*)** | 1→* | Phổ biến nhất — một dimension, nhiều fact | DimProduct → FactSales |
| **One-to-One (1:1)** | 1→1 | Ít dùng — hai bảng cùng granularity | DimEmployee ↔ DimEmployeeDetail |
| **Many-to-Many (*:*)** | *→* | Phức tạp — cần cẩn thận | Product ↔ Category qua bridge table |

### Cross-filter Direction:

| Hướng | Ý nghĩa | Khi nào dùng |
|-------|---------|--------------|
| **Single** | Chỉ filter từ phía "one" sang "many" | Mặc định — standard Star Schema |
| **Both (Bidirectional)** | Filter theo cả hai chiều | Cần cẩn thận — có thể tạo ambiguity |

### Bidirectional — Cần thận trọng!

Bidirectional cross-filter có thể gây:
- **Ambiguous relationships**: Power BI không biết dùng path nào
- **Circular relationships**: Lỗi vòng lặp
- **Performance issues**: Nhiều tính toán hơn

> ✅ **Best Practice**: Chỉ dùng Bidirectional khi thực sự cần thiết (VD: Many-to-Many qua bridge table). Mặc định giữ Single direction.

### Many-to-Many — Xử lý đúng cách:

**Tình huống**: Một sản phẩm thuộc nhiều danh mục, một danh mục có nhiều sản phẩm.

**Sai**: Tạo relationship trực tiếp Many-to-Many giữa DimProduct và DimCategory.

**Đúng**: Tạo Bridge Table:
```
DimProduct (1) ←→ (*) BridgeProductCategory (*) ←→ (1) DimCategory
```

Hoặc dùng tính năng Many-to-Many relationship của Power BI (Power BI tự xử lý) với Bidirectional filter trên bridge table.

### 💡 Tóm tắt nhanh:

```
Star Schema chuẩn:
  DimDate (1) ──── (*) FactSales
  DimProduct (1) ── (*) FactSales   → Cross-filter: Single (từ Dim → Fact)
  DimCustomer (1) ─ (*) FactSales

Many-to-Many qua Bridge:
  DimProduct (1) ── (*) Bridge (*) ── (1) DimCategory
                              ↑ Both directions
```

---

## 1.4 Tạo Common Date Table

### 🔑 Kiến thức cốt lõi

Bảng Date là **bắt buộc** để dùng **Time Intelligence** (YTD, QTD, MTD, SAMEPERIODLASTYEAR, etc.) trong Power BI.

### Yêu cầu của một Date Table hợp lệ:

1. ✅ Có cột `Date` kiểu **Date** (không phải DateTime)
2. ✅ **Không có ngày bị thiếu** trong khoảng thời gian phân tích (continuous)
3. ✅ **Không có ngày trùng lặp** (mỗi ngày xuất hiện đúng 1 lần)
4. ✅ Được **Mark as Date Table** trong Power BI
5. ✅ Cột `Date` phải là **unique** và **not null**

### Cách 1: Tạo bằng DAX (Recommended — phổ biến nhất trong thi)

```dax
DimDate =
ADDCOLUMNS(
    CALENDAR(DATE(2020, 1, 1), DATE(2025, 12, 31)),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month Name", FORMAT([Date], "MMMM"),
    "Month Short", FORMAT([Date], "MMM"),
    "Quarter", "Q" & QUARTER([Date]),
    "Quarter Number", QUARTER([Date]),
    "Week Number", WEEKNUM([Date]),
    "Day of Week", FORMAT([Date], "dddd"),
    "Day of Week Number", WEEKDAY([Date], 2),
    "Is Weekend", IF(WEEKDAY([Date], 2) >= 6, TRUE(), FALSE()),
    "Year Month", FORMAT([Date], "YYYY-MM"),
    "Year Quarter", YEAR([Date]) & " Q" & QUARTER([Date]),
    "FY Year", IF(MONTH([Date]) >= 7, YEAR([Date]) + 1, YEAR([Date]))  -- FY starting July
)
```

### Cách 2: CALENDARAUTO()

```dax
DimDate = ADDCOLUMNS(
    CALENDARAUTO(),    -- Tự động detect min/max date từ model
    "Year", YEAR([Date]),
    "Month", MONTH([Date])
    -- ... thêm columns
)
```

> ⚠️ `CALENDARAUTO()` tự detect khoảng ngày từ tất cả date columns trong model — thuận tiện nhưng ít kiểm soát hơn.

### Cách 3: Tạo trong Power Query (M Code)

```m
let
    StartDate = #date(2020, 1, 1),
    EndDate = #date(2025, 12, 31),
    DayCount = Duration.Days(EndDate - StartDate) + 1,
    Dates = List.Dates(StartDate, DayCount, #duration(1, 0, 0, 0)),
    DateTable = Table.FromList(Dates, Splitter.SplitByNothing(), {"Date"}),
    TypedTable = Table.TransformColumnTypes(DateTable, {{"Date", type date}}),
    WithYear = Table.AddColumn(TypedTable, "Year", each Date.Year([Date]), Int64.Type),
    WithMonth = Table.AddColumn(WithYear, "Month", each Date.Month([Date]), Int64.Type)
in
    WithMonth
```

### Mark as Date Table:

```
Chọn bảng DimDate → Table Tools → Mark as Date Table → 
Chọn cột Date (cột Date duy nhất, không duplicate, không null)
```

**Tại sao quan trọng?** Khi Mark as Date Table:
- Power BI tắt auto date/time hierarchy (gọn hơn)
- Time Intelligence functions hoạt động chính xác theo calendar
- TOTALYTD, SAMEPERIODLASTYEAR, etc. hoạt động đúng

---

## 1.5 Calculated Columns vs Calculated Tables — Khi nào dùng

### 🔑 Kiến thức cốt lõi

### Calculated Column (Cột tính toán):

**Đặc điểm:**
- Tính toán **row-by-row** trong một table
- Kết quả được **lưu vào model** (tốn RAM)
- Tính toán lúc **data refresh** (không phải lúc query)
- Viết bằng **DAX**, có row context
- Có thể dùng làm **filter, slicer, relationship key**

**Khi nào dùng:**
- Cần cột để làm filter/slicer (VD: "High/Medium/Low" category)
- Cần cột làm relationship key (composite key)
- Cần cột để sort by column
- Logic phụ thuộc row context

**Ví dụ:**
```dax
// Phân loại khách hàng
Customer Segment =
IF([Total Purchases] > 100000, "VIP",
    IF([Total Purchases] > 50000, "Premium", "Standard"))

// Full Name
Full Name = [FirstName] & " " & [LastName]

// Profit Margin
Profit Margin % = DIVIDE([Profit], [Revenue], 0)
```

### Measure (Thước đo):

**Đặc điểm:**
- Tính toán theo **filter context** hiện tại (không phải row-by-row)
- Kết quả **KHÔNG lưu vào model** — tính toán on-the-fly
- Tính toán lúc **query** (mỗi khi visual cần)
- Viết bằng **DAX**, có filter context
- Không thể dùng làm filter, slicer, key

**Khi nào dùng:**
- Aggregations (SUM, AVERAGE, COUNT, etc.)
- Tính toán phụ thuộc filter context (VD: % of total)
- Time intelligence
- KPIs và metrics

**Ví dụ:**
```dax
Total Revenue = SUM(FactSales[Revenue])
Average Order Value = AVERAGEX(FactSales, FactSales[Revenue])
Revenue % of Total = DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(DimProduct)))
```

### Calculated Table:

**Đặc điểm:**
- Tạo một **bảng mới** bằng DAX
- Bảng được lưu vào model
- Tính toán lúc refresh

**Khi nào dùng:**
- Tạo Date Table bằng DAX (CALENDAR)
- Tạo bảng tổng hợp (static summary)
- Tạo bảng what-if values
- Debugging và testing DAX

### Bảng so sánh tổng hợp:

| | Calculated Column | Measure | Calculated Table |
|-|------------------|---------|-----------------|
| **Lưu vào model** | ✅ Có | ❌ Không | ✅ Có |
| **Tính lúc** | Refresh | Query | Refresh |
| **Context** | Row context | Filter context | N/A |
| **Dùng làm slicer/filter** | ✅ Có | ❌ Không | ✅ Có (như table thường) |
| **DAX functions** | Row-aware (RELATED, etc.) | Aggregation (SUM, CALCULATE, etc.) | Table functions |
| **Tốn RAM** | ✅ Có | ❌ Không | ✅ Có |

> ✅ **Best Practice**: **Ưu tiên dùng Measures** hơn Calculated Columns khi có thể — Measures không tốn RAM và linh hoạt hơn. Chỉ dùng Calculated Column khi cần giá trị ở row-level.

---

# 2. CREATE MODEL CALCULATIONS BY USING DAX

## 2.1 Single Aggregation Measures

### 🔑 Kiến thức cốt lõi

**Aggregation Measures** là loại measure đơn giản nhất — tổng hợp một cột theo filter context hiện tại.

### Các hàm Aggregation cơ bản:

| Hàm | Mô tả | Ví dụ |
|-----|-------|-------|
| `SUM()` | Tổng | `SUM(Sales[Revenue])` |
| `COUNT()` | Đếm số hàng không null | `COUNT(Sales[OrderID])` |
| `COUNTA()` | Đếm số hàng không blank (kể cả text) | `COUNTA(Sales[OrderID])` |
| `COUNTROWS()` | Đếm tổng số hàng của table | `COUNTROWS(FactSales)` |
| `DISTINCTCOUNT()` | Đếm số giá trị phân biệt | `DISTINCTCOUNT(Sales[CustomerID])` |
| `AVERAGE()` | Trung bình | `AVERAGE(Sales[Revenue])` |
| `MIN()` | Giá trị nhỏ nhất | `MIN(Sales[OrderDate])` |
| `MAX()` | Giá trị lớn nhất | `MAX(Sales[Revenue])` |
| `DIVIDE()` | Chia an toàn (tránh lỗi divide by zero) | `DIVIDE([Sales], [Cost], 0)` |

### Iterator Functions (hàm X):

Khi cần tính toán row-by-row trước khi aggregate — dùng hàm X:

| Hàm | Tương đương | Mô tả |
|-----|-------------|-------|
| `SUMX(Table, Expression)` | SUM | Tính expression cho mỗi hàng rồi SUM |
| `AVERAGEX(Table, Expression)` | AVERAGE | Tính expression cho mỗi hàng rồi AVERAGE |
| `COUNTX(Table, Expression)` | COUNT | Tính expression cho mỗi hàng rồi COUNT |
| `MAXX(Table, Expression)` | MAX | Tính expression cho mỗi hàng rồi MAX |
| `MINX(Table, Expression)` | MIN | Tính expression cho mỗi hàng rồi MIN |

**Ví dụ quan trọng:**
```dax
// Sai: SUM không tính được expression
// Total Revenue = SUM(FactSales[Quantity] * FactSales[UnitPrice])  -- LỖI!

// Đúng: Dùng SUMX để tính row-by-row
Total Revenue = SUMX(FactSales, FactSales[Quantity] * FactSales[UnitPrice])

// Average Order Value (đúng cách)
Average Order Value = AVERAGEX(
    FactSales,
    FactSales[Quantity] * FactSales[UnitPrice]
)

// Đếm khách hàng duy nhất
Unique Customers = DISTINCTCOUNT(FactSales[CustomerID])
```

---

## 2.2 Hàm CALCULATE

### 🔑 Kiến thức cốt lõi — HÀM QUAN TRỌNG NHẤT TRONG DAX!

`CALCULATE()` là hàm mạnh nhất trong DAX — nó cho phép **thay đổi filter context** khi tính toán một expression.

### Cú pháp:

```dax
CALCULATE(<expression>, [<filter1>], [<filter2>], ...)
```

### Cách hoạt động:

1. Nhận filter context hiện tại từ report
2. **Sửa đổi** filter context theo các filter arguments
3. Tính toán expression trong filter context đã được sửa đổi

### Các loại filter trong CALCULATE:

```dax
// 1. Lọc theo giá trị cụ thể
Sales USA = CALCULATE([Total Revenue], DimCountry[Country] = "USA")

// 2. Lọc theo nhiều giá trị (IN)
Sales Top Markets = CALCULATE([Total Revenue], 
    DimCountry[Country] IN {"USA", "UK", "Germany"})

// 3. Xóa bỏ filter (ALL)
Revenue % of Total = DIVIDE(
    [Total Revenue],
    CALCULATE([Total Revenue], ALL(DimProduct))
)

// 4. Xóa filter của một cột cụ thể
Sales All Categories = CALCULATE([Total Revenue], ALL(DimProduct[Category]))

// 5. Kết hợp nhiều filters
Sales Premium USA = CALCULATE(
    [Total Revenue],
    DimCountry[Country] = "USA",
    DimProduct[Tier] = "Premium"
)
```

### ALL, ALLEXCEPT, ALLSELECTED:

| Hàm | Tác dụng |
|-----|---------|
| `ALL(Table)` | Xóa tất cả filters trên table |
| `ALL(Table[Column])` | Xóa filter trên một cột cụ thể |
| `ALLEXCEPT(Table, Col1, Col2)` | Xóa tất cả filters, **trừ** các cột chỉ định |
| `ALLSELECTED(Table)` | Xóa filters trong visual, nhưng giữ filters từ slicer |

**Ví dụ thực tế:**
```dax
// % Doanh thu so với tổng toàn bộ
Revenue % of Grand Total =
DIVIDE(
    [Total Revenue],
    CALCULATE([Total Revenue], ALL(DimProduct), ALL(DimCustomer), ALL(DimDate))
)

// % Doanh thu so với tổng trong cùng Category
Revenue % of Category =
DIVIDE(
    [Total Revenue],
    CALCULATE([Total Revenue], ALLEXCEPT(DimProduct, DimProduct[Category]))
)

// % Doanh thu so với tổng trong selection của user (slicer vẫn filter)
Revenue % of Selection =
DIVIDE(
    [Total Revenue],
    CALCULATE([Total Revenue], ALLSELECTED())
)
```

### KEEPFILTERS — Thêm filter thay vì override:

```dax
// Không dùng KEEPFILTERS: Luôn tính cho "Bikes" dù user filter gì
Bike Sales = CALCULATE([Total Revenue], DimProduct[Category] = "Bikes")

// Dùng KEEPFILTERS: Chỉ tính "Bikes" VÀ filter của user vẫn áp dụng
Bike Sales (with context) = CALCULATE([Total Revenue], 
    KEEPFILTERS(DimProduct[Category] = "Bikes"))
```

### Row context, filter context và context transition

| Khái niệm | Ý nghĩa | Ví dụ |
|---|---|---|
| **Row context** | Biểu thức được đánh giá theo từng row | Calculated column, `SUMX()` |
| **Filter context** | Tập filter từ visual, slicer, relationship và `CALCULATE` | Measure thay đổi theo slicer |
| **Context transition** | `CALCULATE` chuyển row context hiện tại thành filter context | Measure được gọi trong iterator/calculated column |

> **Câu bẫy:** Calculated column được tính lúc refresh và không thay đổi theo slicer. Measure được đánh giá lúc query theo filter context hiện tại.

---

## 2.3 Time Intelligence Measures

### 🔑 Kiến thức cốt lõi

Time Intelligence functions cho phép phân tích dữ liệu theo thời gian: YTD, QTD, MTD, so sánh năm trước, etc.

### Điều kiện tiên quyết:
1. Có **Date Table** được **Mark as Date Table**
2. Date table có **continuous date range** (không thiếu ngày)
3. Có **active relationship** giữa Date table và Fact table

### Các hàm Time Intelligence phổ biến:

#### Cumulative (Tích lũy từ đầu kỳ):

| Hàm | Mô tả |
|-----|-------|
| `TOTALYTD(expr, dates)` | Year-to-Date (từ đầu năm đến nay) |
| `TOTALQTD(expr, dates)` | Quarter-to-Date |
| `TOTALMTD(expr, dates)` | Month-to-Date |

```dax
Revenue YTD = TOTALYTD([Total Revenue], DimDate[Date])

// Với Fiscal Year kết thúc vào tháng 6
Revenue YTD (FY) = TOTALYTD([Total Revenue], DimDate[Date], "06-30")

Revenue QTD = TOTALQTD([Total Revenue], DimDate[Date])

Revenue MTD = TOTALMTD([Total Revenue], DimDate[Date])
```

#### Period Comparison (So sánh kỳ):

| Hàm | Mô tả |
|-----|-------|
| `SAMEPERIODLASTYEAR(dates)` | Cùng kỳ năm trước |
| `PREVIOUSYEAR(dates)` | Toàn bộ năm trước |
| `PREVIOUSQUARTER(dates)` | Quý trước |
| `PREVIOUSMONTH(dates)` | Tháng trước |
| `DATEADD(dates, n, interval)` | Dịch chuyển n kỳ |

```dax
// Doanh thu cùng kỳ năm ngoái
Revenue LY = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))

// Tăng trưởng so với năm ngoái
Revenue YoY Growth = [Total Revenue] - [Revenue LY]

// % Tăng trưởng
Revenue YoY % = DIVIDE([Revenue YoY Growth], [Revenue LY], 0)

// Doanh thu 3 tháng trước
Revenue 3M Ago = CALCULATE([Total Revenue], DATEADD(DimDate[Date], -3, MONTH))

// Doanh thu quý trước
Revenue PQ = CALCULATE([Total Revenue], PREVIOUSQUARTER(DimDate[Date]))
```

#### Period-to-Date Comparison:

```dax
// YTD cùng kỳ năm ngoái
Revenue YTD LY = CALCULATE(
    TOTALYTD([Total Revenue], DimDate[Date]),
    SAMEPERIODLASTYEAR(DimDate[Date])
)

// Tăng trưởng YTD vs năm ngoái
Revenue YTD Growth % = DIVIDE([Revenue YTD] - [Revenue YTD LY], [Revenue YTD LY], 0)
```

#### Date Range Functions:

```dax
// Dùng DATESBETWEEN
Revenue Last 30 Days = CALCULATE(
    [Total Revenue],
    DATESBETWEEN(DimDate[Date], TODAY() - 30, TODAY())
)

// Dùng DATESINPERIOD
Revenue Last 12 Months = CALCULATE(
    [Total Revenue],
    DATESINPERIOD(DimDate[Date], LASTDATE(DimDate[Date]), -12, MONTH)
)
```

### 💡 Ví dụ dashboard thực tế:
```dax
// KPI Card: Revenue vs Last Year
Revenue = [Total Revenue]
Revenue LY = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))
YoY Growth = [Revenue] - [Revenue LY]
YoY Growth % = DIVIDE([YoY Growth], [Revenue LY], BLANK())
Revenue YTD = TOTALYTD([Total Revenue], DimDate[Date])
```

---

## 2.4 Basic Statistical Functions

### 🔑 Kiến thức cốt lõi

| Hàm | Mô tả | Ví dụ |
|-----|-------|-------|
| `AVERAGE()` | Trung bình cộng | `AVERAGE(Sales[Revenue])` |
| `AVERAGEX()` | Trung bình với expression | `AVERAGEX(Sales, Sales[Qty] * Sales[Price])` |
| `MEDIAN()` | Trung vị | `MEDIAN(Sales[Revenue])` |
| `MEDIANX()` | Trung vị với expression | `MEDIANX(Sales, Sales[Revenue])` |
| `STDEV.P()` | Độ lệch chuẩn (population) | `STDEV.P(Sales[Revenue])` |
| `STDEV.S()` | Độ lệch chuẩn (sample) | `STDEV.S(Sales[Revenue])` |
| `VAR.P()` | Phương sai (population) | `VAR.P(Sales[Revenue])` |
| `VAR.S()` | Phương sai (sample) | `VAR.S(Sales[Revenue])` |
| `PERCENTILE.INC()` | Phân vị (inclusive) | `PERCENTILE.INC(Sales[Revenue], 0.9)` — 90th percentile |
| `RANK()` / `RANKX()` | Xếp hạng | `RANKX(ALL(DimProduct), [Total Revenue])` |

### RANKX — Rất phổ biến trong thi!

```dax
// Xếp hạng product theo doanh thu (toàn bộ products)
Product Revenue Rank =
RANKX(
    ALL(DimProduct),         -- Bảng để rank trong đó
    [Total Revenue],         -- Giá trị để so sánh
    ,                        -- Bỏ trống để dùng giá trị hiện tại
    DESC,                    -- Descending (cao nhất = rank 1)
    Dense                    -- Dense: 1,2,2,3 (không nhảy rank)
)

// Top N filter (sử dụng trong visual filter)
Is Top 5 Product =
IF([Product Revenue Rank] <= 5, "Top 5", "Others")
```

```dax
// TOPN: Lấy Top N records
Top 3 Products Revenue =
CALCULATE(
    [Total Revenue],
    TOPN(3, DimProduct, [Total Revenue], DESC)
)
```

---

## 2.5 Semi-additive Measures

### 🔑 Kiến thức cốt lõi

**Semi-additive measures** là các measures mà:
- ✅ **Có thể cộng (additive)** theo một số dimension (VD: product, customer, region)
- ❌ **Không thể cộng** theo chiều thời gian (VD: số dư tài khoản, tồn kho)

### Ví dụ điển hình:

**Inventory (Tồn kho)**:
- Tồn kho theo Region A + Region B = Tổng tồn kho ✅ (additive theo geography)
- Tồn kho tháng 1 + tháng 2 ≠ Tồn kho tháng 2 ❌ (không additive theo thời gian)

**Account Balance (Số dư tài khoản)**:
- Số dư ngày 1 + ngày 2 ≠ Số dư ngày 2 ❌

### Giải pháp với LASTDATE / LASTNONBLANK:

```dax
// Inventory tại thời điểm cuối kỳ (End of Period)
Inventory EOP =
CALCULATE(
    SUM(FactInventory[StockQuantity]),
    LASTDATE(DimDate[Date])
)

// Hoặc dùng LASTNONBLANK (linh hoạt hơn khi có null)
Inventory EOP v2 =
CALCULATE(
    SUM(FactInventory[StockQuantity]),
    LASTNONBLANK(DimDate[Date], COUNTROWS(FactInventory))
)

// Account Balance cuối kỳ
Account Balance EOP =
CALCULATE(
    SUM(FactAccountBalance[Balance]),
    LASTDATE(DimDate[Date])
)
```

### FIRSTDATE và LASTDATE:

```dax
// Số dư đầu kỳ
Opening Balance =
CALCULATE(
    SUM(FactBalance[Balance]),
    FIRSTDATE(DimDate[Date])
)

// Số dư cuối kỳ
Closing Balance =
CALCULATE(
    SUM(FactBalance[Balance]),
    LASTDATE(DimDate[Date])
)
```

### Kiểm tra nhanh — có phải semi-additive không?

Hỏi: "Tổng theo thời gian có ý nghĩa không?"
- Nếu **có** → Fully Additive → dùng SUM thông thường
- Nếu **không** → Semi-additive → dùng LASTDATE/FIRSTDATE/LASTNONBLANK

**Fully Additive**: Revenue, Quantity, Cost → SUM theo mọi chiều
**Semi-Additive**: Balance, Inventory, Headcount → Không SUM theo thời gian
**Non-Additive**: Ratio (%), Average → Không SUM theo bất kỳ chiều nào

---

## 2.6 Quick Measures

### 🔑 Kiến thức cốt lõi

**Quick Measures** là tính năng của Power BI Desktop giúp tạo DAX measures phức tạp thông qua UI, không cần viết code thủ công.

### Cách truy cập:

```
Home → Quick Measures
hoặc: Right-click Fields pane → Quick Measure
```

### Các loại Quick Measure có sẵn:

| Nhóm | Loại | Mô tả |
|------|------|-------|
| **Aggregate per category** | Average per category | Trung bình theo category |
| | Variance | Phương sai |
| **Filters** | Filtered value | Giá trị theo filter cụ thể |
| | Difference from filtered | Chênh lệch so với filter |
| **Time intelligence** | Year-over-year change | Thay đổi so với năm trước |
| | Quarter-over-quarter change | Thay đổi so với quý trước |
| | Running total | Tổng tích lũy |
| | 12-month rolling average | Trung bình 12 tháng cuốn |
| **Totals** | Percentage of grand total | % so với tổng |
| | % of total for filtered value | % theo filter |
| **Mathematical operations** | Subtraction, Division | Phép tính cơ bản |
| **Text** | Star rating | Hiển thị sao |
| | Concatenated list | Ghép list thành text |

### Ưu và nhược điểm:

**Ưu điểm:**
- ✅ Nhanh, không cần biết DAX
- ✅ Học DAX từ code được generate
- ✅ Giảm sai lỗi syntax

**Nhược điểm:**
- ❌ Không linh hoạt bằng viết tay
- ❌ Code đôi khi dài dòng
- ❌ Không có sẵn mọi pattern

> 💡 **Tip**: Dùng Quick Measures để tạo bản đầu, sau đó chỉnh sửa DAX theo nhu cầu.

---

## 2.7 Calculated Tables và Calculated Columns

### 🔑 Kiến thức cốt lõi

### Calculated Columns — DAX row context:

Được tính toán trong **row context** — có thể dùng giá trị của từng hàng.

```dax
// Trong bảng FactSales
Profit = FactSales[Revenue] - FactSales[Cost]
Profit Margin = DIVIDE(FactSales[Profit], FactSales[Revenue], 0)

// Dùng RELATED để lấy giá trị từ bảng liên quan
Category = RELATED(DimProduct[Category])
Subcategory = RELATED(DimProduct[Subcategory])

// Conditional logic
Sales Tier =
SWITCH(
    TRUE(),
    FactSales[Revenue] > 100000, "Platinum",
    FactSales[Revenue] > 50000, "Gold",
    FactSales[Revenue] > 10000, "Silver",
    "Bronze"
)
```

### RELATED() vs RELATEDTABLE():

| Hàm | Dùng trong | Chiều | Trả về |
|-----|-----------|-------|--------|
| `RELATED(column)` | Many side (Fact) | Nhiều → Một | Giá trị scalar |
| `RELATEDTABLE(table)` | One side (Dimension) | Một → Nhiều | Bảng (table) |

```dax
// Trong FactSales (many side) — dùng RELATED
Product Category = RELATED(DimProduct[Category])

// Trong DimProduct (one side) — dùng RELATEDTABLE
Sales Count = COUNTROWS(RELATEDTABLE(FactSales))
Total Sales = SUMX(RELATEDTABLE(FactSales), FactSales[Revenue])
```

### Calculated Tables — DAX Table functions:

```dax
// Tạo Date Table
DimDate = CALENDAR(DATE(2020,1,1), DATE(2025,12,31))

// Filter table
Premium Customers = FILTER(DimCustomer, DimCustomer[Tier] = "Premium")

// UNION: Kết hợp hai tables cùng schema
AllSales = UNION(FactSales2023, FactSales2024)

// CROSSJOIN: Cartesian product (thận trọng — tăng kích thước rất nhanh!)
ProductDateMatrix = CROSSJOIN(DimProduct, DimDate)

// SUMMARIZE: Tạo summary table
ProductRevenueSummary = SUMMARIZE(
    FactSales,
    DimProduct[ProductName],
    DimProduct[Category],
    "Total Revenue", SUM(FactSales[Revenue])
)

// SELECTCOLUMNS: Chọn columns từ table
ProductNames = SELECTCOLUMNS(
    DimProduct,
    "Product", DimProduct[ProductName],
    "Category", DimProduct[Category]
)

// ADDCOLUMNS: Thêm columns vào table
EnrichedDate = ADDCOLUMNS(
    DimDate,
    "Is Holiday", IF(DimDate[Date] = DATE(2024,1,1), TRUE(), FALSE())
)
```

---

## 2.8 Calculation Groups

### 🔑 Kiến thức cốt lõi

**Calculation Groups** (nhóm tính toán) là tính năng mạnh mẽ cho phép áp dụng một tập hợp tính toán (VD: Time Intelligence) cho **nhiều measures khác nhau** mà không cần tạo từng measure riêng.

### Vấn đề Calculation Groups giải quyết:

Không có Calculation Groups:
- `Revenue YTD`, `Cost YTD`, `Profit YTD`
- `Revenue LY`, `Cost LY`, `Profit LY`
- `Revenue YoY %`, `Cost YoY %`, `Profit YoY %`
→ 9 measures riêng biệt

Với Calculation Groups:
- 3 base measures: `Revenue`, `Cost`, `Profit`
- 1 Calculation Group "Time Intelligence" với 3 items: `YTD`, `LY`, `YoY %`
→ Tự động tạo ra 9 combinations

### Cách tạo trong Power BI Desktop (cập nhật 2026):

1. Mở **Model view**
2. Trên ribbon, chọn **Calculation group**
3. Đặt tên calculation group và calculation items
4. Viết DAX cho từng calculation item
5. Cấu hình format string/precedence khi cần

Nếu `Discourage implicit measures` đang tắt, Power BI có thể yêu cầu bật thuộc tính này trước khi tạo calculation group.

**Tabular Editor** và **TMDL view** vẫn hữu ích cho quản trị nâng cao, automation và chỉnh metadata hàng loạt, nhưng không còn là cách duy nhất.

### Ví dụ DAX trong Calculation Items:

```dax
// Calculation Item: "Actual"
SELECTEDMEASURE()    -- Trả về measure gốc không thay đổi

// Calculation Item: "YTD"
CALCULATE(
    SELECTEDMEASURE(),
    DATESYTD(DimDate[Date])
)

// Calculation Item: "vs Last Year"
CALCULATE(
    SELECTEDMEASURE(),
    SAMEPERIODLASTYEAR(DimDate[Date])
)

// Calculation Item: "YoY %"
DIVIDE(
    CALCULATE(SELECTEDMEASURE()) - CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DimDate[Date])),
    CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DimDate[Date])),
    BLANK()
)
```

### Khi nào dùng Calculation Groups:

✅ Khi có nhiều measures cần cùng một tập logic (Time Intelligence, Currency Conversion, What-if)
✅ Giảm số lượng measures trong model
✅ Khi người dùng cần dynamically chọn loại tính toán qua slicer

---

# 3. OPTIMIZE MODEL PERFORMANCE

## 3.1 Loại bỏ Rows và Columns không cần thiết

### 🔑 Kiến thức cốt lõi

**Nguyên tắc vàng**: Chỉ load vào model những gì thực sự cần thiết.

### Loại bỏ Columns không cần thiết:

**Trong Power Query** (preferred — loại bỏ trước khi load):
```
Right-click column header → Remove Column
hoặc: Home → Remove Columns → Remove Other Columns (giữ lại cột cần)
```

**Trong Model view** (chỉ ẩn, không xóa thực sự):
```
Right-click column → Hide in Report View
```

> ⚠️ **Ẩn (Hide) ≠ Xóa (Remove)**. Hide chỉ ẩn khỏi user nhưng dữ liệu vẫn load vào model, vẫn tốn RAM. Luôn **Remove** trong Power Query để tiết kiệm bộ nhớ thực sự.

### Các loại columns nên xóa:

| Loại cột | Lý do xóa |
|---------|---------|
| **FK columns trong Fact** (sau khi tạo relationship) | Vẫn cần giữ cho relationship, nhưng nên Hide |
| **Audit columns** (CreatedBy, ModifiedDate, RowVersion) | Không cần trong report |
| **Technical columns** (LastUpdateTimestamp, BatchID) | Chỉ phục vụ ETL |
| **Duplicate columns** (cùng thông tin ở dạng khác) | Chọn một format |
| **Columns không dùng trong any visual/filter/measure** | Thuần túy tốn space |

### Loại bỏ Rows không cần thiết:

```
Power Query → Home → Remove Rows →
  Remove Top Rows
  Remove Blank Rows
  Remove Duplicates
  Remove Errors
  Filter Rows (chỉ giữ data cần phân tích)
```

**Ví dụ cụ thể**:
- Chỉ lấy data từ 2020 đến nay (bỏ data cũ không cần)
- Bỏ các transaction bị cancelled nếu không phân tích
- Bỏ test records (ID < 0, etc.)

### Cột High Cardinality — tốn RAM:

Cột có nhiều giá trị phân biệt (high cardinality) như `Description` (free text), `TransactionID`, `Timestamp` → tốn nhiều RAM.

**Giải pháp**:
- Xóa nếu không cần
- Hoặc ẩn khỏi Report View
- Hoặc giảm granularity (VD: timestamp → date)

---

## 3.2 Performance Analyzer và DAX Query View

### 🔑 Kiến thức cốt lõi

### Performance Analyzer:

**Vị trí**: `View → Performance Analyzer`

**Cách dùng**:
1. Mở Performance Analyzer
2. Nhấn **Start Recording**
3. Tương tác với report (click filter, refresh visual, etc.)
4. Performance Analyzer hiển thị thời gian cho mỗi visual

### Các metrics trong Performance Analyzer:

| Metric | Mô tả | Vấn đề nếu cao |
|--------|-------|----------------|
| **DAX query** | Thời gian tính toán DAX | Measure phức tạp, không tối ưu |
| **Visual display** | Thời gian render visual | Visual quá phức tạp, nhiều data points |
| **Other** | Thời gian khác (network, etc.) | Kết nối chậm, DirectQuery |

**Đọc kết quả**:
- `DAX query` cao → Optimize DAX (simplify measures, remove CALCULATE nesting sâu)
- `Visual display` cao → Reduce data points, simplify visual
- Tổng thời gian > 1-2 giây → Cần tối ưu

### Copy Query — Xuất DAX để phân tích:

Từ Performance Analyzer, click **Copy query** trên một visual → Paste vào DAX Studio hoặc DAX Query View để phân tích chi tiết.

---

### DAX Query View:

**Vị trí**: Power BI Desktop → DAX Query View (icon mới trong sidebar)

**Chức năng**:
- Viết và chạy DAX queries trực tiếp
- Xem kết quả dạng table
- Kiểm tra và debug measures
- Phân tích performance

**Ví dụ DAX Query:**
```dax
-- Kiểm tra measure trong context cụ thể
EVALUATE
SUMMARIZECOLUMNS(
    DimDate[Year],
    DimProduct[Category],
    "Total Revenue", [Total Revenue],
    "Revenue YTD", [Revenue YTD]
)
ORDER BY DimDate[Year], DimProduct[Category]
```

### DAX Studio (External Tool) — Công cụ mạnh hơn:

Khi cần phân tích sâu hơn, dùng **DAX Studio** (external tool miễn phí):
- Server Timings: Xem chi tiết thời gian từng bước tính DAX
- Query Plan: Xem execution plan của DAX query
- Cache hits: Xem VertiPaq cache hoạt động thế nào

---

### Identify Poorly Performing Measures:

**Các dấu hiệu measure kém hiệu quả:**

| Dấu hiệu | Nguyên nhân | Giải pháp |
|---------|-------------|-----------|
| CALCULATE lồng nhiều tầng | Complex filter context manipulation | Simplify, dùng variables |
| FILTER() trên large table | Row-by-row evaluation | Dùng ALL() + filter condition trực tiếp |
| SUMX trên very large table | Nhiều iterations | Reduce table size trước |
| Bidirectional relationships | Phức tạp filter paths | Chuyển sang Single + USERELATIONSHIP |
| Measure gọi measure khác nhiều lần | Recalculate nhiều lần | Dùng VAR để cache kết quả |

### Dùng VAR để tối ưu:

```dax
// Kém hiệu quả: Tính [Total Revenue] nhiều lần
Revenue Growth % =
DIVIDE(
    [Total Revenue] - CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date])),
    CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))
)

// Tốt hơn: Dùng VAR để cache
Revenue Growth % =
VAR CurrentRevenue = [Total Revenue]
VAR PYRevenue = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))
RETURN DIVIDE(CurrentRevenue - PYRevenue, PYRevenue, BLANK())
```

---

## 3.3 Giảm Granularity (Reduce Granularity)

### 🔑 Kiến thức cốt lõi

**Granularity** (độ chi tiết) của dữ liệu ảnh hưởng trực tiếp đến kích thước model và performance.

### Chiến lược giảm granularity:

#### 1. Aggregate data trong Power Query trước khi load:

Nếu báo cáo chỉ cần xem theo ngày, không cần từng giây:
```m
// Group transactions by Day
= Table.Group(Source, {"OrderDate", "ProductID"}, {
    {"Total Revenue", each List.Sum([Revenue]), type number},
    {"Total Qty", each List.Sum([Quantity]), Int64.Type}
})
```

#### 2. Sử dụng Aggregation Tables (Composite Models):

Tạo một bảng tổng hợp (aggregated) song song với detail table:

```
FactSales (100M rows — chi tiết từng dòng)     → DirectQuery
FactSales_Daily (365K rows — tổng hợp theo ngày) → Import
```

Power BI tự động chọn bảng phù hợp:
- Query theo ngày → dùng `FactSales_Daily` (nhanh)
- Drill down đến chi tiết → dùng `FactSales` (đầy đủ)

#### 3. Giảm độ chính xác của số thực:

Không cần lưu đến 6 chữ số thập phân? Dùng Whole Number hoặc round về 2 decimals → nhỏ hơn trong VertiPaq.

```m
// Làm tròn trong Power Query
= Table.TransformColumns(Source, {{"Revenue", each Number.Round(_, 2), type number}})
```

#### 4. Chuyển đổi kiểu dữ liệu hiệu quả:

VertiPaq nén dữ liệu theo giá trị phân biệt:
- Cột có **ít giá trị phân biệt** (low cardinality) → nén tốt → nhỏ
- Cột có **nhiều giá trị phân biệt** (high cardinality) → khó nén → lớn

**Giải pháp:**
- Thay cột timestamp (high cardinality) bằng cột Date (low cardinality)
- Thay cột free text bằng category code
- Extract chỉ phần cần thiết từ cột complex

#### 5. Incremental Refresh:

Incremental Refresh được hỗ trợ cho Power BI Pro, PPU, Premium và Embedded. Tùy chọn thêm DirectQuery partition để lấy dữ liệu real-time có yêu cầu capacity cao hơn.

Thay vì refresh toàn bộ semantic model lớn:
```
Model view → Chọn Fact Table → Home → Incremental refresh
→ Định nghĩa RangeStart, RangeEnd parameters
→ Chỉ refresh N tháng gần nhất
```

**Cấu hình:**
- Import 3 năm dữ liệu (historical)
- Chỉ refresh 1 tháng gần nhất (recent)

---

# 4. CÂU HỎI THI MÔ PHỎNG

> Câu hỏi viết bằng tiếng Anh (sát format thi thật). Giải thích bằng tiếng Việt.

---

## 📘 DOMAIN 1: Design and Implement a Data Model

---

### Question 1

You have a "FactSales" table with three date columns: OrderDate, ShipDate, and DueDate. You have a single "DimDate" table. You need to analyze sales by all three date types.

What should you do?

**A.** Create three separate Date tables (DimOrderDate, DimShipDate, DimDueDate)  
**B.** Create one active relationship and two inactive relationships from DimDate, then use USERELATIONSHIP() in measures  
**C.** Create three separate FactSales tables filtered by date type  
**D.** Use a calculated column in FactSales to merge the three date columns  

**✅ Correct Answer: B**

> **Giải thích**: Đây là trường hợp **Role-Playing Dimension** điển hình. Best practice là:
> - Tạo **1 active relationship**: `DimDate[Date]` → `FactSales[OrderDate]`
> - Tạo **2 inactive relationships**: `DimDate[Date]` → `FactSales[ShipDate]` và `DimDate[Date]` → `FactSales[DueDate]`
> - Dùng `USERELATIONSHIP()` trong CALCULATE để kích hoạt relationship không active khi cần
>
> A cũng là giải pháp hợp lệ nhưng tốn nhiều RAM hơn (3 bản sao Date table).
>
> ```dax
> Revenue by Ship Date =
> CALCULATE([Total Revenue], USERELATIONSHIP(DimDate[Date], FactSales[ShipDate]))
> ```

---

### Question 2

You need to create a Date table in Power BI to support time intelligence calculations. The fiscal year ends on June 30.

Which DAX expression correctly creates the Date table AND supports fiscal year ending June 30?

**A.** `DimDate = CALENDAR(DATE(2020,1,1), DATE(2025,12,31))`  
**B.** `DimDate = CALENDARAUTO(6)`  
**C.** `DimDate = CALENDARAUTO()` with `TOTALYTD([Revenue], DimDate[Date], "06-30")`  
**D.** `DimDate = DATESBETWEEN(DimDate[Date], "2020-01-01", "2025-12-31")`  

**✅ Correct Answer: C**

> **Giải thích**:
> - **CALENDARAUTO()** tự động tạo Date table với range từ ngày nhỏ nhất đến lớn nhất trong model.
> - Fiscal year ending June 30 không cần chỉ định trong CALENDAR/CALENDARAUTO — nó được xử lý trong **Time Intelligence functions** bằng cách thêm `"06-30"` làm tham số thứ ba.
>
> ```dax
> Revenue YTD (FY ending June) =
> TOTALYTD([Total Revenue], DimDate[Date], "06-30")
> ```
>
> A là đúng về tạo Date table nhưng không đề cập FY. B: `CALENDARAUTO(6)` không phải syntax đúng. D: `DATESBETWEEN` không dùng để tạo table.

---

### Question 3

You have a Product dimension table and a Category dimension table. Each product belongs to multiple categories, and each category contains multiple products. 

How should you model this relationship in Power BI for best performance?

**A.** Create a many-to-many relationship directly between DimProduct and DimCategory with bidirectional cross-filtering  
**B.** Create a bridge table (ProductCategory) and set relationships with Single cross-filter direction  
**C.** Merge the Category table into the Product table and use a delimited list for multiple categories  
**D.** Create separate Product tables for each Category  

**✅ Correct Answer: B**

> **Giải thích**: Quan hệ Many-to-Many thực sự cần xử lý qua **Bridge Table**:
>
> ```
> DimProduct (1) ←─── (*) BridgeProductCategory (*) ───→ (1) DimCategory
> ```
>
> - Bridge table có cặp (ProductID, CategoryID)
> - Relationships: Single direction từ Dimension → Bridge
> - Hoặc có thể dùng Both direction trên một trong hai relationships để enable filtering
>
> A: Tạo Many-to-Many trực tiếp với Bidirectional có thể gây ambiguous results và performance issues.  
> C: Delimited list trong một ô là anti-pattern — không thể filter đúng cách.

---

### Question 4

A "MonthName" column in your Date table displays months in alphabetical order (April, August, December...) instead of chronological order (January, February, March...) when used in a visual.

What is the correct fix?

**A.** Change the data type of MonthName to Date  
**B.** Create a MonthNumber column (1-12) and set "Sort by Column" on MonthName to sort by MonthNumber  
**C.** Replace month names with numbers (1, 2, 3...)  
**D.** Create a calculated measure to sort months  

**✅ Correct Answer: B**

> **Giải thích**: Đây là kỹ thuật **Sort by Column** điển hình:
> 1. Tạo cột `MonthNumber` = `MONTH([Date])` → giá trị 1-12
> 2. Chọn cột `MonthName` → **Column Tools → Sort by Column → MonthNumber**
>
> Bây giờ khi dùng `MonthName` trong visual, nó sẽ sort theo số tháng (chronological) thay vì alphabetical.

---

### Question 5

You need to allow report users to filter sales data by product category, but the ProductCategoryID column (a foreign key) should not appear in the Fields pane for end users.

What should you do?

**A.** Delete the ProductCategoryID column from the model  
**B.** Hide the ProductCategoryID column in the Report View  
**C.** Set the column's Summarize By to "None"  
**D.** Move the column to a separate table  

**✅ Correct Answer: B**

> **Giải thích**: **Hiding** a column làm cho nó không xuất hiện trong Fields pane (user không thấy), nhưng cột **vẫn tồn tại trong model** và **vẫn được dùng cho relationship**.
>
> A (Delete) sai vì nếu xóa FK column, relationship sẽ bị vỡ.
>
> Best practice: Ẩn tất cả FK columns (ProductCategoryID, CustomerID, DateKey, etc.) trong Fact table khỏi Report View — user nên filter qua Dimension table attributes.

---

## 📘 DOMAIN 2: Create Model Calculations by Using DAX

---

### Question 6

You need to calculate the total revenue where each row's revenue is calculated as Quantity multiplied by Unit Price (these are stored in separate columns). Unit Price is not stored in the FactSales table — it needs to come from the DimProduct table.

Which DAX expression is correct?

**A.** `Total Revenue = SUM(FactSales[Quantity]) * SUM(DimProduct[UnitPrice])`  
**B.** `Total Revenue = SUMX(FactSales, FactSales[Quantity] * RELATED(DimProduct[UnitPrice]))`  
**C.** `Total Revenue = SUM(FactSales[Quantity] * DimProduct[UnitPrice])`  
**D.** `Total Revenue = SUMX(DimProduct, DimProduct[UnitPrice] * SUM(FactSales[Quantity]))`  

**✅ Correct Answer: B**

> **Giải thích**:
> - Cần tính `Quantity × UnitPrice` cho **từng hàng** (row-by-row) rồi SUM → phải dùng `SUMX`
> - `UnitPrice` nằm ở `DimProduct` (bảng khác) → cần dùng `RELATED()` để lấy về trong row context của FactSales
>
> A sai: Nhân tổng với tổng khác — không đúng về mặt toán học (sẽ cho kết quả sai).  
> C sai: SUM không nhận expression có 2 columns từ 2 bảng khác nhau.  
> D sai: Context sai — iterating DimProduct không cho kết quả đúng.

---

### Question 7

You have a measure `[Total Revenue]`. You need a measure that calculates total revenue for the "Electronics" category only, regardless of what category the user has selected in a slicer.

Which DAX expression is correct?

**A.**
```dax
Electronics Revenue = FILTER([Total Revenue], DimProduct[Category] = "Electronics")
```
**B.**
```dax
Electronics Revenue = CALCULATE([Total Revenue], DimProduct[Category] = "Electronics")
```
**C.**
```dax
Electronics Revenue = SUMX(DimProduct, IF([Category]="Electronics", [Total Revenue], 0))
```
**D.**
```dax
Electronics Revenue = [Total Revenue] * (DimProduct[Category] = "Electronics")
```

**✅ Correct Answer: B**

> **Giải thích**: `CALCULATE` là hàm đúng để **thay đổi filter context**. Khi dùng:
> ```dax
> CALCULATE([Total Revenue], DimProduct[Category] = "Electronics")
> ```
> → Filter context được **override** để chỉ tính Revenue cho Electronics, **bất kể** user đang chọn category gì trong slicer.
>
> A sai: `FILTER` không nhận measure làm tham số đầu tiên — FILTER nhận table.  
> C và D: Logic sai, không hoạt động đúng với DAX.

---

### Question 8

You need to calculate the Year-over-Year revenue growth percentage. The measure should show BLANK() when there is no prior year data.

Which DAX expression is correct?

**A.**
```dax
YoY Growth % = ([Total Revenue] - [Total Revenue LY]) / [Total Revenue LY]
```
**B.**
```dax
YoY Growth % =
VAR CurrentRev = [Total Revenue]
VAR PYRev = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))
RETURN DIVIDE(CurrentRev - PYRev, PYRev, BLANK())
```
**C.**
```dax
YoY Growth % = DIVIDE([Total Revenue], [Total Revenue LY])
```
**D.**
```dax
YoY Growth % = [Total Revenue] / CALCULATE([Total Revenue], PREVIOUSYEAR(DimDate[Date]))
```

**✅ Correct Answer: B**

> **Giải thích**: Đây là best practice viết Time Intelligence measure:
>
> 1. **VAR**: Cache kết quả tính toán để tránh tính lại nhiều lần → performance tốt hơn
> 2. **SAMEPERIODLASTYEAR**: Đúng hơn `PREVIOUSYEAR` khi cần cùng kỳ (VD: Jan-Jun 2024 vs Jan-Jun 2023, không phải toàn năm 2023)
> 3. **DIVIDE(..., BLANK())**: Trả về BLANK() khi không có data năm trước → không hiển thị lỗi trong visual
>
> A sai: Phép chia thông thường sẽ gây lỗi `Divide by Zero` khi `PYRev = 0`.  
> C sai: Chỉ chia không tính được growth %.  
> D sai: `PREVIOUSYEAR` trả về toàn bộ năm trước, không phải cùng kỳ.

---

### Question 9

You are analyzing account balances. The "FactAccountBalance" table stores the daily balance for each account. You need a measure that shows the account balance at the END of the selected period (not the SUM of all daily balances).

Which DAX expression is correct?

**A.**
```dax
Closing Balance = SUM(FactAccountBalance[Balance])
```
**B.**
```dax
Closing Balance = AVERAGE(FactAccountBalance[Balance])
```
**C.**
```dax
Closing Balance = CALCULATE(SUM(FactAccountBalance[Balance]), LASTDATE(DimDate[Date]))
```
**D.**
```dax
Closing Balance = LASTNONBLANKVALUE(DimDate[Date], SUM(FactAccountBalance[Balance]))
```

**✅ Correct Answer: C**

> **Giải thích**: Đây là **Semi-Additive Measure**. Account balance không thể SUM theo thời gian — cộng balance của 12 tháng sẽ cho kết quả vô nghĩa.
>
> `LASTDATE(DimDate[Date])` lọc filter context chỉ còn ngày cuối cùng trong kỳ được chọn → SUM lúc này chỉ tính balance của ngày cuối cùng.
>
> A sai: SUM tất cả ngày — hoàn toàn sai về mặt business logic.  
> B sai: Average balance không phải closing balance.  
> D: `LASTNONBLANKVALUE` cũng là giải pháp hợp lệ nhưng C là chuẩn hơn và phổ biến hơn trong thi.

---

### Question 10

You have a measure [Total Revenue]. You need to show each product's revenue as a percentage of the total revenue, even when the user filters by region.

Which DAX expression is correct?

**A.**
```dax
Revenue % of Total =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(DimProduct)))
```
**B.**
```dax
Revenue % of Total =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL()))
```
**C.**
```dax
Revenue % of Total =
DIVIDE([Total Revenue], SUM(FactSales[Revenue]))
```
**D.**
```dax
Revenue % of Total =
[Total Revenue] / SUMX(ALL(DimProduct), [Total Revenue])
```

**✅ Correct Answer: A**

> **Giải thích**:
> - `ALL(DimProduct)` xóa filter của Product, nhưng **giữ nguyên filter của Region** (filter từ slicer region vẫn áp dụng)
> - Kết quả: % của tổng doanh thu **trong Region đã lọc**
>
> B sai: `ALL()` (không tham số) xóa TẤT CẢ filters, kể cả Region — % sẽ tính trên grand total, không tính riêng theo region.  
> C sai: `SUM(FactSales[Revenue])` cũng bị ảnh hưởng bởi filter context hiện tại → tử số = mẫu số (= 100%).  
> D: Logic phức tạp và không cần thiết.

---

### Question 11

You need to create a measure that ranks products by revenue, where products with the same revenue get the same rank, and the next rank continues sequentially without gaps (e.g., 1, 2, 2, 3, not 1, 2, 2, 4).

Which DAX expression is correct?

**A.**
```dax
Product Rank = RANK(DENSE, ALL(DimProduct), [Total Revenue])
```
**B.**
```dax
Product Rank = RANKX(ALL(DimProduct), [Total Revenue], , DESC, Dense)
```
**C.**
```dax
Product Rank = RANKX(DimProduct, [Total Revenue], , DESC, Skip)
```
**D.**
```dax
Product Rank = RANK.EQ([Total Revenue], ALL(DimProduct))
```

**✅ Correct Answer: B**

> **Giải thích**:
> ```dax
> RANKX(
>     ALL(DimProduct),     -- Rank trong context toàn bộ products (bỏ filter hiện tại)
>     [Total Revenue],     -- Giá trị để so sánh
>     ,                    -- Value hiện tại (bỏ trống = dùng giá trị trong current filter)
>     DESC,                -- Rank cao nhất = doanh thu cao nhất
>     Dense                -- Dense: 1,2,2,3 (không nhảy rank)
> )
> ```
>
> `Dense` = 1, 2, 2, 3, 4 (rank liên tục, không gap)  
> `Skip` = 1, 2, 2, 4, 5 (nhảy qua rank đã dùng)
>
> A và D: Không phải syntax DAX đúng.  
> C sai: `DimProduct` (có filter) thay vì `ALL(DimProduct)` → rank không đúng khi có filter.

---

### Question 12

You have complex DAX measures that are called multiple times within a single larger measure. Performance Analyzer shows the DAX query time is very high. 

What is the MOST effective way to optimize performance?

**A.** Switch the model from Import to DirectQuery  
**B.** Create calculated columns to store intermediate results  
**C.** Use VAR...RETURN to cache intermediate calculations  
**D.** Increase the number of measures  

**✅ Correct Answer: C**

> **Giải thích**: Khi một expression được tính toán nhiều lần trong cùng một measure, dùng **VAR** để lưu kết quả trung gian:
>
> ```dax
> // Kém: [Total Revenue] tính 3 lần
> KPI =
> DIVIDE([Total Revenue] - [Target], [Target]) +
> IF([Total Revenue] > [Target], [Total Revenue] * 0.1, 0)
>
> // Tốt: VAR cache kết quả
> KPI =
> VAR Rev = [Total Revenue]
> VAR Target = [Sales Target]
> VAR Gap = Rev - Target
> RETURN DIVIDE(Gap, Target) + IF(Gap > 0, Rev * 0.1, 0)
> ```
>
> VAR được evaluate một lần và cached → tránh recalculation.  
> B sai: Calculated columns tốn RAM và không giải quyết vấn đề recalculation của measure.

---

### Question 13

You want to apply the same time intelligence calculations (YTD, LY, YoY%) to multiple base measures (Revenue, Cost, Profit) without creating a separate measure for each combination.

What is the BEST approach?

**A.** Create individual measures for each combination (Revenue YTD, Cost YTD, Profit YTD, etc.)  
**B.** Create a Calculation Group with YTD, LY, and YoY% calculation items  
**C.** Create a calculated table to store all combinations  
**D.** Use Quick Measures for each combination  

**✅ Correct Answer: B**

> **Giải thích**: **Calculation Groups** được tạo ra đúng cho tình huống này:
> - 3 base measures × 3 time intelligence items = **9 combinations**
> - Không có Calculation Groups: Phải tạo 9 measures riêng → khó bảo trì
> - Với Calculation Groups: Tạo 1 group với 3 calculation items, tự động áp dụng cho mọi base measure
>
> Calculation items dùng `SELECTEDMEASURE()` để tham chiếu đến base measure đang được dùng:
> ```dax
> // Calculation Item: YTD
> CALCULATE(SELECTEDMEASURE(), DATESYTD(DimDate[Date]))
> ```

---

### Question 14

You have the following DAX measure:
```dax
High Value Sales =
CALCULATE(
    [Total Revenue],
    FILTER(FactSales, FactSales[Revenue] > 10000)
)
```
Performance Analyzer shows this measure is very slow on a large dataset. 

What change would MOST improve performance?

**A.** Replace FILTER with a WHERE clause  
**B.** Replace `FILTER(FactSales, ...)` with a direct filter predicate  
**C.** Use SUMX instead of CALCULATE  
**D.** Add an index on the Revenue column  

**✅ Correct Answer: B**

> **Giải thích**: `FILTER(FactSales, ...)` là **table iteration** — nó phải scan từng hàng của FactSales. Với large table, cực kỳ chậm.
>
> Thay bằng **filter predicate trực tiếp** (không cần FILTER):
>
> ```dax
> -- Chậm (table iteration):
> High Value Sales = CALCULATE([Total Revenue], FILTER(FactSales, FactSales[Revenue] > 10000))
>
> -- Nhanh hơn (direct predicate — VertiPaq có thể optimize):
> High Value Sales = CALCULATE([Total Revenue], FactSales[Revenue] > 10000)
> ```
>
> Direct predicate cho phép **query folding** đến VertiPaq engine hiệu quả hơn.

---

## 📘 DOMAIN 3: Optimize Model Performance

---

### Question 15

Your Power BI report is slow. The data model contains a FactSales table with 50 million rows and 40 columns. After reviewing the reports, you determine that only 15 columns are actually used in any visual, measure, or relationship.

What should you do FIRST?

**A.** Switch from Import to DirectQuery  
**B.** Remove the 25 unused columns in Power Query Editor  
**C.** Hide the 25 unused columns in the Model view  
**D.** Create aggregation tables  

**✅ Correct Answer: B**

> **Giải thích**: **Remove columns in Power Query** là hành động đúng vì:
> - Loại bỏ 25 columns trước khi load → 50M rows × 25 columns ít hơn → model nhỏ hơn đáng kể
> - VertiPaq cần nén ít columns hơn → load nhanh hơn, RAM ít hơn
>
> C (Hide) sai: Hide chỉ ẩn khỏi user nhưng dữ liệu **vẫn được load và chiếm RAM**.  
> A và D: Các giải pháp phức tạp hơn, không phải bước đầu tiên khi vấn đề rõ ràng như vậy.

---

### Question 16

You use Performance Analyzer to investigate a slow visual. The results show:
- DAX query: 5,200ms
- Visual display: 50ms

What does this indicate, and what should you do?

**A.** The visual is too complex — simplify the chart type  
**B.** The network connection is slow — use cached data  
**C.** The DAX measures used by the visual are inefficient — optimize the DAX  
**D.** The data source needs to be refreshed  

**✅ Correct Answer: C**

> **Giải thích**: Performance Analyzer breakdown:
> - **DAX query: 5,200ms** → Rất cao — thời gian tính toán DAX trong VertiPaq engine
> - **Visual display: 50ms** → Bình thường
>
> Khi `DAX query` chiếm phần lớn thời gian → vấn đề nằm ở **DAX measures**:
> - Kiểm tra xem có dùng FILTER() trên large tables không
> - Kiểm tra xem có lồng CALCULATE quá nhiều không
> - Dùng VAR để cache intermediate results
> - Xem DAX Query Plan trong DAX Studio
>
> Nếu `Visual display` cao → vấn đề ở rendering. Nếu `Other` cao → vấn đề ở network/DirectQuery.

---

### Question 17

Your Power BI model uses Import mode and contains a FactTransactions table with 200 million rows. The table includes a "TransactionTimestamp" column (Date/Time type, unique per transaction) that is never used in any visual or filter but is required for audit purposes.

What is the BEST approach?

**A.** Keep the column as is  
**B.** Delete the TransactionTimestamp column from Power Query  
**C.** Hide the column in Report View  
**D.** Convert TransactionTimestamp to a Date column (remove time portion) and hide it  

**✅ Correct Answer: D**

> **Giải thích**: Đây là bài toán cân bằng giữa yêu cầu audit (giữ lại) và performance (tối ưu):
>
> - **TransactionTimestamp** (Date/Time) = cực kỳ high cardinality (200M giá trị khác nhau) → VertiPaq không thể nén → tốn RAM rất nhiều
> - **Date** (chỉ ngày) = cardinality thấp hơn nhiều (VD: 365–1000 ngày) → nén tốt
>
> Chuyển sang Date giảm cardinality đáng kể, vẫn giữ được thông tin ngày tháng cho audit, và ẩn khỏi user.
>
> B sai: Nếu audit requirement cần column này, không thể xóa.  
> C sai: Hide không giảm RAM.

---

### Question 18

You have a DirectQuery model connected to a SQL Server. One of your Power Query transformation steps uses a custom M function that does not support query folding. 

What is the impact of this?

**A.** The report will not refresh  
**B.** All transformation steps before and after the non-foldable step will be executed in the SQL Server  
**C.** All transformation steps AFTER the non-foldable step will be executed in Power BI (client-side), not pushed to SQL Server  
**D.** Only the non-foldable step will be executed client-side; other steps will still fold  

**✅ Correct Answer: C**

> **Giải thích**: **Query Folding** hoạt động theo nguyên tắc: Khi Power Query gặp một step không thể fold (không thể dịch thành SQL), nó phải lấy toàn bộ data về phía client từ step đó trở đi.
>
> ```
> Step 1: Filter rows          → Foldable (WHERE clause trong SQL) ✅
> Step 2: Remove columns       → Foldable (SELECT trong SQL) ✅
> Step 3: Custom M function    → NOT FOLDABLE ❌
> Step 4: Group By             → Sẽ bị executed client-side ❌ (dù bình thường có thể fold)
> Step 5: Sort                 → Sẽ bị executed client-side ❌
> ```
>
> Đây là lý do tại sao phải đặt các non-foldable steps **cuối cùng** trong query, và minimize việc dùng chúng với DirectQuery.

---

### Question 19

You have a Power BI report with a table visual showing 500,000 individual transaction rows. Users complain the report is very slow. The business requirement is only to analyze transactions at the daily level.

What is the BEST solution?

**A.** Switch to DirectQuery mode  
**B.** Use incremental refresh  
**C.** Aggregate the data in Power Query to daily level before loading into the model  
**D.** Add more RAM to the server  

**✅ Correct Answer: C**

> **Giải thích**: **Reduce Granularity** (giảm độ chi tiết) là giải pháp tốt nhất khi:
> - Business requirement chỉ cần daily level
> - 500,000 individual rows → có thể aggregate thành vài nghìn rows hàng ngày
>
> Trong Power Query:
> ```
> Group By → [Date], [ProductID], [Region]
>   → Sum(Revenue), Sum(Quantity), Count(Transactions)
> ```
>
> Kết quả: Model nhỏ hơn hàng trăm lần → queries nhanh hơn rất nhiều.
>
> A: DirectQuery sẽ không giúp nếu vấn đề là quá nhiều rows trong visual.  
> B: Incremental refresh giúp refresh nhanh hơn, không giúp query nhanh hơn.  
> D: Không phải giải pháp kỹ thuật.

---

### Question 20

You need to display the rank of each product by revenue in a table visual. The ranking should be based on ALL products in the catalog, not just those visible in the current filter context.

Which measure is correct?

**A.**
```dax
Revenue Rank = RANKX(DimProduct, [Total Revenue], , DESC)
```
**B.**
```dax
Revenue Rank = RANKX(ALL(DimProduct), [Total Revenue], , DESC, Dense)
```
**C.**
```dax
Revenue Rank = RANK([Total Revenue], DimProduct)
```
**D.**
```dax
Revenue Rank = RANKX(VALUES(DimProduct[ProductName]), [Total Revenue], , DESC)
```

**✅ Correct Answer: B**

> **Giải thích**: Để rank **dựa trên TẤT CẢ products** (không bị ảnh hưởng bởi filter hiện tại), cần dùng `ALL(DimProduct)` để xóa filter context:
>
> ```dax
> Revenue Rank = RANKX(
>     ALL(DimProduct),     -- Rank trong context TOÀN BỘ products
>     [Total Revenue],     -- Giá trị để so sánh
>     ,                    -- Value (bỏ trống)
>     DESC,                -- Cao nhất = rank 1
>     Dense                -- 1,2,2,3 (không gap)
> )
> ```
>
> A sai: `DimProduct` (không có ALL) → bị filter bởi context hiện tại → rank chỉ trong products đang hiển thị.  
> C sai: Không phải syntax DAX hợp lệ.  
> D sai: `VALUES()` trả về values trong current filter → tương tự A, không phải toàn bộ catalog.

---

# 5. CHEAT SHEET TỔNG HỢP NHANH

## 🔵 Data Model Design

| Cần gì | Giải pháp |
|--------|-----------|
| Một Dim dùng nhiều roles | Role-Playing Dimension + USERELATIONSHIP() |
| Many-to-Many thực sự | Bridge Table + Single cross-filter |
| Date Table với FY tùy chỉnh | CALENDAR() + thêm FY columns, hoặc CALENDARAUTO() |
| Sort tháng đúng thứ tự | Sort by Column → MonthNumber |
| ID columns xuất hiện trong Fields | Hide (không Delete nếu dùng cho relationship) |
| Bảng quá lớn, nhiều cột thừa | Remove columns trong Power Query |

## 🔵 Relationship Quick Reference

| Loại | Ký hiệu | Ví dụ |
|------|---------|-------|
| One-to-Many (chuẩn) | 1 → * | DimProduct → FactSales |
| Many-to-Many (qua bridge) | * → bridge → * | Product ↔ Category |
| One-to-One (ít dùng) | 1 ↔ 1 | Employee ↔ EmployeeDetail |

| Cross-filter | Dùng khi |
|-------------|---------|
| Single | Default — Star Schema chuẩn |
| Both | M2M với bridge table, hoặc khi cần filter 2 chiều |

## 🔵 DAX Functions Quan Trọng

| Nhu cầu | DAX |
|---------|-----|
| Override filter context | `CALCULATE(expr, filters...)` |
| Xóa mọi filter | `ALL(table)` hoặc `ALL(table[col])` |
| Xóa filter trừ một số cột | `ALLEXCEPT(table, col1, col2)` |
| Giữ slicer filter | `ALLSELECTED()` |
| Tính row-by-row rồi sum | `SUMX(table, expression)` |
| Lấy value từ bảng liên quan | `RELATED(Dim[Column])` |
| Kích hoạt inactive relationship | `USERELATIONSHIP(col1, col2)` |
| Semi-additive (closing) | `CALCULATE(SUM(...), LASTDATE(DimDate[Date]))` |
| Xếp hạng | `RANKX(ALL(table), [measure], , DESC, Dense)` |
| Chia an toàn (tránh /0) | `DIVIDE(numerator, denominator, alternateResult)` |
| Cache trong measure | `VAR x = expr RETURN ...` |

## 🔵 Time Intelligence

| Hàm | Kết quả |
|-----|---------|
| `TOTALYTD([M], DimDate[Date])` | Year-to-Date |
| `TOTALQTD([M], DimDate[Date])` | Quarter-to-Date |
| `TOTALMTD([M], DimDate[Date])` | Month-to-Date |
| `TOTALYTD([M], DimDate[Date], "06-30")` | YTD với FY ending June 30 |
| `CALCULATE([M], SAMEPERIODLASTYEAR(...))` | Cùng kỳ năm trước |
| `CALCULATE([M], PREVIOUSYEAR(...))` | Toàn bộ năm trước |
| `CALCULATE([M], PREVIOUSQUARTER(...))` | Quý trước |
| `CALCULATE([M], DATEADD(..., -1, YEAR))` | Dịch chuyển 1 năm |

**Điều kiện dùng Time Intelligence:**
1. ✅ Date table được **Mark as Date Table**
2. ✅ **Continuous** date range (không thiếu ngày)
3. ✅ Có **active relationship** giữa Date table và Fact table

## 🔵 Calculated Column vs Measure vs Calculated Table

| | Calc Column | Measure | Calc Table |
|-|-------------|---------|-----------|
| Lưu vào model | ✅ | ❌ | ✅ |
| Tính lúc | Refresh | Query | Refresh |
| Context | Row | Filter | N/A |
| Dùng làm slicer | ✅ | ❌ | ✅ |
| Tốn RAM | ✅ | ❌ | ✅ |

**Ưu tiên**: Measure > Calculated Column (khi có thể)

## 🔵 Semi-Additive Measures

| Loại measure | Ví dụ | DAX |
|-------------|-------|-----|
| **Fully Additive** | Revenue, Qty | SUM() thông thường |
| **Semi-Additive** | Inventory, Balance, Headcount | LASTDATE hoặc FIRSTDATE |
| **Non-Additive** | Ratio, %, Average | Tính lại, không SUM |

## 🔵 Performance Optimization

| Vấn đề | Giải pháp |
|--------|-----------|
| Model quá lớn | Remove columns/rows trong Power Query |
| Hide ≠ Remove | Luôn **Remove** trong PQ để tiết kiệm RAM thực sự |
| Measure chậm | Dùng VAR, tránh FILTER trên large table |
| DirectQuery chậm | Đảm bảo Query Folding, đặt non-foldable steps cuối |
| Bảng quá chi tiết | Reduce Granularity (Group By) |
| Cần biết gì chậm | Performance Analyzer → xem DAX query time |
| Optimize DAX sâu | DAX Studio (External Tool) → Server Timings |

## 🔵 Calculation Groups

**Khi nào dùng**: Áp dụng cùng một tập logic (Time Intelligence) cho nhiều base measures.

**Cấu trúc**: Calculation Group → Calculation Items → DAX dùng `SELECTEDMEASURE()`

**Tạo bằng**: Model view → **Calculation group**. Tabular Editor/TMDL là lựa chọn nâng cao, không bắt buộc.

## 🔵 Bổ sung DAX Patterns Thường Gặp Trong Thi

### SWITCH(TRUE(), ...) — Thay thế IF lồng nhau

```dax
// Thay vì IF lồng nhiều tầng:
Sales Tier = IF([Revenue] > 100000, "Platinum",
    IF([Revenue] > 50000, "Gold",
        IF([Revenue] > 10000, "Silver", "Bronze")))

// Dùng SWITCH(TRUE(), ...) — dễ đọc hơn:
Sales Tier =
SWITCH(
    TRUE(),
    [Revenue] > 100000, "Platinum",
    [Revenue] > 50000, "Gold",
    [Revenue] > 10000, "Silver",
    "Bronze"
)
```

### SELECTEDVALUE() và HASONEVALUE() — Dynamic Titles & Conditional Logic

```dax
// Dynamic report title dựa trên slicer selection
Report Title =
"Revenue Report for " &
SELECTEDVALUE(DimRegion[Region], "All Regions")

// Conditional formatting dựa trên single selection
Metric Value =
IF(
    HASONEVALUE(DimMetric[MetricName]),
    SWITCH(
        SELECTEDVALUE(DimMetric[MetricName]),
        "Revenue", [Total Revenue],
        "Cost", [Total Cost],
        "Profit", [Total Profit]
    ),
    BLANK()
)
```

| Hàm | Trả về | Dùng khi |
|-----|--------|---------|
| `SELECTEDVALUE(col, alt)` | Giá trị nếu chỉ có 1 giá trị trong filter, hoặc `alt` | Dynamic titles, conditional measures |
| `HASONEVALUE(col)` | TRUE nếu filter context chỉ có 1 giá trị | Kiểm tra trước khi dùng SELECTEDVALUE |
| `VALUES(col)` | Bảng tất cả giá trị trong filter context | Iteration, table function |

### RELATED vs RELATEDTABLE — Quick Reference

| Hàm | Dùng ở phía | Chiều quan hệ | Trả về | Ví dụ |
|-----|------------|-------------|--------|-------|
| `RELATED(col)` | Many (Fact) | → One (Dim) | Scalar value | `RELATED(DimProduct[Category])` |
| `RELATEDTABLE(table)` | One (Dim) | → Many (Fact) | Table | `COUNTROWS(RELATEDTABLE(FactSales))` |

---

*📌 Tài liệu được tổng hợp cho kỳ thi PL-300 — Microsoft Power BI Data Analyst Associate*  
*📌 Phần 2: Model the Data (25–30%)*  
*📌 Hiệu chỉnh theo PL-300 skills measured 20/04/2026 và Microsoft Learn đến 03/08/2026*  
*📌 Tạo bởi Antigravity AI Study Guide System*
