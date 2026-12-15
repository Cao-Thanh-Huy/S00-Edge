# S00-Edge

Kho phát hành **đã mã hóa** của S00 EdgeCore. Repo công khai, nhưng mọi nội dung (code, preset, báo cáo, nghiên cứu, nhật ký)
chỉ nằm trong file `*.age`, mã hóa bằng [age](https://age-encryption.org) cho từng người có khóa trong `keys/recipients.txt`.
Không có mật khẩu chung. Quy tắc làm việc: [`AGENTS.md`](AGENTS.md) · Bảo mật & khóa: [`SECURITY.md`](SECURITY.md) · Quy trình kiểm định: [`QUY_TRINH_KIEM_DINH.md`](QUY_TRINH_KIEM_DINH.md).

## Cấu trúc

```
releases/vX.Y/   s00_vXY_<ngày>.tar.age + SHA256SUMS   bản phát hành (python/, mt5/, presets, báo cáo) — không ghi đè tên cũ
research/        s00_research_<ngày>.tar.age           script + tài liệu + kết quả nhỏ (không kèm dữ liệu giá; phần nặng ở Release lưu trữ)
nhat_ky/         NNNN.age                              MỖI thử nghiệm 1 file — đọc trước khi thử bất cứ gì
keys/            recipients.txt                        khóa công khai được đọc
scripts/s00.sh                                         giải mã / đóng gói / nhật ký / kiểm checksum
```

Kết quả nghiên cứu cũ, nặng (log/báo cáo MT5, CSV trung gian) đã tách sang GitHub Release **`research-luutru-20261105`** (`s00_research_luutru_20261105.tar.age`, mã hóa age, thư mục gốc `S00_NghienCuu/` — bung cùng chỗ với gói `research/` là đủ). Gói trong git chỉ còn vài MB nên repo không phình thêm mỗi lần cập nhật.

Dữ liệu giá (không mã hóa, ~550 MB) nằm ở GitHub Release **`data-20261101`** (kèm đặc tả chi tiết `DATA_MT5_XM_README.md`), không nằm trong lịch sử git.
`install_data.sh` tải đủ, kiểm `SHA256SUMS` rồi bung. **Chọn đúng bộ cho đúng việc:**

| Gói | Thư mục | Dùng để |
|---|---|---|
| **`s00_data_xm_20261021.zip`** (48.5 MB) — **BỘ CHUẨN** | `data/xm_20261021/` | So Python ↔ MT5, và giữa các máy. Cùng nến MT5 XM dùng, đã làm sạch. Dấu vân tay `21bf2452159ac879` (`python du_lieu_chuan.py kiem <thư mục>`). Chạy `--data ../data/xm_20261021`, **không** thêm `--xm` (spread đã là spread thật). |
| `s00_data_xm_EURUSD.zip` (34.9 MB) | `data/xm_20261021/` | Bổ sung `EURUSD` (`EURUSDmicro` XM đã làm sạch: `D1`, `H1`, `M15`, `M5`, `specs_EURUSD.csv`, `manifest_EURUSD.json`) vào bộ chuẩn XM mà không đổi dấu vân tay 6 mã gốc. |
| `s00_data_python_full_20261101.zip` (92 MB) | `data/xasset_h1`, `intraday_long`, `intraday_eth`, `intraday_fx`, `holdout_*` | Nghiên cứu 3 giai đoạn 2014-17 / 2017-21 / 2022-26 (chuẩn ĐẠT 10/10 ô). Nhiều nguồn (Binance, HistData, Exness) — **không** dùng để so với MT5. |
| `python_csv_data.zip` (49.8 MB) — bản THÔ | `data/intraday/` | Chỉ để đối chiếu: còn nến D1/H1 thưa lẫn đầu file intraday và spread = 0 trước 2017 (engine sẽ coi là phí 0). |
| `mt5_xm_<SYMBOL>.zip` × 7 | `bases/XMGlobal-MT5 20/history/` | Lịch sử `.hcc` gốc cho MT5 Strategy Tester (gồm thêm `mt5_xm_EURUSDmicro.zip`). |

Vùng dùng được của bộ chuẩn XM: Vàng/USDJPY/EURUSD từ 6/2014, S&P/Nasdaq từ 6/2016, BTC/ETH từ 7/2017 (tin cậy từ 2018).
XM **không có nến cuối tuần BTC/ETH trước 2022** và spread crypto 2018–2021 rất cao — kết quả giai đoạn đó trên XM khác hẳn sàn 24/7.

Độ sâu bản THÔ `python_csv_data.zip` + `s00_data_xm_EURUSD.zip` (21 file CSV xuất trực tiếp từ MT5 `XMGlobal-MT5 20`, giờ UTC, spread thật trên từng nến):
  - **Vàng (`XAUUSD` / `GOLDmicro`)**: D1 từ **`2011-01-02`** (`4,079` nến) · Intraday (`M5`, `M15`, `H1`) từ **`2013-05-09`** (`880,199` nến M5 — 13.5 năm).
  - **Yên Nhật (`USDJPY` / `USDJPYmicro`)**: D1 từ **`2011-01-02`** (`4,140` nến) · Intraday (`H1`) từ **`2013-05-16`** (`83,877` nến H1 — 13.5 năm).
  - **Euro / USD (`EURUSD` / `EURUSDmicro`)**: D1 từ **`2010-01-03`** (`4,325` nến) · Intraday (`H1` từ **`2013-05-01`** — `83,659` nến; `M15`/`M5` từ **`2014-06-01`** — `308,043` nến M15 / `923,575` nến M5).
  - **S&P 500 (`US500` / `US500Cash`)**: D1 từ **`2011-08-07`** (`4,079` nến) · Intraday (`H1`) từ **`2016-05-26`** (`62,621` nến H1 — 10.5 năm).
  - **Nasdaq 100 (`USTEC` / `US100Cash`)**: D1 từ **`2011-09-18`** (`4,045` nến) · Intraday (`H1`) từ **`2016-05-26`** (`62,563` nến H1 — 10.5 năm).
  - **Bitcoin (`BTCUSD`)**: D1 từ **`2013-01-01`** (`3,966` nến) · Intraday (`M5`, `M15`, `H1`) từ **`2016-12-13`** (`835,805` nến M5 — 10 năm).
  - **Ethereum (`ETHUSD`)**: D1 từ **`2016-11-07`** (`3,178` nến) · Intraday (`M15`, `H1`) từ **`2016-12-05`** (`285,998` nến M15 — 10 năm).
- 7 gói `mt5_xm_<SYMBOL>.zip`: Toàn bộ file `.hcc` gốc (`2003–2026`) của máy chủ `XMGlobal-MT5 20`.

Bộ dữ liệu chuẩn **Exness MT5** (không mã hóa, ~335 MB) nằm ở GitHub Release **`data-exness-20261212`** (kèm `DATA_EXNESS_README.md`, `install_exness_data.sh`, `SHA256SUMS` và gói báo cáo MT5 mã hóa `s00_mt5_exness_htm_20261212.tar.age`):
- **`s00_data_exness_20261212.zip`** (70 MB) — 15 file CSV chuẩn UTC+0 (`BTCUSD`/`ETHUSD` `D1/H1/M15/M5` từ `2018-02-09 → 2026-12-12` đủ cuối tuần 24/7; `XAUUSD` `D1/H1/M15/M5` và `USDJPY` `D1/H1/M15` từ `2017-01-03 → 2026-12-11`) kèm `manifest.json`, `specs.csv`, `nguon.csv`; dấu vân tay 4 mã chuẩn `147e397be1375109`.
- 4 gói `mt5_exness_{BTCUSDm,ETHUSDm,XAUUSDm,USDJPYm}.zip`: Lịch sử `.hcc` M1 gốc để giải nén vào `Bases/<ExnessServer>/history/` cho MT5 Strategy Tester.

## Bắt đầu (máy mới)

```bash
# 1) cài age:  Windows: winget install FiloSottile.age | macOS: brew install age | Linux: apt install age
# 2) đặt khóa bí mật của bạn ở ~/.s00/age_key.txt  (hoặc đặt biến S00_AGE_KEY trỏ tới file khóa)
git clone https://github.com/Cao-Thanh-Huy/S00-Edge.git && cd S00-Edge
sh scripts/s00.sh verify        # kiểm SHA-256 mọi file .age
sh scripts/s00.sh unpack-all    # bung bản mới nhất + gói nghiên cứu + nhật ký vào ./_giai_ma/ (không bao giờ bị commit)
# 3) dữ liệu giá cho backtest Python (+ lịch sử MT5 XM nếu cần)
curl -fLO https://github.com/Cao-Thanh-Huy/S00-Edge/releases/download/data-20261101/install_data.sh
sh install_data.sh ./_giai_ma/S00_EdgeCore_v51_XM "<thư mục bases/XMGlobal-MT5 20>"
# 4) hoặc bộ dữ liệu chuẩn Exness MT5 (Release data-exness-20261212)
curl -fLO https://github.com/Cao-Thanh-Huy/S00-Edge/releases/download/data-exness-20261212/install_exness_data.sh
sh install_exness_data.sh ./data "<tùy_chọn: thư_mục_Bases/Exness-MT5Trial7/history>"
```

Chưa có khóa? Tạo bằng `age-keygen -o ~/.s00/age_key.txt` rồi gửi chủ repo dòng `Public key: age1...` (xem `SECURITY.md`).

## Bản phát hành

| Bản | File | Ghi chú công khai |
|---|---|---|
| v5.91 | `releases/v5.91/s00_v591_20261128.tar.age` | Bản đang chạy live — tích hợp hai cải tiến vệ sinh thực thi chọn lọc sau lộ trình kiểm định ba giai đoạn (nhật ký 0062, kiểm chứng MT5 & triển khai live 0063), giữ nguyên kiến trúc lõi v5.9, bổ sung tùy chọn cấu hình cân bằng rủi ro và bot đồng hành v4.71; đã biên dịch EA & bot đồng hành, giữ tương thích ngược tuyệt đối preset cũ |
| v5.9 | `releases/v5.9/s00_v59_20261127.tar.age` | Bản trước — tổng hợp nâng cấp chọn lọc sau lộ trình nghiên cứu 24 hạng mục và kiểm định loại trừ toàn cục (nhật ký 0060, kiểm chứng MT5, vá vận hành & triển khai live 0061), kế thừa đầy đủ bản vá live 0052–0055, bổ sung cứng hóa vận hành thực thi và bot đồng hành v4.70; đã biên dịch EA & bot đồng hành, giữ tương thích ngược tuyệt đối preset cũ |
| v5.8 | `releases/v5.8/s00_v58_20261125.tar.age` | Ứng viên kiểm chứng MT5 — bổ sung mở rộng cấu trúc phi-xu-hướng thuần giá sau kiểm định loại trừ diện rộng (nhật ký 0058), kế thừa đầy đủ bản vá vận hành 0052–0055 và bot đồng hành v4.67; kiểm chứng độc lập MT5 0059: tạm hoãn triển khai, giữ nguyên bản live v5.7 ở quy mô vốn hiện tại |
| v5.7 | `releases/v5.7/s00_v57_20261122.tar.age` | Bản trước — mở rộng đối xứng hai chiều và điều phối chu kỳ vĩ mô nhân quả (nhật ký 0050, kiểm chứng MT5 & triển khai live 0051, vá vận hành & bot đồng hành 0052–0055); đã biên dịch EA & bot đồng hành, giữ tương thích ngược tuyệt đối preset cũ |
| v5.6 | `releases/v5.6/s00_v56_20261122.tar.age` | Bản trước — nâng cấp điều phối theo chu kỳ dài hạn đa pha (nhật ký 0048, kiểm chứng MT5 & triển khai live 0049); đã biên dịch EA & bot đồng hành, giữ tương thích ngược tuyệt đối preset cũ |
| v5.5 | `releases/v5.5/s00_v55_20261120.tar.age` | Bản trước — bổ sung mở rộng sau kiểm toán toàn diện vũ trụ thị trường (nhật ký 0046, kiểm chứng MT5 & triển khai live 0047); đã biên dịch EA, giữ tương thích ngược preset cũ & kèm bot đồng hành |
| v5.4 | `releases/v5.4/s00_v54_20261120.tar.age` | Bản trước — tổng hợp nâng cấp cấu trúc sau rà soát toàn diện (nhật ký 0044, kiểm chứng MT5 & triển khai live 0045); đã biên dịch EA, giữ tương thích ngược preset cũ & kèm bot đồng hành |
| v5.3 | `releases/v5.3/s00_v53_20261118.tar.age` | Bản trước — hợp nhất nhánh bổ trợ và lớp bảo vệ vận hành thực tế (nhật ký 0042, kiểm chứng MT5 0043); đã biên dịch EA & kèm bot đồng hành |
| v5.2 | `releases/v5.2/s00_v52_20261103.tar.age` | Bản trước — v5.1.2 + một thay đổi tỉ trọng có điều kiện theo quyết định chủ repo (nhật ký 0017); EA CHƯA biên dịch, preset cũ = v5.1.2 (đọc README trong gói) |
| v5.1.2 | `releases/v5.1.2/s00_v512_20261103.tar.age` | Bản trước — nâng cấp một chân theo quyết định chủ repo (nhật ký 0016) |
| v5.1.1 | `releases/v5.1.1/s00_v511_20261102.tar.age` | Bản trước — chiến lược & EA như v5.1, engine Python khớp EA (nhật ký 0008); preset như nhật ký 0003 |
| v5.1 | `releases/v5.1/s00_v51_20261101.tar.age` | Bản trước (engine Python cũ) |
| v5.0 | `releases/v5.0/s00_v50_20261030.tar.age` | Bản trước, để đối chiếu |

## Quy tắc nhật ký (bắt buộc)

1. Trước khi thử: `sh scripts/s00.sh unpack-all` rồi đọc `_giai_ma/nhat_ky/` (bắt đầu từ `0001.md`). Đã thử rồi thì không chạy lại.
2. Sau MỌI lần thử, kể cả thất bại: `sh scripts/s00.sh log-new <file.md> <ĐẠT|BÁC|GHI CHÚ> <người>` → thêm `nhat_ky/NNNN.age`
   và 1 dòng vào bảng dưới. Commit cả hai.
3. Bảng dưới chỉ ghi số / ngày / người / kết luận — KHÔNG ghi tên chân, tham số hay số liệu (repo công khai).

## Nhật ký thử nghiệm

| # | Ngày | Người | Kết luận |
|---|---|---|---|
| 0001 | 2026-11-03 | Claude | GHI CHÚ — tổng hợp mọi giả thuyết v4.4 → v5.1.2 (cập nhật thường xuyên) |
| 0002 | 2026-11-01 | Huy | GHI CHÚ — nhật ký v5.0 → v5.1 (có đính chính) |
| 0003 | 2026-11-01 | Claude | ĐẠT — đánh giá độc lập v5.1, chọn preset |
| 0004 | 2026-11-01 | Claude | GHI CHÚ — kiểm bộ dữ liệu XM xuất từ MT5 (đạt múi giờ/giá; 4 lỗi cần sửa) |
| 0005 | 2026-11-01 | Claude | GHI CHÚ — Python ↔ MT5 cùng dữ liệu XM: lệch giảm 3–5 lần, nguồn dữ liệu là nguyên nhân chính |
| 0006 | 2026-11-01 | Claude | ĐẠT — v5.1 KeepSpx so với v5 trên bộ chuẩn XM: nâng cấp nhỏ nhưng nhất quán |
| 0007 | 2026-11-02 | Claude | BÁC — v5.2: kiểm các đề xuất cải tiến của AI khác (mọi thay đổi bị bác, 1 ghi chú theo dõi) |
| 0008 | 2026-11-02 | Claude | ĐẠT — engine Python khớp EA (sửa parity); v5.1 KeepSpx vẫn đạt trên engine mới |
| 0009 | 2026-11-02 | Claude | BÁC — 3 biến thể bộ lọc nén cho chân lệnh chờ |
| 0010 | 2026-11-02 | Claude | BÁC — ý tưởng chân chỉ số trong phiên (dừng ở Cổng 1) |
| 0011 | 2026-11-02 | Claude | BÁC — giữ lệnh qua đêm cho một chân FX |
| 0012 | 2026-11-02 | Claude | BÁC — đánh đảo chiều / sideway trên 34 mã + cặp (dừng ở Cổng 1) |
| 0013 | 2026-11-02 | Claude | BÁC — bắt đáy theo xu hướng khung lớn (dừng ở Cổng 1) |
| 0014 | 2026-11-03 | Claude | GHI CHÚ — nhường vốn mềm cho một chân FX khi giữ qua đêm (tiền đề của 0016) |
| 0015 | 2026-11-03 | Claude | GHI CHÚ — tinh chỉnh hậu nghiệm cho một chân FX (tiền đề của 0016) |
| 0016 | 2026-11-03 | Claude | ĐẠT — đánh giá toàn diện; chủ repo duyệt nâng cấp một chân, phát hành v5.1.2 |
| 0017 | 2026-11-03 | Claude | ĐẠT — chủ repo duyệt phát hành v5.2 (khung v2: ứng viên forward); các tổ hợp đề xuất kèm theo bị bác |
| 0018 | 2026-11-04 | Claude | GHI CHÚ — rà soát lại các thay đổi trong gói và ứng viên cũ trên engine khớp EA; không đổi gói |
| 0019 | 2026-11-04 | Claude | GHI CHÚ — chi phí thực thi, capacity và đòn bẩy: chỉ xét live ở điều kiện chi phí gần đây, quy mô vốn giới hạn |
| 0020 | 2026-11-04 | Claude | GHI CHÚ — công cụ chấm có phạt đa kiểm định; đề xuất chưa áp dụng vào quy trình |
| 0021 | 2026-11-04 | Claude | BÁC — phân bổ lại tỉ trọng cấp danh mục; giữ tỉ trọng hiện tại |
| 0022 | 2026-11-04 | Antigravity | GHI CHÚ — biên dịch EA v5.2, kiểm định MT5 Strategy Tester và đối chiếu 7 ngày lệnh thực tế (khớp kịch bản code) |
| 0023 | 2026-11-04 | Claude | GHI CHÚ — kiểm lại 0022 bằng dữ liệu & log live: nhiều số liệu sai, tuần live chưa phải forward của v5.2; bản sửa lỗi vận hành v5.2.1 (không đổi logic) |
| 0024 | 2026-11-04 | Claude | GHI CHÚ — rà soát & vá bot Telegram/chart đi kèm: bảo mật danh sách người nhận, không nạp lại EA, chống spam/treo mạng (không đổi chiến lược) |
| 0025 | 2026-11-04 | Claude | GHI CHÚ — hướng dẫn & checklist triển khai bản ổn định trên máy live (dành cho chatbot trên server) |
| 0026 | 2026-11-05 | Claude | BÁC — kiểm chứng độc lập hai vòng đề xuất chân mới của AI khác: không giữ được trên dữ liệu ngoài mẫu, không đưa vào gói; kèm kiểm edge từng chân của gói bằng placebo (không đổi gói) |
| 0027 | 2026-11-05 | Claude | BÁC — thêm hoặc thay chân bằng đề xuất mới không hơn giữ nguyên; chỉ báo sơn lại và vào lệnh sớm bằng tín hiệu tạm / đa khung không có edge sau phí; khôi phục gói local về đúng bản phát hành hiện hành (không đổi gói) |
| 0028 | 2026-11-06 | Claude | BÁC — chạy từng chân của bản hiện hành trên các mã forex/retail phổ biến: không chân nào dùng chung được cho các cặp forex chính; chỉ một cặp chân–mã được đề cử kiểm tiếp bằng dữ liệu sàn (không đổi gói) |
| 0029 | 2026-11-06 | Claude | BÁC — kiểm độ bền, dữ liệu sàn và cấp danh mục cho cặp chân–mã được đề cử ở 0028: đóng góp vào danh mục không vượt mức của một chân ngẫu nhiên; không thêm mã mới vào EA (không đổi gói) |
| 0030 | 2026-11-07 | Antigravity | GHI CHÚ — thử nghiệm bổ sung dữ liệu ngoại sinh (phái sinh & vĩ mô liên thị trường) làm hệ số điều chỉnh rủi ro mềm và module thu thập dữ liệu cho EA: cải thiện trên các kịch bản kiểm thử MT5 nhưng giữ làm module tùy chọn, không nâng cấp bản phát hành (không đổi gói) |
| 0031 | 2026-11-14 | Antigravity | GHI CHÚ — bổ sung bộ lọc chi phí cho nhánh cày khối lượng tài khoản nhỏ và đồng bộ EA/preset kiểm thử MT5 (không đổi gói phát hành) |
| 0032 | 2026-11-14 | Antigravity | GHI CHÚ — tích hợp cơ chế dùng vốn nhàn rỗi & nhường ký quỹ tự động chung với bản chính trên tài khoản nhỏ, kiểm chứng MT5 Strategy Tester (không đổi gói phát hành) |
| 0033 | 2026-11-14 | Antigravity | GHI CHÚ — hợp nhất nhánh cày khối lượng vào bản hiện hành với cơ chế chạy song song khi dư hạn mức và nhường vốn chọn lọc khi cạn dư địa; kiểm chứng parity và đa chế độ (không đổi gói phát hành) |
| 0034 | 2026-11-14 | Antigravity | GHI CHÚ — đối chứng hai hướng tích hợp nhánh cày khối lượng, siết bộ lọc chọn lọc, bổ sung đặt cọc hạn mức cho lệnh chờ và chế độ trần vốn tùy chọn (không đổi gói phát hành) |
| 0035 | 2026-11-14 | Claude | GHI CHÚ — kiểm chứng độc lập v5.23 trên MT5 Strategy Tester: biên dịch sạch, parity tuyệt đối khi tắt Backcom, nhánh Backcom chạy ổn định; nhưng chưa đạt luật ĐẠT (A/B/C chưa đủ ô) và mức tăng thực tế chưa cộng backcom |
| 0036 | 2026-11-15 | Antigravity | GHI CHÚ — thống kê chi tiết theo khung giờ/phiên/chế độ của nhánh cày khối lượng, đính chính đối chứng cấu hình năm hiện tại và bổ sung điều tiết khối lượng tự động tùy chọn (không đổi gói phát hành) |
| 0037 | 2026-11-15 | Antigravity | GHI CHÚ — siết điều kiện kích hoạt song song và lọc gọn rổ tín hiệu cho nhánh phụ nghiên cứu, kiểm chứng trên bộ kiểm chuẩn và trình mô phỏng giao dịch (không đổi gói phát hành) |
| 0038 | 2026-11-16 | Antigravity | GHI CHÚ — mở rộng điều tiết quy mô theo dư địa vốn rỗi và nâng cấp bộ lọc chất lượng tín hiệu cho nhánh phụ nghiên cứu (không đổi gói phát hành) |
| 0039 | 2026-11-16 | Antigravity | GHI CHÚ — hợp nhất điều kiện kích hoạt song song với cơ chế điều tiết quy mô theo vốn rỗi và tinh gọn rổ tín hiệu cho nhánh phụ nghiên cứu (không đổi gói phát hành) |
| 0040 | 2026-11-16 | Antigravity | GHI CHÚ — khảo sát mở rộng danh mục và hướng tín hiệu mới cho nhánh phụ nghiên cứu, bổ sung tín hiệu đa tài sản kèm cơ chế chống trùng lặp vị thế và đạt chuẩn bộ kiểm định (không đổi gói phát hành) |
| 0041 | 2026-11-18 | Antigravity | GHI CHÚ — tối ưu nhánh phụ nghiên cứu cho tài khoản tiêu chuẩn vốn nhỏ, xuất hai cấu hình cân bằng lợi nhuận và mượt đường cong vốn (không đổi gói phát hành) |
| 0042 | 2026-11-18 | Antigravity | ĐẠT — tổng hợp kiểm định và phát hành bản nâng cấp tiếp theo kèm lớp tự động kiểm tra tài khoản, co giãn đỉnh vốn và hàng đợi cảnh báo (EA chưa biên dịch trên máy đóng gói) |
| 0043 | 2026-11-18 | Huy | ĐẠT / GHI CHÚ — xác nhận biên dịch & kiểm chứng MT5 v5.3 (1m OHLC & Every tick), cập nhật bot Telegram đồng hành và triển khai live |
| 0044 | 2026-11-20 | Huy/Antigravity | ĐẠT — tổng hợp kiểm định toàn diện từng thành phần và đóng gói ứng viên phát hành mới để kiểm chứng MT5 (EA chưa biên dịch trên máy đóng gói) |
| 0045 | 2026-11-20 | Huy/Antigravity | ĐẠT — xác nhận biên dịch & kiểm chứng MT5 v5.4 đa giai đoạn (1m OHLC & Every tick), cập nhật bot Telegram đồng hành và triển khai live |
| 0046 | 2026-11-20 | Huy/Antigravity | ĐẠT — kiểm toán mở rộng vũ trụ thị trường ngoài danh mục và đóng gói ứng viên kiểm chứng MT5 (EA chưa biên dịch trên máy đóng gói) |
| 0047 | 2026-11-20 | Huy/Antigravity | ĐẠT — xác nhận biên dịch & kiểm chứng MT5 v5.5 đa giai đoạn (1m OHLC & Every tick), cập nhật bot Telegram đồng hành và triển khai live |
| 0048 | 2026-11-22 | Huy/Antigravity | ĐẠT — kiểm định toàn diện điều phối theo chu kỳ dài hạn đa pha và đóng gói ứng viên kiểm chứng MT5 (EA & bot đồng hành chưa biên dịch trên máy đóng gói) |
| 0049 | 2026-11-22 | Huy/Antigravity | ĐẠT — xác nhận biên dịch & kiểm chứng MT5 v5.6 đa giai đoạn (1m OHLC & Every tick), cập nhật bot Telegram đồng hành và triển khai live |
| 0050 | 2026-11-22 | Huy/Antigravity | ĐẠT — kiểm định toàn diện chu kỳ vĩ mô, mở rộng đối xứng hai chiều và đối chứng tiến hóa đa phiên bản; đóng gói ứng viên phát hành mới để kiểm chứng MT5 (EA & bot đồng hành chưa biên dịch trên máy đóng gói) |
| 0051 | 2026-11-22 | Huy/Antigravity | ĐẠT — xác nhận biên dịch & kiểm chứng MT5 v5.7 đa giai đoạn (1m OHLC & Every tick), cập nhật bot đồng hành và triển khai live |
| 0052 | 2026-11-23 | Huy/Antigravity | GHI CHÚ — vá lỗi vận hành live cho EA v5.7 và nâng cấp bot đồng hành v4.63 (giám sát EA, xuất lịch sử JSON, giao diện gọn; không đổi chiến lược) |
| 0053 | 2026-11-23 | Huy/Antigravity | GHI CHÚ — vá lỗi làm tròn khối lượng nhỏ trên EA v5.7 và nâng cấp bot đồng hành v4.64 (hiển thị lot động & trạng thái chờ lệnh chính; không đổi chiến lược) |
| 0054 | 2026-11-24 | Huy/Antigravity | GHI CHÚ — nâng cấp bot đồng hành v4.65: tách luồng đăng mở/đóng lệnh tự động reply cho kênh công khai (không đổi chiến lược) |
| 0055 | 2026-11-24 | Huy/Antigravity | GHI CHÚ — nâng cấp bot đồng hành v4.66: giới hạn timeout WinHTTP chống treo mạng, bỏ fallback thừa và tự xoay vòng file chẩn đoán (không đổi chiến lược) |
| 0056 | 2026-11-25 | Huy/Antigravity | BÁC — kiểm định loại trừ các nhánh mở rộng còn sót, bộ lọc chống nhiễu tin, mùa vụ theo lịch và bốn hướng chế độ thị trường / quản trị rủi ro cụm trên nền bản hiện hành: không hướng nào vượt chuẩn đa kiểm định, giữ nguyên gói v5.7 (không đổi gói) |
| 0057 | 2026-11-25 | Huy/Antigravity | BÁC / GHI CHÚ — nghiên cứu bản đồ dòng tiền xuyên thị trường và kiểm định bộ lọc ngoại sinh trên nền bản hiện hành: không vượt chuẩn đa kiểm định nên giữ nguyên gói v5.7; ghi nhận một nhánh độc lập tách riêng ngoài sàn hiện tại |
| 0058 | 2026-11-25 | Huy/Antigravity | GHI CHÚ / ĐẠT (ứng viên) — nghiên cứu cấu trúc phục hồi sau sập mạnh và kiểm định loại trừ năm họ chiến lược phi-xu-hướng mới; bác toàn bộ năm họ phụ, đóng gói ứng viên v5.8 (hai cấu hình bảo thủ, kế thừa bản vá live 0052–0055 và bot đồng hành v4.67) để kiểm chứng độc lập trên MT5 Strategy Tester (EA & bot đồng hành chưa biên dịch trên máy đóng gói) |
| 0059 | 2026-11-26 | Huy/Antigravity | GHI CHÚ / TẠM HOÃN — biên dịch sạch và kiểm chứng độc lập ứng viên v5.8 trên MT5 Strategy Tester đa giai đoạn và đa mức vốn: xác nhận tương thích ngược tuyệt đối và không lỗi thực thi, nhưng hiệu quả giai đoạn gần đây và thực tế lô tối thiểu tại quy mô vốn hiện tại chưa đủ thuyết phục để thay bản live v5.7; giữ nguyên bản live hiện hành |
| 0060 | 2026-11-27 | Huy/Antigravity | ĐẠT — hoàn tất lộ trình nghiên cứu 24 hạng mục, kiểm định loại trừ toàn cục và đóng gói ứng viên phát hành v5.9 kèm cứng hóa vận hành thực thi và bot đồng hành v4.68 (EA & bot đồng hành chưa biên dịch trên máy đóng gói) |
| 0061 | 2026-11-27 | Huy/Antigravity | ĐẠT — xác nhận biên dịch & kiểm chứng MT5 v5.9 đa giai đoạn (1m OHLC, Every tick & forward mù), vá chốt vận hành, hiệu chỉnh bảng xếp hạng trên bot đồng hành v4.70 và triển khai live |
| 0062 | 2026-11-28 | Huy/Antigravity | ĐẠT — hoàn tất kiểm định ba giai đoạn tối ưu danh mục và đóng gói ứng viên phát hành v5.91 (EA & bot đồng hành chưa biên dịch trên máy đóng gói) |
| 0063 | 2026-11-28 | Huy/Antigravity | ĐẠT — xác nhận biên dịch & kiểm chứng MT5 v5.91 đa giai đoạn (1m OHLC, Every tick & forward mù), vá hiển thị bot đồng hành v4.71 và triển khai live |
| 0064 | 2026-11-28 | Huy/Antigravity | GHI CHÚ — đóng gói độc lập nhánh thử nghiệm v5.0 tách biệt hoàn toàn bản live v5.91 vào gói mã hóa riêng trong research/ (đã biên dịch sạch và kiểm chứng MT5 Strategy Tester; không đổi bản phát hành live) |
| 0065 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — đóng gói độc lập nhánh thử nghiệm v5.1 (vá vận hành thực thi và tối ưu đóng lệnh đối ứng, đã biên dịch sạch và kiểm chứng MT5 đa khung kèm Every tick; bác bỏ các hướng mở rộng không đạt chuẩn; không đổi bản phát hành live v5.91) |
| 0066 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — đóng gói độc lập nhánh thử nghiệm v5.11 (vá bốn lỗi vận hành thực thi và bổ sung cầu chì vệ sinh giãn chênh lệch chọn lọc, đã biên dịch sạch và kiểm chứng MT5 đa khung kèm Every tick và forward mù; bác bỏ các hướng mở rộng còn lại không đạt chuẩn; không đổi bản phát hành live v5.91) |
| 0067 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — đóng gói độc lập nhánh thử nghiệm v5.12 (bổ sung triệt tiêu cặp đối ứng trước giờ chuyển ngày, cơ chế thoát hiểm hai tầng làm cấu hình mặc định và vá chống khóa vòng, đã biên dịch sạch và kiểm chứng MT5 đa khung kèm Every tick và stress đòn bẩy; bác bỏ các hướng mở rộng đa tài sản, chia nhỏ khung và điều chỉnh khối lượng động không đạt chuẩn; không đổi bản phát hành live v5.91) |
| 0068 | 2026-11-29 | OS/Antigravity | GHI CHÚ / BÁC — kiểm định loại trừ toàn diện các hướng đánh biên ngang, triệt tiêu nhóm lệnh hòa vốn, bộ lọc chế độ thay thế, mở rộng tầng thoát hiểm và tách nhiều khung giờ độc lập (đa giai đoạn dài hạn kèm kiểm chứng MT5 Strategy Tester thật): không thay đổi chiến lược nào vượt bản chuẩn; bổ sung phân tích phân bổ danh mục song song và đóng gói bản vá năm lỗi vận hành thực thi cho nhánh thử nghiệm v5.12 (đã biên dịch sạch và kiểm chứng tương thích tuyệt đối; không đổi bản phát hành live v5.91) |
| 0069 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — bổ sung quy tắc nâng/hạ khối lượng động theo tỷ lệ tổng vốn cho danh mục song song và xác minh độc lập trên MT5 các họ bộ lọc chế độ thay thế; cập nhật gói nhánh thử nghiệm v5.12 bản vá thực thi (không đổi mã nguồn EA và không đổi bản phát hành live v5.91) |
| 0070 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — hoàn thiện cầu nối tệp dùng chung hai thiết bị đầu cuối giữa nhánh thử nghiệm v5.12 và bot đồng hành v4.72 (dùng chung một bot và một kênh công khai gắn thẻ phân biệt, chống lặp thông báo chu kỳ, bổ sung lệnh tra cứu và gợi ý quy mô danh mục; đã biên dịch sạch cả hai EA và kiểm chứng tương thích tuyệt đối trên MT5; không đổi bản phát hành live v5.91) |
| 0071 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — nâng cấp nhánh thử nghiệm độc lập lên v5.13 bổ sung chế độ tự tính quy mô vòng và biên bước lưới phi thứ nguyên theo biến động thực tế (bỏ toàn bộ hằng số tiền tệ cố định, giữ tương thích ngược tuyệt đối v5.12 khi tắt công tắc mới; đã biên dịch sạch cùng bot đồng hành v4.73, kiểm chứng đa năm kèm Every tick và stress đòn bẩy; bác bỏ hướng tỷ lệ cố định theo giá; không đổi bản phát hành live v5.91) |
| 0072 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — nâng cấp nhánh thử nghiệm độc lập lên v5.14 cùng bot đồng hành v4.74 bổ sung cầu nối tệp dùng chung hai chiều tự động điều chỉnh khối lượng và quy mô vòng theo tổng vốn hai tài khoản với khóa kép chống phình rủi ro (giữ tương thích ngược tuyệt đối v5.13/v5.12 và dự phòng an toàn khi mất kết nối; đã biên dịch sạch cả hai EA và kiểm chứng MT5 đa năm kèm Every tick; bác bỏ hướng bội số lớn không qua cổng Every tick; không đổi bản phát hành live v5.91) |
| 0073 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — vá ba lỗi vận hành cho nhánh thử nghiệm v5.14, bổ sung cấu hình giới hạn vốn khởi điểm cho tài khoản nhỏ và hợp nhất bot đồng hành v4.77 (giao diện lệnh tối giản, đầy đủ dữ liệu hai thiết bị đầu cuối cho các lệnh tra cứu và quản trị quỹ chung; đã biên dịch sạch cả hai EA và kiểm chứng chạy thực tế song song hai terminal; không đổi bản phát hành live v5.91) |
| 0074 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — hợp nhất bản vá vận hành v5.14.1 cho nhánh thử nghiệm độc lập (bổ sung cách ly trạng thái theo tài khoản, vá khôi phục khởi động và bộ lọc bỏ qua phiên biến động cực đoan tùy chọn) cùng bot đồng hành v4.77; đã biên dịch sạch, kiểm chứng tương thích ngược tuyệt đối và tách biến trên MT5 đa năm kèm Every tick bác bỏ hướng bóp trần bước lưới hay cắt nhỏ quy mô vòng; không đổi bản phát hành live v5.91 |
| 0075 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — hợp nhất nhánh thử nghiệm v5.14.1 (bổ sung telemetry sức khỏe, sự kiện khởi động và hỗ trợ hạch toán tín dụng sàn) cùng bot đồng hành v4.80 (thêm lệnh kiểm tra server/pin ba bot, công cụ tính chuyển khoản nội bộ kèm tỷ lệ thưởng, tách thông báo khởi động/cập nhật từng bot và thống nhất một mẫu mở/đóng lệnh tự reply đồng bộ cho Kênh, Nhóm và Bot riêng; đã biên dịch sạch cả hai EA và xác nhận vận hành thực tế hai thiết bị đầu cuối; không đổi bản phát hành live v5.91) |
| 0076 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — hợp nhất và cứng hóa nhánh thử nghiệm độc lập v5.14.2 cùng bot đồng hành v4.81 (hoãn phát tín hiệu khởi động chờ đồng bộ phiên, sửa nhất quán quy đổi tín dụng cầu nối hai chiều, bổ sung kiểm tra ký quỹ khả dụng cho công cụ tính chuyển quỹ, vá lọc đích thông báo khi tắt kênh, thêm thử lại khi đóng lệnh và bổ sung cấu hình mặc định không khóa trần cho tài khoản có thưởng; đã biên dịch sạch và kiểm chứng tương thích ngược tuyệt đối trên MT5 đa năm kèm Every tick; không đổi bản phát hành live v5.91) |
| 0077 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — kiểm toán và hợp nhất phiên bản chuẩn v5.14.3 cùng bot đồng hành v4.82 từ nhánh 0076 (vá đồng bộ chỉ báo khởi động lạnh, thêm nhánh dự phòng chống rớt thông báo đóng lệnh và đóng đối ứng, tinh gọn hiển thị lệnh chuyển khoản và nâng cấp cấu hình thực chiến không khóa quy mô tự động; đã biên dịch sạch cả hai EA, xác nhận vận hành thực tế hai thiết bị đầu cuối; không đổi bản phát hành live v5.91) |
| 0078 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — cứng hóa vận hành cho nhánh thử nghiệm độc lập v5.14.4 cùng bot đồng hành v4.83 (bổ sung kiểm tra quyền giao dịch và tự hoàn trạng thái khi đặt lệnh chờ thất bại, chặn sử dụng giá trị dự phòng chỉ báo khi dữ liệu chưa đồng bộ tại cổng vào lệnh, đồng bộ nhận diện đóng lệnh đối ứng trên toàn bộ bộ quét lịch sử và làm sạch gói đóng gói; đã biên dịch sạch và kiểm chứng tương thích ngược tuyệt đối trên MT5 đa năm kèm Every tick; không đổi bản phát hành live v5.91) |
| 0079 | 2026-11-29 | Huy/Antigravity | GHI CHÚ — kiểm toán tự động toàn bộ mã nguồn và cứng hóa nhánh thử nghiệm độc lập v5.14.5 cùng bot đồng hành v4.84 (bổ sung khóa nghỉ chống bão lệnh khi tự hoàn trạng thái khởi tạo vòng, mở rộng nhận diện mã khóa giao dịch của sàn, vá lỗi định dạng HTML ở cảnh báo pin và mô tả tín hiệu, bổ sung thời gian chờ khởi động cho bộ giám sát hai terminal; đã biên dịch sạch cả hai EA và xác nhận vận hành thực tế song song hai thiết bị đầu cuối, khuyến nghị đóng băng để chạy live; không đổi bản phát hành live v5.91) |
| 0080 | 2026-11-30 | Huy/Antigravity | GHI CHÚ — nâng cấp bot đồng hành v4.85 bổ sung bộ đếm tiến độ hành trình liên tục xuyên tài khoản khi chuyển tài khoản thực thi (đọc bổ sung mốc đóng trước đó và tự tổng hợp từ sổ tin nhắn chống đếm trùng đa đích, đồng bộ lại hiển thị lịch sử kênh; giữ nguyên nhánh thử nghiệm độc lập v5.14.5 và không đổi bản phát hành live v5.91) |
| 0081 | 2026-11-30 | Huy/Antigravity | GHI CHÚ — bổ sung xuất và hiển thị mốc giá khớp lệnh chờ hai chiều gần nhất cùng đường/nhãn trên biểu đồ cho nhánh thử nghiệm độc lập v5.14.6 và bot đồng hành v4.86 (mã nguồn chưa biên dịch trên máy đóng gói, giữ nguyên logic chiến lược và không đổi bản phát hành live v5.91) |
| 0082 | 2026-11-30 | Huy/Antigravity | GHI CHÚ — vá lưu trạng thái xuống đĩa nguyên tử kèm ép xả bộ nhớ chống mất cấu trúc lưới khi khởi động lại đột ngột cho nhánh thử nghiệm độc lập v5.14.7, bổ sung hiển thị tổng khối lượng đang mở hai chiều trong lệnh xem vị thế và tra cứu của bot đồng hành v4.87, đóng gói kèm đủ hai tệp nhị phân đã biên dịch sạch và xác minh trực tiếp trên vòng live thực tế (không đổi bản phát hành live v5.91) |
| 0083 | 2026-11-30 | Huy/Antigravity | GHI CHÚ — kiểm định loại trừ các cấu hình cắt lỗ và cơ chế thoát mới cho nhánh thử nghiệm độc lập (bác toàn bộ, giữ nguyên logic hiện hành); vá sáu lỗi thực thi cắt lỗ và thoát lệnh ở chế độ chạy thực tế cho nhánh thử nghiệm v5.14.8 và bản hiện hành v5.91 (giữ tương thích ngược tuyệt đối, mã nguồn hai EA chưa biên dịch trên máy đóng gói) |
| 0084 | 2026-12-01 | Huy/Antigravity | GHI CHÚ — nâng cấp bot đồng hành v4.92: chuẩn hóa toàn bộ giao diện lệnh sang tiếng Anh gọn một dòng theo giờ địa phương, bổ sung ước tính động mốc chốt lời và ngưỡng thanh lý tài khoản phụ, thay lệnh tra cứu biểu đồ bằng lệnh tổng hợp hiệu suất từng mục kèm so khớp lệnh chính xác tránh đụng tiền tố với lệnh kiểm tra máy chủ, đã biên dịch sạch và xác minh live (giữ nguyên mã nguồn nhánh thử nghiệm v5.14.8 từ 0083 và không đổi bản phát hành v5.91) |
| 0085 | 2026-12-01 | Huy/Antigravity | GHI CHÚ — biên dịch sạch và triển khai thực tế trọn bộ bản vá thực thi 0083 cho nhánh thử nghiệm v5.14.8 và bản phát hành v5.91, bổ sung cơ chế dự phòng khôi phục bộ đếm thời gian giữ lệnh khi khởi động lại thiết bị, đóng gói kèm đầy đủ hai tệp nhị phân đã biên dịch và xác minh trực tiếp trên cả hai đầu cuối |
| 0086 | 2026-12-02 | Huy/Antigravity | GHI CHÚ — kiểm toán định lượng và thử nghiệm mô hình thống kê diện rộng (bác toàn bộ thay đổi lõi giao dịch, giữ nguyên hoàn toàn bản hiện hành v5.91 và nhánh thử nghiệm v5.14.8); nâng cấp bot đồng hành v4.93 bổ sung giám sát sức khỏe trực tiếp hai đầu cuối và thông báo chốt lãi theo mốc kèm tính toán quy đổi nội bộ, chờ biên dịch trên máy chủ triển khai |
| 0087 | 2026-12-02 | Huy/Antigravity | GHI CHÚ — kiểm chứng thực tế hai đầu cuối trên MT5 kèm dữ liệu tick đầy đủ cho chuỗi cập nhật 0079–0086; vá khôi phục tương thích ngược tuyệt đối cho bản phát hành v5.91 (giữ nguyên toàn bộ bảo vệ thực thi live), cứng hóa cơ chế xác nhận chốt lãi chống bấm đúp và bổ sung cảnh báo quy đổi trên bot đồng hành v4.94, biên dịch sạch đóng gói đủ các tệp nhị phân kèm cập nhật tài liệu triển khai |
| 0088 | 2026-12-07 | Huy/Antigravity | GHI CHÚ — bổ sung kiểm tra trần rủi ro khối lượng tối thiểu cho nhóm phụ trên bot đồng hành v4.95 (đồng bộ hiển thị cảnh báo thay vì báo chạm tín hiệu giả trên radar, chú thích và biểu đồ) và bổ sung nhật ký ghi rõ lý do bỏ qua tín hiệu ở chế độ live cho bản phát hành v5.91 (giữ nguyên logic giao dịch và không ảnh hưởng kiểm thử), biên dịch sạch đóng gói đủ tệp nhị phân và xác minh chạy ổn định trên đầu cuối live |
| 0089 | 2026-12-09 | Linh/Antigravity | GHI CHÚ — khảo sát diện rộng chi phí nắm giữ qua đêm và kiểm chứng chéo độ nhạy đa chế độ trên MT5 cho nhánh thử nghiệm độc lập và phòng lab mô-đun mới (đóng gói kèm mã nguồn lab, tệp cấu hình thử nghiệm, bộ script tự động hỗ trợ macOS và Windows, dữ liệu tóm tắt cùng báo cáo đầy đủ; giữ nguyên hoàn toàn bản phát hành live v5.91 và nhánh thử nghiệm v5.14.8, tạm hoãn bước đối chiếu dài hạn để chạy tiếp trên máy chủ) |
| 0090 | 2026-12-09 | Linh/Antigravity | GHI CHÚ — hoàn tất đợt đối chiếu dài hạn và thử nghiệm trực tiếp phiên bản lab kế tiếp trên MT5 (xác nhận tương thích ngược tuyệt đối khi tắt công tắc mới, cập nhật đầy đủ mã nguồn lab, kết quả tổng hợp, phân tích tương quan dài hạn và loại trừ các phương án không đạt kỳ vọng; giữ nguyên hoàn toàn bản phát hành live v5.91 và nhánh thử nghiệm v5.14.8) |
| 0091 | 2026-12-09 | Linh/Antigravity | GHI CHÚ — hoàn tất kiểm định dài hạn chuẩn nhiều giai đoạn trên nền phát hành live v5.91 cho các ứng viên phòng lab (bác toàn bộ phương án thêm hoặc sửa lõi, giữ nguyên hoàn toàn bản phát hành live v5.91); hoàn tất kiểm toán đa chiều và bổ sung hướng dẫn triển khai an toàn trên máy chủ cho cấu hình cập nhật của nhánh thử nghiệm độc lập hiện hành (đóng gói kèm bộ nhớ đệm bản gốc, mã nguồn lab đã biên dịch sạch và tài liệu hướng dẫn triển khai) |
| 0092 | 2026-12-12 | Huy/Antigravity | GHI CHÚ — đóng gói bản vá vận hành thực thi mới nhất cho nhánh thử nghiệm độc lập v5.14.9 (tự thích ứng cửa sổ đóng phiên cuối ngày/ngày lễ, chốt dự phòng theo bộ đếm định kỳ khi mất nhịp tick và ghi nhật ký chẩn đoán), cập nhật cấu hình triển khai chuẩn cùng bot đồng hành v4.97 đã biên dịch sạch; giữ nguyên hoàn toàn bản phát hành live v5.91 |
| 0093 | 2026-12-12 | Huy/Antigravity | GHI CHÚ — hoàn tất khảo sát đa tài sản và kiểm toán chi phí thực cho mô-đun thử nghiệm độc lập trên hai hạng tài khoản mục tiêu (kèm bộ script kiểm định, mã nguồn EA lab và hai cấu hình mẫu chờ biên dịch kiểm chứng trên MT5; giữ nguyên hoàn toàn bản phát hành live) |
| 0094 | 2026-12-12 | Huy/Antigravity | GHI CHÚ — hoàn tất đối chiếu và tối ưu đa nhánh cho hạng tài khoản vốn siêu nhỏ (so sánh cả ba nhánh hệ thống, kiểm định ngưỡng vốn sống sót tối thiểu qua các giai đoạn sập mạnh và chi phí stress, đánh giá tương quan ghép danh mục; đóng gói bộ script kiểm định, mã nguồn EA lab v1.10 mặc định tắt parity, tám tệp cấu hình mẫu đã kiểm tự động 11/11 và báo cáo đầy đủ; giữ nguyên hoàn toàn bản phát hành live) |
| 0095 | 2026-12-12 | Linh/Antigravity | GHI CHÚ — kiểm chứng thực chiến MT5 đa giai đoạn cho mô hình ghép đa nhánh chung một tài khoản vốn siêu nhỏ, biên dịch sạch hai EA phòng lab (khớp đối chiếu tuyệt đối) và đóng gói bộ dữ liệu chuẩn nguồn sàn mới kèm kho lưu trữ báo cáo mã hóa; giữ nguyên hoàn toàn bản phát hành live |
| 0096 | 2026-12-13 | Huy/Antigravity | GHI CHÚ — hiệu chuẩn bộ mô phỏng Python khớp chặt MT5 đa giai đoạn trên dữ liệu chuẩn sàn mới, kiểm toán chống quá khớp cho cấu hình mục tiêu, sàng lọc bổ sung và chốt tổ hợp hai nhánh đồng hành chung một tài khoản (kèm bộ cấu hình triển khai, mã biên dịch sẵn và báo cáo đối chứng đầy đủ; giữ nguyên hoàn toàn bản phát hành live) |
| 0097 | 2026-12-13 | Huy/Antigravity | ĐẠT — hoàn thiện bộ cấu hình đa trạng thái không sửa mã nguồn EA (tái cân bằng tỷ trọng rủi ro giữa các nhánh đồng hành, loại bỏ các thay đổi mã nguồn không vượt chuẩn), kiểm định cao nguyên phẳng, stress và định lượng lộ trình chuyển hạng tài khoản ba chặng theo quy mô vốn (đóng gói đầy đủ tệp cấu hình triển khai, hướng dẫn ba chặng, mã biên dịch sẵn và báo cáo đối chứng; giữ nguyên hoàn toàn bản phát hành live) |
| 0098 | 2026-12-13 | Linh/Antigravity | GHI CHÚ / ĐẠT — vá an toàn vận hành live cho EA nhánh đồng hành phòng lab (lưu bền vững đỉnh vốn qua khởi động lại và tự co giãn đỉnh khi nạp rút tiền, biên dịch sạch và khớp đối chiếu tuyệt đối trong kiểm thử) đồng thời hoàn tất kiểm chứng thực chiến MT5 đa giai đoạn kèm dữ liệu tick thật cho tổ hợp hai nhánh mới nhất; giữ nguyên hoàn toàn bản phát hành live |
| 0099 | 2026-12-13 | Linh/Antigravity | BÁC — vá cách ly hạch toán đúng mã định danh trong EA ghép kiểm thử và chạy kiểm chứng MT5 thực chiến đa giai đoạn kèm dữ liệu tick thật cho mô hình ghép ba nhánh chung một tài khoản: kết quả kém hơn giữ hai nhánh đồng hành trên cả ba cửa sổ kiểm thử do tương tác phanh sụt giảm chung và nhiễu nội nến; đóng gói đủ tệp nhật ký giao dịch chi tiết để hiệu chỉnh bộ mô phỏng Python, giữ nguyên bản phát hành live |
| 0100 | 2026-12-13 | Linh/Antigravity | ĐẠT / BÁC — hoàn tất khảo sát và kiểm định đa tầng cho bốn hướng chuyên biệt trên sàn mục tiêu (giữ nguyên hoàn toàn bản phát hành live gốc), bác các hướng không vượt chuẩn kiểm định, đóng gói bộ EA hợp nhất mới đã biên dịch sạch kèm cơ chế nhắc chốt lời tối ưu và EA nhánh dự phòng không phí qua đêm cùng đầy đủ mã nguồn, cấu hình triển khai, hướng dẫn và kết quả xác minh MT5 đa giai đoạn kèm tick thật |
| 0101 | 2026-12-13 | Huy/Antigravity | ĐẠT — hoàn tất nghiên cứu ba đợt, kiểm định giả dược và xây dựng EA hợp nhất ba lõi chuyên biệt sàn mục tiêu v1.00 (đóng gói đầy đủ mã nguồn EA, cấu hình triển khai, hướng dẫn cài đặt, báo cáo đối chứng và bộ script kiểm định; mã nguồn EA chưa biên dịch trên máy đóng gói — chờ biên dịch và kiểm chứng chéo trên MT5; giữ nguyên hoàn toàn bản phát hành live gốc) |
| 0102 | 2026-12-14 | Huy/Antigravity | ĐẠT / BÁC — hoàn tất lộ trình năm hướng nghiên cứu và cứng hóa thực thi cho hệ thống chuyên biệt sàn mục tiêu (giữ nguyên hoàn toàn bản phát hành live gốc): nâng cấp cơ chế thực thi và bổ sung bộ cấu hình mở rộng danh mục cho EA hợp nhất ba lõi, nâng cấp mô-đun xoay vòng không phí qua đêm thế hệ hai, bác bỏ nhóm tín hiệu biến động cao và nhóm chân mở rộng không vượt đủ cổng kiểm định toàn hệ thống, đồng thời hoàn thiện công cụ kiểm toán khớp lệnh live; đóng gói đủ mã nguồn EA chưa biên dịch (đã vượt kiểm định tĩnh và đối chiếu parity), chín tệp cấu hình mẫu, hướng dẫn và báo cáo đối chứng |
| 0103 | 2026-12-14 | Linh/Antigravity | ĐẠT — biên dịch sạch và hoàn tất kiểm chứng thực chiến MT5 đa giai đoạn kèm dữ liệu tick thật (29 lượt kiểm thử liên tục qua nhiều chu kỳ thị trường, 0 lỗi thực thi) cho bộ hai EA chuyên biệt sàn mục tiêu từ 0101–0102; xác nhận tương thích ngược tuyệt đối, đo trực tiếp trượt giá tick thật và kiểm toán ngưỡng trần khối lượng theo hạng tài khoản, chốt đóng gói tệp nhị phân biên dịch sẵn, cấu hình mẫu, hướng dẫn và toàn bộ hồ sơ xác minh MT5 (giữ nguyên hoàn toàn bản phát hành live gốc) |
| 0104 | 2026-12-14 | Huy/Antigravity | GHI CHÚ — vá cứng hóa thực thi live cho bộ EA ba lõi nghiên cứu, biên dịch sạch và xác minh parity MT5 tuyệt đối (không đổi chiến lược và không đổi bản phát hành live) |
| 0105 | 2026-12-15 | Huy/Antigravity | ĐẠT — hoàn tất kiểm chứng độc lập năm lượt MT5 đa giai đoạn kèm tick thật cho bản vá thực thi của bộ EA ba lõi nghiên cứu, cập nhật hồ sơ kiểm chứng mã hóa (không đổi mã nguồn EA và không đổi bản phát hành live) |
| 0106 | 2026-12-15 | Huy/Antigravity | ĐẠT — tối ưu toàn diện bộ cấu hình không sửa mã nguồn cho hệ thống ba lõi và mô-đun phụ trợ chuyên biệt sàn mục tiêu (kiểm định đa chế độ trượt giá, vùng phẳng, rút từng biến và chứng nhận chéo hai hạng tài khoản); đóng gói đầy đủ tám tệp cấu hình đã kiểm toán, quy tắc phân bổ bốn nấc vốn, bảng biểu phí hoàn phí thực tế, bộ script tái lập và báo cáo đối chứng (chờ xác minh bước cuối trên MT5 tick thật; giữ nguyên hoàn toàn bản phát hành live gốc) |
| 0107 | 2026-12-15 | Huy/Antigravity | BÁC / GHI CHÚ — kiểm chứng độc lập hai mươi hai lượt MT5 đa giai đoạn kèm dữ liệu tick thật cho trọn bộ cấu hình từ 0106: phát hiện lỗi cấu hình nghiêm trọng làm sai lệch khối lượng và treo chu kỳ trên toàn bộ bốn tệp mô-đun phụ trợ kèm độ nhạy mạnh theo giai đoạn; với hệ thống ba lõi xác nhận phần nâng cấp danh mục phụ có đóng góp thật nhưng cơ chế vào lệnh chờ kém hơn lệnh thị trường trên tick thật và sụt giảm tăng ở giai đoạn nhiễu gần đây; không dùng nguyên bản bộ cấu hình 0106 để chạy thực tế và giữ nguyên bản phát hành live |
