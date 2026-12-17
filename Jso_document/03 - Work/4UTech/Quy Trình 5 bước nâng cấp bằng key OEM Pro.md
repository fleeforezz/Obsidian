1. Ngắt kết nối Internet hoàn toàn (tắt Wi-Fi và rút dây mạng LAN). Bước này rất quan trọng để tránh Windows tự đối chiếu với key Home Single Language sẵn có trong BIOS.
2. Mở Command Prompt (Admin) và nhập lệnh dùng key cài đặt chung của Microsoft để mở khóa lên bản Pro:cmd

```powershell
slmgr /dlv
slmgr /ipk xxxx-xxxx-xxxxx-xxxxx
slmgr /ato
```

Hãy thận trọng khi sử dụng mã.
(Hoặc vào Settings > System > Activation > Change product key và dán dãy VK7JG-NPHTM-C97JM-9MPGT-3V66T vào).

3. Chờ vài phút để hệ thống chuyển đổi gói tính năng và khởi động lại máy.
4. Sau khi vào lại màn hình chính và thấy phiên bản đã đổi thành Windows 11 Pro, c hãy bật lại Internet.
5. Vào Settings > System > Activation > Change product key, nhập dãy 25 ký tự key OEM Windows 11 Pro của c vào và nhấn Activate để hoàn tất kích hoạt.