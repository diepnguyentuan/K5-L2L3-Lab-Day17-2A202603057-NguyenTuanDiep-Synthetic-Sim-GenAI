# Ảnh sinh bằng AI

- **Model / công cụ:** Kết hợp 2 công cụ để tối ưu chất lượng bối cảnh Việt Nam và đa dạng hóa điều kiện ánh sáng/thời tiết:
  1. **Google Imagen / Gemini Image Generation** (15 ảnh: `g1_01`–`g1_05`, `g2_01`–`g2_02`, `g3_01`–`g3_03`, `g4_01`–`g4_02`, `g5_01`–`g5_03`, xuất 16:9 chuẩn hóa về `960×540` PNG).
  2. **Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`)** chạy trên **Google Colab (T4 GPU)** với `DPMSolverMultistepScheduler`, `steps = 30`, `guidance_scale = 7.5`, kích thước `768×432` PNG (tuân thủ giấy phép **CreativeML OpenRAIL-M**; sinh 14 ứng viên, lọc giữ 9 ảnh đạt chuẩn: `g2_03`–`g2_04`, `g3_04`–`g3_05`, `g4_03`–`g4_05`, `g5_04`–`g5_05`).

- **Prompt (ghi các prompt đã dùng):**
  - *Negative prompt chung cho đợt Stable Diffusion v1.5:* `cartoon, anime, painting, illustration, 3d render, blurry, distorted limbs, extra legs, warped car, watermark, text overlay, aerial view, top-down view`
  - **Nhóm G1 — Trẻ em xuất hiện từ sau xe buýt đang đỗ (5 ảnh: `g1_01.png`–`g1_05.png`):**
    1. `g1_01.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, Hanoi residential street, daytime overcast, a young Vietnamese schoolboy with a backpack stepping out from behind a parked yellow-and-red city bus on the right curb, a white sedan approaching in the opposite lane."*
    2. `g1_02.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, Vietnamese urban street near a school gate, sunny afternoon, a small girl in school uniform running out from behind a parked blue-and-white bus on the right side of the road, one motorbike rider and a silver car visible further ahead."*
    3. `g1_03.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, tree-lined street in Ho Chi Minh City, daytime, a child stepping out from behind the rear of a parked green city bus on the right, another pedestrian walking on the sidewalk, a black SUV parked on the left."*
    4. `g1_04.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, Vietnamese suburban road, late afternoon golden light, a boy in a red t-shirt emerging from behind a parked white tourist coach bus stopped at the curb, a grey hatchback car ahead and a person riding a scooter nearby."*
    5. `g1_05.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, wet cloudy afternoon on a Vietnamese city street, a child holding a yellow raincoat stepping out from behind a parked red-and-white public bus, an oncoming taxi car on the left lane."*
  - **Nhóm G2 — Đêm mưa, người băng qua đường (4 ảnh: `g2_01.png`–`g2_04.png`):**
    1. `g2_01.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, Hanoi street at night in heavy rain, bright reflections on wet asphalt, a pedestrian holding a dark umbrella crossing at a zebra crosswalk in front of the camera, a city bus and two cars with glowing headlights in the background."*
    2. `g2_02.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, Vietnamese urban avenue at night during a downpour, raindrops on windshield, a person in a bright yellow poncho crossing the wet road near a red city bus, a black sedan waiting nearby."*
    3. `g2_03.png` *(SD 1.5, seed `202601`)*: *"realistic car dashcam photo, Hanoi city street at night, heavy rain, wet asphalt reflections, pedestrian holding umbrella crossing zebra crosswalk, cars with glowing headlights"*
    4. `g2_04.png` *(SD 1.5, seed `202604`)*: *"realistic car dashcam photo, rainy night Vietnamese intersection, man crossing road in front of stopped blue bus, silver SUV in next lane, wet shiny road"*
  - **Nhóm G3 — Ngõ hẹp ban ngày, nhiều người và xe đỗ (5 ảnh: `g3_01.png`–`g3_05.png`):**
    1. `g3_01.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, narrow Vietnamese residential alley in Hanoi during daytime, a row of two parked white and silver sedans along the left side, two pedestrians walking ahead along the right edge, one person riding a scooter coming toward the camera."*
    2. `g3_02.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, narrow Ho Chi Minh City neighborhood lane in daylight, a parked black SUV and a small white delivery van squeezing the lane on the right, an elderly woman walking with groceries and a man stepping beside a parked car."*
    3. `g3_03.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, sunlit narrow Vietnamese market street in the morning, parked grey hatchback on the left, three pedestrians walking on both sides of the narrow paved road, a motorbike rider ahead."*
    4. `g3_04.png` *(SD 1.5, seed `202605`)*: *"realistic car dashcam photo, narrow Vietnamese residential alley in Hanoi daytime, white sedan parked along right side, woman and child walking on lane, narrow tube houses"*
    5. `g3_05.png` *(SD 1.5, seed `202606`)*: *"realistic car dashcam photo, tight Vietnamese neighborhood street daytime, parked red car and silver car along curb, two pedestrians walking ahead, overcast daylight"*
  - **Nhóm G4 — Sương mù hoặc ngược sáng (5 ảnh: `g4_01.png`–`g4_05.png`):**
    1. `g4_01.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, northern Vietnamese provincial road in dense white morning fog, low visibility, a yellow-and-white coach bus and a dark sedan ahead with taillights glowing through the mist, a pedestrian walking along the right roadside."*
    2. `g4_02.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, Hanoi suburban avenue in heavy thick fog at dawn, trees fading into mist, a blue city bus stopped ahead on the right, a silver car passing on the left, two people standing by the foggy roadside."*
    3. `g4_03.png` *(SD 1.5, seed `202608`)*: *"realistic car dashcam photo, Vietnamese city road in harsh low afternoon sun backlight glare directly facing camera, strong lens flare, silhouette of city bus and two cars ahead, pedestrian crossing"*
    4. `g4_04.png` *(SD 1.5, seed `202609`)*: *"realistic car dashcam photo, Vietnamese street at sunrise with blinding golden sun backlight glare reflecting off asphalt, large bus and white car ahead, pedestrian on right roadside"*
    5. `g4_05.png` *(SD 1.5, seed `202611`)*: *"realistic car dashcam photo, misty Vietnamese highway in dense white morning fog, low visibility, red passenger bus and white van ahead in fog, person walking near curb"*
  - **Nhóm G5 — Giờ tan tầm đông đúc (5 ảnh: `g5_01.png`–`g5_05.png`):**
    1. `g5_01.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, busy Hanoi arterial road at afternoon rush hour, a red-and-yellow Hanoi city bus in the right lane, two sedans and a white SUV in the left lanes, several motorbike riders moving beside the bus and two pedestrians crossing near the crosswalk."*
    2. `g5_02.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, crowded Ho Chi Minh City intersection at evening rush hour with streetlights turning on, a green city bus turning ahead, three cars queued in traffic, multiple motorbike riders in the right lane and three pedestrians crossing at the intersection."*
    3. `g5_03.png` *(Imagen)*: *"Photorealistic 16:9 dashcam photo, congested Vietnamese urban boulevard at late afternoon rush hour, two buses (one blue, one yellow) and three cars packed across lanes, several people on motorbikes weaving between lanes and pedestrians walking along the curb."*
    4. `g5_04.png` *(SD 1.5, seed `202612`)*: *"realistic car dashcam photo, crowded Vietnamese city street at 5pm rush hour, warm sunset sky, city bus, three cars in traffic, motorbike riders and pedestrians near sidewalk"*
    5. `g5_05.png` *(SD 1.5, seed `202614`)*: *"realistic car dashcam photo, congested Ho Chi Minh City avenue at morning rush hour, daylight, coach bus, taxis, cars, motorbike riders and pedestrians crossing crosswalk"*

- **Số ảnh sinh ra:** 29 *(15 ảnh từ Imagen + 14 ảnh ứng viên từ Stable Diffusion v1.5 trên Colab)*            **Số ảnh giữ lại:** 24 *(G1: 5, G2: 4, G3: 5, G4: 5, G5: 5; tổng 177 bounding box đã gán trong `ai_images/boxes.xml`)*
  - **5 ảnh đã loại trong bước lọc QC (đều thuộc đợt SD 1.5):**
    - `g2_cand2` *(seed `202602`)*: nhòe chuyển động rất nặng, thân xe bị kéo thành vệt sáng không rõ biên.
    - `g2_cand3` *(seed `202603`)*: ảnh xóa phông cận cảnh mặt vũng nước bokeh, hoàn toàn không thấy đường hay phương tiện/người đi bộ.
    - `g3_cand3` *(seed `202607`)*: người lái và xe máy ở tiền cảnh bị biến dạng, dính hình khó tách đối tượng.
    - `g4_cand3` *(seed `202610`)*: ảnh phơi sáng vệt đèn cao tốc trống rỗng, không có xe hay người cụ thể để gán nhãn.
    - `g5_cand2` *(seed `202613`)*: góc chụp cao từ trên cầu vượt nhìn xuống kèm phơi sáng vệt đèn đỏ — sai góc nhìn camera hành trình (dashcam).

- **Lỗi thường gặp ở ảnh AI:**
  1. **Mất đối tượng yêu cầu trong prompt phức tạp (đặc biệt rõ ở Stable Diffusion v1.5):** Khi prompt đồng thời mô tả nhiều đối tượng (ví dụ *"bus + car + pedestrian"* ở `g4_cand4`/`g4_05.png` hay `g3_cand2`/`g3_05.png`), SD 1.5 thường bỏ sót người đi bộ hoặc biến cảnh đêm/ngược sáng thành ảnh phơi sáng vệt đèn dài (`g4_cand3`, `g5_cand2`) hoặc bokeh mất nét (`g2_cand3`).
  2. **Biến dạng hình học chi tiết nhỏ và đám đông ở xa:** Trên `g5_05.png` (SD 1.5) nhiều xe hơi và xe máy ở làn giữa bị méo nhẹ tỷ lệ phần đầu/đuôi; còn trên `g5_02.png` (Imagen) mảng xe máy bên phải có hàng chục người chồng lớp dày đặc sát ngưỡng `20×20 px`, rất khó tách box từng cá nhân.
  3. **Chữ tiếng Việt trên biển hiệu, biển số và bảng LED xe buýt bị méo/phi logic:** Ví dụ `g1_01.png` có biển hiệu ghi đúng chữ *"BIỂN HIỆU"* và hai biển số khác nhau trên cùng một xe buýt (`29H-123.45` và `30A-567.55`); `g5_02.png` bị sai dấu chữ trên bảng LED tuyến xe buýt.
  4. **Sai logic lưu thông/chiều di chuyển:** Ở `g5_03.png`, cả hai xe buýt (`50`, `65`), các ô tô con và toàn bộ dòng xe máy đều lao ngược chiều trực diện về phía camera hành trình như đường một chiều đi ngược.
  5. **Khó kiểm soát chính xác góc camera và tỷ lệ che khuất:** Ở nhóm `G1`, dù prompt yêu cầu trẻ em bước ló ra một phần từ phía sau xe buýt, model vẫn có xu hướng đặt trẻ em đứng trọn vẹn ngay phía sau đuôi xe (`vis ≈ 1.0`) thay vì bị che nửa thân; đồng thời một số ảnh có viền ca-bin/trụ A/gương chiếu hậu (`g2_02.png`, `g3_03.png`, `g5_03.png`) trong khi ảnh khác không có.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Ảnh AI hơn CARLA ở điểm nào:**
    - **Thu hẹp mạnh khoảng cách miền (Domain Gap) cho giao thông Việt Nam:** Tái tạo cực chân thực nhà ống, dây điện, cây xanh đô thị, biển hiệu tiếng Việt, các dòng xe buýt Hà Nội/TP.HCM, ô tô phổ biến (Vios, i10, Fortuner, Xpander, xe tải nhẹ) và đặc biệt là **dòng xe máy cùng người đội mũ bảo hiểm, mặc áo mưa, đội nón lá** — điều mà bản đồ CARLA Town03 hoàn toàn không có.
    - **Hiệu ứng thời tiết và quang học tự nhiên vượt trội:** Mưa đêm có vệt mưa rơi, giọt nước trên kính lái và phản chiếu ánh đèn đa sắc trên mặt nhựa ướt (`g2_01.png`–`g2_04.png`); sương mù dày làm mờ dần chiều sâu (`g4_01.png`, `g4_02.png`, `g4_05.png`) và ngược sáng mặt trời lóa ống kính (`g4_03.png`, `g4_04.png`) thật hơn rất nhiều so với shader bóng giả của CARLA.
    - **Đa dạng hóa chủ thể cực nhanh không tốn công dựng asset 3D:** Dễ dàng thay đổi độ tuổi (trẻ em, người lớn tuổi), trang phục, loại xe, màu xe chỉ bằng prompt, khắc phục triệt để lỗi lặp 1 nhân vật `person #3` và 1 mẫu xe buýt trong cả 30 ảnh CARLA.
  - **Ảnh AI kém CARLA ở điểm nào:**
    - **Không có nhãn Ground Truth tự động:** CARLA xuất miễn phí mask instance 16-bit, bounding box 2D/3D, độ sâu và `visibility` từng pixel; còn ảnh AI phải **gán nhãn tay toàn bộ** (177 box cho 24 ảnh) và dễ phát sinh tranh chấp biên ở các cảnh đông đúc hoặc hơi mờ.
    - **Thiếu kiểm soát hình học chính xác & không tạo được chuỗi thời gian nhất quán:** Không thể khóa chính xác `FOV = 90°`, độ cao camera `1,6 m`, khoảng cách `10–12 m`, cũng không đảm bảo tính nhất quán liên khung hình cho bài toán tracking/dự đoán quỹ đạo như mô phỏng 3D.
    - **Tỷ lệ ảnh hỏng cần lọc QC cao hơn (nhất là model nhẹ như SD 1.5):** Phải lọc bỏ tới 5/14 ảnh SD 1.5 do mất nét, phơi sáng vệt đèn, sai góc camera hoặc méo xe — đòi hỏi quy trình kiểm định đầu vào chặt chẽ trước khi đưa vào tập huấn luyện.
  - **Kết luận cho Data Engine:** Hai nguồn bổ trợ trực tiếp cho nhau: **CARLA** mạnh về kiểm soát kịch bản hình học hiếm, chuỗi thời gian và nhãn pixel/3D (cần sửa lỗi va chạm, tăng đa dạng asset và lọc nhãn `min_area` + `min_visible`), còn **GenAI** (kết hợp lọc QC + gán nhãn đúng Label Contract) giúp nhanh chóng bổ sung bối cảnh Việt Nam, thời tiết khắc nghiệt và sự đa dạng ngoại hình mà mô phỏng 3D còn thiếu.
