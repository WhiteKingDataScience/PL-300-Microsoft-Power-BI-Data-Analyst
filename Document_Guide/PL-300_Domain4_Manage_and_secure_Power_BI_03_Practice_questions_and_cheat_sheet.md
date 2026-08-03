# PL-300 Domain 4 - Manage and secure Power BI - 03 - Practice questions and cheat sheet

> **Domain:** Manage and secure Power BI (15-20%)  
> **Blueprint áp dụng:** PL-300, skills measured từ **20/04/2026**  
> **Cập nhật tài liệu:** 09/08/2026  
> **Cách học:** Đọc phần giải thích, tự thao tác trong Power BI, sau đó làm câu hỏi tình huống mà không nhìn đáp án.


## Objective chính thức được bao phủ

- Ôn và kiểm tra tổng hợp tất cả objective của Domain 4 bằng câu hỏi tình huống.

## Nguồn Microsoft chính thức nên mở song song

- [PL-300 Study Guide - blueprint hiện hành](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Power BI learning path - Manage and secure Power BI](https://learn.microsoft.com/en-us/training/paths/manage-secure-power-bi/)

> [!NOTE]
> Các bullet trong blueprint minh họa cách Microsoft đánh giá kỹ năng; đề thi có thể hỏi các chủ đề liên quan. Không học thuộc thao tác đơn lẻ: hãy hiểu **khi nào dùng**, **vì sao chọn**, **giới hạn**, và **ảnh hưởng đến mô hình/bảo mật/hiệu năng**.

---

# 3. CÂU HỎI THI MÔ PHỎNG

> Câu hỏi dùng thuật ngữ tiếng Anh để luyện đọc scenario; đây là câu tự luyện, không phải câu thi thật. Giải thích bằng tiếng Việt.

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
> **Lưu ý**: Data Alerts được đặt trên tile **gauge, KPI hoặc card** đã pin từ report vào dashboard và được đánh giá khi dữ liệu được cập nhật. Không học thuộc “Import only”: visual phù hợp từ streaming semantic model cũng có thể hỗ trợ alert; custom streaming tile tạo trực tiếp trên dashboard thì không.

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
> - **Certified (B)** thể hiện semantic model đã đạt tiêu chuẩn chất lượng của tổ chức; chỉ nhóm reviewer do admin ủy quyền mới certify. Endorsed content được gắn badge và được ưu tiên trong tìm kiếm.
> - **Promoted (C)** cũng tốt nhưng chỉ là self-endorsement — không có xác nhận chính thức từ governance team.
>
> Vì scenario nói "data team has **verified and approved**" → đây là quy trình formal → dùng **Certify**.
>
> Certify yêu cầu: Power BI admin phải authorize người dùng hoặc group nào có thể certify content. Nếu người chưa có access cũng phải tìm thấy model, Admin/Member còn cần đánh dấu model đã endorsed là **discoverable**, và tenant phải bật discovery settings.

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
**D.** Create a matching role in Microsoft Entra ID  

**✅ Correct Answer: B**

> **Giải thích**: Có hai bước để RLS hoạt động:
>
> **Bước 1** (trong Desktop): Tạo RLS roles và DAX filters → ✅ Đã làm
>
> **Bước 2** (trong Service): **Gán users/groups vào role**:
> ```
> Power BI Service → Semantic model → Security →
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
> - Gán label **"Confidential"** (hoặc label tương ứng trong tenant) có policy bảo vệ phù hợp vào semantic model
> - Khi user export ra Excel/PDF: Label được **kế thừa** vào file export
> - Nếu policy của label cấu hình encryption/usage rights cho định dạng xuất tương ứng, file tiếp tục bị giới hạn cho người được phép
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

> **Giải thích**: **Sensitivity Label Inheritance upon creation** áp dụng label từ semantic model cho report mới được tạo dựa trên model đó.
>
> Inheritance tự động không ghi đè label gán thủ công và không thay một label hiện có bằng label ít hạn chế hơn.
>
> Nếu semantic model có "Highly Confidential" → report mới tạo từ model sẽ mặc định kế thừa label đó.
>
> Người dùng có thể đổi label thủ công nếu có usage rights và policy cho phép; tổ chức có thể yêu cầu justification khi hạ label. Không nhầm thao tác thủ công này với quy tắc inheritance tự động.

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
> Semantic model → Settings → Permissions → 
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
> **Lưu ý về quyền:** Contributor không quản lý workspace membership và cũng không publish app mới. Trong thực tế, Contributor cần phối hợp với Member/Admin để publish app; Contributor chỉ có thể **Update app** khi Admin đã ủy quyền. Câu hỏi này chọn phương pháp phân phối, không khẳng định Contributor tự cấp quyền được.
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
| Publish/unpublish App | ✅ | ✅ | ❌ | ❌ |
| Update App | ✅ | ✅ | Nếu Admin ủy quyền | ❌ |
| Share items (mặc định theo role) | ✅ | ✅ | ❌ | ❌ |
| Add/remove bất kỳ workspace role nào | ✅ | ❌ | ❌ | ❌ |
| Add user với role bằng/thấp hơn | ✅ | ✅ | ❌ | ❌ |
| Delete workspace | ✅ | ❌ | ❌ | ❌ |
| Bypass RLS | ✅ | ✅ | ✅ | ❌ |

> **RLS và workspace role:** Admin/Member/Contributor có edit permission nên không bị RLS giới hạn. Viewer bị RLS khi xem trong workspace; RLS cũng có thể áp dụng cho người tiêu thụ qua App hoặc direct share mà không cần cấp workspace role.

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
3. ✅ Gán users/groups vào roles trong **Semantic model → Security**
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
*Cập nhật theo PL-300 skills measured 20/04/2026 và Microsoft Learn đến 09/08/2026.*
