# PL-300 Domain 3 - Visualize and analyze the data - 02 - Enhance usability and storytelling

> **Domain:** Visualize and analyze the data (25-30%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.

> [!IMPORTANT]
> **Skill trọng tâm để luyện:** Cần thực hành theo chuỗi hành vi người dùng: mở trang, lọc, điều hướng, drillthrough, quay lại, dùng mobile/keyboard và xuất dữ liệu.

## Objective chính thức được bao phủ

- Bookmarks, custom tooltips, visual interactions, navigation và sorting.
- Sync slicers; group/layer bằng Selection pane.
- Drillthrough với pages, filters và buttons; export settings.
- Mobile layout, personalization và accessibility.
- Automatic page refresh.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Create report bookmarks](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-bookmarks)
- [Report page tooltips](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-tooltips)
- [Drillthrough guidance](https://learn.microsoft.com/en-us/power-bi/guidance/report-drillthrough)
- [Mobile report layout](https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-create-mobile-optimized-report-mobile-layout-view)
- [Accessibility](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-accessibility-creating-reports)
- [Automatic page refresh](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-automatic-page-refresh)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

---

# 2. ENHANCE REPORTS FOR USABILITY AND STORYTELLING

## 2.1 Bookmarks

### 🔑 Kiến thức cốt lõi

**Bookmarks** lưu lại **trạng thái hiện tại** của report page (filter state, visual state, selection, visibility).

### Cách tạo Bookmark:

```
View → Bookmarks → Add
hoặc: Bookmarks pane → Add bookmark
```

### Bookmark lưu gì:

- ✅ Current filter/slicer selections
- ✅ Visual visibility (ẩn/hiện)
- ✅ Cross-filter state (visual selection)
- ✅ Sort order
- ✅ Drill level
- ✅ Spotlight state

### Bookmark Types:

| Loại | Cài đặt | Dùng khi |
|------|---------|---------|
| **Personal Bookmark** | Người dùng tự lưu | Self-service BI |
| **Report Bookmark** | Author tạo | Navigation, storytelling |

### Các use case của Bookmarks:

#### 1. Navigation buttons:
```
Tạo Bookmark cho mỗi state → Gắn vào Button → 
User nhấn nút → chuyển đến state đó
```

#### 2. Toggle show/hide visual:
```
Bookmark A: Table visible = TRUE
Bookmark B: Table visible = FALSE
→ Nút "Show/Hide Table" toggle giữa 2 bookmarks
```

#### 3. Storytelling / Slide-show:
```
Tạo nhiều bookmarks → View → Bookmark navigator
→ User click Next/Previous để xem từng "slide"
```

### Bookmark Properties:

Khi update bookmark, chọn những gì muốn cập nhật:
- **Data**: Giá trị filters, slicers
- **Display**: Visibility của objects
- **Current page**: Trang đang xem

---

## 2.2 Custom Tooltips

### 🔑 Kiến thức cốt lõi

**Custom Tooltip** là một report page được thiết kế đặc biệt, hiển thị khi hover vào một visual.

### Tạo Custom Tooltip Page:

**Bước 1: Tạo Tooltip Page**
```
Thêm page mới → Format → Page Information →
Allow use as tooltip = ON
Page size = Tooltip (hoặc Custom size nhỏ hơn)
```

**Bước 2: Thiết kế nội dung**
- Thêm visuals, cards, charts vào page này
- Page nhỏ, thông tin súc tích

**Bước 3: Gắn vào visual**
```
Chọn visual cần tooltip → Format → General → Tooltips →
Type = Report page → Page = [tên tooltip page]
```

### Khi nào dùng Custom Tooltip:

- Khi muốn hiển thị thêm context khi hover (VD: hover vào bar → xem breakdown chi tiết)
- Khi tooltip mặc định không đủ thông tin
- Khi muốn hiển thị mini-chart trong tooltip

### 💡 Ví dụ:
Hover vào bar "Q1 Revenue" → tooltip hiển thị mini-line chart showing daily revenue trend trong Q1.

---

## 2.3 Interactions giữa Visuals

### 🔑 Kiến thức cốt lõi

Mặc định, khi click vào một visual, nó **cross-filter** (lọc) các visuals khác trên trang. Bạn có thể thay đổi hành vi này.

### Các loại Interaction:

| Loại | Icon | Ý nghĩa |
|------|------|---------|
| **Filter** | Phễu lọc đầy | Cross-filter các visuals khác |
| **Highlight** | Phễu lọc rỗng | Highlight (giữ tất cả data, dim phần không liên quan) |
| **None** | Vòng tròn gạch chéo | Không tác động |

### Cách cấu hình:

```
Format → Edit Interactions (hoặc View → Edit Interactions)
→ Chọn source visual → Click icon trên từng target visual
```

### Ví dụ thực tế:

Có 2 visuals:
- Bar Chart: Revenue by Category
- Donut Chart: Revenue by Region

Khi click "Electronics" trong Bar Chart:
- **Filter mode**: Donut chỉ hiện revenue của Electronics theo Region
- **Highlight mode**: Donut hiện tất cả Regions nhưng highlight phần Electronics
- **None**: Donut không thay đổi

### Sync Slicers — Liên quan đến interactions:

Slicers mặc định chỉ ảnh hưởng page hiện tại. Để sync qua pages:

```
View → Sync Slicers → 
Chọn pages mà slicer này sẽ sync
```

Tick **Visible**: Hiển thị slicer trên page đó  
Tick **Sync**: Giá trị sync (nhưng không hiển thị slicer trên page đó)

---

## 2.4 Navigation cho Report

### 🔑 Kiến thức cốt lõi

### Page Navigator:

```
Insert → Buttons → Navigator → Page Navigator
```
Tự động tạo buttons cho tất cả các pages (không hidden).

### Button Types:

| Button | Mô tả |
|--------|-------|
| **Blank** | Button trống, gắn action tùy chỉnh |
| **Back** | Quay lại trang trước |
| **Bookmark** | Chuyển đến một bookmark |
| **Page Navigation** | Chuyển đến một page cụ thể |
| **Q&A** | Mở Q&A feature |
| **Drillthrough** | Trigger drillthrough |

### Button Actions:

```
Format → Action →
Type: Bookmark / Page Navigation / Drillthrough / Web URL / Q&A
```

### Navigation Design Pattern:

Xây dựng navigation menu bên trái hoặc trên với buttons:
```
[🏠 Overview] [📊 Sales] [📦 Products] [👥 Customers]
```

Mỗi button dẫn đến page tương ứng, ẩn tab pages mặc định.

---

## 2.5 Sorting

### 🔑 Kiến thức cốt lõi

### Sort trong Visual:

```
Click "..." (More options) trên visual →
Sort axis → Chọn field để sort by
Sort ascending / Sort descending
```

### Sort by Multiple Fields:

Trong Table/Matrix:
```
Click header column → Shift + Click header khác → Multi-sort
```

### Sort Order cho Chart:

Mặc định Bar Chart sort theo value (doanh thu). Thay đổi để sort theo:
- **Category name**: Sort alphabetically
- **Value**: Sort cao → thấp hoặc ngược lại
- **Custom order**: Dùng Sort by Column trong model

---

## 2.6 Sync Slicers

### 🔑 Kiến thức cốt lõi

**Sync Slicers** cho phép một slicer ảnh hưởng đến nhiều pages, không chỉ page hiện tại.

### Cấu hình:

```
Chọn Slicer → View → Sync Slicers pane
```

Bảng Sync Slicers hiện tất cả pages:
| Page | Sync | Visible |
|------|------|---------|
| Overview | ✅ | ✅ |
| Sales Detail | ✅ | ❌ |
| Products | ❌ | ❌ |

- **Sync ✅, Visible ✅**: Slicer sync VÀ hiển thị trên page
- **Sync ✅, Visible ❌**: Slicer sync nhưng KHÔNG hiển thị trên page (filter ngầm)
- **Sync ❌, Visible ❌**: Slicer không ảnh hưởng page này

### Group Slicers:

Để sync nhiều slicer cùng loại qua pages, dùng tính năng **Group** (từ Sync Slicers pane).

---

## 2.7 Group và Layer Visuals — Selection Pane

### 🔑 Kiến thức cốt lõi

**Selection Pane** quản lý tất cả objects trên page:

```
View → Selection Pane
```

### Chức năng Selection Pane:

| Chức năng | Cách thực hiện |
|-----------|----------------|
| **Ẩn/Hiện object** | Click icon 👁️ bên cạnh tên object |
| **Đặt tên object** | Double-click tên → Đổi tên |
| **Thay đổi layer order** | Kéo object lên/xuống trong list |
| **Group objects** | Chọn nhiều objects → Group |
| **Tab order** | Thiết lập thứ tự Tab cho accessibility |

### Layer Order (Z-order):

Objects ở **trên cùng** của Selection Pane list = ở **lớp trước** (hiển thị phía trên).

Dùng:
- **Bring to front / Send to back**: Right-click → Format → Bring to front / Send to back
- Hoặc kéo trong Selection Pane

### Grouping Objects:

```
Chọn nhiều objects (Ctrl+Click) → 
Format → Group → Group
hoặc: Right-click → Group
```

Lợi ích: Di chuyển, resize, ẩn/hiện cả group cùng lúc.

---

## 2.8 Drillthrough Navigation

### 🔑 Kiến thức cốt lõi

**Drillthrough** cho phép user right-click vào một data point và "đào sâu" vào một page chi tiết, với context được truyền tự động.

### Thiết lập Drillthrough Page:

```
Tạo page mới → Kéo field vào "Add drill-through filters" 
(trong Visualizations pane)
```

Ví dụ: Drag `Product[ProductName]` vào Drillthrough field → Page sẽ nhận context ProductName khi user drillthrough.

### Cách người dùng dùng:

```
Right-click data point (VD: "Laptop" trong bar chart) →
Drillthrough → [Product Detail Page]
```

Power BI tự động filter Product Detail Page theo "Laptop".

### Back Button tự động:

Khi thiết lập drillthrough, Power BI tự tạo **Back button** để user quay lại. Bạn có thể customize vị trí và style của nút này.

### Drillthrough qua Report:

**Cross-report drillthrough**: Drillthrough từ report A sang report B:

```
Format → Cross-report drillthrough = ON
```

Người dùng có thể drillthrough đến page trong một report khác trong cùng workspace.

### Drillthrough với Filters:

Khi drillthrough, có thể kiểm soát filters nào được truyền:

```
Drillthrough page → Format → Keep all filters (ON/OFF)
```
- **ON**: Tất cả filters của source page được giữ lại khi drillthrough
- **OFF**: Chỉ drillthrough filter được truyền

---

## 2.9 Export Settings

### 🔑 Kiến thức cốt lõi

### Cấu hình Export trong Report:

```
File → Options → Report settings →
Export data: Chọn mức độ cho phép export
```

| Export Setting | Ý nghĩa |
|---------------|---------|
| **Underlying data** | Export raw data từ model |
| **Summarized data** | Export chỉ data đang hiển thị trong visual |
| **No export** | Không cho phép export |

### Cấu hình trong Power BI Service:

Tenant admin có thể kiểm soát:
- Export to Excel
- Export to CSV
- Export to PDF
- Export to PowerPoint

### Export Visual Data:

```
Visual → "..." → Export data →
Chọn: Current layout / Underlying data
```

### Subscribe & Email Delivery:

Trong Power BI Service:
```
Report → Subscribe → 
Cài đặt lịch gửi email với snapshot của report
```

---

## 2.10 Mobile Design

### 🔑 Kiến thức cốt lõi

Power BI có layout riêng cho thiết bị di động (điện thoại).

### Cách tạo Mobile Layout:

```
View → Mobile layout (trong Power BI Desktop)
```

Trong Mobile layout view:
- Canvas dọc (portrait orientation)
- Kéo visuals từ sidebar vào canvas
- Resize và sắp xếp cho màn hình nhỏ

### Best Practices cho Mobile:

- ✅ Giữ số lượng visuals ít (3-5 per page)
- ✅ Dùng KPI cards cho numbers quan trọng
- ✅ Tránh visuals quá phức tạp
- ✅ Font size đủ lớn để đọc trên điện thoại
- ✅ Slicers dạng dropdown tiết kiệm không gian
- ❌ Tránh tables lớn nhiều cột

### Mobile App Power BI:

Khi publish report lên Service → User download **Power BI Mobile** app → Report hiển thị đúng mobile layout.

---

## 2.11 Personalization

### 🔑 Kiến thức cốt lõi

**Personalized Visuals** cho phép end-users tùy chỉnh visuals **mà không thay đổi report gốc**.

### Bật Personalization:

```
File → Options → Current file → Report settings →
Allow report readers to change visuals in this report = ON
```

### Người dùng có thể làm gì:

- Thêm/bỏ fields vào visual
- Thay đổi loại visual
- Sort và filter
- Lưu thành **Personal bookmark** (chỉ họ thấy)

### Lưu ý:

- Personalization **không thay đổi** report gốc
- Chỉ user đó thấy thay đổi (thông qua Personal bookmarks)
- Admin có thể tắt feature này ở tenant level

---

## 2.12 Accessibility — Design cho khả năng tiếp cận

### 🔑 Kiến thức cốt lõi

Power BI có nhiều tính năng hỗ trợ người dùng khuyết tật (WCAG 2.1 compliance).

### Các cài đặt Accessibility quan trọng:

| Tính năng | Cấu hình | Mô tả |
|---------|----------|-------|
| **Alt text** | Format → General → Alt Text | Mô tả visual cho screen reader |
| **Tab order** | View → Selection → Tab order | Thứ tự điều hướng bằng Tab key |
| **High contrast** | Tự động support | Power BI respect Windows High Contrast mode |
| **Focus mode** | Visual → Focus mode | Phóng to visual để dễ đọc |
| **Show data table** | Visual → "..." → Show as table | Hiện data dạng table thay vì chart |
| **Keyboard navigation** | Built-in | Tab, Enter, Arrow keys để tương tác |

### Alt Text Best Practices:

```
Format → General → Alt Text →
Mô tả: "Bar chart showing Q1 2024 revenue by region. 
North leads with $2.5M, followed by South at $2.1M"
```

Có thể dùng **DAX measure** làm Alt Text động:
```
Alt Text = "Revenue for " & MAX(DimDate[Year]) & " is " & FORMAT([Total Revenue], "$#,##0")
```

### Tab Order:

```
View → Selection Pane → Tab Order →
Kéo để sắp xếp thứ tự Tab cho keyboard users
Dấu "-" để loại object khỏi tab order (VD: decorative shapes)
```

### Color Accessibility:

- Không dùng màu đỏ/xanh lá là yếu tố **duy nhất** để phân biệt
- Dùng patterns hoặc shapes kết hợp với màu
- Test với Color Blindness simulators

---

## 2.13 Automatic Page Refresh

### 🔑 Kiến thức cốt lõi

**Automatic Page Refresh** cho phép report tự động refresh sau một khoảng thời gian cố định.

### Yêu cầu:

- **Import mode không hỗ trợ** Automatic Page Refresh
- Hỗ trợ DirectQuery, Direct Lake và một số live/composite/proxy scenarios
- **Change detection** không có trên shared capacity; cần dedicated capacity/PPU và capacity setting phù hợp

### Hai loại Automatic Refresh:

| Loại | Mô tả | Shared capacity | Dedicated capacity/PPU |
|------|-------|-----------------|------------------------|
| **Fixed interval** | Query lại visuals theo chu kỳ | Có, minimum 30 phút | Có; minimum phụ thuộc admin, có thể thấp đến 1 giây |
| **Change detection** | Poll một measure và refresh khi giá trị đổi | Không | Có, nếu admin bật |

### Cấu hình:

```
Chọn report page → Format page → Page refresh →
Auto page refresh = ON →
Refresh type: Fixed interval hoặc Change detection
```

### Lưu ý quan trọng:

- Admin có thể tăng **minimum refresh interval** để bảo vệ capacity/source
- Query phải hoàn tất trước khi chu kỳ tiếp theo chạy
- Dùng Performance Analyzer để ước lượng tải
- APR không thay thế scheduled refresh của Import semantic model

---
