# PL-300 - Mục lục, phạm vi và ma trận bao phủ kỳ thi

> **Phiên bản blueprint:** skills measured từ **20/04/2026**  
> **Ngày đối chiếu:** 09/08/2026  
> **Nguồn chuẩn:** [Microsoft PL-300 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)

## Kết luận đánh giá

Trước khi cập nhật, bộ tài liệu đã có lượng kiến thức tốt và bám khá sát bốn domain, nhưng **chưa tối ưu để ôn thi hiệu quả** vì:

- mỗi domain bị gom vào một file rất dài, khó học theo objective;
- nguồn Microsoft chỉ tập trung ở cuối một vài file, khó kiểm chứng ngay khi học;
- chưa có ma trận chứng minh toàn bộ objective hiện hành đã được bao phủ;
- chưa biến phạm vi objective thành thứ tự ưu tiên học và readiness gate;
- một số nội dung 2026 cần diễn đạt chính xác hơn, nhất là hai biến thể Direct Lake và trải nghiệm Copilot mới;
- mock exam hiện có hữu ích để luyện kiến thức nhưng không thể đại diện chính xác độ khó, cách chấm điểm hoặc toàn bộ câu hỏi thi thật.

Sau lần cập nhật này, các file theo domain **bao phủ toàn bộ objective công khai** của blueprint 20/04/2026, có ví dụ M/DAX, câu hỏi tình huống, cheat sheet, lab và liên kết Microsoft Learn theo từng chủ đề. Tuy vậy, không một bộ tài liệu tĩnh nào có thể bảo đảm trả lời “mọi câu hỏi” tương lai: Microsoft có thể hỏi chủ đề liên quan, thay đổi giao diện, hoặc cập nhật exam. Hãy dùng readiness gate ở cuối tài liệu chiến lược thay cho cảm giác “đã đọc hết”.

## Cách dùng bộ tài liệu

1. Đọc file theo đúng objective, không đọc liền một domain chỉ để hoàn thành số trang.
2. Sau mỗi objective, mở Power BI và làm lại thao tác mà không nhìn hướng dẫn.
3. Ghi mọi lỗi vào error log gồm bốn cột: `Tình huống | Đáp án đã chọn | Vì sao sai | Quy tắc đúng`.
4. Chỉ mở file câu hỏi sau khi đã làm được phần hands-on.
5. Trước khi đặt lịch thi, kiểm tra blueprint Microsoft một lần nữa và đạt readiness gate trong checklist ôn tập.

## Tỷ trọng kỳ thi hiện hành

| Domain | Tỷ trọng | Ý nghĩa khi ôn |
|---|---:|---|
| Prepare the data | 25-30% | Power Query, kết nối, profiling, transform và load |
| Model the data | 25-30% | Data model, relationships, DAX và performance |
| Visualize and analyze the data | 25-30% | Report, storytelling, analytics, AI/Copilot |
| Manage and secure Power BI | 15-20% | Workspace, app, refresh, permissions, RLS, governance |

> Tỷ trọng là khoảng, không phải số câu cố định. Điểm 700 là **scaled score**, không đồng nghĩa phải đúng đúng 70% câu hỏi.

## Ma trận bao phủ và thứ tự file

### Domain 1 - Prepare the data

| Objective | File học chính | Trạng thái |
|---|---|---|
| Get or connect to data | [01 - Get or connect to data](./PL-300_Domain1_Prepare_data_01_Get_or_connect_to_data.md) | Đủ 4/4 bullet |
| Profile and clean the data | [02 - Profile and clean the data](./PL-300_Domain1_Prepare_data_02_Profile_and_clean_the_data.md) | Đủ 3/3 bullet |
| Transform and load the data | [03 - Transform and load the data](./PL-300_Domain1_Prepare_data_03_Transform_and_load_the_data.md) | Đủ 10/10 bullet - ưu tiên luyện tập |
| Luyện tập | [04 - Questions and cheat sheet](./PL-300_Domain1_Prepare_data_04_Practice_questions_and_cheat_sheet.md) | Câu hỏi + tóm tắt |

### Domain 2 - Model the data

| Objective | File học chính | Trạng thái |
|---|---|---|
| Design and implement a data model | [01 - Design and implement](./PL-300_Domain2_Model_data_01_Design_and_implement_data_model.md) | Đủ 5/5 bullet |
| Create model calculations by using DAX | [02 - Model calculations with DAX](./PL-300_Domain2_Model_data_02_Create_model_calculations_with_DAX.md) | Đủ 8/8 bullet - ưu tiên luyện tập |
| Optimize model performance | [03 - Optimize performance](./PL-300_Domain2_Model_data_03_Optimize_model_performance.md) | Đủ 3/3 bullet |
| Luyện tập | [04 - Questions and cheat sheet](./PL-300_Domain2_Model_data_04_Practice_questions_and_cheat_sheet.md) | Câu hỏi + DAX patterns |

### Domain 3 - Visualize and analyze the data

| Objective | File học chính | Trạng thái |
|---|---|---|
| Create reports | [01 - Create reports](./PL-300_Domain3_Visualize_and_analyze_data_01_Create_reports.md) | Đủ 11/11 bullet |
| Enhance reports for usability and storytelling | [02 - Usability and storytelling](./PL-300_Domain3_Visualize_and_analyze_data_02_Enhance_usability_and_storytelling.md) | Đủ 13/13 bullet - ưu tiên luyện tập |
| Identify patterns and trends | [03 - Patterns and trends](./PL-300_Domain3_Visualize_and_analyze_data_03_Identify_patterns_and_trends.md) | Đủ 6/6 bullet |
| Luyện tập | [04 - Questions and cheat sheet](./PL-300_Domain3_Visualize_and_analyze_data_04_Practice_questions_and_cheat_sheet.md) | Câu hỏi + tóm tắt |

### Domain 4 - Manage and secure Power BI

| Objective | File học chính | Trạng thái |
|---|---|---|
| Create and manage workspaces and assets | [01 - Workspaces and assets](./PL-300_Domain4_Manage_and_secure_Power_BI_01_Create_and_manage_workspaces_and_assets.md) | Đủ 9/9 bullet |
| Secure and govern Power BI items | [02 - Secure and govern](./PL-300_Domain4_Manage_and_secure_Power_BI_02_Secure_and_govern_Power_BI_items.md) | Đủ 6/6 bullet |
| Luyện tập | [03 - Questions and cheat sheet](./PL-300_Domain4_Manage_and_secure_Power_BI_03_Practice_questions_and_cheat_sheet.md) | Câu hỏi + tóm tắt |

### Tài liệu xuyên domain

- [Readiness gate và kế hoạch học](./PL-300_Domain0_Exam_readiness_01_Readiness_gate_and_study_plan.md)
- [Định dạng thi và kế hoạch ba tuần](./PL-300_Domain0_Exam_readiness_02_Exam_format_and_three_week_plan.md)
- [Lab, case study và mock exam xuyên domain](./PL-300_Domain0_Exam_mastery_03_Cross_domain_labs_and_mock_exam.md)

## Những cập nhật cần đặc biệt nhớ trong bản 2026

- Blueprint hiện hành có hiệu lực từ 20/04/2026; thay đổi nhỏ nằm ở Get or connect to data, Enhance reports for usability and storytelling, và Create and manage workspaces and assets.
- Direct Lake phải được phân biệt theo **Direct Lake on OneLake** và **Direct Lake on SQL**. Không được học thuộc câu “Direct Lake luôn fallback sang DirectQuery”.
- Create reports bao gồm narrative bằng Copilot, tạo/suggest report page bằng Copilot và visual calculations bằng DAX.
- Model calculations bao gồm calculation groups; Optimize model performance nêu rõ DAX query view.
- Copilot thay đổi nhanh. Học đúng capability và điều kiện theo scenario; không suy diễn rằng mọi tính năng AI đều GA hoặc đều Preview.
- Microsoft thông báo Power BI Q&A experiences đi tới sunset tháng 12/2026. Vẫn nhận diện Q&A nếu gặp, nhưng ưu tiên objective hiện hành và Copilot.

## Nguồn chính thức bắt buộc kiểm tra trước ngày thi

- [PL-300 Study Guide và change log](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)
- [Trang chứng chỉ Power BI Data Analyst Associate](https://learn.microsoft.com/en-us/credentials/certifications/data-analyst-associate/)
- [Practice Assessment chính thức](https://learn.microsoft.com/en-us/credentials/certifications/data-analyst-associate/practice/assessment?assessment-type=practice&assessmentId=48&practice-assessment-type=certification)
- [Power BI documentation](https://learn.microsoft.com/en-us/power-bi/)
- [Power Query documentation](https://learn.microsoft.com/en-us/power-query/)
- [DAX reference](https://learn.microsoft.com/en-us/dax/)

## Quy ước tên file

Các file học theo domain dùng mẫu:

```text
PL-300_Domain<N>_<Tên_domain>_<NN>_<Tên_nội_dung>.md
```

`Domain0` dành cho mục lục, chiến lược, lab và mock exam xuyên domain. Tên file dùng English không dấu để tương thích tốt với terminal, Git và hyperlink; nội dung bên trong chủ yếu bằng tiếng Việt có dấu.
