# Day 25 - Track 1 - Từ sản phẩm chạy được đến sản phẩm bán được — AI Pricing · GTM · Evidence

## Thông tin

| Họ và tên | MSSV |
| :--- | ---: |
| Nguyễn Trọng Hiếu | 01620 |

## Tên dự án

**Dự án**: **Habit Tracking và Cảm hứng**  
**Personal**: Nhóm sinh viên đại học quan tâm đến self-improvement, muốn xây dựng các thói quen tốt như học tập, tập thể dục, đọc sách, thiền hoặc phát triển kỹ năng mềm.

**Core job**: Giúp người dùng biến mục tiêu thành thói quen bền vững thông qua một chu trình Habit Formation đơn giản nhưng đầy đủ.

## Các bước thực hiện

### Trạm 1: Ngân sách khách & định nghĩa Job

Mục tiêu: Xác định tiền của khách đến từ ngân sách nào, và định nghĩa chính xác "1 job" là gì.

Cách kiểm tra nhanh trước khi làm: viết ra một câu mô tả sản phẩm rồi tự hỏi "Người nghe câu này sẽ lấy tiền từ đâu để trả?"
Các bước:

- Viết 2 phiên bản một câu mô tả sản phẩm của bạn:
    Phiên bản A — đóng gói kiểu công cụ / nền tảng
    Phiên bản B — đóng gói kiểu thay thế một công việc đang có người làm
- Với mỗi phiên bản, trả lời: ai ký duyệt? và tiền lấy từ ngân sách nào? (Phần mềm / Nhân sự / Vận hành / Marketing)
- Chọn 1 phiên bản. Viết 1 câu lý do — dựa trên ngân sách, không dựa trên "nghe hay hơn".
- Điền S1 Tab 1: định nghĩa "1 job". Kiểm tra bằng 3 câu:
  - Khách có coi job này là giá trị không? (không phải "1 lần gọi API")
  - Bạn đếm được nó tự động không?
  - Bạn viết được định nghĩa chặt như Intercom ("khách xác nhận xong hoặc không hỏi lại") chưa?

Kết quả mong đợi: 1 câu định vị + tên ngân sách + định nghĩa Job viết được thành câu.

### Trạm 2 - Value Metric

Mục tiêu. Chọn đơn vị tính tiền và bảo vệ được lựa chọn đó.

Bốn lựa chọn:

| | Seat | Usage | Outcome | Hybrid |
| --- | ------ | ------- | ---------- | -------- |
| Cách tính | Phí cố định / user | Theo lượt dùng | Theo kết quả đạt được | Phí nền + usage |
| Ưu điểm | Dễ hiểu, dễ bán, doanh thu đoán được | Chi phí ↔ doanh thu cùng chiều | Align đúng giá trị, khách gần như không rủi ro | Cân bằng rủi ro 2 bên |
| Nhược điểm | Âm biên nếu user dùng nhiều | Khách sợ hoá đơn vượt trần | Phải đo được attribution ~100% | Phức tạp khi giải thích |
| Dùng khi | AI là feature phụ, kiểm soát được mức dùng | AI là core, dùng nhiều | AI tự chạy, kết quả đo được | Chưa chắc chắn — an toàn nhất để bắt đầu |

Ma trận Attribution × Autonomy:

```
                    AUTONOMY THẤP          AUTONOMY CAO
                    (cần người)            (AI tự chạy)
   ATTRIBUTION      ┌─────────────────┐   ┌═════════════════┐
   CAO              │     Usage       │   ║    OUTCOME      ║
   (đo được)        │ đo được, cần    │   ║    đỉnh cao     ║
                    │ người vận hành  │   ║                 ║
                    └─────────────────┘   └═════════════════┘
   ATTRIBUTION      ┌─────────────────┐   ┌─────────────────┐
   THẤP             │  Seat / Hybrid  │   │     Usage       │
   (chưa đo được)   │                 │   │   (an toàn)     │
                    └─────────────────┘   └─────────────────┘
```

Các bước:

- Mở 3_Value_Metric. Trả lời 5 câu Attribution + 5 câu Autonomy. Trả lời theo thực tế hôm nay, không theo kế hoạch quý sau.
- Đọc gợi ý của model. Đối chiếu với ma trận ở trên.
- Benchmark ngược: tìm 2 sản phẩm thật cùng loại job với bạn, ghi lại họ tính tiền theo đơn vị gì, giá bao nhiêu, kèm link nguồn.
- Chốt Value Metric. Viết Decision Note 3 câu:
  - Tôi chọn đơn vị nào?
  - Attribution và Autonomy của tôi ở mức nào — bằng chứng gì?
  - Nếu chọn khác gợi ý của model, lý do thị trường là gì?
Kết quả mong đợi: Value Metric đã chốt + 2 sản phẩm benchmark có link + Decision Note 3 câu.

### Trạm 3 — Cost/Job, giá sàn & giá trần

Mục tiêu. Ra được một con số Cost/Job có thể bảo vệ trước CFO, rồi từ đó ra vùng giá bán.

Input cần có: định nghĩa Job (Trạm 1), Value Metric (Trạm 2), giá API hiện hành (tab 6_Benchmarks hoặc trang giá nhà cung cấp).

`Cost/Job = ( API + Infra + HITL + Retry + Overhead ) / Số job HOÀN THÀNH`

Các bước:

- Cập nhật giá API. Mở tab 6_Benchmarks, kiểm tra các dòng có dấu ⏳, mở trang giá gốc và cập nhật nếu đã đổi. Ghi ngày bạn kiểm tra.
- Tính chi phí LLM cho 1 job. Điền S3: số lượt, token input cache được vs fresh, token output/lượt. Ghi lại % tiết kiệm nhờ cache. Nếu job không cần realtime, thử giá Batch (−50%) và ghi con số thứ hai.
- Speech (nếu có) + Infra. Điền S4, S5.
- Retry & HITL. Điền S6, S7: Retry đừng để 0% (chưa đo thì dùng 5–10% và ghi rõ là ước tính); HITL chọn Biến thể A hay B và viết 1 câu lý do.
- Đọc Cost/Job và tính giá sàn. Sang Tab 2: giá sàn = 3 × Cost/Job. Nếu Cost/Job nhỏ đến mức vô lý → bạn đang quên một khoản, quay lại S5–S7.
- Neo giá trần. Điền 2 con số neo (giá trị khách tiết kiệm/tháng · lương vị trí bị thay/tháng). Nếu hai con số chênh nhau nhiều, chọn cái khách dễ tự kiểm chứng nhất.
- Stress test. Đọc bảng sensitivity và ô Breakeven containment: containment phải đạt bao nhiêu % để GM ≥ 60%? Đối chiếu với eval Day 21–22 của bạn. Nếu đang ở dưới ngưỡng → viết 1 câu: bạn sẽ tăng containment, tăng giá, hay đổi biến thể HITL?
Kết quả mong đợi — bắt buộc có 5 con số:  

```
[ ] Cost/Job                     = ______
[ ] Giá sàn (= 3 × Cost/Job)     = ______
[ ] Giá bán đề xuất              = ______
[ ] Gross Margin                 = ______%   (mục tiêu ≥ 60%)
[ ] Breakeven containment        = ______%   (so với eval hiện tại: ______%)
```

### Trạm 4 — Kênh phân phối & Affordability Test

Mục tiêu. Chọn đúng 1 kênh cho 90 ngày đầu, và chứng minh bằng số rằng bạn nuôi nổi kênh đó.

Nguyên tắc sống còn: chạy song song 3 kênh với đội 5 người = không kênh nào đủ sâu để biết nó có work hay không.

Dùng ba công cụ có nguồn thay cho con số nghe kể lại:

Công cụ 1 — Ngưỡng sàn của Inside Sales (Tunguz, 2016). ACV tối thiểu ~$3.000 để nuôi được inside sales team.  
Công cụ 2 — Channel Affordability Test. Kênh chỉ khả thi khi ngân sách CAC bạn có ≥ CAC thực tế của kênh đó.  
Công cụ 3 — Đối chiếu chi phí thật của motion có sales (ICONIQ 2026).  
Ghép Công cụ 2 và 3: win rate 25% → CAC thực tế ≈ $25.200 – $44.800 / khách. So với ngân sách CAC $1.440 → lệch 18–31 lần. Kết luận: ở ARPU $200/tháng, motion có sales rep là không khả thi — và lần này bạn chứng minh được bằng số.  

Các bước:

- Mở 4_Channel_Fit. Nhập ARPU/tháng và phân khúc → ra ngân sách CAC (GM tự lấy từ Tab 2).
- Nhập quota AE/năm và ACV → ra số deal/AE/ngày làm việc. ≤ ~1 deal/ngày → Sales-Led khả thi; > 1 deal/ngày → không chạy được, dù tuyển sales giỏi đến đâu.
- Tính CAC thực tế ≈ Cost per opportunity / Win rate, so với ngân sách CAC ở bước 1. Lệch bao nhiêu lần? Ghi con số đó lại — đây là bằng chứng chọn kênh của bạn.
- Chấm điểm 3 kênh trong scorecard (6 tiêu chí × 1–5). Chốt 1 kênh duy nhất.
- Nếu rơi vào vùng không khả thi, chọn 1 trong 3 lối thoát ở trên và viết 1 câu bạn sẽ làm gì cụ thể trong 30 ngày tới.

Kết quả mong đợi:  

```
[ ] Ngân sách CAC / khách        = ______
[ ] Số deal / AE / ngày          = ______
[ ] CAC thực tế ước tính         = ______   → lệch ______ lần
[ ] Kênh đã chốt                 = PLG / Sales-Led / Partner-Led
[ ] Nếu Partner-Led: TÊN partner = ______   · Đã nói chuyện chưa? ______
```

### Trạm 5 — Pain Moment & 90-Day Plan

Mục tiêu. Biến kênh trừu tượng thành một điểm chạm cụ thể, và một kế hoạch 90 ngày ai đọc cũng làm theo được.

Build thì dễ, grow mới khó. Sản phẩm AI thắng lớn không tạo thói quen mới — chúng nhúng vào thói quen cũ.

Các bước:

- Viết Pain Moment theo đúng công thức 3 phần ở trên.

- Từ Pain Moment suy ra điểm nhúng: sản phẩm của bạn phải nằm ở đâu để có mặt đúng lúc đó? (một app trong marketplace? một số hotline? một plugin? một webhook?) — không phải một website riêng, trừ khi bạn chứng minh được khách sẽ mở nó đúng lúc đau.

- Điền 90-Day Plan trong 5_90Day_Plan, 3 giai đoạn:

| Giai đoạn | Mục tiêu điển hình | Phải ghi rõ |
| --- | --- | --- |
| Tháng 1 | Hiểu sâu — số ít khách, làm tận tay | Bao nhiêu khách? Ai đi gặp? Thu được data gì? |
| Tháng 2–3 | Đòn bẩy — nhân rộng qua kênh đã chọn | Cơ chế nhân rộng là gì? KPI nào? |
| Tháng 4+ | Mở rộng — chỉ sau khi thắng tuyệt đối 1 ngách | Ngách tiếp theo là gì? Dựa trên bằng chứng nào? |

Đừng cố scale ngay. Chọn 1 ngách hẹp, thắng tuyệt đối, rồi mới mở rộng. Kế hoạch "tháng 1 lấy 200 khách ở 5 ngành" là kế hoạch chưa ai từng thử làm.

Kết quả mong đợi: Pain Moment đủ 3 phần + điểm nhúng cụ thể + 90-Day Plan có số và có tên người chịu trách nhiệm.

### Trạm 6 — Evidence Pack & ráp One-Pager

Mục tiêu. Gói 5 trạm trước thành 1 trang đưa được cho người lạ.

Các bước:

- Điền checklist Evidence Pack trong 5_90Day_Plan:

| Tài sản | Nếu đã có thì ghi | Nếu chưa có thì ghi |
| --- | --- | --- |
| Eval Results (Day 21–22) | Con số cụ thể: "xử lý đúng **%;**% còn lại chuyển người" | Ai làm · deadline · đo bằng bộ eval nào |
| Risk Checklist (Day 24) | 3 câu trả lời cho 3 câu hỏi của Procurement ở trên | Ai làm · deadline |
| Pilot Report | "**tuần,** lượt, tỷ lệ thành công **%, tiết kiệm**" | Pilot với ai · bắt đầu khi nào |

Ô nào chưa có thì ghi deadline, đừng bỏ trống. Một Evidence Pack thành thật về khoảng trống tốt hơn một Evidence Pack bịa.

- Ráp One-Pager — mở day28_one_pager_template.docx, chép các con số đã chốt từ Excel sang. 3 khối:

| Khối | Nội dung |
| --- | --- |
| Pricing | Ngân sách khách · Value Metric + lý do · Cost/Job · Giá đề xuất · GM · Breakeven containment · cách neo giá |  
| GTM | Kênh + số chứng minh (ngân sách CAC vs CAC thực tế) · Pain Moment 3 phần · 90-day plan |  
| Evidence | 3 tài sản — đã có gì, thiếu gì, deadline |  

Kết quả mong đợi: One-Pager đầy đủ 3 khối, cập nhật vào `NguyenTrungHieu_Day25_onepaper.docx`, mọi con số đều truy được về một ô trong Excel.  
