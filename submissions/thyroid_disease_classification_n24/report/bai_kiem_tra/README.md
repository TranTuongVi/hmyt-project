# Hồ sơ 3 Bài kiểm tra — Nhóm `n24` — `thyroid_disease_classification`

- **Lớp học phần:** ET4248 — Học máy trong Y tế (Lớp `176060`)
- **Đề tài:** 3.0 — Three-Class Hypothyroidism Classification & Explainable CDSS (`thyroid_disease_classification`)
- **Thành viên (MSSV):** `202414878`, `202414880` (đã ẩn danh hoàn toàn họ tên thật trong toàn bộ thư mục nộp bài)
- **Fork nhóm:** `https://github.com/TranTuongVi/hmyt-project`
- **Pull Request chung kết đã mở:** `fossbk-spec/hmyt-project#43` (nhánh `submit/thyroid_disease_classification-n24`, commit `fa390347fbe33c23e3b8d405a822eeb145e5ac24` — **không mở PR mới cho KT3**)

## Mục lục 3 Bài kiểm tra & Truy vết phiên bản gốc

| Bài | File | Ngày nộp gốc | Nơi nộp gốc | SHA / link gốc | Ghi chú (che tên, định dạng…) |
|---|---|---|---|---|---|
| KT1 | [kiem_tra_lan_1.pdf](kiem_tra_lan_1.pdf) (kèm [kiem_tra_lan_1.docx](kiem_tra_lan_1.docx)) | `14/10/2026` | MS Teams + Drive `02 Report/` | https://drive.google.com/drive/folders/1DbvZm5hhMaQdywcZ_aSn0y05u7Eor2v2?usp=sharing | Đã che họ tên thật tại trang 1 dòng 4 bản gốc (`ET4248E_Exam1_Group_24.docx`, 6 trang, timestamp tạo file `2026-10-13T11:38:00Z`), thay bằng `202414880 and 202414878` rồi xuất PDF; giữ nguyên 100% nội dung học thuật còn lại. |
| KT2 | [kiem_tra_lan_2.md](kiem_tra_lan_2.md) | `10/11/2026` (`09:02:43 +0700`) | Fork `TranTuongVi/hmyt-project`, nhánh `gd5-proposed-model` (xác nhận tại Issue `fossbk-spec/hmyt-project#20`) | Commit 82d71b9397fb0776823678261fa7e4c0a1d1c45c (blob TV 997936a97f86ff2f3c63d8c7466b07851bdd0da0 tại `submissions/suy_giap_n24/report/kiem_tra_lan_2.md`; commit gốc TV e6854ee307f4b47a13b14d16d2892570cb8aab98) | Giữ nguyên từng byte bản tiếng Việt trong commit 82d71b9397fb0776823678261fa7e4c0a1d1c45c (đã hợp nhất thư mục từ `suy_giap_n24` / `suy_giap_nhom24` sang `thyroid_disease_classification_n24`). Ghi nhận thêm trong `kiem_tra_lan_3.md §0.2` bản tiếng Anh 4bb6e640358356120f66f970a4850566d09dcb6d ở `submissions/suy_giap_nhom24/report/kiem_tra_lan_2.md`. |
| KT3 | [kiem_tra_lan_3.md](kiem_tra_lan_3.md) | `29/12/2026` | Fork `TranTuongVi/hmyt-project`, nhánh `gd7-ieee-paper` (xác nhận tại Issue `#50`) | `(SHA 40 ký tự ghi trong comment xác nhận tại Issue fossbk-spec/hmyt-project#50)` | Bao gồm đầy đủ Phần `0, A, B, C, D, E, F` và hai tệp điểm thưởng [dmp.json](dmp.json) (RDA maDMP v1.2), [review_cheo_nhom28.md](review_cheo_nhom28.md). Đồng bộ bản sao lên thư mục Google Drive `02 Report/` (https://drive.google.com/drive/folders/1DbvZm5hhMaQdywcZ_aSn0y05u7Eor2v2?usp=sharing; thư mục con `Bai kiem tra/`). |

## Kiểm chứng bất biến của KT1 và KT2

1. **KT1 (`kiem_tra_lan_1.pdf` / `kiem_tra_lan_1.docx`):** Chỉ chỉnh sửa duy nhất dòng tác giả trang 1 thành `202414880 and 202414878`; toàn văn 6 trang, bảng biểu, phương trình và kết quả EDA giữ nguyên hoàn toàn so với bản nộp gốc. Đã quét kiểm tra tự động xác nhận không còn từ khóa họ tên thật.
2. **KT2 (`kiem_tra_lan_2.md`):** Trùng khớp 100% ở mức byte với git blob `997936a97f86ff2f3c63d8c7466b07851bdd0da0` tại commit `82d71b9397fb0776823678261fa7e4c0a1d1c45c:submissions/suy_giap_n24/report/kiem_tra_lan_2.md`:
   ```bash
   git diff 82d71b9397fb0776823678261fa7e4c0a1d1c45c:submissions/suy_giap_n24/report/kiem_tra_lan_2.md \
            HEAD:submissions/thyroid_disease_classification_n24/report/bai_kiem_tra/kiem_tra_lan_2.md
   ```
   *(Mọi đính chính và cập nhật từ KT1/KT2 đến Final đều được ghi minh bạch tại Phần `0` của [kiem_tra_lan_3.md](kiem_tra_lan_3.md).)*
