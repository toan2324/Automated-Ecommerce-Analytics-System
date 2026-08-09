# 📊 AUTOMATED E-COMMERCE PERFORMANCE ANALYTICS & FINANCIAL ALERT SYSTEM
> **Dự Án Phân Tích Quản Trị Doanh Thu, Tối Ưu Dòng Tiền & Tự Động Hóa Cảnh Báo Vận Hành E-Commerce (2023 - 2024)**

---

## 📌 GIỚI THIỆU DỰ ÁN & BỐI CẢNH KINH DOANH

Dự án tập trung giải quyết bài toán quản trị kinh doanh thực tế cho doanh nghiệp Thương mại Điện tử mảng Nội thất văn phòng giai đoạn **Tháng 1/2023 – Tháng 12/2024**.

Dù bức tranh tài chính tổng quan ghi nhận quy mô ấn tượng với **2.48 Tỷ VNĐ Doanh thu**, **9,999 đơn hàng thành công** và **12,136 khách hàng phát sinh giao dịch**, phân tích chuyên sâu phát hiện doanh nghiệp đang gặp **3 lỗ hổng vận hành nghiêm trọng** đe dọa trực tiếp đến dòng tiền và biên lợi nhuận ròng.

Dự án không dừng lại ở việc lập báo cáo tĩnh, mà đã thiết lập thành công **Hệ thống Vận hành Dữ liệu Tự động hóa (End-to-End DataOps Pipeline)**, kết hợp giữa **Power BI**, **Power Automate** và **NotebookLM AI Storytelling** để liên tục giám sát và tự động cảnh báo sự cố về Email Ban Giám đốc.

---

## 🔄 KIẾN TRÚC HỆ THỐNG TỰ ĐỘNG HÓA (DATAOPS PIPELINE ARCHITECTURE)

Hệ thống được thiết kế theo luồng dữ liệu khép kín tự động từ khâu xử lý dữ liệu thô đến gửi cảnh báo và tạo báo cáo thuyết minh:

```text
 ┌────────────────────────┐
 │   Data Sources (CSV)   │  [orders.csv, customer.csv, product.csv, shipping.csv]
 └───────────┬────────────┘
             │
             ▼
 ┌────────────────────────┐
 │  Power BI Data Engine  │  [Data Modeling, Star Schema, DAX Formulas, Calculated Measures]
 └───────────┬────────────┘
             │
             ▼
 ┌────────────────────────┐
 │ Power Automate Service │  [Recurrence Trigger -> Automated Dataset Refresh]
 └───────────┬────────────┘
             │
             ▼
 ┌────────────────────────┐
 │ Condition & Alert Engine│  [Check Refresh Status: Success / Failed]
 └─────┬──────────────┬───┘
       │              │
       │ (Success)    │ (Failed)
       ▼              ▼
 ┌───────────┐  ┌───────────┐
 │ Send Email│  │ Send Alert│  [Gửi thông báo thời gian thực kèm Link Báo cáo tới Inbox]
 └─────┬─────┘  └───────────┘
       │
       ▼
 ┌────────────────────────┐
 │  AI Data Storytelling  │  [NotebookLM: Tự động tổng hợp Slide PDF & Video Overview]
 └────────────────────────┘

Automated Data Refresh: Power Automate tự động trigger lệnh Refresh Dataset trên Power BI Service
theo lịch trình cố định mà không cần thao tác thủ công.

Conditional Alerting: Hệ thống đánh giá điều kiện thời gian thực.
Ngay khi dữ liệu làm mới thành công hoặc gặp sự cố, Power Automate tự động trích xuất Timestamp và gửi Email cảnh báo trực tiếp.

 🎯 MA TRẬN HÀNH ĐỘNG & LỘ TRÌNH TÁI CẤU TRÚC 2 GIAI ĐOẠN

⚡ GIAI ĐOẠN 1: QUICK-WINS (Xử lý dứt điểm trong 07 ngày tới - Khóa van rò rỉ)

Khâu IT & Thanh toán: Cấu hình Website khóa tùy chọn COD cho các đơn hàng Hỏa tốc (Express/Overnight);
bắt buộc đặt cọc tối thiểu 30% - 50% đối với đơn Bàn/Ghế từ Khách hàng mới.

Khâu Sản phẩm: Khai tử hoàn toàn mã Đèn bàn (Desk Lamp) để cắt lỗ chi phí lưu kho và bảo vệ uy tín thương hiệu.
Khâu Logistics: Tái đàm phán hợp đồng SLA với các đối tác 3PL,
 yêu cầu truy thu đền bù chi phí hoàn cước đối với các đơn giao trễ SLA

🚀 GIAI ĐOẠN 2: STRATEGIC INITIATIVES (Triển khai trong Quý 1 - Tái cấu trúc chuỗi giá trị)

Khâu Đóng gói & Chuỗi cung ứng: Chuyển đổi toàn bộ mảng Bàn/Ghế cồng kềnh sang
dạng tháo lắp phẳng (Flat-pack IKEA Model) nẹp xốp chống sốc 8 góc nhằm kéo tỷ lệ hủy đơn từ 49.8% xuống dưới 15%.
 Ký hợp đồng nguyên tắc với 02 nhà cung cấp dự phòng cho mã DSK103.

Khâu CRM & Marketing: Dịch chuyển 20% ngân sách Marketing tìm khách mới sang xây dựng
hệ thống Zalo OA CRM chăm sóc Khách cũ.
Bán chéo Gói Combo "Setup Văn Phòng" (Mua Bàn/Ghế giảm 50% Tủ/Kệ) để nâng chỉ số AOV lên mốc mục tiêu.

##📁 HƯỚNG DẪN CẤU TRÚC REPOSITORY
Tất cả tài nguyên của dự án được đóng gói ngăn nắp trong các thư mục tương ứng:PlaintextAutomated-Ecommerce-Analytics-System/
├── 📁 automation/                      # Ảnh chụp màn hình Power Automate Flow & Email Alert thành công
├── 📁 dashboard pdf/                   # Báo cáo dạng PDF xuất trực tiếp từ Power BI Dashboard
├── 📁 presentation/                   # Slide báo cáo thuyết trình Executive (.pdf)
├── 📄 Báo_Cáo_Hiệu_Suất_Kinh_Doanh (1).mp4 # Video thuyết minh AI Overview giải mã dữ liệu
├── 📄 Sale dashboard.zip               # File gốc Power BI (.pbix) nén
├── 📄 home sales data (1).zip          # Tập dữ liệu CSV thô nén (orders, customer, product...)
└── 📄 README.md                        # Tài liệu tổng quan hệ thống
👤 TÁC GIẢ & THÔNG TIN LIÊN HỆ
Họ và tên: Nguyễn Huy Toàn
Chuyên ngành: Khoa học Máy tính (Computer Science)
Email: nguyentoan3836@gmail.com
GitHub Repository: github.com/toan2324/Automated-Ecommerce-Analytics-System
"Quản trị bằng dữ liệu là chìa khóa để chuyển hóa những con số tăng trưởng ảo thành lợi nhuận ròng bền vững."
