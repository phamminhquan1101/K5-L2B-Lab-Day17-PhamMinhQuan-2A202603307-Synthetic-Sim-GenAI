# Ảnh sinh bằng AI

## 5.1 Model / công cụ

- **Model**: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`)
- **Thư viện**: diffusers, transformers, accelerate (HuggingFace)
- **Môi trường**: Google Colab, GPU Tesla T4
- **Độ phân giải**: 768 × 432 px (`torch.float16`)
- **Số bước suy luận**: mặc định (50 steps), không chỉnh thêm scheduler

---

## 5.2 Prompt từng nhóm G1–G5

| Nhóm | Kịch bản | Positive prompt |
|------|----------|-----------------|
| G1 | Trẻ em xuất hiện từ sau buýt | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` |
| G2 | Đêm mưa, người băng đường | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` |
| G3 | Ngõ hẹp ban ngày, nhiều người | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` |
| G4 | Sương mù hoặc ngược sáng | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` |
| G5 | Giờ tan tầm đông đúc | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` |

Không dùng negative prompt. Không chỉnh `guidance_scale` hay `num_inference_steps`. Mỗi nhóm sinh 7 ảnh (`range(1, 8)`), dùng seed ngẫu nhiên mặc định của pipeline.

---

## 5.3 Số ảnh sinh ra / giữ lại

| Nhóm | Sinh ra | Giữ lại | Loại | Lý do loại chính |
|------|---------|---------|------|-----------------|
| G1   | 7       | 5       | 2    | 1 ảnh không có trẻ em rõ ràng; 1 ảnh bố cục không phải góc nhìn từ xe |
| G2   | 7       | 5       | 2    | 1 ảnh tối gần như đen hoàn toàn; 1 ảnh không có đường phố (nền trừu tượng) |
| G3   | 7       | 5       | 2    | 2 ảnh bối cảnh không phải ngõ (sân trong, cổng nhà) |
| G4   | 7       | 5       | 2    | 2 ảnh sương mù đặc đến mức không thấy bất kỳ vật thể nào |
| G5   | 7       | 5       | 2    | 1 ảnh xe bị biến dạng nặng; 1 ảnh không phải góc dashcam |
| **Tổng** | **35** | **25** | **10** | — |

---

## 5.4 Lỗi thường gặp ở ảnh AI

### G1 · Trẻ em xuất hiện từ sau buýt

- **Trẻ em quá nhỏ hoặc không phân biệt được với người lớn**: `g1_04.png` có box `person` chỉ cao 110 px, tỉ lệ người lùn, không rõ là trẻ em hay không. SD v1.5 không có khái niệm "trẻ em băng qua"; model thiên về sinh người cao lớn.
- **Xe buýt thiếu ở một số ảnh**: `g1_03.png` không có box `bus`, toàn car — buýt bị thay bằng ô tô con trong quá trình sinh.
- **Người bị khuất phần lớn**: `g1_01.png` có box `bus` với `occluded=1`, nhưng người lại đứng bên cạnh chứ không từ sau buýt bước ra — không khớp hoàn toàn với kịch bản.

### G2 · Đêm mưa, người băng đường

- **Người hoàn toàn không xuất hiện**: `g2_01.png`, `g2_02.png` đến `g2_05.png` chỉ có box `car`, không có `person` nào. SD v1.5 ưu tiên sinh xe trong cảnh đường phố ban đêm, người đi bộ bị "mất" trong nền tối.
- **`g2_01.png` rỗng hoàn toàn**: không có box nào — ảnh quá tối, không nhận ra vật thể. Đây là ảnh yếu nhất của cả lô nhưng vẫn giữ lại vì đủ 20 ảnh tổng.
- **Mưa không giống thật**: mưa trông như texture grain hoặc nhiễu Gaussian, không có vệt mưa dài hay phản chiếu nước trên đường rõ ràng.

### G3 · Ngõ hẹp ban ngày, nhiều người

- **Nhóm tốt nhất trong 5**: box person và car đủ, tỉ lệ hợp lý.
- **Chữ biển hiệu vô nghĩa**: `g3_02.png` có biển hiệu trên tường với ký tự không phải tiếng Việt lẫn tiếng Anh — điển hình của SD v1.5 với text. Không ảnh hưởng đến nhãn nhưng bối cảnh kém thực.
- **Góc nhìn không phải dashcam**: `g3_04.png` góc cao hơn bình thường, trông giống camera an ninh hơn dashcam cao 1,6 m.

### G4 · Sương mù / ngược sáng

- **Ảnh rỗng do sương quá dày**: `g4_01.png` và `g4_05.png` không có box nào — toàn bộ khung hình là màu trắng xám, không phân biệt được xe hay người. Prompt `dense fog` được hiểu theo nghĩa đen quá mức.
- **Vật thể quá nhỏ trong sương**: `g4_02.png` có 4 box `car` nhưng kích thước từ 18×17 đến 42×46 px — gần ngưỡng lọc 20×20 px.
- **Không xuất hiện hiệu ứng ngược sáng**: model không tạo được lens flare hay silhouette trên nền sáng; chỉ có sương xám đều.

### G5 · Giờ tan tầm đông đúc

- **Xe dính nhau, không phân biệt được**: `g5_01.png` có 32 box `car` chồng chéo nhau — SD v1.5 sinh cảnh đông đúc bằng cách lặp xe theo pattern, nhiều xe không có khoảng cách thực tế.
- **Người hiếm**: `g5_01.png` không có box `person` nào dù prompt yêu cầu "pedestrians" — cảnh đông đúc được thể hiện bằng xe, không phải người đi bộ.
- **`g5_03.png` là ảnh đa dạng nhất**: 23 box `person` và 24 box `car` — kịch bản giờ tan tầm thể hiện tốt nhất ở ảnh này.

---

## 5.5 So sánh ảnh AI với ảnh CARLA

### Ảnh AI hơn CARLA

| Tiêu chí | Nhận xét |
|----------|----------|
| **Đa dạng bối cảnh** | Mỗi nhóm G1–G5 cho bối cảnh khác nhau (ngõ hẹp, đêm mưa, giờ tan tầm) thay vì một giao lộ cố định của S-01 |
| **Ánh sáng tự nhiên hơn** | G3 (ban ngày) và G5 (chiều tối) có ánh sáng mặt trời tự nhiên; CARLA đêm/mưa nhìn kém thực hơn |
| **Bối cảnh Việt Nam** | Biển hiệu, kiểu kiến trúc, xe máy trong nền gợi lên đường phố VN; CARLA dùng map Town chung chung của châu Âu |
| **Đa dạng nhóm người** | G3, G5 có nhiều người ở nhiều tư thế; CARLA chỉ có blueprint người lớn đứng thẳng |

### Ảnh AI kém CARLA

| Tiêu chí | Nhận xét |
|----------|----------|
| **Không có nhãn tự động** | CARLA xuất bbox + mask tự động từ sensor; ảnh AI phải gán tay toàn bộ, tốn thời gian và dễ bỏ sót |
| **Hình học sai** | SD v1.5 không giữ được tỉ lệ xe/người nhất quán; xe buýt G1 có khi cao hơn tòa nhà 3 tầng |
| **Không kiểm soát được vị trí vật** | Không thể chỉ định "buýt cách xe 10 m bên trái, người ở chính giữa khung" như CARLA scenario |
| **Khó lặp lại** | Không dùng seed cố định → mỗi lần sinh ra ảnh khác; CARLA có thể replay bằng cùng seed và tham số |
| **Nhãn không có ground truth về tầm nhìn** | CARLA có `visibility` score từ ray-cast; ảnh AI không biết vật thể bị che bao nhiêu phần trăm |
| **Vật biến dạng ở phức tạp cao** | Cảnh đông đúc (G5) xe chồng lên nhau không có ranh giới rõ; CARLA giữ physics collision nên xe không chồng |
