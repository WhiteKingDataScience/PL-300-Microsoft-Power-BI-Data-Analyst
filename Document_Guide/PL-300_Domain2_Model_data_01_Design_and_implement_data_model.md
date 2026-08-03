# PL-300 Domain 2 - Model the data - 01 - Design and implement a data model

> **Domain:** Model the data (25-30%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.


## Objective chính thức được bao phủ

- Cấu hình table và column properties.
- Triển khai role-playing dimensions.
- Xác định cardinality và cross-filter direction.
- Tạo common date table.
- Chọn đúng use case cho calculated columns và calculated tables.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Understand star schema](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)
- [Model relationships](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-relationships-understand)
- [Active và inactive relationships](https://learn.microsoft.com/en-us/power-bi/guidance/relationships-active-inactive)
- [Design guidance for date tables](https://learn.microsoft.com/en-us/power-bi/guidance/model-date-tables)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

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

Với **Classic time intelligence**, mô hình cần một bảng ngày hợp lệ; Power BI có thể tạo bảng ẩn bằng Auto date/time, nhưng một **Date table tường minh** là lựa chọn nên dùng trong mô hình thực tế để kiểm soát lịch, fiscal year và quan hệ. Với **Calendar-based time intelligence** mới, `Mark as date table` không luôn bắt buộc; hãy đọc rõ loại time intelligence trong scenario.

### Yêu cầu của một Date Table hợp lệ:

1. ✅ Có cột `Date` kiểu **Date** (không phải DateTime)
2. ✅ **Không có ngày bị thiếu** trong khoảng thời gian phân tích (continuous)
3. ✅ **Không có ngày trùng lặp** (mỗi ngày xuất hiện đúng 1 lần)
4. ✅ Với Classic time intelligence và bảng ngày tự tạo, **Mark as Date Table** khi scenario/yêu cầu mô hình đòi hỏi
5. ✅ Cột `Date` phải là **unique** và **not null**

### Cách 1: Tạo bằng DAX (Recommended — phổ biến nhất trong thi)

```dax
DimDate =
ADDCOLUMNS(
    CALENDAR(DATE(2020, 1, 1), DATE(2026, 12, 31)),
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

**Tại sao quan trọng?** Khi dùng Classic time intelligence và Mark as Date Table:
- Power BI dùng cột ngày đã chọn làm cột ngày chuẩn của mô hình thay vì phụ thuộc vào bảng ngày ẩn
- Bạn kiểm soát calendar/fiscal calendar và các quan hệ với fact table
- Các phép tính như `TOTALYTD` và `SAMEPERIODLASTYEAR` có ngữ nghĩa thời gian nhất quán

> Tham khảo hiện hành: [Set and use date tables](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-date-tables) và [Date table design guidance](https://learn.microsoft.com/en-us/power-bi/guidance/model-date-tables).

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
Average Line Revenue = AVERAGE(FactSales[Revenue])
Revenue % of Total = DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(DimProduct)))
```

> `AVERAGE(FactSales[Revenue])` là trung bình theo **fact row/line**, không mặc định là Average Order Value. Muốn Average Order Value, dùng `[Total Revenue] / DISTINCTCOUNT(FactSales[OrderID])` hoặc aggregate theo OrderID trước.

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
