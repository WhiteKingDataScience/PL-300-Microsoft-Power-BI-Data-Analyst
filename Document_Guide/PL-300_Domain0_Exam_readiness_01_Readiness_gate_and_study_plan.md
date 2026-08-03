# PL-300 Domain 0 - Readiness gate và kế hoạch học

> **Blueprint áp dụng:** skills measured từ 20/04/2026  
> **Phạm vi:** template ôn tập tổng quát cho người chuẩn bị thi.

## 1. Cách sử dụng

- Làm practice questions và hands-on trước khi tự đánh giá readiness.
- Gắn từng lỗi vào đúng objective trong [ma trận bao phủ](./PL-300_Domain0_Exam_readiness_00_README_and_coverage_matrix.md).
- Ưu tiên sửa lỗi lặp lại, không học thuộc đáp án của một bộ câu hỏi.
- Dùng readiness gate ở cuối file để quyết định đã đủ sẵn sàng hay cần kéo dài sprint.

## 2. Các skill nên ưu tiên củng cố

1. **Transform and load the data** — objective rộng, nhiều thao tác Power Query cần làm bằng tay.
2. **Create model calculations by using DAX** — cần hiểu context, không chỉ nhớ cú pháp.
3. **Enhance reports for usability and storytelling** — cần thực hành chuỗi hành vi người dùng.
4. **Manage and secure Power BI** — chốt các decision rules về roles, apps, gateway, refresh và RLS.

Thứ tự này là khuyến nghị học tập tổng quát theo phạm vi, độ rộng và tính thực hành của objective.

## 3. Phân bổ thời gian ôn tập

| Trọng tâm | Tỷ lệ thời gian | Vì sao |
|---|---:|---|
| Transform and load the data | 25% | Objective rộng, nhiều thao tác Power Query |
| Model calculations with DAX | 25% | Dễ sai do context hơn là do cú pháp |
| Usability and storytelling | 20% | Cần nhớ chuỗi cấu hình và user experience |
| Manage and secure Power BI | 15% | Nhiều decision rules có thể luyện nhanh |
| Duy trì các objective còn lại | 15% | Giữ độ phủ đều bốn domain |

Nếu mỗi ngày có 2 giờ, hãy dành khoảng 75 phút cho hands-on, 30 phút cho câu hỏi tình huống và 15 phút cập nhật error log.

## 4. Kế hoạch sprint 14 ngày

| Ngày | Trọng tâm | Kết quả phải tạo ra |
|---:|---|---|
| 1 | Diagnostic không xem tài liệu | Làm 30 câu mixed; tạo error log theo objective |
| 2 | Data types, profiling, null/error | Query sạch với type/locale đúng; giải thích `null` khác `error` |
| 3 | Pivot/unpivot/transpose, group | Tự biến bảng wide thành star-friendly long format |
| 4 | Merge/append, keys, reference/duplicate | Dựng staging queries, tắt Enable load đúng nơi, kiểm tra folding |
| 5 | Star schema, relationship, date table | Model một fact và ít nhất ba dimensions; giải thích filter direction |
| 6 | DAX context và `CALCULATE` | Viết base measures, filtered measures; nói thành lời filter context |
| 7 | Time intelligence, semi-additive | Viết YTD, PY, YoY%, closing balance và giải thích date table |
| 8 | Calculated column/table, quick measure, calculation group | Chọn đúng nơi tính; tạo một calculation group cho time intelligence |
| 9 | Bookmarks, Selection pane, navigation | Tạo menu + nút Back, bookmark data/display đúng mục đích |
| 10 | Tooltip, interactions, sync slicers, drillthrough | Hoàn thành luồng xem tổng quan -> drillthrough -> quay lại |
| 11 | Mobile, accessibility, export, APR | Mobile layout; alt text; tab order; phân biệt scheduled/APR |
| 12 | Workspace, app, gateway, refresh, permissions, RLS | Vẽ decision table ai được xem/sửa/build và khi nào cần gateway |
| 13 | Official Practice Assessment + sửa lỗi | Không chỉ xem đáp án: gắn từng lỗi về đúng objective và làm lại lab |
| 14 | Mixed mock có bấm giờ + readiness gate | Quyết định đã sẵn sàng hay kéo dài thêm 7 ngày dựa trên bằng chứng |

## 5. Checklist hands-on cho các skill trọng tâm

### Transform and load the data

- [ ] Đổi type đúng locale và giải thích vì sao type phải đặt sớm.
- [ ] Tạo Custom/Conditional/Index column; tách/gộp/replace text.
- [ ] Group By một và nhiều aggregation.
- [ ] Pivot, Unpivot selected columns, Unpivot other columns, Transpose.
- [ ] Parse JSON/list/record thành table.
- [ ] Tạo fact/dimension và surrogate/composite key khi cần.
- [ ] Chọn Reference hay Duplicate và giải thích dependency/refresh impact.
- [ ] Chọn đúng join kind trong Merge; phân biệt Merge với Append.
- [ ] Dùng staging query và tắt Enable load đúng nơi.
- [ ] Kiểm tra View Native Query/folding indicator; biết step nào thường phá folding.

File học: [Transform and load the data](./PL-300_Domain1_Prepare_data_03_Transform_and_load_the_data.md).

### Create model calculations by using DAX

- [ ] Phân biệt measure, calculated column, calculated table và visual calculation.
- [ ] Giải thích row context, filter context và context transition.
- [ ] Viết `SUM`, `COUNTROWS`, `DISTINCTCOUNT`, `AVERAGE`, các iterator `X`.
- [ ] Dùng `CALCULATE` với predicate, `FILTER`, `KEEPFILTERS`, `REMOVEFILTERS`.
- [ ] Viết YTD, previous year, YoY và rolling period trên date table hợp lệ.
- [ ] Viết semi-additive measure như closing balance.
- [ ] Tạo quick measure nhưng đọc/kiểm tra DAX được sinh ra.
- [ ] Tạo calculation group và hiểu precedence/format string ở mức kỳ thi.

File học: [Create model calculations with DAX](./PL-300_Domain2_Model_data_02_Create_model_calculations_with_DAX.md).

### Enhance reports for usability and storytelling

- [ ] Bookmark: phân biệt Data, Display, Current page, Selected visuals.
- [ ] Kết hợp Bookmark pane + Selection pane để làm show/hide và navigation.
- [ ] Tạo report page tooltip và gán đúng visual/field.
- [ ] Edit interactions: Filter, Highlight, None.
- [ ] Sync slicers và cấu hình visible theo page.
- [ ] Drillthrough page, giữ filter context và dùng Back button.
- [ ] Kiểm soát export; hiểu report setting khác tenant setting.
- [ ] Mobile layout, alt text, tab order, màu sắc/contrast và keyboard flow.
- [ ] Phân biệt automatic page refresh với semantic model scheduled refresh.

File học: [Enhance usability and storytelling](./PL-300_Domain3_Visualize_and_analyze_data_02_Enhance_usability_and_storytelling.md).

## 6. Decision rules cần thuộc bằng hiểu biết

- Cần tốc độ tương tác cao, dữ liệu vừa capacity, chấp nhận refresh -> **Import**.
- Dữ liệu phải gần real-time hoặc quá lớn để import, nguồn chịu được tải -> **DirectQuery**.
- Dữ liệu Fabric/OneLake và scenario phù hợp -> cân nhắc **Direct Lake**, đọc rõ biến thể on OneLake/on SQL.
- Nối thêm hàng cùng schema -> **Append**; nối thêm cột theo key -> **Merge**.
- Logic thay đổi theo filter context -> **Measure**; giá trị cố định theo từng row lúc refresh -> **Calculated column**.
- End users tiêu thụ gói nội dung ổn định -> **App**; cộng tác tạo nội dung -> **Workspace**.
- On-premises source được Power BI Service refresh/query -> thường cần **gateway**; cloud source thường không.
- RLS lọc rows, không thay thế workspace/item permission; người có edit permission không phải đối tượng kiểm thử RLS điển hình.
- Automatic page refresh query lại visual cho supported DirectQuery/Direct Lake scenarios; scheduled refresh nạp lại Import semantic model.

## 7. Readiness gate trước khi đặt lịch thi

Chỉ nên đặt lịch thi khi đồng thời đạt:

- [ ] Hai bài mixed mock liên tiếp đạt **>= 80%**, cách nhau ít nhất một ngày.
- [ ] Bộ câu hỏi riêng cho các skill trọng tâm đạt **>= 85%** sau khi trộn lại thứ tự.
- [ ] Hoàn thành hands-on checklist mà không nhìn hướng dẫn.
- [ ] Mỗi đáp án sai đều có quy tắc sửa trong error log; không còn lỗi lặp cùng nguyên nhân ở hai bài liên tiếp.
- [ ] Có thể giải thích vì sao ba lựa chọn sai, không chỉ nhận ra lựa chọn đúng.
- [ ] Đã kiểm tra [PL-300 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300) không có blueprint mới hơn.

Nếu chưa đạt, kéo dài sprint thêm 7 ngày, chỉ tập trung lỗi lặp; không đọc lại toàn bộ từ đầu.

## 8. Tài nguyên chính thức dùng trong sprint

- [Practice Assessment chính thức](https://learn.microsoft.com/en-us/credentials/certifications/data-analyst-associate/practice/assessment?assessment-type=practice&assessmentId=48&practice-assessment-type=certification)
- [Exam sandbox](https://aka.ms/examdemo)
- [PL-300 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)

## 9. Lưu ý cho thí sinh dùng tiếng Việt

Tại ngày 09/08/2026, trang chứng chỉ không liệt kê tiếng Việt trong các ngôn ngữ thi. Nếu phải thi bằng ngôn ngữ không phải ngôn ngữ ưu tiên, hãy đọc hướng dẫn hiện hành về yêu cầu thêm thời gian/accommodation **trước khi đặt lịch**; không chờ đến ngày thi. Trong lúc ôn, giữ UI Power BI và thuật ngữ cốt lõi bằng English để nhận diện nhanh các từ như `cross-filter direction`, `drillthrough`, `Build permission`, `folding` và `sensitivity label`.

- [Exam accommodations](https://learn.microsoft.com/en-us/credentials/certifications/request-accommodations)
- [Exam duration and access to Microsoft Learn](https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience)
