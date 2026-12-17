
## Tóm tắt

Chia làm ba bước theo hạ tầng. Biết máy hiện có 16 GB RAM và một ổ SSD, bước đầu **chưa nên bán các gói chính thức**. Sau khi nâng RAM và thêm SSD mới mở bán, và về sau tăng doanh thu bằng dịch vụ cộng thêm.

## Hiện tại: chỉ chạy Beta

Với 16 GB RAM, một SSD 240 GB không dự phòng và chưa có backup, máy gánh được khoảng 6 VPS nhỏ. Cách tính: host 3 GB, VM Kiro 4 GB, 6 VPS 1 GB là 13 GB. Đĩa còn khoảng 180 GB sau Proxmox và VM Kiro, đủ cho 6 máy 20 GB.

||Beta|
|---|---|
|Cấu hình|1 vCPU, 1 GB RAM, 20 GB SSD|
|Số chỗ|6, mời trước|
|Giá|39.000đ/tháng hoặc miễn phí tháng đầu|
|Cam kết|Không SLA, không backup, ghi rõ có thể mất dữ liệu|

Các gói chính thức (Mầm, Cơ bản, Nâng cao, Cụm Lab) công bố dưới dạng "sắp ra mắt" kèm danh sách chờ, để đo nhu cầu trước khi mua RAM.

## Giai đoạn 1: 64 GB RAM và 2 SSD mirror

CPU của bạn dư (56 luồng) nhưng RAM thiếu, nên **tính tiền theo RAM và dùng vCPU làm điểm khác biệt**. Nhiều nhà cung cấp chỉ cho 1 vCPU ở gói nhỏ, còn bạn cho 2 vCPU gần như không tốn thêm. Lưu ý: các gói dưới đây tăng vCPU so với bảng gói trước đó (Cơ bản từ 1 lên 2 vCPU, Nâng cao từ 2 lên 4 vCPU, Cụm Lab mỗi máy từ 1 lên 2 vCPU), giá và cơ cấu chỗ giữ nguyên.

||Mầm|Cơ bản ★|Nâng cao|Cụm Lab|
|---|---|---|---|---|
|Cấu hình mỗi máy|1 vCPU, 1 GB, 20 GB|2 vCPU, 2 GB, 30 GB|4 vCPU, 4 GB, 50 GB|3 máy × (2 vCPU, 2 GB, 30 GB)|
|Giá/tháng|59.000đ|99.000đ|189.000đ|269.000đ|
|Số chỗ tối đa|8|8|3|2|

Mở bán Mầm, Cơ bản, Nâng cao trước. Cụm Lab tốn RAM nhất nên chỉ mở vài chỗ truy cập sớm. Gắn quy định dùng hợp lý (không đào coin, không chiếm CPU liên tục) và giám sát CPU, vì cho nhiều vCPU dễ bị lạm dụng.

## Giai đoạn 2: 128 GB RAM và 2 cặp SSD

Thêm một gói lớn. Giá tính trên mỗi GB RAM giảm dần theo gói, từ khoảng 59.000đ ở gói Mầm xuống khoảng 44.000đ ở gói Pro.

|Gói|Cấu hình|Giá/tháng|Số chỗ|
|---|---|---|---|
|Mầm|như trên|59.000đ|14|
|Cơ bản|như trên|99.000đ|14|
|Nâng cao|như trên|189.000đ|6|
|Cụm Lab|như trên|269.000đ|4|
|**Pro (mới)**|4 vCPU, 8 GB, 100 GB|349.000đ|2|

Tổng khoảng 40 người thuê, doanh thu tối đa khoảng 5,1 triệu mỗi tháng theo giá niêm yết khi kín chỗ. Thực tế thường 50–70%.

## Về sau: bán thêm dịch vụ cộng thêm

Khi hạ tầng tốt hơn, kiếm thêm bằng dịch vụ chứ không chỉ gói lớn hơn.

|Điều kiện hạ tầng|Bán thêm|
|---|---|
|Có máy Proxmox Backup Server|Backup hằng tuần, giữ 4 bản, thêm 15.000–20.000đ/tháng|
|Mua thêm IP public từ nhà mạng|IPv4 riêng, giá vốn cộng khoảng 20%|
|Có đường truyền dự phòng và máy thứ hai|Gói doanh nghiệp, cam kết 99,5%, giá gấp khoảng 1,5 lần|
|Còn dung lượng SSD|Bán thêm đĩa theo từng 10 GB|

## Chính sách giảm giá

- Sinh viên xác minh: giảm 10% giá tháng.
- Trả quý: giảm 5%. Trả nửa năm: giảm 10%.
- Không cho dùng miễn phí lâu dài, vì sẽ thu hút người không có nhu cầu thật.