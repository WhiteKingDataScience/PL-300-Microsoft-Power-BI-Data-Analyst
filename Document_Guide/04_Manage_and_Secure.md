# 📊 PL-300 STUDY GUIDE — Phần 4: Manage and Secure Power BI (15–20%)

> **Bản hiệu chỉnh:** 03/08/2026  
> **Căn cứ:** Microsoft Learn — PL-300 skills measured có hiệu lực từ 20/04/2026  
> **Nguyên tắc cập nhật:** Giữ nguyên cấu trúc và phong cách tài liệu gốc; sửa nội dung lỗi thời, hiệu chỉnh câu hỏi sai và bổ sung ghi chú thi cần thiết.

> **Mục tiêu**: Nắm chắc kiến thức về quản lý workspaces, phân phối nội dung, bảo mật dữ liệu (RLS), sensitivity labels, và governance trong Power BI.

---

# MỤC LỤC

1. [Create and Manage Workspaces and Assets](#1-create-and-manage-workspaces-and-assets)
   - 1.1 Tạo và Cấu hình Workspace
   - 1.2 Configure và Update App
   - 1.3 Publish, Import, Update Items
   - 1.4 Tạo Dashboards
   - 1.5 Chọn Distribution Method
   - 1.6 Subscriptions và Data Alerts
   - 1.7 Promote hoặc Certify Content
   - 1.8 Khi nào cần Gateway
   - 1.8A Lineage View
   - 1.8B Power BI Embedded — phân biệt hai scenario
   - 1.9 Scheduled Refresh
2. [Secure and Govern Power BI Items](#2-secure-and-govern-power-bi-items)
   - 2.1 Workspace Roles
   - 2.2 Item-level Access
   - 2.3 Access to Semantic Models
   - 2.4 Row-Level Security (RLS) Roles
   - 2.5 RLS Group Membership
   - 2.6 Sensitivity Labels
3. [Câu hỏi thi mô phỏng (20 câu)](#3-câu-hỏi-thi-mô-phỏng)
4. [Cheat Sheet Tổng hợp Nhanh](#4-cheat-sheet-tổng-hợp-nhanh)

---

# 1. CREATE AND MANAGE WORKSPACES AND ASSETS

## 1.1 Tạo và Cấu hình Workspace

### 🔑 Kiến thức cốt lõi

**Workspace** trong Power BI Service là không gian cộng tác nơi team có thể cùng nhau tạo, chỉnh sửa, và quản lý Power BI content (reports, dashboards, datasets, dataflows).

### Hai loại Workspace:

| Loại | Mô tả |
|------|-------|
| **My Workspace** | Workspace cá nhân. Có thể chia sẻ item khi license/quyền cho phép, nhưng không phù hợp cho cộng tác và production governance. |
| **Workspaces (Team Workspace)** | Workspace tập thể, có thể thêm members với các roles khác nhau. |

> ⚠️ **Lưu ý**: My Workspace phù hợp cho thử nghiệm cá nhân. Với phát triển nhóm, ownership bền vững, app, deployment và production governance, dùng **team workspace**.

### Cách tạo Workspace:

```
Power BI Service → Workspaces (left nav) →
+ New workspace →
  Name: [Tên workspace]
  Description: [Mô tả]
  Advanced settings:
    License mode: Pro / Premium per user / Premium per capacity / Fabric
    Contact list: [Người liên hệ]
    Default data lake (Fabric)
```

### Workspace License Modes:

| Mode | Yêu cầu | Tính năng |
|------|---------|-----------|
| **Pro / shared** | Authors và consumers thường cần Pro | Standard collaboration; semantic model mặc định tối đa 1 GB |
| **Premium per user (PPU)** | Mỗi người dùng nội dung trong PPU workspace cần PPU | Premium features theo user; không phải organizational capacity cho Copilot |
| **Power BI Premium P capacity** | Capacity + license author phù hợp | Free viewers có thể consume content theo điều kiện capacity/permission |
| **Fabric F capacity** | F SKU + license author phù hợp | Full Fabric; chỉ **F64+** cho phép free viewers consume Power BI apps/shared content trong user-owns-data scenarios |

### Workspace Settings quan trọng:

```
Workspace → Settings (gear icon) →
  General: Tên, mô tả
  License info: Loại license
  Advanced: OneDrive, Azure Data Lake Storage gen2
  Premium: Dedicated capacity assignment
```

### OneDrive Integration:

Có thể link workspace với một **Microsoft 365 Group** để dùng SharePoint/OneDrive storage:
```
Workspace Settings → OneDrive → Set OneDrive folder
```

---

## 1.2 Configure và Update App

### 🔑 Kiến thức cốt lõi

**Power BI App** là cách đóng gói và phân phối một tập hợp reports/dashboards đến người dùng cuối (consumers) một cách có kiểm soát.

### App vs Workspace:

| | Workspace | App |
|-|-----------|-----|
| **Mục đích** | Môi trường cộng tác (cho content creators) | Phân phối đến end-users (consumers) |
| **Quyền truy cập** | Members có thể edit | Users chỉ xem (không edit) |
| **Publish** | Nội dung ngay lập tức | Phải publish/update App riêng biệt |
| **Navigation** | Tab-based | Có thể tùy chỉnh navigation menu |
| **Audience** | Team nội bộ | Toàn tổ chức hoặc nhóm cụ thể |

### Cách tạo/publish App:

```
Workspace → Publish app (hoặc Update app) →
  Setup tab:
    App name, description, logo
    Theme color
  Navigation tab:
    Thêm reports, dashboards, links vào navigation
    Sắp xếp thứ tự
    Tạo sections (nhóm)
  Permissions tab:
    Chọn ai có thể truy cập app:
      Entire organization
      Specific individuals or groups
      Members of this workspace (tự động)
  Advanced tab:
    App contact, support URL
    Dataset permissions
→ Publish app
```

### App Navigation Customization:

```
Navigation tab →
  Thêm content: Report, Dashboard, External link, Blank section
  Rename items trong navigation
  Sắp xếp thứ tự kéo thả
  Set Landing page (trang mặc định khi mở app)
  Show/Hide items
```

### Update App:

Khi cập nhật report trong workspace → App **KHÔNG** tự động cập nhật. Phải:
```
Workspace → Update app → Publish
```

> ⚠️ **Quan trọng**: Workspace members với role Admin/Member/Contributor có thể chỉnh sửa content trong workspace. Nhưng để nội dung được **phân phối** đến App users, phải **Update app** sau mỗi lần thay đổi.

### Audience Groups:

Có thể tạo nhiều **Audience Groups** trong một App, mỗi group nhận content khác nhau:

```
Permissions tab → Add audience →
  Audience 1: "Sales Team" → Thấy Sales reports
  Audience 2: "Finance Team" → Thấy Finance reports
  Audience 3: "All Staff" → Chỉ thấy Overview dashboard
```

---

## 1.3 Publish, Import, hoặc Update Items trong Workspace

### 🔑 Kiến thức cốt lõi

### Publish từ Power BI Desktop:

```
Power BI Desktop → Home → Publish →
  Chọn workspace đích → Publish
```

Mỗi lần publish:
- Nếu chưa có: Tạo mới dataset + report trong workspace
- Nếu đã có: **Replace** dataset và report (hỏi confirm)

### Import Items:

```
Power BI Service → Workspace → + New →
  Upload a file → Chọn .pbix, .xlsx, .csv
```

| File type | Kết quả khi import |
|-----------|-------------------|
| **.pbix** | Tạo Report + Dataset |
| **.xlsx** | Tạo Dataset (từ Power Query / Table) |
| **.csv** | Tạo Dataset |
| **.rdl** | Tạo Paginated Report |

### PBIX vs PBIT (Template):

| | .pbix | .pbit |
|-|-------|-------|
| **Chứa data** | ✅ Có (nếu Import mode) | ❌ Không (chỉ schema) |
| **Kích thước** | Lớn hơn | Nhỏ hơn |
| **Dùng để** | Publish bình thường | Chia sẻ template cho người khác dùng |

### Deployment Pipelines (Premium/PPU):

Tự động deploy content qua các environments:
```
Development → Test → Production
```

```
Power BI Service → Deployment pipelines →
  Create pipeline → Assign workspaces →
  Deploy: Kéo content từ Dev sang Test → Test sang Prod
```

---

## 1.4 Tạo Dashboards

### 🔑 Kiến thức cốt lõi

**Dashboard** trong Power BI Service là tập hợp **tiles** (ô nhỏ) được pin từ các reports, datasets, Excel, hoặc tạo thủ công. Dashboard là một trang duy nhất (single canvas).

### Dashboard vs Report:

| | Dashboard | Report |
|-|-----------|--------|
| **Số trang** | 1 trang | Nhiều pages |
| **Tạo ở đâu** | Power BI Service (chỉ) | Power BI Desktop + Service |
| **Interaction** | Hạn chế (mostly read-only) | Rich interactions, cross-filter |
| **Mobile** | Tự optimize | Cần cấu hình Mobile layout |
| **Pin từ** | Reports, Excel, Q&A | N/A |
| **Alerts** | ✅ Data Alerts | ❌ Không |
| **Subscriptions** | ✅ Có | ✅ Có |
| **RLS** | Kế thừa từ dataset | Kế thừa từ dataset |

### Cách tạo Dashboard:

**Cách 1: Pin từ Report**
```
Report visual → Pin visual (pushpin icon) →
  Chọn New dashboard (tạo mới) hoặc Existing dashboard
```

**Cách 2: Pin toàn bộ Report Page**
```
Report page → ... → Pin to dashboard →
  Chọn dashboard
```

**Cách 3: Pin từ Q&A**
```
Dashboard → Ask a question (Q&A) →
  Nhập câu hỏi → Visual xuất hiện →
  Pin visual to dashboard
```

### Dashboard Tiles:

| Loại Tile | Nguồn |
|---------|-------|
| **Visual tile** | Pinned từ report |
| **Image tile** | Hình ảnh (URL) |
| **Text box tile** | Text/HTML |
| **Web content tile** | iFrame từ website |
| **Video tile** | YouTube, Vimeo |
| **Custom Streaming Data** | Real-time streaming dataset |

### Dashboard Features:

- **Featured dashboard**: Dashboard mặc định khi mở Power BI Service
- **Dashboard theme**: Áp dụng màu nền
- **Mobile view**: Tự động responsive (không cần cấu hình riêng như Report)
- **Full screen mode**: Chế độ kiosk cho TV/display

---

## 1.5 Chọn Distribution Method

### 🔑 Kiến thức cốt lõi — QUAN TRỌNG TRONG THI!

Đây là chủ đề Power BI hay hỏi về cách phân phối content phù hợp với từng tình huống.

### Các phương pháp phân phối:

| Phương pháp | Mô tả | Phù hợp khi |
|-------------|-------|------------|
| **Workspace sharing** | Chia sẻ trực tiếp workspace | Team nội bộ cần cộng tác và edit |
| **App** | Publish App từ workspace | Phân phối đến nhiều users chỉ xem, không cần edit |
| **Share report/dashboard** | Chia sẻ link trực tiếp | Chia sẻ nhanh với một số người |
| **Embed in SharePoint/Teams** | Nhúng vào SharePoint page hoặc Teams tab | Người dùng không muốn rời khỏi SharePoint/Teams |
| **Publish to web** | Public URL không cần đăng nhập | Public content (không bảo mật!) |
| **Export** | PDF, PowerPoint, Excel | Báo cáo tĩnh, gửi email |
| **Email Subscription** | Tự động gửi snapshot qua email | Reports định kỳ qua email |
| **Paginated Report** | Pixel-perfect document | Print/export chính xác |

### So sánh chi tiết các phương pháp phổ biến:

#### App (Recommended cho Enterprise):
- ✅ Quản lý tập trung, có navigation menu
- ✅ Cập nhật content không ảnh hưởng đến user access
- ✅ Có thể chia sẻ với toàn tổ chức
- ✅ Audience groups (nhiều nhóm, mỗi nhóm xem content khác nhau)
- ❌ Phải publish/update App sau mỗi thay đổi

#### Direct Share:
- ✅ Nhanh, đơn giản
- ✅ Có thể share với external users (Guest)
- ❌ Khó quản lý khi nhiều người
- ❌ User được share có thể re-share (trừ khi tắt)

#### Embed in SharePoint Online:
- ✅ Tích hợp trải nghiệm vào portal
- ✅ Người dùng dùng SharePoint không cần mở Power BI riêng
- ❌ Cần Power BI Pro hoặc Premium

#### Publish to Web:
- ✅ Không cần đăng nhập
- ❌ **KHÔNG AN TOÀN** — ai có link đều xem được
- ❌ Không có RLS, không có filter control
- ❌ Chỉ dùng cho public data

### 💡 Decision Framework:

```
Cần phân phối đến ai?
├── Team nội bộ cần edit? → Workspace (với role phù hợp)
├── End users chỉ xem (nhiều người)? → App
├── Một vài người cụ thể? → Direct Share
├── Public (không cần đăng nhập)? → Publish to Web (cẩn thận!)
├── Nhúng vào portal/Teams? → Embed
└── In/xuất tài liệu? → Export hoặc Paginated Report
```

---

## 1.6 Subscriptions và Data Alerts

### 🔑 Kiến thức cốt lõi

### Email Subscriptions:

**Subscriptions** tự động gửi email snapshot của report/dashboard theo lịch.

```
Power BI Service → Report/Dashboard →
  Subscribe (top menu) →
  Thêm người nhận (email) →
  Cài đặt:
    Subject: Tiêu đề email
    Message: Nội dung thêm
    Frequency: Daily / Weekly / After data refresh
    Time: Giờ gửi
    Start/End date
    Include attachment (PDF cho reports)
→ Save
```

**Ai có thể subscribe?**
- Bản thân mình (tự subscribe)
- Người khác (nếu có quyền)

**Limitations:**
- Snapshot tĩnh — không phải live data
- Maximum 24 emails/ngày/subscription
- External users (guests) không thể nhận subscription

### Data Alerts (Cảnh báo dữ liệu):

**Data Alerts** được thiết lập trên **dashboard tiles** được pin từ report visual hoặc Q&A; chỉ hỗ trợ **gauge, KPI và card**, không đặt trực tiếp trên report page.

```
Dashboard → Card tile → "..." →
  Manage alerts →
  Set alert:
    Condition: Above / Below threshold
    Threshold: Giá trị ngưỡng (VD: Revenue > 1,000,000)
    Maximum notification frequency: Once per day / Once per hour
    Email notification: Bật/tắt
```

**Cách hoạt động:**
- Power BI kiểm tra threshold khi dữ liệu của tile được cập nhật
- Nếu điều kiện đúng → gửi email alert và notification

> ⚠️ **Lưu ý quan trọng:**
> - Alert chỉ có trên gauge/KPI/card dashboard tile
> - Visual từ streaming semantic model được pin từ report cũng có thể hỗ trợ alert
> - Mỗi người tự tạo và chỉ nhìn thấy alert của mình
> - Không dùng subscription khi yêu cầu là “chỉ thông báo khi vượt ngưỡng”; subscription chạy theo lịch

---

## 1.7 Promote hoặc Certify Power BI Content

### 🔑 Kiến thức cốt lõi

**Endorsement** là cơ chế giúp người dùng nhận biết nội dung đáng tin cậy.

### Hai cấp độ Endorsement:

| Cấp độ | Tên | Ai có thể đặt | Ý nghĩa |
|--------|-----|--------------|---------|
| Cấp 1 | **Promoted** 🌟 | Workspace Admin, Member, Contributor | "Tôi khuyến nghị content này" |
| Cấp 2 | **Certified** ✅ | Chỉ admin được authorize bởi Power BI Admin | "Content này đã được kiểm tra và phê duyệt chính thức" |

### Cách Promote:

```
Dataset/Report/Dashboard → Settings → Endorsement →
  Promoted → Apply
```

### Cách Certify:

```
Dataset/Report/Dashboard → Settings → Endorsement →
  Certified → Apply
```

> ⚠️ **Certified yêu cầu**: Tenant admin phải enable certification và chỉ định ai có quyền certify (thường là dedicated data governance team).

### Tại sao quan trọng?

Trong Power BI Service, khi user tìm kiếm datasets để kết nối:
- **Certified** ✅ xuất hiện đầu tiên trong kết quả tìm kiếm
- **Promoted** 🌟 xuất hiện tiếp theo
- **Regular** content xuất hiện cuối cùng

→ Giúp governance: Users được khuyến khích dùng certified data sources thay vì tự tạo.

### Hub và Data Discovery:

```
Power BI Service → Data hub →
  Xem tất cả datasets được share trong tổ chức
  Filter: Certified, Promoted, All
  Xem lineage, refreshes, endorsement status
```

---

## 1.8 Khi Nào Cần Gateway

### 🔑 Kiến thức cốt lõi — THƯỜNG XUẤT HIỆN TRONG ĐỀ THI!

**Gateway** là phần mềm cầu nối giữa Power BI Service (cloud) và các data sources **on-premises** hoặc trong network nội bộ.

### Khi nào CẦN Gateway:

| Tình huống | Cần Gateway? |
|-----------|-------------|
| SQL Server trên local server (on-premises) | ✅ Cần |
| File Excel/CSV trên local PC | ✅ Cần |
| Oracle Database trên on-premises server | ✅ Cần |
| SharePoint on-premises | ✅ Cần |
| Azure SQL Database (cloud) | ❌ Không cần |
| SharePoint Online (cloud) | ❌ Không cần |
| Salesforce (cloud) | ❌ Không cần |
| Power BI Service datasets | ❌ Không cần |
| Azure Analysis Services | ❌ Không cần (có thể cần nếu on-prem AS) |

### Quy tắc đơn giản để nhớ:

> **Cloud → Cloud**: Không cần Gateway  
> **Cloud → On-premises**: **Cần Gateway**

### Hai loại Gateway:

| | Standard (Enterprise) Gateway | Personal Gateway |
|-|------------------------------|-----------------|
| **Số người dùng** | Nhiều người dùng chung | Chỉ một người |
| **Cài trên** | Server (always-on) | PC cá nhân |
| **DirectQuery** | ✅ Hỗ trợ | ❌ Không hỗ trợ |
| **Scheduled Refresh** | ✅ Hỗ trợ | ✅ Hỗ trợ |
| **Managed by** | IT Admin | Người dùng cá nhân |
| **Phù hợp** | Doanh nghiệp, production | Test, cá nhân |

### Gateway Architecture:

```
Power BI Service (Cloud)
         ↕ (Encrypted, outbound connection from gateway)
[On-Premises Data Gateway]
         ↕
[On-Premises Data Source]
(SQL Server, Oracle, Files...)
```

> ✅ **Quan trọng**: Gateway **KHÔNG** mở inbound port. Gateway **tự kết nối ra** Power BI Service (outbound) → an toàn hơn cho firewall.

### Cài đặt và quản lý Gateway:

```
Power BI Service → Settings → Manage gateways →
  Xem gateways đã cài
  Add data sources
  Manage users (ai có thể dùng gateway này)
```

---

## 1.8A Lineage View — Đọc luồng phụ thuộc

**Lineage view** hiển thị quan hệ upstream/downstream giữa data source, dataflow, semantic model, report, dashboard và các dependency bên ngoài workspace.

### Dùng khi

- Đánh giá impact trước khi đổi hoặc xóa semantic model/dataflow
- Tìm nguồn gây report không cập nhật
- Xác định report nào dùng shared semantic model
- Theo dõi dependency qua workspace

```
Power BI/Fabric workspace → Lineage view
```

> Lineage view giúp phân tích dependency, nhưng không thay thế RLS, permissions hoặc sensitivity labels.

---

## 1.8B Power BI Embedded — Phân biệt scenario

| Scenario | Còn gọi là | Ai xác thực | License end user |
|---|---|---|---|
| **Embed for your organization** | User owns data | Người xem đăng nhập bằng Microsoft Entra ID | Cần Pro/PPU, trừ content trên P hoặc F64+ đáp ứng điều kiện free viewer |
| **Embed for your customers** | App owns data | Ứng dụng/service principal tạo embed token | End users không cần Power BI license; cần capacity phù hợp |

> **Bẫy thi:** Secure embed/SharePoint/Teams không biến report thành public và không bỏ yêu cầu Power BI permission. `Publish to web` là public và không được dùng cho dữ liệu nhạy cảm.

---

## 1.9 Scheduled Refresh cho Semantic Model

### 🔑 Kiến thức cốt lõi

**Scheduled Refresh** tự động cập nhật data trong Power BI dataset từ source theo lịch.

### Cài đặt Scheduled Refresh:

```
Power BI Service → Workspace → Dataset → 
  Settings (gear icon) → Scheduled refresh →
  Keep your data up to date: ON
  Refresh frequency: Daily / Weekly
  Time zone: Chọn timezone
  Times: Thêm thời gian refresh (VD: 6:00 AM, 12:00 PM, 6:00 PM)
  Send refresh failure notifications to: [Email]
→ Apply
```

### Giới hạn Refresh theo License:

| License | Số lần refresh tối đa/ngày |
|---------|--------------------------|
| **Shared (Pro)** | 8 lần/ngày |
| **Premium per user (PPU)** | 48 lần/ngày |
| **Premium per capacity** | 48 lần/ngày |

### Điều kiện để Scheduled Refresh hoạt động:

1. ✅ Dataset phải dùng **Import mode** (DirectQuery tự refresh)
2. ✅ **Credentials** đã được cài đặt trong dataset settings
3. ✅ Nếu nguồn là on-premises: **Gateway** phải online
4. ✅ Dataset owner phải có quyền truy cập data source

### Refresh Failure Notifications:

```
Settings → Scheduled refresh →
  Send refresh failure notifications:
    Dataset owner (default)
    These contacts: [Email list]
```

### Incremental Refresh (Pro, PPU, Premium và Embedded):

Thay vì refresh toàn bộ dataset → chỉ refresh data mới:

```
Power Query → Tạo parameters: RangeStart (Date/Time), RangeEnd (Date/Time) →
Dùng parameters để filter source data →
Model view → Table → Incremental refresh →
  Archive: N years (historical, không refresh)
  Refresh: N months (recent, refresh)
```

**Lợi ích:**
- Nhanh hơn vì chỉ xử lý partition cần thiết
- Ít tốn nguồn lực gateway và database
- Quản lý lịch sử lớn hiệu quả hơn

> **Điều kiện thi quan trọng:** `RangeStart` và `RangeEnd` phải là Date/Time; filter nên được query fold. Tùy chọn “Get the latest data in real time with DirectQuery” có yêu cầu capacity cao hơn và không được hỗ trợ cho Power BI Pro.

---

# 2. SECURE AND GOVERN POWER BI ITEMS

## 2.1 Workspace Roles

### 🔑 Kiến thức cốt lõi — CỰC KỲ QUAN TRỌNG TRONG THI!

Power BI có **4 workspace roles** với quyền hạn khác nhau.

### Bảng so sánh đầy đủ Workspace Roles:

| Quyền hạn | Admin | Member | Contributor | Viewer |
|---------|-------|--------|-------------|--------|
| **Xem content** | ✅ | ✅ | ✅ | ✅ |
| **Create/edit reports, datasets** | ✅ | ✅ | ✅ | ❌ |
| **Publish App** | ✅ | ✅ | ❌ | ❌ |
| **Update App** | ✅ | ✅ | ❌ | ❌ |
| **Share items** | ✅ | ✅ | ❌ | ❌ |
| **Add/remove Members** | ✅ | ✅ | ❌ | ❌ |
| **Add/remove Contributors** | ✅ | ✅ | ✅ | ❌ |
| **Add/remove Viewers** | ✅ | ✅ | ✅ | ❌ |
| **Add/remove Admins** | ✅ | ❌ | ❌ | ❌ |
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

#### Contributor:
- Tạo, chỉnh sửa, xóa content trong workspace
- **KHÔNG** publish/update App
- **KHÔNG** share items
- Có thể add/remove Viewers

#### Viewer:
- Chỉ xem content
- Không thể tạo hoặc chỉnh sửa bất cứ thứ gì
- **Có thể export data** nếu author cho phép

### Khi nào dùng role nào:

```
Ai cần quản lý workspace? → Admin
Ai là developer/lead analyst? → Member (nếu cần publish app) hoặc Contributor
Ai chỉ cần tạo reports/datasets? → Contributor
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

### Build Permission (Dataset):

**Build permission** cho phép user tạo report mới dựa trên dataset:

```
Dataset → Share → Build →
  Người được cấp Build permission có thể:
    ✅ Tạo report mới từ dataset này (trong Power BI Desktop)
    ✅ Export underlying data (nếu được phép)
    ✅ Connect to dataset via XMLA endpoint (Excel, third-party tools)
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

### Dataset Permission Levels:

| Permission | Cho phép làm gì |
|-----------|----------------|
| **Read** | Xem reports dựa trên dataset |
| **Build** | Tạo reports/dashboards mới từ dataset |
| **Reshare** | Share dataset với người khác |
| **Write** | Chỉnh sửa dataset settings |

### Cách cấp Dataset Permissions:

**Cách 1: Qua Dataset Settings**
```
Dataset → Settings → Permissions →
  Add user → Chọn permission levels
```

**Cách 2: Share Report → "Allow build"**
```
Share report → Allow recipients to build content with the data
```

**Cách 3: Workspace Role (tự động)**
- Admin/Member/Contributor: Tự động có Read + Build + Write trên dataset trong workspace

### XMLA Endpoint (Premium):

Cho phép tools bên thứ ba kết nối trực tiếp vào dataset:
```
Tools: DAX Studio, Tabular Editor, Excel, SSMS, Power BI Desktop
```

```
Dataset Settings → Advanced → XMLA Endpoint = Read Only / Read Write
```

Cần **Build permission** để kết nối qua XMLA.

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
Dataset → Security → Test as role [Role Name]
```

---

## 2.5 RLS Group Membership

### 🔑 Kiến thức cốt lõi

Sau khi tạo RLS roles trong Power BI Desktop và publish lên Service, cần **gán users hoặc groups vào roles**.

### Gán Members vào RLS Role:

```
Power BI Service → Workspace → Dataset → Security →
  Chọn Role →
  Add people or groups →
    Nhập email cá nhân hoặc tên Security Group (Azure AD)
  → Save
```

### Tại sao dùng Groups thay vì Individual Users:

| | Individual Users | Azure AD Security Groups |
|-|-----------------|--------------------------|
| **Bảo trì** | ❌ Phải add/remove từng người | ✅ Quản lý trong Azure AD |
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
Dataset/Report/Dashboard → "..." → Edit labels →
Chọn sensitivity label
```

### Inheritance (Kế thừa Label):

Sensitivity labels có thể kế thừa tự động:

| Nguồn | Kế thừa đến |
|-------|------------|
| Dataset | Reports built từ dataset (nếu label cao hơn) |
| .pbix file | Khi publish lên Service |
| Power BI Service | Khi export (PDF, Excel, etc.) |

**Inheritance Rule**: Label của content **không bao giờ được hạ thấp** tự động. Chỉ tăng lên.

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

- ✅ Microsoft 365 E3/E5 hoặc AIP (Azure Information Protection) license
- ✅ Power BI admin phải enable trong tenant settings
- ✅ Labels được tạo trong Microsoft Purview

### Mandatory Labeling:

Admin có thể bắt buộc users phải gán label khi publish/save:
```
Power BI Admin Portal → Tenant settings →
Information protection → Require content creators to apply sensitivity labels
```

---

# 3. CÂU HỎI THI MÔ PHỎNG

> Câu hỏi viết bằng tiếng Anh (sát format thi thật). Giải thích bằng tiếng Việt.

---

## 📘 DOMAIN 1: Create and Manage Workspaces and Assets

---

### Question 1

Your team of 10 analysts needs to collaborate on building Power BI reports. Five analysts should be able to create and edit reports and datasets. Three analysts should only be able to view the reports. Two analysts need to manage the workspace settings and add/remove members.

What is the correct role assignment?

**A.** All 10 analysts → Member role  
**B.** 2 managers → Admin; 5 creators → Contributor; 3 viewers → Viewer  
**C.** 2 managers → Admin; 5 creators → Member; 3 viewers → Viewer  
**D.** All 10 analysts → Contributor role  

**✅ Correct Answer: B**

> **Giải thích**:
> - **2 managers → Admin**: Cần quản lý workspace settings và add/remove members (tất cả roles)
> - **5 creators → Contributor**: Cần tạo/chỉnh sửa reports và datasets — Contributor là đủ vì không cần publish App hoặc share
> - **3 viewers → Viewer**: Chỉ xem, không tạo hoặc chỉnh sửa
>
> C sai vì **Member** cho phép publish/update App và share items — quyền cao hơn cần thiết cho 5 creators. Tránh cho quyền cao hơn cần thiết (Principle of Least Privilege).

---

### Question 2

You have published a Power BI App to 500 users in your organization. You update several reports in the workspace. Users tell you they still see the old version.

What should you do?

**A.** Re-publish the reports from Power BI Desktop  
**B.** Delete and recreate the App  
**C.** Update the App (Workspace → Update app → Publish)  
**D.** Ask users to clear their browser cache  

**✅ Correct Answer: C**

> **Giải thích**: Khi bạn cập nhật reports trong workspace, **App không tự động cập nhật**. Bạn phải **Update app** để publish phiên bản mới đến người dùng:
>
> ```
> Workspace → Update app → Review settings → Publish
> ```
>
> Đây là thiết kế có chủ ý — cho phép bạn chỉnh sửa trong workspace (staging) và chỉ release khi đã sẵn sàng.
>
> A chỉ cập nhật dataset và report trong workspace, không ảnh hưởng đến App.

---

### Question 3

You need to distribute a Power BI report to 2,000 employees across your organization. Most employees should only view the reports, not create or edit them. The IT team requires centralized access management.

Which distribution method is MOST appropriate?

**A.** Share the report directly with all 2,000 employees  
**B.** Give all 2,000 employees Viewer workspace access  
**C.** Publish a Power BI App and share with the organization  
**D.** Publish to Web  

**✅ Correct Answer: C**

> **Giải thích**: **Power BI App** là phương pháp phân phối tốt nhất cho tình huống này:
> - ✅ Phân phối đến toàn tổ chức với một thao tác
> - ✅ Users chỉ xem (consumer experience)
> - ✅ Có thể quản lý audience groups tập trung
> - ✅ Navigation menu tùy chỉnh
> - ✅ Cập nhật nội dung không ảnh hưởng đến URL của users
>
> A (Direct share): 2,000 shares riêng lẻ → rất khó quản lý.  
> B (Workspace Viewer): Users thấy workspace interface (technical) — không phù hợp cho non-technical users.  
> D (Publish to Web): Không an toàn — ai có link đều xem được, bao gồm cả người ngoài tổ chức.

---

### Question 4

You want to set up an automatic email alert to notify you when your company's monthly revenue falls below $1,000,000 (tracked in a KPI dashboard).

What should you configure?

**A.** Create an email subscription for the dashboard  
**B.** Configure a Data Alert on the revenue card tile in the dashboard  
**C.** Create a DAX measure with IF() and email notification  
**D.** Set up a Power Automate flow  

**✅ Correct Answer: B**

> **Giải thích**: **Data Alerts** trên Dashboard tiles là tính năng được thiết kế chính xác cho scenario này:
>
> ```
> Dashboard → Revenue Card tile → "..." → Manage alerts →
> Condition: Below → $1,000,000 → Save
> ```
>
> Power BI tự động kiểm tra sau mỗi data refresh và gửi email + notification khi điều kiện đúng.
>
> A (Subscription): Gửi snapshot theo lịch, không phải alert khi điều kiện xảy ra.  
> C và D: Phức tạp hơn không cần thiết khi Power BI có tính năng sẵn.
>
> **Lưu ý**: Data Alerts chỉ hoạt động với **Import mode** datasets và **Card tiles** trong Dashboard.

---

### Question 5

Your organization's data team has verified and approved a dataset as the official source of truth for sales data. You want to ensure this dataset appears prominently in search results when other teams look for datasets to use.

What should you do?

**A.** Add the dataset to a featured dashboard  
**B.** Certify the dataset  
**C.** Promote the dataset  
**D.** Share the dataset with all users  

**✅ Correct Answer: B**

> **Giải thích**:
> - **Certified (B)** là cấp endorsement cao nhất — yêu cầu được authorize bởi admin. Certified datasets xuất hiện **đầu tiên** trong search results và có badge ✅ xanh lá.
> - **Promoted (C)** cũng tốt nhưng chỉ là self-endorsement — không có xác nhận chính thức từ governance team.
>
> Vì scenario nói "data team has **verified and approved**" → đây là quy trình formal → dùng **Certify**.
>
> Certify yêu cầu: Power BI admin phải authorize người dùng hoặc group nào có thể certify content.

---

### Question 6

You have a Power BI report connected to an on-premises SQL Server database. After publishing to Power BI Service, the scheduled refresh fails.

What is the MOST likely cause?

**A.** The dataset has too many rows  
**B.** The Power BI Service cannot connect to the on-premises SQL Server without an on-premises data gateway  
**C.** The report was published from Power BI Desktop which is not supported  
**D.** Scheduled refresh is not available for SQL Server  

**✅ Correct Answer: B**

> **Giải thích**: Power BI Service (cloud) **không thể kết nối trực tiếp** đến SQL Server on-premises. Cần **On-premises Data Gateway** làm cầu nối:
>
> ```
> Power BI Service ←→ Gateway (cài trên server nội bộ) ←→ SQL Server (on-premises)
> ```
>
> Khi refresh fails với on-premises source → luôn kiểm tra Gateway trước:
> 1. Gateway có đang online không?
> 2. Credentials đã được cấu hình trong dataset settings chưa?
> 3. Gateway có thể kết nối đến SQL Server không?

---

### Question 7

Your organization uses Power BI Pro licenses. You need to configure automatic data refresh for a dataset. The data source is an Azure SQL Database that updates every hour. Business users need the data to be refreshed at least every 3 hours.

What configuration should you apply?

**A.** Set Scheduled refresh: 3 times per day (every 8 hours)  
**B.** Set Scheduled refresh: 3 times per day at appropriate times — this is within the 8 refreshes/day Pro limit  
**C.** Use DirectQuery mode — Pro supports unlimited refreshes  
**D.** Upgrade to Premium to get hourly refresh  

**✅ Correct Answer: B**

> **Giải thích**: Power BI Pro cho phép **tối đa 8 lần refresh/ngày**. Yêu cầu là mỗi 3 giờ = 8 lần/ngày:
>
> ```
> Scheduled refresh: 
>   12:00 AM, 3:00 AM, 6:00 AM, 9:00 AM, 12:00 PM, 3:00 PM, 6:00 PM, 9:00 PM
> ```
>
> Đây vừa đủ trong giới hạn Pro (8 lần/ngày).
>
> A sai: 3 lần/ngày = mỗi 8 giờ → không đáp ứng yêu cầu "every 3 hours".  
> C: DirectQuery không cần scheduled refresh vì nó query trực tiếp, nhưng không phải "refresh" theo nghĩa dataset.  
> D không cần thiết vì Pro đã đủ cho yêu cầu này.

---

## 📘 DOMAIN 2: Secure and Govern Power BI Items

---

### Question 8

You have a Power BI report with a dataset containing sales data for all regions. You need to ensure that regional managers can only see data for their own region. There are 20 regions and new regions are added quarterly.

Which RLS approach is MOST appropriate?

**A.** Create 20 separate static RLS roles (one per region) and add each manager to their region's role  
**B.** Create a single Dynamic RLS role using USERPRINCIPALNAME() that filters by the manager's email in a mapping table  
**C.** Create separate reports for each region  
**D.** Use workspace roles to restrict access per region  

**✅ Correct Answer: B**

> **Giải thích**: **Dynamic RLS** là giải pháp tốt nhất vì:
> - Chỉ cần **một role duy nhất** cho tất cả regions
> - Khi thêm region mới, chỉ cần thêm vào mapping table — không cần thêm role mới
> - Dùng `USERPRINCIPALNAME()` để tự động identify user đang đăng nhập
>
> ```dax
> // RLS filter trong bảng DimManager:
> [ManagerEmail] = USERPRINCIPALNAME()
> ```
>
> A (20 static roles): Mỗi lần thêm region phải thêm role mới → khó bảo trì, không scalable.  
> C: Tạo 20 reports riêng → maintenance nightmare.  
> D: Workspace roles không filter data — chỉ kiểm soát access đến workspace.

---

### Question 9

You have set up Row-Level Security (RLS) on a dataset. A workspace Administrator tests the report and sees all data, even data that should be filtered by RLS.

Why is this happening?

**A.** RLS is not configured correctly  
**B.** Workspace Admins, Members, and Contributors bypass RLS by default  
**C.** The Administrator's role was not added to the RLS role  
**D.** RLS only works with Premium licenses  

**✅ Correct Answer: B**

> **Giải thích**: **Workspace Admins, Members, và Contributors** có quyền **chỉnh sửa** dataset — do đó họ **bypass RLS** và thấy tất cả data.
>
> RLS chỉ áp dụng cho:
> - **Viewers** trong workspace
> - Người được share report/dashboard trực tiếp (không phải workspace members)
> - Người xem qua App
>
> **Để test RLS đúng cách**: Dùng tài khoản chỉ có Viewer role, hoặc dùng "View as role" feature trong Desktop/Service.

---

### Question 10

You need to implement row-level security so that each salesperson only sees their own customer data. The Sales table has a "SalesPersonEmail" column. There are currently 150 salespeople and the number changes monthly.

Which DAX filter expression is MOST appropriate for the RLS role?

**A.** `[SalesPersonEmail] = "john.doe@company.com"`  
**B.** `[SalesPersonEmail] = USERNAME()`  
**C.** `[SalesPersonEmail] = USERPRINCIPALNAME()`  
**D.** `[SalesPersonID] = 1001`  

**✅ Correct Answer: C**

> **Giải thích**: `USERPRINCIPALNAME()` là hàm DAX trả về **UPN (email)** của người dùng đang đăng nhập vào Power BI Service — đây là hàm chuẩn cho Dynamic RLS:
>
> ```dax
> // RLS filter trong FactSales (hoặc bảng mapping):
> [SalesPersonEmail] = USERPRINCIPALNAME()
> ```
>
> Với filter này:
> - John Doe (john.doe@company.com) → chỉ thấy rows của John Doe
> - Jane Smith (jane.smith@company.com) → chỉ thấy rows của Jane Smith
>
> A: Hardcode email → chỉ đúng cho 1 người, không scalable.  
> B: `USERNAME()` trả về domain\username format (Windows) — `USERPRINCIPALNAME()` dùng email format (UPN) — Power BI Service dùng UPN.  
> D: Hardcode ID → chỉ đúng cho 1 người.

---

### Question 11

You have created an RLS role named "RegionFilter" in Power BI Desktop with the DAX filter: `[Region] = "North"`. You publish the report to Power BI Service.

What additional step is REQUIRED for RLS to take effect for specific users?

**A.** Enable RLS in Power BI Service settings  
**B.** Assign users or security groups to the "RegionFilter" role in the dataset Security settings  
**C.** Publish a new version of the report  
**D.** Create a matching role in Azure Active Directory  

**✅ Correct Answer: B**

> **Giải thích**: Có hai bước để RLS hoạt động:
>
> **Bước 1** (trong Desktop): Tạo RLS roles và DAX filters → ✅ Đã làm
>
> **Bước 2** (trong Service): **Gán users/groups vào role**:
> ```
> Power BI Service → Dataset → Security →
> RegionFilter → Add people or groups → [Email/Group] → Save
> ```
>
> User chịu RLS nhưng không thuộc role nào thường thấy **no data/empty result**, không phải toàn bộ dữ liệu. Admin/Member/Contributor vẫn không bị RLS vì có edit permission.

---

### Question 12

A user has Viewer access to a workspace and is assigned to a dynamic RLS role. The user opens a report and sees **no data**, although they should see the North region.

What is the MOST likely cause?

**A.** Premium capacity disables RLS  
**B.** The user-mapping table doesn't contain the exact identifier returned by `USERPRINCIPALNAME()`  
**C.** Viewer role bypasses RLS  
**D.** RLS only works with Import mode  

**✅ Correct Answer: B**

> **Giải thích**: Dynamic RLS cần mapping table khớp với giá trị sign-in identifier mà Power BI trả về.
>
> Kiểm tra:
> - `USERPRINCIPALNAME()` trả về UPN, không nhất thiết là thuộc tính email alias
> - Guest B2B có thể trả về email-like identifier hoặc định dạng `#EXT#`
> - Mapping table, khoảng trắng/ký tự ẩn và relationships
>
> DAX string comparison mặc định **không phân biệt hoa/thường**, vì vậy khác biệt `john@company.com` và `john@COMPANY.COM` không nên là chẩn đoán đầu tiên. Với guest/external user, hãy kiểm tra bằng tài khoản thực tế vì Test as role không mô phỏng đầy đủ authentication context.

---

### Question 13

Your company has a dataset containing salary information. You need to ensure that when this dataset is exported to Excel or PDF, the exported file remains protected and cannot be shared freely outside the organization.

What should you configure?

**A.** Disable the export feature in Power BI Service  
**B.** Apply a Confidential sensitivity label to the dataset  
**C.** Set RLS to restrict all data export  
**D.** Use workspace Viewer role to prevent export  

**✅ Correct Answer: B**

> **Giải thích**: **Sensitivity Labels** từ Microsoft Purview Information Protection là giải pháp đúng:
>
> - Gán label **"Confidential"** (hoặc tùy theo tenant setup) vào dataset
> - Khi user export ra Excel/PDF: Label được **kế thừa** vào file export
> - File exported có encryption → chỉ authorized users (trong tổ chức) mới mở được
>
> Đây là bảo vệ **end-to-end**: Dữ liệu được bảo vệ ngay cả khi rời khỏi Power BI.
>
> A: Disable export hoàn toàn → quá restrictive, user mất đi tính năng hợp lệ.  
> C: RLS filter data, không bảo vệ file exported.  
> D: Viewer role không prevent export đúng cách.

---

### Question 14

A Power BI report contains highly sensitive financial data. After publishing the dataset to Power BI Service with a "Highly Confidential" sensitivity label, an analyst creates a new report from this dataset in Power BI Desktop.

What sensitivity label will the new report have by default?

**A.** No sensitivity label  
**B.** The same "Highly Confidential" label inherited from the dataset  
**C.** The lowest available sensitivity label  
**D.** The label must be manually applied to the new report  

**✅ Correct Answer: B**

> **Giải thích**: **Sensitivity Label Inheritance** hoạt động theo nguyên tắc: Label từ dataset **được kế thừa** lên các reports/dashboards tạo từ dataset đó.
>
> Nguyên tắc: Label **không bao giờ tự động bị hạ thấp** — chỉ tăng lên hoặc giữ nguyên.
>
> Nếu dataset có "Highly Confidential" → Report mới tạo từ dataset sẽ tự động được gán "Highly Confidential" label.
>
> Tuy nhiên, người dùng có thể thay đổi label (nếu được phép), nhưng không thể đặt label thấp hơn dataset.

---

### Question 15

You need to share a Power BI report with a partner company's analyst (external user). The report uses a dataset with Row-Level Security. The analyst should only see data relevant to their company.

Which steps are required? (Choose all that apply)

**A.** The analyst must have Power BI Pro license or access to Premium capacity  
**B.** Enable external user sharing in the Power BI tenant settings  
**C.** Create an RLS role that filters data by company  
**D.** Assign the external user's email to the appropriate RLS role  
**E.** Give the external user Admin workspace access  

**✅ Correct Answer: A, B, C, D**

> **Giải thích**:
>
> - **A**: External users cần Pro license hoặc content trong Premium capacity để xem reports
> - **B**: Tenant admin phải enable "Share content with external users" setting
> - **C**: Cần RLS role lọc theo company (VD: `[CompanyName] = LOOKUPVALUE(...)` hoặc mapping table với email)
> - **D**: Gán email của external user vào RLS role trong dataset Security settings
>
> **E sai**: External users không nên có Admin workspace access — họ chỉ cần xem report, không cần edit workspace. Admin access sẽ bypass RLS!

---

### Question 16

You want to allow a specific team of data analysts to connect to your published dataset from Power BI Desktop to create their own reports, without giving them access to the underlying workspace.

What permission should you grant?

**A.** Contributor workspace role  
**B.** Build permission on the dataset  
**C.** Read permission on the dataset  
**D.** Admin workspace role  

**✅ Correct Answer: B**

> **Giải thích**: **Build permission** cho phép users:
> - Kết nối đến dataset từ Power BI Desktop
> - Tạo reports mới từ dataset
> - Không cần truy cập vào workspace
>
> ```
> Dataset → Settings → Permissions → 
> Add users → Grant: Build
> ```
>
> **Read permission (C)**: Chỉ cho phép xem reports đã tạo từ dataset — không tạo được reports mới.  
> **Workspace roles (A, D)**: Cho phép truy cập toàn bộ workspace — quá nhiều quyền hơn cần thiết.

---

### Question 17

You are a workspace Contributor. You need to allow 50 business users to view the reports in the workspace. Which of the following is the MOST appropriate approach?

**A.** Give all 50 users Contributor role  
**B.** Give all 50 users Viewer workspace role  
**C.** Create a Power BI App and publish it to the 50 users  
**D.** Share individual reports with each of the 50 users  

**✅ Correct Answer: C**

> **Giải thích**: **Power BI App** là phương pháp tốt nhất để phân phối cho end-users:
>
> - ✅ 50 users chỉ xem reports (consumer experience)
> - ✅ Navigation menu tùy chỉnh
> - ✅ Workspace interface không bị lộ
> - ✅ Quản lý tập trung
>
> **Viewer workspace role (B)** cũng đúng về mặt kỹ thuật, nhưng users sẽ thấy workspace interface (technical), và mỗi khi workspace thay đổi, users có thể thấy nội dung chưa hoàn chỉnh.
>
> **Lưu ý**: Contributor **có thể** add Viewers (Contributor có quyền add/remove Viewers theo bảng roles).
>
> App là best practice cho end-user distribution.

---

### Question 18

Which of the following data source scenarios REQUIRES an on-premises data gateway for scheduled refresh in Power BI Service?

**A.** Azure SQL Database  
**B.** Salesforce  
**C.** SQL Server database on a company's internal server  
**D.** SharePoint Online  

**✅ Correct Answer: C**

> **Giải thích**: Quy tắc đơn giản:
>
> - **Cloud → Cloud** (Power BI Service → Azure SQL, Salesforce, SharePoint Online) = **KHÔNG cần Gateway**
> - **Cloud → On-premises** (Power BI Service → SQL Server nội bộ) = **CẦN Gateway**
>
> SQL Server trên internal company server là **on-premises** → Power BI Service không thể kết nối trực tiếp → **cần On-premises Data Gateway**.

---

### Question 19

You are configuring a Power BI workspace. The development team needs to deploy content through Dev → Test → Production environments. Changes in Development should NOT automatically appear in Production.

What Power BI feature should you use?

**A.** Three separate workspaces with manual copy/paste of .pbix files  
**B.** Deployment Pipelines (available in Premium/PPU)  
**C.** Three different Power BI Service tenants  
**D.** Git integration for version control  

**✅ Correct Answer: B**

> **Giải thích**: **Deployment Pipelines** là tính năng được thiết kế chính xác cho Dev → Test → Production deployment:
>
> ```
> Power BI Service → Deployment Pipelines →
> Stage 1: Development workspace
> Stage 2: Test workspace
> Stage 3: Production workspace
>
> Deploy button: Chuyển content từ Dev → Test (với comparison)
>               Chuyển content từ Test → Prod (sau khi kiểm tra)
> ```
>
> Tính năng có trong **Premium, PPU, và Fabric** license.
>
> A: Thủ công, dễ lỗi, không có version comparison.  
> C: Không thực tế.

---

### Question 20

You need to create an RLS setup where:
- Sales managers can see all data for their assigned region
- Regional directors can see ALL regions
- Regular salespeople can only see their own sales records

Which approach is BEST?

**A.** Create 3 static roles: one per group with hardcoded filters  
**B.** Create one dynamic role using USERPRINCIPALNAME() with a security mapping table containing user email, role_type (manager/director/salesperson), and region  
**C.** Create three separate datasets — one per user type  
**D.** Use workspace roles to control data access  

**✅ Correct Answer: B**

> **Giải thích**: Tình huống phức tạp này cần **một security mapping table** (bảng ánh xạ quyền hạn):
>
> **SecurityMapping table:**
> | Email | RoleType | Region |
> |-------|----------|--------|
> | director@co.com | Director | ALL |
> | manager.north@co.com | Manager | North |
> | sales1@co.com | Salesperson | North |
>
> **RLS DAX filter** (trong FactSales hoặc DimEmployee):
> ```dax
> [Email] = USERPRINCIPALNAME() ||
> CALCULATE(
>     COUNTROWS(FILTER(SecurityMapping,
>         SecurityMapping[Email] = USERPRINCIPALNAME() &&
>         SecurityMapping[RoleType] = "Director"
>     ))
> ) > 0
> ```
>
> Phương pháp này scalable: Thêm user mới → chỉ cần thêm vào mapping table.
>
> A: 3 static roles không xử lý được Director thấy tất cả regions.  
> C: 3 datasets riêng → maintenance nightmare.

---

# 4. CHEAT SHEET TỔNG HỢP NHANH

## 🔵 Workspace Roles — Bảng tóm tắt

| Quyền | Admin | Member | Contributor | Viewer |
|-------|-------|--------|-------------|--------|
| Xem content | ✅ | ✅ | ✅ | ✅ |
| Tạo/Edit content | ✅ | ✅ | ✅ | ❌ |
| Publish App | ✅ | ✅ | ❌ | ❌ |
| Share items | ✅ | ✅ | ❌ | ❌ |
| Add/Remove Members | ✅ | ✅ | ❌ | ❌ |
| Add/Remove Contributors | ✅ | ✅ | ✅ | ❌ |
| Add/Remove Admins | ✅ | ❌ | ❌ | ❌ |
| Delete workspace | ✅ | ❌ | ❌ | ❌ |
| Bypass RLS | ✅ | ✅ | ✅ | ❌ |

> ⚠️ **Admin/Member/Contributor bypass RLS** — chỉ **Viewer** mới bị RLS giới hạn!

## 🔵 Distribution Methods Decision Tree

```
Ai cần xem content?
├── Team nội bộ cần EDIT → Workspace (Admin/Member/Contributor)
├── Team nội bộ chỉ XEM → App hoặc Workspace (Viewer)
├── Toàn tổ chức → App (publish to org)
├── Một số người cụ thể → Direct Share
├── External users (guest) → Share + B2B Guest (Pro/Premium)
├── Nhúng vào SharePoint/Teams → Embed
└── Public (không login) → Publish to Web ⚠️ KHÔNG AN TOÀN
```

## 🔵 Gateway Requirements

| Source | Gateway Cần? |
|--------|-------------|
| On-premises SQL Server | ✅ Cần |
| On-premises files | ✅ Cần |
| Azure SQL Database | ❌ Không |
| Azure Synapse | ❌ Không |
| SharePoint Online | ❌ Không |
| Salesforce | ❌ Không |
| Power BI Datasets | ❌ Không |

**Quy tắc nhớ**: **Cloud → On-premises = CẦN Gateway**

## 🔵 Scheduled Refresh Limits

| License | Max refresh/ngày |
|---------|----------------|
| Pro | **8 lần** |
| Premium per user (PPU) | **48 lần** |
| Premium per capacity | **48 lần** |

## 🔵 RLS — Quick Reference

| Loại | Số roles | DAX filter | Bảo trì |
|------|----------|-----------|---------|
| **Static RLS** | Nhiều roles | Hardcode value: `[Region] = "North"` | Khó (thêm role khi thêm group) |
| **Dynamic RLS** | **1 role** | `[Email] = USERPRINCIPALNAME()` | Dễ (chỉ update mapping table) |

**Quy trình setup RLS:**
1. ✅ Tạo RLS roles + DAX filters trong **Power BI Desktop**
2. ✅ Publish lên Service
3. ✅ Gán users/groups vào roles trong **Dataset → Security**
4. ✅ Test bằng "View as role"

**RLS KHÔNG áp dụng cho:** Admin, Member, Contributor workspace roles

## 🔵 Endorsement Levels

| Level | Ai đặt | Badge | Search Priority |
|-------|--------|-------|----------------|
| **Certified** | Admin được authorize | ✅ Xanh lá | Cao nhất |
| **Promoted** | Workspace Admin/Member/Contributor | 🌟 | Cao |
| **None** | - | Không badge | Thấp |

## 🔵 Data Alerts vs Subscriptions

| | Data Alerts | Email Subscriptions |
|-|------------|---------------------|
| **Trigger** | Khi điều kiện đúng (threshold) | Theo lịch (daily/weekly) |
| **Áp dụng cho** | Dashboard Card tiles | Dashboard + Reports |
| **Cập nhật dữ liệu** | Khi dashboard tile được cập nhật; không học thuộc “Import only” | Theo lịch; áp dụng theo loại content và quyền |
| **Gửi** | Email + Notification | Email (snapshot) |

## 🔵 Sensitivity Labels

| Label Behavior | Mô tả |
|---------------|-------|
| Inheritance | Semantic model/report có thể truyền label xuống content downstream và file export được hỗ trợ |
| Direction | Downstream inheritance không tự thay label bằng label kém hạn chế hơn |
| Protection | Tùy label policy; Excel/PDF/PPTX được hỗ trợ, CSV không mang sensitivity label |
| Requires | Microsoft Purview Information Protection licensing và tenant settings phù hợp |

## 🔵 App vs Workspace

| | Workspace | App |
|-|-----------|-----|
| Đối tượng | Content creators (edit) | End-users (view only) |
| Update | Ngay lập tức | Phải **Update app** riêng |
| Navigation | Tab-based | Tùy chỉnh menu |
| Audience | Team nội bộ | Toàn tổ chức / Groups |

## 🔵 Permissions Hierarchy

```
Tenant Admin Settings (tất cả users trong org)
  ↓
Workspace Roles (Admin/Member/Contributor/Viewer)
  ↓
Item Permissions (Share/Build/Read)
  ↓
App Permissions (Audience Groups)
  ↓
Row-Level Security (filter dữ liệu trong dataset)
```

---

*📌 Tài liệu được tổng hợp cho kỳ thi PL-300 — Microsoft Power BI Data Analyst Associate*  
*📌 Phần 4: Manage and Secure Power BI (15–20%)*  
*📌 Hiệu chỉnh theo PL-300 skills measured 20/04/2026 và Microsoft Learn đến 03/08/2026*  
*📌 Tạo bởi Antigravity AI Study Guide System*
