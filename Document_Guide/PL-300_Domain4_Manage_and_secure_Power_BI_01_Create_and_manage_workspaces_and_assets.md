# PL-300 Domain 4 - Manage and secure Power BI - 01 - Create and manage workspaces and assets

> **Domain:** Manage and secure Power BI (15-20%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.

> [!IMPORTANT]
> **Skill trọng tâm để luyện:** Vì domain này có nhiều decision rules dễ nhầm, cần chốt chắc các câu phân quyền, phân phối, gateway và refresh.

## Objective chính thức được bao phủ

- Tạo/configure workspace; configure/update app.
- Publish, import hoặc update items; tạo dashboards.
- Chọn distribution method; subscriptions và data alerts.
- Promote/certify content; nhận diện khi cần gateway.
- Cấu hình scheduled refresh cho semantic model.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Collaborate and share overview](https://learn.microsoft.com/en-us/power-bi/collaborate-share/collaborate-share-overview)
- [Create and publish apps](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-create-distribute-apps)
- [On-premises data gateway](https://learn.microsoft.com/en-us/data-integration/gateway/service-gateway-onprem)
- [Data refresh in Power BI](https://learn.microsoft.com/en-us/power-bi/connect-data/refresh-data)
- [Subscriptions](https://learn.microsoft.com/en-us/power-bi/collaborate-share/end-user-subscribe)
- [Data alerts](https://learn.microsoft.com/en-us/power-bi/create-reports/service-set-data-alerts)
- [Promote and certify content](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-endorsement-overview)
- [Semantic model discoverability](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-discovery)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

---

# 1. CREATE AND MANAGE WORKSPACES AND ASSETS

## 1.1 Tạo và Cấu hình Workspace

### 🔑 Kiến thức cốt lõi

**Workspace** trong Power BI Service là không gian cộng tác nơi team có thể cùng nhau tạo, chỉnh sửa và quản lý Power BI content (reports, dashboards, semantic models, dataflows).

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
    Semantic model permissions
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
- Nếu chưa có: Tạo mới semantic model + report trong workspace
- Nếu đã có item cùng tên: yêu cầu xác nhận để **replace** semantic model/report tương ứng; cần kiểm tra downstream dependencies trước khi ghi đè

### Import Items:

```
Power BI Service → Workspace → + New →
  Upload a file → Chọn .pbix, .xlsx, .csv
```

| File type | Kết quả khi import |
|-----------|-------------------|
| **.pbix** | Tạo report + semantic model |
| **.xlsx** | Tạo semantic model (từ Power Query / Table) |
| **.csv** | Tạo semantic model |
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

**Dashboard** trong Power BI Service là tập hợp **tiles** (ô nhỏ) được pin từ report visuals/report pages, Excel, Q&A hoặc được tạo thủ công. Dashboard là một trang duy nhất (single canvas).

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
| **RLS** | Do semantic model bên dưới thực thi | Do semantic model bên dưới thực thi |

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
| **Custom Streaming Data** | Real-time streaming semantic model/streaming source |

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
Semantic model/Report/App/Dataflow → Settings hoặc menu Endorsement →
  Promoted → Apply
```

### Cách Certify:

```
Semantic model/Report/App/Dataflow → Settings hoặc menu Endorsement →
  Certified → Apply
```

> ⚠️ **Certified yêu cầu**: Tenant admin phải enable certification và chỉ định ai có quyền certify (thường là dedicated data governance team).

### Tại sao quan trọng?

Trong Power BI Service, endorsement giúp semantic model/report/app/dataflow được gắn badge, được ưu tiên trong tìm kiếm và có thể lọc/sắp xếp dễ hơn. **Certified** thể hiện content đạt tiêu chuẩn chất lượng của tổ chức; **Promoted** là khuyến nghị của content owner/người có write permission. Không học một thứ tự tuyệt đối cho mọi màn hình tìm kiếm.

→ Giúp governance: Users được khuyến khích dùng certified data sources thay vì tự tạo.

### Hub và Data Discovery:

```
Power BI Service → OneLake catalog →
  Xem các semantic models mà bạn có quyền truy cập
  Tìm/filter endorsed content
  Xem lineage, refreshes, endorsement status
```

Muốn người **chưa có quyền truy cập** vẫn tìm thấy semantic model để request access, model phải là Promoted/Certified, được Admin/Member đánh dấu **discoverable**, và tenant phải bật discovery settings.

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
| Power BI semantic model đã host trong Service | ❌ Không cần gateway riêng cho live connection đó |
| Azure Analysis Services | ❌ Không cần (có thể cần nếu on-prem AS) |

### Quy tắc đơn giản để nhớ:

> **Cloud → cloud public endpoint**: Thường không cần on-premises gateway  
> **Cloud → on-premises/private network**: Cần on-premises hoặc VNet data gateway phù hợp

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

**Scheduled refresh** tự động nạp dữ liệu source vào phần Import của Power BI semantic model theo lịch.

### Cài đặt Scheduled Refresh:

```
Power BI Service → Workspace → Semantic model → 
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
| **Premium/Fabric capacity** | 48 lần/ngày qua scheduled refresh UI |

### Điều kiện để Scheduled Refresh hoạt động:

1. ✅ Semantic model có **Import tables/partitions** cần được nạp lại; pure DirectQuery truy vấn source khi visual chạy và không cần lịch nạp data kiểu Import
2. ✅ **Credentials** đã được cài đặt trong semantic model settings
3. ✅ Nếu nguồn là on-premises: **Gateway** phải online
4. ✅ Semantic model owner phải có quyền truy cập data source

### Refresh Failure Notifications:

```
Settings → Scheduled refresh →
  Send refresh failure notifications:
    Semantic model owner (default)
    These contacts: [Email list]
```

### Incremental Refresh (Pro, PPU, Premium và Embedded):

Thay vì refresh toàn bộ semantic model → chỉ refresh các partition mới/gần đây:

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
