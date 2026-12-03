# Mô phỏng dây chuyền phân loại sản phẩm đa tiêu chí, ghép cặp xếp pallet và lưu kho tự động (SCADA & Factory I/O)

[![YouTube Demo](https://img.shields.io/badge/YouTube-Video_Demo-red?logo=youtube)](https://youtu.be/Bw8vl94rIzQ)

Hệ thống điều khiển và giám sát **SCADA** mô phỏng dây chuyền sản xuất công nghiệp khép kín từ khâu cấp phôi, phân loại đa tiêu chí (chiều cao, khối lượng, màu sắc), ghép cặp bằng tay máy Pick & Place, định danh **RFID**, xếp hàng lên pallet cho tới nhập/xuất **kho lưu trữ tự động 54 ô**.

- **Video demo (tua nhanh x1.5):** https://youtu.be/Bw8vl94rIzQ
- **Báo cáo chi tiết:** [BaoCao_SCADA_N2.pdf](./BaoCao_SCADA_N2.pdf)
- **Sinh viên thực hiện:** Nguyễn Anh Vũ, Đặng Văn Tuấn — Trường Đại học Công nghệ, ĐHQGHN (UET - VNU)

---

## Kiến trúc & Công nghệ sử dụng

| Thành phần | Công nghệ / Thiết bị |
|---|---|
| **PLC & Lập trình điều khiển** | Siemens **S7-1200** (`CPU 1214C AC/DC/Rly`) lập trình trên **TIA Portal V17** (LAD & SCL), mô phỏng qua **S7-PLCSIM V17** |
| **SCADA / HMI** | **WinCC Runtime Advanced** (`PC-System_1`) thiết kế 2 màn hình giám sát, cài đặt, cảnh báo & thống kê |
| **Mô phỏng hiện trường 3D** | **Factory I/O** (`v2.5.4`) kết nối trực tiếp với S7-PLCSIM |
| **Lưu trữ & Truy xuất dữ liệu** | Tự động xuất báo cáo ca ra file **CSV** (`C:\SCADA_Reports\Bao_Cao_Theo_Ca.csv`) qua VBScript & tích hợp **MySQL** lưu lịch sử nhập/xuất từng kiện hàng |

---

## Các phân hệ chính trong dây chuyền

1. **Phân loại chiều cao (3 cỡ S / M / L):** Cụm 4 cảm biến quang xếp tầng (kèm cảm biến dự phòng `ss3 supporter` giúp chẩn đoán lỗi cảm biến) + bàn xoay định hướng 90° (`turnbox`).
2. **Phân loại khối lượng & màu sắc:** Băng tải cân xuất tín hiệu tương tự `0–10 V` (chuẩn hóa `0–5.5 kg` qua `NORM_X`/`SCALE_X`), phân 3 nhánh bằng tay gạt; cảm biến thị giác **Vision Sensor** giải mã nhị phân 4-bit phân biệt 3 màu Lam / Lục / Xám.
3. **Ghép cặp Pick & Place & Định danh RFID:** 3 trạm tay máy 2 trục đặt hộp và phôi vào thùng chứa (`Stackable Box`), ghi mã định danh 3 chữ số (`abc`) lên thẻ RFID và đọc lại tại cửa kho.
4. **Xếp Pallet & Kho tự động 54 ô:** Máy xếp hàng **Palletizer** + cần trục xếp dỡ **Stacker Crane** nhập/xuất kho 6×9 ô ở chế độ tự động (Auto) hoặc thủ công (Manual) từ màn hình WinCC.
5. **Hệ thống SCADA WinCC:**
   - Mô phỏng hoạt ảnh đồng bộ theo thời gian thực toàn dây chuyền, 3 tay máy Pick & Place, cần trục và ma trận kho 54 ô.
   - Giám sát mất kết nối PLC theo cơ chế **Watchdog Heartbeat** (`1 Hz`), phát hiện kẹt xi-lanh, lỗi cảm biến chiều cao, phôi lạ và tràn nhánh (`Alarm_word`).
   - Quản lý ca sản xuất (`DB_Shift`, `FC_Shift_Management`), tính chỉ tiêu năng suất & hiệu suất thu hồi (`Yield %`), trực quan hóa bằng **Gauge**, biểu đồ cột và **Trend View**, tự động chốt báo cáo CSV cuối ca và ghi log kho lên **MySQL**.

---

## Cấu trúc thư mục

```text
├── TIA_Portal/
│   └── TUDONGHOAlogic.zap17    # File archive TIA Portal V17 (PLC S7-1200 + WinCC)
├── Factory_IO/
│   └── TUDONGHOA.factoryio     # Mô hình dây chuyền 3D trên Factory I/O
├── BaoCao_SCADA_N2.pdf         # Báo cáo kỹ thuật đầy đủ (33 trang)
├── Link video demo.txt         # Đường dẫn video demo & đường dẫn file CSV báo cáo ca
└── README.md
```

---

## Hướng dẫn mở dự án

1. **Mở project TIA Portal V17:**
   - Mở **TIA Portal V17** -> `Project` -> `Retrieve...` -> chọn `TIA_Portal/TUDONGHOAlogic.zap17` và chọn thư mục giải nén.
2. **Mở mô hình 3D Factory I/O:**
   - Mở **Factory I/O** (`v2.5.4` trở lên) -> `File` -> `Open...` -> chọn `Factory_IO/TUDONGHOA.factoryio`.
3. **Chạy mô phỏng:**
   - Khởi chạy **S7-PLCSIM** từ TIA Portal, kết nối driver **Siemens S7-PLCSIM** trong Factory I/O, và bật **WinCC Runtime** để giám sát/điều khiển toàn hệ thống.
