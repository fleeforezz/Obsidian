WF-MUSIC-01
Download Detection

MeTube → n8n
1. Nhận thông báo khi MeTube tải xong.
2. Lấy thông tin file vừa tải.
3. Tạo job_id duy nhất.
4. Kiểm tra file có tồn tại và hợp lệ.
5. Lưu thông tin vào PostgreSQL.
6. Gửi Discord thông báo có nhạc mới.
   
   WF-MUSIC-02
   Metadata Input
   
   Discord → n8n → PostgreSQL
7. Nhận dữ liệu metadata từ Discord.
8. Kiểm tra job_id.
9. Kiểm tra trạng thái job.
10. Lưu metadata người dùng nhập.
11. Gửi bản xem trước để xác nhận.
    
    WF-MUSIC-03
    Metadata Processing
    
    n8n → Python / Mutagen
12. Đọc metadata đã được xác nhận.
13. Đổi tên file và thư mục.
14. Chỉnh sửa ID3 tags hoặc metadata tương ứng.
15. Nhúng ảnh cover vào file nhạc.
16. Kiểm tra lại metadata sau khi chỉnh sửa.
    
    WF-MUSIC-04
    Publish Music
    
    Staging → Navidrome Library
17. Kiểm tra kết quả xử lý.
18. Kiểm tra thư mục đích đã tồn tại hay chưa.
19. Copy thư mục nhạc vào Music Library.
20. Kiểm tra số lượng và kích thước file.
21. Cập nhật trạng thái job.
    
    WF-MUSIC-05
    Notification & Cleanup
    
    PostgreSQL → Discord
22. Gửi thông báo thành công.
23. Hiển thị thông tin album.
24. Đánh dấu job hoàn tất.
25. Xử lý dọn staging theo chính sách lưu trữ.