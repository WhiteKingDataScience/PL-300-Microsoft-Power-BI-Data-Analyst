# PL-300 Domain 1 - Prepare the data - 02 - Profile and clean the data

> **Domain:** Prepare the data (25-30%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.


## Objective chính thức được bao phủ

- Đánh giá dữ liệu bằng statistics và column properties.
- Xử lý inconsistencies, unexpected/null values và data quality issues.
- Xử lý data import errors.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Data profiling tools](https://learn.microsoft.com/en-us/power-query/data-profiling-tools)
- [Data types trong Power Query](https://learn.microsoft.com/en-us/power-query/data-types)
- [Error handling trong Power Query M](https://learn.microsoft.com/en-us/power-query/error-handling)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

---

# 2. PROFILE AND CLEAN THE DATA

## 2.1 Đánh giá dữ liệu

### 🔑 Kiến thức cốt lõi

Power Query Editor cung cấp 3 tính năng profiling mạnh mẽ để hiểu chất lượng dữ liệu **trước khi** load vào model.

### Bật Data Profiling:

```
Power Query Editor → View tab → 
✅ Column Quality
✅ Column Distribution  
✅ Column Profile
```

### Ba công cụ Profiling:

#### 1. Column Quality (Chất lượng cột)
Hiển thị phần trăm của mỗi cột:

| Loại | Màu | Ý nghĩa |
|------|-----|---------|
| **Valid** | Xanh | Giá trị hợp lệ, không lỗi, không null |
| **Error** | Đỏ | Giá trị gây lỗi (kiểu dữ liệu sai, etc.) |
| **Empty** | Vàng | Null hoặc blank |

#### 2. Column Distribution (Phân phối cột)
- Hiển thị **histogram** phân phối giá trị
- Thống kê: **Distinct** vs **Unique**

```
Ví dụ: [A, A, B, C, C, D]
Distinct = 4  (A, B, C, D — tất cả giá trị khác nhau)
Unique   = 2  (B, D — chỉ xuất hiện đúng 1 lần)
```

#### 3. Column Profile (Hồ sơ cột)
Thông tin thống kê chi tiết của cột được chọn:

| Thống kê | Ý nghĩa |
|---------|---------|
| **Count** | Tổng số hàng |
| **Error** | Số hàng có lỗi |
| **Empty** | Số hàng null/blank |
| **Distinct** | Số giá trị phân biệt |
| **Unique** | Số giá trị chỉ xuất hiện 1 lần |
| **Min/Max** | Giá trị nhỏ nhất/lớn nhất |
| **Average/Std.Dev** | Giá trị trung bình/độ lệch chuẩn |
| **Value Distribution** | Histogram phân phối |

> ⚠️ **Quan trọng**: Mặc định Power Query chỉ profile **1,000 hàng đầu tiên**. Để profile toàn bộ dataset: Nhấn **"Column profiling based on entire dataset"** ở góc dưới trái của Power Query Editor.

### 💡 Ví dụ thực tế:
Bạn nhận file CSV 500,000 dòng từ team Sales. Trước khi load, bật Column Quality để kiểm tra:
- Cột `CustomerID`: 100% Valid → OK
- Cột `Revenue`: 5% Error, 2% Empty → Cần xử lý
- Cột `Email`: 30% Empty → Đây là cột optional, có thể chấp nhận

---

## 2.2 Xử lý giá trị không nhất quán / Null / Lỗi chất lượng

### 🔑 Kiến thức cốt lõi

### Xử lý Null Values:

| Tình huống | Giải pháp trong Power Query |
|-----------|----------------------------|
| Thay null bằng giá trị mặc định | `Transform → Replace Values → Replace null with 0` |
| Loại bỏ hàng có null | `Home → Remove Rows → Remove Blank Rows` |
| Giữ nguyên null (hợp lệ) | Không cần làm gì |
| Fill null bằng giá trị trên/dưới | `Transform → Fill → Down / Up` |

**M code để thay null:**
```m
= Table.ReplaceValue(Source, null, 0, Replacer.ReplaceValue, {"Revenue"})
```

### Xử lý Inconsistent Values (giá trị không nhất quán):

Ví dụ: Cột `Country` có các dạng: "USA", "United States", "US", "united states"

| Vấn đề | Giải pháp |
|--------|-----------|
| Viết hoa không nhất quán | `Transform → Format → UPPERCASE / lowercase / Capitalize Each Word` |
| Khoảng trắng thừa | `Transform → Format → Trim` |
| Ký tự đặc biệt | `Transform → Format → Clean` (xóa non-printable characters) |
| Typos / Sai chính tả | `Transform → Replace Values` |

### Xử lý Duplicate Rows:

```
Home → Remove Rows → Remove Duplicates
```
hoặc chọn các cột xác định uniqueness rồi Right-click → Remove Duplicates.

### Data Quality — M Code thông dụng:

```m
// Lọc chỉ giữ hàng có Revenue > 0
= Table.SelectRows(Source, each [Revenue] > 0)

// Thay thế giá trị lỗi bằng null
= Table.ReplaceErrorValues(Source, {{"Revenue", null}})

// Fill Down (điền giá trị từ ô trên xuống)
= Table.FillDown(Source, {"Region"})
```

### 💡 Ví dụ thực tế:
Dataset khách hàng có vấn đề:
1. `City`: "hanoi", "Hanoi", "HANOI" → Dùng **Capitalize Each Word**
2. `Phone`: "  0912345678  " (có khoảng trắng) → Dùng **Trim**
3. `Age`: Có giá trị -5 và 150 (vô lý) → Dùng **Filter Rows** để loại bỏ

---

## 2.3 Xử lý lỗi import dữ liệu

### 🔑 Kiến thức cốt lõi

### Các lỗi phổ biến khi import và cách xử lý:

| Lỗi | Nguyên nhân | Giải pháp |
|-----|-------------|-----------|
| **DataFormat.Error** | Kiểu dữ liệu không khớp | Thay đổi data type hoặc replace error |
| **Expression.Error** | Cột/table không tồn tại | Kiểm tra tên cột, cập nhật query |
| **Formula.Firewall** | Privacy Level conflict | Cài đặt Privacy Level phù hợp |
| **Access is Denied** | Sai credentials hoặc không có quyền | Cập nhật credentials trong Data Source Settings |
| **File Not Found** | File đã bị di chuyển/xóa | Cập nhật đường dẫn file, dùng Parameter |
| **Connection Timeout** | Server chậm hoặc mạng lỗi | Tăng timeout, kiểm tra kết nối mạng |
| **Invalid Column Name** | Schema database thay đổi | Cập nhật query theo schema mới |

### Xử lý Error Values trong cột:

**Option 1: Remove Error Rows**
```
Home → Remove Rows → Remove Errors
```

**Option 2: Replace Errors với giá trị cụ thể**
```
Right-click cột → Replace Errors → nhập giá trị thay thế (VD: 0 hoặc null)
```

**M Code:**
```m
= Table.ReplaceErrorValues(PreviousStep, {{"SalesAmount", 0}, {"Quantity", null}})
```

**Option 3: Keep Error Rows để điều tra**
```
Home → Keep Rows → Keep Errors
```

### Try...Otherwise pattern trong M:
```m
// An toàn hơn khi convert data type
= Table.AddColumn(Source, "SafeNumber", 
    each try Number.From([TextColumn]) otherwise null)
```

### 💡 Ví dụ thực tế:
Import file CSV có cột `UnitPrice` được format như "1.500,00" (kiểu Châu Âu). Power BI đọc sai thành text/error. Giải pháp: **Change Type → Using Locale** → chọn locale phù hợp (VD: "German (Germany)").

---
