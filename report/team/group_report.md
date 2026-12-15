# Báo cáo tổng hợp 1 trang — Nhóm SongDai (SONGDAI) · Day 28

**Người tổng hợp:** Hoàng Bá Đạt (P4 – Trưởng báo cáo)  
**Thành viên:** Hoàng Sỹ Khiêm (P1), Hoàng Thuận Thiên (P2), Phan Hải Đăng (P3), Hoàng Bá Đạt (P4), Nguyễn Đức Anh (P5)

---

## 1. Tóm tắt điều hành & Quyết định
- **Quyết định cho Mô hình v2:** **REWORK** (không phát hành).
- **Lý do cốt lõi:** Số liệu đội mô hình công bố là chính xác 100% dưới giao thức mặc định (BEV IoU ≥ 0,3, tham lam, không xét class): Recall gộp giảm từ **83,4% (5683/6816)** xuống **79,8% (5438/6816)** (−3,6 đpt, −245 TP) và IDSW tăng từ **49 lên 94** (+45). Tuy nhiên, cắt lát cho thấy mức giảm −3,6 đpt che giấu **sự sụp đổ recall trên Class 5** từ **84,5% (441/522)** xuống **44,3% (231/522)** (−40,2 đpt, chiếm **210/245 = 85,7%** tổng TP bị mất), tập trung ở cự ly gần–trung bình (10–35 m) trên các vật thể có đủ điểm LiDAR (≥ 20 điểm).

## 2. Tái lập số liệu & Độ nhạy giao thức (T2)
| Chỉ số (Gộp 5 seq) | v1 (a/b) | v2 (a/b) | Chênh lệch | Ghi chú giao thức |
| --- | ---: | ---: | ---: | --- |
| **Recall** (IoU ≥ 0,3) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 đpt (−245 TP) | Khớp 100% số công bố |
| **Precision** (IoU ≥ 0,3) | 96,8% (5683/5869) | 95,9% (5438/5673) | −1,0 đpt | Khớp 100% số công bố |
| **IDSW** (mặc định) | 49 | 94 | +45 (+91,8%) | Tăng trên cả 5 sequence |
| **Frag** | 207 | 225 | +18 | Tăng nhẹ trên cả 5 sequence |

- **Độ nhạy giao thức (v2):** Khi nâng ngưỡng `--iou 0.5`, Recall giảm thêm xuống **78,6% (5359/6816)** và Precision xuống **94,5% (5359/5673)**. Khi bật `--consecutive-idsw`, IDSW giảm từ **94 xuống 51** (−43), cho thấy **54,3% (51/94)** là đổi ID ngay trên 2 frame liên tiếp và **45,7% (43/94)** đổi ID sau khoảng trống bị mất dấu.

## 3. Cắt lát & Phân tích thời gian (T3)
- **Lát làm thay đổi kết luận (Class 5 & cự ly gần–trung bình):**
  - **Class 5:** 84,5% → **44,3%** (−40,2 đpt, −210 TP), dù chỉ chiếm 7,7% tổng số nhãn. Các class còn lại gần như ổn định (Class 1: −0,5 đpt; Class 2 & 3: 0,0 đpt; Class 4: −1,1 đpt).
  - **Khoảng cách:** Mất nhiều nhất ở **10–20 m** (89,2% → 80,8%, −8,4 đpt) và **20–35 m** (84,8% → 78,3%, −6,5 đpt); tổng cộng mất **228/245 TP** trong vùng 10–35 m.
  - **Mật độ điểm LiDAR:** Vùng **≥ 20 điểm** mất tới **218/245 TP** (20–49 điểm giảm −6,2 đpt; ≥ 50 điểm giảm −3,8 đpt).
- **Lát thấp ở cả 2 bản (không do v2):** Hộp **< 8 điểm LiDAR** chỉ đạt 8,2% (v1) và 8,0% (v2); riêng **0 điểm** là 7,1% vs 6,9% (649 hộp) — phản ánh che khuất/cảm biến (`SNS`) hoặc nhãn rỗng (`LBL`).
- **Khoảng đứt dữ liệu (`ego.json`):** Mức giảm recall quanh khoảng đứt ±2 frame (−3,7 đpt) tương đương ngoài khoảng đứt (−3,6 đpt); **89,4% (84/94)** IDSW của v2 xảy ra ngoài khoảng đứt. Do đó khoảng đứt **không** phải nguyên nhân chính khiến v2 suy giảm.

## 4. Phân loại nguyên nhân gốc trên mẫu 40 episode (T4)
Phân bổ nguyên nhân gốc trên đủ **40/40 episode** (`ket-qua/triage.json`, đã phản biện chéo):

| Nguyên nhân gốc | Số episode (a/40) | Tỉ lệ | Ví dụ tiêu biểu |
| --- | ---: | ---: | --- |
| **MDL (Mô hình v2)** | **17 / 40** | **42,5%** | Bỏ sót Class 5 đủ điểm (`01-miss-L1214-17`, `04-miss-L1132-1`), nhảy ID (`04-id-P20164-23`, `03-id-L1127-18`), co kích thước Class 3 (`03-size-L1363-50`, `04-size-L1172-4`), lật hướng 180° (`02-yaw-L1251-24`) |
| **LBL (Nhãn)** | **12 / 40** | **30,0%** | Nhãn trùng 2 hộp trên cùng 1 xe (`05-id-P20369-40`, `05-id-P20327-33`, `01-id-L1339-43`, `01-id-P20271-54`), tráo ID nhãn (`05-id-L1423-33`), thiếu nhãn GT (`04-fp-P20155-21`, `01-fp-P20206-33`) |
| **SNS (Cảm biến)** | **8 / 40** | **20,0%** | Hộp 0 điểm LiDAR ở xa 30–47 m hoặc bị che khuất đột ngột, cả v1 và v2 đều lỗi (`03-id-L1261-49`, `04-miss-L1182-20`, `04-miss-L1187-10`, `05-miss-L1527-44`) |
| **PRC (Quy trình)** | **3 / 40** | **7,5%** | Lệch vị trí nhãn so với LiDAR ngay sau khoảng đứt dữ liệu frame 21 ở `sequence_03` (`03-fp-P20133-23`) |

## 5. Sửa nhãn có bằng chứng (T5) & Hành động tiếp theo
- **T5 (`ket-qua/fixes.csv`, tag `fixes-d28`):** Đã chốt **12 thao tác sửa nhãn** có bằng chứng LiDAR (trong giới hạn ≤ 30 thao tác), xử lý các lỗi nhãn trùng, tráo ID và thiếu nhãn GT đã xác nhận ở T4.
- **Đề xuất hành động:**
  1. **Đội mô hình (Rework):** Khắc phục tụt recall Class 5, lỗi co kích thước Class 3, lật hướng yaw và liên kết tracker; kiểm thử lại phải đạt Recall Class 5 ≥ 84% và IDSW ≤ 50.
  2. **Đội dữ liệu (Rework nhãn & Hold quy trình `sequence_03`):** Áp dụng `fixes.csv` (xóa nhãn trùng, sửa tráo ID, bổ sung nhãn thiếu) và kiểm tra đồng bộ frame sau khoảng đứt ở `sequence_03`.

---

## 6. Recall có trọng số theo class (so sánh v1 vs v2)

- **Lý do chọn trọng số:** Class 1 chiếm tới **67,4% (4597/6816)** tổng số nhãn nên recall gộp bị chi phối bởi xe con, che lấp rủi ro ở các nhóm ít mẫu hơn. Nhóm dùng cùng bộ trọng số an toàn cho cả v1 và v2: `w = {Class 1: 1, Class 2: 2, Class 3: 2, Class 4: 2, Class 5: 3}` (tăng trọng số cho xe lớn/2 bánh `w=2`, cao nhất cho Class 5 `w=3` vì rủi ro an toàn cao).

| Class | Trọng số `w` | TP v1 / GT | TP v2 / GT | `w × TP v1` | `w × TP v2` | `w × GT` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Class 1 | 1 | 3808 / 4597 | 3787 / 4597 | 3808 | 3787 | 4597 |
| Class 2 | 2 | 202 / 222 | 202 / 222 | 404 | 404 | 444 |
| Class 3 | 2 | 125 / 155 | 125 / 155 | 250 | 250 | 310 |
| Class 4 | 2 | 1107 / 1320 | 1093 / 1320 | 2214 | 2186 | 2640 |
| Class 5 | 3 | 441 / 522 | 231 / 522 | 1323 | 693 | 1566 |
| **Tổng có trọng số** | — | — | — | **7999** | **7320** | **9557** |

- **Recall có trọng số:** **v1 = `7999/9557` (83,70%)** → **v2 = `7320/9557` (76,59%)**, giảm **−7,10 đpt** — gấp gần **2 lần** mức giảm **−3,6 đpt** của recall thường (`83,4% → 79,8%`), khẳng định v2 suy giảm nghiêm trọng chứ không phải "giảm nhẹ".
- **IDSW (báo riêng):** Tăng từ **49 (v1)** lên **94 (v2)** (+45 sự kiện, +91,8%; 89,4% nằm ngoài khoảng đứt).

## 7. Giới hạn khi quy phần suy giảm recall cho từng nguyên nhân

1. **Mẫu 40/1009 episode chỉ đại diện theo cơ cấu lấy mẫu:** Bộ 40 episode giới hạn tối đa 24 episode cấu trúc (`id/cls/yaw/size`) nên tỉ lệ `MDL 42,5% / LBL 30,0% / SNS 20,0% / PRC 7,5%` phản ánh tỷ trọng trên mẫu kiểm định, không thể nhân trực tiếp để quy chính xác từng phần trăm trên toàn bộ −245 TP.
2. **Độ dài và trọng số frame khác nhau giữa các episode:** Một episode `miss` có thể kéo dài 1 frame hoặc 11 frame, trong khi episode `id/cls/yaw/size` chỉ đo lỗi ghép cặp/thuộc tính chứ không trực tiếp làm giảm recall gộp (IoU ≥ 0,3 không xét class).
3. **Đan xen nguyên nhân trên cùng đối tượng:** Một số ca vừa có nhãn lỗi/thưa điểm LiDAR (`LBL`/`SNS`), vừa chịu ảnh hưởng bởi tracker v2 (`MDL`), nên việc quy 100% một ca cho một mã duy nhất chỉ mang tính xấp xỉ nguyên nhân chi phối chính.
