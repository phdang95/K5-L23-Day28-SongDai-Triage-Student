# Báo cáo cá nhân · Day 28

- MSSV: `2A202603270`
- Họ và tên: Hoàng Thuận Thiên
- Mã nhóm và vai trò: `SONGDAI` — `P2` (Trưởng phân loại, dẫn chặng T4)

## Việc đã thực hiện

- **T1 (0–10′):** Cài đặt môi trường Python 3.12 (`.venv`), cài phụ thuộc từ `requirements.txt`, giải nén gói `student_pack/` (giữ ngoài Git theo đúng quy tắc bảo mật) và kiểm tra `check_setup.py` đạt `Sẵn sàng.`.
- **T4 (45–90′ — Dẫn chặng):**
  - Sinh mẫu cố định 40 episode theo mã nhóm `SONGDAI` bằng `python -m evalkit --sample SONGDAI`, xuất [ket-qua/sample40.json](../../ket-qua/sample40.json) (40 episode trên tổng 1009: `cls 2, fp 5, id 18, miss 11, size 2, yaw 2`) và chia đều 8 episode/thành viên kèm lịch phản biện chéo 5 episode/người.
  - Trực tiếp phân loại 8 episode được giao (`#9–#16`) bằng BEV trong `error_triage.html` kết hợp đối chiếu `evalkit` giữa `v2` và `v1`, cho kết quả **5 `MDL`** (`04-id-P20164-23`, `02-yaw-L1251-24`, `01-id-L1103-5`, `02-id-P20021-6`, `02-yaw-L1142-6`) và **3 `LBL`** (`01-id-L1339-43`, `01-id-P20271-54`, `05-id-L1423-33`), commit vào [ket-qua/triage.json](../../ket-qua/triage.json) (commit `8257cf2`).
  - Thực hiện phản biện chéo bộ câu hỏi của P3 (`#17–#24`), kiểm định chất lượng bản gộp cuối cùng của [ket-qua/triage.json](../../ket-qua/triage.json) đạt **40/40** episode (0 trùng, 0 thiếu, **40/40** bằng chứng có số liệu; phân bố: **17 `MDL`, 12 `LBL`, 8 `SNS`, 3 `PRC`**) và bàn giao 3 ca `LBL` thuộc phần mình phụ trách cho P3 đưa vào [ket-qua/fixes.csv](../../ket-qua/fixes.csv).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm & cách kiểm:**
  1. **Kiểm chứng tách lỗi `LBL` khỏi `MDL` trên các episode `id`:** Đối chiếu tọa độ `(x, y)` giữa các track nhãn liên quan và so sánh `v1` với `v2` cho 3 ca `LBL` (`#11`, `#13`, `#16`). Điển hình tại `05-id-L1423-33`, ở `f30–32` nhãn `L1423` ở làn `x ≈ -7,3 → -8,3 m` và `L1427` ở làn `x ≈ -3,7 → -4,4 m`, nhưng đúng sang `f33` hai nhãn nhảy ngang gần `4 m` tráo làn cho nhau khiến cả `v1` lẫn `v2` đều bị tính lỗi đổi ID; còn ở `01-id-L1339-43` (`f41–43`) và `01-id-P20271-54` (`f50–55`), hai hộp nhãn chồng khít cùng 1 xe (lệch tâm ≤ `0,2 m`, cùng `125–161` điểm LiDAR).
  2. **Kiểm chứng phản biện chéo P3 (`03-id-L1259-51`, `#22`):** Ban đầu được gán `MDL` vì tại `f51` có `148` điểm LiDAR (`28,2 m`), nhưng khi kiểm chuỗi điểm 3 frame ngay trước đó phát hiện từ `1010` điểm (`f47`) tụt về đúng **`0` điểm LiDAR liên tiếp ở `f48–50`** (bị che khuất hoàn toàn), làm cả `v1` (`P20143 → P20246`) lẫn `v2` (`P20140 → P20243`) đều miss và đổi ID y hệt tại `f51` → đã đề xuất P3 chỉnh lại thành **`SNS`** (commit `da3c051`).
  3. **Kiểm định toàn bộ 40/40 episode:** Chạy script đối chiếu `ket-qua/triage.json` với `ket-qua/sample40.json`, xác nhận đủ `40/40`, không trùng mã, `40/40` có con số cụ thể trong `evidence`.
- **Điều đã học:** Không thể gán nguyên nhân gốc chỉ dựa vào loại lỗi (`id` không mặc định là `MDL`) hay nhìn một frame đơn lẻ. Luôn phải kết hợp **3 lớp bằng chứng**: (1) diễn biến số điểm LiDAR và tọa độ ở các frame trước/sau episode, (2) đối chiếu `v1` và `v2` (nếu cả hai cùng lỗi giống hệt nhau thì rất dễ là `LBL` hoặc `SNS` chứ không phải lỗi riêng của `v2`), và (3) phản biện chéo giữa các thành viên để bắt các ca suy luận thiếu ngữ cảnh.
