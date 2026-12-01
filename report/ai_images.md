# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion XL Base 1.0 (`stabilityai/stable-diffusion-xl-base-1.0`, thư viện `diffusers`, fp16), chạy trên Kaggle Notebook với GPU T4. Ảnh 1024×576, 30 bước, guidance 7.5 (lần sinh G1 cuối là 8), seed cố định cho từng ảnh để tái lập được. Giấy phép của model: CreativeML OpenRAIL++-M. Gán nhãn bằng `scripts/label_ai.py`, kết quả lưu trong `ai_images/boxes.xml`.
- Prompt (ghi các prompt đã dùng):
  - Negative prompt chung: `deformed, distorted, blurry, cartoon, drawing, text, watermark, extra limbs`
  - G1, lần 1 (seed 1000–1005): `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
  - G1, lần 2 (seed 3000–3009, loại cả 10 ảnh): `dashcam photo from inside a car, eye level, driving on a Vietnamese residential street, a bus parked at the right curb 10 meters ahead, facing the same direction as our car, we see the rear of the parked bus, a small Vietnamese child suddenly running out into the road from behind the left side of the parked bus, child partly hidden by the bus, realistic photo, daytime`. Negative thêm: `aerial view, top view, bus facing camera, front of bus, oncoming bus, child on sidewalk`
  - G1, lần 3 (seed 4000–4009): `a small child running into the road from behind a parked bus, rear of bus parked at right curb, dashcam view, Vietnamese street, daytime, realistic photo`. Negative: `dashboard, steering wheel, car interior, hands, windshield frame, deformed, blurry, cartoon, text, watermark, aerial view, front of bus, oncoming bus`
  - G2 (seed 1000–1005): `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
  - G3 (seed 1000–1005): `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - G4 (seed 1000–1005): `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - G5 (seed 1000–1005): `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- Số ảnh sinh ra: 50            Số ảnh giữ lại: 25 (loại 25)

  | Nhóm | Sinh | Giữ | Ảnh giữ | Lý do loại |
  |---|---:|---:|---|---|
  | G1 | 26 | 6 | g1_06, g1_17, g1_18, g1_20, g1_22, g1_24 | Lần 1: 5 ảnh không có trẻ lao ra từ sau xe buýt đỗ (xe buýt đang chạy, trẻ đứng trên vỉa hè). Lần 2: cả 10 ảnh không có trẻ em, có taplô và vô lăng. Lần 3: 4 ảnh ra xe van chứ không phải xe buýt, 1 ảnh xe buýt nằm giữa đường |
  | G2 | 6 | 5 | g2_01 – g2_05 | g2_06: xe buýt bị nhòe, méo |
  | G3 | 6 | 6 | g3_01 – g3_06 | — |
  | G4 | 6 | 4 | g4_01, g4_02, g4_04, g4_05 | g4_03 chụp từ trên cao, không phải dashcam; g4_06 là đường trống |
  | G5 | 6 | 4 | g5_01, g5_02, g5_05, g5_06 | g5_03, g5_04 chụp từ trên cao, hàng trăm xe li ti |

  Nhãn: 127 box (65 `person`, 48 `car`, 14 `bus`). Không gán xe máy, xe đạp; người lái xe hai bánh gán `person`; bỏ qua vật nhỏ hơn khoảng 20×20 px.

- Lỗi thường gặp ở ảnh AI:
  - **Sai quan hệ không gian:** model rất khó làm đúng ý "trẻ lao ra *từ sau* xe buýt *đang đỗ* cùng chiều". Ở lần sinh đầu, xe buýt thường đang chạy hoặc quay đầu về phía camera, trẻ đứng ở vỉa hè hoặc tiền cảnh. Ở lần 3 có trẻ trên đường, nhưng phần lớn trẻ chạy ra xa camera thay vì lao ngang ra trước xe.
  - **Prompt dài bị cắt:** bộ mã hóa văn bản CLIP chỉ đọc khoảng 77 token. Prompt G1 lần 2 quá dài nên phần "child running out…" ở cuối bị cắt mất: cả 10 ảnh không có trẻ em. Cụm "from inside a car" còn làm ảnh có taplô, vô lăng, tay tài xế. Phải viết prompt ngắn, đặt đối tượng chính lên đầu.
  - **Nhầm loại xe:** "bus" hay ra xe van, minibus hoặc xe kiểu jeepney (g5_02). Gán nhãn phải cân nhắc giữa `car` và `bus`.
  - **Sai góc nhìn:** một số ảnh chụp từ trên cao hoặc từ cầu vượt (G4, G5), không phải góc dashcam.
  - **Thiếu đối tượng chính:** G2 có mưa đêm và phản chiếu rất đẹp nhưng hầu như không có người băng qua đường; G4 sương mù dày nhưng nhiều ảnh gần như trống, xe chỉ là chấm nhỏ ở xa.
  - **Chi tiết hỏng:** biển số và chữ trên biển hiệu vô nghĩa; người ở xa trong cảnh đông (G5) bị méo, dính vào nhau, khó tách box.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:** bối cảnh Việt Nam rất thật (nhà ống, dây điện, ngõ hẹp, xe máy dày đặc, xe buýt đủ màu). Ảnh đa dạng hơn hẳn: mỗi ảnh một kiểu người, xe, ánh sáng; mưa đêm và sương mù có không khí rõ ràng (vệt sáng phản chiếu trên đường ướt), trong khi lô CARLA gần như không thấy mưa và lặp lại một xe buýt, một kiểu người đi bộ. Có cảnh đông người và xe mà CARLA lô S-01 không có.
  - **Kém:** không có nhãn sẵn, phải gán tay khá tốn công (nhất là G5) và dễ sai lớp hoặc sót vật; CARLA cho box, mask, visibility tự động và chính xác tới pixel. Không kiểm soát chính xác được tham số (khoảng cách xe buýt, vị trí trẻ, cường độ mưa, góc camera) nên khó tạo đúng ca hiếm. Phải sinh nhiều lần (giữ 25/50) và hình học đôi khi sai (xe méo, người dính nhau). Không có thông tin 3D, depth hay độ che khuất thật.
  - **Kết luận:** dùng CARLA cho các ca cần kiểm soát và nhãn chính xác; dùng ảnh AI để bổ sung độ đa dạng và bối cảnh Việt Nam, nhưng phải lọc kỹ và gán nhãn lại bằng tay.
