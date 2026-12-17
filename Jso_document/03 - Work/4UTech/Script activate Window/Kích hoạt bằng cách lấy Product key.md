Cách 1: Lấy key OEM nhúng sẵn trong BIOS (Khuyên dùng)

Cách này áp dụng cho các dòng laptop/PC đồng bộ cài sẵn Windows bản quyền từ hãng:

1. Nhấn **Windows**, gõ `powershell`, nhấp chuột phải vào **Windows PowerShell** và chọn **Run as administrator**.
2. Dán lệnh sau và nhấn **Enter**:
    
    powershell
    
    ```
    (Get-CimInstance -query 'select * from SoftwareLicensingService').OA3xOriginalProductKey
    ```
    
    Hãy thận trọng khi sử dụng mã.
    
3. Mã key 25 ký tự sẽ hiện ra ngay bên dưới. _(Lưu ý: Nếu kết quả trống trơn tức là máy bạn không có key OEM lưu trong mainboard)._

---

Cách 2: Lấy key đang lưu trong Windows Registry (Dùng cho key Retail/MAK)

Nếu bạn tự nhập key rời trước đó, key này không nằm trong BIOS mà nằm trong Registry (đã được mã hóa). Bạn có thể giải mã bằng một đoạn script ngắn qua **PowerShell (Admin)**:

powershell

```
$path = 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SoftwareProtectionPlatform'
$key = (Get-ItemProperty -Path $path).BackupProductKeyDefault
echo $key
```

slmgr /ipk 
slmgr /ato