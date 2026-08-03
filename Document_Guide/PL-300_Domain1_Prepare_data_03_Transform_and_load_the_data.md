# PL-300 Domain 1 - Prepare the data - 03 - Transform and load the data

> **Domain:** Prepare the data (25-30%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.

> [!IMPORTANT]
> **Skill trọng tâm để luyện:** Đây là objective rộng và cần hands-on. Phải làm được toàn bộ lab bằng tay, đặc biệt data types, merge/append, unpivot, keys, staging query và query folding.

## Objective chính thức được bao phủ

- Chọn column data types phù hợp; tạo và transform columns.
- Group/aggregate rows; pivot, unpivot và transpose.
- Chuyển semi-structured data thành table.
- Tạo fact/dimension tables; nhận diện keys cho relationships.
- Phân biệt reference/duplicate và ảnh hưởng của chúng.
- Merge/append queries; cấu hình data loading cho queries.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Power Query best practices](https://learn.microsoft.com/en-us/power-query/best-practices)
- [Query folding guidance](https://learn.microsoft.com/en-us/power-bi/guidance/power-query-folding)
- [Query folding indicators](https://learn.microsoft.com/en-us/power-query/step-folding-indicators)
- [Referencing Power Query queries](https://learn.microsoft.com/en-us/power-bi/guidance/power-query-referenced-queries)
- [Power Query M function reference](https://learn.microsoft.com/en-us/powerquery-m/power-query-m-function-reference)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

---

## Lab bắt buộc - một query M hoàn chỉnh từ dữ liệu wide đến fact table

Ví dụ dưới đây có thể dán nguyên khối vào **Power Query Editor -> New Source -> Blank Query -> Advanced Editor**. Lab này luyện Append, data type, Unpivot, Merge, Expand và tạo key hiển thị trong một luồng có đủ `let ... in`.

```m
let
    // Hai nguồn cùng schema: tình huống thực tế có thể là hai CSV/tháng khác nhau.
    SalesBatchA = #table(
        type table [OrderID = Int64.Type, ProductCode = text, Jan = number, Feb = number, Mar = number],
        {
            {1001, "P01", 1200, 1500, 1700},
            {1002, "P02",  800, null, 1100}
        }
    ),
    SalesBatchB = #table(
        type table [OrderID = Int64.Type, ProductCode = text, Jan = number, Feb = number, Mar = number],
        {
            {1003, "P01",  900, 1300, 1600},
            {1004, "P03",  500,  700,  950}
        }
    ),

    // Append = nối thêm rows vì hai bảng có cùng schema.
    AppendedSales = Table.Combine({SalesBatchA, SalesBatchB}),

    // Đặt type rõ ràng. Với source hỗ trợ folding, nên filter/remove columns sớm.
    TypedSales = Table.TransformColumnTypes(
        AppendedSales,
        {
            {"OrderID", Int64.Type},
            {"ProductCode", type text},
            {"Jan", Currency.Type},
            {"Feb", Currency.Type},
            {"Mar", Currency.Type}
        },
        "en-US"
    ),

    // Unpivot biến ba cột tháng thành hai cột Month/Revenue.
    UnpivotedMonths = Table.Unpivot(
        TypedSales,
        {"Jan", "Feb", "Mar"},
        "Month",
        "Revenue"
    ),

    // Dimension mẫu. Trong project thật, đây nên là query DimProduct riêng.
    DimProduct = #table(
        type table [ProductKey = Int64.Type, ProductCode = text, ProductName = text, Category = text],
        {
            {1, "P01", "Laptop",  "Technology"},
            {2, "P02", "Monitor", "Technology"},
            {3, "P03", "Desk",    "Furniture"}
        }
    ),

    // Merge = nối thêm columns theo key; dùng Left Outer để giữ mọi sales row.
    MergedProduct = Table.NestedJoin(
        UnpivotedMonths,
        {"ProductCode"},
        DimProduct,
        {"ProductCode"},
        "Product",
        JoinKind.LeftOuter
    ),
    ExpandedProduct = Table.ExpandTableColumn(
        MergedProduct,
        "Product",
        {"ProductKey", "ProductName", "Category"},
        {"ProductKey", "ProductName", "Category"}
    ),

    // Key hiển thị; relationship vẫn nên dùng ProductKey kiểu Whole Number.
    AddedPeriodKey = Table.AddColumn(
        ExpandedProduct,
        "PeriodKey",
        each "2026-" & [Month],
        type text
    ),
    ReorderedColumns = Table.ReorderColumns(
        AddedPeriodKey,
        {"OrderID", "ProductKey", "ProductCode", "ProductName", "Category", "PeriodKey", "Revenue"}
    )
in
    ReorderedColumns
```

### Tự kiểm tra sau khi chạy

1. `Table.Combine` làm tăng rows; `Table.NestedJoin` tạo nested table column và cần Expand.
2. Unpivot làm schema bền hơn khi có nhiều kỳ; trong thực tế nên dùng **Unpivot Other Columns** nếu các cột tháng mới sẽ xuất hiện.
3. Nếu `ProductCode` không unique trong dimension, Merge có thể nhân bản fact rows. Luôn kiểm tra uniqueness trước khi tạo relationship one-to-many.
4. Tách `DimProduct` thành query riêng: dùng **Reference** khi muốn tái sử dụng staging logic; tắt **Enable load** cho query staging, không tắt cho fact/dimension cần vào model.
5. Với SQL source, mở folding indicator hoặc **View Native Query** sau từng step; ví dụ `#table` ở lab này là in-memory nên không có native SQL để fold.


# 3. TRANSFORM AND LOAD THE DATA

## 3.1 Chọn kiểu dữ liệu cột phù hợp

### 🔑 Kiến thức cốt lõi

### Các kiểu dữ liệu trong Power BI:

| Kiểu | Mô tả | Ví dụ |
|------|-------|-------|
| **Whole Number** | Số nguyên | ID, Count, Quantity |
| **Decimal Number** | Số thực | Revenue, Price |
| **Fixed Decimal Number** | Số tiền, 4 chữ số thập phân | Currency fields |
| **Text** | Chuỗi ký tự | Name, Description, Code |
| **Date** | Chỉ ngày, không giờ | BirthDate, OrderDate |
| **Date/Time** | Ngày và giờ | OrderDateTime, CreatedAt |
| **Date/Time/Timezone** | Bao gồm timezone | Timestamp với timezone |
| **Time** | Chỉ giờ | ShiftStart, Duration |
| **Duration** | Khoảng thời gian | TaskDuration |
| **True/False** | Boolean | IsActive, HasDiscount |
| **Binary** | File, hình ảnh | Ít dùng trong report |

> ⚠️ **Lưu ý**: Cột ID (CustomerID, OrderID) dù là số nhưng KHÔNG nên để kiểu Number — nên để **Text** để tránh Power BI tự tính tổng/trung bình vô nghĩa.

### Đặt kiểu dữ liệu trong Power Query:

```
Chọn cột → Home → Data Type (dropdown) → Chọn kiểu phù hợp
```

**M Code:**
```m
= Table.TransformColumnTypes(Source, {
    {"OrderDate", type date},
    {"Revenue", type number},
    {"CustomerID", type text},
    {"IsActive", type logical}
})
```

---

## 3.2 Tạo và Transform cột

### 🔑 Kiến thức cốt lõi

### Custom Column vs Conditional Column vs Column from Examples:

| Loại | Khi nào dùng | Ví dụ |
|------|-------------|-------|
| **Custom Column** | Logic phức tạp, dùng M code | Tính giá sau thuế |
| **Conditional Column** | Logic if/else đơn giản, không cần code | Phân loại doanh thu |
| **Column from Examples** | Biết output muốn, để PQ tự suy code | Extract text pattern |
| **Duplicate Column** | Cần bản sao để transform | Giữ original, tạo bản đã format |
| **Merged Column** | Ghép nhiều cột text | FullName = First + " " + Last |
| **Split Column** | Tách cột text theo delimiter | Address → Street, City, ZIP |

### Custom Column — M Code phổ biến:

```m
// Tính tuổi từ ngày sinh
= Date.Year(DateTime.LocalNow()) - Date.Year([BirthDate])

// Phân loại doanh thu
= if [Revenue] > 100000 then "High"
  else if [Revenue] > 50000 then "Medium"
  else "Low"

// Ghép tên
= [FirstName] & " " & [LastName]

// Extract năm từ date
= Date.Year([OrderDate])

// Tính số ngày giữa 2 ngày
= Duration.Days([EndDate] - [StartDate])
```

### Transform cột text phổ biến:

| Transform | Mô tả |
|-----------|-------|
| **Trim** | Xóa khoảng trắng đầu/cuối |
| **Clean** | Xóa non-printable characters |
| **UPPERCASE** | Chuyển hoa toàn bộ |
| **lowercase** | Chuyển thường toàn bộ |
| **Capitalize Each Word** | Viết hoa đầu mỗi từ |
| **Prefix/Suffix** | Thêm tiền tố/hậu tố |
| **Extract** | Lấy một phần text |
| **Split** | Tách cột theo delimiter |

---

## 3.3 Group và Aggregate Rows

### 🔑 Kiến thức cốt lõi

**Group By** cho phép tổng hợp dữ liệu chi tiết thành dữ liệu tóm tắt — tương tự như `GROUP BY` trong SQL.

### Cách thực hiện:

```
Home → Group By → Chọn cột group → Thêm aggregations
```

### Các aggregation có sẵn:

| Aggregation | Mô tả |
|-------------|-------|
| **Sum** | Tổng |
| **Average** | Trung bình |
| **Min** | Nhỏ nhất |
| **Max** | Lớn nhất |
| **Count** | Đếm số hàng |
| **Count Distinct** | Đếm số giá trị phân biệt |
| **All Rows** | Giữ nguyên tất cả hàng (tạo nested table) |

### Ví dụ M Code:

```m
= Table.Group(Source, 
    {"Region", "Category"},
    {
        {"TotalRevenue", each List.Sum([Revenue]), type number},
        {"OrderCount", each Table.RowCount(_), Int64.Type},
        {"AvgRevenue", each List.Average([Revenue]), type number}
    }
)
```

---

## 3.4 Pivot, Unpivot, và Transpose

### 🔑 Kiến thức cốt lõi — THƯỜNG XUẤT HIỆN TRONG ĐỀ THI!

### PIVOT (Xoay hàng thành cột):

**Khi nào dùng**: Khi data theo dạng list (dọc) cần chuyển sang dạng matrix (ngang).

**Trước khi pivot:**
| Product | Quarter | Revenue |
|---------|---------|---------|
| A | Q1 | 100 |
| A | Q2 | 200 |
| B | Q1 | 150 |
| B | Q2 | 250 |

**Sau khi pivot (Pivot Column = Quarter, Values = Revenue):**
| Product | Q1 | Q2 |
|---------|----|----|
| A | 100 | 200 |
| B | 150 | 250 |

**Cách thực hiện:**
```
Chọn cột Quarter → Transform → Pivot Column → Values Column: Revenue → Aggregation: Sum
```

---

### UNPIVOT (Xoay cột thành hàng):

**Khi nào dùng**: Khi data theo dạng matrix cần chuyển về dạng list để Power BI phân tích.

**Trước khi unpivot:**
| Product | Q1 | Q2 | Q3 |
|---------|----|----|-----|
| A | 100 | 200 | 300 |

**Sau khi unpivot:**
| Product | Attribute | Value |
|---------|-----------|-------|
| A | Q1 | 100 |
| A | Q2 | 200 |
| A | Q3 | 300 |

**Cách thực hiện:**
```
Chọn các cột cần unpivot → Transform → Unpivot Columns
```
Hoặc **Unpivot Other Columns** (chọn cột giữ nguyên, unpivot phần còn lại — an toàn hơn khi schema thay đổi).

---

### TRANSPOSE (Hoán vị hàng và cột):

**Khi nào dùng**: Khi header thực sự nằm ở cột đầu tiên thay vì hàng đầu.

```
Transform → Transpose
```

> ⚠️ **Lưu ý**: Transpose thường cần kết hợp với **Use First Row as Headers** sau đó.

---

### So sánh nhanh:

| Thao tác | Chiều chuyển đổi | Use case phổ biến |
|----------|-----------------|-------------------|
| **Pivot** | Hàng → Cột | List data → Matrix/Cross-tab |
| **Unpivot** | Cột → Hàng | Excel-style data → Proper table |
| **Transpose** | Hoán vị toàn bộ | Header ở cột trái → Chuyển thành hàng |

---

## 3.5 Chuyển đổi dữ liệu bán cấu trúc (Semi-Structured)

### 🔑 Kiến thức cốt lõi

**Dữ liệu bán cấu trúc** là dữ liệu có cấu trúc nhưng không hoàn toàn dạng tabular — điển hình là JSON, XML, và nested tables.

### JSON:

```
Get Data → JSON → Chọn file → Click Expand icon trên cột Record/List
```

**Ví dụ JSON:**
```json
[{"OrderID": 1, "Customer": {"Name": "An", "City": "HN"}, "Items": [...]}]
```

Trong Power Query:
- Cột `Customer` kiểu `Record` → click **Expand** → tách thành `Customer.Name`, `Customer.City`
- Cột `Items` kiểu `List` → click **Expand** → tạo thêm hàng

### XML:
```
Get Data → XML → Chọn file → Expand từng cấp nested table
```

### Folder Connector — Combine Files:

Khi cần import nhiều file cùng format:
```
Get Data → Folder → Chọn folder → Combine → Combine & Transform Data
```
Power BI tự động combine tất cả files, dùng file đầu tiên làm sample để define schema.

---

## 3.6 Fact Table và Dimension Table

### 🔑 Kiến thức cốt lõi

### Star Schema — Mô hình dữ liệu chuẩn trong Power BI:

```
DimDate    DimCustomer    DimProduct
   |             |              |
   └─────────────┴──────────────┘
                 │
            FactSales
   (OrderID, DateID, CustomerID, ProductID, Quantity, Revenue)
```

### So sánh Fact Table vs Dimension Table:

| | Fact Table | Dimension Table |
|-|-----------|----------------|
| **Chứa gì** | Transactions + Measures | Attributes/Descriptors |
| **Kích thước** | Lớn (triệu–tỷ hàng) | Nhỏ hơn |
| **Key** | Foreign Keys (FK) — duplicate OK | Primary Key (PK) — MUST be UNIQUE |
| **Ví dụ** | FactSales, FactOrders | DimProduct, DimDate, DimCustomer |
| **Granularity** | Mỗi hàng = 1 transaction | Mỗi hàng = 1 entity |

### Star Schema vs Snowflake Schema:

- **Star Schema**: Dimension tables **phẳng** (denormalized) — **Preferred** trong Power BI
- **Snowflake Schema**: Dimension tables **normalize thành nhiều bảng** — Performance thấp hơn

> ✅ **Best Practice**: Nếu source data là snowflake, hãy flatten (denormalize) dimensions trong Power Query bằng cách Merge các bảng dimension lại.

### Date Dimension — Đặc biệt quan trọng:

Để dùng **Time Intelligence DAX** (YTD, QTD, SAMEPERIODLASTYEAR, etc.):
1. Có bảng Date dimension riêng biệt
2. Cột Date không có ngày bị thiếu (continuous date range)
3. Đánh dấu là "Mark as Date Table" trong Power BI

---

## 3.7 Reference vs Duplicate Query

### 🔑 Kiến thức cốt lõi — THƯỜNG XUẤT HIỆN TRONG ĐỀ THI!

### Duplicate Query (Sao chép query):

- Tạo **bản sao độc lập** của query
- Thực thi **toàn bộ steps từ đầu** (re-execute tất cả steps)
- Thay đổi ở query gốc **KHÔNG** ảnh hưởng đến duplicate
- **Use case**: Muốn thử nghiệm transform khác nhau trên cùng nguồn dữ liệu

### Reference Query (Tham chiếu query):

- Tạo query **phụ thuộc** vào query gốc
- **Bắt đầu từ kết quả** của query được tham chiếu
- Thay đổi ở query gốc **CÓ** ảnh hưởng đến reference
- **Use case**: Tạo nhiều tables từ một base query đã được cleaned

### Sơ đồ so sánh:

```
DUPLICATE:
Source → StepsA → StepsB → [Query Original]
Source → StepsA → StepsB → [Duplicate Query]  ← chạy lại từ đầu

REFERENCE:
Source → StepsA → StepsB → [Base Query (Enable Load = OFF)]
                                    │
                          ┌─────────┴─────────┐
                    [Reference 1]       [Reference 2]
                  (filter Domestic)  (filter International)
```

### Ảnh hưởng đến Performance:

| Loại | Performance | Lý do |
|------|-------------|-------|
| **Duplicate** | ❌ Tốn tài nguyên hơn | Chạy lại toàn bộ steps từ nguồn |
| **Reference** | ✅ Hiệu quả hơn | Dùng kết quả đã tính của base query |

---

## 3.8 Merge và Append Queries

### 🔑 Kiến thức cốt lõi

### APPEND Queries (Nối dọc — UNION):

**Dùng khi**: Kết hợp các tables có **cùng cấu trúc (cùng cột)** theo chiều dọc.

```
Bảng A (Q1 data)  +  Bảng B (Q2 data)
→ Tất cả hàng của cả hai bảng trong một bảng
```

```
Home → Append Queries → Append Queries as New
```
Để append 3+ tables: chọn "Three or more tables".

---

### MERGE Queries (Nối ngang — JOIN):

**Dùng khi**: Kết hợp hai tables theo **khóa chung** để thêm cột từ bảng phụ.

### Các loại Join trong Power Query:

| Join Type | SQL Tương đương | Kết quả |
|-----------|----------------|---------|
| **Left Outer** | LEFT JOIN | Tất cả hàng bảng trái + match bảng phải |
| **Right Outer** | RIGHT JOIN | Match bảng trái + tất cả hàng bảng phải |
| **Full Outer** | FULL OUTER JOIN | Tất cả hàng cả hai bảng |
| **Inner** | INNER JOIN | Chỉ hàng khớp ở cả hai bảng |
| **Left Anti** | LEFT ANTI JOIN | Hàng bảng trái **không khớp** bảng phải |
| **Right Anti** | RIGHT ANTI JOIN | Hàng bảng phải **không khớp** bảng trái |

> ✅ **Best Practice**: Trong Power BI, nên dùng **Relationships** thay vì Merge khi có thể — để Power BI tối ưu hóa query và performance. Merge phù hợp khi cần flatten data trong Power Query (VD: snowflake → star schema).

---

## 3.9 Xác định và tạo Keys cho Relationships

### 🔑 Kiến thức cốt lõi

### Primary Key (PK) và Foreign Key (FK):

| Loại Key | Vị trí | Đặc điểm |
|---------|--------|---------|
| **Primary Key (PK)** | Dimension Table | Unique, Not Null, mỗi hàng một giá trị |
| **Foreign Key (FK)** | Fact Table | Tham chiếu đến PK của dimension |

### Yêu cầu cho Relationship trong Power BI:

1. **PK phải unique**: Cột làm PK ở phía "one" phải không có duplicate
2. **Không null trong PK**: Blank/null trong PK sẽ gây ra relationship warning
3. **Data types phải khớp**: Cả hai phía phải có cùng data type

### Tạo Surrogate Key khi cần:

```m
// Tạo Index làm Surrogate Key trong Power Query
= Table.AddIndexColumn(Source, "DimProductKey", 1, 1, Int64.Type)
```

### Composite Key (Khóa tổng hợp):

Power BI không hỗ trợ composite key trực tiếp trong relationships. Phải tạo cột tổng hợp:
```m
= Table.AddColumn(Source, "CompositeKey", 
    each [Region] & "_" & Text.From([Year]) & "_" & [Category])
```

### Xử lý Many-to-Many Relationships:

Tránh many-to-many trực tiếp — thay vào đó tạo **Bridge Table** (bảng cầu nối):
```
DimProduct ←→ BridgeProductCategory ←→ DimCategory
```

---

## 3.10 Configure Data Loading for Queries

### 🔑 Kiến thức cốt lõi

### Query Properties — Load Settings:

```
Right-click Query → Properties → 
☐ Enable load
☐ Include in report refresh
```

### Các tùy chọn Load:

| Cài đặt | Ý nghĩa | Use case |
|---------|---------|---------|
| **Enable load = ON** | Query được load vào data model | Bảng cần dùng trong report |
| **Enable load = OFF** | Query chỉ tồn tại trong PQ, không load vào model | Staging/intermediate queries |
| **Include in refresh = ON** | Sẽ refresh khi scheduled refresh chạy | Bảng cần cập nhật |
| **Include in refresh = OFF** | Không refresh — dữ liệu tĩnh | Reference/lookup tables ít thay đổi |

### Tại sao tắt Enable Load cho một số queries?

- **Staging queries**: Các bước trung gian không cần load vào model
- **Reference queries**: Chỉ dùng để từ đó tạo query khác
- **Giảm kích thước model**: Chỉ load tables thực sự cần thiết
- **Tăng performance refresh**: Ít tables = refresh nhanh hơn

> ⚠️ **Lưu ý quan trọng**: Query bị tắt Enable Load vẫn được **thực thi** nếu có query khác **reference** đến nó. Tắt Enable Load chỉ ngăn việc lưu kết quả vào model, không ngăn query chạy.

---
