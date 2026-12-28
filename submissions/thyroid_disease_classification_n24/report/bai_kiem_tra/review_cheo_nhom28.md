# Đánh giá chéo bài nộp nhóm bạn — Nhóm `N28` (`type_2_diabetes_risk_prediction_using_clinical_and_lifestyle_factor`)

- **Nhóm thực hiện đánh giá:** `n24` (`202414878`, `202414880`) — Đề tài `3.0 thyroid_disease_classification` (cùng loại **dữ liệu bảng lâm sàng / EHR & survey**).
- **Nhóm được đánh giá:** `nhom28` (`N28`) — *Type 2 Diabetes Risk Prediction Using Clinical and Lifestyle Factors* (CDC BRFSS 2022).
- **Nguồn kiểm tra (chỉ đọc):** Fork `https://github.com/karma245/hmyt-project`, nhánh `gd5-proposed-model`, commit SHA `343ca590beec` (PR `fossbk-spec/hmyt-project#35`), thư mục `submissions/type_2_diabetes_risk_prediction_using_clinical_and_lifestyle_factor_N28/`.
- **Ghi chú tuân thủ quy định KT3:** Bài đánh giá chỉ ghi nhận bằng chứng kỹ thuật theo `review_project.py` và Biomedical Reproducibility Checklist gắn với `file:dòng` / cell cụ thể; **không chấm điểm** và **không đăng nhận xét lên PR `#35` của nhóm bạn**. *(Nhóm `n24` cần thông báo với giảng viên về việc tự chọn review chéo nhóm `N28` cùng nhóm dữ liệu bảng.)*

---

## 1. Kết quả chạy công cụ `review_project.py --online` (trên bản clone `343ca590beec`, mốc `M4`)

- **Lệnh thực thi:** `python scripts/review_project.py submissions/type_2_diabetes_risk_prediction_using_clinical_and_lifestyle_factor_N28 --online`
- **Tổng hợp:** **✅ 20 đạt · ⚠️ 4 cần cải thiện · ❌ 3 chưa đạt · 👤 5 cần GV đánh giá · ➖ 4 không áp dụng** (`0` cảnh báo nghiêm trọng tự động).

| Mốc | Tiêu chí | Dự báo tự động | Các mục cần chú ý (`⚠️` / `❌`) |
|---|---|---|---|
| M0 | Cấu trúc & thông tin bài nộp | 🟡 Đạt (3 ✅, 1 ⚠️) | `⚠️ S.MANIFEST`: `submission.json` không khớp tên thư mục & thiếu `topic_id` thật |
| M1 | Bài toán, Y văn, EDA | 🟢 Xuất sắc (4 ✅) | — |
| M2 | Quy tắc thép chống rò rỉ (8 đ) | 🔴 Nguy cơ < 70% (2 ✅, 1 ⚠️, 1 ❌) | `❌ M2.SPLIT_PATIENT`; `⚠️ M2.SPLIT_ASSERT` |
| M2 | Tiền xử lý, Baseline | 🟢 Xuất sắc (2 ✅) | — |
| M3 | Ablation Study | 🟢 Xuất sắc (1 ✅) | — |
| M3 | Huấn luyện & MLOps Tracking | 🟡 / 🔴 (0 ✅, 1 ⚠️, 1 ❌) | `⚠️ M3.REGULARIZATION`; `❌ M3.TRACKING` |
| M4 | Đa độ đo, CI, Calibration, XAI | 🟢 Xuất sắc (4 ✅) | — |
| M4 | Phân tích lỗi sai | 🟡 Đạt (1 ⚠️) | `⚠️ M4.ERROR_ANALYSIS` |
| IV | Liêm chính & trích dẫn | ❌ Phát hiện ở `I.CITATION_INTEGRITY` | `❌ I.CITATION_INTEGRITY` (citekey / DOI không khớp Crossref) |

---

## 2. Nhận xét chi tiết theo Biomedical Reproducibility Checklist & Kiểm toán kỹ thuật

| # | Mục kiểm tra | Ghi nhận (`Đạt` / `Chưa` / `Cần kiểm lại`) | Bằng chứng cụ thể (`file:dòng` / cell) & Giải thích chuyên môn |
|---|---|---|---|
| **1** | **Cấu trúc manifest & Ẩn danh PII** | **Cần sửa** | (a) `submission.json:2-7`: `topic_id` vẫn giữ chuỗi mẫu `"topic_id"`, `group_code` là `"nhom28"` trong khi tên thư mục kết thúc bằng `_N28`, và `milestone` vẫn ghi `"m4"` dù đã có báo cáo IEEE (`176060_N28_Diabetes_Risk_Prediction.docx`) và slide Final (`slides/176060_N28_Diabetes_Risk_Prediction_Final.pptx`). (b) Quy định lớp cấm ghi họ tên thật trên repo công khai, nhưng `README.md:4`, `data/datasheet.md:8` và `docs/ai_disclosure_log.md:5` vẫn ghi đầy đủ họ tên thật của hai thành viên (`S.MEMBERS` tự động chỉ quét `submission.json` nên chưa bắt lỗi này). |
| **2** | **Dữ liệu nguồn, phiên bản, giấy phép & định danh** | **Đạt** | `data/datasheet.md:1-98` tài liệu hóa rất chi tiết CDC BRFSS 2022 (`LLCP2022XPT.zip`, Public Domain/CC0), nêu rõ 13 bang chạy module `DIABTYPE` và công thức mã hóa thiếu (`7, 9, 77, 99 -> NaN`) ở `Type2_Diabetes_BRFSS2022_Clean_Pipeline.ipynb` [Cell 5 & Cell 7]. Rủi ro: `data/datasheet.md:96` nói tính SHA-256 động ở Cell 1 nhưng kiểm tra Cell 3 và Cell 5 của `Type2_Diabetes_BRFSS2022_Clean_Pipeline.ipynb` không thấy lệnh `hashlib.sha256` (checksum SHA-256 chỉ được ghi tĩnh trong `report/kiem_tra_lan_2.md:99`). |
| **3** | **Chia tập ở mức bệnh nhân + `assert`** | **Đạt một phần (chú ý mâu thuẫn chia tập!)** | Dữ liệu CDC BRFSS là khảo sát điện thoại cắt ngang 1 người = 1 dòng nên `❌ M2.SPLIT_PATIENT` tại `Cell 9` phần lớn là đặc thù dữ liệu thiếu `patient_id`; tuy nhiên đúng là thiếu `assert` kiểm tra trùng lặp / chồng chéo chỉ số sau chia (`⚠️ M2.SPLIT_ASSERT`). **Điểm không nhất quán nghiêm trọng cần rà lại:** `README.md:6`, `data/datasheet.md:24-25`, `model_results_summary.csv:2-7` và `176060_N28_Diabetes_Risk_Prediction.docx:P79-P80` đều công bố chia **80/20** (`N_Train = 69,428`, `N_Test = 17,358`, LightGBM AUC = `0.8072`), nhưng file notebook nộp kèm (`Type2_Diabetes_BRFSS2022_Clean_Pipeline.ipynb` [Cell 8 & Cell 9, dòng 4-16]) lại đang chạy chia **70/15/15** (`Train = 60,750`, `Val = 13,018`, `Test = 13,018`) và đầu ra Cell 11 cho `Random Forest AUC = 0.8133`, không khớp với `model_results_summary.csv` (`Random Forest AUC = 0.8000`). |
| **4** | **Fit tiền xử lý & chọn ngưỡng chỉ trên Train/Val** | **Đạt tốt** | `Type2_Diabetes_BRFSS2022_Clean_Pipeline.ipynb` [Cell 11, dòng 1-14] đóng gói `SimpleImputer`, `StandardScaler`, `OneHotEncoder(handle_unknown='ignore', drop='first')` vào `ColumnTransformer` + `Pipeline`, chỉ fit trên `X_train`; [Cell 11, dòng 57] tính `pos_weight` trên `y_train`; [Cell 11, dòng 100-105] tối ưu ngưỡng F1 trên `X_val` rồi mới đánh giá trên `X_test`. *(Lưu ý nhỏ: nếu giữ thiết kế 80/20 như báo cáo cuối thì cần chỉ rõ ngưỡng/siêu tham số trong bản 80/20 được chọn trên nội bộ Train CV chứ không dùng `Test`.)* |
| **5** | **Cố định random seed & Môi trường tái lập** | **Đạt một phần** | Cố định `RANDOM_STATE = 42` ở `Cell 9, 11, 16, 17`; `requirements.txt:1-10` khóa cứng phiên bản 10 thư viện (`==`). Tuy nhiên: (i) `Type2_Diabetes_BRFSS2022_Clean_Pipeline.ipynb` có cell cuối đánh số nhảy thứ tự (`Cell 17` exec=`10`, `Cell 19` exec=`9`), chưa `Restart & Run All`; (ii) `Cell 11, dòng 105` dùng `n_boot=300` trong khi `README.md` / `176060_N28_Diabetes_Risk_Prediction.docx:P79` ghi `1,000-iteration bootstrap` (trùng với cảnh báo lệch phiên bản 70/15/15 vs 80/20). |
| **6** | **Hệ thống đa độ đo, Calibration & 95% CI** | **Đạt** | `model_results_summary.csv:1-7` và `Cell 15` báo cáo rất đầy đủ ROC-AUC + 95% CI, PR-AUC, Balanced Accuracy, Brier score, Calibration-in-the-large, Calibration Slope và Decision Curve Analysis (DCA); đặc biệt `176060_N28_Diabetes_Risk_Prediction.docx:P90` phân tích sắc bén hiện tượng Linear SVM đạt Brier Score thấp (`0.0924`) nhưng F1 rất thấp (`0.129`) do lệch lớp. |
| **7** | **XAI & Phân tích lỗi sai** | **Đạt tốt (vượt cảnh báo tự động)** | `Cell 16` (Permutation Importance) và `Cell 17` (TreeSHAP trên `n=1,000` mẫu test, dòng 14-36 + bảng phân nhóm `TP/TN/FP/FN` theo `BMI`, `AGE_GROUP`, `GENHLTH`, `PHYSHLTH` ở dòng 38-68) rất trực quan. Phần `⚠️ M4.ERROR_ANALYSIS` chủ yếu do từ khóa trong báo cáo chưa mô tả sâu các ca điển hình (và `M4.XAI_CASES` cần thêm tối thiểu 3 ca TP + 2 ca FP/FN cấp cá nhân bằng waterfall/force plot). |
| **8** | **Truy vết số liệu ra output** | **Cần kiểm lại** | `review_project.py` ghi nhận 54/73 số liệu trong báo cáo tìm thấy trong output, nhưng như đã chỉ ở mục (3), cần chạy lại toàn bộ `Type2_Diabetes_BRFSS2022_Clean_Pipeline.ipynb` theo đúng cấu hình **80/20** (`N_Train = 69,428`, `N_Test = 17,358`, `n_boot = 1000`) để các cell output trong notebook khớp 100% với `model_results_summary.csv` và bảng III–IV trong báo cáo `.docx`. |
| **9** | **Tính toàn vẹn trích dẫn & DOI (`.bib`)** | **Chưa** | Kiểm tra `references.bib` qua Crossref (`review_report` `I.CITATION_INTEGRITY`) phát hiện **2 DOI gắn nhầm sang bài báo khác** và **1 DOI trả về 404**: (i) `references.bib:98` (mục `@article` #9, Ganie et al. 2022) trỏ tới tiêu đề Crossref *"Familial hypercholesterolemia in an Iranian family due to a mutation in the APOE gene"*; (ii) `references.bib:110` (mục `@article` #10, Hu et al. 2020) trỏ tới tiêu đề Crossref *"Resveratrol promotes osteogenesis and alleviates osteoporosis by inhibiting p53"*; (iii) `report/kiem_tra_lan_2.md:25` (bài #5, Deberneh & Kim 2021) chứa link DOI trên tạp chí IJERPH trả về 404 trên Crossref. Đây là lỗi quan trọng cần đối chiếu lại trang đầu PDF gốc trước bản nộp cuối. |
| **10** | **Khai báo dùng AI (`AI Disclosure`)** | **Đạt (cần ẩn danh)** | `docs/ai_disclosure_log.md:1-22` trình bày rõ công cụ, tác vụ và cách kiểm chứng từng bước; chỉ cần che họ tên thật tại dòng 5 (`docs/ai_disclosure_log.md:5`). |

---

## 3. Ba đề xuất cải thiện ưu tiên cho nhóm bạn (trên cơ sở bằng chứng)

1. **Đồng bộ phiên bản thí nghiệm duy nhất (`80/20` vs `70/15/15`):** Cập nhật và chạy lại `Restart & Run All` file `Type2_Diabetes_BRFSS2022_Clean_Pipeline.ipynb` theo đúng cấu hình được báo cáo ở `.docx` & `.csv` (hoặc ngược lại), bảo đảm mọi con số trong notebook output khớp 100% với `model_results_summary.csv` và `ablation_results.csv`, đồng thời bổ sung `assert` kiểm tra tách biệt chỉ số và lưu hash SHA-256 thực tế khi tải file `.XPT`.
2. **Kiểm toán lại toàn bộ DOI trong `references.bib` và `kiem_tra_lan_2.md`:** Sửa 2 DOI bị lệch bài báo tại `references.bib:98` (mục Ganie et al. 2022) và `references.bib:110` (mục Hu et al. 2020) cùng DOI lỗi 404 tại `report/kiem_tra_lan_2.md:25` (mục Deberneh & Kim 2021), đối chiếu trực tiếp trang đầu PDF gốc để tránh rủi ro liên quan chính sách trích dẫn.
3. **Chuẩn hóa `submission.json` và ẩn danh họ tên:** Sửa `submission.json:2-7` (`topic_id`, `group_code = "nhom28"` khớp hậu tố thư mục hoặc đổi tên thư mục sang `_nhom28`, cập nhật `milestone = "final"`) và thay họ tên thật bằng MSSV trong `README.md:4`, `data/datasheet.md:8` và `docs/ai_disclosure_log.md:5`.
