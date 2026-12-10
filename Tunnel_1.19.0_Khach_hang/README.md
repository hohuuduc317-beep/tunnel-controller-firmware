# Tunnel 1.19.0

File trong thư mục firmware dùng cho bo báo OTA revision 3. Mở tools/fota/PORTAL.md để cài cổng trên VPS và docs/FOTA.md để dùng SDK Python. Thư mục packages chứa SDK 0.1.9. Cổng dùng khóa công khai đi kèm SDK để kiểm file trước khi gửi lệnh. SHA256SUMS.txt cho phép đối chiếu các tệp sau khi sao chép.

Bo 1.18.2 cần được đơn vị vận hành nạp app chuyển tiếp lần đầu qua cổng OTA có ký hiện tại hoặc USB. Sau khi khởi động lại, kiểm tra IR1 = 1190 và OTA revision = 3. File ký sẵn trong thư mục firmware dành cho các lần cập nhật qua revision 3.
