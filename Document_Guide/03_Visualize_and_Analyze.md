# 📊 PL-300 STUDY GUIDE — Phần 3: Visualize and Analyze the Data (25–30%)

> **Bản hiệu chỉnh:** 03/08/2026  
> **Căn cứ:** Microsoft Learn — PL-300 skills measured có hiệu lực từ 20/04/2026  
> **Nguyên tắc cập nhật:** Giữ nguyên cấu trúc và phong cách tài liệu gốc; sửa nội dung lỗi thời, hiệu chỉnh câu hỏi sai và bổ sung ghi chú thi cần thiết.

> **Mục tiêu**: Nắm chắc kiến thức về tạo report, chọn visual phù hợp, tăng cường storytelling, phân tích pattern & trend, và dùng Copilot trong Power BI.

---

# MỤC LỤC

1. [Create Reports](#1-create-reports)
   - 1.1 Chọn visual phù hợp
   - 1.2 Format và Configure Visuals
   - 1.3 Narrative Visual với Copilot
   - 1.4 Apply và Customize Theme
   - 1.5 Conditional Formatting
   - 1.6 Slicing và Filtering
   - 1.7 Copilot tạo Report Page
   - 1.8 Configure Report Page
   - 1.9 Paginated Reports — khi nào dùng
   - 1.10 Visual Calculations bằng DAX
2. [Enhance Reports for Usability and Storytelling](#2-enhance-reports-for-usability-and-storytelling)
   - 2.1 Bookmarks
   - 2.2 Custom Tooltips
   - 2.3 Interactions giữa Visuals
   - 2.4 Navigation cho Report
   - 2.5 Sorting
   - 2.6 Sync Slicers
   - 2.7 Selection Pane — Group & Layer
   - 2.8 Drillthrough Navigation
   - 2.9 Export Settings
   - 2.10 Mobile Design
   - 2.11 Personalization
   - 2.12 Accessibility
   - 2.13 Automatic Page Refresh
3. [Identify Patterns and Trends](#3-identify-patterns-and-trends)
   - 3.1 Analyze Feature
   - 3.2 Grouping, Binning, Clustering
   - 3.3 AI Visuals
   - 3.4 Reference Lines, Error Bars, Forecasting
   - 3.5 Outliers và Anomalies
   - 3.6 Copilot Summarize Semantic Model
4. [Câu hỏi thi mô phỏng (22 câu)](#4-câu-hỏi-thi-mô-phỏng)
5. [Cheat Sheet Tổng hợp Nhanh](#5-cheat-sheet-tổng-hợp-nhanh)

---

# 1. CREATE REPORTS

## 1.1 Chọn Visual Phù Hợp

### 🔑 Kiến thức cốt lõi

Chọn sai visual có thể làm mất đi thông điệp của dữ liệu. Đây là chủ đề **rất hay xuất hiện trong đề thi**.

### Bảng chọn visual theo mục đích:

| Mục đích | Visual tốt nhất | Ví dụ |
|---------|----------------|-------|
| **So sánh giữa categories** | Bar Chart / Column Chart | Doanh thu theo vùng |
| **Xu hướng theo thời gian** | Line Chart | Doanh thu theo tháng |
| **Phần trăm / tỷ lệ** | Pie Chart / Donut Chart | Thị phần sản phẩm |
| **Phân phối dữ liệu** | Histogram / Box Plot | Phân phối doanh thu |
| **Mối quan hệ giữa 2 biến số** | Scatter Chart | Revenue vs Profit |
| **Hiệu suất so với mục tiêu** | Gauge / KPI Visual | % hoàn thành target |
| **Chi tiết dữ liệu dạng bảng** | Table / Matrix | Danh sách sản phẩm |
| **Phân cấp, drill-down** | Matrix (with hierarchy) | Sales → Region → City |
| **Dữ liệu địa lý** | **Azure Maps** (ưu tiên); Map/Filled Map cũ khi scenario yêu cầu | Doanh thu theo tỉnh |
| **Đóng góp vào tổng** | Waterfall Chart | Phân tích lãi/lỗ |
| **Phân cấp cây** | Decomposition Tree | Phân tích nguyên nhân |
| **So sánh nhiều metrics** | Bar/column, small multiples; Radar/Spider thường là **custom visual** | Đánh giá nhân viên |
| **Dữ liệu lớn, phân tầng** | Treemap | Doanh thu theo category/sub-category |
| **Một số KPI nhanh** | Card / Multi-row Card | Tổng doanh thu, tổng đơn |
| **Ribbon Chart** | Xếp hạng thay đổi theo thời gian | Top products mỗi tháng |

### Chi tiết các visual quan trọng:

#### Bar Chart vs Column Chart:
- **Bar Chart** (ngang): Khi có nhiều categories, tên categories dài
- **Column Chart** (dọc): Khi so sánh số lượng ít categories, xu hướng thời gian ngắn

#### Scatter Chart:
- Trục X và Y đều là measure (số liệu)
- Có thể thêm **Play Axis** để tạo animation theo thời gian (bubble chart động)
- Dùng **Legend** để phân biệt categories
- Tốt cho **correlation analysis**

#### Waterfall Chart:
- Hiển thị đóng góp dương (xanh) và âm (đỏ) vào tổng
- Dùng cho: Phân tích P&L, Bridge analysis
- Có thể set **Breakdown** để phân tích theo dimension

#### Decomposition Tree:
- Phân tích một metric theo nhiều dimensions theo thứ tự tùy chọn
- Người dùng có thể drill down theo thứ tự họ muốn
- Hỗ trợ **AI Split** để tự động tìm dimension giải thích biến động nhiều nhất

#### Key Influencers:
- AI visual để tìm yếu tố ảnh hưởng đến một metric
- Phân tích: "What influences Customer Satisfaction to be High?"

### 💡 Tip thi: Các trường hợp thường gặp

| Câu hỏi scenario | Visual nên chọn |
|-----------------|----------------|
| "Show trend over time" | **Line Chart** |
| "Compare performance across regions" | **Bar/Column Chart** |
| "Show each category's share of total" | **Pie/Donut Chart** |
| "Show KPI vs target" | **Gauge** hoặc **KPI Visual** |
| "Analyze geographic data" | **Azure Maps**; Map/Filled Map cũ nếu đề nêu cụ thể |
| "Show revenue breakdown by product, then sub-product" | **Matrix** (với hierarchy) |
| "Identify what factors drive high sales" | **Key Influencers** |
| "Show contribution of each factor to total change" | **Waterfall Chart** |
| "Explore causes of a metric" | **Decomposition Tree** |

---

## 1.2 Format và Configure Visuals

### 🔑 Kiến thức cốt lõi

**Format Pane** (Visualizations → Format visual):

### Cấu hình Visual phổ biến:

| Mục | Cài đặt quan trọng |
|-----|--------------------|
| **General** | Title, Alt text (accessibility), Position/Size |
| **Visual** | Các cài đặt đặc thù của từng loại visual |
| **Data labels** | Hiện/ẩn nhãn số liệu, format, position |
| **Legend** | Vị trí, font, tên |
| **X Axis / Y Axis** | Title, scale, gridlines, range |
| **Tooltip** | Hiện fields nào trong tooltip |
| **Background** | Màu nền, transparency |
| **Border** | Viền visual |
| **Shadow** | Bóng đổ |

### Small Multiples:

Tính năng cho phép tạo nhiều biểu đồ nhỏ cùng loại, mỗi cái cho một giá trị của dimension:

```
Ví dụ: Line Chart doanh thu theo tháng
→ Thêm "Region" vào Small Multiples field
→ Tự động tạo 4 biểu đồ nhỏ cho 4 vùng
```

**Vị trí**: Visualizations pane → Field wells → "Small multiples"

### Error Bars (Thanh lỗi):

Hiển thị mức độ biến thiên/uncertainty của dữ liệu:
- **Fixed**: Giá trị cố định
- **Percentage**: % của giá trị
- **Relative**: Standard deviation hoặc Standard error
- **Field**: Từ một cột trong data

---

## 1.3 Narrative Visual với Copilot

### 🔑 Kiến thức cốt lõi

**Narrative Visual** (Smart Narrative) tự động tạo văn bản mô tả insights từ dữ liệu.

### Hai loại Narrative:

| Loại | Mô tả |
|------|-------|
| **Smart Narrative** (tự động) | Power BI tự generate text từ data/visual được chọn |
| **Copilot Narrative** | Dùng Copilot AI để generate narrative phức tạp hơn, có thể customize prompt |

### Cách thêm Smart Narrative:

```
Chọn một visual → More options (...) → Add a Smart Narrative
hoặc: Visualizations → Smart Narrative icon
```

### Copilot Narrative:

Yêu cầu chung (cập nhật 2026):
- Tổ chức có **paid Fabric capacity F2+** hoặc **Power BI Premium capacity P1+**
- Tenant setting cho Copilot/Azure OpenAI được bật
- Workspace/capacity ở region được hỗ trợ
- Người dùng có quyền phù hợp; **Pro hoặc PPU đơn lẻ không đủ** để cung cấp capacity

**Cách dùng:**
```
Home → Copilot →
"Write a narrative about revenue trends"
```

> Một số trải nghiệm Copilot đã GA, một số vẫn Preview. Đọc wording của câu hỏi thay vì mặc định toàn bộ Copilot là Preview.

Copilot có thể:
- Tóm tắt insights từ report page
- Highlight điểm nổi bật
- Tạo executive summary
- Trả lời câu hỏi về dữ liệu

### Dynamic Values trong Smart Narrative:

Có thể chèn **dynamic values** (DAX measures) vào text:
```
"Sales this year are **[Total Revenue]** which is **[YoY Growth %]** vs last year."
```
Giá trị sẽ tự cập nhật khi filter thay đổi.

---

## 1.4 Apply và Customize Theme

### 🔑 Kiến thức cốt lõi

**Themes** chuẩn hóa màu sắc, font, và visual settings trên toàn bộ report.

### Cách áp dụng Theme:

```
View → Themes → 
  Chọn theme có sẵn (Built-in themes)
  hoặc Browse for themes (import .json file)
  hoặc Customize current theme
```

### Theme JSON Structure:

```json
{
    "name": "Company Theme",
    "dataColors": [
        "#1F3864", "#2E75B6", "#ED7D31", "#A9D18E",
        "#FFC000", "#FF0000", "#7030A0", "#00B0F0"
    ],
    "background": "#FFFFFF",
    "foreground": "#1F3864",
    "tableAccent": "#2E75B6",
    "visualStyles": {
        "*": {
            "*": {
                "fontFamily": [{"value": "Segoe UI"}],
                "fontSize": [{"value": 12}]
            }
        }
    }
}
```

### Lưu và chia sẻ Theme:

```
View → Themes → Save current theme
→ Lưu file .json → Chia sẻ với team
```

### 💡 Ví dụ thực tế:
Brand Guidelines của công ty quy định màu xanh #1F3864 cho primary. Bạn tạo file theme.json, upload vào Power BI. Tất cả visuals mới tự động dùng brand colors.

---

## 1.5 Conditional Formatting

### 🔑 Kiến thức cốt lõi

**Conditional Formatting** tự động thay đổi màu sắc, icons, data bars dựa trên giá trị dữ liệu.

### Các loại Conditional Formatting:

| Loại | Mô tả | Dùng khi |
|------|-------|---------|
| **Background color** | Tô màu nền cell/visual | Highlight cao/thấp |
| **Font color** | Thay màu chữ | Phân biệt positive/negative |
| **Data bars** | Thanh mini trong table cell | So sánh nhanh trong cột |
| **Icons** | Hiển thị icon (mũi tên, traffic light, etc.) | KPI status |
| **Web URL** | Chuyển text thành hyperlink | Link đến details |
| **Image URL** | Hiển thị hình ảnh từ URL | Product images |

### Cách áp dụng:

```
Trong Table/Matrix → Click dấu fx bên cạnh field name trong Format pane
hoặc: Right-click value field trong visual → Conditional Formatting
```

### 3 phương pháp cài đặt màu:

| Phương pháp | Mô tả |
|-------------|-------|
| **By rules** | Định nghĩa rules: If value >= 80 → Green |
| **By color scale** | Gradient từ min → max (Red → Green) |
| **By field value** | Dùng giá trị từ một cột khác làm màu |

### Ví dụ Rules:

```
Nếu Profit % > 20% → Xanh lá (tốt)
Nếu Profit % 10-20% → Vàng (cảnh báo)
Nếu Profit % < 10% → Đỏ (nguy hiểm)
```

### Conditional Formatting trong Matrix:

Có thể áp dụng cho:
- Values (cell values)
- Row subtotals
- Column subtotals
- Grand Total

---

## 1.6 Slicing và Filtering

### 🔑 Kiến thức cốt lõi

### Sự khác biệt giữa các loại filter/slicer:

| Loại | Phạm vi | Visible với user |
|------|---------|-----------------|
| **Visual-level filter** | Chỉ ảnh hưởng 1 visual | ❌ Không (trong Filter pane) |
| **Page-level filter** | Tất cả visuals trên page | ❌ Không (trong Filter pane) |
| **Report-level filter** | Tất cả pages trong report | ❌ Không (trong Filter pane) |
| **Drillthrough filter** | Được truyền khi drillthrough | ❌ Không |
| **Slicer** | Tất cả visuals trên page (mặc định) | ✅ Có — user tự chọn |

### Slicer Types:

| Kiểu | Hiển thị | Dùng khi |
|------|---------|---------|
| **List** | Danh sách checkbox | Categories không nhiều |
| **Dropdown** | Dropdown menu | Tiết kiệm không gian |
| **Between (Date/Number)** | Thanh kéo hoặc input | Range selection |
| **Before/After (Date)** | Chọn trước/sau ngày | Date filtering |
| **Relative Date** | "Last 7 days", "This month" | Dynamic date range |
| **Tile** | Buttons dạng tile | Categories ít, UX đẹp |
| **Single Value** | Chỉ chọn 1 giá trị | Radio button style |

### Slicer Header và Settings:

```
Format → Slicer → 
  Single select: Chỉ cho phép chọn 1 value
  Show Select all: Hiện/ẩn "Select all" option
  Search: Cho phép search trong slicer
```

### Filter Pane — Kiểm soát visibility:

```
Format → Filters → 
  Hide/Show filter pane
  Hide individual filter card
  Lock a filter (user không thể thay đổi)
```

> ✅ **Best Practice**: Ẩn Filter Pane với end users — thay bằng Slicers để UX tốt hơn.

---

## 1.7 Copilot Tạo Report Page

### 🔑 Kiến thức cốt lõi

**Copilot trong Power BI** có thể:
1. **Tạo toàn bộ report page** từ prompt
2. **Suggest content** cho report page mới
3. **Tóm tắt insights** từ report/data
4. **Trả lời câu hỏi** về dữ liệu

### Yêu cầu để dùng Copilot:

- ✅ Paid Fabric capacity **F2+** hoặc Power BI Premium capacity **P1+**
- ✅ Tenant setting cho Copilot được bật và capacity ở region được hỗ trợ
- ✅ Quyền workspace phù hợp; Pro/PPU đơn lẻ không thay thế yêu cầu capacity
- ✅ Semantic model được publish và được chuẩn bị tốt cho AI

### Tạo Report Page với Copilot:

```
Home → Copilot →
"Create a page showing sales performance by region and product category 
with YoY comparison"
```

Copilot sẽ:
1. Phân tích semantic model
2. Chọn visuals phù hợp
3. Đặt các measures và dimensions vào visuals
4. Layout trang report

### Suggest Content:

```
Copilot → "Suggest content for a new page" →
Copilot đề xuất các visuals và metrics dựa trên model
```

### Lưu ý quan trọng:

- Copilot hoạt động tốt nhất khi model có **tên cột/measure rõ ràng**
- Kết quả có thể cần chỉnh sửa sau khi generate
- **Sensitivity labels** ảnh hưởng đến Copilot có thể access data không

---

## 1.8 Configure Report Page

### 🔑 Kiến thức cốt lõi

### Page Settings:

```
View → Page view →
  Fit to page / Fit to width / Actual size
  
Format → Page →
  Page size: Letter (8.5"x11"), A4, 16:9 (mặc định), Custom
  Page background: Màu nền, hình ảnh, transparency
  Wallpaper: Background toàn màn hình
```

### Page Types:

| Loại | Mô tả | Cấu hình |
|------|-------|---------|
| **Standard page** | Trang report thông thường | Mặc định |
| **Tooltip page** | Dùng làm custom tooltip | Page → Allow use as tooltip = ON |
| **Drillthrough page** | Trang chi tiết khi drillthrough | Add drillthrough filters |
| **Mobile page** | Layout riêng cho mobile | View → Mobile layout |

### Page Navigation:

Ẩn/hiện pages:
```
Right-click tab → Hide page
```

Đặt tên page:
```
Double-click tab → Đổi tên
```

### Canvas Settings:

```
View → 
  Gridlines: Hiện lưới để align visuals
  Snap to grid: Tự động snap vào lưới
  Show guides: Hiện đường guide
  Lock objects: Khóa không cho di chuyển
```

---

## 1.9 Paginated Reports — Khi Nào Dùng

### 🔑 Kiến thức cốt lõi — ĐÂY LÀ CHỦ ĐỀ THƯỜNG XUẤT HIỆN TRONG ĐỀ THI!

### Power BI Report vs Paginated Report:

| Tiêu chí | Power BI Report (.pbix) | Paginated Report (.rdl) |
|---------|------------------------|------------------------|
| **Mục đích** | Interactive exploration | Pixel-perfect printing/export |
| **Layout** | Responsive, flexible | Fixed, precise |
| **Pagination** | Không có (scroll) | Có (trang 1, 2, 3...) |
| **Output** | Screen, PDF (basic) | PDF, Excel, Word, CSV, TIFF |
| **Dữ liệu** | Thường aggregated | Chi tiết, hàng nghìn hàng |
| **Parameters** | Slicers/Filters | Report Parameters (typed input) |
| **Tool tạo** | Power BI Desktop | Power BI Report Builder |
| **Tương tác** | ✅ Rich interactions | ❌ Hạn chế |
| **Data source** | Import/DirectQuery/DirectLake | DirectQuery hoặc dataset |

### Khi nào dùng Paginated Report:

✅ **Dùng Paginated Report khi:**
- Cần **in hoặc export** chính xác pixel-perfect
- Report có **nhiều trang** (invoice, statement, catalog)
- Cần xuất ra **nhiều định dạng** (PDF, Excel, Word)
- Dữ liệu cần hiển thị **tất cả rows** (không lọc bớt)
- **Subscriptions** theo lịch gửi email cho nhiều người
- Invoices, purchase orders, mailing lists

✅ **Dùng Power BI Report khi:**
- Cần **interactive exploration**
- Dashboard với charts và visuals
- Self-service BI
- Mobile consumption

### 💡 Ví dụ điển hình:
- **Power BI Report**: Dashboard doanh thu tháng, KPI cards, interactive filters → Interactive
- **Paginated Report**: Hóa đơn khách hàng cần in đúng format A4, bảng lương, báo cáo audit → In/Export

---

## 1.10 Visual Calculations bằng DAX

### 🔑 Kiến thức cốt lõi

**Visual Calculations** cho phép viết DAX trực tiếp trên một visual thay vì thêm calculation vào semantic model.

### Đặc điểm:

- Được lưu trên visual, không lưu trong semantic model
- Chỉ tham chiếu được dữ liệu đã có trên visual
- Tính trên **visual matrix** đã aggregate
- Phù hợp với running sum, moving average, percent of total, rank và previous/next
- Không dùng được các hàm phụ thuộc relationship như `USERELATIONSHIP`, `RELATED`, `RELATEDTABLE`

### Ví dụ Visual Calculations:

```dax
// % của grand total trên rows axis
Revenue % =
DIVIDE(
    [Revenue],
    COLLAPSEALL([Revenue], ROWS)
)

// Cumulative total theo axis
Running Total = RUNNINGSUM([Revenue])

// Rank trong visual
Visual Rank = RANK()

// Previous value
Previous Month Revenue = PREVIOUS([Revenue])
```

### Cách tạo:

```
Chọn visual → Home → New visual calculation →
Viết DAX → định dạng kết quả → Back to report
```

> **Chọn công cụ đúng:** Logic nghiệp vụ cần tái sử dụng nên là measure. Tính toán chỉ phục vụ một visual có thể dùng Visual Calculation. Visual Calculations không hỗ trợ mọi visual và không thể copy/reuse tự do giữa các visual.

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

# 3. IDENTIFY PATTERNS AND TRENDS

## 3.1 Analyze Feature

### 🔑 Kiến thức cốt lõi

Power BI có tính năng **Analyze** (phân tích tự động) để giải thích biến động dữ liệu.

### Explain the increase / decrease:

Right-click vào một data point trên Line Chart hoặc Bar Chart:
```
Analyze → Explain the increase/decrease
```

Power BI tự động:
- Phân tích nguyên nhân tăng/giảm
- Chỉ ra dimension nào đóng góp nhiều nhất
- Hiển thị dạng waterfall chart, scatter, ribbon chart

### Ví dụ:

"Revenue tháng 3 tăng 25% so với tháng 2. Phân tích cho thấy: Electronics category tăng 40% (đóng góp 60% vào tổng tăng trưởng), North Region tăng 35% (đóng góp 30%)."

---

## 3.2 Grouping, Binning, và Clustering

### 🔑 Kiến thức cốt lõi

### Grouping:

Gom nhiều giá trị thành nhóm:
```
Right-click field trong visual → Group →
Chọn các giá trị → Group
```

Ví dụ: Gom "USA", "Canada", "Mexico" thành "North America"

### Binning:

Chia giá trị số liên tục thành các khoảng (bins):
```
Right-click numeric field → New Group →
Group type: Bin → Bin size: 1000
```

Ví dụ: Revenue 0-1000, 1000-2000, 2000-3000, ...

Sau khi tạo bin, dùng nó như một dimension để phân tích phân phối.

### Clustering (Scatter Chart):

Tự động phân cụm data points:
```
Trong Scatter Chart → Analytics pane → Clusters
→ Chọn số clusters (K-means clustering)
```

Power BI tự động gán màu cho mỗi cluster và tạo **Cluster** field mới trong model.

---

## 3.3 AI Visuals

### 🔑 Kiến thức cốt lõi

Power BI có 4 AI visuals tích hợp sẵn:

| Visual | Mô tả | Dùng khi |
|--------|-------|---------|
| **Key Influencers** | Tìm yếu tố ảnh hưởng đến metric | "Điều gì làm khách hàng hài lòng?" |
| **Decomposition Tree** | Phân tích metric theo nhiều dimensions | "Doanh thu thấp ở đâu?" |
| **Q&A Visual** | Đặt câu hỏi bằng ngôn ngữ tự nhiên | Self-service analytics |
| **Smart Narrative** | Tự động viết text mô tả data | Tóm tắt insights |

### Key Influencers:

```
Visualization: Key Influencers →
Analyze: [Metric muốn phân tích] (VD: Customer Satisfaction)
Explain by: [Các dimensions] (VD: Product, Region, Age)
```

**Two tabs:**
- **Key Influencers**: Yếu tố nào làm metric tăng/giảm
- **Top Segments**: Nhóm khách hàng nào có metric cao nhất

### Decomposition Tree:

```
Visualization: Decomposition Tree →
Analyze: [Metric] (VD: Revenue)
Explain by: [Dimensions] (VD: Region, Category, Product)
```

User chọn dimension để drill vào theo thứ tự tùy chọn. Click **"+" → AI split** để Power BI tự động chọn dimension giải thích biến động nhiều nhất.

### Q&A Visual:

```
Visualization: Q&A →
Đặt câu hỏi: "Show revenue by region as bar chart"
```

Power BI dùng NLP để interpret câu hỏi và tạo visual phù hợp.

> ⚠️ **Vòng đời sản phẩm:** Microsoft thông báo các trải nghiệm Power BI Q&A sẽ ngừng vào **tháng 12/2026** và khuyến nghị dùng Copilot. Vẫn cần nhận diện Q&A cho kỳ thi hiện hành, nhưng không nên đầu tư quá sâu vào tính năng đang sunset.

**Quản lý Q&A Linguistic Schema**:
```
Home → Q&A Setup → Introduce your data →
Thêm synonyms, phrasings để Q&A hiểu tốt hơn
```

---

## 3.4 Reference Lines, Error Bars, và Forecasting

### 🔑 Kiến thức cốt lõi

### Reference Lines:

Thêm đường tham chiếu vào Line/Bar chart:
```
Visual được chọn → Analytics pane →
Add reference line:
  Constant line: Giá trị cố định (VD: Target = 100,000)
  Average line: Đường trung bình
  Median line: Đường trung vị
  Min/Max line: Đường min/max
  Percentile line: Đường phân vị
  Trend line: Đường xu hướng (linear regression)
```

**Format Reference Line:**
- Màu, style (solid/dashed/dotted)
- Label: Hiện giá trị, chú thích
- Shade area: Tô màu vùng trên/dưới đường

### Trend Line:

```
Analytics pane → Trend line →
Loại: Linear, Exponential, Logarithmic, Power, Polynomial
```

### Error Bars:

Thêm thanh biểu thị phạm vi sai số:
```
Format → Visual → Error bars →
Upper bound / Lower bound: Field hoặc Percentage hoặc Fixed
```

### Forecasting (Dự báo):

Chỉ có trên **Line Chart** với axis là Date/Time:
```
Analytics pane → Forecast →
Forecast length: Số kỳ dự báo
Confidence interval: 95% (khoảng tin cậy)
Seasonality: Auto/Custom/None
```

> ⚠️ **Lưu ý**: Forecast sử dụng exponential smoothing (ETS). Kết quả tốt nhất khi có **ít nhất 12 data points** và data có xu hướng/seasonality rõ ràng.

---

## 3.5 Outliers và Anomalies

### 🔑 Kiến thức cốt lõi

### Anomaly Detection:

Tự động phát hiện giá trị bất thường trong time series:

```
Line Chart có Date axis → Analytics pane →
Find anomalies →
Sensitivity: (1-99) — cao hơn = phát hiện nhiều anomaly hơn
```

Power BI tự động highlight các điểm anomaly trên biểu đồ. Click vào anomaly → Xem **Anomaly explanation** (tự động phân tích nguyên nhân).

### Phát hiện Outliers thủ công:

**Cách 1: Scatter Chart + Reference Lines**
```
Scatter Chart với Revenue (X) và Profit (Y) →
Thêm Average line trên cả 2 axes →
Points far from center = potential outliers
```

**Cách 2: Boxplot** (cần custom visual từ marketplace)

**Cách 3: DAX để flag outliers**
```dax
Is Outlier =
VAR Mean = AVERAGEX(ALL(FactSales), FactSales[Revenue])
VAR StdDev = STDEV.P(ALL(FactSales), FactSales[Revenue])
RETURN IF(ABS(FactSales[Revenue] - Mean) > 2 * StdDev, "Outlier", "Normal")
```

---

## 3.6 Copilot Summarize Semantic Model

### 🔑 Kiến thức cốt lõi

**Copilot** trong Power BI có thể:

### 1. Summarize Report:

```
Report page → Copilot → "Summarize this page" →
Copilot tạo text summary của insights chính
```

### 2. Answer Questions:

```
Copilot → "What are the top 5 products by revenue this year?"
→ Copilot query semantic model và trả lời
```

### 3. Summarize Semantic Model:

```
Power BI Service → Dataset → Copilot →
"Describe what data is available in this model"
→ Copilot mô tả tables, measures, và possible analyses
```

### 4. Suggest Questions:

Copilot có thể đề xuất các câu hỏi phù hợp để phân tích model:
```
"Based on this data, you might want to ask:
- What is the revenue trend over the last 12 months?
- Which customers have the highest LTV?
- What products have declining margins?"
```

### Điều kiện để Copilot hoạt động tốt:

- ✅ Tables và columns có **tên rõ ràng, có nghĩa**
- ✅ Measures có **description** đầy đủ
- ✅ Có **hide** các columns kỹ thuật (FK, etc.) khỏi user
- ✅ Model có **star schema** chuẩn
- ✅ Sensitivity labels phù hợp

---

# 4. CÂU HỎI THI MÔ PHỎNG

> Câu hỏi viết bằng tiếng Anh (sát format thi thật). Giải thích bằng tiếng Việt.

---

## 📘 DOMAIN 1: Create Reports

---

### Question 1

You need to create a report showing how the total revenue breaks down by contribution of each product category, then by sub-category. Users need to explore different levels of the hierarchy on demand.

Which visual should you use?

**A.** Pie Chart  
**B.** Stacked Bar Chart  
**C.** Decomposition Tree  
**D.** Treemap  

**✅ Correct Answer: C**

> **Giải thích**: **Decomposition Tree** là visual tốt nhất khi người dùng muốn **tự khám phá** cách một metric phân rã theo các dimensions theo thứ tự tùy chọn. User có thể chọn drill vào Category trước, rồi Sub-Category, rồi Product — theo bất kỳ thứ tự nào.
>
> **Treemap (D)** cũng hiển thị phân cấp nhưng cố định 2 cấp (category + sub-category), không cho phép user tự khám phá thứ tự.
>
> **Pie Chart (A)** chỉ hiện một level, không drill down.  
> **Stacked Bar (B)** phù hợp so sánh nhưng không phân cấp được.

---

### Question 2

You have a table visual showing product names and their monthly revenue. The "Month" column displays in alphabetical order (April, August, December...) instead of chronological order.

What is the MOST appropriate fix?

**A.** Sort the Month column in the table visual by clicking the header  
**B.** Create a MonthNumber calculated column and set Sort by Column on Month to use MonthNumber  
**C.** Use a DAX measure to concatenate the month number with the month name  
**D.** Replace month names with month numbers in Power Query  

**✅ Correct Answer: B**

> **Giải thích**: Đây là vấn đề **Sort by Column** trong Data Model — không phải vấn đề của visual.
>
> 1. Trong Data Model/Power Query: Tạo cột `MonthNumber` = MONTH([Date]) → giá trị 1-12
> 2. Chọn cột `MonthName` → **Column Tools → Sort by Column → MonthNumber**
>
> Kết quả: Mọi visual dùng MonthName đều tự sort đúng thứ tự, không cần sửa từng visual.
>
> A chỉ fix tạm thời và không đúng cách.  
> C và D là cách vòng, không phải best practice.

---

### Question 3

Your company has a requirement to generate customer invoices from Power BI. Each invoice must be in an exact format with precise layout for printing — one invoice per page, with customer details in the header, line items in the middle, and totals at the bottom.

What should you use?

**A.** Power BI Report with Table visual  
**B.** Power BI Paginated Report  
**C.** Power BI Report with Matrix visual  
**D.** Power BI Dashboard  

**✅ Correct Answer: B**

> **Giải thích**: **Paginated Report** là lựa chọn đúng vì:
> - **Pixel-perfect layout**: Điều khiển chính xác vị trí từng element
> - **One record per page**: Mỗi trang là một invoice
> - **Professional printing**: Export đúng format A4/Letter
> - **Phù hợp với structured documents**: Invoice, statement, purchase order
>
> Power BI Report (A, C) được thiết kế cho **interactive exploration**, không phải pixel-perfect printing.  
> Dashboard (D) là tập hợp tiles, không phải printable document.

---

### Question 4

You want to apply a company color palette and font (Segoe UI) to all visuals in your Power BI report automatically, without changing each visual individually.

What should you do?

**A.** Format each visual manually  
**B.** Create and apply a Power BI Theme (JSON file)  
**C.** Use conditional formatting  
**D.** Set the report background color  

**✅ Correct Answer: B**

> **Giải thích**: **Power BI Theme** (file .json) định nghĩa màu sắc, fonts, và visual styles ở cấp report — áp dụng cho tất cả visuals hiện tại và tương lai:
>
> ```json
> {
>     "name": "Company Theme",
>     "dataColors": ["#1F3864", "#2E75B6", "#ED7D31"],
>     "visualStyles": {
>         "*": { "*": { "fontFamily": [{"value": "Segoe UI"}] } }
>     }
> }
> ```
>
> **View → Themes → Browse for themes → Upload file .json**

---

### Question 5

In a Table visual, you want to highlight cells where the profit margin is below 10% in red, between 10-20% in yellow, and above 20% in green.

What should you use?

**A.** Conditional Formatting → Background color → By rules  
**B.** Conditional Formatting → Color scale  
**C.** Create a calculated column with the color name  
**D.** Use a DAX measure to return a color code  

**✅ Correct Answer: A**

> **Giải thích**: **Conditional Formatting → Background color → By rules** cho phép định nghĩa các rules rõ ràng:
>
> ```
> If value < 10 → Red (#FF0000)
> If value >= 10 and < 20 → Yellow (#FFC000)
> If value >= 20 → Green (#70AD47)
> ```
>
> B (Color scale) sẽ tạo gradient liên tục — không phù hợp khi có threshold rõ ràng.
>
> Lưu ý: D cũng là giải pháp hợp lệ (Field value method) nhưng phức tạp hơn và cần thêm cột/measure.

---

### Question 6

You have a Slicer on Page 1 filtering by Year. You want the same Year filter to apply to Pages 2 and 3 (but users should not see the slicer on those pages).

What should you do?

**A.** Copy the slicer to Pages 2 and 3 and hide them  
**B.** Use Sync Slicers: Enable Sync for Pages 2 and 3, but leave Visible unchecked  
**C.** Create report-level filters for Year on Pages 2 and 3  
**D.** Use a bookmark to sync the slicer  

**✅ Correct Answer: B**

> **Giải thích**: **Sync Slicers** với Sync = ON và Visible = OFF là đúng:
>
> ```
> View → Sync Slicers → 
>   Page 1: Sync ✅, Visible ✅
>   Page 2: Sync ✅, Visible ❌  (filter áp dụng nhưng slicer không hiện)
>   Page 3: Sync ✅, Visible ❌
> ```
>
> A (copy và hide) không phải tính năng Sync — sẽ không sync khi user chọn giá trị.  
> C (report-level filter) không cho user thay đổi filter tương tác.

---

### Question 7

You need to add a visual that automatically generates a text description of the insights in your report, and the description should update automatically when users change slicers.

Which visual should you use?

**A.** Text Box  
**B.** Card Visual  
**C.** Smart Narrative  
**D.** Q&A Visual  

**✅ Correct Answer: C**

> **Giải thích**: **Smart Narrative** tự động generate text insights từ data và **tự cập nhật** khi filter context thay đổi. Nó dùng NLP để tạo câu văn mô tả dữ liệu.
>
> Text Box (A): Text tĩnh, không tự cập nhật.  
> Card (B): Chỉ hiện một số, không phải câu văn.  
> Q&A (D): Dùng để đặt câu hỏi, không tự generate narrative.

---

## 📘 DOMAIN 2: Enhance Reports for Usability and Storytelling

---

### Question 8

You want to allow users to toggle between a chart view and a table view by clicking a button. The chart and table contain the same data.

What is the BEST approach?

**A.** Create two separate pages — one with chart, one with table  
**B.** Create two bookmarks: one showing the chart (table hidden), one showing the table (chart hidden), then link buttons to each bookmark  
**C.** Use conditional formatting to switch between views  
**D.** Create two separate reports  

**✅ Correct Answer: B**

> **Giải thích**: **Bookmarks** + **Buttons** là pattern chuẩn cho toggle view:
>
> 1. Đặt Chart và Table chồng lên nhau (cùng vị trí)
> 2. **Bookmark A**: Chart visible, Table hidden → gắn vào Button "Chart View"
> 3. **Bookmark B**: Chart hidden, Table visible → gắn vào Button "Table View"
>
> Khi user nhấn nút, bookmark được kích hoạt → ẩn/hiện đúng visual.
>
> A tạo unnecessary navigation.  
> C không phải giải pháp phù hợp cho toggle view.

---

### Question 9

You have a bar chart showing revenue by product. When users hover over a bar, you want them to see a detailed breakdown of revenue by sub-category and a mini trend line for that product.

What should you use?

**A.** Configure the Tooltip fields in the visual's format pane  
**B.** Create a custom Tooltip page with the sub-category chart and trend line  
**C.** Use conditional formatting to show the breakdown  
**D.** Add a drillthrough page  

**✅ Correct Answer: B**

> **Giải thích**: **Custom Tooltip Page** là giải pháp đúng khi muốn hiển thị nhiều visuals trong tooltip:
>
> 1. Tạo page mới → Format → Page Information → **Allow use as tooltip = ON**
> 2. Thiết kế trang tooltip với sub-category chart và trend line
> 3. Chọn bar chart → Format → Tooltips → Type = Report page → Page = [tooltip page]
>
> A (Tooltip fields) chỉ thêm được text/numbers đơn giản, không phải visuals phức tạp.  
> D (drillthrough) yêu cầu user right-click và navigate, không phải hover.

---

### Question 10

You have a multi-page report. By default, when users click a data point in the "Sales by Region" bar chart, it cross-filters all other visuals. You want the "Customer Demographics" pie chart to NOT be filtered when users click regions.

What should you do?

**A.** Delete the Customer Demographics chart  
**B.** Move the Customer Demographics chart to a different page  
**C.** Use Edit Interactions to set the Customer Demographics chart to None (no interaction)  
**D.** Add a filter to the Customer Demographics chart  

**✅ Correct Answer: C**

> **Giải thích**: **Edit Interactions** cho phép kiểm soát từng cặp visual:
>
> ```
> Click "Sales by Region" bar chart →
> Format → Edit Interactions →
> Click icon "None" (⊘) trên Customer Demographics pie chart
> ```
>
> Kết quả: Khi user click region, Customer Demographics không bị filter.
>
> B không hợp lý vì người dùng cần xem cả 2 visuals trên cùng trang.

---

### Question 11

Users need to be able to navigate from the main Sales Summary page to a detailed Product Detail page by right-clicking on any product bar in the chart. The Product Detail page should automatically show data only for the selected product.

What should you configure?

**A.** Create a page-level filter on the Product Detail page  
**B.** Configure drillthrough on the Product Detail page by adding the Product field to the Drillthrough filter area  
**C.** Create a bookmark for each product  
**D.** Use report-level filter  

**✅ Correct Answer: B**

> **Giải thích**: **Drillthrough** là tính năng được thiết kế chính xác cho scenario này:
>
> 1. Trên **Product Detail page**: Kéo `DimProduct[ProductName]` vào field **"Add drill-through filters"**
> 2. Power BI tự tạo **Back button** trên trang này
> 3. User right-click product bar → Drillthrough → Product Detail → trang tự filter theo product đó
>
> A (page-level filter) là static, không thay đổi theo click của user.  
> C không scalable khi có hàng trăm products.

---

### Question 12

You need to design a report page that displays correctly on both desktop (16:9 landscape) and mobile phones (portrait orientation). Users on mobile should see a simplified layout.

What should you do?

**A.** Set the page size to Custom (375×812 pixels) to accommodate mobile screens  
**B.** Create a standard page layout for desktop and configure a separate Mobile layout for the same page  
**C.** Create two separate reports — one for desktop and one for mobile  
**D.** Set the page size to "Fit to screen"  

**✅ Correct Answer: B**

> **Giải thích**: Power BI hỗ trợ **Mobile Layout** — layout riêng biệt cho mobile trên cùng một page:
>
> ```
> View → Mobile layout (trong Power BI Desktop) →
> Kéo visuals từ Visualizations pane vào canvas dọc
> Sắp xếp layout cho mobile
> ```
>
> - Desktop: Dùng standard layout
> - Mobile App: Tự động hiển thị mobile layout nếu được cấu hình
>
> C tạo ra hai report riêng biệt — khó bảo trì và không phải cách Power BI được thiết kế.

---

### Question 13

You want to add alt text to a visual for screen reader accessibility. The alt text should dynamically change based on the current data values shown in the visual.

What should you use?

**A.** Type static alt text in Format → General → Alt Text  
**B.** Use a DAX measure as the alt text value in Format → General → Alt Text  
**C.** Add a hidden text box next to the visual  
**D.** Alt text cannot be dynamic in Power BI  

**✅ Correct Answer: B**

> **Giải thích**: Power BI hỗ trợ **dynamic alt text** bằng cách dùng DAX measure:
>
> ```dax
> Alt Text Measure =
> "Total Revenue for " & MAX(DimDate[Year]) & " is " &
> FORMAT([Total Revenue], "$#,##0") &
> " representing " & FORMAT([YoY Growth %], "0.0%") & " YoY growth"
> ```
>
> ```
> Format → General → Alt Text → fx → Chọn measure → Alt Text Measure
> ```
>
> Khi filter thay đổi, alt text tự cập nhật → hỗ trợ screen reader tốt hơn.

---

### Question 14

You have a DirectQuery report connected to a SQL Server database that tracks real-time manufacturing operations. Business users need the dashboard to refresh automatically every 5 minutes.

What should you configure?

**A.** Set up a scheduled refresh in Power BI Service every 5 minutes  
**B.** Configure Automatic Page Refresh with Fixed Interval of 5 minutes  
**C.** Ask users to manually refresh the page every 5 minutes  
**D.** Switch to Import mode and set refresh to every 5 minutes  

**✅ Correct Answer: B**

> **Giải thích**: **Automatic Page Refresh** với **Fixed Interval** là giải pháp đúng:
>
> ```
> Format → Page → Page refresh →
> Auto page refresh = ON
> Refresh type = Fixed interval
> Interval = 5 minutes
> ```
>
> Điều kiện: Chỉ hoạt động với **DirectQuery** — phù hợp vì report đã dùng DirectQuery.
>
> A (Scheduled refresh): Dùng cho Import mode dataset, không phải report page refresh.  
> D sai: Import mode không phù hợp với real-time — refresh mỗi 5 phút sẽ tốn tài nguyên, và Import mode không cho phép scheduled refresh dưới 30 phút.

---

## 📘 DOMAIN 3: Identify Patterns and Trends

---

### Question 15

You notice that your Line Chart showing monthly revenue has an unexpected spike in August. You want to quickly understand what dimension (region, category, or salesperson) contributed most to this anomaly.

Which Power BI feature should you use?

**A.** Add a reference line at the average  
**B.** Right-click the August data point → Analyze → Explain the increase  
**C.** Use the Key Influencers visual  
**D.** Enable anomaly detection  

**✅ Correct Answer: B**

> **Giải thích**: **Analyze → Explain the increase/decrease** là tính năng được thiết kế chính xác cho việc giải thích đột biến:
>
> ```
> Right-click vào data point tháng 8 trên Line Chart →
> Analyze → Explain the increase
> ```
>
> Power BI tự động phân tích tất cả dimensions được attach vào visual và tạo waterfall/scatter chart cho thấy dimension nào đóng góp nhiều nhất vào sự thay đổi.
>
> D (Anomaly detection) phát hiện anomalies tự động, nhưng không giải thích nguyên nhân theo dimension.

---

### Question 16

You have a dataset with continuous numeric values (customer ages ranging from 18 to 85). You want to show the distribution of customers across age groups (18-30, 31-45, 46-60, 61+) in a bar chart.

What is the MOST appropriate approach?

**A.** Create a calculated column with IF() statements for each age group  
**B.** Use the Grouping feature to create bins based on the Age field  
**C.** Filter the data to only show customers in specific age ranges  
**D.** Use a histogram visual  

**✅ Correct Answer: B**

> **Giải thích**: Power BI có tính năng **Binning/Grouping** tích hợp sẵn:
>
> ```
> Right-click [Age] field trong Fields pane → New group →
> Group type: Bin → Bin size: Custom ranges → Thêm các khoảng
> ```
>
> Kết quả tạo ra field `[Age (groups)]` có thể dùng làm axis trong Bar Chart.
>
> A (calculated column) cũng đúng nhưng phức tạp hơn và tốn RAM hơn.  
> D (histogram) cũng phù hợp nhưng câu hỏi hỏi về "age groups" cụ thể, nên Binning phù hợp hơn.

---

### Question 17

You want to identify which factors most strongly influence whether a customer churns. Your dataset includes: Customer Age, Subscription Length, Monthly Revenue, Support Tickets count, and Product Category.

Which AI visual is MOST appropriate?

**A.** Decomposition Tree  
**B.** Q&A Visual  
**C.** Key Influencers  
**D.** Smart Narrative  

**✅ Correct Answer: C**

> **Giải thích**: **Key Influencers** được thiết kế chính xác để trả lời câu hỏi "What factors influence [outcome]?":
>
> ```
> Visualization: Key Influencers →
> Analyze: [Churn] (metric muốn phân tích)
> Explain by: [Age], [SubscriptionLength], [MonthlyRevenue], [SupportTickets], [Category]
> ```
>
> Power BI dùng machine learning để:
> - Tính importance của từng factor
> - Hiển thị visual: "Customers with >5 support tickets are 3x more likely to churn"
>
> **Decomposition Tree (A)**: Phù hợp hơn để explore/drill down vào metric, không phải tìm influencing factors.

---

### Question 18

You have a Line Chart showing daily sales over the past 2 years. You want to predict sales for the next 3 months and show a confidence interval.

Which feature should you use?

**A.** Key Influencers visual  
**B.** Analytics pane → Forecast  
**C.** Analytics pane → Trend line  
**D.** Create a DAX measure using FORECAST()  

**✅ Correct Answer: B**

> **Giải thích**: **Forecasting** trong Analytics pane là tính năng được thiết kế cho dự báo time-series:
>
> ```
> Line Chart (với Date axis) → Analytics pane →
> Forecast →
> Forecast length: 3 months
> Confidence interval: 95%
> Seasonality: Auto (Power BI tự detect)
> ```
>
> Power BI dùng **Exponential Triple Smoothing (ETS)** để dự báo và tự động hiển thị vùng confidence interval (shaded area).
>
> C (Trend line): Chỉ hiển thị đường xu hướng của data hiện tại, không dự báo tương lai.  
> D: Không có hàm FORECAST() trong DAX — forecasting chỉ có trong Analytics pane.

---

### Question 19

Users report that they see red/green circles on a line chart that they didn't configure. When they click on these circles, they see an explanation panel.

What feature is this?

**A.** Custom conditional formatting applied by another user  
**B.** Anomaly Detection — automatically identifying unusual data points  
**C.** Reference lines configured in the Analytics pane  
**D.** Error bars applied to the line chart  

**✅ Correct Answer: B**

> **Giải thích**: Đây là **Anomaly Detection** (Phát hiện bất thường):
>
> - Power BI tự động phát hiện các điểm bất thường trên time-series
> - Hiển thị bằng các **colored circles** (thường đỏ = anomaly rõ ràng, cam = possible)
> - Click vào circle → Xem **Anomaly explanation** panel giải thích tại sao điểm đó bất thường và dimension nào đóng góp
>
> Để bật: `Analytics pane → Find anomalies → Sensitivity: [1-99]`
>
> Đây là tính năng tự động, không cần người dùng cấu hình thủ công.

---

### Question 20

You want to analyze how revenue is distributed by geographic region on a visual that colors countries differently based on their revenue value (darker = higher revenue).

Which visual type is MOST appropriate?

**A.** Scatter Chart with Country on the Legend  
**B.** Map (Bubble Map)  
**C.** Filled Map (Choropleth Map)  
**D.** Bar Chart sorted by Country  

**✅ Correct Answer: C**

> **Giải thích**: **Filled Map** (còn gọi là Choropleth Map) tô màu các vùng địa lý dựa trên giá trị — màu đậm hơn = giá trị cao hơn:
>
> ```
> Visualization: Filled Map →
> Location: [Country] (Data Category: Country or Region)
> Color saturation: [Total Revenue]
> ```
>
> **Map/Bubble Map (B)**: Hiển thị bubbles tại location, kích thước bubble = value — không tô màu vùng.  
> Choropleth phù hợp nhất khi muốn hiển thị **density/intensity** theo khu vực địa lý.

---

### Question 21

You need to allow end users of your report to modify the visual type of certain charts (e.g., switch from bar chart to line chart) based on their preference, without you creating multiple versions of the report.

What feature should you enable?

**A.** Edit Interactions  
**B.** Report Personalization  
**C.** Mobile Layout  
**D.** Drillthrough  

**✅ Correct Answer: B**

> **Giải thích**: **Report Personalization** cho phép end-users tự customize visuals:
>
> ```
> File → Options → Report settings →
> Allow report readers to change visuals in this report = ON
> ```
>
> Users có thể:
> - Thay đổi loại visual (bar → line)
> - Thêm/bỏ fields
> - Sort và filter
> - Lưu thay đổi thành **Personal bookmark** (chỉ họ thấy, không ảnh hưởng report gốc)
>
> Edit Interactions (A): Kiểm soát cross-filtering giữa visuals, không cho user thay đổi visual type.

---

### Question 22

You have a report with 5 visuals on a page. Performance Analyzer shows that one KPI card visual has a DAX query time of 8,000ms. Upon investigation, you find the KPI measure uses nested CALCULATE with FILTER() iterating over a 50-million-row fact table.

What is the MOST effective fix?

**A.** Replace the KPI card with a Table visual  
**B.** Replace `FILTER(FactSales, FactSales[Amount] > 10000)` with a direct filter predicate `FactSales[Amount] > 10000`  
**C.** Add the report to a Premium workspace  
**D.** Reduce the page refresh interval  

**✅ Correct Answer: B**

> **Giải thích**: **FILTER() iterating over large tables** là một trong những nguyên nhân phổ biến nhất gây DAX measure chậm:
>
> ```dax
> -- Chậm (table iteration trên 50M rows):
> CALCULATE([Revenue], FILTER(FactSales, FactSales[Amount] > 10000))
>
> -- Nhanh hơn nhiều (direct predicate — VertiPaq optimize được):
> CALCULATE([Revenue], FactSales[Amount] > 10000)
> ```
>
> Direct predicate cho phép VertiPaq engine dùng column encoding để filter hiệu quả, không cần scan từng row.
>
> A, D không giải quyết vấn đề DAX performance.  
> C (Premium) cải thiện capacity nhưng không fix bad DAX code.

---

# 5. CHEAT SHEET TỔNG HỢP NHANH

## 🔵 Chọn Visual — Quick Reference

| Cần hiển thị | Visual |
|-------------|--------|
| Trend theo thời gian | **Line Chart** |
| So sánh categories | **Bar/Column Chart** |
| Tỷ lệ / phần trăm | **Pie / Donut Chart** |
| Phân tích địa lý (bubble) | **Map** |
| Phân tích địa lý (màu vùng) | **Filled Map (Choropleth)** |
| KPI vs target | **Gauge / KPI Visual** |
| Phân rã metric theo hierarchies | **Decomposition Tree** |
| Đóng góp vào tổng | **Waterfall Chart** |
| Yếu tố ảnh hưởng | **Key Influencers** |
| Detail data | **Table / Matrix** |
| Correlation 2 biến | **Scatter Chart** |
| Phân cấp / treemap | **Treemap** |
| Xếp hạng thay đổi | **Ribbon Chart** |

## 🔵 Report Types

| | Power BI Report | Paginated Report |
|-|----------------|-----------------|
| **Mục đích** | Interactive exploration | Pixel-perfect printing |
| **Format xuất** | PDF (basic) | PDF, Excel, Word, CSV |
| **Layout** | Flexible | Fixed, precise |
| **Phù hợp** | Dashboard, analytics | Invoice, statement, list |
| **Tạo bằng** | Power BI Desktop | Report Builder |

## 🔵 Filters & Slicers

| Loại | Phạm vi | User thấy? |
|------|---------|-----------|
| Visual filter | 1 visual | ❌ |
| Page filter | 1 page | ❌ |
| Report filter | Tất cả pages | ❌ |
| Slicer | 1 page (hoặc sync) | ✅ |
| Drillthrough filter | Drillthrough page | ❌ |

## 🔵 Interactions

| | Filter | Highlight | None |
|-|--------|-----------|------|
| Kết quả | Lọc bỏ data không liên quan | Dim data không liên quan, giữ tất cả | Không tác động |

## 🔵 Bookmarks

| Use case | Cách làm |
|---------|---------|
| Toggle Chart/Table | 2 bookmarks + 2 buttons + ẩn/hiện objects |
| Storytelling | Multiple bookmarks + Bookmark Navigator |
| Reset filters | Bookmark với state gốc + Reset button |
| Navigation | Bookmark + Button Action |

## 🔵 Drillthrough vs Drill Down

| | Drillthrough | Drill Down |
|-|-------------|------------|
| **Cách trigger** | Right-click → Drillthrough | Click expand icon hoặc hierarchy icon |
| **Kết quả** | Navigate sang **page khác** | Expand hierarchy **trong cùng visual** |
| **Setup** | Cần configure drillthrough page | Tự động với hierarchy |

## 🔵 AI & Analytics Features

| Feature | Dùng khi | Nơi tìm |
|---------|---------|---------|
| **Analyze (Explain)** | Giải thích spike/drop | Right-click data point → Analyze |
| **Anomaly Detection** | Tìm điểm bất thường tự động | Analytics pane → Find anomalies |
| **Forecasting** | Dự báo tương lai | Analytics pane → Forecast |
| **Trend line** | Đường xu hướng | Analytics pane → Trend line |
| **Key Influencers** | Tìm yếu tố ảnh hưởng | Visualization: Key Influencers |
| **Decomposition Tree** | Khám phá phân rã metric | Visualization: Decomposition Tree |
| **Q&A** | Câu hỏi ngôn ngữ tự nhiên | Visualization: Q&A |
| **Clustering** | Phân cụm tự động | Scatter Chart → Analytics → Clusters |
| **Binning/Grouping** | Chia khoảng giá trị | Right-click field → New group → Bin |

## 🔵 Copilot — Điều kiện cần

- ✅ Paid Fabric capacity **F2+** hoặc Power BI Premium **P1+**
- ✅ Tenant setting được bật, capacity ở region hỗ trợ
- ✅ Pro/PPU đơn lẻ không đủ nếu không có capacity hỗ trợ
- ✅ Tên tables/columns/measures rõ ràng, có nghĩa

## 🔵 Accessibility Checklist

| Mục | Cách làm |
|-----|---------|
| Alt text | Format → General → Alt Text (có thể dynamic bằng DAX) |
| Tab order | View → Selection → Tab Order |
| Keyboard nav | Built-in — Tab, Enter, Arrow keys |
| High contrast | Tự động (Windows HiContrast) |
| Screen reader | Alt text + Tab order cần cấu hình |
| Color blind | Không dùng màu là yếu tố DUY NHẤT để phân biệt |

## 🔵 Automatic Page Refresh

| Loại | Yêu cầu | Mô tả |
|------|---------|-------|
| Fixed interval | DirectQuery/Direct Lake và một số live/composite scenarios | Shared: minimum 30 phút; dedicated: theo admin |
| Change detection | Dedicated capacity/PPU | Refresh khi measure phát hiện thay đổi |
| Scheduled refresh | Import mode | Refresh semantic model, không phải active report page |

## 🔵 Sync Slicers Matrix

| Setting | Slicer ảnh hưởng page? | Slicer hiện trên page? |
|---------|------------------------|------------------------|
| Sync ✅, Visible ✅ | ✅ Có | ✅ Có |
| Sync ✅, Visible ❌ | ✅ Có | ❌ Không |
| Sync ❌, Visible ❌ | ❌ Không | ❌ Không |

---

*📌 Tài liệu được tổng hợp cho kỳ thi PL-300 — Microsoft Power BI Data Analyst Associate*  
*📌 Phần 3: Visualize and Analyze the Data (25–30%)*  
*📌 Hiệu chỉnh theo PL-300 skills measured 20/04/2026 và Microsoft Learn đến 03/08/2026*  
*📌 Tạo bởi Antigravity AI Study Guide System*
