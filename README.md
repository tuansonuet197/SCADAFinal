# Đề tài 26 · SCADA quản lý năng lượng đa nguồn

## Triển khai hiện tại · Ignition, CODESYS và Node-RED

**16/12/2026.** Người thực hiện chốt Ignition, CODESYS và Node-RED cho đề tài 26. Xem kế hoạch hiện hành tại `SIFCO/Ke_hoach_Ignition_Codesys_NodeRED.md` trong workspace.

| Công việc | Người phụ trách | Trạng thái |
|---|---|---|
| A01 · Kết nối mẫu | Codex và Antigravity | Đã xác nhận ba phần mềm có trên máy. Chờ tạo project CODESYS mẫu và thử OPC UA hai chiều. |
| A02 · PLC và bảng tag | Antigravity | Chuyển logic SIFCO sang CODESYS Control Win x64. PLC tính và quyết định trạng thái. |
| A03 · Lượt sự cố tự động | Antigravity | Soạn flow Node-RED đọc bước và ghi dữ liệu kịch bản qua OPC UA. |
| A04 · Bốn màn Perspective | Codex | Thiết kế Tổng quan, Chi tiết, Trend & Alarm, Before/After. Dùng component có thể chỉnh sửa. |
| A05 · Nghiệm thu | Codex và Antigravity | Chạy ba lượt, đọc lại lịch sử, đối chiếu số với kịch bản SIFCO. |

Bàn giao theo mã việc, file đã đổi, kết quả kỳ vọng hoặc thực tế và người nhận. Bước đầu dùng một tag lưu lượng và một lệnh thử trên Ignition. Kiểm tra thêm Node-RED ghi được nhóm kịch bản.

## Hồ sơ tham chiếu · Giai đoạn Mitsubishi

Các dòng dưới đây ghi lại kết quả và phân công của giai đoạn dùng FX3U và GOT. Dùng để tra logic, nguồn số liệu và kết quả kỳ vọng khi chuyển sang CODESYS.

**Ưu tiên Structured Ladder/FBD cho FX3U.** Việc đầu tiên là thử P00 trên project riêng với một màn GOT. Hai ca từng ghi lịch sử dùng bản Ladder cũ. Bản mới chưa biên dịch hoặc chạy thử.

*Cập nhật ngày 15/12/2026 · Codex phụ trách giao diện và thao tác Mitsubishi. Antigravity phụ trách logic, code và tính toán.*

Đây là bảng tiến độ chung cho người thực hiện, Codex và Antigravity. Các tên tệp bên dưới tính từ thư mục SCADA trên máy làm đồ án. Kế hoạch chi tiết nằm tại `SIFCO/Ke_hoach_SIFCO.md`. Bảng này theo dõi cả những việc còn chờ kiểm chứng trên simulator.

## Bàn giao phiên làm việc

| Phần việc | Người phụ trách | Đang sửa | Việc tiếp theo |
|---|---|---|---|
| Logic PLC, code và số liệu | Antigravity | Trống | Soạn logic và bảng đối chiếu P00. Chuẩn bị công thức P01 và bảng tải P02. |
| Thiết kế giao diện GOT | Codex | Trống | Chủ trì H01–H04. Thiết kế bốn màn, chọn đối tượng GOT, gắn tag, cấu hình Alarm, Trend và Logging. |
| Thao tác Mitsubishi và nghiệm thu | Codex | Trống | Dựng P00 trong GX Works2 và GT Designer3, biên dịch, chạy hai simulator, ghi kết quả I01–I02. |

### Bắt đầu ở đây nếu bạn là Antigravity

Đề tài 26 mô phỏng điện, khí nén và nước của khu rèn, khu tẩy và trạm nén SIFCO. FX3U chạy chung Structured Ladder cho điều khiển và FBD cho phép tính. GOT đọc kết quả ở thanh ghi D và ghi lệnh vào bit M. Codex phụ trách thiết kế và dựng GOT bằng GT Designer3. Phần xử lý file và tính toán có thể làm trực tiếp trong workspace.

1. Đọc mục 3, 4, 13 và 14 trong `SIFCO/Ke_hoach_SIFCO.md`, rồi xem `KICH_BAN_SIFCO.md` và `SIFCO/Bang_Tag_Alarm.md`. Bảng tag hiện tại mô tả bản thử. Ghi rõ các địa chỉ mới hoặc thay đổi được đề xuất trước khi Codex gắn đối tượng GOT.
2. **P00 ưu tiên trước.** Soạn danh sách tiếp điểm và khối FBD theo thứ tự quét. Ghi tên khối, đầu vào, kiểu dữ liệu, kết quả và điều kiện ghi. Tập trung vào M13, M14, M16, M2, M10 và các giá trị D100, D120, M21–M23, M26. Chuỗi thử có một lần bị chặn ở 525 CFM, một lần thử ngay khi vừa xuống 425 CFM, một lần chuyển sau đủ một bước, rồi tái rò để gọi dự phòng.
3. **P01–P04 tiếp theo.** Chuẩn bị công thức nguyên 32 bit, 8 mức tải theo giờ, logic sự cố và danh sách kết quả kỳ vọng. Hai ca chuẩn có 36 mẫu mỗi ca. D150 dự kiến 90440 và D156 dự kiến 61499, đơn vị 0,01 kWh. Có thể dùng `SIFCO/read_history.py` để đối chiếu file khi Codex gửi log.
4. **Bàn giao cho giao diện.** Với mỗi tag ảnh hưởng đến GOT, ghi đủ địa chỉ, đọc hoặc ghi, kiểu, hệ số, đơn vị và trạng thái khi nghỉ hoặc khi sự cố. Những địa chỉ đã thống nhất giúp Codex làm Tổng quan, Chi tiết, Trend & Alarm và Before/After song song.

Một lượt bàn giao ghi trong phần nhật ký theo mẫu `Mã việc | File hoặc đoạn logic | Giá trị kỳ vọng | Thao tác trong ứng dụng | Người nhận`. Antigravity ghi **Đã đối chiếu ngoại tuyến** sau khi kiểm tra code hoặc số. Codex ghi **Đã chạy simulator** kèm log hoặc ảnh và kết quả thực tế.

**Quy tắc làm chung**

1. Đọc bản mới nhất trên GitHub và nhật ký cuối trang. Nhận một mã việc, điền tên, tệp đang sửa và thời điểm vào cột **Đang sửa** trước khi thao tác.
2. Mỗi thời điểm chỉ một người sửa cùng một project `.gxw` hoặc `.GTX`. Người chạy simulator báo trước ở dòng tích hợp. Khi cần đổi địa chỉ PLC, thống nhất bảng tag trước khi nối đối tượng GOT.
3. Sau khi làm, ghi kết quả thực tế, tên bằng chứng, phần chưa thử và việc kế tiếp. Chỉ đánh dấu xong khi tiêu chí của dòng đó đã đạt. Trả lại trạng thái **Trống** khi bàn giao.
4. Trước khi lưu, đọc lại phiên bản GitHub mới nhất để giữ các thay đổi của người khác. Cập nhật README trên GitHub và đồng bộ bản tại máy. Dùng lịch sử commit để tra lại các lần bàn giao.

## Mốc đã kiểm chứng

- [x] Đọc yêu cầu môn học và đề tài 26. Chọn mô hình SIFCO từ CA1 và CA2, trang 71–78.
- [x] Tạo project FX3U và GOT riêng. Bản Ladder thử biên dịch trong GX Works2 với 0 lỗi, 0 cảnh báo.
- [x] Kiểm tra đường truyền trực tiếp GX Simulator2 ↔ GT Simulator3. Điều khiển chạy ca từ GOT.
- [x] Lưu hai lượt Before và After, mỗi lượt 36 mẫu gồm 32 mẫu sản xuất và 4 mẫu nghỉ. Đọc lại được file TXT trên máy.
- [x] Rà soát số liệu, phát hiện sai hệ số tích lũy điện và chốt các bài thử cần bổ sung.

## Công việc còn lại

### P00 · Thử Structured Ladder/FBD trên một trạm

- [ ] **P00 · Antigravity** Chuẩn bị danh sách tiếp điểm, khối và kết quả chờ theo mục bàn giao ở trên.
- [ ] **P00 · Codex** Tạo Structured Project mới, chọn FXCPU, FX3U/FX3UC, Structured Ladder/FBD. Dùng bản sao GOT. Biên dịch toàn bộ, chạy GX Simulator2 và GT Simulator3. Xem mục 3 và 14 trong kế hoạch.
- **Structured Ladder** xử lý lệnh M, đồng hồ, bước ổn định, chuyển máy và alarm. **FBD** tính nhu cầu hai nhánh, D100, D120, nước và tích lũy. Dùng chung địa chỉ M/D. Không cần phần mềm trung gian khi chạy.
- **Thử tay** với nền rèn 300 và tẩy 125 CFM. Mở ở 625, bật M13 còn 525, thử M16 phải bị chặn. Bật M14 còn 425, thử ngay vẫn bị chặn. Chốt một bước rồi thử lại phải chuyển được. Bật M10 lên 525 phải gọi dự phòng. Tắt M10 về 425.
- **Bằng chứng** gồm kết quả biên dịch, ảnh GX Monitor và GOT lúc chặn, chuyển và gọi dự phòng. Đóng mở lại và chạy đúng chuỗi trước khi đánh dấu đạt. Không ghi đè project cũ.
- **Tham chiếu** [cách tạo Structured Project cho FX3U](https://dl.mitsubishielectric.com/dl/fa/document/manual/plc_fx/jy997d26001/jy997d26001l.pdf#page=113) và [giới hạn FXCPU](https://dl.mitsubishielectric.com/dl/fa/document/manual/plc/sh080781eng/sh080781engag.pdf#page=63). CSV cũ dùng để đối chiếu. Nếu bản cài không chạy được sau khi thử riêng D100 và M13, ghi lỗi và dùng bản sao Ladder cũ với cùng bài kiểm tra.

### PLC và kịch bản sau P00

- [ ] **P01** Sửa điện tích lũy, kiểm tra D120 = 114677 W với đầu vào thử 634 CFM, tránh giới hạn D246 của bản cũ. Tại D128 cộng mẫu công suất theo W mỗi 15 phút, đổi ra 0,01 kWh bằng phép chia nguyên `(D128 + 20) / 40`. Đọc BIN32 ở D150 và D156 sau hai ca, mục tiêu lần lượt 90440 và 61499. Lưu ảnh GX Monitor.
- [ ] **P02** Thêm 8 mức theo giờ ở mục 13 của kế hoạch, đối chiếu 36 bước mỗi lượt. Đồng bộ sơ đồ khối, nhãn M/D, project GX và bảng tag. Bổ sung chỉ số đồng hồ điện, nước, khí từng khu và đỉnh công suất toàn mô hình. Giữ riêng kết quả hai ca hợp lệ.
- [ ] **P03** Hoàn thành AUTO DEMO và MANUAL TEST. Chặn chuyển máy ở 525 CFM, cho phép ở 425 CFM sau một bước ổn định. Tái rò lên 525 CFM phải gọi dự phòng.
- [ ] **P04** Thử tải rèn tăng 20 kW lúc 625 CFM. Kiểm tra phát và hồi cảnh báo đỉnh điện, rò khí, nước, PF thấp và vượt công suất khí. Chạy lại lượt sự cố để bắt lỗi cờ cũ.

### Giao diện GT Designer3 · Codex chủ trì

- [ ] **H01** Chốt bố cục bốn trang, đơn vị, màu, trạng thái, điều hướng và hiển thị mất kết nối. Kiểm tra phông chữ tiếng Việt trên GT Simulator3.
- [ ] **H02** Hoàn thiện Tổng quan và Chi tiết khu vực bằng đối tượng GOT gốc. Hiển thị tải của khu rèn, khu tẩy và trạm nén. Thao tác được từ GOT.
- [ ] **H03** Hoàn thiện Trend và Alarm. Xem được lịch sử điện, khí, nước theo khu và so với định mức. Chọn đúng dòng cảnh báo, xác nhận trong lúc lỗi còn và quan sát hồi phục.
- [ ] **H04** Hoàn thiện Before/After cho trạm và toàn mô hình. Chỉ hiện mức tiết kiệm khi đủ hai lượt hợp lệ.

### Tích hợp và bàn giao

- [ ] **I01** Thử sớm User Alarm và Historical Trend Graph. Đóng và mở lại GT Simulator3 rồi tìm đúng ca cũ trên màn hình.
- [ ] **I02** Nghiệm thu hai lượt chuẩn và lượt sự cố. Kiểm tra nghỉ trưa, lệnh lặp, ca hủy dở, mất kết nối và nhật ký. Đối chiếu PLC, GOT, TXT.
- [ ] **D01** Chốt bảng tag, bảng alarm, dữ liệu lịch sử, bảng so sánh và chỉ số quản trị. Từ log chỉ ra khu vực, thời điểm và lượng lãng phí của mỗi tiện ích.
- [ ] **D02** Hoàn thành báo cáo, slide, video demo thật và hướng dẫn mở project và ảnh các khối. Phân biệt CSV Ladder cũ với project đích. Kiểm tra lại gói nộp từ lần mở mới.

## Kiểm tra trước khi nộp

Đối chiếu từng dòng trong mục 12 của kế hoạch với đề tài 26 và yêu cầu cuối kỳ. Ghi mã kiểm thử T01–T12, kết quả thực tế và nơi lưu bằng chứng. Cần chứng minh ba tình huống trong lịch sử AUTO DEMO so với mức bình thường cùng khoảng giờ.

| Khu và thời gian | Sai lệch cần tìm trên đồ thị | Mốc tính trước |
|---|---|---:|
| Rèn, 08:30–09:00 | Tăng công suất 20 kW | 10 kWh |
| Nhánh khí rèn, 13:30–14:30 | Rò thêm 100 CFM | 6.000 ft³ |
| Nhánh nước trạm, 14:30–15:15 | Lưu lượng dư 1 m³/h | 0,75 m³ |

## Kịch bản đã chốt để triển khai

### Lịch tự động mới cho Before và After

**Đã tính thử, chưa nạp PLC.** Dùng dạng biến thiên của [đồ thị khí nén CAA, tr. 11](https://www.compressedairalliance.com/wp-content/uploads/Sample-Measurement-Report.pdf#page=11), báo cáo mẫu tháng 10/2021. Nhóm chuẩn hóa cho nền rèn trung bình 300 CFM. Lịch bên dưới là mô phỏng, mức trung bình toàn trạm theo SIFCO.

| Giờ bắt đầu | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Nền rèn D116 (CFM) | 309 | 298 | 303 | 281 | 0 | 299 | 309 | 306 | 295 |
| Before (CFM) | 634 | 623 | 628 | 606 | 0 | 624 | 634 | 631 | 620 |
| After (CFM) | 434 | 423 | 428 | 406 | 0 | 424 | 434 | 431 | 420 |

Một lần START cho mỗi lượt. Đổi mức sau 4 bước, dừng lúc 17:00. Khi sản xuất, D109 = D100 − D116 − 125. Khi nghỉ, D109 bằng 0. Kiểm tra mức đỉnh 179,68 kW toàn mô hình ở Before và 434 CFM ở After. Giữ bài thử sự cố tách riêng.

### Sự cố với nền cố định 300 + 125 CFM

Dùng một mô hình với hai ca chuẩn và một lượt sự cố. Nhóm chọn lịch 08:00–12:00 và 13:00–17:00, mỗi mẫu đại diện 15 phút, timer đặt 2 giây. AUTO DEMO và MANUAL TEST cùng dùng logic chuyển máy và alarm.

CA1 ước tính hai biện pháp tiết kiệm được 100 CFM mỗi biện pháp. CA2, phương án 1, yêu cầu giảm ít nhất 200 CFM trước khi chuyển sang máy nén giải nhiệt bằng gió khoảng 450 CFM. Ở 525 CFM, một máy thiếu 75 CFM. Ở 425 CFM, một máy còn dư 25 CFM. Mô hình giả định trạm đáp ứng đủ nhu cầu khi gọi dự phòng.

| Thời điểm thử | Thay đổi và phản hồi mong đợi |
|---|---|
| 08:00–09:00 | Xuất phát 625 CFM. Lúc 08:30 tăng 20 kW tại khu rèn, tổng đạt 198,05 kW. Bỏ tải lúc 09:00. Ngưỡng phát trên 180 kW, hồi từ 179 kW trở xuống. |
| 09:30–11:00 | Xử lý rò còn 525 CFM, thử chuyển lúc 10:00 và thấy bị chặn. Giảm xả lúc 10:30 còn 425 CFM, cho phép chuyển lúc 11:00 sau khi đủ ổn định. |
| 12:00–13:00 | Dừng tải trong bốn bước nghỉ. |
| 13:30–14:30 | Tái rò lên 525 CFM. Kiểm tra yêu cầu dự phòng và xác nhận alarm khi rò còn tồn tại. |
| 14:30–17:00 | Xử lý rò khí. Tạo rò nước đến 15:15, hạ PF từ 15:30 đến 16:30. Hoàn thành lúc 17:00. |

Số liệu gốc lấy từ [SIFCO, CA1 và CA2, tr. 71–78](https://www.academia.edu/47522713/Plant_Wide_Assessment_for_SIFCO_Industries_Inc), DOI 10.2172/875891. Lịch thao tác và các ngưỡng kiểm thử do nhóm thiết kế. Mốc tính trước cho AUTO DEMO tại trạm là 234.000 ft³ khí, 705,43 kWh điện và 34,82 m³ nước.

## Mốc đối chiếu

| Chỉ tiêu trạm trong 8 giờ sản xuất | Before | After | Nguồn kiểm tra |
|---|---:|---:|---|
| Điện dự kiến trên PLC | 904,40 kWh | 614,99 kWh | Chờ P00–P02 xác nhận |
| Điện tính từ file GOT thử cũ (tải phẳng) | 904,40 kWh | 614,96 kWh | 36 mẫu mỗi lượt, công suất đến 0,01 kW |
| Điện dự kiến từ log theo giờ mới | 904,35 kWh | 614,95 kWh | Nếu vẫn cắt phần lẻ dưới 0,01 kW |
| Khí nén | 300.000 ft³ | 204.000 ft³ | File GOT thử |
| Nước giải nhiệt | 90,85 m³ | 0 m³ | File GOT thử |

Chênh lệch 0,03 kWh ở lượt After đến từ độ phân giải công suất của file GOT thử. Lỗi quy đổi tổng điện trong Ladder là một vấn đề riêng. Hai cột số trong bảng thuộc **trạm máy nén**. Chi tiết tải ngoài trạm và ngưỡng sự cố là giả định của đồ án.

## Tệp làm việc trên máy

| Mục đích | Đường dẫn tương đối |
|---|---|
| Kế hoạch triển khai và kiểm thử | `SIFCO/Ke_hoach_SIFCO.md` và bản in `SIFCO/output/pdf/Ke_hoach_SIFCO.pdf` |
| Giả định và số liệu gốc | `KICH_BAN_SIFCO.md`, `SIFCO_Plant_Wide_Assessment.pdf`, `SIFCO/CAA_Measurement_Report_2021.pdf` |
| PLC thử P00, dự kiến tạo | `SIFCO/FX3U_SIFCO_SL_FBD.gxw` và bản sao GOT riêng |
| Bản Ladder cũ để đối chiếu | `SIFCO/FX3U_SIFCO.gxw`, `SIFCO/Ladder_SIFCO.csv`, `SIFCO/build_ladder.py` |
| GOT thử cũ | `SIFCO/GOT_SIFCO.GTX` |
| Kiểm tra và đối chiếu | `SIFCO/Historian_GOT/`, `SIFCO/read_history.py`, `SIFCO/Bang_Before_After.csv`, `SIFCO/Bang_Tag_Alarm.md` |

Mô phỏng chạy bằng bộ Mitsubishi. Hai tệp Python hỗ trợ chuẩn bị và kiểm tra ngoại tuyến. Tài liệu `KE_HOACH_FINAL.md` ở thư mục gốc mô tả phương án VTScada cũ. Phiên bản đang triển khai dùng FX3U và GOT2000.

## Nhật ký bàn giao

| Ngày | Người làm | Kết quả và bằng chứng | Việc tiếp theo |
|---|---|---|---|
| 15/12/2026 | Codex | Lượt thử có `SIFCO_0001.TXT` và `SIFCO_0002.TXT` trong thư mục lịch sử. Đã kiểm tra đủ bước 0–35. | Kiểm tra công thức tích lũy. |
| 15/12/2026 | Codex | Rà lại CSV, phát hiện phép chia điện đang dùng 40000 thay vì 40. Ghi kế hoạch và tiêu chí nghiệm thu. | P01 và H01 có thể làm song song. I01 cần phiên simulator riêng. |
| 15/12/2026 | Codex | Thêm biểu đồ và 8 mức giờ vào kịch bản và kế hoạch mục 13. Hai tổng ngày giữ nguyên, cập nhật đỉnh và tổng sáng, chiều. | P01, P02. Chạy lại hai ca để xác minh. |
| 15/12/2026 | Codex | Đã cập nhật kế hoạch Structured Ladder/FBD, tách P00 trước P01–P04. Giữ lịch 8 mức và 12 bài nghiệm thu. Chưa chuyển project. | P00 trước, H01 có thể phác giao diện. |
| 15/12/2026 | Codex | Chốt phân công và đầu vào cụ thể cho Antigravity. | Antigravity soạn logic P00. Codex chủ trì thiết kế H01–H04 và chạy thử trong Mitsubishi. |

Khi kết thúc phiên, thêm một dòng với ngày, tên, mã việc, kết quả thực tế, bằng chứng và việc tiếp theo. Nếu còn lỗi, ghi cách tái hiện để người nhận có thể tiếp tục ngay.
