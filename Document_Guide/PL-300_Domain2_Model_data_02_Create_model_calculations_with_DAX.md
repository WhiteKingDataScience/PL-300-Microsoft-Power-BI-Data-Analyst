# PL-300 Domain 2 - Model the data - 02 - Create model calculations with DAX

> **Domain:** Model the data (25-30%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.

> [!IMPORTANT]
> **Skill trọng tâm để luyện:** Mục tiêu không chỉ viết đúng cú pháp mà còn giải thích được row context, filter context, context transition và vì sao một measure thay đổi theo visual.

## Objective chính thức được bao phủ

- Tạo single aggregation measures và dùng CALCULATE.
- Triển khai time intelligence và basic statistical functions.
- Tạo semi-additive measures và quick measures.
- Tạo calculated tables/columns và calculation groups.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [DAX overview](https://learn.microsoft.com/en-us/dax/dax-overview)
- [CALCULATE](https://learn.microsoft.com/en-us/dax/calculate-function-dax)
- [Time intelligence functions](https://learn.microsoft.com/en-us/dax/time-intelligence-functions-dax)
- [Calculation groups](https://learn.microsoft.com/en-us/analysis-services/tabular-models/calculation-groups)
- [DAX function reference](https://learn.microsoft.com/en-us/dax/dax-function-reference)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

---

## Lab bắt buộc - bộ measure DAX tối thiểu cho kỳ thi PL-300

Giả sử model có `FactSales[OrderID, OrderDate, ProductKey, Quantity, UnitPrice, Balance]`, quan hệ many-to-one tới `DimDate[Date]` và `DimProduct[ProductKey]`; `DimDate` đã được **Mark as date table**. Tạo lần lượt các measure sau, sau đó đặt chúng vào Matrix theo Year/Month và Category để quan sát filter context.

```dax
Total Revenue =
SUMX(
    FactSales,
    FactSales[Quantity] * FactSales[UnitPrice]
)

Order Count =
DISTINCTCOUNT(FactSales[OrderID])

Average Order Value =
DIVIDE([Total Revenue], [Order Count])

Revenue YTD =
TOTALYTD(
    [Total Revenue],
    DimDate[Date]
)

Revenue Previous Year =
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR(DimDate[Date])
)

Revenue YoY Change =
[Total Revenue] - [Revenue Previous Year]

Revenue YoY % =
DIVIDE(
    [Revenue YoY Change],
    [Revenue Previous Year]
)

Revenue % of Visible Selection =
DIVIDE(
    [Total Revenue],
    CALCULATE(
        [Total Revenue],
        ALLSELECTED(DimProduct)
    )
)

// Semi-additive: cộng theo entity nhưng lấy snapshot cuối trong time context.
Closing Balance =
CALCULATE(
    SUM(FactSales[Balance]),
    LASTDATE(DimDate[Date])
)
```

### Bài kiểm tra context

- Chọn một month trong slicer: `[Total Revenue]` đổi theo filter context; calculated column không tự tính lại theo slicer.
- Đặt Category ở rows: mẫu `ALLSELECTED(DimProduct)` giữ selection bên ngoài nhưng bỏ context chi tiết cần thiết để tính tỷ lệ trên phạm vi đang chọn.
- Nếu time-intelligence trả blank/sai, kiểm tra date table liên tục, data type Date, relationship active và filter đi từ `DimDate` sang fact.
- Dùng Performance Analyzer rồi **Copy query** để xem DAX query do visual phát sinh; đừng tối ưu measure chỉ dựa trên độ dài công thức.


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

// Average Order Value: doanh thu / số order duy nhất
// AVERAGEX trên FactSales sẽ ra average line value, không phải average order.
Average Order Value =
DIVIDE(
    [Total Revenue],
    DISTINCTCOUNT(FactSales[OrderID])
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
