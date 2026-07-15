# Setup CCBoot + PanCafePro

Tài liệu này hướng dẫn chi tiết quy trình triển khai hệ thống khởi động không ổ cứng (diskless boot) sử dụng CCBoot, kết hợp cùng phần mềm quản lý tính tiền PanCafePro cho phòng máy.

## Phần 1: Cấu hình hệ thống CCBoot

Để bắt đầu, cần tải file cài đặt trực tiếp từ trang chủ www.ccboot.com.

### 1.1 Cài đặt Server
*   Chạy file cài đặt, chọn mục **CCBoot Server installation** và tiến hành khởi động lại Windows sau khi hoàn tất.
*   Đăng nhập vào hệ thống bằng **License** và **Password** hợp lệ. Bạn có thể mua các gói trả phí hoặc đăng ký dùng thử (trial) 15 ngày để lấy thông tin đăng nhập qua Whatsapp hoặc Telegram.
*   Sử dụng tài khoản mặc định có username là `admin` để truy cập vào site quản lý.

### 1.2 Cấu hình Ổ cứng (Disk Setup)
Hệ thống máy chủ yêu cầu trang bị ít nhất 4 ổ đĩa chuyên biệt:
1.  **Ổ Server chính:** Chứa hệ điều hành và phần mềm CCBoot của máy chủ.
2.  **Ổ Game:** Lưu trữ các trò chơi và ứng dụng.
3.  **Ổ Writeback:** Dùng để lưu trữ tạm thời các dữ liệu hoặc tệp tin phát sinh từ các máy trạm. Toàn bộ nội dung trên ổ Writeback sẽ tự động được giải phóng khi máy trạm tắt.
4.  **Ổ Image:** Chứa file ảnh hệ điều hành (Image) để boot cho các máy trạm.

### 1.3 Tạo và cấu hình Image cho Client
*   Trên một máy trạm thủ công, chạy file setup và chọn **Client Install**, sau đó khởi động lại máy.
*   Sử dụng tính năng **Manual upload** (Disk2vhd) để tạo file `.vhdx` từ các ổ cần lưu làm máy trạm.
*   Share file hệ điều hành này qua mạng nội bộ để chuyển trực tiếp sang ổ Image của máy chủ.
*   Trên giao diện web quản lý (iCafeCloud), gán đường dẫn và đặt tên cho file image vừa tạo.
<img width="975" height="481" alt="image" src="https://github.com/user-attachments/assets/49ed6174-4fe8-4fe3-b954-eacfd253803e" />

### 1.4 Thiết lập Mạng & Khởi động
*   Cấu hình DHCP trong Server với một dải mạng cố định, lưu ý máy chủ phải được đặt IP tĩnh.
*   Tạo các máy trạm (không gán ổ cứng vật lý) và thiết lập card mạng cùng dải IP với server.
*   Khi khởi động, máy trạm sẽ tự động nhận diện DHCP và tải image từ server để boot hệ điều hành. Mọi dữ liệu tải về trong phiên sử dụng sẽ được ghi vào ổ Writeback.

---

## Phần 2: Cấu hình PanCafePro

### 2.1 Cài đặt PanCafePro Server
*   Chạy file setup, chọn **PanCafe Pro [Server]** và cài đặt.
*   Tiến hành đăng ký và kích hoạt license bằng **Serial Number** và **Product Key** (nhận thông qua email).
*   Giao diện quản lý chính cho phép theo dõi toàn bộ máy trạm, tạo tài khoản thành viên, nạp tiền và tùy chỉnh cấu hình giá (Tariff) linh hoạt theo từng ngày trong tuần.
<img width="975" height="528" alt="image" src="https://github.com/user-attachments/assets/3279f1f9-cc1e-4000-a3a1-19934dec9db3" />
<img width="975" height="529" alt="image" src="https://github.com/user-attachments/assets/fb70bcb4-e6ed-490a-ba27-7f06a263ecfe" />


### 2.2 Cài đặt PanCafePro Client
*   Cài đặt phiên bản Client trên máy trạm.
*   Sau khi cài xong, chọn **Member Login** và đăng nhập bằng quyền Administrator.
*   Truy cập `Administrator Panel` > `Network settings`, điền địa chỉ IP của máy chủ PanCafePro vào mục **Server IP** và lưu lại để hoàn tất kết nối.
<img width="975" height="539" alt="image" src="https://github.com/user-attachments/assets/eea1018f-fc70-4222-9cf5-c20daf877830" />

---

## Phần 3: Giải pháp Sao lưu (Backup)

Đảm bảo an toàn dữ liệu là bước bắt buộc đối với cả hai hệ thống.

### 3.1 Sao lưu PanCafePro
*   Hệ thống có tích hợp sẵn công cụ **PanCafe Pro Backup Tool**.
*   Hỗ trợ thiết lập sao lưu định kỳ tự động, xuất file dự phòng ra ổ đĩa hoặc USB.
*   Yêu cầu đăng nhập đúng tài khoản bảo mật để có thể trích xuất và phục hồi (Restore) dữ liệu hoàn chỉnh.

### 3.2 Sao lưu CCBoot
*   Người quản trị cần tiến hành backup thủ công hàng tuần, đặc biệt quan trọng nhất là ổ **Image** và ổ **Game** (do dung lượng có thể lên đến hàng trăm GB).
*   **LƯU Ý QUAN TRỌNG ĐỐI VỚI Ổ IMAGE:** Nếu sử dụng tính năng *super client* để chỉnh sửa máy trạm, hệ thống sẽ tạo ra các file phiên bản cập nhật phụ (VD: `.001`, `.002`) để không ghi đè lên file gốc. Khi thực hiện sao lưu, **tuyệt đối phải sao lưu cả bản image nguyên gốc**. Nếu chỉ copy các file phiên bản mới mà bỏ qua file gốc, máy trạm sẽ bị thiếu file hệ điều hành, dẫn đến tình trạng crash và không thể boot.
