# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh đường rộng nhiều làn trước tòa nhà gạch đỏ nhiều tầng bên trái, trời chập tối khá sáng (`mean RGB ≈ 93`), mặt đường bóng loáng như ướt nhưng không thấy hạt/vệt mưa rơi hay sương mù đúng mức mưa 42 – sương 12 của S-01. Xe buýt Fuso Rosa trắng sọc xanh (`bus #1`) nằm chắn ngang vuông góc qua cả vạch vàng đôi giữa đường, bánh trước trông hơi lơ lửng thiếu bóng tiếp xúc, không có người lái bên trong. Chỉ có 1 người đi bộ mặc đồ bảo hộ màu be (`person #3`) đi ngang trước thân xe buýt; đường trống hoàn toàn, thiếu xe con phía trước và mật độ giao thông 40 xe / 20 người như S-01.
- Nhận xét nhãn: Trong `objects.json` có 16 đối tượng nhưng 14 đối tượng ẩn hoàn toàn (`visibility = 0.0`, `bbox = null`). Hai nhãn hiển thị là `bus #1` (`579×242 px`, `vis = 0.99`) và `person #3` (`42×128 px`, `vis = 1.00`) có mask và box ôm sát phần nhìn thấy, kể cả gương chiếu hậu xe buýt, không sót vật thể nào trên ảnh.
- Cần cải thiện kịch bản: Xoay góc xe buýt tự nhiên hơn (chếch `15–45°` hoặc đỗ sát lề phải thay vì chắn vuông góc giữa vạch vàng đôi), bật hiệu ứng vệt mưa rơi (`precipitation` kết hợp particle/giọt trên kính) và thêm phương tiện lưu thông ở các làn bên cạnh.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường một bên là dải phân cách trồng cây, bên phải là tường chắn bê tông cao. Xảy ra lỗi vật lý nghiêm trọng (clipping): thân cây và tán lá ở mép trái đâm xuyên thẳng qua thùng xe buýt, bánh sau leo lên vỉa hè, còn mũi xe buýt gần sát tường bê tông không có lối đi. `person #3` vẫn là cùng một mẫu nhân vật bộ đồ be đi sát bánh trước; trời chập tối nhưng không thấy vệt mưa rơi và không có xe cộ nào khác.
- Nhận xét nhãn: Có tới 39/41 đối tượng trong `objects.json` bị che hoàn toàn (`vis = 0`). Hai nhãn hiển thị là `bus #1` (`659×271 px`, `vis = 0.94` bị đục lỗ mask do tán cây xuyên qua thân xe) và `person #3` (`48×145 px`, `vis = 1.00`). Box/mask bám chính xác theo kết xuất đồ họa, nhưng mẫu ảnh bị lỗi xuyên vật thể nặng nên nên loại khỏi tập train sạch.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (collision check) và kiểm tra khoảng trống ngang lòng đường (`lane width`) trước khi spawn xe buýt chắn ngang; cấm spawn tại vị trí có cây xanh hoặc tường chắn sát mép làn.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ngã tư rộng có cột đèn tín hiệu (đèn đỏ) và tòa nhà trắng phía sau, ánh sáng đèn đường khá đều (`mean RGB ≈ 96`), không rõ cảm giác đêm mưa hay sương 12 của S-01. Xe buýt chắn ngang ngã tư đè lên vạch vàng đôi, vị trí tương đối hợp lý hơn đoạn đường hẹp có tường nhưng vẫn hoàn toàn vắng xe cộ khác dù ở nút giao lớn. `person #3` trùng hệt ngoại hình, dáng bước với ảnh 01–02, đi ở giữa thân xe.
- Nhận xét nhãn: `objects.json` chỉ có 2/7 đối tượng nhìn thấy (`bus #1` `569×240 px`, `vis = 0.99`; `person #3` `40×120 px`, `vis = 1.00`), 5 đối tượng còn lại `vis = 0`. Cả hai box và mask đều sạch, sát biên, không sót vật thể.
- Cần cải thiện kịch bản: Đưa thêm xe dừng chờ đèn đỏ hoặc rẽ tại ngã tư (đảm bảo mật độ hiển thị thực tế > 0 xe phụ), đồng thời đa dạng hóa blueprint người đi bộ (quần áo, giới tính, độ tuổi, tư thế mang ô/áo mưa khi trời mưa).

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Bối cảnh lặp lại đúng đoạn đường tường bê tông bên phải giống ảnh 02, tối hơn (`mean RGB ≈ 70`), mặt đường bóng ướt nhưng vẫn không thấy hạt mưa rơi. Đuôi xe buýt trèo lên vỉa hè trái ngay sát thân cây, cành lá vẫn chạm vào góc trên trái xe buýt; mũi xe buýt thò sang nhánh rẽ bên phải nơi có 1 xe con (`car #16`) đang chạy tới. `person #3` đi sát mép vỉa hè phía đuôi xe, vẫn giữ nguyên ngoại hình cũ và không có người khuất sau xe buýt.
- Nhận xét nhãn: Có 3/37 đối tượng hiển thị: `bus #1` (`533×230 px`, `vis = 0.93` do cành cây che góc trên trái), `person #3` (`44×123 px`, `vis = 1.00`), và `car #16` (`129×39 px`, `vis = 1.00`). Cả 3 box và mask đều sắc nét, sát vật, xứng đáng giữ lại cả 3 nhãn.
- Cần cải thiện kịch bản: Giảm tần suất lặp lại cùng một đoạn đường trên Town03 (phân bổ đều các spawn point), kiểm tra khoảng cách an toàn giữa xe buýt với vỉa hè/cây cối, và thêm kịch bản người đi bộ bị che một phần từ sau đầu hoặc đuôi xe buýt.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Khu vực quảng trường lát gạch có các chậu hoa lớn bên phải; xe buýt đặt rất gần camera (`713×316 px`, gần hơn mức `10–12 m` của S-01) khiến bánh trước leo sát/cắt vào mép vỉa hè và đầu xe đâm trực tiếp vào bồn hoa trên quảng trường — rất thiếu thực tế. Phía xa bên phải chỉ là ki-ốt đỏ tĩnh, không có xe khác chạy tự do; trời không thấy mưa rơi.
- Nhận xét nhãn: Ngoài `bus #1` (`713×316 px`, `vis = 0.99`) và `person #3` (`46×156 px`, `vis = 1.00`) ôm sát tốt, xuất hiện nhãn rác nghiêm trọng là `car #4` (`77×5 px`, `385 px²`, `55 pixel`, `vis = 0.01`) chỉ là một vệt xanh cực mỏng cao 5 pixel lấp ló dưới gầm xe buýt (nhân nhãn bằng mắt gần như không thể nhận ra là ô tô). Cần **lọc bỏ `car #4`** ngay khi xuất tập huấn luyện.
- Cần cải thiện kịch bản: Ràng buộc khoảng cách camera–xe buýt chặt trong khoảng `10–14 m` và cấm spawn xe buýt cắt lên vỉa hè/bồn hoa; đồng thời áp dụng bộ lọc nhãn `min_visible >= 0.15–0.20` và `min_area >= 400 px²` (hoặc cạnh tối thiểu `>= 15–20 px`) để loại bỏ hộp rác dưới gầm xe.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường khu nhà dân tối (`mean RGB ≈ 72`), mặt đường phản chiếu ánh đèn nhưng vẫn không có hạt mưa hay sương mù rõ rệt. Đầu xe buýt cắm thẳng sát hàng rào tôn/sắt trước nhà dân bên phải (không thể lưu thông theo hướng đó), đuôi xe nằm chắn ngang qua cả vạch đứt. Chỉ có đúng `person #3` bước sang phải gần bánh trước xe buýt, đường vắng hoàn toàn không có xe phụ nào hiển thị.
- Nhận xét nhãn: Chỉ có 2/12 đối tượng nhìn thấy (`bus #1` `628×255 px`, `vis = 0.98`; `person #3` `44×138 px`, `vis = 1.00`), 10 đối tượng còn lại `vis = 0`. Box và mask của 2 vật thể chính rất chuẩn, không thiếu nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt tuân theo hướng làn đường hợp lệ (ví dụ đang rẽ ở ngã ba/ngã tư hoặc đỗ dọc lề đường), không đặt vuông góc đâm vào tường nhà dân; tăng số lượng người/xe xuất hiện trong trường nhìn camera (FOV 90°).

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đoạn đường cạnh tòa nhà gạch đỏ bên phải và dải phân cách vỉa hè bên trái; xe buýt đè bánh sau lên mép vỉa hè trái, đầu xe hướng thẳng vào mặt tường tòa nhà bên phải. Đạt hơn đa số ảnh khác ở điểm có 2 xe con xuất hiện: `car #12` chạy làn ngược chiều bên trái và ánh đèn hậu của `car #7` hắt xuống mặt đường dưới gầm xe buýt. Tuy nhiên mưa 42 vẫn chỉ thể hiện qua độ bóng mặt đường, chưa thấy hạt mưa.
- Nhận xét nhãn: Có 4/14 đối tượng nhìn thấy. `bus #1` (`554×228 px`, `vis = 0.99`), `person #3` (`38×119 px`, `vis = 1.00`) và `car #12` (`207×71 px`, `vis = 0.94`, bị cắt một phần mũi bên mép trái ảnh nhưng nhìn rất rõ) đều sạch và nên **giữ lại**. Riêng `car #7` (`82×18 px`, `vis = 0.18`) chỉ lộ dải cản/gầm cao 18 pixel dưới bụng xe buýt, thiếu đặc trưng hình dạng ô tô — nên **lọc bỏ** (hoặc chuyển vào diện ignore/review) để tránh làm nhiễu detector.
- Cần cải thiện kịch bản: Khi đặt xe phụ phía sau xe buýt, dịch ngang xe phụ lệch khỏi thân xe buýt sao cho lộ ít nhất `30–50%` thân xe thay vì chỉ thò khe gầm `18 px`; chỉnh vị trí xe buýt không đâm vào tường tòa nhà.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Sai hoàn toàn bối cảnh kịch bản S-01** — cảnh nằm bên trong **đường hầm bê tông** có tường gạch men trắng và đèn trần chiếu sáng (`mean RGB ≈ 98`). Xe buýt nằm xoay ngang 90° bít kín toàn bộ lòng hầm, đầu xe dí sát tường gạch bên phải (đèn pha rọi thẳng vào tường), đuôi xe ép sát trụ bê tông bên trái; vô lý hơn nữa là mặt đường trong hầm vẫn có vũng nước mưa bóng loáng như ngoài trời! `person #3` đi bộ ngang trong hầm cao tốc trước xe buýt, hoàn toàn phi thực tế.
- Nhận xét nhãn: Có 3/21 đối tượng hiển thị. `bus #1` (`606×260 px`, `vis = 0.99`) và `person #3` (`49×138 px`, `vis = 1.00`) bám sát biên. Tuy nhiên `car #2` (`38×9 px`, `342 px²`, `vis = 0.03`) chỉ là vệt nhỏ cao 9 pixel dưới gầm đuôi xe, mắt thường không nhận diện được ô tô — **bắt buộc lọc bỏ `car #2`** (và cân nhắc loại cả frame vì bối cảnh hầm vô lý).
- Cần cải thiện kịch bản: Loại trừ các waypoint nằm trong hầm (`tunnel`) khỏi danh sách điểm sinh kịch bản S-01; tách riêng hiệu ứng mặt đường ướt cho khu vực ngoài trời, không để vũng nước mưa trong hầm; lọc nhãn có `vis < 0.15`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đoạn đường sáng nhất nhì lô (`mean RGB ≈ 100`) trước tòa nhà trắng gắn nhiều cục nóng điều hòa bên phải, nhìn không ra cảm giác chập tối mưa gió (`sun -8°`, mưa 42). Mũi xe buýt leo thẳng lên vỉa hè, chĩa sát vào mặt tường cửa sổ tầng trệt của tòa nhà. Không có xe cộ nào khác ngoài `bus #1` và vẫn đúng 1 nhân vật `person #3` đi ngang trước bánh trước.
- Nhận xét nhãn: Chỉ có 2/8 đối tượng hiển thị: `bus #1` (`614×275 px`, `vis = 0.99`) và `person #3` (`43×133 px`, `vis = 1.00`). Box và mask rất sát, sạch, không bị thiếu nhãn.
- Cần cải thiện kịch bản: Giảm cường độ đèn đường / ambient light để phản ánh đúng bầu không khí chập tối `-8°` và thêm hạt mưa rơi; kiểm tra giới hạn lòng đường để xe buýt không leo vỉa hè đâm vào mặt tiền nhà; bổ sung thêm xe cộ và người đi bộ đa dạng.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc đường cong khu dân cư tối hơn (`mean RGB ≈ 68`), nhưng lộ rõ lỗi đồ họa CARLA: mặt đường góc dưới trái có các mảng đa giác sáng-tối gấp khúc rất giả (texture/normal seam). Đầu xe buýt chui hẳn ra ngoài lòng đường đè lên thảm cỏ ven đường sát ngôi nhà gỗ bên phải. Vẫn chỉ có `person #3` đi gần bánh sau, thiếu xe con phía trước và giao thông nền.
- Nhận xét nhãn: Chỉ 2/5 đối tượng hiển thị (`bus #1` `604×255 px`, `vis = 0.98`; `person #3` `45×129 px`, `vis = 1.00`), 3 đối tượng còn lại `vis = 0`. Box và mask bám sát phần nhìn thấy, không có nhãn rác hay thiếu nhãn.
- Cần cải thiện kịch bản: Cấm spawn xe buýt vượt ra ngoài lề đường lên bãi cỏ, tránh các đoạn cua có lỗi ghép mesh mặt đường trên Town03, và thêm 1–2 xe đang ôm cua phía sau/bên cạnh để tăng độ thật của cảnh giao thông.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường thẳng có hàng tường gạch đỏ và cây trụi lá bên phải; mặt đường phía dưới lộ rõ các ô vuông sáng tối lặp đều kiểu bàn cờ (tiled puddle artifact của CARLA), không có vệt mưa rơi hay sương mù rõ. Mũi xe buýt tiến sát mép cỏ và tường gạch bên phải; chỉ có `person #3` đi qua giữa thân xe, toàn cảnh gần như không có giao thông (tổng cả `objects.json` chỉ có 3 đối tượng).
- Nhận xét nhãn: Có 2/3 đối tượng hiển thị là `bus #1` (`544×239 px`, `vis = 0.99`) và `person #3` (`38×115 px`, `vis = 1.00`), 1 đối tượng bị ẩn. Nhãn box và mask chuẩn xác, không bị sót vật thể.
- Cần cải thiện kịch bản: Điều chỉnh tham số `wetness` / `puddle` hoặc đổi bản đồ có shader mặt đường tự nhiên hơn (Town10HD), tăng mật độ spawn xe/người trong bán kính `50 m` quanh ego-vehicle thay vì rải quá loãng toàn bản đồ khiến frame chỉ có đúng 2 vật thể.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Khu chung cư nhiều ban công bên phải, ảnh khá sáng (`mean RGB ≈ 100`), gần như không có cảm giác mưa đêm. Xe buýt nằm rất gần camera (`680×302 px`, chắn hầu hết chiều ngang ảnh, sát lề trái) đè lên vạch vàng đôi, mũi xe hướng thẳng vào lối ra vào tầng hầm chung cư bên phải. `person #3` đi sát phía bánh sau bên trái (`x = 242`), không có người thứ hai hay xe nào khác lọt khung hình dù có tới 34 vật thể ẩn phía sau/ngoài khung.
- Nhận xét nhãn: 2/36 đối tượng hiển thị (`bus #1` `680×302 px`, `vis = 0.98`; `person #3` `52×146 px`, `vis = 1.00`), 34 đối tượng `vis = 0`. Box và mask ôm sát đối tượng, không lỗi nhãn.
- Cần cải thiện kịch bản: Đa dạng hóa khoảng cách và góc nhìn xe buýt (không đặt quá gần làm che kín 100% hậu cảnh khiến 34 vật thể phía sau đều vô dụng), bổ sung hiệu ứng mưa và ánh sáng đêm chân thực hơn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bối cảnh lặp lại tuyến đường tường bê tông bên phải giống ảnh 02 và 04 (`mean RGB ≈ 72`). Mũi xe buýt cắm thẳng sát vào tường bê tông, đèn pha chiếu thành vệt sáng tròn rất gắt lên bề mặt tường — thể hiện rõ lỗi đặt xe bất hợp lý. Phía sau đuôi xe buýt bên trái có một góc xe con (`car #17`) đang ló ra, cùng một khe gầm xe (`car #2`) phía dưới đuôi xe buýt; vẫn chỉ có `person #3` đi trước thân xe, không thấy mưa rơi.
- Nhận xét nhãn: Có 4/28 đối tượng hiển thị. `bus #1` (`533×216 px`, `vis = 0.99`) và `person #3` (`36×113 px`, `vis = 1.00`) chuẩn xác. **`car #2` (`80×6 px`, `vis = 0.03`)** chỉ là dải mảnh 6 pixel dưới gầm đuôi xe buýt — **cần lọc bỏ** vì không thể nhận dạng. Riêng **`car #17` (`23×29 px`, `667 px²`, `vis = 0.27`)** lộ góc đầu xe và đèn pha phía sau đuôi xe buýt: kích thước nhỏ và bị che 73%, có thể giữ làm ca khó bị che khuất (`occluded = 1`) nếu ngưỡng `min_visible <= 0.25`, hoặc lọc nếu bài toán yêu cầu box lớn hơn.
- Cần cải thiện kịch bản: Bỏ điểm spawn sát tường chắn bê tông lặp lại nhiều lần, xoay xe buýt song song hoặc chếch làn đường để xe phía sau (`car #17`) và người đi bộ có tình huống tương tác tự nhiên hơn; lọc tự động các box có chiều cao `< 15 px` hoặc `vis < 0.15`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: **Trùng lặp bối cảnh rất cao với ảnh 04** (cùng khúc đường có tường bê tông, cùng cột đèn bên trái và cùng một xe con ở làn bên phải `car #14`), chỉ hơi lệch góc đặt xe buýt và vị trí `person #3`. Đuôi xe buýt vẫn leo lên vỉa hè trái, đầu xe chắn ngang ngay trước đường chạy của `car #14`; không có vệt mưa hay sương mù rõ rệt.
- Nhận xét nhãn: 3/33 đối tượng hiển thị: `bus #1` (`615×263 px`, `vis = 0.99`), `person #3` (`48×140 px`, `vis = 1.00`), và `car #14` (`181×59 px`, `vis = 0.97`, hơi chạm mép phải ảnh). Cả 3 nhãn đều rõ, box/mask ôm sát tốt, nên giữ cả 3.
- Cần cải thiện kịch bản: Loại bỏ các frame trùng lặp điểm lấy mẫu trên bản đồ (đặt khoảng cách tối thiểu giữa các vị trí chụp `>= 50 m` hoặc đổi map khác) để tránh overfitting bối cảnh tường bê tông; điều chỉnh tư thế và trang phục người đi bộ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: **Lần thứ 5 lặp lại tuyến đường tường bê tông bên phải** (cùng khu vực với ảnh 02, 04, 13, 14). Đuôi xe buýt leo lên vỉa hè trái và áp sát cột đèn chiếu sáng, đầu xe buýt hướng vào tường bê tông chỉ cách vài chục cm. Dù `objects.json` ghi nhận tới 43 đối tượng xung quanh nhưng có tới 41 đối tượng bị che khuất hoàn toàn, khiến khung hình trống trơn ngoài `bus #1` và `person #3` bước sát mũi xe.
- Nhận xét nhãn: Chỉ 2/43 đối tượng hiển thị (`bus #1` `564×230 px`, `vis = 0.98`; `person #3` `38×122 px`, `vis = 1.00`), 41 đối tượng `vis = 0`. Hai nhãn nhìn thấy có box và mask chính xác, không sót vật thể.
- Cần cải thiện kịch bản: Rà soát logic lấy mẫu ngẫu nhiên trên Town03 vì đang bị cụm quá dày quanh đoạn đường tường bê tông; không spawn xe buýt đè vỉa hè; dịch vị trí người đi bộ để có thêm frame người đang ló dần ra từ sau mũi xe buýt (`vis` khoảng `0.4–0.7`).

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đoạn đường hai làn có vỉa hè, ghế đá và thùng rác nghiêng bên phải; sáng đều (`mean RGB ≈ 93`), thiếu hiệu ứng mưa rơi. Đây là **1 trong 2 ảnh hiếm hoi của lô có thêm người đi bộ thứ hai** (`person #7`, phụ nữ mặc áo sát nách đứng trên vỉa hè bên phải) bên cạnh `person #3`. Tuy nhiên đầu xe buýt vẫn nằm ngang chắn hết đường và chĩa thẳng sát mặt `person #7` trên vỉa hè rất phi lý; vẫn không có xe con nào và cả hai người đều lộ 100%, không có ca người khuất sau xe buýt.
- Nhận xét nhãn: 3/7 đối tượng nhìn thấy: `bus #1` (`629×271 px`, `vis = 0.98`), `person #3` (`48×145 px`, `vis = 1.00`), `person #7` (`53×187 px`, `vis = 1.00`). Box và mask ôm sát cả 3 đối tượng, tách tốt hai người đứng gần nhau, nên giữ toàn bộ.
- Cần cải thiện kịch bản: Giữ hướng đa dạng người đi bộ như ảnh này nhưng tăng thêm nhiều dáng người/lứa tuổi (trẻ em, người cầm ô), đồng thời để ít nhất một người xuất hiện ở trạng thái bị đầu/đuôi xe buýt che một phần thay vì cả hai đều lộ hoàn toàn; xoay xe buýt dọc làn đường thay vì đâm thẳng vào người trên vỉa hè.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường có tường gạch đỏ bên phải (giống phong cách cảnh 11) và cầu sắt phía xa bên trái; mặt đường lộ rõ các mảng lưới vuông giả lập vũng nước. Xe buýt đặt khá gần (`656×298 px`), đè ngang cả hai chiều đường, mũi xe dí sát mép tường gạch; chỉ có duy nhất `person #3` đi gần bánh sau bên trái, không có xe cộ nào khác (chỉ 3 đối tượng trong toàn `objects.json`).
- Nhận xét nhãn: 2/3 đối tượng nhìn thấy (`bus #1` `656×298 px`, `vis = 0.98`; `person #3` `53×148 px`, `vis = 1.00`). Box và mask khớp tốt, không thiếu nhãn hay nhãn rác.
- Cần cải thiện kịch bản: Tăng mật độ xe/người cục bộ gần ego-vehicle, điều chỉnh hướng xe buýt hợp lý theo chiều giao thông, và thêm vệt mưa/giọt nước để đạt đúng yêu cầu mưa 42 của S-01.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có vạch mũi tên rẽ trái và hàng rào gỗ trắng + bụi cây bên phải. Xe buýt đặt quá gần camera (`726×292 px` — lớn nhất toàn lô, chắc chắn gần hơn `10 m`), chắn kín gần như toàn bộ khung hình, mũi xe đâm thẳng vào hàng rào gỗ trắng bên phải, đuôi xe trèo lên vỉa hè trái. Không có xe khác hiển thị (26 đối tượng đều bị ẩn), mưa không thấy hạt rơi.
- Nhận xét nhãn: 2/28 đối tượng nhìn thấy (`bus #1` `726×292 px`, `vis = 0.99`; `person #3` `52×163 px`, `vis = 1.00`). Box và mask chính xác, sạch.
- Cần cải thiện kịch bản: Giữ đúng khoảng cách xe buýt `10–14 m` (hoặc ngẫu nhiên rộng hơn `10–25 m` để model học được nhiều tỷ lệ kích thước), tránh để xe buýt chiếm kín khung hình gây che mất toàn bộ giao thông phía sau; cấm đặt mũi xe đâm vào hàng rào.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có đèn đỏ hai bên và dãy nhà gạch cổ điển bên trái, độ tối vừa phải (`mean RGB ≈ 71`) tạo cảm giác chập tối tốt hơn nhiều ảnh khác. Đây là một trong số rất ít ảnh mà việc xe buýt đi ngang qua ngã tư trông hợp lý về mặt không gian (không đâm vào tường, cây hay vỉa hè). Tuy nhiên ngã tư lớn nhưng trống trơn không có xe nào khác, không thấy vệt mưa rơi, và `person #3` đi ngang hơi nghiêng người hẹp (`27×126 px`).
- Nhận xét nhãn: 2/6 đối tượng nhìn thấy (`bus #1` `582×237 px`, `vis = 0.99`; `person #3` `27×126 px`, `vis = 1.00`). Box và mask rất sát, sạch, nên giữ ảnh này làm mẫu chuẩn về bố cục không gian ngã tư.
- Cần cải thiện kịch bản: Ưu tiên các vị trí ngã tư rộng như cảnh này cho kịch bản xe buýt băng ngang, đồng thời thêm xe dừng chờ đèn đỏ ở hai nhánh cắt ngang, thêm người thứ hai ló ra từ sau mũi xe buýt, và bổ sung hiệu ứng mưa rơi thực tế.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường chạy ngay dưới gầm cầu vượt bê tông. Xảy ra lỗi bố trí/va chạm nặng: mũi xe buýt tiến sát và gương chiếu hậu phải chạm/xuyên trực tiếp vào trụ cột bê tông lớn bên phải, còn bánh sau đè ngang vạch vàng đôi. Ánh sáng gầm cầu hơi phẳng (`mean RGB ≈ 88`), không thấy mưa rơi và hoàn toàn vắng xe cộ khác.
- Nhận xét nhãn: 2/16 đối tượng nhìn thấy (`bus #1` `594×258 px`, `vis = 0.99`; `person #3` `41×128 px`, `vis = 1.00`), 14 đối tượng ẩn. Nhãn box và mask khớp chính xác phần nhìn thấy, nhưng ảnh bị lỗi gương xe chạm trụ cầu nên chất lượng hình học kém.
- Cần cải thiện kịch bản: Thêm bước kiểm tra khoảng trống (clearance check) với trụ cầu, cột đèn và công trình tĩnh trước khi đặt xe buýt; giảm ánh sáng đều dưới gầm cầu để tăng độ tương phản ban đêm và bổ sung các xe đang lưu thông cùng chiều/ngược chiều.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư bên dưới cầu vượt sắt, có đèn giao thông phía sau và vạch kẻ đường rõ nét — bố cục giao thông tự nhiên hơn đa số ảnh còn lại. Có xe con bật đèn pha (`car #4`) đang chạy tới phía sau đuôi xe buýt bên trái, tạo tình huống giao thông thực tế tốt; tuy nhiên vẫn không thấy hạt mưa rơi và `person #3` vẫn là mẫu nhân vật cũ không bị che khuất.
- Nhận xét nhãn: Có 4/5 đối tượng hiển thị. `bus #1` (`687×271 px`, `vis = 0.98`), `person #3` (`54×154 px`, `vis = 1.00`) và `car #4` (`129×77 px`, `vis = 0.58`, bị đuôi xe buýt che khoảng 42% thân sau nhưng vẫn rất rõ) đều là nhãn giá trị cao, **nên giữ**. Ngược lại, **`car #2` (`6×2 px`, `12 px²`, `9 pixel`, `vis = 0.00`)** nằm ngay cạnh bánh sau xe buýt chỉ là một chấm xanh vô hình — **lỗi nhãn rác nghiêm trọng, bắt buộc lọc bỏ**.
- Cần cải thiện kịch bản: Giữ kiểu bố cục ngã tư có xe bật đèn pha lộ một phần như `car #4`, bổ sung thêm người đi bộ bị che một phần; bắt buộc cài bộ lọc hậu kỳ loại bỏ mọi nhãn có `area < 400 px²` hoặc `vis < 0.15` để xóa sạch các điểm rác như `car #2`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: **Lặp lại lỗi bối cảnh trong đường hầm giống ảnh 08** (`mean RGB ≈ 68`). Xe buýt nằm chắn ngang cả lòng hầm 2 làn, mũi xe áp sát tường gạch trắng bên phải, còn phần đuôi xe bên trái bị cột trụ bê tông to chắn một phần (thực tế xe buýt không thể quay ngang trong hầm hẹp như vậy). Mặt đường trong hầm vẫn ướt loang lổ một cách vô lý; `person #3` đi bộ ngang trong hầm cao tốc.
- Nhận xét nhãn: 2/21 đối tượng hiển thị: `bus #1` (`552×249 px`, `vis = 0.86`, bị trụ hầm che mất góc đuôi bên trái) và `person #3` (`44×137 px`, `vis = 1.00`). Box và mask cắt đúng phần nhìn thấy sau trụ hầm, không thiếu nhãn, nhưng cả frame không phù hợp kịch bản ngoài trời đêm mưa S-01.
- Cần cải thiện kịch bản: Lọc bỏ hoàn toàn các waypoint nằm trong hầm của bản đồ Town03 khi sinh kịch bản S-01, chỉ chọn các tuyến đường phố ngoài trời có vạch sang đường hoặc trạm dừng xe buýt.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh **sáng nhất toàn lô** (`mean RGB ≈ 110`) do đèn dưới gầm cầu vượt sắt rọi trực tiếp, làm mất hẳn bối cảnh chập tối `-8°` và mưa 42 của S-01 (nhìn như chụp ban ngày dưới mái che). Xe buýt đặt gần (`683×282 px`), bánh trước leo hẳn lên vỉa hè bên phải và đầu xe đâm sát cửa kính tòa nhà; đường hoàn toàn vắng xe cộ khác (chỉ 3 đối tượng trong `objects.json`).
- Nhận xét nhãn: 2/3 đối tượng hiển thị (`bus #1` `683×282 px`, `vis = 0.98`; `person #3` `49×153 px`, `vis = 1.00`). Box và mask ôm sát phần nhìn thấy; bóng tài xế mờ bên trong khoang lái không được gán nhãn `person` là hợp lý với bài toán nhận diện người đi bộ ngoài đường.
- Cần cải thiện kịch bản: Giảm độ sáng đèn dưới gầm cầu / tăng độ tối môi trường cho đúng kịch bản đêm, kiểm tra lề đường để xe buýt không leo vỉa hè sát mặt kính nhà, và tăng mật độ phương tiện xung quanh.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Lỗi nghiêm trọng nhất toàn lô!** Không chỉ nằm sai bối cảnh bên trong đường hầm tối (`mean RGB ≈ 49`), mà một **trụ bê tông khổng lồ của hầm còn đâm xuyên cắt đôi thân xe buýt** — nửa đuôi xe lòi bên trái trụ, nửa đầu xe lòi bên phải trụ! Đồng thời `person #3` đi ngay sát trước mặt trụ bê tông tối màu giữa lòng hầm. Đây là ca hỏng vật lý hoàn toàn (catastrophic clipping).
- Nhận xét nhãn: 2/3 đối tượng hiển thị: `bus #1` (`628×274 px`, `vis = 0.66`) bị chia làm hai mảnh mask tách rời nhưng gộp trong 1 bounding box khổng lồ chứa cả cột bê tông ở giữa; `person #3` (`53×150 px`, `vis = 1.00`). Dù mask theo đúng hình kết xuất, **phải loại bỏ toàn bộ ảnh này** khỏi tập train vì mẫu xe bị trụ đâm xuyên làm hỏng đặc trưng học của model.
- Cần cải thiện kịch bản: Cấm tuyệt đối việc spawn trong đường hầm và bắt buộc bật kiểm tra va chạm (bounding-box collision / overlap check với static geometry) cho mọi actor khi đặt cảnh trong CARLA.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Một trong số rất ít ảnh thể hiện đúng tinh thần **đêm tối tại vạch sang đường** (`mean RGB ≈ 40`), có vạch ngựa vằn rõ, `person #3` đi bộ ngay trên vạch sang đường phía trước xe buýt, và một xe con màu đỏ bật đèn pha (`car #6`) đang ló ra từ phía trước mũi xe buýt. Bố cục này sát kịch bản S-01 nhất trong cả lô, dù vẫn thiếu hạt mưa rơi rõ rệt và xe buýt vẫn hơi ngang đường.
- Nhận xét nhãn: 4/17 đối tượng hiển thị. `bus #1` (`547×248 px`, `vis = 0.99`), `person #3` (`33×117 px`, `vis = 1.00`), và `car #6` (`57×36 px`, `vis = 0.46`, lộ nửa đầu xe kèm đèn pha rất rõ) đều là nhãn chất lượng cao, **nên giữ**. Tuy nhiên ngay cạnh bánh sau xe buýt có **`car #2` (`3×3 px`, `9 px²`, `7 pixel`, `vis = 0.00`)** — chỉ là một điểm ảnh vô hình hoàn toàn, **bắt buộc lọc bỏ `car #2`**.
- Cần cải thiện kịch bản: Nhân rộng kiểu bối cảnh ngã tư có vạch sang đường và độ tối tự nhiên như ảnh này sang các tuyến phố khác, thêm hiệu ứng mưa rơi & người đi bộ thứ hai khuất một phần sau đầu xe buýt; bật bộ lọc diện tích + visibility để xóa sạch hộp 3×3 px như `car #2`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đoạn đường dưới gầm cầu vượt sắt khá sáng (`mean RGB ≈ 95`), mặt đường có vết gấp texture nhẹ ở vạch vàng đôi, không thấy mưa rơi. Bánh trước xe buýt leo lên vỉa hè bên phải và mũi xe tiến sát góc nhà gạch (đầu xe bị vướng tường). Phía xa sâu bên trái dưới gầm cầu có một xe nhỏ chạy tới (`car #4`).
- Nhận xét nhãn: 3/7 đối tượng nhìn thấy. `bus #1` (`654×279 px`, `vis = 0.99`) và `person #3` (`48×146 px`, `vis = 1.00`) chuẩn xác. Đáng chú ý là **`car #4` (`9×4 px`, `36 px²`, `27 pixel`, `vis = 1.00`)**: mặc dù `visibility = 1.00` (không bị che), kích thước hộp chỉ `9×4 px` — quá nhỏ, chỉ là một chấm mờ ở rất xa, không thể học đặc trưng ô tô. **Cần lọc bỏ `car #4`** theo ngưỡng kích thước tối thiểu (`min_area`), chứng minh chỉ lọc theo `visibility` là chưa đủ.
- Cần cải thiện kịch bản: Kết hợp đồng thời 2 ngưỡng lọc khi xuất nhãn (`min_area >= 400 px²` hoặc `min(w, h) >= 16–20 px` VÀ `min_visible >= 0.15–0.20`); tránh spawn xe buýt leo vỉa hè sát nhà dưới gầm cầu; giảm độ sáng môi trường về đúng chập tối.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh **tối nhất toàn lô** (`mean RGB ≈ 31`), đặt tại đoạn đường dốc lối ra/vào hầm bị kẹp giữa hai bức tường chắn cao ở cả hai bên. Bố trí phi thực tế nghiêm trọng: phần đuôi xe buýt bị bức tường đen bên trái che khuất/cắt mất một khúc, còn đầu xe dí sát tường bê tông bên phải, bít chặt đường dốc hẹp; `person #3` đi ngay sát bức tường tối bên trái (`29×131 px`). Không có xe khác hay vệt mưa rõ.
- Nhận xét nhãn: 2/14 đối tượng hiển thị: `bus #1` (`492×243 px`, `vis = 0.80` do tường trái che mất phần đuôi xe) và `person #3` (`29×131 px`, `vis = 1.00`). Box và mask bám đúng phần hiển thị trên ảnh, không thiếu nhãn, nhưng bối cảnh bít kín lối dốc hầm không phù hợp cho kịch bản đường phố S-01.
- Cần cải thiện kịch bản: Loại bỏ các đoạn đường dốc dẫn hầm (ramp) hẹp có tường chắn hai bên khỏi tập điểm sinh; đặt ngưỡng chiều rộng lòng đường tối thiểu đủ lớn hơn chiều dài xe buýt cộng khoảng lùi an toàn.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ngã tư đô thị gần tòa nhà văn phòng kính sáng đèn (`mean RGB ≈ 94`), không thấy mưa rơi rõ rệt. Đây là **ảnh thứ 2 và cũng là ảnh cuối cùng trong 30 ảnh có người đi bộ thứ hai**: ngoài `person #3` đi ngay trước mũi xe buýt, có thêm `person #29` (mặc áo sơ mi kẻ đứng trên vỉa hè bên phải). Không gian phía trước xe buýt thoáng hơn nhờ là nút giao, tuy nhiên vẫn không có ô tô nào khác lọt khung hình dù có 35 đối tượng ẩn.
- Nhận xét nhãn: 3/38 đối tượng hiển thị: `bus #1` (`670×274 px`, `vis = 0.98`), `person #3` (`53×152 px`, `vis = 1.00`), và `person #29` (`40×92 px`, `vis = 1.00`, nhãn chữ overlay hơi sát mép phải nhưng box và mask rất chuẩn). Cả 3 nhãn đều sạch và nên giữ.
- Cần cải thiện kịch bản: Tăng xác suất có nhiều người đi bộ đồng thời trong khung hình (2–5 người, có trẻ em và người bị che khuất một phần sau xe buýt) thay vì 28/30 ảnh chỉ có 1 người; bổ sung thêm ô tô di chuyển ở các làn bên cạnh và hiệu ứng mưa đêm rõ hơn.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Khu vực nút giao có cột đèn tín hiệu trắng ở mép phải, mặt đường bóng ướt nhưng không thấy vệt mưa rơi hay sương 12. Đầu xe buýt nằm chắn ngang nút giao và gương chiếu hậu phải chạm sát/dính vào thân cột đèn tín hiệu trắng bên phải. Vẫn chỉ có duy nhất `person #3` đi ở giữa thân xe, đường hoàn toàn vắng xe cộ khác (10 đối tượng ẩn phía sau).
- Nhận xét nhãn: 2/12 đối tượng hiển thị (`bus #1` `598×245 px`, `vis = 0.98`; `person #3` `40×131 px`, `vis = 1.00`). Box và mask ôm sát chính xác, không sót nhãn.
- Cần cải thiện kịch bản: Kiểm tra va chạm cả phần gương chiếu hậu với cột đèn/biển báo ven đường; đặt xe buýt ở góc chạy hợp lý qua ngã tư và thêm 2–4 xe chạy tự do trong trường nhìn của camera.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: **Lần thứ 6 lặp lại đoạn đường tường bê tông bên phải** (trùng bối cảnh với ảnh 02, 04, 13, 14, 15). Mũi xe buýt chĩa sát vào tường bê tông, đèn pha chiếu thành quầng sáng trắng lớn gắt trên tường, gương chiếu hậu gần chạm tường. Không thấy hạt mưa rơi, chỉ thấy `person #3` đi gần bánh trước xe buýt, và lộ lấp ló một phần gầm ô tô phía sau dưới đuôi xe buýt (`car #2`).
- Nhận xét nhãn: 3/37 đối tượng hiển thị. `bus #1` (`539×226 px`, `vis = 0.98`) và `person #3` (`38×117 px`, `vis = 1.00`) chính xác. Riêng **`car #2` (`81×11 px`, `891 px²`, `428 pixel`, `vis = 0.09`)** chỉ là dải rất mỏng cao 11 pixel dưới gầm đuôi xe, bị che tới 91% — **cần lọc bỏ `car #2`** để tránh tạo nhãn nhiễu cho detector.
- Cần cải thiện kịch bản: Chấm dứt việc lấy mẫu lặp tại đoạn đường tường bê tông; bật kiểm tra khoảng cách tới vật cản tĩnh phía trước mũi xe buýt; áp dụng bộ lọc nhãn tự động loại bỏ các box có `vis < 0.15–0.20` hoặc chiều cao `< 16 px`.

## Tổng kết cả lô

- **3 vấn đề lặp lại nhiều nhất:**
  1. **Vị trí đặt xe buýt phi vật lý & lặp bối cảnh nặng:** Xe buýt luôn bị đặt xoay ngang `~90°` bất kể địa hình, dẫn đến hàng loạt lỗi nghiêm trọng: đâm xuyên cây xanh (`097fbf54.png`), trụ hầm cắt đôi thân xe (`ba18d40f.png`), nằm ngang bít kín đường hầm có mặt đường ướt vô lý (`40394169.png`, `aa16401a.png`, `dc597ecd.png`), leo vỉa hè đâm vào bồn hoa/tường nhà/cột cầu/cột đèn (trên 15/30 ảnh). Đồng thời bối cảnh bị lặp cục bộ (riêng đoạn tường bê tông lặp tới **6/30 ảnh**: 02, 04, 13, 14, 15, 30) và **30/30 ảnh** dùng duy nhất một mẫu xe buýt CARLA trắng sọc xanh.
  2. **Thiếu trầm trọng sự đa dạng chủ thể, sai lệch mật độ & thiếu ca che khuất người đi bộ so với S-01:** Toàn bộ **30/30 ảnh** chỉ dùng đúng một mẫu nhân vật `person #3` (bộ đồ màu be, cùng kiểu bước), **28/30 ảnh** chỉ thấy đúng 1 người đi bộ (chỉ ảnh 16 và 28 có thêm 1 người nữa), và **0/30 ảnh** thực sự có người đi bộ bị che khuất một phần phía sau xe buýt như S-01 yêu cầu (mọi `person` hiển thị đều có `vis = 1.00`). Dù kịch bản ghi tối đa 40 xe / 20 người, trên thực tế **457/533 đối tượng (85,7%)** trong `objects.json` có `visibility = 0.0`, khiến **22/30 ảnh** hoàn toàn không thấy thêm chiếc ô tô nào ngoài xe buýt; hiệu ứng mưa `42` và sương `12` cũng không thấy vệt mưa rơi hay giọt nước trên kính, nhiều ảnh quá sáng (`mean RGB` tới `100–110`).
  3. **Nhiễu nhãn tự động do thiếu ngưỡng lọc `visibility` và diện tích (`min_area`):** Trong 14 nhãn `car` hiển thị, có tới **8/14 nhãn (57%)** là nhãn rác cần lọc — gồm **7 ca bị che gần như hoàn toàn** dưới gầm xe buýt (`vis` từ `0.00` đến `0.18`, mỏng `2–18 px` như `car #2` `3×3 px` ở ảnh 25 hay `6×2 px` ở ảnh 21) và **1 ca ở quá xa** (`car #4` `9×4 px` ở ảnh 26 dù `vis = 1.00`). Nếu đưa thẳng nhãn mô phỏng thô vào huấn luyện mà không lọc cả `min_visible` lẫn `min_area`, detector sẽ bị phạt nhầm và học nhiễu.

- **Tình huống còn thiếu:**
  - **Ca nguy hiểm cốt lõi chưa có:** Người đi bộ (đặc biệt là **trẻ em**, người chạy vội) đang **bước ló ra một nửa** từ sau đầu hoặc đuôi xe buýt đang đỗ (`visibility` trong khoảng `0.3–0.7`) — hiện toàn lô chỉ có người đi hoàn toàn lộ thiên (`vis = 1.00`) trước thân xe.
  - **Đa dạng tác nhân & bối cảnh Việt Nam (Domain Gap):** Thiếu hoàn toàn **xe máy và người lái xe hai bánh**, ngõ hẹp dân sinh, xe buýt/ô tô/tải đa dạng kiểu dáng – màu sắc, người mặc áo mưa/cầm ô, biển hiệu và kiến trúc đô thị Việt Nam.
  - **Điều kiện thời tiết & quang học khó:** Thiếu mưa lớn có vệt nước/giọt mưa bám kính lái, sương mù dày làm mờ tầm nhìn xa, ngược sáng đèn pha/mặt trời thấp, và mật độ giao thông giờ tan tầm đông đúc nhiều lớp che khuất chồng chéo.

- **Đề xuất kịch bản cho lần chạy sau:**
  - **Bản đồ & vị trí lấy mẫu:** Mở rộng sang nhiều bản đồ đô thị hơn (như `Town10HD`, `Town05`, kết hợp `Town03`), **loại trừ toàn bộ waypoint trong hầm (`tunnel`) và lối dốc hẹp**, áp khoảng cách tối thiểu `>= 50 m` giữa các điểm lấy mẫu để không lặp cảnh tường bê tông.
  - **Kiểm tra hình học & góc đặt xe buýt:** Bật `collision/clearance check` với tường, cây, trụ cầu, vỉa hè trước khi chụp; thay đổi góc đặt xe buýt theo tình huống thực tế (đỗ sát lề phải góc `0–15°` hoặc đang rẽ tại ngã tư rộng góc `30–60°`), thay đổi khoảng cách camera–xe buýt trong `10–22 m`, và đa dạng hóa nhiều loại xe buýt/xe khách khác nhau.
  - **Đa dạng người đi bộ & tạo đúng ca che khuất:** Lấy mẫu ngẫu nhiên nhiều `walker.pedestrian.*` (gồm cả trẻ em, người cao tuổi, trang phục tối/sáng màu), đặt kịch bản có người bước dần từ sau mũi/đuôi xe buýt để thu các frame có `visibility` trải đều `0.3–0.8`, đồng thời sinh thêm `3–8` xe/người trong bán kính `15–45 m` ngay trong FOV `90°` của camera.
  - **Thời tiết & ánh sáng chân thực hơn:** Giảm ánh sáng đèn môi trường ở khu vực quá sáng, thêm hạt mưa/hiệu ứng ướt kính lái hoặc tăng `precipitation` lên `60–80`, `fog_density` lên `25–40` (có thể ngẫu nhiên hóa theo nhiều kịch bản: chập tối `-8°`, đêm sâu `-20°`, sương mù sáng sớm `+5°`).
  - **Hậu kiểm lọc nhãn tự động (Export Filter):** Loại bỏ mọi đối tượng `vis = 0`, áp ngưỡng lọc tự động `min_visible >= 0.15` (hoặc `0.20`) kết hợp `min_area >= 400 px²` (và cạnh ngắn `>= 16 px`), đồng thời tự động gắn cờ/loại frame có vật thể bị cấu trúc tĩnh cắt đôi hoặc lỗi va chạm.
