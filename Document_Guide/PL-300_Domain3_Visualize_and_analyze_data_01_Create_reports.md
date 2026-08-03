# PL-300 Domain 3 - Visualize and analyze the data - 01 - Create reports

> **Domain:** Visualize and analyze the data (25-30%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.


## Objective chính thức được bao phủ

- Chọn, format và configure visual phù hợp.
- Tạo narrative visual; tạo/suggest report page bằng Copilot.
- Áp dụng theme, conditional formatting, slicing và filtering.
- Configure report page; nhận diện khi cần paginated report.
- Tạo visual calculations bằng DAX.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Visualizations in Power BI](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-types-for-reports-and-q-and-a)
- [Create and edit reports with Copilot](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-create-reports)
- [Enable Fabric Copilot for Power BI - capacity và tenant settings](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-enable-power-bi)
- [Copilot narrative visual](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-create-narrative)
- [Visual calculations](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-visual-calculations-overview)
- [When to use paginated reports](https://learn.microsoft.com/en-us/power-bi/guidance/report-paginated-or-power-bi)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

## Cập nhật Copilot tháng 07/2026

Copilot pane hiện có thể **tạo và chỉnh sửa** report page bằng natural-language prompt: thêm visual vào page hiện có, đổi visual type/fields, xóa visual và dùng undo/redo cho thay đổi gần đây. Blueprint PL-300 hiện hành nhấn mạnh tạo page mới, suggest content và narrative; nhưng scenario có thể dùng capability liên quan để kiểm tra bạn có hiểu điều kiện/limitation hay không.

Các limitation cần nhớ: kết quả AI phải được kiểm tra; Q&A feature switch của model có thể cần bật; report creation không hỗ trợ mọi semantic model scenario; custom visuals và một số formatting/complex visual changes có giới hạn. Copilot không sửa được một data model thiết kế kém và không vượt qua permission/RLS.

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
- Tổ chức có **paid Fabric capacity F2+**, **Power BI Premium capacity P1+**, hoặc **Fabric Copilot capacity** cho trải nghiệm hỗ trợ
- Copilot/Azure OpenAI được bật theo effective tenant/capacity settings; standalone experience có tenant-level requirement riêng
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

- ✅ Paid Fabric capacity **F2+**, Power BI Premium capacity **P1+**, hoặc Fabric Copilot capacity cho trải nghiệm hỗ trợ
- ✅ Copilot được bật theo effective tenant/capacity settings và capacity ở region được hỗ trợ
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
| **Data source** | Import/DirectQuery/Direct Lake | Power BI semantic model, SQL/warehouse và các nguồn được Report Builder hỗ trợ |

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
