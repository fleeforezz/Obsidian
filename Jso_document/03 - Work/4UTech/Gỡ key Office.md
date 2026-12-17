Tắt tất cả ứng dụng office

- Mở CMD với quyền admin. Nhấn phím Windows, gõ 'cmd' sau đó nhấp chuột phải vào command Prompt và chọn Run As Administrator

- Truy cập thư mục cài đặt Office. Copy Paste dòng 'cd "C:\Program Files\Microsoft Office\Office16"' vào terminal

- Nhập lệnh 'cscript ospp.vbs /dstatus' để kiểm tra trạng thái bản quyền

- Tìm dòng (Last 5 characters of installed product key) và lưu 5 ký tự cuối cùng (thường đi kèm với mô tả như KMS_Client hoặc Grace)

- Nhập 'cscript ospp.vbs /unpkey:XXXXX' (thay XXXXX bằng 5 ký tự hồi nãy)

- Xác nhận hoàn tất