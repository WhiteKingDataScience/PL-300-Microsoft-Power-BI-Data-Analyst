# 📊 PL-300 STUDY GUIDE — Phần 1: Prepare the Data (25–30%)

> **Bản hiệu chỉnh:** 03/08/2026  
> **Căn cứ:** Microsoft Learn — PL-300 skills measured có hiệu lực từ 20/04/2026  
> **Nguyên tắc cập nhật:** Giữ nguyên cấu trúc và phong cách tài liệu gốc; sửa nội dung lỗi thời, hiệu chỉnh câu hỏi sai và bổ sung ghi chú thi cần thiết.

> **Mục tiêu**: Nắm chắc toàn bộ kiến thức, ví dụ thực tế, và câu hỏi thi mô phỏng cho phần **Prepare the Data** trong kỳ thi PL-300.

---

# MỤC LỤC

1. [Get or Connect to Data](#1-get-or-connect-to-data)
   - 1.1 Xác định và kết nối nguồn dữ liệu / Shared Semantic Model
   - 1.2 Thay đổi cài đặt nguồn dữ liệu
   - 1.3 DirectLake vs DirectQuery vs Import
   - 1.4 Tạo và chỉnh sửa Parameters
2. [Profile and Clean the Data](#2-profile-and-clean-the-data)
   - 2.1 Đánh giá dữ liệu (thống kê, thuộc tính cột)
   - 2.2 Xử lý giá trị không nhất quán / null / lỗi
   - 2.3 Xử lý lỗi import dữ liệu
3. [Transform and Load the Data](#3-transform-and-load-the-data)
   - 3.1 Chọn kiểu dữ liệu cột phù hợp
   - 3.2 Tạo và transform cột
   - 3.3 Group và Aggregate
   - 3.4 Pivot, Unpivot, Transpose
   - 3.5 Chuyển đổi dữ liệu bán cấu trúc
   - 3.6 Fact Table và Dimension Table
   - 3.7 Reference vs Duplicate Query
   - 3.8 Merge và Append Queries
   - 3.9 Keys cho Relationships
   - 3.10 Configure Data Loading
4. [Câu hỏi thi mô phỏng (18 câu)](#4-câu-hỏi-thi-mô-phỏng)
5. [Cheat Sheet Tổng hợp Nhanh](#5-cheat-sheet-tổng-hợp-nhanh)

---

# 1. GET OR CONNECT TO DATA

## 1.1 Xác định và kết nối nguồn dữ liệu / Shared Semantic Model

### 🔑 Kiến thức cốt lõi

Power BI hỗ trợ hơn 150+ connectors để kết nối đến các nguồn dữ liệu khác nhau. Việc chọn đúng connector và hiểu cách kết nối đến **Shared Semantic Model** (trước đây gọi là Shared Dataset) là kỹ năng thiết yếu.

### Các loại nguồn dữ liệu chính:

| Loại | Ví dụ | Ghi chú |
|------|-------|---------|
| **Files** | Excel, CSV, XML, JSON, PDF | Phổ biến nhất trong doanh nghiệp nhỏ |
| **Databases** | SQL Server, Oracle, MySQL, PostgreSQL | Kết nối trực tiếp hoặc qua Gateway |
| **Online Services** | SharePoint, Dynamics 365, Salesforce, Google Analytics | Cần xác thực OAuth |
| **Azure** | Azure SQL, Synapse, Data Lake, Blob Storage | Tích hợp mạnh với Power BI |
| **Power Platform** | Dataverse, Power BI Datasets (Shared Semantic Model) | Tái sử dụng model đã được publish |
| **Other** | Web, ODBC, OData, REST API | Linh hoạt, cần cấu hình thêm |

### Shared Semantic Model (Shared Dataset):

**Shared Semantic Model** là một dataset đã được publish lên Power BI Service mà nhiều report khác nhau có thể kết nối và tái sử dụng.

**Lợi ích:**
- ✅ **Single source of truth**: Tất cả report dùng cùng một định nghĩa metric
- ✅ **Giảm redundancy**: Không cần rebuild logic trong mỗi file `.pbix`
- ✅ **Quản lý tập trung**: Thay đổi ở một chỗ → tất cả report tự cập nhật
- ✅ **Governance**: Kiểm soát quyền truy cập dữ liệu

**Cách kết nối:**
```
Home → Get Data → Power BI semantic models
→ Chọn workspace → Chọn semantic model → Connect
```

> ⚠️ **Lưu ý quan trọng**: Khi kết nối đến Shared Semantic Model, bạn **không thể chỉnh sửa Power Query** của model gốc. Bạn chỉ có thể tạo thêm measures, visuals trong report của mình.

### 💡 Ví dụ thực tế:
Công ty ABC có một dataset "Sales_Semantic_Model" được duy trì bởi team BI. Các bộ phận Marketing, Finance, Operations đều kết nối đến model này để tạo report riêng. Khi Sales Manager thay đổi định nghĩa "Net Revenue", tất cả các report tự động phản ánh thay đổi.

---

## 1.2 Thay đổi cài đặt nguồn dữ liệu

### 🔑 Kiến thức cốt lõi

Khi nguồn dữ liệu thay đổi (server mới, credentials mới, file di chuyển), bạn cần biết cách cập nhật cài đặt.

### Data Source Settings:

**Vị trí trong Power BI Desktop:**
```
Home → Transform Data → Data Source Settings
```

**Các thông tin có thể thay đổi:**

| Thông tin | Mô tả |
|-----------|-------|
| **Credentials** | Username/Password, API Key, OAuth, Anonymous |
| **Privacy Level** | None, Public, Organizational, Private |
| **Connection String** | Server name, database name, file path |
| **Gateway** | On-premises data gateway configuration |

### Privacy Levels — Quan trọng!

Privacy Levels kiểm soát việc dữ liệu có thể được kết hợp (combine) với nhau không trong quá trình query folding.

| Privacy Level | Ý nghĩa | Dùng khi nào |
|---------------|---------|--------------|
| **None** | Không phân loại | Mặc định nội bộ, cẩn thận |
| **Public** | Dữ liệu công khai, ai cũng biết | Website công khai, dữ liệu mở |
| **Organizational** | Chỉ chia sẻ trong tổ chức | Dữ liệu nội bộ doanh nghiệp |
| **Private** | Không được kết hợp với nguồn khác | Dữ liệu nhạy cảm/bí mật |

> ⚠️ **Lỗi thường gặp**: Khi gặp lỗi `Formula.Firewall`, nguyên nhân là Privacy Levels ngăn hai nguồn dữ liệu khác nhau kết hợp với nhau. Giải pháp: Đặt Privacy Level phù hợp hoặc bật "Ignore Privacy Levels" (không khuyến nghị cho môi trường production).

### 💡 Ví dụ thực tế:
Database server của công ty migrate từ `SQL-OLD\PROD` sang `SQL-NEW\PROD`. Bạn cần vào **Data Source Settings** → chọn source cũ → **Change Source** → cập nhật server name mới.

---

## 1.3 DirectLake vs DirectQuery vs Import

### 🔑 Kiến thức cốt lõi — ĐÂY LÀ CHỦ ĐỀ CỰC KỲ QUAN TRỌNG TRONG THI!

### So sánh chi tiết 3 chế độ kết nối:

| Tiêu chí | Import | DirectQuery | DirectLake |
|----------|--------|-------------|------------|
| **Dữ liệu lưu ở đâu** | Trong .pbix / Power BI Service (VertiPaq) | Nguồn gốc (DB, DW) | OneLake (Fabric) |
| **Tốc độ query** | ⚡ Rất nhanh | 🐢 Phụ thuộc nguồn | ⚡ Rất nhanh |
| **Tính real-time** | ❌ Theo lịch refresh | ✅ Luôn mới nhất | ✅ Gần real-time |
| **Giới hạn dữ liệu** | Theo giới hạn **toàn semantic model/capacity**; mặc định 1 GB ở Pro/shared capacity | Không import toàn bộ data, nhưng có giới hạn query và phụ thuộc nguồn | Theo Fabric capacity và cấu hình model |
| **Hỗ trợ DAX đầy đủ** | ✅ Có | ⚠️ Một số hạn chế | ✅ Có |
| **Cần Gateway** | ✅ (on-prem) | ✅ (on-prem) | ❌ Không (cloud) |
| **Môi trường** | Power BI Desktop & Service | Power BI Desktop & Service | Microsoft Fabric only |
| **Row-level Security** | ✅ Có | ✅ Có | ✅ Có |
| **Xử lý complex DAX** | ✅ Hoàn toàn | ⚠️ Có thể chậm | ✅ Hoàn toàn |

### Khi nào dùng cái gì?

```
📦 IMPORT — Dùng khi:
  • Dữ liệu không cần real-time (refresh hàng ngày là đủ)
  • Semantic model vừa với giới hạn capacity (Pro/shared mặc định 1 GB cho toàn model)
  • Cần tốc độ query nhanh nhất
  • DAX phức tạp

🔗 DIRECTQUERY — Dùng khi:
  • Dữ liệu cần real-time / near-real-time
  • Dataset rất lớn, không thể import hết
  • Có chính sách bảo mật không cho export data
  • Nguồn: SQL Server, Azure SQL, Synapse...

⚡ DIRECTLAKE — Dùng khi:
  • Đang dùng Microsoft Fabric
  • Dữ liệu trong OneLake (Delta/Parquet format)
  • Cần hiệu năng của Import + tính real-time của DirectQuery
  • Đây là "best of both worlds" trong Fabric
```

### Composite Model:
Power BI cho phép kết hợp Import + DirectQuery trong cùng một model (Composite Model). Ví dụ:
- Dimension tables: Import (thay đổi ít, cần tốc độ)
- Fact tables lớn: DirectQuery (cần real-time, quá lớn để import)

### 💡 Ví dụ thực tế:
- **Import**: Báo cáo doanh thu tháng — data refresh mỗi đêm là đủ → Import
- **DirectQuery**: Dashboard theo dõi đơn hàng real-time — cần dữ liệu mới nhất mỗi phút → DirectQuery kết nối SQL Server
- **DirectLake**: Công ty dùng Fabric, dữ liệu trong OneLake, cần dashboard nhanh và luôn cập nhật → DirectLake

> **Hiệu chỉnh 2026 về giới hạn:** Không có quy tắc “1 GB cho mỗi table”. Ở Pro/shared capacity, giới hạn mặc định là 1 GB cho **toàn bộ semantic model**. Fabric/Premium có thể dùng Large semantic model storage format và giới hạn phụ thuộc SKU/capacity administrator. DirectQuery cũng không phải “không giới hạn” tuyệt đối: truy vấn chịu giới hạn về row, timeout, concurrency và hiệu năng nguồn.

---

## 1.4 Tạo và chỉnh sửa Parameters

### 🔑 Kiến thức cốt lõi

**Parameters** (tham số) trong Power Query cho phép bạn tạo các giá trị động, có thể thay đổi mà không cần chỉnh sửa từng step trong query.

### Các loại Parameter:

| Loại | Mô tả |
|------|-------|
| **Text** | Tên server, tên database, tên file |
| **Number** | Ngưỡng lọc, số lượng hàng |
| **Date/Time** | Ngày bắt đầu/kết thúc lọc dữ liệu |
| **Logical (True/False)** | Bật/tắt điều kiện |
| **List** | Danh sách giá trị cho phép (dropdown) |

### Cách tạo Parameter:

```
Power Query Editor → Home → Manage Parameters → New Parameter
```

Điền: Name, Type, Current Value. Ví dụ:
- Name: `ServerName`
- Type: `Text`
- Current Value: `sql-prod.company.com`

### Sử dụng Parameter trong Data Source:

```
Home → Data Source Settings → Change Source → 
Server = ServerName (parameter)
```

### 💡 Ví dụ thực tế:
Bạn có các môi trường: Dev, UAT, Production với server names khác nhau. Thay vì tạo 3 file .pbix, bạn dùng Parameter `ServerName`, và chỉ cần đổi giá trị parameter khi cần chuyển môi trường.

```m
// M code trong Power Query sử dụng parameter
let
    Source = Sql.Database(ServerName, DatabaseName)
in
    Source
```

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

# 4. CÂU HỎI THI MÔ PHỎNG

> Câu hỏi viết bằng tiếng Anh (sát format thi thật). Giải thích bằng tiếng Việt.

---

## 📘 DOMAIN 1: Get or Connect to Data

---

### Question 1

You are building a Power BI report for your organization. Several other reports already use a centrally managed dataset that contains all the business metrics. You need to ensure that your report uses the same metric definitions as other reports without duplicating data preparation work.

What should you do?

**A.** Import data from the same SQL Server database  
**B.** Connect to a shared semantic model (Power BI Dataset)  
**C.** Create a new dataflow and import it into your report  
**D.** Copy the Power Query steps from another report  

**✅ Correct Answer: B**

> **Giải thích**: Khi cần tái sử dụng dataset đã được tạo và publish bởi người khác (với metric definitions nhất quán), bạn nên kết nối đến **Shared Semantic Model** (tùy chọn "Power BI Datasets" trong Get Data). Điều này đảm bảo:
> - Cùng definition cho tất cả metrics
> - Không duplicate công việc transform
> - Khi model gốc thay đổi, report của bạn tự cập nhật
>
> A sai vì bạn sẽ phải rebuild lại tất cả metric definitions.  
> C sai vì Dataflow là để ETL, không phải để share metric definitions.  
> D sai vì copy steps thủ công tạo ra độc lập — nếu gốc thay đổi bạn phải cập nhật thủ công.

---

### Question 2

You are refreshing your Power BI report and encounter the following error:  
*"Formula.Firewall: Query 'SalesData' (step 'Merged Queries') references other queries or steps, so it may not directly access a data source."*

What is the most likely cause of this error?

**A.** The SQL Server credentials have expired  
**B.** The privacy levels of two data sources are incompatible  
**C.** The Power Query formula contains a syntax error  
**D.** The report has exceeded the data size limit  

**✅ Correct Answer: B**

> **Giải thích**: Lỗi `Formula.Firewall` xảy ra khi Power Query cố gắng kết hợp dữ liệu từ hai nguồn có **Privacy Levels không tương thích**. Ví dụ: Nguồn A là "Private" và Nguồn B là "Public" — Power Query ngăn việc gửi dữ liệu Private sang nguồn Public.
>
> **Giải pháp**: Vào **File → Options → Current File → Privacy → Set privacy levels** cho cả hai nguồn về mức phù hợp, hoặc đặt cả hai về "Organizational".

---

### Question 3

Your company has a very large sales database with over 500 million records that updates every minute. Business users need a dashboard that always shows the current data. The dashboard includes complex DAX calculations including time intelligence.

Which connection mode should you choose?

**A.** Import  
**B.** DirectQuery  
**C.** DirectLake  
**D.** Live Connection to Analysis Services  

**✅ Correct Answer: B**

> **Giải thích**:
> - **Import (A)** bị loại vì dataset quá lớn (500M rows) và cần real-time (mỗi phút).
> - **DirectQuery (B)** phù hợp vì: real-time data, large dataset, kết nối trực tiếp SQL Server.
> - **DirectLake (C)** không phù hợp vì DirectLake chỉ dành cho **Microsoft Fabric** với dữ liệu trong OneLake — không phải SQL Server thông thường.
> - **D** không phù hợp nếu không có Analysis Services model.

---

### Question 4

You are developing a Power BI report that connects to databases in Development, UAT, and Production environments. Each environment has a different server name. You need to switch between environments without modifying the Power Query steps.

What should you create?

**A.** Three separate .pbix files  
**B.** A Power Query parameter for the server name  
**C.** Three different data source connections  
**D.** A custom function in Power Query  

**✅ Correct Answer: B**

> **Giải thích**: **Power Query Parameters** là giải pháp lý tưởng. Bạn tạo parameter `ServerName` (kiểu Text), sau đó dùng nó trong cài đặt data source. Để chuyển môi trường, chỉ cần đổi giá trị parameter — không cần sửa query. Đây là best practice để quản lý nhiều môi trường trong Power BI.

---

## 📘 DOMAIN 2: Profile and Clean the Data

---

### Question 5

You open the Power Query Editor and want to understand the data quality of a 2 million row table. You enable Column Quality view and notice that the "Revenue" column shows: Valid: 85%, Errors: 5%, Empty: 10%.

Which action should you take FIRST before deciding how to handle the issues?

**A.** Remove all rows with errors and empty values  
**B.** Replace all errors with 0  
**C.** Change the Column Profiling option to "based on entire dataset" to get accurate statistics  
**D.** Delete the Revenue column  

**✅ Correct Answer: C**

> **Giải thích**: Mặc định, Power Query chỉ profile **1,000 hàng đầu** — với dataset 2 triệu hàng, số liệu 85%/5%/10% chưa chắc chính xác.
>
> **Bước đầu tiên** phải là: Nhấn vào dòng chữ **"Column profiling based on top 1000 rows"** ở góc dưới của Power Query Editor → chuyển sang **"Column profiling based on entire dataset"** để có số liệu chính xác. Sau đó mới quyết định xử lý lỗi.

---

### Question 6

You have a dataset with a "Country" column containing values: "usa", "USA", "United States", "U.S.A", and "US" — all referring to the same country.

What is the MOST appropriate action in Power Query?

**A.** Use Replace Values for each variant  
**B.** Use a Conditional Column to standardize values  
**C.** Use Replace Values to map all variants to a standard value  
**D.** Delete the Country column  

**✅ Correct Answer: C**

> **Giải thích**: Vì có nhiều biến thể khác nhau của cùng một country ("usa", "USA", "United States", "U.S.A", "US"), cách tốt nhất là dùng **Replace Values** để map từng biến thể về một giá trị chuẩn (VD: tất cả → "United States"). Có thể kết hợp với **Trim** để loại bỏ khoảng trắng và **Capitalize Each Word** để nhất quán về cách viết hoa.

---

### Question 7

When loading data from a CSV file, some rows in the "UnitPrice" column show an error because the values are formatted as "1.500,00" (European number format where comma is the decimal separator).

What should you do?

**A.** Remove rows with errors  
**B.** Replace errors with 0  
**C.** Change the data type using locale (German or European locale)  
**D.** Split the column by comma delimiter  

**✅ Correct Answer: C**

> **Giải thích**: "1.500,00" là định dạng số kiểu Châu Âu (dấu chấm = phân cách nghìn, dấu phẩy = phân cách thập phân). Power BI mặc định đọc theo locale Anh/Mỹ nên bị lỗi.
>
> **Giải pháp**: Right-click cột → **Change Type → Using Locale** → Chọn **Decimal Number** + **German (Germany)** hoặc locale phù hợp. Power BI sẽ parse đúng format.
>
> A và B làm mất dữ liệu quý giá. D sẽ tạo ra kết quả sai.

---

## 📘 DOMAIN 3: Transform and Load the Data

---

### Question 8

You have a table with columns: Product, Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec (each month column contains revenue figures).

You need to transform this data so that it can be properly analyzed with time intelligence in Power BI.

What should you do?

**A.** Pivot the month columns  
**B.** Unpivot the month columns  
**C.** Transpose the table  
**D.** Group by Product  

**✅ Correct Answer: B**

> **Giải thích**: Dữ liệu hiện tại là dạng **wide/matrix format** (mỗi tháng là một cột riêng). Power BI và Time Intelligence cần dữ liệu ở dạng **long/list format** với một cột Date và một cột Value.
>
> **Unpivot** chuyển các cột Jan, Feb, ..., Dec thành 2 cột: "Month" và "Revenue" — đây là format chuẩn để kết nối với Date dimension và dùng Time Intelligence.
>
> Chọn tất cả cột tháng → **Transform → Unpivot Columns**.

---

### Question 9

You have a base query called "RawSalesData" that performs extensive data cleaning (30+ transformation steps). You need to create two separate tables: "FactDomesticSales" and "FactInternationalSales" by filtering on the "Region" column.

What should you do to ensure the best performance?

**A.** Duplicate "RawSalesData" twice and apply filters  
**B.** Create two Reference queries from "RawSalesData" and apply filters  
**C.** Copy and paste the entire query twice with different filters  
**D.** Merge "RawSalesData" with itself  

**✅ Correct Answer: B**

> **Giải thích**: **Reference queries** là lựa chọn tốt nhất vì:
> - Chỉ thực thi 30+ cleaning steps **MỘT LẦN** (trong RawSalesData)
> - Hai reference queries bắt đầu từ kết quả đã clean của RawSalesData và chỉ thêm filter
> - Nếu dùng **Duplicate (A)**: 30+ steps sẽ chạy lại hoàn toàn cho mỗi query → tốn tài nguyên gấp 3 lần
> - RawSalesData nên tắt "Enable load" vì không cần load trực tiếp vào model

---

### Question 10

You need to combine data from two tables:
- **Table A**: Contains all orders from Q1 2024 (same columns as Table B)
- **Table B**: Contains all orders from Q2 2024 (same columns as Table A)

Which Power Query operation should you use?

**A.** Merge Queries (Left Outer Join)  
**B.** Append Queries  
**C.** Group By  
**D.** Pivot  

**✅ Correct Answer: B**

> **Giải thích**: **Append Queries** được dùng khi bạn muốn **nối dọc** (UNION) hai tables có cùng cấu trúc cột. Kết quả là một table chứa tất cả hàng từ cả hai tables.
>
> **Merge Queries (A)** được dùng khi muốn nối ngang (JOIN) theo key column — không phù hợp ở đây.
>
> Analogy SQL: `Append = UNION ALL` | `Merge = JOIN`

---

### Question 11

You have a "Sales" fact table with a "ProductID" column and a "Products" dimension table with a "ProductID" column. When you try to create a relationship, Power BI shows a warning about many-to-many relationship.

What should you check FIRST?

**A.** Ensure the ProductID in the Products table is unique (no duplicates)  
**B.** Ensure the ProductID in the Sales table is unique  
**C.** Change the relationship to many-to-many  
**D.** Delete duplicate products  

**✅ Correct Answer: A**

> **Giải thích**: Trong mô hình Star Schema, **Dimension table (Products) phải có ProductID là unique** (không duplicate) để tạo quan hệ 1-many với Fact table. Nếu Products.ProductID có duplicates → Power BI không thể tạo quan hệ 1-to-many → warning many-to-many.
>
> Fact table (Sales.ProductID) được phép có duplicate vì một product có thể bán nhiều lần.
>
> **Kiểm tra**: Dùng Column Distribution trong Power Query để xem Distinct vs Unique counts của cột ProductID trong bảng Products.

---

### Question 12

You have 50 CSV files in a folder, each representing one day of sales data. All files have identical column structure. You need to combine them into a single table in Power BI.

What is the BEST approach?

**A.** Import each file individually and use Append Queries 50 times  
**B.** Use the Folder connector and Combine Files  
**C.** Write a custom M function to loop through files  
**D.** Manually copy all data into one Excel file  

**✅ Correct Answer: B**

> **Giải thích**: **Folder connector + Combine Files** là cách tối ưu nhất:
> - `Get Data → Folder → Chọn folder → Combine & Transform Data`
> - Power BI tự động lấy file đầu tiên làm sample để xác định schema
> - Tự động combine tất cả 50 files thành một table
> - Khi có file mới được thêm vào folder, refresh sẽ tự động include file đó (scalable!)
>
> A (50 lần import riêng) cực kỳ tốn công và không scalable.

---

### Question 13

A query named "CustomerData" has 20 transformation steps. You create another query named "PremiumCustomers" by referencing "CustomerData" and filtering for customers with Revenue > 100,000.

You set "Enable load" to FALSE for "CustomerData". What happens?

**A.** "PremiumCustomers" will also stop working  
**B.** "CustomerData" will not be loaded to the model, but "PremiumCustomers" will still work correctly  
**C.** Both queries will be removed from Power Query  
**D.** The 20 steps in "CustomerData" will not execute  

**✅ Correct Answer: B**

> **Giải thích**: Khi tắt **Enable Load** cho "CustomerData":
> - "CustomerData" **không được load** vào data model (không xuất hiện trong Report view)
> - **Nhưng** 20 transformation steps vẫn được **thực thi** vì "PremiumCustomers" reference đến nó
> - "PremiumCustomers" vẫn **load bình thường** vào model
>
> Đây là pattern chuẩn: Tắt Enable Load cho các staging/intermediate queries để giữ model sạch, chỉ expose final tables.

---

### Question 14

You need to create a relationship between the "Sales" fact table and the "Date" dimension table. The Sales table has an "OrderDateTime" column (Date/Time type) and the Date table has a "DateKey" column (Date type).

What should you do FIRST?

**A.** Create a relationship directly between OrderDateTime and DateKey  
**B.** Add a column in Power Query to extract only the date portion from OrderDateTime  
**C.** Change the DateKey column to Date/Time type  
**D.** Use a measure to relate the two tables  

**✅ Correct Answer: B**

> **Giải thích**: Để tạo relationship hoạt động đúng với Date table, cần cùng data type và cùng granularity.
>
> - `OrderDateTime` là Date/Time (bao gồm cả giờ, phút, giây)
> - `DateKey` là Date (chỉ ngày)
>
> Bạn cần tạo cột mới trong Power Query từ `OrderDateTime` chỉ lấy phần ngày:
>
> **M Code**: `= Date.From([OrderDateTime])`
>
> Sau đó tạo relationship giữa cột Date mới này và DateKey.

---

### Question 15

Your Power BI report uses DirectQuery mode connected to a SQL Server database. Users complain that report visuals load very slowly.

Which action will MOST likely improve performance?

**A.** Switch all tables to Import mode  
**B.** Add more columns to the report visuals  
**C.** Ensure query folding is supported for all transformation steps  
**D.** Increase the number of visuals per page  

**✅ Correct Answer: C**

> **Giải thích**: **Query Folding** là quá trình Power Query dịch các transformation steps thành native SQL query và gửi về server thực thi — thay vì tải data về rồi xử lý phía client.
>
> Khi Query Folding hoạt động tốt với DirectQuery:
> - Chỉ data cần thiết được truyền về
> - Database xử lý tại server (với indexes, etc.)
> - Visuals load nhanh hơn nhiều
>
> Nếu một bước trong Power Query không fold được (VD: custom M functions không tương thích), toàn bộ query sau bước đó cũng không fold được → performance tệ.

---

### Question 16

You have a JSON file with a nested structure containing orders and order items. After connecting to this JSON in Power Query, what steps are needed to get a flat table with columns: OrderID, SKU, Quantity?

**A.** Import directly — JSON is automatically flattened  
**B.** Expand the "orders" list, then expand the "items" list within each order  
**C.** Use Unpivot on the nested columns  
**D.** Use Transpose to flatten the structure  

**✅ Correct Answer: B**

> **Giải thích**: Với JSON lồng nhau (nested JSON), Power Query sẽ hiển thị:
> 1. Ban đầu: Một cột "orders" kiểu List
> 2. **Expand "orders"**: Tạo các hàng Order, mỗi hàng có cột "id" và "items" (vẫn là List)
> 3. **Expand "items"**: Mỗi hàng order được nhân lên theo số items, tạo cột "sku" và "qty"
> 4. Kết quả: Flat table với OrderID, SKU, Quantity
>
> Đây là quy trình chuẩn khi làm việc với JSON lồng nhau trong Power Query.

---

### Question 17

You are creating a data model in Power BI. You have a Product table, a Category table (referenced by Product), and a Subcategory table (referenced by Category). This creates a snowflake schema.

For best Power BI performance, what should you do?

**A.** Keep the snowflake schema as is  
**B.** Create a bridge table between Product and Category  
**C.** Flatten Product, Category, and Subcategory into a single "DimProduct" table in Power Query  
**D.** Use bidirectional relationships between all tables  

**✅ Correct Answer: C**

> **Giải thích**: Power BI hoạt động tốt nhất với **Star Schema**, không phải Snowflake Schema. Khi có Product → Category → Subcategory, bạn nên flatten trong Power Query:
>
> - Merge Product + Category (Left Outer Join on CategoryID)
> - Merge kết quả + Subcategory (Left Outer Join on SubcategoryID)
> - Kết quả: Một bảng `DimProduct` phẳng với tất cả attributes
>
> **Lợi ích**: Ít relationships hơn, query đơn giản hơn, performance tốt hơn, DAX dễ viết hơn.

---

### Question 18

You need to add a column to your "Sales" query that categorizes each sale:
- "High" if Revenue > 10,000
- "Medium" if Revenue is between 5,000 and 10,000
- "Low" if Revenue < 5,000

What is the EASIEST way to do this in Power Query without writing M code?

**A.** Add a Custom Column with M code  
**B.** Add a Conditional Column using the UI  
**C.** Create a calculated column in DAX  
**D.** Use Replace Values multiple times  

**✅ Correct Answer: B**

> **Giải thích**: **Conditional Column** trong Power Query có giao diện UI (không cần code) cho phép định nghĩa các điều kiện if/else/else if:
>
> ```
> Add Column → Conditional Column →
> If [Revenue] > 10000 then "High"
> Else If [Revenue] >= 5000 then "Medium"
> Else "Low"
> ```
>
> Power Query tự tạo M code phía sau. Đây là cách **dễ nhất** và không cần biết M syntax.
>
> A cũng đúng nhưng cần viết M code thủ công.  
> C (DAX Calculated Column) là valid nhưng làm ở layer sau — Power Query tốt hơn vì tận dụng được Query Folding.

---

# 5. CHEAT SHEET TỔNG HỢP NHANH

## 🔵 Kết nối dữ liệu

| Cần gì | Dùng gì |
|--------|---------|
| Tái sử dụng dataset của người khác | Shared Semantic Model |
| Thay server/file path | Data Source Settings → Change Source |
| Data real-time, dataset lớn | DirectQuery |
| Tốc độ tương tác cao, model vừa với capacity | Import |
| Fabric + OneLake, nhanh + real-time | DirectLake |
| Linh hoạt đổi môi trường | Parameters |
| Kết hợp Import + DirectQuery | Composite Model |

## 🔵 Data Profiling

| Tool | Thấy gì |
|------|---------|
| Column Quality | % Valid / Error / Empty (per column) |
| Column Distribution | Distinct vs Unique, histogram |
| Column Profile | Min, Max, Avg, StdDev, Count (1 cột chọn) |

> ⚠️ Nhớ: Chuyển sang **"based on entire dataset"** cho kết quả chính xác với dataset lớn!

## 🔵 Transform Quick Reference

| Cần gì | Dùng gì |
|--------|---------|
| Hàng → Cột | **Pivot** |
| Cột → Hàng (Excel-style data) | **Unpivot** |
| Hoán vị hàng và cột | **Transpose** |
| Nối dọc (cùng cấu trúc) | **Append** (= UNION ALL) |
| Nối ngang (theo key) | **Merge** (= JOIN) |
| Nhiều query từ một base, hiệu quả | **Reference** |
| Bản sao độc lập | **Duplicate** |
| Staging query, không load vào model | Enable Load = **OFF** |
| Combine nhiều file cùng format | **Folder Connector** |

## 🔵 Data Types — Nhớ ngay

| Trường hợp | Data Type |
|-----------|-----------|
| Surrogate key chỉ gồm số nguyên | **Whole Number** |
| Mã có chữ, ký tự hoặc cần giữ số 0 đầu | **Text** |
| Số điện thoại, mã bưu chính | **Text** |
| Ngày không có giờ | **Date** |
| Ngày có giờ | **Date/Time** |
| Tiền tệ | **Fixed Decimal Number** |
| Tỷ lệ, số thực | **Decimal Number** |
| True/False | **True/False (Logical)** |

## 🔵 Fact vs Dimension

| | Fact Table | Dimension Table |
|-|-----------|----------------|
| Chứa | Transactions + Measures | Attributes/Descriptors |
| Kích thước | Lớn | Nhỏ hơn |
| Key requirement | FK — duplicate OK | PK — **MUST be UNIQUE** |
| Ví dụ | FactSales, FactOrders | DimProduct, DimDate |

## 🔵 Reference vs Duplicate

| | Reference | Duplicate |
|-|-----------|-----------|
| Bắt đầu từ | Kết quả query gốc | Lại từ đầu (source) |
| Phụ thuộc query gốc | ✅ Có | ❌ Không |
| Performance | ✅ Tốt hơn | ❌ Tốn tài nguyên hơn |
| Use case | Nhiều tables từ 1 base | Thử nghiệm độc lập |

## 🔵 Lỗi thường gặp & Giải pháp

| Lỗi | Nguyên nhân | Giải pháp |
|-----|-------------|-----------|
| Formula.Firewall | Privacy Level conflict | Đặt Privacy Level phù hợp |
| DataFormat.Error | Sai data type / locale | Change Type, dùng Locale |
| Many-to-many warning | PK không unique trong Dimension | Kiểm tra, xóa duplicates |
| Slow DirectQuery visuals | Query Folding không hoạt động | Xem lại các steps, tránh M functions không fold được |
| File Not Found | File đã di chuyển | Cập nhật path / dùng Parameter |

## 🔵 Privacy Levels

| Level | Chia sẻ với ai | Khi nào dùng |
|-------|---------------|--------------|
| None | Chưa phân loại | Không khuyến nghị |
| Public | Tất cả mọi người | Website công khai |
| Organizational | Trong tổ chức | Dữ liệu nội bộ |
| Private | Không ai | Dữ liệu tối mật |

## 🔵 Dataflows — ETL trên Cloud

| Khái niệm | Mô tả |
|---------|-------|
| **Dataflow là gì** | Power Query chạy trên cloud để chuẩn hóa và tái sử dụng logic ETL |
| **Dùng khi nào** | Chia sẻ logic chuẩn bị dữ liệu giữa nhiều semantic models hoặc workload |
| **Tạo ở đâu** | Power BI/Fabric workspace → New item → Dataflow; tên và UI phụ thuộc Gen1/Gen2 |
| **Kết nối từ Desktop** | Get Data → Power Platform/Fabric → Dataflows |
| **Lưu trữ** | Đích lưu trữ phụ thuộc generation và cấu hình; không mặc định mọi dataflow đều ghi vào cùng một Azure Data Lake của người dùng |

## 🔵 View Native Query — Kiểm tra Query Folding

| Cách kiểm tra | Thao tác |
|-------------|---------|
| **Xem Native Query** | Power Query → Right-click step → **View Native Query** |
| **Nếu có kết quả** | Step đã fold thành SQL → ✅ Tốt |
| **Nếu greyed out** | Không xem được native query tại step đó; có thể connector không hỗ trợ hoặc folding đã dừng — cần kiểm tra thêm |
| **Steps thường fold được** | Filter rows, Remove columns, Rename, Change Type, Group By |
| **Steps thường KHÔNG fold** | Add Custom Column (M function), Merge với file local, Pivot/Unpivot phức tạp |

> ⚠️ **Best Practice**: Lọc row và loại column sớm, duy trì folding càng lâu càng tốt, đặc biệt với DirectQuery và Incremental Refresh. `View Native Query` là một tín hiệu hữu ích nhưng không phải phép kiểm tra tuyệt đối cho mọi connector.

---

*📌 Tài liệu được tổng hợp cho kỳ thi PL-300 — Microsoft Power BI Data Analyst Associate*  
*📌 Hiệu chỉnh theo PL-300 skills measured 20/04/2026 và Microsoft Learn đến 03/08/2026*  
*📌 Tạo bởi Antigravity AI Study Guide System*
