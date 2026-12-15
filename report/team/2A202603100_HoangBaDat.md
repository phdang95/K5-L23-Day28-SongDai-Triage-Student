# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603100
- **Họ và tên:** Hoàng Bá Đạt
- **Mã nhóm và vai trò:** SONGDAI (nhóm SongDai) — P4 · Trưởng báo cáo

## Việc đã thực hiện

- **T4 — Phân loại nguyên nhân gốc (mẫu `SONGDAI`):** Phân tích trên giao diện BEV (`error_triage.html`) kết hợp đối chiếu `evalkit --v1` và gán nguyên nhân gốc có bằng chứng số cho 8 episode phụ trách `#25–#32` (**2 MDL, 2 LBL, 3 SNS, 1 PRC**), đã hợp nhất trực tiếp vào `ket-qua/triage.json` (commit `4dd7f7e`). Báo 2 ca thiếu nhãn GT (`04-fp-P20155-21`, `01-fp-P20206-33`) cho P3 xem xét đưa vào `ket-qua/fixes.csv`.
- **T6 — Tổng hợp báo cáo và quyết định:** Dẫn chặng T6, tổng hợp số liệu từ `ket-qua/metrics_repro.md`, `ket-qua/slices.md`, `ket-qua/triage.json` và `ket-qua/fixes.csv` vào `report/team/group_report.md`, `decision.md` và tài liệu trình bày `present.pdf`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Khi kiểm tra 8 episode `#25–#32` (gồm 5 ca `miss` và 3 ca `fp`) đối chiếu giữa `v1` và `v2`, 2 ca `miss` trên Class 5 (`01-miss-L1214-17` có 27,5 điểm LiDAR ở 27,2 m; `04-miss-L1132-1` có 104 điểm LiDAR ở 17,2 m) đều được `v1` phát hiện nhưng bị `v2` bỏ sót (`MDL`), khớp với kết quả cắt lát T3 (Class 5 giảm từ 84,5% xuống 44,3%, chiếm 210/245 TP bị mất). Ngược lại, 3 ca `miss` ở xa/bị che (`04-miss-L1182-20`, `04-miss-L1187-10`, `05-miss-L1527-44`) đều có 0 điểm LiDAR và cả `v1` lẫn `v2` đều bỏ sót (`SNS`), còn 1 ca `fp` (`03-fp-P20133-23`, 148 điểm LiDAR) thực chất do hộp nhãn lệch vị trí ngay sau khoảng đứt frame 21 (`PRC`).
- **Điều đã học:** Không thể quy mọi lỗi `miss` hay `fp` cho mô hình. Việc kiểm tra số điểm LiDAR trong hộp, vị trí khoảng đứt dữ liệu và đối chiếu song song `v1 vs v2` giúp tách rõ lỗi thật của mô hình (`MDL`) khỏi giới hạn cảm biến (`SNS`), thiếu nhãn GT (`LBL`) và lệch đồng bộ sau khoảng đứt (`PRC`), từ đó đưa ra quyết định **Rework** có mục tiêu rõ ràng thay vì chỉ nhìn vào chỉ số tổng.
