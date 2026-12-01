# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, trời xám đen, có ánh sáng đèn đường hắt phía trên bus. Mặt đường rộng, ướt nhẹ và có vệt phản chiếu, nhưng không thấy hạt mưa trong không khí, chưa tương xứng mưa 42 của S-01. Xe bus nằm ngang, lệch về phía phải khung (box x=224–803), nhưng bánh trái (bên trái ảnh) thấp hơn bánh phải nên xe trông hơi nghiêng. Người đi bộ băng ngang trước cửa xe bus, quay sang trái, đúng ý đồ S-01. Hai bên là tòa nhà gạch đỏ và nhà dân, nền đơn giản. Không có ô tô nào dù S-01 yêu cầu một xe con phía trước.
- Nhận xét nhãn: Nhãn 1 (bus) box 579×242, visibility 0.986, mask phủ toàn thân bus, sát vật. Nhãn 3 (person) box 42×128 tại (528,208), visibility 1.0, bao đủ đầu đến chân, không bị che. Các xe khác (id 2, 4–10) có bbox null, visibility 0.0 vì ngoài khung, không có nhãn thừa, không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa từ 42 lên khoảng 80 để thấy hạt mưa và vệt nước. Thêm ít nhất một xe con phía trước theo S-01. Thêm người thứ hai khuất sau đuôi bus để có ca che khuất. Đặt bus trên mặt phẳng để không bị nghiêng.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm, trời tối, đèn đường sáng phía trên bên trái. Mặt đường ướt, có vệt phản chiếu loang trên nhựa, nhưng không thấy hạt mưa. Xe bus nằm ngang, đầu xe quay về phía tường đá bên phải. Có một cây thông mọc xuyên qua nóc và cửa sổ phía trước-trái của xe bus, và một gốc cây nhô ra dưới bánh trước, đây là lỗi spawn cây trùng vị trí xe. Người đi bộ đứng sát bánh sau xe bus ở phía phải, quay lưng về phía camera, đang đi dọc theo thân xe hơn là băng ngang đường. Không có ô tô.
- Nhận xét nhãn: Nhãn 1 (bus) box 659×271, visibility 0.938, thấp hơn ảnh 01 vì cây che một phần thân xe, mask loại phần cây ra đúng, nhưng box vẫn bao cả phần cây nhô lên trên nóc. Nhãn 3 (person) box 48×145 tại (620,207), visibility 1.0, bao toàn thân, sát vật. Không có vật thấy mà thiếu nhãn. Ảnh có lỗi dựng cảnh nhưng nhãn vẫn đúng, nên giữ làm ví dụ về lỗi sinh dữ liệu để lọc.
- Cần cải thiện kịch bản: Thêm bước kiểm tra va chạm giữa bus và vật tĩnh (cây, cột) khi spawn, loại điểm spawn bị trùng. Tăng mưa lên khoảng 80. Đặt người ở mặt đường phía trước bus, đi theo hướng ngang thay vì dọc thân xe. Thêm một xe con phía trước theo S-01.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Chập tối, mặt đường rộng và hơi ướt, có đèn đường, đèn giao thông, nhưng gần như không thấy mưa. Xe bus nằm ngang chiếm giữa khung, người đi bộ đang bước ngang ngay trước thân xe bus, đúng ý đồ S-01. Không thấy ô tô nào, đường vắng. Nền (cột đèn, nhà trắng, đường ray phía xa) khá trống.
- Nhận xét nhãn: Box bus (569×240) bao sát thân xe, mask phủ kín, visibility 0.987. Box person (40×120) bao sát toàn thân, visibility 0.999, không bị che. Các xe khác có bbox null vì ngoài tầm nhìn nên không có nhãn thừa.
- Cần cải thiện kịch bản: Tăng mưa từ 42 lên khoảng 80 để thấy hạt mưa và vệt nước. Thêm xe con phía trước như S-01 yêu cầu. Thêm một người nữa ló ra từ sau đầu hoặc đuôi xe bus để có ca che khuất.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm, đèn đường sáng, mặt đường ướt nhẹ, không thấy mưa. Có một cây thông ở tiền cảnh bên trái che đầu xe bus. Người đi bộ đứng trên vỉa hè bên trái, sát bánh sau của bus, không băng qua đường nên lệch S-01 (người phải băng ngang trước bus). Có một xe đỏ ở xa bên phải, là ô tô duy nhất trong ảnh.
- Nhận xét nhãn: Box person (44×123) sát người, visibility 1.0. Box bus visibility 0.926, thấp hơn các ảnh khác vì cây che, mask vẫn bám đúng phần nhìn thấy nhưng box vẫn bao cả phần cây che. Xe đỏ (#16) có nhãn đúng, box sát. Ảnh này nên giữ làm ca che khuất bởi vật cản.
- Cần cải thiện kịch bản: Đặt người đi bộ ở mặt đường thay vì vỉa hè, đúng hướng băng ngang. Lệch camera hoặc bus để cây không che đầu xe, hoặc giữ lại một phần frame như vậy cho ca che khuất. Tăng mưa lên khoảng 80.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đêm, ánh sáng đèn đường vàng, đường ướt, không thấy mưa. Xe bus rất gần camera, bánh trái thấp hơn bánh phải, trông như xe bị nghiêng hoặc lún xuống bó vỉa, không hợp lý. Người đi bộ băng ngang trước xe bus ở giữa khung, đúng S-01. Bên phải có vỉa hè gạch, chậu hoa. Một xe buýt đỏ nhỏ ở xa, không có ô tô con phía trước.
- Nhận xét nhãn: Box person (46×156) sát toàn thân, visibility 0.999. Box bus (713×316) rất lớn, bao cả phần bánh trái bị lún, sát vật. Có một nhãn car (#4) chỉ 77×5 px, visibility 0.012, nằm sát chân người, chỉ là một vệt dưới gầm bus. Nhãn này quá nhỏ, nên lọc bỏ khi huấn luyện.
- Cần cải thiện kịch bản: Đặt bus cách camera 10–12 m đúng yêu cầu (đang quá gần, che gần hết khung) và đặt trên mặt phẳng để không nghiêng. Tăng mưa lên khoảng 80, thêm xe con phía trước. Đặt ngưỡng visibility tối thiểu 0.05 để loại các nhãn xe chỉ còn vệt nhỏ.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Chập tối, tối hơn và hơi mờ như có sương nhẹ, mặt đường sẫm, không thấy mưa rõ. Xe bus nằm ngang, bánh bên phải đỗ lên mép đường. Người đi bộ băng ngang trước cửa xe bus ở phía phải giữa khung, đúng S-01. Nền bên phải là nhà trắng mái đỏ, bên trái tường dài và đèn đường. Không có ô tô nào.
- Nhận xét nhãn: Box bus (628×255) sát thân, visibility 0.985. Box person (44×138) sát toàn thân, visibility 1.0, không có nhãn thừa. Các xe và người khác nằm ngoài khung nên bbox null, hợp lý. Nhãn chính xác nhưng ảnh chỉ có 2 đối tượng.
- Cần cải thiện kịch bản: Thêm ô tô và thêm người đi bộ để đa dạng hơn. Tăng mưa lên khoảng 80, làm mặt đường có nước đọng và phản chiếu. Đổi sang bản đồ hoặc vị trí khác vì nền nhà trắng đã lặp lại với vài ảnh khác.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Chập tối, có đèn đường, mặt đường ướt có vệt đèn đỏ phản chiếu, không thấy mưa. Xe bus nằm ngang, người đi bộ băng ngang ngay trước cửa xe bus, đúng S-01. Có một ô tô Tesla xanh đậm ở bên trái, đậu sát vỉa hè và bị cắt ở mép trái ảnh, đây là ảnh đầu tiên có xe con thật sự. Nhà gạch đỏ bên phải.
- Nhận xét nhãn: Box bus visibility 0.986, box person (38×119) visibility 1.0, đều sát. Xe Tesla (#12) box 207×71, visibility 0.935, đúng. Có thêm nhãn car (#7) 82×18 px, visibility 0.183, chỉ là một vệt dưới gầm bus. Xe này vẫn còn nhìn thấy khá ít và dễ bị nhận nhầm, nên lọc bỏ.
- Cần cải thiện kịch bản: Ảnh này gần đúng nhất so với S-01, nên dùng làm mẫu. Chỉ cần tăng mưa lên khoảng 80 và đưa xe con vào đúng làn phía trước thay vì đậu bên lề.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh nằm trong hầm hoặc gara, tường gạch trắng, trần bê tông, một cột lớn bên trái, đèn sáng gắt. Không phải đường phố ngoài trời nên không còn chập tối, không có trời hay mưa, sai hẳn so với S-01. Sàn ướt, phản chiếu mạnh. Xe bus nằm ngang, người đứng cạnh cột sát bánh trước xe bus, không rõ đang băng đường.
- Nhận xét nhãn: Box bus (606×260) visibility 0.986, box person (49×138) visibility 1.0, đều sát. Có một nhãn car (#2) chỉ 38×9 px, visibility 0.031, là vệt gầm xe rất nhỏ, nên lọc bỏ. Nhãn đúng kỹ thuật nhưng ảnh không phù hợp để huấn luyện cho cảnh đường phố.
- Cần cải thiện kịch bản: Loại vị trí spawn trong hầm hoặc gara, chỉ chọn điểm trên đường mở. Thêm bước kiểm tra tự động: nếu không thấy bầu trời thì bỏ frame. Đặt ngưỡng visibility tối thiểu để loại nhãn xe chỉ còn vệt nhỏ.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Chập tối, trời xám, đường ướt nhẹ, không thấy mưa. Xe bus nằm ngang ở ngã tư, người đi bộ băng ngang trước bus ở phía phải giữa khung, đúng S-01. Bên phải là nhà trắng có máy lạnh, cột gạch và bao tải. Đường vắng, không có ô tô, không có người khác.
- Nhận xét nhãn: Box bus (614×275) visibility 0.988, box person (43×133) visibility 1.0, đều sát vật. Không có nhãn thừa, các nhãn khác bbox null do ngoài khung. Nhãn tốt nhưng ảnh rất đơn giản, chỉ 2 đối tượng.
- Cần cải thiện kịch bản: Thêm ô tô, thêm người ló ra sau bus để tạo ca che khuất. Tăng mưa lên khoảng 80. Nền gạch và máy lạnh nhìn rất mô phỏng, cần thay đổi bản đồ hoặc điểm spawn để tránh lặp.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đêm, trời tối, khu dân cư có bãi cỏ, nhà gạch và cây ở phía xa, đường cong có vỉa. Mặt đường ướt nhẹ, không thấy mưa. Xe bus nằm ngang, người đi bộ ở bên trái, đứng sát bánh bus nên chồng lên thân xe, hướng lưng về phía camera. Không có ô tô.
- Nhận xét nhãn: Box bus (604×255) visibility 0.98, hơi thấp vì người che. Box person (45×129) visibility 1.0, sát toàn thân. Mask người chồng lên vùng bus nhưng được tách đúng. Không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa lên khoảng 80, thêm ô tô phía trước. Cho người đi ra giữa đường thay vì sát bánh bus để nhìn rõ hơn. Đổi nền khu dân cư sang nền có nhiều xe hơn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng:
- Nhận xét nhãn:
- Cần cải thiện kịch bản:

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
- Tình huống còn thiếu:
- Đề xuất kịch bản cho lần chạy sau:
