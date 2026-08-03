# PL-300 Domain 4 - Manage and secure Power BI - 02 - Secure and govern Power BI items

> **Domain:** Manage and secure Power BI (15-20%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.


## Objective chính thức được bao phủ

- Gán workspace roles và item-level access.
- Cấu hình access tới semantic models.
- Triển khai RLS roles và group membership.
- Áp dụng sensitivity labels.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Workspace roles](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-roles-new-workspaces)
- [Semantic model permissions](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-permissions)
- [Build permission](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-build-permissions)
- [Row-level security](https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security)
- [Sensitivity labels in Power BI](https://learn.microsoft.com/en-us/fabric/enterprise/powerbi/service-security-sensitivity-label-overview)
- [Sensitivity label downstream inheritance](https://learn.microsoft.com/en-us/fabric/governance/service-security-sensitivity-label-downstream-inheritance)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

---

# 2. SECURE AND GOVERN POWER BI ITEMS

## 2.1 Workspace Roles

### 🔑 Kiến thức cốt lõi — CỰC KỲ QUAN TRỌNG TRONG THI!

Power BI có **4 workspace roles** với quyền hạn khác nhau.

### Bảng so sánh đầy đủ Workspace Roles:

| Quyền hạn | Admin | Member | Contributor | Viewer |
|---------|-------|--------|-------------|--------|
| **Xem content** | ✅ | ✅ | ✅ | ✅ |
| **Create/edit reports, semantic models** | ✅ | ✅ | ✅ | ❌ |
| **Publish/unpublish App, đổi app permissions** | ✅ | ✅ | ❌ | ❌ |
| **Update App** | ✅ | ✅ | ⚠️ Nếu Admin ủy quyền | ❌ |
| **Share items / allow reshare** | ✅ | ✅ | ❌ theo role mặc định | ❌ theo role mặc định |
| **Add/remove bất kỳ workspace role nào** | ✅ | ❌ | ❌ | ❌ |
| **Add user với role bằng hoặc thấp hơn** | ✅ | ✅ | ❌ | ❌ |
| **Delete workspace** | ✅ | ❌ | ❌ | ❌ |
| **Change workspace settings** | ✅ | ❌ | ❌ | ❌ |
| **Schedule refresh** | ✅ | ✅ | ✅ | ❌ |
| **Manage gateway connections** | ✅ | ✅ | ✅ | ❌ |
| **Export data** | ✅ | ✅ | ✅ | ✅ (nếu được phép) |

### Mô tả từng Role:

#### Admin:
- Quyền cao nhất
- Có thể làm mọi thứ, kể cả xóa workspace và quản lý tất cả roles
- **Nên có ít nhất 2 Admins** để tránh orphaned workspace

#### Member:
- Tương tự Admin nhưng **không thể**:
  - Thêm/bỏ Admin
  - Xóa workspace
  - Thay đổi workspace settings
- Có thể publish/update App
- Có thể share items
- Có thể **thêm** Member/Contributor/Viewer mới nhưng không remove user, đổi role hiện có hoặc quản lý Admin

#### Contributor:
- Tạo, chỉnh sửa, xóa content trong workspace
- **KHÔNG** publish App mới hoặc đổi app permissions; có thể **Update app** nếu Admin bật tùy chọn ủy quyền
- **KHÔNG** share items
- Không quản lý workspace membership

> Quyền share có ngoại lệ theo item/app settings. Ví dụ app creator có thể cho phép người dùng share semantic model trong app. Khi đề hỏi role mặc định, dùng bảng trên; khi scenario nói rõ một setting đã bật, ưu tiên điều kiện trong scenario.

#### Viewer:
- Chỉ xem content
- Không thể tạo hoặc chỉnh sửa bất cứ thứ gì
- **Có thể export data** nếu author cho phép

### Khi nào dùng role nào:

```
Ai cần quản lý workspace? → Admin
Ai là developer/lead analyst? → Member (nếu cần publish app) hoặc Contributor
Ai chỉ cần tạo reports/semantic models? → Contributor
Ai chỉ cần xem? → Viewer
```

---

## 2.2 Item-level Access

### 🔑 Kiến thức cốt lõi

Ngoài Workspace roles, bạn có thể kiểm soát quyền truy cập ở cấp độ từng item.

### Share Report/Dashboard trực tiếp:

```
Report/Dashboard → Share →
  Nhập email người nhận →
  Options:
    Allow recipients to share this content (bật/tắt re-sharing)
    Allow recipients to build content with the data associated with this report
    Send an email notification
→ Share
```

### Build permission trên semantic model

**Build permission** cho phép user tạo content mới dựa trên semantic model:

```
Semantic model → Share → Build →
  Người được cấp Build permission có thể:
    ✅ Tạo report mới từ semantic model này
    ✅ Export underlying data (nếu được phép)
    ✅ Analyze in Excel hoặc query qua XMLA/API khi capacity và tenant cho phép
```

### Chia sẻ với External Users (Guest):

```
Share → Nhập email bên ngoài tổ chức →
```

Yêu cầu:
- Tenant admin phải enable sharing with external users
- External user phải có Power BI Pro license (hoặc content trong Premium capacity)
- External users trở thành **Azure B2B Guest** trong tenant

---

## 2.3 Access to Semantic Models

### 🔑 Kiến thức cốt lõi

### Các mức semantic model permission

| Permission | Cho phép làm gì |
|-----------|----------------|
| **Read** | Truy cập/đọc semantic model qua report hoặc solution được cấp |
| **Build** | Tạo content mới, Analyze in Excel, query XMLA/API và thấy hidden fields |
| **Reshare** | Cấp lại quyền truy cập semantic model cho người khác |
| **Write** | Republish, refresh now và sửa model qua XMLA; một số settings vẫn chỉ owner cấu hình |

### Cách cấp semantic model permissions

**Cách 1: Qua semantic model settings**
```
Semantic model → Settings → Permissions →
  Add user → Chọn permission levels
```

**Cách 2: Share Report → "Allow build"**
```
Share report → Allow recipients to build content with the data
```

**Cách 3: Workspace Role (tự động)**
- Admin/Member/Contributor: tự động có Read + Build + Write trên semantic model trong workspace; Admin/Member còn có Reshare

### XMLA endpoint - kiến thức liên quan

XMLA cho phép tools bên thứ ba kết nối tới semantic model trong Premium/PPU/Fabric scenarios được hỗ trợ:
```
Tools: DAX Studio, Tabular Editor, Excel, SSMS, Power BI Desktop
```

Chế độ XMLA **Disabled / Read Only / Read Write** được capacity administrator cấu hình ở capacity/workload settings, không phải một toggle tùy ý trên từng semantic model. Người dùng cần **Build** để đọc/query; thao tác ghi còn cần Write và endpoint/capacity cho phép Read Write. Owner vẫn là người duy nhất cấu hình scheduled refresh, credentials và automatic aggregations.

---

## 2.4 Row-Level Security (RLS) Roles

### 🔑 Kiến thức cốt lõi — RLS LÀ CHỦ ĐỀ CỰC KỲ QUAN TRỌNG TRONG THI!

**Row-Level Security (RLS)** giới hạn dữ liệu mà một user có thể xem trong Power BI — cùng một report nhưng mỗi user chỉ thấy data phù hợp với họ.

### Thiết lập RLS trong Power BI Desktop:

```
Modeling → Manage roles →
  + Create →
    Role name: "SalesRegion_North"
    Table: DimEmployee
    DAX filter: [Region] = "North"
  → Save
```

### Cú pháp DAX Filter trong RLS:

```dax
// Filter theo giá trị cố định
[Region] = "North"

// Filter theo email của người đăng nhập
[EmployeeEmail] = USERPRINCIPALNAME()

// Filter theo giá trị trong bảng khác (dùng LOOKUPVALUE)
[ManagerEmail] = USERPRINCIPALNAME()

// Multiple conditions
[Region] = "North" || [Region] = "East"

// Dynamic RLS — phổ biến nhất!
[EmployeeEmail] = USERPRINCIPALNAME()
```

### Dynamic RLS — Quan trọng nhất!

Thay vì tạo một role cho mỗi region/user, **Dynamic RLS** dùng một role duy nhất với DAX filter động:

**Ví dụ setup:**

1. Tạo bảng `DimEmployee` với cột `Email` và `Region`
2. Tạo RLS Role "Employee" với DAX filter:
```dax
// Trong bảng DimEmployee
[Email] = USERPRINCIPALNAME()
```
3. RLS lan truyền qua relationships: FactSales → DimEmployee → chỉ thấy data của region/store của employee đó

**`USERPRINCIPALNAME()`**: Trả về email của người đang đăng nhập.

### Static RLS vs Dynamic RLS:

| | Static RLS | Dynamic RLS |
|-|------------|-------------|
| **Số roles cần tạo** | Một role per group/region | **Một role duy nhất** |
| **Bảo trì** | ❌ Phải update khi thêm region | ✅ Tự động khi thêm user vào bảng |
| **Cách filter** | Hardcode value trong DAX | Dùng USERPRINCIPALNAME() |
| **Use case** | Ít nhóm, ít thay đổi | Nhiều users, thay đổi thường xuyên |

### RLS và Relationships:

RLS áp dụng filter lên một bảng và filter lan truyền qua **active relationships** sang các bảng liên quan.

```
DimEmployee (filter by Email)
      ↓ (1 to many)
FactSales (tự động chỉ thấy sales của employee đó)
      ↓
DimProduct (không bị filter — không có path từ DimEmployee)
```

> ⚠️ **Lưu ý về Bidirectional filter và RLS**: Bidirectional relationships có thể gây RLS không hoạt động đúng — filter có thể không lan truyền như mong đợi. Kiểm tra kỹ khi dùng kết hợp.

### Test RLS trong Power BI Desktop:

```
Modeling → View as → Chọn role → Xem report dưới góc nhìn của role đó
```

### Test RLS trong Power BI Service:

```
Semantic model → Security → Test as role [Role Name]
```

---

## 2.5 RLS Group Membership

### 🔑 Kiến thức cốt lõi

Sau khi tạo RLS roles trong Power BI Desktop và publish lên Service, cần **gán users hoặc groups vào roles**.

### Gán Members vào RLS Role:

```
Power BI Service → Workspace → Semantic model → Security →
  Chọn Role →
  Add people or groups →
    Nhập email cá nhân hoặc tên Microsoft Entra security group
  → Save
```

### Tại sao dùng Groups thay vì Individual Users:

| | Individual users | Microsoft Entra security groups |
|-|-----------------|--------------------------|
| **Bảo trì** | ❌ Phải add/remove từng người | ✅ Quản lý trong Microsoft Entra ID |
| **Scalability** | ❌ Khó với nhiều users | ✅ Dễ scale |
| **Audit** | ❌ Khó trace | ✅ Group membership được audit |
| **Best Practice** | Chỉ dùng khi thực sự cần | ✅ Được khuyến nghị |

### Các đối tượng có thể gán vào RLS Role:

- ✅ Individual users
- ✅ Microsoft Entra security groups
- ✅ Distribution groups và mail-enabled groups
- ❌ Microsoft 365 groups không được hỗ trợ làm RLS role membership

### Workspace Admins và RLS:

> ⚠️ **Quan trọng**: Người dùng có **Workspace Admin, Member, hoặc Contributor** role **KHÔNG bị giới hạn bởi RLS** — họ thấy tất cả data. RLS chỉ áp dụng cho **Viewers** và những người xem qua App/Share.

Để test RLS đúng cách, cần test với account chỉ có **Viewer** role, không phải Admin/Member/Contributor.

### OLS — Object-Level Security (nâng cao):

Ngoài RLS, còn có **OLS (Object-Level Security)** để ẩn toàn bộ bảng hoặc cột:
- Cấu hình bằng công cụ/modeling interface nâng cao như Tabular Editor, XMLA/TMSL/TOM
- OLS ẩn table/column metadata; Hidden field trong report view **không phải security**

---

## 2.6 Sensitivity Labels

### 🔑 Kiến thức cốt lõi

**Sensitivity Labels** (nhãn nhạy cảm) từ **Microsoft Purview Information Protection** giúp phân loại và bảo vệ data trong Power BI.

### Sensitivity Label Hierarchy (thường dùng):

```
Public → Internal → Confidential → Highly Confidential
(Thấp nhất)                                    (Cao nhất)
```

Tổ chức tùy chỉnh labels theo nhu cầu — không có label cố định.

### Cách áp dụng Sensitivity Label:

**Trong Power BI Desktop:**
```
Home → Sensitivity label (dropdown) → Chọn label phù hợp
```

**Trong Power BI Service:**
```
Semantic model/Report/Dashboard → "..." → Edit labels →
Chọn sensitivity label
```

### Inheritance (Kế thừa Label):

Sensitivity labels có thể kế thừa tự động:

| Nguồn | Kế thừa đến |
|-------|------------|
| Semantic model | Report/semantic model/dashboard downstream, tùy loại inheritance và tenant setting |
| .pbix file | Khi publish lên Service |
| Power BI Service | Khi export (PDF, Excel, etc.) |

**Quy tắc cần nhớ:** Inheritance tự động không ghi đè label được gán thủ công và không thay một label hiện có bằng label ít hạn chế hơn. Report mới tạo từ semantic model đã gán label sẽ kế thừa label khi tạo. Việc đổi/hạ label thủ công còn phụ thuộc usage rights, label policy và yêu cầu justification của tổ chức; vì vậy không được suy diễn rằng người dùng hợp lệ “không bao giờ” có thể đổi label.

### Tác dụng của Sensitivity Labels:

| Tính năng | Mô tả |
|---------|-------|
| **Classification** | Phân loại data để audit/reporting |
| **Protection** | Mã hóa khi export (với Confidential label) |
| **Export restrictions** | Ngăn export khi label quá nhạy cảm |
| **Watermark** | Thêm watermark vào exported files |
| **Header/Footer** | Thêm header/footer vào exported PDF |
| **Audit logs** | Track ai xem/edit/export content được label |

### Điều kiện cần để dùng Sensitivity Labels:

- ✅ Đáp ứng licensing Microsoft Purview/Azure Information Protection của tổ chức
- ✅ Người gán label trong workspace thông thường có Power BI Pro hoặc PPU, có Edit permission và đã đăng nhập
- ✅ Power BI/Fabric admin bật sensitivity labels trong tenant settings
- ✅ Label được tạo/publish trong Microsoft Purview và người dùng thuộc phạm vi được phép áp dụng

### Mandatory Labeling:

Admin có thể bắt buộc users phải gán label khi publish/save:
```
Power BI Admin Portal → Tenant settings →
Information protection → Require content creators to apply sensitivity labels
```

---
