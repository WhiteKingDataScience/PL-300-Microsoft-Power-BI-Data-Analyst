# PL-300 Domain 2 - Model the data - 04 - Practice questions and cheat sheet

> **Domain:** Model the data (25-30%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.


## Objective chính thức được bao phủ

- Ôn và kiểm tra tổng hợp tất cả objective của Domain 2 bằng câu hỏi tình huống và DAX.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Power BI learning path - Model data](https://learn.microsoft.com/en-us/training/paths/model-data-power-bi/)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

---

# 4. CÂU HỎI THI MÔ PHỎNG

> Câu hỏi dùng thuật ngữ tiếng Anh để luyện đọc scenario; đây là câu tự luyện, không phải câu thi thật. Giải thích bằng tiếng Việt.

---

## 📘 DOMAIN 1: Design and Implement a Data Model

---

### Question 1

You have a "FactSales" table with three date columns: OrderDate, ShipDate, and DueDate. You have a single "DimDate" table. You need to analyze sales by all three date types.

What should you do?

**A.** Create three separate Date tables (DimOrderDate, DimShipDate, DimDueDate)  
**B.** Create one active relationship and two inactive relationships from DimDate, then use USERELATIONSHIP() in measures  
**C.** Create three separate FactSales tables filtered by date type  
**D.** Use a calculated column in FactSales to merge the three date columns  

**✅ Correct Answer: B**

> **Giải thích**: Đây là trường hợp **Role-Playing Dimension** điển hình. Best practice là:
> - Tạo **1 active relationship**: `DimDate[Date]` → `FactSales[OrderDate]`
> - Tạo **2 inactive relationships**: `DimDate[Date]` → `FactSales[ShipDate]` và `DimDate[Date]` → `FactSales[DueDate]`
> - Dùng `USERELATIONSHIP()` trong CALCULATE để kích hoạt relationship không active khi cần
>
> A cũng là giải pháp hợp lệ nhưng tốn nhiều RAM hơn (3 bản sao Date table).
>
> ```dax
> Revenue by Ship Date =
> CALCULATE([Total Revenue], USERELATIONSHIP(DimDate[Date], FactSales[ShipDate]))
> ```

---

### Question 2

You need to create a Date table in Power BI to support time intelligence calculations. The fiscal year ends on June 30.

Which DAX expression correctly creates the Date table AND supports fiscal year ending June 30?

**A.** `DimDate = CALENDAR(DATE(2020,1,1), DATE(2025,12,31))`  
**B.** `DimDate = CALENDARAUTO(6)`  
**C.** `DimDate = CALENDARAUTO()` with `TOTALYTD([Revenue], DimDate[Date], "06-30")`  
**D.** `DimDate = DATESBETWEEN(DimDate[Date], "2020-01-01", "2025-12-31")`  

**✅ Correct Answer: C**

> **Giải thích**:
> - **CALENDARAUTO()** tự động tạo Date table với range từ ngày nhỏ nhất đến lớn nhất trong model.
> - Fiscal year ending June 30 không cần chỉ định trong CALENDAR/CALENDARAUTO — nó được xử lý trong **Time Intelligence functions** bằng cách thêm `"06-30"` làm tham số thứ ba.
>
> ```dax
> Revenue YTD (FY ending June) =
> TOTALYTD([Total Revenue], DimDate[Date], "06-30")
> ```
>
> A là đúng về tạo Date table nhưng không đề cập FY. B: `CALENDARAUTO(6)` không phải syntax đúng. D: `DATESBETWEEN` không dùng để tạo table.

---

### Question 3

You have a Product dimension table and a Category dimension table. Each product belongs to multiple categories, and each category contains multiple products. 

How should you model this relationship in Power BI for best performance?

**A.** Create a many-to-many relationship directly between DimProduct and DimCategory with bidirectional cross-filtering  
**B.** Create a bridge table (ProductCategory) and set relationships with Single cross-filter direction  
**C.** Merge the Category table into the Product table and use a delimited list for multiple categories  
**D.** Create separate Product tables for each Category  

**✅ Correct Answer: B**

> **Giải thích**: Quan hệ Many-to-Many thực sự cần xử lý qua **Bridge Table**:
>
> ```
> DimProduct (1) ←─── (*) BridgeProductCategory (*) ───→ (1) DimCategory
> ```
>
> - Bridge table có cặp (ProductID, CategoryID)
> - Relationships: Single direction từ Dimension → Bridge
> - Hoặc có thể dùng Both direction trên một trong hai relationships để enable filtering
>
> A: Tạo Many-to-Many trực tiếp với Bidirectional có thể gây ambiguous results và performance issues.  
> C: Delimited list trong một ô là anti-pattern — không thể filter đúng cách.

---

### Question 4

A "MonthName" column in your Date table displays months in alphabetical order (April, August, December...) instead of chronological order (January, February, March...) when used in a visual.

What is the correct fix?

**A.** Change the data type of MonthName to Date  
**B.** Create a MonthNumber column (1-12) and set "Sort by Column" on MonthName to sort by MonthNumber  
**C.** Replace month names with numbers (1, 2, 3...)  
**D.** Create a calculated measure to sort months  

**✅ Correct Answer: B**

> **Giải thích**: Đây là kỹ thuật **Sort by Column** điển hình:
> 1. Tạo cột `MonthNumber` = `MONTH([Date])` → giá trị 1-12
> 2. Chọn cột `MonthName` → **Column Tools → Sort by Column → MonthNumber**
>
> Bây giờ khi dùng `MonthName` trong visual, nó sẽ sort theo số tháng (chronological) thay vì alphabetical.

---

### Question 5

You need to allow report users to filter sales data by product category, but the ProductCategoryID column (a foreign key) should not appear in the Fields pane for end users.

What should you do?

**A.** Delete the ProductCategoryID column from the model  
**B.** Hide the ProductCategoryID column in the Report View  
**C.** Set the column's Summarize By to "None"  
**D.** Move the column to a separate table  

**✅ Correct Answer: B**

> **Giải thích**: **Hiding** a column làm cho nó không xuất hiện trong Fields pane (user không thấy), nhưng cột **vẫn tồn tại trong model** và **vẫn được dùng cho relationship**.
>
> A (Delete) sai vì nếu xóa FK column, relationship sẽ bị vỡ.
>
> Best practice: Ẩn tất cả FK columns (ProductCategoryID, CustomerID, DateKey, etc.) trong Fact table khỏi Report View — user nên filter qua Dimension table attributes.

---

## 📘 DOMAIN 2: Create Model Calculations by Using DAX

---

### Question 6

You need to calculate the total revenue where each row's revenue is calculated as Quantity multiplied by Unit Price (these are stored in separate columns). Unit Price is not stored in the FactSales table — it needs to come from the DimProduct table.

Which DAX expression is correct?

**A.** `Total Revenue = SUM(FactSales[Quantity]) * SUM(DimProduct[UnitPrice])`  
**B.** `Total Revenue = SUMX(FactSales, FactSales[Quantity] * RELATED(DimProduct[UnitPrice]))`  
**C.** `Total Revenue = SUM(FactSales[Quantity] * DimProduct[UnitPrice])`  
**D.** `Total Revenue = SUMX(DimProduct, DimProduct[UnitPrice] * SUM(FactSales[Quantity]))`  

**✅ Correct Answer: B**

> **Giải thích**:
> - Cần tính `Quantity × UnitPrice` cho **từng hàng** (row-by-row) rồi SUM → phải dùng `SUMX`
> - `UnitPrice` nằm ở `DimProduct` (bảng khác) → cần dùng `RELATED()` để lấy về trong row context của FactSales
>
> A sai: Nhân tổng với tổng khác — không đúng về mặt toán học (sẽ cho kết quả sai).  
> C sai: SUM không nhận expression có 2 columns từ 2 bảng khác nhau.  
> D sai: Context sai — iterating DimProduct không cho kết quả đúng.

---

### Question 7

You have a measure `[Total Revenue]`. You need a measure that calculates total revenue for the "Electronics" category only, regardless of what category the user has selected in a slicer.

Which DAX expression is correct?

**A.**
```dax
Electronics Revenue = FILTER([Total Revenue], DimProduct[Category] = "Electronics")
```
**B.**
```dax
Electronics Revenue = CALCULATE([Total Revenue], DimProduct[Category] = "Electronics")
```
**C.**
```dax
Electronics Revenue = SUMX(DimProduct, IF([Category]="Electronics", [Total Revenue], 0))
```
**D.**
```dax
Electronics Revenue = [Total Revenue] * (DimProduct[Category] = "Electronics")
```

**✅ Correct Answer: B**

> **Giải thích**: `CALCULATE` là hàm đúng để **thay đổi filter context**. Khi dùng:
> ```dax
> CALCULATE([Total Revenue], DimProduct[Category] = "Electronics")
> ```
> → Filter context được **override** để chỉ tính Revenue cho Electronics, **bất kể** user đang chọn category gì trong slicer.
>
> A sai: `FILTER` không nhận measure làm tham số đầu tiên — FILTER nhận table.  
> C và D: Logic sai, không hoạt động đúng với DAX.

---

### Question 8

You need to calculate the Year-over-Year revenue growth percentage. The measure should show BLANK() when there is no prior year data.

Which DAX expression is correct?

**A.**
```dax
YoY Growth % = ([Total Revenue] - [Total Revenue LY]) / [Total Revenue LY]
```
**B.**
```dax
YoY Growth % =
VAR CurrentRev = [Total Revenue]
VAR PYRev = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))
RETURN DIVIDE(CurrentRev - PYRev, PYRev, BLANK())
```
**C.**
```dax
YoY Growth % = DIVIDE([Total Revenue], [Total Revenue LY])
```
**D.**
```dax
YoY Growth % = [Total Revenue] / CALCULATE([Total Revenue], PREVIOUSYEAR(DimDate[Date]))
```

**✅ Correct Answer: B**

> **Giải thích**: Đây là best practice viết Time Intelligence measure:
>
> 1. **VAR**: Cache kết quả tính toán để tránh tính lại nhiều lần → performance tốt hơn
> 2. **SAMEPERIODLASTYEAR**: Đúng hơn `PREVIOUSYEAR` khi cần cùng kỳ (VD: Jan-Jun 2024 vs Jan-Jun 2023, không phải toàn năm 2023)
> 3. **DIVIDE(..., BLANK())**: Trả về BLANK() khi không có data năm trước → không hiển thị lỗi trong visual
>
> A sai: Phép chia thông thường sẽ gây lỗi `Divide by Zero` khi `PYRev = 0`.  
> C sai: Chỉ chia không tính được growth %.  
> D sai: `PREVIOUSYEAR` trả về toàn bộ năm trước, không phải cùng kỳ.

---

### Question 9

You are analyzing account balances. The "FactAccountBalance" table stores the daily balance for each account. You need a measure that shows the account balance at the END of the selected period (not the SUM of all daily balances).

Which DAX expression is correct?

**A.**
```dax
Closing Balance = SUM(FactAccountBalance[Balance])
```
**B.**
```dax
Closing Balance = AVERAGE(FactAccountBalance[Balance])
```
**C.**
```dax
Closing Balance = CALCULATE(SUM(FactAccountBalance[Balance]), LASTDATE(DimDate[Date]))
```
**D.**
```dax
Closing Balance = LASTNONBLANKVALUE(DimDate[Date], SUM(FactAccountBalance[Balance]))
```

**✅ Correct Answer: C**

> **Giải thích**: Đây là **Semi-Additive Measure**. Account balance không thể SUM theo thời gian — cộng balance của 12 tháng sẽ cho kết quả vô nghĩa.
>
> `LASTDATE(DimDate[Date])` lọc filter context chỉ còn ngày cuối cùng trong kỳ được chọn → SUM lúc này chỉ tính balance của ngày cuối cùng.
>
> A sai: SUM tất cả ngày — hoàn toàn sai về mặt business logic.  
> B sai: Average balance không phải closing balance.  
> D: `LASTNONBLANKVALUE` cũng là giải pháp hợp lệ nhưng C là chuẩn hơn và phổ biến hơn trong thi.

---

### Question 10

You have a measure [Total Revenue]. You need to show each product's revenue as a percentage of the total revenue, even when the user filters by region.

Which DAX expression is correct?

**A.**
```dax
Revenue % of Total =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(DimProduct)))
```
**B.**
```dax
Revenue % of Total =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL()))
```
**C.**
```dax
Revenue % of Total =
DIVIDE([Total Revenue], SUM(FactSales[Revenue]))
```
**D.**
```dax
Revenue % of Total =
[Total Revenue] / SUMX(ALL(DimProduct), [Total Revenue])
```

**✅ Correct Answer: A**

> **Giải thích**:
> - `ALL(DimProduct)` xóa filter của Product, nhưng **giữ nguyên filter của Region** (filter từ slicer region vẫn áp dụng)
> - Kết quả: % của tổng doanh thu **trong Region đã lọc**
>
> B sai: `ALL()` (không tham số) xóa TẤT CẢ filters, kể cả Region — % sẽ tính trên grand total, không tính riêng theo region.  
> C sai: `SUM(FactSales[Revenue])` cũng bị ảnh hưởng bởi filter context hiện tại → tử số = mẫu số (= 100%).  
> D: Logic phức tạp và không cần thiết.

---

### Question 11

You need to create a measure that ranks products by revenue, where products with the same revenue get the same rank, and the next rank continues sequentially without gaps (e.g., 1, 2, 2, 3, not 1, 2, 2, 4).

Which DAX expression is correct?

**A.**
```dax
Product Rank = RANK(DENSE, ALL(DimProduct), [Total Revenue])
```
**B.**
```dax
Product Rank = RANKX(ALL(DimProduct), [Total Revenue], , DESC, Dense)
```
**C.**
```dax
Product Rank = RANKX(DimProduct, [Total Revenue], , DESC, Skip)
```
**D.**
```dax
Product Rank = RANK.EQ([Total Revenue], ALL(DimProduct))
```

**✅ Correct Answer: B**

> **Giải thích**:
> ```dax
> RANKX(
>     ALL(DimProduct),     -- Rank trong context toàn bộ products (bỏ filter hiện tại)
>     [Total Revenue],     -- Giá trị để so sánh
>     ,                    -- Value hiện tại (bỏ trống = dùng giá trị trong current filter)
>     DESC,                -- Rank cao nhất = doanh thu cao nhất
>     Dense                -- Dense: 1,2,2,3 (không nhảy rank)
> )
> ```
>
> `Dense` = 1, 2, 2, 3, 4 (rank liên tục, không gap)  
> `Skip` = 1, 2, 2, 4, 5 (nhảy qua rank đã dùng)
>
> A và D: Không phải syntax DAX đúng.  
> C sai: `DimProduct` (có filter) thay vì `ALL(DimProduct)` → rank không đúng khi có filter.

---

### Question 12

You have complex DAX measures that are called multiple times within a single larger measure. Performance Analyzer shows the DAX query time is very high. 

What is the MOST effective way to optimize performance?

**A.** Switch the model from Import to DirectQuery  
**B.** Create calculated columns to store intermediate results  
**C.** Use VAR...RETURN to cache intermediate calculations  
**D.** Increase the number of measures  

**✅ Correct Answer: C**

> **Giải thích**: Khi một expression được tính toán nhiều lần trong cùng một measure, dùng **VAR** để lưu kết quả trung gian:
>
> ```dax
> // Kém: [Total Revenue] tính 3 lần
> KPI =
> DIVIDE([Total Revenue] - [Target], [Target]) +
> IF([Total Revenue] > [Target], [Total Revenue] * 0.1, 0)
>
> // Tốt: VAR cache kết quả
> KPI =
> VAR Rev = [Total Revenue]
> VAR Target = [Sales Target]
> VAR Gap = Rev - Target
> RETURN DIVIDE(Gap, Target) + IF(Gap > 0, Rev * 0.1, 0)
> ```
>
> VAR được evaluate một lần và cached → tránh recalculation.  
> B sai: Calculated columns tốn RAM và không giải quyết vấn đề recalculation của measure.

---

### Question 13

You want to apply the same time intelligence calculations (YTD, LY, YoY%) to multiple base measures (Revenue, Cost, Profit) without creating a separate measure for each combination.

What is the BEST approach?

**A.** Create individual measures for each combination (Revenue YTD, Cost YTD, Profit YTD, etc.)  
**B.** Create a Calculation Group with YTD, LY, and YoY% calculation items  
**C.** Create a calculated table to store all combinations  
**D.** Use Quick Measures for each combination  

**✅ Correct Answer: B**

> **Giải thích**: **Calculation Groups** được tạo ra đúng cho tình huống này:
> - 3 base measures × 3 time intelligence items = **9 combinations**
> - Không có Calculation Groups: Phải tạo 9 measures riêng → khó bảo trì
> - Với Calculation Groups: Tạo 1 group với 3 calculation items, tự động áp dụng cho mọi base measure
>
> Calculation items dùng `SELECTEDMEASURE()` để tham chiếu đến base measure đang được dùng:
> ```dax
> // Calculation Item: YTD
> CALCULATE(SELECTEDMEASURE(), DATESYTD(DimDate[Date]))
> ```

---

### Question 14

You have the following DAX measure:
```dax
High Value Sales =
CALCULATE(
    [Total Revenue],
    FILTER(FactSales, FactSales[Revenue] > 10000)
)
```
Performance Analyzer shows this measure is very slow on a large dataset. 

What change would MOST improve performance?

**A.** Replace FILTER with a WHERE clause  
**B.** Replace `FILTER(FactSales, ...)` with a direct filter predicate  
**C.** Use SUMX instead of CALCULATE  
**D.** Add an index on the Revenue column  

**✅ Correct Answer: B**

> **Giải thích**: `FILTER(FactSales, ...)` là **table iteration** — nó phải scan từng hàng của FactSales. Với large table, cực kỳ chậm.
>
> Thay bằng **filter predicate trực tiếp** (không cần FILTER):
>
> ```dax
> -- Chậm (table iteration):
> High Value Sales = CALCULATE([Total Revenue], FILTER(FactSales, FactSales[Revenue] > 10000))
>
> -- Nhanh hơn (direct predicate — VertiPaq có thể optimize):
> High Value Sales = CALCULATE([Total Revenue], FactSales[Revenue] > 10000)
> ```
>
> Direct predicate cho phép **query folding** đến VertiPaq engine hiệu quả hơn.

---

## 📘 DOMAIN 3: Optimize Model Performance

---

### Question 15

Your Power BI report is slow. The data model contains a FactSales table with 50 million rows and 40 columns. After reviewing the reports, you determine that only 15 columns are actually used in any visual, measure, or relationship.

What should you do FIRST?

**A.** Switch from Import to DirectQuery  
**B.** Remove the 25 unused columns in Power Query Editor  
**C.** Hide the 25 unused columns in the Model view  
**D.** Create aggregation tables  

**✅ Correct Answer: B**

> **Giải thích**: **Remove columns in Power Query** là hành động đúng vì:
> - Loại bỏ 25 columns trước khi load → 50M rows × 25 columns ít hơn → model nhỏ hơn đáng kể
> - VertiPaq cần nén ít columns hơn → load nhanh hơn, RAM ít hơn
>
> C (Hide) sai: Hide chỉ ẩn khỏi user nhưng dữ liệu **vẫn được load và chiếm RAM**.  
> A và D: Các giải pháp phức tạp hơn, không phải bước đầu tiên khi vấn đề rõ ràng như vậy.

---

### Question 16

You use Performance Analyzer to investigate a slow visual. The results show:
- DAX query: 5,200ms
- Visual display: 50ms

What does this indicate, and what should you do?

**A.** The visual is too complex — simplify the chart type  
**B.** The network connection is slow — use cached data  
**C.** The DAX measures used by the visual are inefficient — optimize the DAX  
**D.** The data source needs to be refreshed  

**✅ Correct Answer: C**

> **Giải thích**: Performance Analyzer breakdown:
> - **DAX query: 5,200ms** → Rất cao — thời gian tính toán DAX trong VertiPaq engine
> - **Visual display: 50ms** → Bình thường
>
> Khi `DAX query` chiếm phần lớn thời gian → vấn đề nằm ở **DAX measures**:
> - Kiểm tra xem có dùng FILTER() trên large tables không
> - Kiểm tra xem có lồng CALCULATE quá nhiều không
> - Dùng VAR để cache intermediate results
> - Xem DAX Query Plan trong DAX Studio
>
> Nếu `Visual display` cao → vấn đề ở rendering. Nếu `Other` cao → vấn đề ở network/DirectQuery.

---

### Question 17

Your Power BI model uses Import mode and contains a FactTransactions table with 200 million rows. The table includes a "TransactionTimestamp" column (Date/Time type, unique per transaction) that is never used in any visual or filter but is required for audit purposes.

What is the BEST approach?

**A.** Keep the column as is  
**B.** Delete the TransactionTimestamp column from Power Query  
**C.** Hide the column in Report View  
**D.** Convert TransactionTimestamp to a Date column (remove time portion) and hide it  

**✅ Correct Answer: D**

> **Giải thích**: Đây là bài toán cân bằng giữa yêu cầu audit (giữ lại) và performance (tối ưu):
>
> - **TransactionTimestamp** (Date/Time) = cực kỳ high cardinality (200M giá trị khác nhau) → VertiPaq không thể nén → tốn RAM rất nhiều
> - **Date** (chỉ ngày) = cardinality thấp hơn nhiều (VD: 365–1000 ngày) → nén tốt
>
> Chuyển sang Date giảm cardinality đáng kể, vẫn giữ được thông tin ngày tháng cho audit, và ẩn khỏi user.
>
> B sai: Nếu audit requirement cần column này, không thể xóa.  
> C sai: Hide không giảm RAM.

---

### Question 18

You have a DirectQuery model connected to a SQL Server. One of your Power Query transformation steps uses a custom M function that does not support query folding. 

What is the impact of this?

**A.** The report will not refresh  
**B.** All transformation steps before and after the non-foldable step will be executed in the SQL Server  
**C.** All transformation steps AFTER the non-foldable step will be executed in Power BI (client-side), not pushed to SQL Server  
**D.** Only the non-foldable step will be executed client-side; other steps will still fold  

**✅ Correct Answer: C**

> **Giải thích**: **Query Folding** hoạt động theo nguyên tắc: Khi Power Query gặp một step không thể fold (không thể dịch thành SQL), nó phải lấy toàn bộ data về phía client từ step đó trở đi.
>
> ```
> Step 1: Filter rows          → Foldable (WHERE clause trong SQL) ✅
> Step 2: Remove columns       → Foldable (SELECT trong SQL) ✅
> Step 3: Custom M function    → NOT FOLDABLE ❌
> Step 4: Group By             → Sẽ bị executed client-side ❌ (dù bình thường có thể fold)
> Step 5: Sort                 → Sẽ bị executed client-side ❌
> ```
>
> Đây là lý do tại sao phải đặt các non-foldable steps **cuối cùng** trong query, và minimize việc dùng chúng với DirectQuery.

---

### Question 19

You have a Power BI report with a table visual showing 500,000 individual transaction rows. Users complain the report is very slow. The business requirement is only to analyze transactions at the daily level.

What is the BEST solution?

**A.** Switch to DirectQuery mode  
**B.** Use incremental refresh  
**C.** Aggregate the data in Power Query to daily level before loading into the model  
**D.** Add more RAM to the server  

**✅ Correct Answer: C**

> **Giải thích**: **Reduce Granularity** (giảm độ chi tiết) là giải pháp tốt nhất khi:
> - Business requirement chỉ cần daily level
> - 500,000 individual rows → có thể aggregate thành vài nghìn rows hàng ngày
>
> Trong Power Query:
> ```
> Group By → [Date], [ProductID], [Region]
>   → Sum(Revenue), Sum(Quantity), Count(Transactions)
> ```
>
> Kết quả: Model nhỏ hơn hàng trăm lần → queries nhanh hơn rất nhiều.
>
> A: DirectQuery sẽ không giúp nếu vấn đề là quá nhiều rows trong visual.  
> B: Incremental refresh giúp refresh nhanh hơn, không giúp query nhanh hơn.  
> D: Không phải giải pháp kỹ thuật.

---

### Question 20

You need to display the rank of each product by revenue in a table visual. The ranking should be based on ALL products in the catalog, not just those visible in the current filter context.

Which measure is correct?

**A.**
```dax
Revenue Rank = RANKX(DimProduct, [Total Revenue], , DESC)
```
**B.**
```dax
Revenue Rank = RANKX(ALL(DimProduct), [Total Revenue], , DESC, Dense)
```
**C.**
```dax
Revenue Rank = RANK([Total Revenue], DimProduct)
```
**D.**
```dax
Revenue Rank = RANKX(VALUES(DimProduct[ProductName]), [Total Revenue], , DESC)
```

**✅ Correct Answer: B**

> **Giải thích**: Để rank **dựa trên TẤT CẢ products** (không bị ảnh hưởng bởi filter hiện tại), cần dùng `ALL(DimProduct)` để xóa filter context:
>
> ```dax
> Revenue Rank = RANKX(
>     ALL(DimProduct),     -- Rank trong context TOÀN BỘ products
>     [Total Revenue],     -- Giá trị để so sánh
>     ,                    -- Value (bỏ trống)
>     DESC,                -- Cao nhất = rank 1
>     Dense                -- 1,2,2,3 (không gap)
> )
> ```
>
> A sai: `DimProduct` (không có ALL) → bị filter bởi context hiện tại → rank chỉ trong products đang hiển thị.  
> C sai: Không phải syntax DAX hợp lệ.  
> D sai: `VALUES()` trả về values trong current filter → tương tự A, không phải toàn bộ catalog.

---

# 5. CHEAT SHEET TỔNG HỢP NHANH

## 🔵 Data Model Design

| Cần gì | Giải pháp |
|--------|-----------|
| Một Dim dùng nhiều roles | Role-Playing Dimension + USERELATIONSHIP() |
| Many-to-Many thực sự | Bridge Table + Single cross-filter |
| Date Table với FY tùy chỉnh | CALENDAR() + thêm FY columns, hoặc CALENDARAUTO() |
| Sort tháng đúng thứ tự | Sort by Column → MonthNumber |
| ID columns xuất hiện trong Fields | Hide (không Delete nếu dùng cho relationship) |
| Bảng quá lớn, nhiều cột thừa | Remove columns trong Power Query |

## 🔵 Relationship Quick Reference

| Loại | Ký hiệu | Ví dụ |
|------|---------|-------|
| One-to-Many (chuẩn) | 1 → * | DimProduct → FactSales |
| Many-to-Many (qua bridge) | * → bridge → * | Product ↔ Category |
| One-to-One (ít dùng) | 1 ↔ 1 | Employee ↔ EmployeeDetail |

| Cross-filter | Dùng khi |
|-------------|---------|
| Single | Default — Star Schema chuẩn |
| Both | M2M với bridge table, hoặc khi cần filter 2 chiều |

## 🔵 DAX Functions Quan Trọng

| Nhu cầu | DAX |
|---------|-----|
| Override filter context | `CALCULATE(expr, filters...)` |
| Xóa mọi filter | `ALL(table)` hoặc `ALL(table[col])` |
| Xóa filter trừ một số cột | `ALLEXCEPT(table, col1, col2)` |
| Giữ slicer filter | `ALLSELECTED()` |
| Tính row-by-row rồi sum | `SUMX(table, expression)` |
| Lấy value từ bảng liên quan | `RELATED(Dim[Column])` |
| Kích hoạt inactive relationship | `USERELATIONSHIP(col1, col2)` |
| Semi-additive (closing) | `CALCULATE(SUM(...), LASTDATE(DimDate[Date]))` |
| Xếp hạng | `RANKX(ALL(table), [measure], , DESC, Dense)` |
| Chia an toàn (tránh /0) | `DIVIDE(numerator, denominator, alternateResult)` |
| Cache trong measure | `VAR x = expr RETURN ...` |

## 🔵 Time Intelligence

| Hàm | Kết quả |
|-----|---------|
| `TOTALYTD([M], DimDate[Date])` | Year-to-Date |
| `TOTALQTD([M], DimDate[Date])` | Quarter-to-Date |
| `TOTALMTD([M], DimDate[Date])` | Month-to-Date |
| `TOTALYTD([M], DimDate[Date], "06-30")` | YTD với FY ending June 30 |
| `CALCULATE([M], SAMEPERIODLASTYEAR(...))` | Cùng kỳ năm trước |
| `CALCULATE([M], PREVIOUSYEAR(...))` | Toàn bộ năm trước |
| `CALCULATE([M], PREVIOUSQUARTER(...))` | Quý trước |
| `CALCULATE([M], DATEADD(..., -1, YEAR))` | Dịch chuyển 1 năm |

**Điều kiện dùng Time Intelligence:**
1. ✅ Date table được **Mark as Date Table**
2. ✅ **Continuous** date range (không thiếu ngày)
3. ✅ Có **active relationship** giữa Date table và Fact table

## 🔵 Calculated Column vs Measure vs Calculated Table

| | Calc Column | Measure | Calc Table |
|-|-------------|---------|-----------|
| Lưu vào model | ✅ | ❌ | ✅ |
| Tính lúc | Refresh | Query | Refresh |
| Context | Row | Filter | N/A |
| Dùng làm slicer | ✅ | ❌ | ✅ |
| Tốn RAM | ✅ | ❌ | ✅ |

**Ưu tiên**: Measure > Calculated Column (khi có thể)

## 🔵 Semi-Additive Measures

| Loại measure | Ví dụ | DAX |
|-------------|-------|-----|
| **Fully Additive** | Revenue, Qty | SUM() thông thường |
| **Semi-Additive** | Inventory, Balance, Headcount | LASTDATE hoặc FIRSTDATE |
| **Non-Additive** | Ratio, %, Average | Tính lại, không SUM |

## 🔵 Performance Optimization

| Vấn đề | Giải pháp |
|--------|-----------|
| Model quá lớn | Remove columns/rows trong Power Query |
| Hide ≠ Remove | Luôn **Remove** trong PQ để tiết kiệm RAM thực sự |
| Measure chậm | Dùng VAR, tránh FILTER trên large table |
| DirectQuery chậm | Đảm bảo Query Folding, đặt non-foldable steps cuối |
| Bảng quá chi tiết | Reduce Granularity (Group By) |
| Cần biết gì chậm | Performance Analyzer → xem DAX query time |
| Optimize DAX sâu | DAX Studio (External Tool) → Server Timings |

## 🔵 Calculation Groups

**Khi nào dùng**: Áp dụng cùng một tập logic (Time Intelligence) cho nhiều base measures.

**Cấu trúc**: Calculation Group → Calculation Items → DAX dùng `SELECTEDMEASURE()`

**Tạo bằng**: Model view → **Calculation group**. Tabular Editor/TMDL là lựa chọn nâng cao, không bắt buộc.

## 🔵 Bổ sung DAX Patterns Thường Gặp Trong Thi

### SWITCH(TRUE(), ...) — Thay thế IF lồng nhau

```dax
// Thay vì IF lồng nhiều tầng:
Sales Tier = IF([Revenue] > 100000, "Platinum",
    IF([Revenue] > 50000, "Gold",
        IF([Revenue] > 10000, "Silver", "Bronze")))

// Dùng SWITCH(TRUE(), ...) — dễ đọc hơn:
Sales Tier =
SWITCH(
    TRUE(),
    [Revenue] > 100000, "Platinum",
    [Revenue] > 50000, "Gold",
    [Revenue] > 10000, "Silver",
    "Bronze"
)
```

### SELECTEDVALUE() và HASONEVALUE() — Dynamic Titles & Conditional Logic

```dax
// Dynamic report title dựa trên slicer selection
Report Title =
"Revenue Report for " &
SELECTEDVALUE(DimRegion[Region], "All Regions")

// Conditional formatting dựa trên single selection
Metric Value =
IF(
    HASONEVALUE(DimMetric[MetricName]),
    SWITCH(
        SELECTEDVALUE(DimMetric[MetricName]),
        "Revenue", [Total Revenue],
        "Cost", [Total Cost],
        "Profit", [Total Profit]
    ),
    BLANK()
)
```

| Hàm | Trả về | Dùng khi |
|-----|--------|---------|
| `SELECTEDVALUE(col, alt)` | Giá trị nếu chỉ có 1 giá trị trong filter, hoặc `alt` | Dynamic titles, conditional measures |
| `HASONEVALUE(col)` | TRUE nếu filter context chỉ có 1 giá trị | Kiểm tra trước khi dùng SELECTEDVALUE |
| `VALUES(col)` | Bảng tất cả giá trị trong filter context | Iteration, table function |

### RELATED vs RELATEDTABLE — Quick Reference

| Hàm | Dùng ở phía | Chiều quan hệ | Trả về | Ví dụ |
|-----|------------|-------------|--------|-------|
| `RELATED(col)` | Many (Fact) | → One (Dim) | Scalar value | `RELATED(DimProduct[Category])` |
| `RELATEDTABLE(table)` | One (Dim) | → Many (Fact) | Table | `COUNTROWS(RELATEDTABLE(FactSales))` |

---

*📌 Tài liệu được tổng hợp cho kỳ thi PL-300 — Microsoft Power BI Data Analyst Associate*  
*📌 Phần 2: Model the Data (25–30%)*  
*Cập nhật theo PL-300 skills measured 20/04/2026 và Microsoft Learn đến 09/08/2026.*
