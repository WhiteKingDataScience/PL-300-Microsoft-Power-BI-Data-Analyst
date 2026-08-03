# PL-300 — CHANGELOG BẢN HIỆU CHỈNH 2026

> Ngày: 03/08/2026  
> Nguồn chuẩn: Microsoft Learn và PL-300 skills measured có hiệu lực từ 20/04/2026.

## Các thay đổi có ảnh hưởng trực tiếp đến đáp án thi

- Sửa giới hạn Import: 1 GB là giới hạn mặc định của toàn semantic model ở Pro/shared capacity, không phải mỗi table.
- Sửa data type ID: chọn theo bản chất dữ liệu; surrogate key số thường dùng Whole Number, mã có chữ/số 0 đầu dùng Text.
- Sửa yêu cầu Copilot: cần paid Fabric F2+ hoặc Power BI Premium P1+; Pro/PPU đơn lẻ không đủ.
- Cập nhật Calculation Groups: tạo được trực tiếp trong Model view.
- Cập nhật Visual Calculations và ví dụ `COLLAPSEALL`.
- Cập nhật Automatic Page Refresh theo storage mode và loại capacity.
- Sửa Incremental Refresh: hỗ trợ Pro, PPU, Premium và Embedded; real-time DirectQuery partition có yêu cầu cao hơn.
- Sửa My Workspace và licensing/free-viewer rules.
- Sửa Data Alerts: gauge/KPI/card dashboard tiles; không dùng quy tắc “Import only” tuyệt đối.
- Sửa RLS: user không thuộc role thường thấy no data; DAX string comparison mặc định case-insensitive; Microsoft 365 groups không hỗ trợ làm RLS role membership.
- Bổ sung Lineage View và hai Power BI Embedded scenarios.
- Cập nhật scaled score 700, Microsoft Learn trong phòng thi và Q&A retirement tháng 12/2026.

## Nguồn Microsoft chính

- https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300
- https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction
- https://learn.microsoft.com/en-us/power-bi/transform-model/calculation-groups
- https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-visual-calculations-overview
- https://learn.microsoft.com/en-us/power-bi/connect-data/incremental-refresh-overview
- https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security
- https://learn.microsoft.com/en-us/power-bi/explore-reports/end-user-alerts
- https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-automatic-page-refresh
- https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports
- https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience
