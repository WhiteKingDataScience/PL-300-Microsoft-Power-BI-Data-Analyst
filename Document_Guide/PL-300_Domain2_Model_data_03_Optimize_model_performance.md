# PL-300 Domain 2 - Model the data - 03 - Optimize model performance

> **Domain:** Model the data (25-30%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.


## Objective chính thức được bao phủ

- Loại bỏ rows/columns không cần thiết.
- Tìm measures, relationships và visuals chậm bằng Performance Analyzer và DAX query view.
- Cải thiện hiệu năng bằng cách giảm granularity.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Optimization guide for Power BI](https://learn.microsoft.com/en-us/power-bi/guidance/power-bi-optimization)
- [Performance Analyzer](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-performance-analyzer)
- [DAX query view](https://learn.microsoft.com/en-us/power-bi/transform-model/dax-query-view)
- [Data reduction techniques](https://learn.microsoft.com/en-us/power-bi/guidance/import-modeling-data-reduction)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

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
