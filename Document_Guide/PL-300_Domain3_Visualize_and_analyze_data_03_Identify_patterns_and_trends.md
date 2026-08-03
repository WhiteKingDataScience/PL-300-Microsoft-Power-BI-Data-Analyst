# PL-300 Domain 3 - Visualize and analyze the data - 03 - Identify patterns and trends

> **Domain:** Visualize and analyze the data (25-30%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.


## Objective chính thức được bao phủ

- Dùng Analyze; grouping, binning và clustering.
- Dùng AI visuals.
- Reference lines, error bars và forecasting.
- Phát hiện outliers/anomalies.
- Dùng Copilot để summarize semantic model.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Analytics pane](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane)
- [Key influencers visual](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-influencers)
- [Decomposition tree](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree)
- [Anomaly detection](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-anomaly-detection)
- [Copilot with semantic models](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-semantic-models)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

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

**Cách 3: calculated column DAX để flag outlier tĩnh khi refresh**
```dax
Is Outlier =
VAR MeanValue =
    AVERAGEX(ALL(FactSales), FactSales[Revenue])
VAR StdDevValue =
    STDEVX.P(ALL(FactSales), FactSales[Revenue])
RETURN
    IF(
        ABS(FactSales[Revenue] - MeanValue) > 2 * StdDevValue,
        "Outlier",
        "Normal"
    )
```

> Calculated column trên được tính tại refresh nên không phản ứng động theo slicer. Nếu requirement là phát hiện theo context hiện tại, hãy dùng measure/visual analytics phù hợp và xác định rõ grain cần so sánh; không đưa trực tiếp một row-level column vào measure mà không aggregate/`SELECTEDVALUE`.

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
Power BI Service → Semantic model → Copilot →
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
