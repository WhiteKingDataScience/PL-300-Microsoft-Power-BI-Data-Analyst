# PL-300 Domain 3 - Visualize and analyze the data - 04 - Practice questions and cheat sheet

> **Domain:** Visualize and analyze the data (25-30%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.


## Objective chính thức được bao phủ

- Ôn và kiểm tra tổng hợp tất cả objective của Domain 3 bằng câu hỏi tình huống.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Power BI learning path - Design effective reports](https://learn.microsoft.com/en-us/training/paths/power-bi-effective/)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

---

# 4. CÂU HỎI THI MÔ PHỎNG

> Câu hỏi dùng thuật ngữ tiếng Anh để luyện đọc scenario; đây là câu tự luyện, không phải câu thi thật. Giải thích bằng tiếng Việt.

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
> Trong scenario này, DirectQuery hỗ trợ Automatic Page Refresh nên B đúng. Theo tài liệu hiện hành, Fixed interval còn có thể được hỗ trợ với Direct Lake và một số live/composite/proxy scenarios; Change detection có phạm vi hẹp hơn và phụ thuộc capacity. **Import** không hỗ trợ Automatic Page Refresh.
>
> A (Scheduled refresh): Dùng cho Import mode dataset, không phải report page refresh.  
> D sai: đổi sang Import không đáp ứng yêu cầu report page tự truy vấn lại theo chu kỳ 5 phút; scheduled refresh của semantic model là cơ chế khác và không cung cấp cadence 5 phút trong scenario này.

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

- ✅ Paid Fabric capacity **F2+**, Power BI Premium **P1+**, hoặc Fabric Copilot capacity cho trải nghiệm hỗ trợ
- ✅ Copilot được bật theo effective tenant/capacity settings, capacity ở region hỗ trợ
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
*Cập nhật theo PL-300 skills measured 20/04/2026 và Microsoft Learn đến 09/08/2026.*
