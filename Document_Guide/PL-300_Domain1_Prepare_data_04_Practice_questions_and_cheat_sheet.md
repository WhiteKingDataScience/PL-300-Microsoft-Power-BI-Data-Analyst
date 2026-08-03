# PL-300 Domain 1 - Prepare the data - 04 - Practice questions and cheat sheet

> **Domain:** Prepare the data (25-30%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.


## Objective chính thức được bao phủ

- Ôn và kiểm tra tổng hợp tất cả objective của Domain 1 bằng câu hỏi tình huống.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Power BI learning path - Prepare data for analysis](https://learn.microsoft.com/en-us/training/paths/prepare-data-power-bi/)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

---

# 4. CÂU HỎI THI MÔ PHỎNG

> Câu hỏi dùng thuật ngữ tiếng Anh để luyện đọc scenario; đây là câu tự luyện, không phải câu thi thật. Giải thích bằng tiếng Việt.

---

## 📘 DOMAIN 1: Get or Connect to Data

---

### Question 1

You are building a Power BI report for your organization. Several other reports already use a centrally managed dataset that contains all the business metrics. You need to ensure that your report uses the same metric definitions as other reports without duplicating data preparation work.

What should you do?

**A.** Import data from the same SQL Server database  
**B.** Connect to a shared semantic model (Power BI semantic models)  
**C.** Create a new dataflow and import it into your report  
**D.** Copy the Power Query steps from another report  

**✅ Correct Answer: B**

> **Giải thích**: Khi cần tái sử dụng semantic model đã được publish và quản trị tập trung (với metric definitions nhất quán), bạn nên chọn **Power BI semantic models** trong Get Data. Tên cũ trong một số tài liệu/UI là “Power BI datasets”. Điều này đảm bảo:
> - Cùng definition cho tất cả metrics
> - Không duplicate công việc transform
> - Khi model gốc thay đổi, report của bạn tự cập nhật
>
> A sai vì bạn sẽ phải rebuild lại tất cả metric definitions.  
> C sai vì Dataflow là để ETL, không phải để share metric definitions.  
> D sai vì copy steps thủ công tạo ra độc lập — nếu gốc thay đổi bạn phải cập nhật thủ công.

---

### Question 2

You are refreshing your Power BI report and encounter the following error:  
*"Formula.Firewall: Query 'SalesData' (step 'Merged Queries') references other queries or steps, so it may not directly access a data source."*

What is the most likely cause of this error?

**A.** The SQL Server credentials have expired  
**B.** The privacy levels of two data sources are incompatible  
**C.** The Power Query formula contains a syntax error  
**D.** The report has exceeded the data size limit  

**✅ Correct Answer: B**

> **Giải thích**: Lỗi `Formula.Firewall` xảy ra khi Power Query cố gắng kết hợp dữ liệu từ hai nguồn có **Privacy Levels không tương thích**. Ví dụ: Nguồn A là "Private" và Nguồn B là "Public" — Power Query ngăn việc gửi dữ liệu Private sang nguồn Public.
>
> **Giải pháp**: Vào **File → Options → Current File → Privacy → Set privacy levels** cho cả hai nguồn về mức phù hợp, hoặc đặt cả hai về "Organizational".

---

### Question 3

Your company has a very large sales database with over 500 million records that updates every minute. Business users need a dashboard that always shows the current data. The dashboard includes complex DAX calculations including time intelligence.

Which connection mode should you choose?

**A.** Import  
**B.** DirectQuery  
**C.** DirectLake  
**D.** Live Connection to Analysis Services  

**✅ Correct Answer: B**

> **Giải thích**:
> - **Import (A)** bị loại vì dataset quá lớn (500M rows) và cần real-time (mỗi phút).
> - **DirectQuery (B)** phù hợp vì: real-time data, large dataset, kết nối trực tiếp SQL Server.
> - **DirectLake (C)** không phù hợp vì DirectLake chỉ dành cho **Microsoft Fabric** với dữ liệu trong OneLake — không phải SQL Server thông thường.
> - **D** không phù hợp nếu không có Analysis Services model.

---

### Question 4

You are developing a Power BI report that connects to databases in Development, UAT, and Production environments. Each environment has a different server name. You need to switch between environments without modifying the Power Query steps.

What should you create?

**A.** Three separate .pbix files  
**B.** A Power Query parameter for the server name  
**C.** Three different data source connections  
**D.** A custom function in Power Query  

**✅ Correct Answer: B**

> **Giải thích**: **Power Query Parameters** là giải pháp lý tưởng. Bạn tạo parameter `ServerName` (kiểu Text), sau đó dùng nó trong cài đặt data source. Để chuyển môi trường, chỉ cần đổi giá trị parameter — không cần sửa query. Đây là best practice để quản lý nhiều môi trường trong Power BI.

---

## 📘 DOMAIN 2: Profile and Clean the Data

---

### Question 5

You open the Power Query Editor and want to understand the data quality of a 2 million row table. You enable Column Quality view and notice that the "Revenue" column shows: Valid: 85%, Errors: 5%, Empty: 10%.

Which action should you take FIRST before deciding how to handle the issues?

**A.** Remove all rows with errors and empty values  
**B.** Replace all errors with 0  
**C.** Change the Column Profiling option to "based on entire dataset" to get accurate statistics  
**D.** Delete the Revenue column  

**✅ Correct Answer: C**

> **Giải thích**: Mặc định, Power Query chỉ profile **1,000 hàng đầu** — với dataset 2 triệu hàng, số liệu 85%/5%/10% chưa chắc chính xác.
>
> **Bước đầu tiên** phải là: Nhấn vào dòng chữ **"Column profiling based on top 1000 rows"** ở góc dưới của Power Query Editor → chuyển sang **"Column profiling based on entire dataset"** để có số liệu chính xác. Sau đó mới quyết định xử lý lỗi.

---

### Question 6

You have a dataset with a "Country" column containing values: "usa", "USA", "United States", "U.S.A", and "US" — all referring to the same country.

What is the MOST appropriate action in Power Query?

**A.** Use Replace Values for each variant  
**B.** Use a Conditional Column to standardize values  
**C.** Use Replace Values to map all variants to a standard value  
**D.** Delete the Country column  

**✅ Correct Answer: C**

> **Giải thích**: Vì có nhiều biến thể khác nhau của cùng một country ("usa", "USA", "United States", "U.S.A", "US"), cách tốt nhất là dùng **Replace Values** để map từng biến thể về một giá trị chuẩn (VD: tất cả → "United States"). Có thể kết hợp với **Trim** để loại bỏ khoảng trắng và **Capitalize Each Word** để nhất quán về cách viết hoa.

---

### Question 7

When loading data from a CSV file, some rows in the "UnitPrice" column show an error because the values are formatted as "1.500,00" (European number format where comma is the decimal separator).

What should you do?

**A.** Remove rows with errors  
**B.** Replace errors with 0  
**C.** Change the data type using locale (German or European locale)  
**D.** Split the column by comma delimiter  

**✅ Correct Answer: C**

> **Giải thích**: "1.500,00" là định dạng số kiểu Châu Âu (dấu chấm = phân cách nghìn, dấu phẩy = phân cách thập phân). Power BI mặc định đọc theo locale Anh/Mỹ nên bị lỗi.
>
> **Giải pháp**: Right-click cột → **Change Type → Using Locale** → Chọn **Decimal Number** + **German (Germany)** hoặc locale phù hợp. Power BI sẽ parse đúng format.
>
> A và B làm mất dữ liệu quý giá. D sẽ tạo ra kết quả sai.

---

## 📘 DOMAIN 3: Transform and Load the Data

---

### Question 8

You have a table with columns: Product, Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec (each month column contains revenue figures).

You need to transform this data so that it can be properly analyzed with time intelligence in Power BI.

What should you do?

**A.** Pivot the month columns  
**B.** Unpivot the month columns  
**C.** Transpose the table  
**D.** Group by Product  

**✅ Correct Answer: B**

> **Giải thích**: Dữ liệu hiện tại là dạng **wide/matrix format** (mỗi tháng là một cột riêng). Power BI và Time Intelligence cần dữ liệu ở dạng **long/list format** với một cột Date và một cột Value.
>
> **Unpivot** chuyển các cột Jan, Feb, ..., Dec thành 2 cột: "Month" và "Revenue" — đây là format chuẩn để kết nối với Date dimension và dùng Time Intelligence.
>
> Chọn tất cả cột tháng → **Transform → Unpivot Columns**.

---

### Question 9

You have a base query called "RawSalesData" that performs extensive data cleaning (30+ transformation steps). You need to create two separate tables: "FactDomesticSales" and "FactInternationalSales" by filtering on the "Region" column.

What should you do to ensure the best performance?

**A.** Duplicate "RawSalesData" twice and apply filters  
**B.** Create two Reference queries from "RawSalesData" and apply filters  
**C.** Copy and paste the entire query twice with different filters  
**D.** Merge "RawSalesData" with itself  

**✅ Correct Answer: B**

> **Giải thích**: **Reference queries** là lựa chọn tốt nhất vì:
> - Chỉ thực thi 30+ cleaning steps **MỘT LẦN** (trong RawSalesData)
> - Hai reference queries bắt đầu từ kết quả đã clean của RawSalesData và chỉ thêm filter
> - Nếu dùng **Duplicate (A)**: 30+ steps sẽ chạy lại hoàn toàn cho mỗi query → tốn tài nguyên gấp 3 lần
> - RawSalesData nên tắt "Enable load" vì không cần load trực tiếp vào model

---

### Question 10

You need to combine data from two tables:
- **Table A**: Contains all orders from Q1 2024 (same columns as Table B)
- **Table B**: Contains all orders from Q2 2024 (same columns as Table A)

Which Power Query operation should you use?

**A.** Merge Queries (Left Outer Join)  
**B.** Append Queries  
**C.** Group By  
**D.** Pivot  

**✅ Correct Answer: B**

> **Giải thích**: **Append Queries** được dùng khi bạn muốn **nối dọc** (UNION) hai tables có cùng cấu trúc cột. Kết quả là một table chứa tất cả hàng từ cả hai tables.
>
> **Merge Queries (A)** được dùng khi muốn nối ngang (JOIN) theo key column — không phù hợp ở đây.
>
> Analogy SQL: `Append = UNION ALL` | `Merge = JOIN`

---

### Question 11

You have a "Sales" fact table with a "ProductID" column and a "Products" dimension table with a "ProductID" column. When you try to create a relationship, Power BI shows a warning about many-to-many relationship.

What should you check FIRST?

**A.** Ensure the ProductID in the Products table is unique (no duplicates)  
**B.** Ensure the ProductID in the Sales table is unique  
**C.** Change the relationship to many-to-many  
**D.** Delete duplicate products  

**✅ Correct Answer: A**

> **Giải thích**: Trong mô hình Star Schema, **Dimension table (Products) phải có ProductID là unique** (không duplicate) để tạo quan hệ 1-many với Fact table. Nếu Products.ProductID có duplicates → Power BI không thể tạo quan hệ 1-to-many → warning many-to-many.
>
> Fact table (Sales.ProductID) được phép có duplicate vì một product có thể bán nhiều lần.
>
> **Kiểm tra**: Dùng Column Distribution trong Power Query để xem Distinct vs Unique counts của cột ProductID trong bảng Products.

---

### Question 12

You have 50 CSV files in a folder, each representing one day of sales data. All files have identical column structure. You need to combine them into a single table in Power BI.

What is the BEST approach?

**A.** Import each file individually and use Append Queries 50 times  
**B.** Use the Folder connector and Combine Files  
**C.** Write a custom M function to loop through files  
**D.** Manually copy all data into one Excel file  

**✅ Correct Answer: B**

> **Giải thích**: **Folder connector + Combine Files** là cách tối ưu nhất:
> - `Get Data → Folder → Chọn folder → Combine & Transform Data`
> - Power BI tự động lấy file đầu tiên làm sample để xác định schema
> - Tự động combine tất cả 50 files thành một table
> - Khi có file mới được thêm vào folder, refresh sẽ tự động include file đó (scalable!)
>
> A (50 lần import riêng) cực kỳ tốn công và không scalable.

---

### Question 13

A query named "CustomerData" has 20 transformation steps. You create another query named "PremiumCustomers" by referencing "CustomerData" and filtering for customers with Revenue > 100,000.

You set "Enable load" to FALSE for "CustomerData". What happens?

**A.** "PremiumCustomers" will also stop working  
**B.** "CustomerData" will not be loaded to the model, but "PremiumCustomers" will still work correctly  
**C.** Both queries will be removed from Power Query  
**D.** The 20 steps in "CustomerData" will not execute  

**✅ Correct Answer: B**

> **Giải thích**: Khi tắt **Enable Load** cho "CustomerData":
> - "CustomerData" **không được load** vào data model (không xuất hiện trong Report view)
> - **Nhưng** 20 transformation steps vẫn được **thực thi** vì "PremiumCustomers" reference đến nó
> - "PremiumCustomers" vẫn **load bình thường** vào model
>
> Đây là pattern chuẩn: Tắt Enable Load cho các staging/intermediate queries để giữ model sạch, chỉ expose final tables.

---

### Question 14

You need to create a relationship between the "Sales" fact table and the "Date" dimension table. The Sales table has an "OrderDateTime" column (Date/Time type) and the Date table has a "DateKey" column (Date type).

What should you do FIRST?

**A.** Create a relationship directly between OrderDateTime and DateKey  
**B.** Add a column in Power Query to extract only the date portion from OrderDateTime  
**C.** Change the DateKey column to Date/Time type  
**D.** Use a measure to relate the two tables  

**✅ Correct Answer: B**

> **Giải thích**: Để tạo relationship hoạt động đúng với Date table, cần cùng data type và cùng granularity.
>
> - `OrderDateTime` là Date/Time (bao gồm cả giờ, phút, giây)
> - `DateKey` là Date (chỉ ngày)
>
> Bạn cần tạo cột mới trong Power Query từ `OrderDateTime` chỉ lấy phần ngày:
>
> **M Code**: `= Date.From([OrderDateTime])`
>
> Sau đó tạo relationship giữa cột Date mới này và DateKey.

---

### Question 15

Your Power BI report uses DirectQuery mode connected to a SQL Server database. Users complain that report visuals load very slowly.

Which action will MOST likely improve performance?

**A.** Switch all tables to Import mode  
**B.** Add more columns to the report visuals  
**C.** Ensure query folding is supported for all transformation steps  
**D.** Increase the number of visuals per page  

**✅ Correct Answer: C**

> **Giải thích**: **Query Folding** là quá trình Power Query dịch các transformation steps thành native SQL query và gửi về server thực thi — thay vì tải data về rồi xử lý phía client.
>
> Khi Query Folding hoạt động tốt với DirectQuery:
> - Chỉ data cần thiết được truyền về
> - Database xử lý tại server (với indexes, etc.)
> - Visuals load nhanh hơn nhiều
>
> Nếu một bước trong Power Query không fold được (VD: custom M functions không tương thích), toàn bộ query sau bước đó cũng không fold được → performance tệ.

---

### Question 16

You have a JSON file with a nested structure containing orders and order items. After connecting to this JSON in Power Query, what steps are needed to get a flat table with columns: OrderID, SKU, Quantity?

**A.** Import directly — JSON is automatically flattened  
**B.** Expand the "orders" list, then expand the "items" list within each order  
**C.** Use Unpivot on the nested columns  
**D.** Use Transpose to flatten the structure  

**✅ Correct Answer: B**

> **Giải thích**: Với JSON lồng nhau (nested JSON), Power Query sẽ hiển thị:
> 1. Ban đầu: Một cột "orders" kiểu List
> 2. **Expand "orders"**: Tạo các hàng Order, mỗi hàng có cột "id" và "items" (vẫn là List)
> 3. **Expand "items"**: Mỗi hàng order được nhân lên theo số items, tạo cột "sku" và "qty"
> 4. Kết quả: Flat table với OrderID, SKU, Quantity
>
> Đây là quy trình chuẩn khi làm việc với JSON lồng nhau trong Power Query.

---

### Question 17

You are creating a data model in Power BI. You have a Product table, a Category table (referenced by Product), and a Subcategory table (referenced by Category). This creates a snowflake schema.

For best Power BI performance, what should you do?

**A.** Keep the snowflake schema as is  
**B.** Create a bridge table between Product and Category  
**C.** Flatten Product, Category, and Subcategory into a single "DimProduct" table in Power Query  
**D.** Use bidirectional relationships between all tables  

**✅ Correct Answer: C**

> **Giải thích**: Power BI hoạt động tốt nhất với **Star Schema**, không phải Snowflake Schema. Khi có Product → Category → Subcategory, bạn nên flatten trong Power Query:
>
> - Merge Product + Category (Left Outer Join on CategoryID)
> - Merge kết quả + Subcategory (Left Outer Join on SubcategoryID)
> - Kết quả: Một bảng `DimProduct` phẳng với tất cả attributes
>
> **Lợi ích**: Ít relationships hơn, query đơn giản hơn, performance tốt hơn, DAX dễ viết hơn.

---

### Question 18

You need to add a column to your "Sales" query that categorizes each sale:
- "High" if Revenue > 10,000
- "Medium" if Revenue is between 5,000 and 10,000
- "Low" if Revenue < 5,000

What is the EASIEST way to do this in Power Query without writing M code?

**A.** Add a Custom Column with M code  
**B.** Add a Conditional Column using the UI  
**C.** Create a calculated column in DAX  
**D.** Use Replace Values multiple times  

**✅ Correct Answer: B**

> **Giải thích**: **Conditional Column** trong Power Query có giao diện UI (không cần code) cho phép định nghĩa các điều kiện if/else/else if:
>
> ```
> Add Column → Conditional Column →
> If [Revenue] > 10000 then "High"
> Else If [Revenue] >= 5000 then "Medium"
> Else "Low"
> ```
>
> Power Query tự tạo M code phía sau. Đây là cách **dễ nhất** và không cần biết M syntax.
>
> A cũng đúng nhưng cần viết M code thủ công.  
> C (DAX Calculated Column) là valid nhưng làm ở layer sau — Power Query tốt hơn vì tận dụng được Query Folding.

---

# 5. CHEAT SHEET TỔNG HỢP NHANH

## 🔵 Kết nối dữ liệu

| Cần gì | Dùng gì |
|--------|---------|
| Tái sử dụng dataset của người khác | Shared Semantic Model |
| Thay server/file path | Data Source Settings → Change Source |
| Data real-time, dataset lớn | DirectQuery |
| Tốc độ tương tác cao, model vừa với capacity | Import |
| Fabric + OneLake, nhanh + real-time | DirectLake |
| Linh hoạt đổi môi trường | Parameters |
| Kết hợp Import + DirectQuery | Composite Model |

## 🔵 Data Profiling

| Tool | Thấy gì |
|------|---------|
| Column Quality | % Valid / Error / Empty (per column) |
| Column Distribution | Distinct vs Unique, histogram |
| Column Profile | Min, Max, Avg, StdDev, Count (1 cột chọn) |

> ⚠️ Nhớ: Chuyển sang **"based on entire dataset"** cho kết quả chính xác với dataset lớn!

## 🔵 Transform Quick Reference

| Cần gì | Dùng gì |
|--------|---------|
| Hàng → Cột | **Pivot** |
| Cột → Hàng (Excel-style data) | **Unpivot** |
| Hoán vị hàng và cột | **Transpose** |
| Nối dọc (cùng cấu trúc) | **Append** (= UNION ALL) |
| Nối ngang (theo key) | **Merge** (= JOIN) |
| Nhiều query từ một base, hiệu quả | **Reference** |
| Bản sao độc lập | **Duplicate** |
| Staging query, không load vào model | Enable Load = **OFF** |
| Combine nhiều file cùng format | **Folder Connector** |

## 🔵 Data Types — Nhớ ngay

| Trường hợp | Data Type |
|-----------|-----------|
| Surrogate key chỉ gồm số nguyên | **Whole Number** |
| Mã có chữ, ký tự hoặc cần giữ số 0 đầu | **Text** |
| Số điện thoại, mã bưu chính | **Text** |
| Ngày không có giờ | **Date** |
| Ngày có giờ | **Date/Time** |
| Tiền tệ | **Fixed Decimal Number** |
| Tỷ lệ, số thực | **Decimal Number** |
| True/False | **True/False (Logical)** |

## 🔵 Fact vs Dimension

| | Fact Table | Dimension Table |
|-|-----------|----------------|
| Chứa | Transactions + Measures | Attributes/Descriptors |
| Kích thước | Lớn | Nhỏ hơn |
| Key requirement | FK — duplicate OK | PK — **MUST be UNIQUE** |
| Ví dụ | FactSales, FactOrders | DimProduct, DimDate |

## 🔵 Reference vs Duplicate

| | Reference | Duplicate |
|-|-----------|-----------|
| Bắt đầu từ | Kết quả query gốc | Lại từ đầu (source) |
| Phụ thuộc query gốc | ✅ Có | ❌ Không |
| Performance | ✅ Tốt hơn | ❌ Tốn tài nguyên hơn |
| Use case | Nhiều tables từ 1 base | Thử nghiệm độc lập |

## 🔵 Lỗi thường gặp & Giải pháp

| Lỗi | Nguyên nhân | Giải pháp |
|-----|-------------|-----------|
| Formula.Firewall | Privacy Level conflict | Đặt Privacy Level phù hợp |
| DataFormat.Error | Sai data type / locale | Change Type, dùng Locale |
| Many-to-many warning | PK không unique trong Dimension | Kiểm tra, xóa duplicates |
| Slow DirectQuery visuals | Query Folding không hoạt động | Xem lại các steps, tránh M functions không fold được |
| File Not Found | File đã di chuyển | Cập nhật path / dùng Parameter |

## 🔵 Privacy Levels

| Level | Chia sẻ với ai | Khi nào dùng |
|-------|---------------|--------------|
| None | Chưa phân loại | Không khuyến nghị |
| Public | Tất cả mọi người | Website công khai |
| Organizational | Trong tổ chức | Dữ liệu nội bộ |
| Private | Không ai | Dữ liệu tối mật |

## 🔵 Dataflows — ETL trên Cloud

| Khái niệm | Mô tả |
|---------|-------|
| **Dataflow là gì** | Power Query chạy trên cloud để chuẩn hóa và tái sử dụng logic ETL |
| **Dùng khi nào** | Chia sẻ logic chuẩn bị dữ liệu giữa nhiều semantic models hoặc workload |
| **Tạo ở đâu** | Power BI/Fabric workspace → New item → Dataflow; tên và UI phụ thuộc Gen1/Gen2 |
| **Kết nối từ Desktop** | Get Data → Power Platform/Fabric → Dataflows |
| **Lưu trữ** | Đích lưu trữ phụ thuộc generation và cấu hình; không mặc định mọi dataflow đều ghi vào cùng một Azure Data Lake của người dùng |

## 🔵 View Native Query — Kiểm tra Query Folding

| Cách kiểm tra | Thao tác |
|-------------|---------|
| **Xem Native Query** | Power Query → Right-click step → **View Native Query** |
| **Nếu có kết quả** | Step đã fold thành SQL → ✅ Tốt |
| **Nếu greyed out** | Không xem được native query tại step đó; có thể connector không hỗ trợ hoặc folding đã dừng — cần kiểm tra thêm |
| **Steps thường fold được** | Filter rows, Remove columns, Rename, Change Type, Group By |
| **Steps thường KHÔNG fold** | Add Custom Column (M function), Merge với file local, Pivot/Unpivot phức tạp |

> ⚠️ **Best Practice**: Lọc row và loại column sớm, duy trì folding càng lâu càng tốt, đặc biệt với DirectQuery và Incremental Refresh. `View Native Query` là một tín hiệu hữu ích nhưng không phải phép kiểm tra tuyệt đối cho mọi connector.

---

*📌 Tài liệu được tổng hợp cho kỳ thi PL-300 — Microsoft Power BI Data Analyst Associate*  
*Cập nhật theo PL-300 skills measured 20/04/2026 và Microsoft Learn đến 09/08/2026.*
