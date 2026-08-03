# PL-300 Microsoft Power BI Data Analyst — Study Guide & Lab Repository

> Bộ tài liệu ôn thi bằng tiếng Việt, giữ nguyên các thuật ngữ Power BI/DAX/Power Query quan trọng bằng English để luyện đúng ngôn ngữ giao diện và đề thi.

[![PL-300](https://img.shields.io/badge/PL--300-Power%20BI%20Data%20Analyst-blue?style=for-the-badge&logo=microsoft)](https://learn.microsoft.com/en-us/credentials/certifications/data-analyst-associate/)
[![Blueprint](https://img.shields.io/badge/Blueprint-20%20Apr%202026-brightgreen?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
[![Guides](https://img.shields.io/badge/Guides-19%20Markdown-orange?style=for-the-badge)](Document_Guide/)
[![Practice](https://img.shields.io/badge/Practice-80%20domain%20%2B%2060%20mock-red?style=for-the-badge)](Document_Guide/PL-300_Domain0_Exam_mastery_03_Cross_domain_labs_and_mock_exam.md)

---

## README này dùng để làm gì?

Đây là điểm bắt đầu duy nhất của repository. Nội dung được tổ chức theo blueprint PL-300 hiện hành, gồm:

- **Domain0**: mục lục, ma trận bao phủ, kế hoạch ôn, lab tích hợp và mock exam.
- **Domain1–4**: bốn domain chính của kỳ thi, mỗi objective có file học riêng và file practice/cheat sheet.
- **Lab assets**: các file `.pbix`, `.xlsx`, `.csv/.zip`, tài liệu M và DAX có sẵn trong thư mục gốc.

> Bộ tài liệu đủ làm giáo trình chính nhưng không phải đề thi thật và không thể bảo đảm mọi câu hỏi tương lai. Microsoft có thể hỏi các chủ đề liên quan, thay đổi giao diện hoặc cập nhật blueprint. Hãy dùng hands-on và readiness gate thay cho việc chỉ đọc tài liệu.

## 1. Thông tin kỳ thi hiện hành

Theo [PL-300 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300), blueprint hiện hành đo kỹ năng từ **20/04/2026** và được cập nhật lần gần nhất **20/03/2026**:

| Domain | Tỷ trọng |
|---|---:|
| Prepare the data | 25–30% |
| Model the data | 25–30% |
| Visualize and analyze the data | 25–30% |
| Manage and secure Power BI | 15–20% |

Một số điểm cần nhớ:

- Điểm đậu là **700/1.000 scaled score**, không đồng nghĩa đúng 70% câu hỏi. [Microsoft Exam Scoring](https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports)
- Thời lượng hiện tại là **100 phút**; đề có thể có interactive components. [Trang chứng chỉ PL-300](https://learn.microsoft.com/en-us/credentials/certifications/data-analyst-associate/)
- Các ngôn ngữ thi hiện được liệt kê trên trang chứng chỉ; tiếng Việt không nằm trong danh sách hiện tại. Nếu cần hỗ trợ ngôn ngữ/thời gian, kiểm tra [Exam accommodations](https://learn.microsoft.com/en-us/credentials/certifications/request-accommodations) trước khi đặt lịch.
- Tỷ trọng là khoảng, không phải số câu cố định; không nên suy ra số câu đúng chỉ từ tỷ trọng domain.

## 2. Bắt đầu từ đâu?

1. Đọc [README, ma trận bao phủ và mục lục Domain0](Document_Guide/PL-300_Domain0_Exam_readiness_00_README_and_coverage_matrix.md).
2. Đọc [định dạng thi và kế hoạch ba tuần](Document_Guide/PL-300_Domain0_Exam_readiness_02_Exam_format_and_three_week_plan.md) để lập lịch học phù hợp.
3. Học từng objective, mở Power BI Desktop và làm lại thao tác.
4. Làm practice questions sau hands-on; ghi lỗi theo mẫu `Tình huống | Đáp án đã chọn | Vì sao sai | Quy tắc đúng`.
5. Kết thúc bằng [lab và mock exam xuyên domain](Document_Guide/PL-300_Domain0_Exam_mastery_03_Cross_domain_labs_and_mock_exam.md) và [Microsoft Practice Assessment](https://learn.microsoft.com/en-us/credentials/certifications/data-analyst-associate/practice/assessment?assessment-type=practice&assessmentId=48&practice-assessment-type=certification).

## 3. Bản đồ tài liệu theo Domain

### Domain1 — Prepare the data

| Nội dung | File |
|---|---|
| Get or connect to data | [01 — Get or connect to data](Document_Guide/PL-300_Domain1_Prepare_data_01_Get_or_connect_to_data.md) |
| Profile and clean the data | [02 — Profile and clean the data](Document_Guide/PL-300_Domain1_Prepare_data_02_Profile_and_clean_the_data.md) |
| Transform and load the data | [03 — Transform and load the data](Document_Guide/PL-300_Domain1_Prepare_data_03_Transform_and_load_the_data.md) |
| Practice questions and cheat sheet | [04 — Practice questions](Document_Guide/PL-300_Domain1_Prepare_data_04_Practice_questions_and_cheat_sheet.md) — 18 câu |

Trọng tâm: connectors, credentials/privacy levels, Import/DirectQuery/Direct Lake, parameters, profiling, data types, M transformations, folding, Merge/Append, keys, Reference/Duplicate và query loading.

### Domain2 — Model the data

| Nội dung | File |
|---|---|
| Design and implement data model | [01 — Design and implement](Document_Guide/PL-300_Domain2_Model_data_01_Design_and_implement_data_model.md) |
| Create model calculations with DAX | [02 — DAX calculations](Document_Guide/PL-300_Domain2_Model_data_02_Create_model_calculations_with_DAX.md) |
| Optimize model performance | [03 — Optimize performance](Document_Guide/PL-300_Domain2_Model_data_03_Optimize_model_performance.md) |
| Practice questions and cheat sheet | [04 — Practice questions](Document_Guide/PL-300_Domain2_Model_data_04_Practice_questions_and_cheat_sheet.md) — 20 câu |

Trọng tâm: star schema, role-playing dimensions, cardinality/cross-filter, date table, calculated columns/tables, filter context, `CALCULATE`, time intelligence, statistics, semi-additive measures, quick measures, calculation groups, Performance Analyzer và DAX query view.

### Domain3 — Visualize and analyze the data

| Nội dung | File |
|---|---|
| Create reports | [01 — Create reports](Document_Guide/PL-300_Domain3_Visualize_and_analyze_data_01_Create_reports.md) |
| Enhance usability and storytelling | [02 — Usability and storytelling](Document_Guide/PL-300_Domain3_Visualize_and_analyze_data_02_Enhance_usability_and_storytelling.md) |
| Identify patterns and trends | [03 — Patterns and trends](Document_Guide/PL-300_Domain3_Visualize_and_analyze_data_03_Identify_patterns_and_trends.md) |
| Practice questions and cheat sheet | [04 — Practice questions](Document_Guide/PL-300_Domain3_Visualize_and_analyze_data_04_Practice_questions_and_cheat_sheet.md) — 22 câu |

Trọng tâm: visual selection, formatting, filtering/slicing, themes, conditional formatting, Copilot narrative/report page, visual calculations, bookmarks, tooltips, interactions, navigation, sorting, sync slicers, Selection pane, drillthrough, export, mobile, personalization, accessibility, Analyze, AI visuals, forecasting, anomalies và automatic page refresh.

### Domain4 — Manage and secure Power BI

| Nội dung | File |
|---|---|
| Create/manage workspaces and assets | [01 — Workspaces and assets](Document_Guide/PL-300_Domain4_Manage_and_secure_Power_BI_01_Create_and_manage_workspaces_and_assets.md) |
| Secure and govern Power BI items | [02 — Secure and govern](Document_Guide/PL-300_Domain4_Manage_and_secure_Power_BI_02_Secure_and_govern_Power_BI_items.md) |
| Practice questions and cheat sheet | [03 — Practice questions](Document_Guide/PL-300_Domain4_Manage_and_secure_Power_BI_03_Practice_questions_and_cheat_sheet.md) — 20 câu |

Trọng tâm: workspace roles, apps, publish/import/update, dashboards, distribution, subscriptions, data alerts, endorsement, gateway, semantic model scheduled refresh, item-level access, Build permission, RLS, group membership và sensitivity labels.

### Domain0 — Điều hướng và luyện tích hợp

| Mục đích | File |
|---|---|
| Mục lục và ma trận 78 bullet | [00 — README and coverage matrix](Document_Guide/PL-300_Domain0_Exam_readiness_00_README_and_coverage_matrix.md) |
| Readiness gate và kế hoạch học | [01 — Readiness gate and study plan](Document_Guide/PL-300_Domain0_Exam_readiness_01_Readiness_gate_and_study_plan.md) |
| Định dạng thi và kế hoạch ba tuần | [02 — Exam format and plan](Document_Guide/PL-300_Domain0_Exam_readiness_02_Exam_format_and_three_week_plan.md) |
| Lab, case study và mock | [03 — Cross-domain labs and mock exam](Document_Guide/PL-300_Domain0_Exam_mastery_03_Cross_domain_labs_and_mock_exam.md) — 60 câu |

## 4. Câu hỏi luyện tập

- **80 câu theo domain**: Domain1 có 18, Domain2 có 20, Domain3 có 22, Domain4 có 20.
- **60 câu mock xuyên domain**: do repository tự biên soạn để luyện scenario, không phải câu hỏi thật và không được Microsoft phát hành.
- Mock có lời giải bằng tiếng Việt, nhưng câu hỏi giữ nhiều thuật ngữ English để luyện cách đọc đề.
- Phân bố đáp án của mock chỉ phục vụ luyện tập, không được hiệu chỉnh theo psychometric model.

## 5. Lab và dữ liệu thực hành

Các assets trong thư mục gốc:

| Nhóm | File tiêu biểu | Mục đích |
|---|---|---|
| Power BI Desktop labs | `Level3.pbix`, `Level4.pbix`, `Level05to07.pbix`, `Level8.pbix`, `EndOfLevel2.200429.pbix` | Power Query, model, DAX, visuals, bookmarks, RLS |
| Excel data | `PowerBIData.xlsx`, `SourceDataf.xlsx` | Data preparation và modeling |
| Monthly CSV | `Monthly+CSV+Files+-+Dot.zip`, `Monthly+csv+files+-+comma.zip` | Combine files, locale, Append và parameters |
| Reference | `DAXFunctions231102.xlsb`, `MFunctions191009.pdf`, `PowerBI200630.pdf` | Tra cứu hàm và thực hành bổ sung |

Quy trình tối thiểu cho mỗi lab:

1. Mở file nguồn hoặc PBIX trong Power BI Desktop hiện hành.
2. Tự làm lại thao tác theo guide, không chỉ xem kết quả đã có.
3. Kiểm tra data type, relationship, filter context, performance và security.
4. Ghi lại lỗi và nguyên nhân vào error log.

## 6. Cập nhật Power BI/Fabric cần đọc đúng ngữ cảnh

- **Direct Lake**: phân biệt `Direct Lake on OneLake` và `Direct Lake on SQL`; không học thuộc rằng mọi Direct Lake đều hoặc luôn fallback sang DirectQuery.
- **Copilot**: capability và điều kiện phụ thuộc tenant/capacity/region; tài liệu hiện hành đề cập paid Fabric capacity, Power BI Premium capacity hoặc Fabric Copilot capacity. Luôn kiểm tra effective settings trước ngày thi.
- **Visual calculations, calculation groups và DAX query view**: được đưa vào các objective hiện hành; hãy thực hành trên model thật.
- **Q&A**: Microsoft đã thông báo Q&A experiences sẽ sunset vào tháng 12/2026; vẫn nhận diện Q&A khi gặp câu hỏi, nhưng ưu tiên objective và capability hiện hành.
- **Semantic model**: đây là tên sản phẩm hiện dùng; một số tài liệu/UI cũ vẫn gọi là `dataset`.
- **Deployment Pipelines, Git, Dataflows Gen2 và ALM**: hữu ích để mở rộng kiến thức Fabric nhưng không được coi là các bullet PL-300 độc lập ngoài ma trận chính.

## 7. Lộ trình khuyến nghị

### Sprint 14 ngày để củng cố kiến thức trước kỳ thi

Ưu tiên thực hành: **Transform and load → DAX calculations → Usability/storytelling → Manage and secure**, sau đó duy trì các objective còn lại. Dùng checklist và readiness gate trong các guide Domain0 để theo dõi tiến độ.

### Kế hoạch ba tuần cho người học từ đầu

Đọc theo thứ tự Domain1 → Domain2 → Domain3 → Domain4, mỗi ngày có hands-on và error log; dùng [Exam format and three-week plan](Document_Guide/PL-300_Domain0_Exam_readiness_02_Exam_format_and_three_week_plan.md) để theo dõi tiến độ.

### Readiness gate trước khi đặt lịch

- Hai mixed mock liên tiếp đạt **≥80%**, cách nhau ít nhất một ngày.
- Bộ câu hỏi của các skill trọng tâm đạt **≥85%**.
- Hoàn thành các lab M/DAX và thao tác Power BI không nhìn hướng dẫn.
- Giải thích được vì sao các phương án sai, không chỉ nhớ đáp án đúng.
- Đã kiểm tra lại Study Guide có phiên bản mới hơn chưa.

## 8. Tài nguyên Microsoft chính thức

- [PL-300 Study Guide và change log](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Trang chứng chỉ Power BI Data Analyst Associate](https://learn.microsoft.com/en-us/credentials/certifications/data-analyst-associate/)
- [Practice Assessment](https://learn.microsoft.com/en-us/credentials/certifications/data-analyst-associate/practice/assessment?assessment-type=practice&assessmentId=48&practice-assessment-type=certification)
- [Exam sandbox](https://aka.ms/examdemo)
- [Exam scoring and score reports](https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports)
- [Power BI documentation](https://learn.microsoft.com/en-us/power-bi/)
- [Power Query documentation](https://learn.microsoft.com/en-us/power-query/)
- [DAX function reference](https://learn.microsoft.com/en-us/dax/dax-function-reference)

## 9. Quy ước tên file

Các guide theo domain dùng mẫu:

    PL-300_Domain<N>_<Tên_domain>_<NN>_<Tên_nội_dung>.md

`Domain0` dành cho tài liệu xuyên domain; `Domain1`–`Domain4` tương ứng bốn domain thi. Tên file dùng English không dấu để dễ tìm kiếm và tương thích tốt với Git; nội dung giải thích chủ yếu bằng tiếng Việt có dấu.

Các file aggregate cũ (`00_Exam_Readiness_and_Study_Plan.md`, `01_Prepare_the_Data.md`, …, `05_PL-300_Exam_Mastery_Supplement.md`) đã được thay bằng cấu trúc mới.

## 10. Ghi chú về phạm vi

- README chỉ mô tả cấu trúc và cách sử dụng repository.
- Các practice questions và mock exam là nội dung tự biên soạn, không sao chép câu hỏi thi thật.
- M/DAX examples đã được kiểm tra cấu trúc và giải thích; hãy chạy lại trong Power BI Desktop vì behavior có thể phụ thuộc version, source và capacity.

Chúc bạn học theo objective, thực hành thật và đạt PL-300. 🎓
