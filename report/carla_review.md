# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đêm, đèn đường sáng đều, mặt đường chỉ hơi ẩm, không thấy hạt mưa. Xe buýt nằm ngang đường, người đi bộ giữa thân xe, bánh sau như lơ lửng sát mặt đường. Không có xe nào khác lọt vào khung hình dù kịch bản yêu cầu tối đa 40 xe, chỉ có nhà phố hai bên. Mới đạt một phần S-01: có xe buýt và người, nhưng không thấy mưa và đường vắng.
- Nhận xét nhãn: Box bus (vis 0.99) ôm sát thân xe, có tính cả gương chiếu hậu. Box person nhỏ (42×128) nhưng vẫn sát người. Có 14 xe trong JSON mang bbox null và visibility 0: không thấy trong ảnh, nên loại khỏi file train. Không thấy vật nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Tăng `precipitation` lên khoảng 70–80 và `precipitation_deposits` lên khoảng 60 để thấy vệt mưa và nước đọng. Spawn vài xe trong bán kính 30 m quanh camera để có xe đi qua khung hình.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm, có đèn đường, mặt đường loang ánh phản chiếu nên có cảm giác ướt. Xe buýt đâm vào tường chắn bên phải (lỗi va chạm khi spawn), tán cây xuyên qua nóc xe. Người đi bộ đứng sát đầu xe buýt, chân như đang đạp lên bánh. Sai so với S-01 vì xe buýt không đỗ trên làn đường.
- Nhận xét nhãn: Box bus (vis 0.94) vẫn bao cả phần tán cây chồng lên xe. Box person (48×145) sát người, visibility 1.0 hợp lý. Có 39 đối tượng null: nên lọc. Ảnh này nên loại khỏi tập train vì hình học sai, không phải lỗi nhãn.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi spawn xe buýt: dùng `try_spawn_actor` kèm kiểm tra bounding box với tường và cây. Đặt người cách thân xe buýt ít nhất 0,5 m.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đêm, có hơi sương mờ nhẹ, mặt đường khô, không có mưa. Xe buýt nằm ngang ở ngã tư rộng, người đi bộ ở giữa thân xe, đường hoàn toàn vắng. Cảnh khá thật nhưng không phải "đêm mưa" và không có giao thông.
- Nhận xét nhãn: Box bus (vis 0.99) và box person (vis 1.0) đều sát vật. JSON chỉ có 7 đối tượng, phần còn lại null. Nhãn tốt, giữ ảnh.
- Cần cải thiện kịch bản: Bật mưa thật (`precipitation` ≥ 60, `wetness` ≥ 80). Thêm 2–3 xe đang chờ ở ngã tư để có ca bus và car cùng xuất hiện.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm, cây lớn ở bên trái che phần đuôi xe buýt. Người đi bộ đứng cạnh thân cây, ngay trước đuôi xe buýt, không bị cây che. Có một xe con màu đỏ đang chạy bên phải, đèn sáng. Mặt đường có phản chiếu nhẹ. Khá gần S-01, có xe khác.
- Nhận xét nhãn: Box bus (vis 0.93, đã trừ phần cây che) hợp lý. Box person (vis 1.0) đúng, vì người đứng trước thân cây, không bị che. Box car#16 (129×39) sát xe. 34 đối tượng null cần lọc.
- Cần cải thiện kịch bản: Thân cây và người đứng sát nhau dễ làm detector nhầm, nên giữ ảnh. Thêm frame người thật sự bị cây che một phần (visibility 0.3–0.7) để có ca che khuất.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Camera rất gần xe buýt nên xe chiếm gần hết khung. Bánh trước bị lún vào gờ vỉa hè (xe đặt trên dốc lệch). Người đi bộ đứng giữa thân xe. Bên phải là vỉa hè gạch, chậu hoa và một xe buýt đỏ ở xa. Mặt đường khô, không có mưa.
- Nhận xét nhãn: Box bus (vis 0.99) sát vật. Car#4 (77×5, vis 0.012) là một vệt xe lọt dưới gầm xe buýt: quá mỏng, nên lọc. Xe buýt đỏ ở xa bên phải không có nhãn, có thể do quá nhỏ hoặc nằm ngoài danh sách actor.
- Cần cải thiện kịch bản: Đặt khoảng cách xe buýt đúng 10–12 m như kịch bản; ảnh này gần hơn nhiều. Snap xe buýt xuống mặt đường để bánh không chui vào gờ.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đêm, khu dân cư thấp tầng, mặt đường khô. Xe buýt nằm ngang, người đi bộ ở giữa xe buýt. Đường vắng, không có xe khác. Ánh sáng gần như giống hệt các ảnh 01 và 03.
- Nhận xét nhãn: Box bus (vis 0.99) và box person (vis 1.0) sát vật. 10 đối tượng null cần lọc. Nhãn đúng.
- Cần cải thiện kịch bản: Đổi góc đặt xe buýt (yaw 60–120°, không phải luôn 90°) và đa dạng hóa ngoại hình người đi bộ.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, có đèn đường, mặt đường loang ướt. Xe buýt nằm ngang, người đi bộ ở giữa xe, bên trái có một xe con đen đỗ cạnh vỉa hè. Dưới gầm xe buýt thấy đèn hậu đỏ của một xe phía sau. Khá gần S-01.
- Nhận xét nhãn: Car#12 (vis 0.94) sát xe. Car#7 (82×18, vis 0.18) là xe nằm sau xe buýt, chỉ lộ vệt dưới gầm: giữ nhãn và đánh dấu occluded, hoặc lọc nếu ngưỡng là 0.25. Box bus và box person đều tốt.
- Cần cải thiện kịch bản: Giữ ảnh. Có thể tăng mật độ xe đỗ ven đường để cảnh sát với đô thị hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm hoặc gầm cầu có đèn huỳnh quang trắng rất sáng, không ra cảm giác đêm mưa. Xe buýt chồng lên trụ cầu bên trái. Người đi bộ đứng ngay trụ, dưới bóng tối. Mặt đường bóng phản chiếu.
- Nhận xét nhãn: Box person (vis 1.0) sát người nhưng nằm trùng vùng tối. Car#2 (38×9, vis 0.03) gần như không thấy: lọc. Box bus (vis 0.99) bị sai vì trụ cầu thực tế cắt qua xe mà visibility không phản ánh, do lỗi mesh xuyên nhau.
- Cần cải thiện kịch bản: Loại các điểm spawn trong hầm hoặc gầm cầu khỏi danh sách, hoặc tách ra thành kịch bản riêng. Kiểm tra va chạm xe buýt với trụ.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đêm, nền là tòa nhà trắng với nhiều cửa sổ. Đầu xe buýt chui vào tường nhà (lỗi spawn). Người đi bộ đứng gần đầu xe. Mặt đường hơi ướt, không thấy mưa rơi.
- Nhận xét nhãn: Box bus (vis 0.99) tính cả phần xe nằm trong tường. Box person (vis 1.0) sát người. Lọc 6 đối tượng null. Nên loại ảnh vì cảnh phi thực.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm khi đặt xe buýt, hoặc chỉ chọn spawn point nằm giữa làn có lề trống ≥ 3 m.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đêm, khu cây xanh và vòng xuyến. Xe buýt nằm ngang, người đi bộ ở giữa thân xe, cắt ngang bánh trước. Có sương nhẹ, đường khô, không có xe khác.
- Nhận xét nhãn: Box bus (vis 0.98) và box person (vis 1.0) sát vật. JSON gọn, chỉ có 5 đối tượng. Nhãn tốt.
- Cần cải thiện kịch bản: Thêm mưa và xe khác. Cho người đi bộ có nhiều tư thế (chạy, cầm ô) thay vì luôn bước cùng một kiểu.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đêm, đường rộng có hàng rào gạch và cây trụi lá bên phải. Xe buýt nằm ngang, người đi bộ ở giữa phía trước thân xe. Đường khô, không có xe. Cảnh rất giống các ảnh 06 và 10.
- Nhận xét nhãn: Chỉ có 3 đối tượng: bus (vis 0.99), person (vis 1.0) và 1 null. Box sát vật. Nhãn tốt.
- Cần cải thiện kịch bản: Tăng đa dạng: đổi bản đồ (Town01, Town05, Town10HD), không chỉ dùng Town03.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Camera sát xe buýt nên đầu xe bị cắt ở mép trái. Người đi bộ đứng đè lên bánh trước, chân lẫn vào bánh. Nền là chung cư. Đường khô, có sương nhẹ.
- Nhận xét nhãn: Box bus (vis 0.98) bị cắt ở mép ảnh, nên ghi rõ là truncated. Box person (vis 1.0) sát người nhưng vị trí người xuyên qua bánh xe là phi thực. Lọc 34 đối tượng null.
- Cần cải thiện kịch bản: Ràng buộc khoảng cách xe buýt 10–12 m và quỹ đạo người không giao với bounding box xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm, có đèn pha xe khác chiếu lóa ở bên phải, mặt đường ướt nhẹ. Xe buýt nằm ngang, người đi bộ ở đuôi xe, sau xe buýt lấp ló một xe con. Đây là ảnh có cảm giác "chập tối mưa" nhất trong lô.
- Nhận xét nhãn: Car#17 (23×29, vis 0.27) nằm sau đầu xe buýt: giữ và đánh dấu occluded. Car#2 (80×6, vis 0.03) là vệt dưới gầm: lọc. Box bus và box person sát vật.
- Cần cải thiện kịch bản: Giữ ảnh. Thêm nhiều frame có đèn pha ngược sáng như thế này, chiếm khoảng 20% lô.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm, có đèn đường, nền tường cao. Xe buýt nằm ngang, người đi bộ đi trước bánh sau, bên phải có một xe con đỏ đang chạy. Đường khô.
- Nhận xét nhãn: Box car#14 (181×59, vis 0.97) sát xe. Box bus và box person đều tốt. 30 đối tượng null cần lọc.
- Cần cải thiện kịch bản: Bật mưa. Cho xe con chạy gần xe buýt hơn để tạo ca che khuất lẫn nhau giữa car và bus.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đêm, đường sát tường chắn đá. Đầu xe buýt gần chạm tường, người đi bộ đứng ở đầu xe, nằm giữa xe buýt và tường. Mặt đường có vệt ướt.
- Nhận xét nhãn: Box person (38×122, vis 1.0) sát người. Box bus (vis 0.98) sát xe. 41 đối tượng null cần lọc.
- Cần cải thiện kịch bản: Ca "người khuất sau xe buýt" chưa xuất hiện: nên đặt người thứ hai ở phía sau xe buýt với visibility khoảng 0.2–0.5.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đêm, khu vườn, có ghế đá. Xe buýt nằm ngang, người đi bộ chính ở đầu xe. Có thêm một người phụ nữ áo xanh đứng trên vỉa hè bên phải, đây là ảnh hiếm hoi có người thứ hai với ngoại hình khác. Mặt đường có vệt phản chiếu.
- Nhận xét nhãn: Box person#3 và person#7 (53×187, vis 1.0) đều sát. Box bus sát xe. Nhãn đủ, không thấy vật bị bỏ sót.
- Cần cải thiện kịch bản: Giữ ảnh. Tăng số người đi bộ có ngoại hình khác nhau (blueprint `walker.pedestrian.*` ngẫu nhiên).

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Camera gần xe buýt. Người đi bộ đứng trùng vùng bánh trước, phía trước xe. Nền nhà mái ngói và hàng rào gạch. Đường khô, ánh sáng ấm.
- Nhận xét nhãn: Box person (53×148, vis 1.0) sát người. Box bus (vis 0.98) sát xe. Chỉ có 3 đối tượng. Nhãn tốt.
- Cần cải thiện kịch bản: Đổi vị trí người: cho bước ra từ đầu xe buýt (ca "người xuất hiện bất ngờ") thay vì đứng giữa thân xe.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đêm, gần ngã tư có mũi tên rẽ trên mặt đường. Xe buýt nằm ngang chiếm phần lớn khung, người đi bộ ở đuôi xe. Đường khô, không có xe khác.
- Nhận xét nhãn: Box bus (vis 0.99) và box person (vis 1.0) sát vật. 26 đối tượng null cần lọc.
- Cần cải thiện kịch bản: Thêm xe đang rẽ hoặc chờ đèn ở ngã tư. Bật mưa và nước đọng.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Đêm, nền nhà phố có đèn vàng, đèn giao thông đỏ. Xe buýt nằm ngang, người đi bộ ở giữa thân xe. Mặt đường có vệt ướt mờ.
- Nhận xét nhãn: Box person hẹp (27×126) vì người đứng nghiêng, vẫn sát. Box bus (vis 0.99) tốt. Nhãn đúng.
- Cần cải thiện kịch bản: Đổi góc nhìn: thêm frame xe ego ở làn bên cạnh để xe buýt xuất hiện xiên, không phải luôn chính diện ngang.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đêm, gầm cầu, mặt đường ướt bóng. Đầu xe buýt chui vào trụ cầu (lỗi spawn). Người đi bộ ở đầu xe. Có đèn vàng từ khu nhà bên trong.
- Nhận xét nhãn: Box bus (vis 0.99) không trừ phần bị trụ cầu "nuốt" vì hai mesh xuyên nhau. Box person sát. Nên loại ảnh.
- Cần cải thiện kịch bản: Kiểm tra va chạm xe buýt với vật tĩnh. Loại spawn point quá gần trụ cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đêm, gần cầu vượt. Xe buýt nằm ngang, người đi bộ ở đuôi xe, sau đuôi có một xe con đen đang chạy. Có sương nhẹ, đường khô.
- Nhận xét nhãn: Car#4 (129×77, vis 0.58) giữ và đánh dấu occluded. Car#2 (6×2, vis 0.001) chỉ là vài pixel: lọc. Box person (vis 1.0) và box bus sát vật.
- Cần cải thiện kịch bản: Giữ ảnh. Đây là ca xe con bị xe buýt che một phần, nên có thêm nhiều frame tương tự.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm hoặc gầm cầu tối, có đèn huỳnh quang. Trụ cầu lớn bên trái che đuôi xe buýt. Người đi bộ chính ở đầu xe. Đường khô.
- Nhận xét nhãn: Box bus (vis 0.86) phản ánh đúng phần bị trụ che. Không có vật nào bị thiếu nhãn. Box person sát.
- Cần cải thiện kịch bản: Không spawn ở gầm cầu nếu mục tiêu là đêm mưa ngoài trời. Nếu giữ, tách thành nhóm "đường hầm" riêng.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đêm, dãy nhà có cửa cuốn xanh, có ghế đá. Bánh trước xe buýt chui lên vỉa hè. Người đi bộ ở giữa thân xe. Mặt đường có phản chiếu mờ.
- Nhận xét nhãn: Box bus (vis 0.98) và box person (vis 1.0) sát vật. Chỉ có 3 đối tượng. Nhãn tốt.
- Cần cải thiện kịch bản: Snap xe buýt xuống làn đường. Spawn giữa làn, không để chồng lên vỉa hè.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ ngầm, rất tối. Trụ bê tông lớn cắt ngang thân xe buýt (xe xuyên trụ). Người đi bộ đứng trước trụ, không bị che, nhưng nằm trong vùng tối nên rất khó nhìn thấy.
- Nhận xét nhãn: Box bus (vis 0.66) có trừ phần trụ che. Box person (vis 1.0) đúng về mặt che khuất, nhưng người lẫn trong tối nên mắt thường gần như không thấy. Visibility chỉ tính che bởi mesh, không tính ánh sáng, nên gắn cờ difficult cho box này.
- Cần cải thiện kịch bản: Loại spawn trong bãi đỗ ngầm. Thêm tiêu chí lọc theo độ sáng vùng box (ví dụ mean luminance < 20 thì gắn difficult).

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đêm tối hơn hẳn các ảnh khác. Xe buýt nằm ngang trên vạch qua đường (zebra), người đi bộ ở đầu xe. Bên phải sau xe có một xe con. Đây là ảnh duy nhất có vạch qua đường, đúng ngữ cảnh "người băng qua".
- Nhận xét nhãn: Car#6 (57×36, vis 0.46) giữ và đánh dấu occluded. Car#2 (3×3) lọc. Box person (33×117) ở vùng tối nhưng vẫn sát người.
- Cần cải thiện kịch bản: Giữ ảnh. Nên đặt xe buýt gần vạch qua đường ở nhiều frame hơn. Độ sáng ảnh này mới giống mặt trời −8°.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đêm, gầm cầu có đèn vàng phía sau, mặt đường ướt có phản chiếu rõ. Xe buýt nằm ngang, người đi bộ ở giữa thân xe.
- Nhận xét nhãn: Car#4 (9×4, vis 1.0) là xe rất xa, dưới 20×20 px: lọc. Box bus (vis 0.99) và box person sát vật.
- Cần cải thiện kịch bản: Mức ướt mặt đường ở ảnh này hợp lý, nên áp dụng cho cả lô. Có thể thêm mưa rơi.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối, khối tường đen bên trái che đuôi xe buýt (xe chui vào tường). Người đi bộ đứng sát tường, gần như chìm trong tối. Mặt đường ướt.
- Nhận xét nhãn: Box bus (vis 0.80) có trừ phần bị che. Box person (29×131, vis 1.0) chưa hợp lý: người lẫn vào nền tối, khó nhận ra, nên gắn difficult. Box sát người.
- Cần cải thiện kịch bản: Kiểm tra va chạm xe buýt. Có thể giữ làm ca người khó thấy nhưng cần xe buýt đặt hợp lệ.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đêm, khu chung cư. Xe buýt nằm ngang, người đi bộ ở đầu xe. Có thêm một người đứng trên vỉa hè bên phải. Đường khô.
- Nhận xét nhãn: Box person#29 (40×92, vis 1.0) và person#3 sát người. Box bus tốt. 35 đối tượng null cần lọc. Nhãn đủ.
- Cần cải thiện kịch bản: Giữ ảnh. Thêm người đi bộ trên vỉa hè ở nhiều frame hơn để tăng mật độ người.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đêm, ngã tư có cột đèn tín hiệu, đường rộng. Xe buýt nằm ngang, người đi bộ ở giữa thân xe. Đường khô, không có xe khác.
- Nhận xét nhãn: Box bus (vis 0.98) và box person (vis 1.0) sát vật. Nhãn đúng.
- Cần cải thiện kịch bản: Thêm xe chờ đèn tín hiệu. Thay đổi giờ (mặt trời −2° đến −15°) để lô có dải ánh sáng rộng hơn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đêm, đèn pha của xe phía sau chiếu lóa lên tường đá bên phải. Xe buýt nằm ngang, người đi bộ ở đầu xe. Dưới gầm xe buýt lộ một vệt xe khác. Có sương nhẹ.
- Nhận xét nhãn: Car#2 (81×11, vis 0.09) là vệt dưới gầm: lọc hoặc gắn occluded. Box bus và box person sát vật. 34 đối tượng null cần lọc.
- Cần cải thiện kịch bản: Giữ ảnh làm ca ngược sáng. Cho xe phía sau ló ra khỏi xe buýt nhiều hơn (visibility 0.3–0.6).

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Mưa hầu như không thấy: không có vệt mưa, chỉ vài ảnh có mặt đường ướt (02, 07, 13, 20, 26), trái với "mưa 42" của kịch bản. Giao thông gần như trống: đa số ảnh chỉ có xe buýt và 1 người, rất ít xe con, trong khi kịch bản cho tối đa 40 xe và 20 người. (2) Lỗi hình học khi spawn: xe buýt xuyên tường, trụ hoặc cây (02, 08, 09, 20, 22, 24, 27), bánh chui lên vỉa hè (05, 23), người đứng đè lên bánh xe (02, 12, 17). (3) Đơn điệu: cùng một xe buýt, luôn nằm ngang 90° ở giữa khung, gần như cùng một người đi bộ (áo nâu) ở mọi ảnh. Visibility của person luôn khoảng 1.0 và không phản ánh việc người chìm trong tối (24, 27). Nhiều đối tượng có bbox null cần lọc.
- Tình huống còn thiếu: Người khuất sau xe buýt (kịch bản nêu nhưng không có ảnh nào); người bước ra từ đầu xe buýt; trẻ em; người cầm ô hoặc mặc áo mưa; mưa to có vệt nước và đèn pha phản chiếu; xe buýt đỗ xiên hoặc ở bến; giao thông đông; xe ego đang chạy với các khoảng cách khác nhau.
- Đề xuất kịch bản cho lần chạy sau: Giữ Town03 nhưng thêm Town05 và Town10HD. Mưa `precipitation` 70–90, `precipitation_deposits` 60, `wetness` 80. Mặt trời từ −2° đến −15°. Spawn xe buýt có kiểm tra va chạm, cách 10–12 m, yaw 60–120°. Mỗi frame có 2–4 người với blueprint ngẫu nhiên, trong đó ít nhất 1 người sau xe buýt (visibility 0.1–0.5). Có 10–20 xe trong bán kính 50 m. Khi xuất nhãn: bỏ bbox null, lọc box dưới 20×20 px hoặc visibility dưới 0.1, gắn difficult cho box có độ sáng thấp.
