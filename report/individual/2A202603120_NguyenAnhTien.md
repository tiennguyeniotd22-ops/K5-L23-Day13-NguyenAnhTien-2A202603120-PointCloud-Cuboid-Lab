# Báo cáo Day 13 — Nguyễn Anh Tiến, 2A202603120

## 1. Kết luận trước
MSSV: 2A202603120; task CVAT: `D13-2A202603120`; 10 frame: s01f33, s01f55, s02f20, s02f38, s03f23, s03f51, s04f22, s04f43, s05f04, s05f41. Môi trường: Windows, Microsoft Edge, CVAT server 2.74.1. Không thực hiện kiểm chéo với bạn học nên không có MSSV người đối chiếu. Tổng hiện tại là 89 cuboid. Frame ít hộp nhất là s01f33 (3): tôi chỉ gán ba xe nhận diện rõ, không thêm hộp cho điểm xa không đủ cơ sở. Phiếu tự kiểm còn 1 cảnh báo ở s04f43#7 Cyclist.

Tôi đọc khung 3D cùng các hình chiếu Top, Side, Front và ảnh camera. Bảng A và phiếu tự kiểm trong báo cáo được xuất lại từ trạng thái hiện tại của CVAT.

## 2. Đọc frame (Bước 2)
Ảnh: `t1-s01f33-3d.jpeg`, `t1-s01f33-top.png`, `t1-s01f55-3d.png`, `t1-s01f55-top.png`.

| Frame | Hướng trước và trục trong Top | Mặt đường | Vật xa nhất đọc được | Loại vật; phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|
| s01f33 | Đường đi ra xa cảm biến; ảnh Top hiện có chưa đánh dấu Front, +x, +y nên chưa chốt cạnh ảnh tương ứng | Gần phẳng; các đáy xe quanh −1,7 m | Car #2, dist_m 17,29 m | 3 Car; camera thấy các làn đường, xe và cảnh đô thị dọc hai bên | Điểm cây/công trình và xe xa ngoài ba hộp rõ chưa đủ để tách thành vật |
| s01f55 | Đường đi ra xa cảm biến; cạnh ảnh và trục chưa được ghi trên ảnh Top | Gần phẳng; đáy các xe quanh −1,7 m | Car #6, dist_m 15,85 m; cuboid có occluded=1 | 6 Car; camera thấy xe phía trước, biển/đèn giao thông và hàng rào ven đường | Điểm tán cây, công trình và các cụm xa không có hình xe đủ rõ |

Trong hai frame này, **camera** cho biết màu xe, loại xe, biển báo/vạch đường và bối cảnh làn; **LiDAR** cho biết khoảng cách theo mét, hình dạng/chiều cao 3D và mật độ điểm quanh vật. Ảnh Top hiện chưa có nhãn hướng trục, vì vậy không khẳng định “phía trước” nằm ở cạnh trái/phải/trên/dưới của ảnh.

Tám frame lướt:

| Frame | Hướng trong Top | Điều đáng chú ý |
|---|---|---|
| s02f20 | Dọc trục đường; cạnh ảnh chưa được đánh dấu | 1 Cyclist, 9 Car; Car #8 ở 31,19 m chỉ có 17 điểm |
| s02f38 | Dọc trục đường; cạnh ảnh chưa được đánh dấu | 6 Car, 1 Cyclist, 1 Pedestrian |
| s03f23 | Dọc trục đường; cạnh ảnh chưa được đánh dấu | 6 Car; không ghi nhận cụm điểm lạ rõ |
| s03f51 | Dọc trục đường; cạnh ảnh chưa được đánh dấu | 5 Car, 1 Bus |
| s04f22 | Dọc trục đường; cạnh ảnh chưa được đánh dấu | 20 Car, 2 Cyclist, 1 Truck; giao thông dày |
| s04f43 | Dọc trục đường; cạnh ảnh chưa được đánh dấu | 6 Car, 1 Cyclist; Cyclist #7 còn cảnh báo hình học |
| s05f04 | Dọc trục đường; cạnh ảnh chưa được đánh dấu | 10 Car, 1 Bus |
| s05f41 | Dọc trục đường; cạnh ảnh chưa được đánh dấu | 4 Car, 2 Cyclist, 3 Truck |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Hướng yaw | Đáy và các view | Kích thước so với bảng 4.3 |
|---|---|---|---|---|---|
| (a) xe con gần | s05f04, 1 | Car | 270,1°; cùng trục đường trong camera | z_bottom −1,715 m, ground_gap 0,08 m; ảnh có 3D, Top/Side/Front và camera | 4,755 × 2,200 × 1,666 m; chiều dài/cao hợp lý với SUV, rộng nhỉnh hơn giới hạn 2,10 m khoảng 4,8%, trong sai số 5% |
| (b) xe buýt | s05f04, 4 | Bus | 270,1°; theo trục đường | z_bottom −1,590 m, ground_gap 0,11 m; ảnh có box, camera và ba hình chiếu | 12,140 × 2,970 × 3,880 m; chiều dài trong khoảng Bus, rộng/cao vượt khoảng tham chiếu và cần rà lại |
| (c) xe hai bánh có người lái | s02f20, 1 | Cyclist | 83,1°; gần hướng dọc đường trong camera | z_bottom −1,550 m, ground_gap 0,22 m; ảnh có box, camera và ba hình chiếu | 1,700 × 0,580 × 1,600 m; trong khoảng xe đạp có người lái |

Không có ghi chép kiểm chéo trong vòng hiệu chuẩn nên tôi không kết luận cuboid của mình lệch bao nhiêu so với bạn học hay lớp đã chốt cách hiểu nào. Vật tôi chủ động không gán thêm là các cụm xe/điểm xa không tách được khỏi cây, công trình hoặc vật khác ở s01f33; chỉ ba xe có đủ cơ sở nhận diện được đưa vào Bảng A (LOW_VISIBILITY).

## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân bên dưới là giả thuyết. Các mã frame của ảnh T4-1, T4-3 và T4-4 không đọc được/không xác nhận được từ ảnh hiện có; không dùng chúng làm kết luận chắc chắn.

| Hiện tượng | Frame / ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán |
|---|---|---|---|---|
| 1. Bóng che | Frame chưa xác nhận; `t4-1-bong-che.png` | Xe lớn có thể chắn tia LiDAR | Ảnh có vùng điểm thưa sau vật lớn nhưng ranh giới vùng bóng chưa rõ; cần ảnh cận cảnh hơn | Vùng trống sau vật chắn không đồng nghĩa mặt đường trống. Chỉ bật occluded và suy luận phần hộp khi nhận diện được vật bị che |
| 2. Thưa ở xa | s02f20; `t4-2-thua-o-xa.jpeg`; task cá nhân | Khoảng cách/góc quét làm giảm số phản hồi | Car #8 ở 31,19 m có 17 điểm theo phiếu tự kiểm | Chỉ vẽ khi thấy khoảng 15–20% thể tích hoặc có ảnh camera hỗ trợ; nếu không đủ, ghi LOW_VISIBILITY |
| 3. Phản xạ thấp / ít điểm | Frame chưa xác nhận; `t4-3-phan-xa-thap.png` | Sơn tối, kính hoặc góc tới có thể làm phản hồi yếu | Ảnh hiện tại chưa cho thấy so sánh xe tối với vật cùng tầm và chưa xác nhận được intensity | Chưa kết luận phản xạ thấp; không nới/chỉnh hộp chỉ theo màu. Cần ảnh đối chiếu rõ, có thể dùng biển báo phản xạ cao ở s04f02 làm tham chiếu |
| 4. Điểm lạ | Không tìm thấy frame cá nhân đủ rõ; `t4-4-diem-la.png` chưa chứng minh hiện tượng | Chưa xác định | Ảnh hiện có là cảnh đường bình thường; không thấy cụm điểm rời/trên không/dưới mặt đường | Không gán cuboid cho điểm lạ. Guideline gợi ý task chung D13-HC485087, s02f35; cần ảnh đúng nguồn hoặc ghi nhận với coach |

## 5. Số từ cuboid của tôi (Bước 5)
Các số lấy từ bảng A và phiếu tự kiểm mới nhất; mặt đường tham chiếu khoảng −1,7 m.

| Cuboid (frame, idx, class) | z (m) | h (m) | z đáy (m) | dist_m (m) | r (m) | yaw (°) | Nhận xét |
|---|---:|---:|---:|---:|---:|---:|---|
| s05f04, 1, Car | −0,882 | 1,666 | −1,715 | 3,47 | 3,58 | 270,1 | Gần mặt đường; không có cờ |
| s04f43, 7, Cyclist | −0,917 | 1,774 | −1,804 | 16,15 | 16,17 | 0,0 | Còn cờ: length 1,00 m < width 1,19 m; 38 điểm nằm sát ngoài mép |
| s04f22, 20, Car | −0,850 | 1,750 | −1,725 | 48,67 | 48,68 | 87,1 | Xa nhất; 49 điểm trong hộp, phiếu không ước lượng ground gap |

Cuboid gần nhất là s05f04#1 Car (dist_m 3,47 m, r 3,58 m); xa nhất là s04f22#20 Car (dist_m 48,67 m, r 48,68 m). Bốn Car minh họa mật độ: s01f33#1 ở 9,38 m có 953 điểm; s01f33#2 ở 17,29 m có 431; s02f20#6 ở 24,51 m có 119; s02f20#8 ở 31,19 m có 17. Khi khoảng cách tăng khoảng 3,3 lần, số điểm trong hộp giảm khoảng 56 lần; hình dạng, che khuất và góc quét cũng ảnh hưởng.

Sync hiện có 89 cuboid, 1 cảnh báo trong phiếu tự kiểm. Cảnh báo còn lại là s04f43#7: hộp Cyclist dài 1,00 m, rộng 1,19 m, yaw 0°; có 104 điểm trong hộp và 38 điểm sát ngay ngoài mép. Tôi giữ cảnh báo để rà lại trong CVAT, chưa kết luận các điểm ngoài mép thuộc cùng người/xe hay vật bên cạnh. Các lần sync trước có cảnh báo khác đã hết khỏi phiếu mới nhất.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
Nhãn 3D dùng đơn vị mét để mô hình học vị trí và kích thước vật trong không gian; pixel thay đổi theo góc nhìn và khoảng cách camera. Với vật thưa điểm, số điểm ít có thể do khoảng cách, che khuất, góc quét hoặc phản xạ, nên cần đối chiếu camera và tránh gán nhầm.

AI: ChatGPT/Codex hỗ trợ tra guideline, chạy/đọc sync và phiếu tự kiểm, và soạn báo cáo. Các con số trong báo cáo lấy từ CSV xuất từ CVAT; ảnh camera và point cloud là bằng chứng chính, không dùng dự đoán mô hình làm kết luận độc lập.

Còn cần rà trực tiếp: hướng và 38 điểm sát mép của s04f43#7; ảnh T1 Top cần ghi Front, +x, +y; các bằng chứng T4-1, T4-3 và T4-4 cần xác nhận đúng frame/nguồn hoặc chụp lại từ task chung. Không có dữ liệu kiểm chéo với bạn học.
