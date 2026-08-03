# PL-300 Domain 1 - Prepare the data - 01 - Get or connect to data

> **Domain:** Prepare the data (25-30%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.


## Objective chính thức được bao phủ

- Xác định và kết nối data source hoặc shared semantic model.
- Thay đổi data source settings, bao gồm credentials và privacy levels.
- Chọn giữa Direct Lake, DirectQuery và Import.
- Tạo và chỉnh sửa parameters.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Semantic model modes](https://learn.microsoft.com/en-us/power-bi/connect-data/service-dataset-modes-understand)
- [Table storage modes, gồm Direct Lake](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-storage-mode)
- [Direct Lake overview](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview)
- [Parameters trong Power Query](https://learn.microsoft.com/en-us/power-query/power-query-query-parameters)
- [Privacy levels trong Power Query](https://learn.microsoft.com/en-us/power-query/privacy-levels)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

## Cập nhật 2026 cần ghi đè lên cách học cũ

- **Direct Lake on OneLake** đọc trực tiếp Delta tables trong OneLake và không dùng cơ chế fallback qua SQL analytics endpoint như biến thể cũ.
- **Direct Lake on SQL** dùng SQL analytics endpoint để discovery/permission; một số trường hợp như SQL view, SQL granular access hoặc guardrail có thể chuyển sang DirectQuery tùy `Direct Lake behavior`.
- Vì vậy, đáp án “Direct Lake luôn fallback sang DirectQuery” và “Direct Lake không bao giờ fallback” đều thiếu điều kiện. Phải đọc rõ loại Direct Lake trong scenario.
- Kết nối live tới shared semantic model không sửa model nguồn. Nếu chọn **Make changes to this model**, Power BI có thể tạo local/composite model dùng DirectQuery tới semantic model nguồn; quyền Build, tenant setting và các limitation vẫn áp dụng.

---

# 1. GET OR CONNECT TO DATA

## 1.1 Xác định và kết nối nguồn dữ liệu / Shared Semantic Model

### 🔑 Kiến thức cốt lõi

Power BI hỗ trợ nhiều connectors cho file, database, online service và Fabric. Việc chọn đúng connector và hiểu cách kết nối đến **shared semantic model** (tên cũ: shared dataset) là kỹ năng thiết yếu.

### Các loại nguồn dữ liệu chính:

| Loại | Ví dụ | Ghi chú |
|------|-------|---------|
| **Files** | Excel, CSV, XML, JSON, PDF | Phổ biến nhất trong doanh nghiệp nhỏ |
| **Databases** | SQL Server, Oracle, MySQL, PostgreSQL | Kết nối trực tiếp hoặc qua Gateway |
| **Online Services** | SharePoint, Dynamics 365, Salesforce, Google Analytics | Cần xác thực OAuth |
| **Azure** | Azure SQL, Synapse, Data Lake, Blob Storage | Tích hợp mạnh với Power BI |
| **Power Platform** | Dataverse, Power BI semantic models | Tái sử dụng model đã được publish |
| **Other** | Web, ODBC, OData, REST API | Linh hoạt, cần cấu hình thêm |

### Shared semantic model (tên cũ: shared dataset)

**Shared Semantic Model** là một semantic model đã được publish lên Power BI Service mà nhiều report khác nhau có thể kết nối và tái sử dụng.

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

> **Lưu ý quan trọng:** Kết nối live không cho phép sửa Power Query/model nguồn. Report vẫn có thể dùng các field/measure được cấp quyền. Nếu scenario cho phép **Make changes to this model**, local model/composite model có thể được tạo để thêm dữ liệu hoặc logic cục bộ mà không làm thay đổi semantic model nguồn.

### 💡 Ví dụ thực tế:
Công ty ABC có một semantic model `Sales_Semantic_Model` được team BI duy trì. Các bộ phận Marketing, Finance, Operations đều kết nối đến model này để tạo report riêng. Khi Sales Manager thay đổi định nghĩa `Net Revenue`, tất cả report dùng model đó phản ánh định nghĩa mới.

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

## 1.3 Direct Lake vs DirectQuery vs Import

### 🔑 Kiến thức cốt lõi — ĐÂY LÀ CHỦ ĐỀ CỰC KỲ QUAN TRỌNG TRONG THI!

### So sánh chi tiết 3 chế độ kết nối:

| Tiêu chí | Import | DirectQuery | Direct Lake |
|----------|--------|-------------|------------|
| **Dữ liệu lưu ở đâu** | Trong .pbix / Power BI Service (VertiPaq) | Nguồn gốc (DB, DW) | OneLake (Fabric) |
| **Tốc độ query** | ⚡ Rất nhanh | 🐢 Phụ thuộc nguồn | ⚡ Rất nhanh |
| **Độ mới dữ liệu** | Theo lần refresh gần nhất | Query source khi người dùng tương tác; vẫn chịu cache/source latency | Đọc Delta data hiện hành theo framing/automatic sync behavior |
| **Giới hạn dữ liệu** | Theo giới hạn **toàn semantic model/capacity**; mặc định 1 GB ở Pro/shared capacity | Không import toàn bộ data, nhưng có giới hạn query và phụ thuộc nguồn | Theo Fabric capacity và cấu hình model |
| **DAX/modeling** | Phạm vi hỗ trợ rộng nhất | Một số DAX/modeling limitations và phải dịch query về source | Phạm vi rộng nhưng vẫn có guardrails/limitations theo biến thể và model |
| **Cần Gateway** | ✅ (on-prem) | ✅ (on-prem) | ❌ Không (cloud) |
| **Môi trường** | Power BI Desktop & Service | Power BI Desktop & Service | Microsoft Fabric only |
| **Row-level Security** | ✅ Có | ✅ Có | ✅ Có |
| **Complex DAX** | Thường nhanh nhờ VertiPaq | Có thể chậm/phụ thuộc source | Thường nhanh; cần theo dõi guardrail và DirectQuery fallback của Direct Lake on SQL |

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
