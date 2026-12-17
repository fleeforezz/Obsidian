
## Kiro VPS là gì?

Máy chủ ảo Linux đặt tại Việt Nam, bạn toàn quyền quản trị bên trong. Dùng để học Linux, làm đồ án, chạy website, bot, API hoặc thực hành Docker.

## Tình trạng hiện tại: Beta

Kiro đang chạy thử nghiệm với số chỗ giới hạn. Các gói chính thức mở bán khi hệ thống nâng cấp xong. Đăng ký danh sách chờ để được ưu tiên.

||Beta|
|---|---|
|Cấu hình|1 vCPU, 1 GB RAM, 20 GB SSD|
|Số chỗ|6, mời trước|
|Giá|39.000đ/tháng, hoặc miễn phí tháng đầu|
|Lưu ý|Không cam kết hoạt động, không backup, có thể mất dữ liệu|

## Các gói chính thức

||Mầm|Cơ bản ★|Nâng cao|Cụm Lab|
|---|---|---|---|---|
|Số máy|1|1|1|3|
|vCPU mỗi máy|1|2|4|2|
|RAM mỗi máy|1 GB|2 GB|4 GB|2 GB|
|Ổ đĩa mỗi máy|20 GB|30 GB|50 GB|30 GB|
|Băng thông chia sẻ, tối đa|20 Mbps|30 Mbps|50 Mbps|30 Mbps|
|Mạng nội bộ riêng giữa các máy|Không|Không|Không|Có|
|**Giá 1 tháng**|**59.000đ**|**99.000đ**|**189.000đ**|**269.000đ**|
|Trả 3 tháng (giảm 5%)|168.000đ|282.000đ|539.000đ|767.000đ|
|Trả 6 tháng (giảm 10%)|319.000đ|535.000đ|1.021.000đ|1.453.000đ|

Sinh viên xác minh bằng email trường được giảm 10% giá tháng, không cộng dồn với giảm giá trả dài hạn.

## Sắp ra mắt

||Pro|
|---|---|
|Số máy|1|
|Cấu hình|4 vCPU, 8 GB RAM, 100 GB SSD|
|Băng thông chia sẻ, tối đa|50 Mbps|
|Giá 1 tháng|349.000đ|

Dịch vụ cộng thêm dự kiến khi hạ tầng sẵn sàng: backup hằng tuần, IPv4 riêng, thêm dung lượng đĩa theo từng 10 GB, gói doanh nghiệp có cam kết cao hơn.

## Chọn gói nào?

|Bạn muốn|Gói phù hợp|
|---|---|
|Tập dùng Linux, SSH, chạy script hoặc bot nhỏ|Mầm|
|Làm đồ án web, API, database nhỏ|Cơ bản|
|Chạy Docker Compose, nhiều dịch vụ cùng lúc|Nâng cao|
|Học Kubernetes (k3s), cân bằng tải, hệ phân tán|Cụm Lab|
|Ứng dụng nặng, database lớn, build thường xuyên|Pro (sắp ra mắt)|

## Gói nào cũng có

- Quyền root bên trong máy ảo.
- Ubuntu, Debian hoặc AlmaLinux.
- Đăng nhập SSH bằng key.
- Một subdomain cho website, có HTTPS.
- Bật, tắt, khởi động lại, cài lại và mở console trên web Kiro.
- Máy của bạn được cách ly mạng với người thuê khác.

## Cần biết trước khi thuê

- **Không có IPv4 riêng.** Bạn SSH qua một cổng được cấp và truy cập web qua subdomain. Các cổng khác không mở ra Internet.
- **Băng thông là dùng chung**, con số trong bảng là mức trần, không phải mức cam kết.
- **Chưa gồm backup.** Bạn tự sao lưu dữ liệu quan trọng.
- **Mục tiêu hoạt động 99%** mỗi tháng cho các gói chính thức. Bảo trì được báo trước 24 giờ.
- Chưa hỗ trợ Windows.
- Cổng gửi mail 25 bị chặn để chống spam.
- Dùng hợp lý: không chiếm CPU liên tục ở mức cao. Máy vi phạm có thể bị giới hạn hoặc khóa.

## Thanh toán, gia hạn và hoàn tiền

- Trả trước theo chu kỳ đã chọn, nhắc gia hạn trước 7 ngày và 1 ngày.
- Hết hạn thì tạm khóa máy, giữ dữ liệu 7 ngày rồi xóa.
- Hoàn tiền trong 3 ngày đầu nếu dịch vụ không đúng mô tả.
- Gián đoạn do phía Kiro dưới mức 99% được bù thêm ngày sử dụng.

## Quy định sử dụng

Không được đào coin, spam, tấn công hoặc quét mạng, phát tán mã độc, lừa đảo, chạy proxy hay VPN công cộng, hoặc lưu trữ nội dung vi phạm pháp luật Việt Nam. Máy vi phạm có thể bị khóa ngay.

## Hỗ trợ

Kênh hỗ trợ: [điền Zalo, email hoặc fanpage]. Thời gian phản hồi: [điền khung giờ].

---

## Ghi chú nội bộ (xóa trước khi công bố)

### Lộ trình mở bán theo hạ tầng

|Giai đoạn|Hạ tầng|Mở bán|
|---|---|---|
|Hiện tại|Dell R630, 16 GB RAM, 1 SSD 240 GB|Chỉ Beta, 6 chỗ; các gói chính thức công bố là sắp ra mắt, kèm danh sách chờ|
|1|RAM 64 GB, thêm 2 SSD mirror, UPS|Mầm, Cơ bản, Nâng cao, Cụm Lab, khoảng 21 người thuê|
|2|RAM 128 GB, thêm mirror SSD thứ hai|Thêm gói Pro, khoảng 40 người thuê|
|Về sau|Máy backup, IP public thêm, đường truyền và máy dự phòng|Backup, IPv4 riêng, gói doanh nghiệp|

### Điều kiện chuyển giai đoạn

- Đã tách mạng VPS và kiểm thử cách ly đạt.
- Đã nâng RAM và thêm SSD của giai đoạn tương ứng; không bán đĩa HDD cho người thuê.
- Đã đo upload Viettel để xác nhận mức băng thông công bố.
- Web Kiro tự động khóa, xóa và nhắc hạn đúng như chính sách trên.
- Chuyển giai đoạn khi kín trên 60% chỗ hoặc có danh sách chờ.

### Sức chứa giai đoạn 1 (64 GB RAM)

|Gói|Số suất|RAM|Đĩa|Doanh thu/tháng|
|---|---|---|---|---|
|Mầm|8|8 GB|160 GB|472.000đ|
|Cơ bản|8|16 GB|240 GB|792.000đ|
|Nâng cao|3|12 GB|150 GB|567.000đ|
|Cụm Lab|2|12 GB|180 GB|538.000đ|
|Tổng|21 suất, 25 máy|48 GB|730 GB|2.369.000đ|

Tổng 48 vCPU trên 56 luồng, nên CPU chưa phải điểm nghẽn.

### Sức chứa giai đoạn 2 (128 GB RAM)

|Gói|Số suất|RAM|Đĩa|Doanh thu/tháng|
|---|---|---|---|---|
|Mầm|14|14 GB|280 GB|826.000đ|
|Cơ bản|14|28 GB|420 GB|1.386.000đ|
|Nâng cao|6|24 GB|300 GB|1.134.000đ|
|Cụm Lab|4|24 GB|360 GB|1.076.000đ|
|Pro|2|16 GB|200 GB|698.000đ|
|Tổng|40 suất|106 GB|1.560 GB|5.120.000đ|

Tổng 98 vCPU trên 56 luồng, tỉ lệ khoảng 1,75 trên 1; cần giám sát CPU và giới hạn dùng liên tục. Giá trên mỗi GB RAM giảm dần theo gói, từ khoảng 59.000đ ở gói Mầm xuống khoảng 44.000đ ở gói Pro.

Doanh thu tính khi kín chỗ, giá niêm yết, chưa trừ điện, đường truyền, thuế và giảm giá; thực tế thường 50–70%.

### Tham chiếu thị trường

Giá công bố mỗi tháng tại thời điểm tra cứu, điều kiện thuế và chu kỳ có thể khác nhau.

|Nhà cung cấp|1 vCPU / 1 GB|1 vCPU / 2 GB|
|---|---|---|
|[CloudViet](https://cloudviet.com.vn/vps-gia-re/)|từ khoảng 80.000đ|từ khoảng 140.000đ|
|[ThueVPSGiaRe](https://thuevpsgiare.vn/)|89.000đ|130.000đ|
|[InterData](https://interdata.vn/thue-vps/)|150.000đ|200.000đ|

Nhiều đối thủ kèm IPv4 riêng và ổ SSD/NVMe, nên Kiro cần giá thấp hơn và lấy Cụm Lab, hỗ trợ sinh viên làm điểm khác biệt. Gói Cơ bản có 2 vCPU cho 2 GB ở mức 99.000đ, thấp hơn các gói 1 vCPU / 2 GB của đối thủ.

### Pháp lý và thương hiệu

- [Nghị định 163/2024/NĐ-CP](https://vcci.com.vn/en/news/doanh-nghiep-phai-dang-ky-thong-bao-voi-3-dich-vu-vien-thong-moi) yêu cầu thông báo trước khi cung cấp dịch vụ điện toán đám mây. Hỏi Sở Khoa học và Công nghệ hoặc luật sư về đăng ký kinh doanh, lưu thông tin khách hàng, bảo vệ dữ liệu cá nhân và hóa đơn.
- Amazon có sản phẩm lập trình AI cũng tên Kiro. Nên kiểm tra nhãn hiệu trước khi quảng bá rộng.

