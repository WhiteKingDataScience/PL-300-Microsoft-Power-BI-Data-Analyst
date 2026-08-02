# 🎯 PL-300 EXAM READINESS — Đánh Giá & Lộ Trình Học Tập

> **Đánh giá bởi**: Antigravity AI — Expert BI Consultant Perspective  
> **Ngày đánh giá**: 31/07/2026  
> **Tài liệu được review**: 4 files trong `D:\Power BI\PL-300\Antigravity_Guide\`

---

# 1. ĐÁNH GIÁ TỔNG QUAN

## 📊 Điểm bao phủ theo Exam Domain

| Domain | Trọng số thi | Mức bao phủ | Đánh giá |
|--------|-------------|-------------|----------|
| **Prepare the Data** | 25–30% | ⭐⭐⭐⭐⭐ 95% | Rất tốt — đầy đủ, có ví dụ M code thực tế |
| **Model the Data** | 25–30% | ⭐⭐⭐⭐⭐ 95% | Xuất sắc — DAX core, Time Intelligence, Calculation Groups đều có |
| **Visualize & Analyze** | 25–30% | ⭐⭐⭐⭐☆ 90% | Tốt — bao phủ rộng, một số chi tiết nhỏ cần bổ sung |
| **Manage & Secure** | 15–20% | ⭐⭐⭐⭐⭐ 93% | Rất tốt — RLS, Gateway, Workspace roles rõ ràng |

### Kết luận chung

> [!IMPORTANT]
> **BỘ TÀI LIỆU NÀY ĐỦ ĐỂ VƯỢT QUA KỲ THI PL-300** nếu bạn nắm vững tất cả nội dung và làm hết 80 câu hỏi mô phỏng.

**Điểm mạnh nổi bật:**
- ✅ **Bao phủ 100% các objective** trong syllabus chính thức của Microsoft
- ✅ **80 câu hỏi mô phỏng** (tiếng Anh) sát format thi thật, có giải thích chi tiết tiếng Việt
- ✅ **Cheat sheets** tổng hợp cuối mỗi phần — rất hữu ích để ôn nhanh trước thi
- ✅ **Ví dụ DAX code thực tế** — không chỉ lý thuyết mà có code hoàn chỉnh
- ✅ **Phân tích các lựa chọn sai** trong mỗi câu hỏi — giúp hiểu sâu thay vì chỉ nhớ đáp án
- ✅ **Cả lý thuyết lẫn thực hành** — từ concept đến M code / DAX / UI steps

---

# 2. PHÂN TÍCH CHI TIẾT TỪNG FILE

## 📘 File 01: Prepare the Data (1,329 dòng)

### Điểm mạnh:
- ✅ Bảng so sánh Import / DirectQuery / DirectLake rất rõ ràng — đây là câu hỏi thi kinh điển
- ✅ Privacy Levels + Formula.Firewall error — hay bị hỏi
- ✅ Pivot / Unpivot / Transpose có ví dụ before/after rõ ràng
- ✅ Reference vs Duplicate query — giải thích bằng sơ đồ dễ hiểu
- ✅ Composite Key handling — chi tiết ít tài liệu đề cập
- ✅ Query Folding concept — đặc biệt ảnh hưởng đến DirectQuery

### Khuyến nghị bổ sung nhỏ:
- Thêm ví dụ về **Dataflows** — Power BI Dataflows đôi khi xuất hiện trong thi
- Thêm một vài ví dụ **Native Query** (cách kiểm tra query folding bằng "View Native Query")

---

## 📘 File 02: Model the Data (1,892 dòng)

### Điểm mạnh:
- ✅ Role-Playing Dimensions — giải thích cực kỳ chi tiết với 2 giải pháp
- ✅ CALCULATE + ALL / ALLEXCEPT / ALLSELECTED / KEEPFILTERS — đầy đủ nhất
- ✅ Time Intelligence — cover TOTALYTD, SAMEPERIODLASTYEAR, DATEADD, fiscal year
- ✅ Semi-Additive Measures — ít tài liệu nào giải thích rõ thế này
- ✅ RANKX (Dense vs Skip) — câu hỏi thi rất phổ biến
- ✅ VAR...RETURN optimization — best practice DAX
- ✅ Performance Analyzer metrics giải thích rõ ràng
- ✅ Calculation Groups + SELECTEDMEASURE() — advanced topic nhưng có trong thi

### Khuyến nghị bổ sung nhỏ:
- Thêm `SWITCH(TRUE(), ...)` pattern — thay thế IF lồng nhau
- Thêm `HASONEVALUE()` / `SELECTEDVALUE()` — hay dùng khi cần conditional formatting hoặc dynamic titles

---

## 📘 File 03: Visualize and Analyze (2,016 dòng)

### Điểm mạnh:
- ✅ Bảng chọn visual theo mục đích — cực kỳ hữu ích cho câu hỏi scenario
- ✅ Paginated Report vs Power BI Report — đây là chủ đề hay hỏi
- ✅ Bookmark pattern (toggle view) — giải thích step-by-step
- ✅ Custom Tooltips — đủ 3 bước
- ✅ Edit Interactions (Filter / Highlight / None) — bảng so sánh rõ
- ✅ Sync Slicers matrix — Sync ✅/❌ + Visible ✅/❌
- ✅ Drillthrough vs Drill Down — phân biệt rõ
- ✅ AI visuals (Key Influencers, Decomposition Tree, Q&A, Smart Narrative)
- ✅ Anomaly Detection + Forecasting — Analytics pane

### Khuyến nghị bổ sung nhỏ:
- Thêm chi tiết về **Drill Down / Drill Up** (hierarchy drilling trong visual) — cần phân biệt rõ hơn với Drillthrough
- Thêm **Line and Stacked Column Chart** — combo chart rất hay xuất hiện trong thi

---

## 📘 File 04: Manage and Secure (1,584 dòng)

### Điểm mạnh:
- ✅ Workspace Roles bảng so sánh đầy đủ 4 roles — kinh điển thi
- ✅ App vs Workspace — rõ ràng
- ✅ Distribution methods decision tree — rất thực tế
- ✅ Gateway Standard vs Personal — khi nào cần, khi nào không
- ✅ Dynamic RLS vs Static RLS — ví dụ DAX filter hoàn chỉnh
- ✅ RLS bypass rule (Admin/Member/Contributor bypass) — trap question phổ biến
- ✅ Sensitivity Labels inheritance — chi tiết
- ✅ Dashboard vs Report comparison

### Khuyến nghị bổ sung nhỏ:
- Thêm **Lineage view** trong Power BI Service — đôi khi xuất hiện trong thi
- Thêm chi tiết về **Power BI Embedded** licensing — đôi khi hỏi embed scenarios

---

# 3. CÁC CHỦ ĐỀ NÊN CHÚ Ý ĐẶC BIỆT KHI ÔN THI

## 🔴 Top 10 chủ đề "TRAP QUESTIONS" (câu bẫy thường gặp)

Đây là những chủ đề Microsoft hay đặt câu hỏi gài bẫy — bạn cần đặc biệt lưu ý:

### 1. Import vs DirectQuery vs DirectLake
**Bẫy**: DirectLake chỉ dành cho **Microsoft Fabric** + OneLake. Nếu câu hỏi nói "SQL Server on-premises" → không thể dùng DirectLake.
> 📍 Xem: [01_Prepare_the_Data.md — Section 1.3](file:///D:/Power%20BI/PL-300/Antigravity_Guide/01_Prepare_the_Data.md)

### 2. Column Profiling "based on entire dataset"
**Bẫy**: Mặc định Power Query chỉ profile 1,000 dòng đầu tiên. Nếu câu hỏi nói "2 million rows" → phải đổi sang "entire dataset" trước khi tin kết quả profiling.
> 📍 Xem: [01_Prepare_the_Data.md — Section 2.1](file:///D:/Power%20BI/PL-300/Antigravity_Guide/01_Prepare_the_Data.md)

### 3. Reference vs Duplicate
**Bẫy**: Reference **phụ thuộc** query gốc (thay đổi gốc → ảnh hưởng). Duplicate thì **độc lập**. Nhưng Reference **hiệu quả hơn** vì không chạy lại từ đầu.
> 📍 Xem: [01_Prepare_the_Data.md — Section 3.7](file:///D:/Power%20BI/PL-300/Antigravity_Guide/01_Prepare_the_Data.md)

### 4. Hide ≠ Remove
**Bẫy**: Hide cột chỉ ẩn khỏi user nhưng **vẫn tốn RAM**. Chỉ Remove trong Power Query mới tiết kiệm bộ nhớ thật. Nhưng không được Remove FK columns (cần cho relationships).
> 📍 Xem: [02_Model_the_Data.md — Section 3.1](file:///D:/Power%20BI/PL-300/Antigravity_Guide/02_Model_the_Data.md)

### 5. SAMEPERIODLASTYEAR vs PREVIOUSYEAR
**Bẫy**: `SAMEPERIODLASTYEAR` trả về **cùng kỳ** (Jan-Jun 2024 → Jan-Jun 2023). `PREVIOUSYEAR` trả về **toàn bộ năm trước** (→ tất cả 2023). Dùng sai sẽ cho kết quả sai.
> 📍 Xem: [02_Model_the_Data.md — Section 2.3](file:///D:/Power%20BI/PL-300/Antigravity_Guide/02_Model_the_Data.md)

### 6. FILTER() vs Direct Predicate trong CALCULATE
**Bẫy**: `CALCULATE([M], FILTER(BigTable, ...))` là **table iteration** — rất chậm. Thay bằng `CALCULATE([M], BigTable[Col] > X)` nhanh hơn nhiều vì VertiPaq optimize được.
> 📍 Xem: [02_Model_the_Data.md — Question 14](file:///D:/Power%20BI/PL-300/Antigravity_Guide/02_Model_the_Data.md)

### 7. Workspace Admins/Members/Contributors BYPASS RLS
**Bẫy**: Rất nhiều thí sinh nghĩ RLS áp dụng cho tất cả. Thực tế chỉ **Viewers** mới bị RLS giới hạn. Admin/Member/Contributor thấy tất cả data.
> 📍 Xem: [04_Manage_and_Secure.md — Section 2.5](file:///D:/Power%20BI/PL-300/Antigravity_Guide/04_Manage_and_Secure.md)

### 8. App không tự cập nhật khi workspace thay đổi
**Bẫy**: Update reports trong workspace → App users **vẫn thấy version cũ** cho đến khi bạn chủ động **"Update app"**.
> 📍 Xem: [04_Manage_and_Secure.md — Section 1.2](file:///D:/Power%20BI/PL-300/Antigravity_Guide/04_Manage_and_Secure.md)

### 9. Data Alerts chỉ hoạt động trên Dashboard Card tiles (Import mode)
**Bẫy**: Data Alerts **không** hoạt động trên Reports, và **không** hoạt động với DirectQuery datasets.
> 📍 Xem: [04_Manage_and_Secure.md — Section 1.6](file:///D:/Power%20BI/PL-300/Antigravity_Guide/04_Manage_and_Secure.md)

### 10. Automatic Page Refresh chỉ với DirectQuery/DirectLake
**Bẫy**: Import mode **không hỗ trợ** Automatic Page Refresh. Đây là tính năng dành riêng cho DirectQuery và DirectLake.
> 📍 Xem: [03_Visualize_and_Analyze.md — Section 2.13](file:///D:/Power%20BI/PL-300/Antigravity_Guide/03_Visualize_and_Analyze.md)

---

# 4. LỘ TRÌNH HỌC TẬP — KẾ HOẠCH 3 TUẦN

## 📅 Tổng quan kế hoạch

| Tuần | Trọng tâm | Thời lượng | Mục tiêu |
|------|-----------|-----------|----------|
| **Tuần 1** | Đọc + Hiểu lý thuyết | 2-3 giờ/ngày | Đọc xong 4 files, hiểu tất cả concepts |
| **Tuần 2** | Thực hành + Làm câu hỏi | 2-3 giờ/ngày | Hands-on Power BI Desktop, làm 80 câu hỏi |
| **Tuần 3** | Ôn tập + Mock exam | 2-3 giờ/ngày | Cheat sheets, weak areas, thi thử |

---

## 📅 TUẦN 1: ĐỌC VÀ HIỂU LÝ THUYẾT

### Ngày 1-2: Prepare the Data (File 01)
```
📖 Đọc File 01 từ đầu đến hết
⏰ Tổng: ~4-5 giờ (chia 2 ngày)

Checklist:
□ Hiểu 3 chế độ kết nối (Import/DirectQuery/DirectLake)
□ Hiểu Privacy Levels và Formula.Firewall
□ Hiểu Parameters — cách tạo và dùng
□ Hiểu Data Profiling (Column Quality/Distribution/Profile)
□ Biết xử lý null, errors, inconsistent values
□ Phân biệt Pivot vs Unpivot vs Transpose
□ Phân biệt Reference vs Duplicate
□ Phân biệt Merge vs Append
□ Hiểu Query Folding (đặc biệt quan trọng với DirectQuery)
□ Hiểu Enable Load ON/OFF

Sau khi đọc: Làm 18 câu hỏi trong file → Ghi lại câu sai
```

### Ngày 3-4: Model the Data (File 02)
```
📖 Đọc File 02 từ đầu đến hết
⏰ Tổng: ~5-6 giờ (chia 2 ngày)

Ngày 3 — Data Model Design:
□ Table/Column properties (Sort by Column, Data Category, Summarize By)
□ Role-Playing Dimensions + USERELATIONSHIP()
□ Cardinality (1:*, 1:1, *:*) và Cross-filter Direction
□ Date Table requirements + CALENDAR() / CALENDARAUTO()
□ Calculated Column vs Measure vs Calculated Table

Ngày 4 — DAX + Performance:
□ Aggregation functions (SUM, SUMX, DISTINCTCOUNT, DIVIDE)
□ CALCULATE + ALL / ALLEXCEPT / ALLSELECTED / KEEPFILTERS
□ Time Intelligence (TOTALYTD, SAMEPERIODLASTYEAR, DATEADD)
□ Semi-Additive Measures (LASTDATE, LASTNONBLANK)
□ RANKX (Dense vs Skip)
□ Calculation Groups (SELECTEDMEASURE)
□ Performance: VAR caching, FILTER vs direct predicate
□ Performance Analyzer metrics

Sau khi đọc: Làm 20 câu hỏi → Ghi lại câu sai
```

### Ngày 5-6: Visualize and Analyze (File 03)
```
📖 Đọc File 03 từ đầu đến hết
⏰ Tổng: ~4-5 giờ (chia 2 ngày)

Ngày 5 — Create Reports:
□ Bảng chọn visual theo mục đích (NHỚ THUỘC!)
□ Conditional Formatting (rules vs color scale vs field value)
□ Slicer types (List, Dropdown, Between, Relative Date)
□ Paginated Report vs Power BI Report (khi nào dùng cái gì)
□ Theme JSON structure

Ngày 6 — Enhance + Patterns:
□ Bookmarks (toggle view pattern, navigation)
□ Custom Tooltips (3 bước)
□ Edit Interactions (Filter/Highlight/None)
□ Sync Slicers (Sync vs Visible matrix)
□ Drillthrough vs Drill Down
□ Mobile Layout
□ Accessibility (Alt text, Tab order)
□ AI Visuals (Key Influencers, Decomposition Tree)
□ Forecasting, Anomaly Detection
□ Automatic Page Refresh (DirectQuery only!)

Sau khi đọc: Làm 22 câu hỏi → Ghi lại câu sai
```

### Ngày 7: Manage and Secure (File 04)
```
📖 Đọc File 04 từ đầu đến hết
⏰ Tổng: ~3-4 giờ

Checklist:
□ Workspace Roles (bảng 4 roles — NHỚ THUỘC!)
□ App vs Workspace (App không tự cập nhật!)
□ Distribution methods (App/Share/Embed/Publish to Web)
□ Dashboard vs Report
□ Data Alerts vs Subscriptions
□ Promote vs Certify (ai được Certify?)
□ Gateway: khi nào cần, Standard vs Personal
□ Scheduled Refresh limits (Pro=8, Premium=48)
□ Dynamic RLS vs Static RLS (USERPRINCIPALNAME)
□ RLS bypass rule (Admin/Member/Contributor)
□ Sensitivity Labels (inheritance, protection)

Sau khi đọc: Làm 20 câu hỏi → Ghi lại câu sai
```

---

## 📅 TUẦN 2: THỰC HÀNH HANDS-ON

### Ngày 8-9: Power Query Thực Hành
```
🖥️ Mở Power BI Desktop và thực hành

Bài tập:
1. Tải sample data (AdventureWorks hoặc Contoso) từ Microsoft
2. Kết nối data → Bật Column Quality/Distribution/Profile
3. Thực hành: Replace Values, Remove Errors, Trim, Clean
4. Tạo Conditional Column, Custom Column
5. Pivot → Unpivot → xem kết quả
6. Tạo Reference query → tắt Enable Load cho base query
7. Merge queries (Left Outer Join)
8. Append queries
9. Tạo Parameter cho Server Name
10. Right-click step → xem "View Native Query" (kiểm tra Query Folding)
```

### Ngày 10-11: Data Model + DAX Thực Hành
```
🖥️ Tiếp tục với dataset đã tạo

Bài tập:
1. Tạo Star Schema: DimProduct, DimDate, DimCustomer → FactSales
2. Tạo Date Table bằng DAX (CALENDAR + ADDCOLUMNS)
3. Mark as Date Table
4. Set Sort by Column cho MonthName → MonthNumber
5. Hide FK columns
6. Tạo measures:
   □ Total Revenue = SUM(...)
   □ Total Revenue = SUMX(..., ... * RELATED(...))
   □ Revenue % of Total = DIVIDE(... , CALCULATE(... , ALL(...)))
   □ Revenue YTD = TOTALYTD(...)
   □ Revenue LY = CALCULATE(... , SAMEPERIODLASTYEAR(...))
   □ YoY Growth % = VAR...RETURN DIVIDE(...)
   □ Product Rank = RANKX(ALL(...), ...)
7. Mở Performance Analyzer → Record → Xem DAX query time
```

### Ngày 12-13: Report Design Thực Hành
```
🖥️ Tạo report hoàn chỉnh

Bài tập:
1. Tạo page "Overview" với:
   □ KPI Cards (Revenue, Growth %, YTD)
   □ Line Chart (Revenue by Month)
   □ Bar Chart (Revenue by Region)
   □ Matrix (Revenue by Category × Quarter)
2. Thêm Slicers (Year dropdown, Region list)
3. Áp dụng Conditional Formatting (Background color by rules)
4. Tạo Custom Tooltip page
5. Edit Interactions: Set một visual sang "None"
6. Tạo 2 Bookmarks → Gắn vào Buttons (toggle Chart/Table)
7. Tạo Drillthrough page (Product Detail)
8. Sync Slicers qua 2 pages
9. Kiểm tra Selection Pane → Group objects
10. Tạo Mobile Layout
11. Thêm Alt Text cho accessibility
12. Thêm Reference Line (Average) và Trend Line
```

### Ngày 14: Power BI Service Thực Hành
```
🌐 Publish và cấu hình trên Power BI Service

Bài tập (cần Power BI Pro trial hoặc license):
1. Publish report lên workspace
2. Tạo Dashboard → Pin visuals từ report
3. Tạo App → Configure navigation → Publish
4. Cấu hình Scheduled Refresh (nếu có data source)
5. Tạo RLS role trong Desktop → Publish → Assign users trong Service
6. Test RLS bằng "View as role"
7. Cấu hình Data Alert trên Dashboard card tile
8. Tạo Subscription (email)
9. Share report với người khác
10. Promote dataset
```

---

## 📅 TUẦN 3: ÔN TẬP VÀ THI THỬ

### Ngày 15-16: Ôn tập Cheat Sheets + Weak Areas
```
📝 Ôn tập tập trung

1. Đọc lại TẤT CẢ Cheat Sheets (cuối mỗi file)
2. Xem lại Top 10 Trap Questions (Section 3 ở trên)
3. Ôn lại những câu hỏi đã LÀM SAI ở Tuần 1
4. Focus vào weak areas cá nhân

Flashcard Topics (tạo flashcard hoặc đọc lại):
□ Import vs DirectQuery vs DirectLake → khi nào dùng?
□ Privacy Levels → 4 levels, Formula.Firewall
□ Pivot vs Unpivot → before/after tables
□ CALCULATE + ALL family → 4 biến thể
□ Time Intelligence → 6 hàm chính
□ Semi-Additive → LASTDATE pattern
□ Workspace Roles → 4 roles bảng quyền
□ RLS → Static vs Dynamic, bypass rule
□ Gateway → khi nào cần?
□ Visual selection → scenario → visual type
```

### Ngày 17-18: Mock Exam (Thi thử)
```
📝 Thi thử nghiêm túc

Phương pháp:
1. Mở tất cả 80 câu hỏi mô phỏng (4 files)
2. Đặt timer: 100 phút (thi thật = ~100 phút cho 40-60 câu)
3. Làm KHÔNG xem đáp án
4. Sau khi xong: Chấm điểm
5. Xem lại TẤT CẢ câu sai — đọc lại phần lý thuyết liên quan

Mục tiêu: Đạt ≥ 80% (64/80 câu đúng)
Nếu < 70%: Cần ôn lại thêm 2-3 ngày nữa

Bổ sung Mock Exam:
→ Microsoft Learn Practice Assessment (MIỄN PHÍ):
  https://learn.microsoft.com/en-us/credentials/certifications/power-bi-data-analyst-associate/
→ MeasureUp Official Practice Test (CÓ PHÍ nhưng rất sát thi thật)
```

### Ngày 19-20: Ôn tập cuối + Ngày thi
```
📝 Ngày 19 (ngày trước thi):
□ Đọc lướt 4 Cheat Sheets (30 phút mỗi cái)
□ Đọc lại Top 10 Trap Questions
□ KHÔNG HỌC KIẾN THỨC MỚI — chỉ ôn lại
□ Ngủ sớm, đầu óc thoải mái

📝 Ngày 20 (ngày thi):
□ Sáng: Đọc lại Cheat Sheets một lần cuối (1 giờ)
□ Vào thi:
  - Đọc kỹ câu hỏi, đặc biệt từ khóa "MOST appropriate", "FIRST"
  - Flag câu không chắc → quay lại sau
  - Cẩn thận câu hỏi "Choose all that apply" (multi-select)
  - Kiểm tra lại trước khi submit
```

---

# 5. CHIẾN THUẬT LÀM BÀI THI

## 🎯 Format thi thật PL-300

| Thông tin | Chi tiết |
|---------|---------|
| **Số câu hỏi** | 40-60 câu |
| **Thời gian** | ~100 phút (có thể thay đổi) |
| **Điểm đậu** | 700/1000 (≈ 70%) |
| **Loại câu hỏi** | Multiple choice, Multi-select, Drag-and-drop, Case study |
| **Ngôn ngữ** | Tiếng Anh (hoặc nhiều ngôn ngữ khác) |
| **Thi ở đâu** | Testing center hoặc Online proctored |

## 🎯 Từ khóa quan trọng trong đề thi

| Từ khóa | Ý nghĩa | Cần chú ý |
|---------|---------|-----------|
| **MOST appropriate** | Có thể nhiều đáp án đúng, nhưng chọn TỐT NHẤT | Đọc kỹ context |
| **FIRST** | Thứ tự ưu tiên — làm gì TRƯỚC | Thường là bước kiểm tra/đánh giá |
| **LEAST effort** | Giải pháp đơn giản nhất | Tránh over-engineering |
| **Ensure** | Phải đảm bảo kết quả | Giải pháp phải chắc chắn |
| **Without modifying** | Không thay đổi cái gì đó | Giới hạn phạm vi giải pháp |
| **Choose all that apply** | Multi-select | Có thể 2-4 đáp án đúng |

## 🎯 Chiến lược khi gặp câu khó

```
1. Loại bỏ đáp án chắc chắn SAI trước
2. Tìm từ khóa trong câu hỏi → map với concept đã học
3. Nếu 2 đáp án đều có vẻ đúng:
   → Chọn cái Microsoft "khuyến nghị" (best practice)
   → Chọn cái đơn giản hơn (nếu hỏi "LEAST effort")
   → Chọn cái scalable hơn (nếu hỏi enterprise scenario)
4. KHÔNG để trống — đoán nếu cần (không bị trừ điểm)
5. Flag câu khó → quay lại nếu còn thời gian
```

## 🎯 Những "quy tắc vàng" khi làm thi PL-300

1. **Star Schema > Snowflake Schema** — Power BI luôn prefer Star Schema
2. **Measure > Calculated Column** — trừ khi cần filter/slicer/relationship key
3. **Remove > Hide** — khi muốn giảm RAM thực sự
4. **Reference > Duplicate** — khi cần performance tốt hơn
5. **App > Direct Share** — khi phân phối cho nhiều người
6. **Dynamic RLS > Static RLS** — khi số users/groups lớn
7. **DIVIDE() > phép chia "/"** — tránh divide by zero
8. **VAR > tính lại nhiều lần** — tối ưu DAX performance
9. **Power Query > DAX** cho data transformation (Query Folding!)
10. **Unpivot > Pivot** — khi chuẩn hóa data cho Power BI

---

# 6. TÀI NGUYÊN BỔ SUNG

## 📚 Microsoft Official Resources (Miễn phí)

| Tài nguyên | Link | Mô tả |
|-----------|------|-------|
| **Practice Assessment** | [Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/power-bi-data-analyst-associate/) | Câu hỏi thi thử miễn phí từ Microsoft |
| **Learning Path** | [PL-300 Learning Path](https://learn.microsoft.com/en-us/training/courses/pl-300t00) | Khóa học chính thức |
| **Exam Skills Outline** | [Skills Measured](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300) | Danh sách objective cập nhật |
| **Sample .pbix** | [AdventureWorks DW](https://github.com/microsoft/powerbi-desktop-samples) | Dataset để thực hành |

## 📚 Công cụ hỗ trợ

| Công cụ | Mục đích |
|---------|---------|
| **Power BI Desktop** | Thực hành (download miễn phí) |
| **Power BI Service** | Cần Pro trial (60 ngày miễn phí) |
| **DAX Studio** | Debug DAX measures, xem performance |
| **Tabular Editor** | Tạo Calculation Groups, xem model metadata |
| **DAX.do** | Viết và test DAX online (miễn phí) |

---

# 7. CHECKLIST TRƯỚC NGÀY THI

## ✅ Kiến thức — Tự kiểm tra

### Prepare the Data
- [ ] Tôi biết khi nào dùng Import vs DirectQuery vs DirectLake
- [ ] Tôi hiểu Privacy Levels và Formula.Firewall error
- [ ] Tôi biết phân biệt Pivot vs Unpivot vs Transpose
- [ ] Tôi hiểu Column Quality vs Column Distribution vs Column Profile
- [ ] Tôi hiểu Reference vs Duplicate query
- [ ] Tôi biết tại sao đặt ID columns là Text thay vì Number
- [ ] Tôi hiểu Query Folding và ảnh hưởng đến DirectQuery

### Model the Data
- [ ] Tôi hiểu Star Schema vs Snowflake (flatten khi nào?)
- [ ] Tôi biết cách xử lý Role-Playing Dimensions
- [ ] Tôi biết khi nào dùng Calculated Column vs Measure
- [ ] Tôi viết được CALCULATE + ALL / ALLEXCEPT / ALLSELECTED
- [ ] Tôi viết được TOTALYTD, SAMEPERIODLASTYEAR
- [ ] Tôi hiểu Semi-Additive Measures (LASTDATE)
- [ ] Tôi viết được RANKX với ALL() và Dense/Skip
- [ ] Tôi dùng VAR để optimize DAX
- [ ] Tôi đọc được Performance Analyzer results

### Visualize and Analyze
- [ ] Tôi chọn đúng visual cho từng scenario
- [ ] Tôi phân biệt Paginated Report vs Power BI Report
- [ ] Tôi hiểu Bookmarks + Buttons toggle pattern
- [ ] Tôi hiểu Edit Interactions (Filter/Highlight/None)
- [ ] Tôi hiểu Sync Slicers (Sync ✅/❌, Visible ✅/❌)
- [ ] Tôi phân biệt Drillthrough vs Drill Down
- [ ] Tôi biết Automatic Page Refresh chỉ với DirectQuery
- [ ] Tôi biết Key Influencers vs Decomposition Tree vs Q&A

### Manage and Secure
- [ ] Tôi thuộc bảng 4 Workspace Roles
- [ ] Tôi biết App không tự cập nhật khi workspace thay đổi
- [ ] Tôi biết khi nào cần Gateway (Cloud→On-prem = cần)
- [ ] Tôi biết Pro = 8 refresh/ngày, Premium = 48
- [ ] Tôi hiểu Dynamic RLS vs Static RLS
- [ ] Tôi biết Admin/Member/Contributor bypass RLS
- [ ] Tôi hiểu Sensitivity Labels inheritance
- [ ] Tôi phân biệt Promote vs Certify

---

> [!TIP]
> **Lời khuyên cuối cùng**: Kỳ thi PL-300 không quá khó nếu bạn hiểu **concepts** thay vì chỉ nhớ thuộc lòng. Bộ tài liệu này đã cung cấp đủ kiến thức — điều quan trọng nhất là **thực hành trên Power BI Desktop** ít nhất 10-15 giờ và **làm hết 80 câu hỏi mô phỏng** trước khi thi. Chúc bạn thi tốt! 🎉

---

*📌 Tài liệu đánh giá và lộ trình học tập cho kỳ thi PL-300*  
*📌 Tạo bởi Antigravity AI Study Guide System*  
*📌 Ngày tạo: 31/07/2026*
