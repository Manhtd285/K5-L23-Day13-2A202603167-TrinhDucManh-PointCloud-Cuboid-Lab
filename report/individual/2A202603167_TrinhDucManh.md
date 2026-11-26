# Báo cáo Day 13 — Trịnh Đức Mạnh, 2A202603167

## 1. Kết luận trước
- **Thông tin bài làm:** Mã số học viên `2A202603167`, task `D13-2A202603167`, gồm 10 frame: `s01f08`, `s01f30`, `s02f01`, `s02f55`, `s03f17`, `s03f56`, `s04f19`, `s04f53`, `s05f07`, `s05f44`. Hệ điều hành Windows 11, trình duyệt Chrome, phiên bản CVAT local `v2.81.0`; làm bài cá nhân.
- **Tổng hợp kết quả:** Toàn bộ 10 frame có tổng cộng **170 cuboid** (124 `Car`, 20 `Cyclist`, 15 `Pedestrian`, 8 `Truck`, 3 `Bus`). Hai frame có ít cuboid nhất là `s01f30` và `s02f55` (cùng 8 cuboid) do là đoạn đường thẳng thoáng, mật độ phương tiện xung quanh thưa hơn các ngã tư hay khu vực đông đúc như `s04f19` (28 cuboid) hoặc `s05f44` (28 cuboid). Phiếu tự kiểm `selfcheck` chỉ còn **2/170 cuboid** có cảnh báo (`s04f53 #10` và `s05f07 #8`, đều là cảnh báo giả giữ nguyên). Tự tin nhất ở độ khớp mặt bằng, chiều cao đáy chạm đường và hướng đầu xe các vật trong 30 m; phần còn khó nhất là ước lượng chính xác chiều dài và góc yaw với xe bị che khuất hoặc quá thưa điểm ở biên xa 40–50 m.
- **Cách dùng CVAT 3D:**
  1. Đổi góc nhìn trong khung Perspective: kéo chuột trái để xoay góc nhìn (bao gồm xoay thẳng từ trên xuống), kéo chuột phải để dời khung, lăn con lăn để phóng to/thu nhỏ và nháy đúp vào vùng trống để đưa camera về góc nhìn mặc định.
  2. Vẽ và chỉnh một cuboid: chọn nhãn trong công cụ Cuboid → bấm **Shape**, nháy đúp vào cụm điểm để đặt hộp; dùng khung **Top** để dời tâm/xoay yaw/chỉnh dài–rộng và dùng khung **Side / Front** để căn đáy chạm đường và chỉnh chiều cao.
  3. Bật mũi tên hướng và kiểm tra đa góc nhìn: tích **Appearance → Cuboid orientation** để căn vạch đỏ `+X` dọc thân hướng về đầu xe, kết hợp quan sát khung chiếu 3D lên 7 camera (`cam01`–`cam09`) và lệnh `python scripts/lab.py preview` để soát lỗi.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ đầu tiên: `s01f08` và `s01f30`. Ảnh minh chứng: `t1-s01f08-3d.png`, `t1-s01f08-top.png`, `t1-s01f30-3d.png`, `t1-s01f30-top.png`.

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| `s01f08` | Cạnh trên (`-y` hướng về phía trước trùng `cam01`); trục `+x` chỉ sang trái, trục `+y` chỉ xuống dưới (phía sau xe) | Khá phẳng dọc theo làn đường; thấp hơn tâm LiDAR khoảng `1,75 m` (hai bên lề có dải phân cách/vỉa hè cao hơn nhẹ) | `49,74 m` (người đi bộ `#13` ở phía trước chếch trái) | `Car`, `Truck`, `Cyclist`, `Pedestrian` | Phía sau (`+y > 0`) có 7 vật (gồm 2 `Car` đi sau `#6` ở `19,56 m`, `#8` ở `34,87 m`, `#10` ở `39,34 m`, `Truck #11` ở `34,71 m`); hai bên có 5 vật (`#1`, `#3`, `#5`, `#9`, `#14` `Cyclist` bên phải ở `9,98 m`) | Cụm điểm rời rạc sau hàng rào/bóng cây xa ngoài `50 m` và cụm điểm bị tán xạ sau dải cây bên trái đường |
| `s01f30` | Cạnh trên (`-y` hướng về phía trước trùng `cam01`); trục `+x` chỉ sang trái, trục `+y` chỉ xuống dưới (phía sau xe) | Phẳng đều ở lòng đường; thấp hơn tâm LiDAR khoảng `1,78 m` | `49,33 m` (xe con `#7` ở làn bên trái phía sau xe) | `Car`, `Truck` | Phía sau (`+y > 0`) có 7 vật (các xe `#1` ở `16,77 m`, `#3` ở `24,24 m`, `#4` ở `8,07 m`, `#5` ở `42,74 m`, `#6` ở `39,41 m`, `#7` ở `49,33 m`, `Truck #8` ở `31,02 m`); phía trước có xe con `#2` ở `11,18 m` | Các cụm điểm mảnh, thưa ở lề đường phía xa trên `50 m` và sau hàng cây ven đường bên phải |

- **3 điều chỉ camera cho biết (từ `s01f08`, `s01f30`):** (1) Màu sắc thân xe, biển hiệu và trạng thái đèn xi-nhan/đèn phanh; (2) Phân biệt chi tiết ngữ nghĩa ở vùng thưa điểm như người đi xe hai bánh (`Cyclist`) so với xe máy đỗ không người hay phân biệt `Truck` thùng kín với `Car` thân cao; (3) Biết rõ mặt nào là đầu xe hay đuôi xe khi phương tiện ở xa chỉ còn vài chục điểm hình chữ nhật đối xứng.
- **3 điều chỉ LiDAR cho biết (từ `s01f08`, `s01f30`):** (1) Tọa độ không gian 3D chính xác theo đơn vị mét (`x, y, z`), khoảng cách ngang `dist_m` tới xe thu dữ liệu và chiều cao đáy hộp so với mặt đường (`z_bottom ≈ -1,75 m`); (2) Kích thước vật lý thật (`length, width, height` bằng mét) của từng phương tiện mà không bị biến dạng phối cảnh như ảnh 2D; (3) Cấu trúc hình học 360° kể cả các vật ở điểm mù sát hông/sau xe hoặc vùng bóng tối ngược sáng mà camera khó quan sát hết.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| `s02f01` | Cạnh trên (`-y` hướng lên phía trước theo `cam01`) | Có xe buýt lớn `#2` (`6,17 m`) bên làn gần tạo vùng bóng che rất rõ phía sau |
| `s02f55` | Cạnh trên (`-y`) | Đường khá thoáng, phần lớn là `Car` (7 xe) và 1 `Pedestrian` gần lề |
| `s03f17` | Cạnh trên (`-y`) | Nút giao đông đúc (24 vật), nhiều `Cyclist` và `Pedestrian` sát vỉa hè, 13/24 vật bị `occluded` một phần |
| `s03f56` | Cạnh trên (`-y`) | Xuất hiện 2 xe `Bus` lớn (`28,68 m` và `28,95 m`) phía sau tạo bóng che lên các xe kế cận |
| `s04f19` | Cạnh trên (`-y`) | Mật độ `Car` dày đặc (25 `Car`, 3 `Cyclist`) xếp hàng dài dọc nhiều làn |
| `s04f53` | Cạnh trên (`-y`) | Có người đi bộ `#10` đứng sát ngay bức tường bên phải nên có nhiều điểm tường ở rìa ngoài hộp |
| `s05f07` | Cạnh trên (`-y`) | Giao thông nhiều hướng (17 `Car`, 4 `Cyclist`, 2 `Pedestrian`, 1 `Truck`), nhiều vật ở hai bên hông |
| `s05f44` | Cạnh trên (`-y`) | Tất cả 28 vật đều cách xa từ `15,15 m` đến `49,28 m`, không có vật sát xe dưới `10 m` |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh minh chứng: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | `s01f08`, `#3` | `Car` | Đúng (`yaw_deg = 269,6°`, mũi tên đỏ `+X` dọc thân hướng thẳng về phía trước `-y`) | Chạm đường (`z_bottom = -1,761 m`) | Đã kiểm đủ cả 3 khung `Top / Side / Front` và đối chiếu `cam05/cam06` | Trong khoảng (`4,526 × 1,825 × 1,490 m`; chuẩn Car: dài `3,0–6,0 m`, rộng `1,4–2,3 m`, cao `1,2–2,3 m`) |
| (b) xe buýt hoặc xe tải | `s01f08`, `#12` | `Truck` | Đúng (`yaw_deg = 85,7°`, chỉ hướng ngược chiều `+y` dọc thân xe) | Chạm đường (`z_bottom = -1,700 m`) | Đã kiểm `Top / Side / Front` và đối chiếu ảnh camera + `preview` | Trong khoảng (`7,937 × 2,282 × 2,750 m`; chuẩn Truck: dài `4,0–18,0 m`, rộng `1,6–3,2 m`, cao `1,7–4,5 m`) |
| (c) người đi bộ hoặc xe hai bánh | `s01f08`, `#14` | `Cyclist` | Đúng (`yaw_deg = 275,6°`, hướng di chuyển song song chiều xe thu dữ liệu) | Chạm đường (`z_bottom = -1,516 m`, nền lề đường bên phải cao hơn lòng đường nhẹ) | Đã kiểm `Top / Side / Front` và đối chiếu ảnh camera | Phù hợp kích thước `Cyclist` (`1,322 × 0,710 × 1,953 m`; chuẩn dài `1,0–2,4 m`, rộng `0,3–1,2 m`, cao `1,0–2,2 m`) |

- **Ghi nhận đối chiếu chuẩn guideline & các vật bỏ qua:** Sau khi hiệu chỉnh theo bảng kích thước 4.3, các xe thùng/SUV thân cao trên `2,3 m` (như `s01f08 #5` cao `2,406 m` và `s01f08 #11` cao `2,476 m`) đã được rà soát chuyển sang `Truck` thay vì `Car`. Các vật nằm ngoài ranh `50,0 m` hoặc chỉ còn vài điểm rời rạc không nhìn rõ hình dạng trên cả LiDAR lẫn camera (dưới ~15% thể tích, `LOW_VISIBILITY` ở các cụm xa sau hàng cây trong `s01f08`, `s01f30`, `s05f44`) đều được **bỏ qua không đoán**.

## 4. Bốn hiện tượng chất lượng (Bước 4)

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | `s02f01` (quanh `Bus #2`, `6,17 m`) / `t4-1-bong-che.png` / task cá nhân `D13-2A202603167` | Giả thuyết: tia laser từ LiDAR truyền theo đường thẳng bị thân xe buýt lớn gần xe chắn hoàn toàn, tạo vùng khuất phía sau | Sau thân `Bus #2` xuất hiện khoảng trống hình nón gần như không có điểm đường hay xe, trong khi hai bên mép nón vẫn dày điểm | Vùng trống sau vật che là phần chưa quan sát được; với các vật bị che khuất một phần trong vùng ảnh hưởng phải bật `occluded = 1` và ước lượng phần thân bị che một cách thận trọng, không tự bịa thêm vật ở khoảng trống hoàn toàn |
| 2. Thưa ở xa | `s01f08` (`Pedestrian #13` ở `49,74 m`) và `s01f30` (`Car #7` ở `49,33 m`) / `t4-2-thua-o-xa.png` / task cá nhân `D13-2A202603167` | Giả thuyết: các tia laser phân kỳ theo góc, nên càng ra xa khoảng cách giữa các vòng tia ngang/dọc càng lớn làm số tia trúng bề mặt vật giảm nhanh | Ở cự ly gần `50 m`, `Car #7` chỉ còn `41 điểm` (một đường viền chữ L mảnh), còn `Pedestrian #13` chỉ còn `15 điểm` thưa thớt | Áp dụng quy tắc `15–20%` thể tích kết hợp đối chiếu ảnh camera: đủ cơ sở mới vẽ cuboid sát rìa điểm quan sát được và căn theo kích thước chuẩn lớp; nếu không đủ cơ sở thì bỏ qua và gắn ghi nhận `LOW_VISIBILITY` |
| 3. Phản xạ thấp / ít điểm bất thường | `s01f08` (xe con thân tối/kính ở cự ly trung bình) / `t4-3-phan-xa-thap.png` / task cá nhân `D13-2A202603167` | Giả thuyết: bề mặt sơn tối màu hấp thụ tia hồng ngoại hoặc kính chắn gió cho tia xuyên qua/phản xạ gương làm xung trả về yếu | Trên chế độ `Intensity`, phần kính và mảng thân tối màu bị khuyết lỗ hoặc điểm có độ phản xạ thấp hơn hẳn các xe sáng màu hay biển báo cùng khoảng cách | Dựa vào cả khung xe còn lại, vệt bánh/gầm xe và hình chiếu 3D lên camera để khép kín đủ 6 mặt hộp; tuyệt đối không co hộp cụt mất phần kính xe |
| 4. Điểm lạ | `s01f08` (hoặc đối chiếu thêm góc nghiêng mặt đất) / `t4-4-diem-la.png` / task cá nhân `D13-2A202603167` | Giả thuyết: nhiễu đa đường (multipath bounce) qua kính/mặt đường ướt hoặc bụi/tán lá nhỏ lơ lửng tạo xung trả giả | Xuất hiện một số điểm đơn lẻ hoặc cụm điểm nhỏ nằm tách rời giữa không khí hoặc lệch hẳn dưới mặt phẳng đường | Không gán cuboid cho các điểm lạ không tương ứng vật thể thực trên camera và không nới hộp `Car/Pedestrian` để ôm các điểm nhiễu lơ lửng |

## 5. Số từ cuboid của tôi (Bước 5)
Số liệu được trích từ `submission/D13-2A202603167-bangA.csv` và `submission/D13-2A202603167-tukiem.csv`.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| `s01f08`, `#3`, `Car` | `-1,016 m` | `1,490 m` | `-1,761 m` | `3,87 m` | `4,00 m` | `269,6°` | Chạm đường (sát mức `-1,75 m`) |
| `s02f01`, `#2`, `Bus` | `-0,240 m` | `3,216 m` | `-1,848 m` | `6,17 m` | `6,17 m` | `270,2°` | Chạm đường (lòng đường hơi thấp nhẹ quanh `-1,85 m`) |
| `s01f08`, `#14`, `Cyclist` | `-0,539 m` | `1,953 m` | `-1,516 m` | `9,98 m` | `9,99 m` | `275,6°` | Chạm đường (nằm sát mép lề đường bên phải cao hơn lòng đường) |

- **(a) Cuboid gần nhất và xa nhất:**
  - Gần nhất: `s03f17 #1 Car` có `dist_m = 3,15 m` và `r = 3,30 m`.
  - Xa nhất: `s01f08 #13 Pedestrian` có `dist_m = 49,74 m` và `r = 49,75 m` (cận dưới mốc `50 m` của phạm vi gán nhãn).
- **(b) So sánh kích thước với bảng 4.3:**
  - `s04f53 #10 Pedestrian`: `length = 0,688 m`, `width = 0,737 m`, `height = 1,624 m` — toàn bộ đều nằm gọn trong khoảng chuẩn của `Pedestrian` (dài/rộng `0,2–1,3 m`, cao `0,9–2,2 m`).
  - `s01f08 #3 Car`: `length = 4,526 m`, `width = 1,825 m`, `height = 1,490 m` — nằm đúng chuẩn `Car` (dài `3,0–6,0 m`, rộng `1,4–2,3 m`, cao `1,2–2,3 m`), với `length > width`. Hai xe có chiều cao lớn `2,406 m` (`s01f08 #5`) và `2,476 m` (`s01f08 #11`) vượt ngưỡng `2,3 m` của `Car` vì là xe tải/thùng chở hàng nên đã được phân vào class `Truck` đúng bảng 4.3.
- **(c) Góc `yaw_deg` theo chiều di chuyển phía trước (`-y`):**
  - Xe cùng chiều phía trước: `s03f56 #1 Car` (`y = -9,595 m`) có `yaw_deg = 269,6°` (rất gần `270°` — hướng `-y`).
  - Xe ngược chiều phía trước: `s02f55 #1 Car` (`y = -8,121 m`) có `yaw_deg = 89,3°` (rất gần `90°` — hướng `+y`).

Mật độ điểm theo khoảng cách (4 cuboid `Car` ở các cự ly khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| `s03f17`, `#1`, `Car` | `3,15 m` | `2754 điểm` |
| `s05f07`, `#3`, `Car` | `15,01 m` | `619 điểm` |
| `s04f19`, `#14`, `Car` | `29,77 m` | `177 điểm` |
| `s01f30`, `#7`, `Car` | `49,33 m` | `41 điểm` |

- **Quy luật mật độ và đối chiếu slide:** Khi khoảng cách tăng gấp đôi (chẳng hạn từ `15,01 m` lên `29,77 m`), số điểm LiDAR trên xe giảm khoảng `3,5 lần` (từ `619 điểm` xuống còn `177 điểm`), tỉ lệ nghịch gần với bình phương khoảng cách do góc phân kỳ tia laser tăng lên. Kết quả của bài khớp sát đường cong tham chiếu trên slide (trung vị `Car`: `~1968` điểm ở `0–10 m`, `~718` ở `10–20 m`, `~214` ở `20–30 m`, `~72` ở `30–40 m`).
- **Kết quả tự kiểm (`preview` / `selfcheck`):**
  - **Các cuboid đã sửa:** (1) `s01f08 #14 Cyclist`: lần chạy đầu `selfcheck` báo đáy lơ lửng `0,45 m`, đã chỉnh hạ đáy xuống chạm lề đường ở `Side/Front` (`z_bottom = -1,516 m`); (2) `s01f08 #5` và `#11`: ban đầu gắn `Car` bị cờ vượt chiều cao (`2,41 m` và `2,39 m`), đã đổi sang đúng class `Truck`, đồng thời xóa hộp nhiễu `0 điểm` ở `s05f44`.
  - **Hai cảnh báo còn lại giữ nguyên kèm lý do:** (1) `s04f53 #10 Pedestrian` báo `180 điểm` sát ngay ngoài mép vì người đi bộ này đứng sát bức tường nên các điểm của tường nằm trong lớp vỏ `0,25 m` quanh hộp — giữ nguyên hộp ôm gọn người, không nới sang tường; (2) `s05f07 #8 Car` báo chìm `1,08 m` dù `z_bottom = -1,674 m` nằm đúng cao độ mặt đường (`-1,7 m`), do ở tầm xa `36,32 m` vòng `4 m` quanh xe thưa điểm mặt đất khiến thuật toán phân vị 3% của `selfcheck` ước lượng mặt đường bị lệch cao hơn thực tế.
- **Đổi kiểm (cross-check):** Do làm bài độc lập ở nhà nên đã tự đối chiếu chéo từng dòng báo cáo với hai file CSV gốc `D13-2A202603167-bangA.csv` và `D13-2A202603167-tukiem.csv` với 2 con số kiểm tra: `s01f08 #3 Car` (`dist_m = 3,87 m`, `z_bottom = -1,761 m`) và `s01f30 #7 Car` (`dist_m = 49,33 m`, `points_in = 41 điểm`) — khớp hoàn toàn 100% giữa bảng A, phiếu tự kiểm và báo cáo.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
- **(a) Ý nghĩa từ phía mô hình 3D Perception:**
  - Nhãn 3D đo bằng đơn vị **mét** trong hệ tọa độ thực (`x, y, z, l, w, h`) thay vì pixel để mô hình nhận thức tự hành hiểu đúng vị trí vật lý, khoảng cách phanh và quỹ đạo chuyển động 3D độc lập với tiêu cự hay méo ống kính camera.
  - Các vật thưa điểm cần quy tắc riêng (chỉ gán khi thấy khoảng `15–20%` thể tích có cơ sở) để tránh việc người gán nhãn đoán mò tạo ra nhãn nhiễu/sai lệch tâm và góc yaw khiến mô hình học nhầm các đặc trưng giả (false positive).
- **(b) Cách dùng AI:**
  - **Công cụ:** Trợ lý AI tích hợp trong IDE (Gemini).
  - **Câu hỏi chính:** Hỏi về quy trình chạy các script bài lab, xử lý lỗi Docker/CVAT local, cách nâng cấp trực quan hóa CVAT 3D cục bộ (hiển thị màu point cloud theo khoảng cách, range, chiếu wireframe 3D lên ảnh camera 2D), và lệnh Python trích thống kê từ file CSV của chính mình.
  - **Cách sử dụng kết quả:** Dùng các hướng dẫn lệnh để thiết lập CVAT, soát lỗi nhanh các hộp cuboid trên giao diện trực quan và tự đối chiếu số đo bảng A vào báo cáo; mọi thao tác chỉnh sửa hình học, phân loại cuối cùng và đánh giá đều được kiểm tra thủ công trên từng frame theo guideline.
- **(c) Điều còn chưa chắc:** Một số xe con ở cự ly rất xa gần mốc `45–50 m` hoặc bị che khuất phần lớn thân sau xe khác (ví dụ `s01f30 #7 Car`, `s01f08 #10 Car`) có phần chiều dài dọc trục tia laser bị thiếu mặt lưng nên kích thước `length` suy luận vẫn có sai số nhất định khoảng `0,2–0,4 m`.
