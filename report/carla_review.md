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

- Hiện trạng: Chập tối, trời xám đen, hai bên có cột đèn đường, cây lá cam và tường gạch, bãi cỏ bên phải. Mặt đường xám có lớp sương mỏng, vân gạch lặp trên nhựa ở tiền cảnh, không thấy hạt mưa. Xe bus nằm ngang, người đi bộ đang băng ngang ngay trước cửa xe bus, quay sang trái, đúng S-01. Đường vắng, không có ô tô và không có người nào khác.
- Nhận xét nhãn: Bus box 544×239 tại (157,78), visibility 0.989, sát thân xe. Person box 38×115 tại (479,212), visibility 1.0, bao đủ đầu đến chân. Không có nhãn thừa, các xe và người khác đều có bbox null vì ngoài khung. Nhãn đúng nhưng ảnh chỉ có 2 đối tượng.
- Cần cải thiện kịch bản: Tăng mưa từ 42 lên khoảng 80 để thấy hạt mưa, vì hiện chỉ có sương nhẹ. Thêm xe con chạy phía trước bus. Thêm người thứ hai ló ra từ sau đầu bus để có ca che khuất.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Chập tối, trời xám, khu nhà cao tầng màu be bên phải có cửa cuốn, đường xám nhạt, hơi mù, không thấy hạt mưa. Xe bus rất gần camera, bus chiếm gần hết chiều ngang ảnh (box 680×302 từ x=46), xa hơn khoảng cách 10–12 m của S-01. Người đi bộ đứng sát bánh sau bus phía trái, quay lưng về hướng bus, chồng lên vùng bánh xe nên không rõ có đang băng đường không. Không có ô tô.
- Nhận xét nhãn: Bus box 680×302, visibility 0.978, sát thân xe. Person box 52×146 tại (242,204), visibility 1.0, mask tách đúng khỏi bánh xe sau lưng. Không có nhãn thừa. Dữ liệu có 36 đối tượng nhưng chỉ 2 đối tượng có bbox, các xe và người khác đều ngoài tầm nhìn.
- Cần cải thiện kịch bản: Đẩy bus ra xa camera để đúng 10–12 m, tránh bus che hết khung. Đặt người ở giữa mặt đường trước bus thay vì sát bánh xe. Tăng mưa lên khoảng 80 và thêm xe con.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm, nhiều đèn đường sáng, tường đá bên phải có vệt sáng gắt, nhà dân mái đỏ ở xa bên trái. Mặt đường ướt, có vệt phản chiếu trắng, không thấy hạt mưa nhưng có sương nhẹ. Xe bus nhỏ hơn các ảnh khác (box 533×216), nghĩa là xa camera hơn, gần với khoảng 10–12 m hơn. Người đi bộ đang băng ngang ở giữa mặt đường, ngay trước đầu xe bus, đúng S-01. Có một xe nhỏ ở mép trái sau đuôi bus, gần như bị bus che.
- Nhận xét nhãn: Bus box 533×216, visibility 0.989. Person box 36×113 tại (513,221), visibility 1.0, sát vật. Có nhãn car #2 chỉ 80×6 px, visibility 0.028, là vệt dưới gầm bus, nên lọc. Nhãn car #17 box 23×29 tại (222,235), visibility 0.265, là xe thật bị bus che gần hết, nhỏ và che nhiều nên cân nhắc lọc theo ngưỡng visibility 0.3.
- Cần cải thiện kịch bản: Ảnh có bus đặt xa hơn nên dùng làm mẫu cho khoảng cách. Cần tăng mưa lên khoảng 80, đưa một xe con vào làn phía trước bus thay vì khuất sau đuôi bus.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm, đèn đường sáng, tường đá bên phải, cột đèn bên trái, mặt đường ướt có vệt phản chiếu, không thấy hạt mưa. Xe bus nằm ngang, người đi bộ băng ngang ở giữa trước cửa xe bus, quay sang trái, đúng S-01. Có một xe thể thao đỏ ở mép phải (box 181×59), đậu cạnh tường đá, bị cắt một phần bởi mép ảnh. Đây là ảnh có xe con rõ nhất trong nhóm này.
- Nhận xét nhãn: Bus box 615×263, visibility 0.987. Person box 48×140 tại (354,208), visibility 1.0. Xe đỏ (car #14) box 181×59 tại (779,227), visibility 0.968, sát xe, giữ lại. Không có nhãn thừa hay thiếu. Nhãn tốt và đủ ba lớp trong ảnh.
- Cần cải thiện kịch bản: Ảnh này gần S-01 nhất trong nhóm 11–20, chỉ cần tăng mưa lên khoảng 80 và đưa xe con vào đúng làn phía trước bus thay vì đỗ sát tường bên phải.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đêm, trời tối, tường đá bên phải có vệt đèn sáng, hàng rào cam và cây bên trái, đường ướt nhẹ, không thấy hạt mưa. Người đi bộ đứng sát đầu xe bus bên phải, quay về phía trái, khá gần mép bus. Không có ô tô. Nền gồm tường đá, hàng rào cam và cây giống ảnh 02, 04 và 30 nên bị lặp.
- Nhận xét nhãn: Bus box 564×230 tại (175,86), visibility 0.981. Person box 38×122 tại (650,211), visibility 0.999, sát vật. Chỉ 2 đối tượng có bbox trên tổng 43 đối tượng trong dữ liệu, các xe còn lại đều ngoài tầm nhìn.
- Cần cải thiện kịch bản: Đổi điểm spawn sang bản đồ hoặc khu vực khác để tránh lặp nền tường đá. Thêm xe con phía trước, tăng mưa lên khoảng 80, thêm người ló ra từ sau bus.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Chập tối, nhà gạch bên trái, cây xanh và vườn ghế đá bên phải, đường xám ướt nhẹ, không thấy hạt mưa. Người chính băng ngang ở cạnh bánh trước bus, quay sang trái. Có thêm một người nữ mặc áo xanh lá, quần đen, đứng yên trên vỉa hè bên phải, gần camera hơn người chính. Đây là ảnh đầu tiên có người thứ hai thấy rõ và là mẫu người khác. Không có ô tô.
- Nhận xét nhãn: Bus box 629×271, visibility 0.978. Person #3 box 48×145 tại (604,207), visibility 0.999. Person #7 box 53×187 tại (759,187), visibility 1.0, sát toàn thân người đứng trên vỉa hè. Cả ba nhãn đúng lớp, đủ, không thừa. Nhãn người thứ hai rất giá trị cho dữ liệu.
- Cần cải thiện kịch bản: Giữ cách đặt thêm người phụ trên vỉa hè như ảnh này, nhưng cần nhiều hơn và đa dạng mẫu hơn. Tăng mưa lên khoảng 80, thêm xe con.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Chập tối, trời xám đen, tường gạch đỏ và mái ngói ở bên phải, nhà xa bên trái, đường ướt có vạch vàng, không thấy hạt mưa. Bus rất gần camera (box 656×298, đỉnh bus ở y=39), che gần hết chiều ngang ảnh, xa hơn mức 10–12 m yêu cầu. Người đi bộ đứng sát bánh sau bus phía trái, nhìn về phía trái, chưa băng đường. Không có ô tô.
- Nhận xét nhãn: Bus box 656×298 tại (139,39), visibility 0.984. Person box 53×148 tại (278,206), visibility 1.0, sát vật. Không có nhãn thừa. Nhãn đúng, nhưng bus quá lớn nên khung có ít chỗ cho vật khác.
- Cần cải thiện kịch bản: Lùi bus ra xa 10–12 m. Đặt người ở giữa đường trước bus để thể hiện đúng hành vi băng ngang. Tăng mưa lên khoảng 80, thêm xe con.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đêm, trời tối, có cột đèn đường, cây xanh và hàng rào gỗ bên phải, vỉa hè gạch bên trái, mặt đường ướt có vệt phản chiếu và mũi tên rẽ trắng, không thấy hạt mưa. Bus rất gần (box 726×292, lớn nhất trong nhóm), chiếm hơn 3/4 chiều ngang ảnh. Người đi bộ băng ngang ở giữa mặt đường trước bus, đúng S-01. Không có ô tô.
- Nhận xét nhãn: Bus box 726×292 tại (102,46), visibility 0.986. Person box 52×163 tại (530,205), visibility 1.0, bao toàn thân. Không có nhãn thừa hay thiếu. Nhãn sát và đúng.
- Cần cải thiện kịch bản: Đây là ca đặt người đúng ý đồ nhưng bus quá gần. Lùi bus ra xa để đúng 10–12 m, thêm xe con, tăng mưa lên khoảng 80.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Chập tối, ngã tư có đèn giao thông đỏ, nhà gạch đỏ có cửa sổ sáng đèn, vạch dừng và vạch vàng rõ. Mặt đường ướt có vệt phản chiếu, hơi mù, không thấy hạt mưa. Xe bus nằm ngang giữa ngã tư (box 582×237), khoảng cách hợp lý hơn nhiều ảnh khác. Người đi bộ đứng ở giữa trước bus, nhìn nghiêng, đang đi. Không có ô tô. Đây là nền đô thị rõ nhất và ít lặp nhất.
- Nhận xét nhãn: Bus box 582×237 tại (215,80), visibility 0.988. Person box 27×126 tại (501,210), visibility 1.0. Box người hẹp vì dáng nghiêng, vẫn sát vật. Không có nhãn thừa hay thiếu.
- Cần cải thiện kịch bản: Dùng nền ngã tư có đèn giao thông này làm mẫu cho các lần chạy sau. Thêm xe con đang dừng chờ đèn đỏ, tăng mưa lên khoảng 80.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Chập tối, trời xám. Phía trên bên trái là cầu vượt có dầm thép gỉ, phía phải là nhà gạch đá và chậu hoa, đường ướt có vệt phản chiếu, vạch vàng đôi, không thấy hạt mưa. Người đi bộ băng ngang gần cửa trước bus, bên phải giữa khung, quay sang trái. Bus box 594×258. Không có ô tô.
- Nhận xét nhãn: Bus box 594×258 tại (150,63), visibility 0.986. Person box 41×128 tại (583,209), visibility 1.0, sát vật. Không có nhãn thừa. Nhãn đúng.
- Cần cải thiện kịch bản: Nền cầu vượt dầm thép lặp lại ở ảnh 23 và 26, nên đổi điểm spawn. Thêm xe con, thêm người phụ, tăng mưa lên khoảng 80.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Chập tối, nền cầu vượt, đèn giao thông đỏ và cột đèn phía xa bên phải, mặt đường ướt phản chiếu, không thấy hạt mưa. Bus nằm ngang (box 687×271). Người đi bộ băng ngang ở trái giữa, quay sang trái, đang đi gần bánh trước bus. Có một xe Tesla xanh đậm ở mép trái, đỗ sau đầu bus và bị bus che một phần. Đây là ảnh có xe con thứ hai sau ảnh 07 và 14.
- Nhận xét nhãn: Bus visibility 0.985, person box 54×154 tại (255,206), visibility 1.0. Car #4 box 129×77 tại (49,234), visibility 0.58, mask bám phần xe nhìn thấy, đúng, nên giữ vì xe còn thấy hơn một nửa. Car #2 chỉ 6×2 px, visibility 0.001, là 9 pixel dưới gầm bus, phải lọc bỏ.
- Cần cải thiện kịch bản: Đặt ngưỡng lọc theo diện tích tối thiểu (ví dụ 20×20 px) và visibility tối thiểu 0.3 để bỏ các nhãn như car #2. Đưa xe con vào làn phía trước thay vì đỗ lệch bên trái. Tăng mưa lên khoảng 80.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh trong hầm hoặc gara: trần bê tông, đèn huỳnh quang gắn tường, tường gạch trắng bên phải, một trụ bê tông lớn bên trái che đuôi xe bus. Không có bầu trời, không có mưa, hoàn toàn sai S-01 (đêm mưa ngoài đường). Người đi bộ băng ngang trước đầu xe bus, bus nằm ngang. Không có ô tô.
- Nhận xét nhãn: Bus box 552×249 tại (230,74), visibility 0.862, bus bị trụ bê tông che phần đuôi, mask bám đúng phần nhìn thấy nhưng box vẫn bao cả vùng bị che. Person box 44×137 tại (574,208), visibility 1.0, sát vật. Nhãn đúng nhưng ảnh không phù hợp cho cảnh đường phố.
- Cần cải thiện kịch bản: Loại các điểm spawn trong hầm và gara, giống ảnh 08. Thêm bước kiểm tra tự động: nếu không có bầu trời trong khung thì bỏ frame. Giữ một vài ảnh trụ che bus nhưng đặt ở ngoài trời, ví dụ cột đèn hoặc cột cầu.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Cảnh sáng hơn hẳn các ảnh chập tối khác, nằm dưới cầu vượt có dầm thép gỉ, không thấy bầu trời. Bên trái là bụi cây và ghế đá, bên phải là nhà gạch đỏ có cửa kính xanh. Mặt đường ướt có vệt phản chiếu nhưng không thấy hạt mưa. Người đi bộ băng ngang ở giữa trước bus, đúng S-01, bus nằm ngang và rất gần camera (box 683×282). Không có ô tô.
- Nhận xét nhãn: Bus box 683×282 tại (159,51), visibility 0.984. Person box 49×153 tại (485,206), visibility 1.0, sát vật. Chỉ 2 đối tượng trong dữ liệu, không có nhãn thừa hay thiếu. Nhãn đúng.
- Cần cải thiện kịch bản: Giảm độ sáng nền, hạ mặt trời xuống −8° như S-01 vì cảnh sáng hơn ảnh 22 và 24. Đổi sang nền khác vì cầu vượt dầm thép lặp lại ở ảnh 20, 21 và 26. Lùi bus ra xa, thêm xe con, tăng mưa lên khoảng 80.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh trong gara tối, một trụ bê tông lớn ở giữa che gần hết thân bus, chỉ còn đầu xe và một đoạn đuôi nhìn thấy. Người đi bộ đứng ngay sau trụ, gần như hòa vào bóng tối và rất khó thấy bằng mắt. Không có bầu trời, không mưa, không đúng S-01. Đây là ca che khuất mạnh nhất lô.
- Nhận xét nhãn: Bus box 628×274 tại (109,59), visibility 0.66, thấp nhất lô, khoảng 34% thân bus bị trụ che, box vẫn bao cả đoạn bị che nên lớn hơn phần thấy thực tế. Person box 53×150 tại (304,207), visibility 1.0, nhưng người nằm trong vùng tối nên model rất khó nhận. Nhãn vis=1.0 nhưng độ khó thực tế cao. Cần lọc ảnh này khỏi tập huấn luyện thường và chỉ giữ làm ca khó.
- Cần cải thiện kịch bản: Loại điểm spawn trong gara. Tạo ca che khuất tương tự ngoài trời bằng cột đèn, trụ cầu hoặc xe tải đỗ, người ló một nửa ra khỏi vật che, có đủ ánh sáng đèn đường để nhìn thấy người.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đêm, đây là ảnh tối và gần với S-01 nhất về ánh sáng: nền tối, mặt đường ướt phản chiếu đỏ, vạch qua đường trắng nổi rõ, có sương mù. Vẫn không thấy hạt mưa. Người đi bộ đang băng qua vạch sang đường trước cửa bus, đúng ý đồ. Bus nằm ngang. Có một xe đỏ nhỏ phía xa sau đầu bus, bị bus che một phần.
- Nhận xét nhãn: Bus box 547×248 tại (145,69), visibility 0.987. Person box 33×117 tại (538,211), visibility 1.0, hẹp do dáng nghiêng, sát vật. Xe đỏ (car #6) box 57×36 tại (664,235), visibility 0.457, đúng, giữ được. Car #2 chỉ 3×3 px, visibility 0.002, là 7 pixel dưới gầm bus, phải lọc bỏ.
- Cần cải thiện kịch bản: Ảnh này nên dùng làm mẫu ánh sáng. Cần tăng mưa lên khoảng 80 để có hạt mưa thật, đưa xe con vào làn phía trước bus, lọc nhãn car #2.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Chập tối, dưới cầu vượt dầm thép gỉ, hai bên là nhà gạch đỏ, đường ướt phản chiếu, vạch vàng đôi, không thấy hạt mưa. Người đi bộ băng ngang ở giữa trước cửa bus, đúng S-01. Bus nằm ngang, bánh trước hơi nhô ra khỏi mặt đường. Xa phía sau có một xe rất nhỏ, gần như không nhìn thấy bằng mắt.
- Nhận xét nhãn: Bus box 654×279 tại (211,52), visibility 0.987. Person box 48×146 tại (482,209), visibility 1.0, sát vật. Car #4 chỉ 9×4 px tại (113,230) nhưng visibility 1.0, là xe ở rất xa, quá nhỏ (dưới 20×20 px), nên lọc bỏ theo quy tắc kích thước tối thiểu dù visibility cao.
- Cần cải thiện kịch bản: Nền cầu vượt dầm thép lặp lại ở ảnh 20, 21, 23 nên đổi điểm spawn. Lọc nhãn theo kích thước tối thiểu, không chỉ theo visibility. Tăng mưa lên khoảng 80, thêm xe con ở gần.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đêm, một bức tường tối lớn chiếm gần nửa trái ảnh che đuôi bus, chỉ còn phần đầu bus và tường đá bên phải. Mặt đường ướt tối, không thấy hạt mưa. Người đi bộ đứng sát bức tường trước bánh trước bus, nằm gần hoàn toàn trong bóng tối nên khó thấy. Bus nằm ngang. Không có ô tô.
- Nhận xét nhãn: Bus box 492×243 tại (342,78), visibility 0.797, bus bị tường che khoảng 20%, mask bám phần nhìn thấy nhưng box vẫn bao cả phần bị che. Person box 29×131 tại (383,209), visibility 1.0 nhưng người rất tối, nhãn đúng, model rất khó nhận. Ảnh này giống ảnh 24 về dạng ca khó.
- Cần cải thiện kịch bản: Giữ lại một ít ảnh kiểu này làm ca khó nhưng phải có đủ ánh sáng đèn đường chiếu vào người. Tránh đặt bus sát tường cao. Tăng mưa lên khoảng 80, thêm xe con.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Chập tối, tòa nhà cao tầng ở bên phải có cửa cuốn, trụ đèn, mặt đường xám ướt nhẹ, không thấy hạt mưa. Người chính đứng sát đầu bus bên phải, quay về phía camera và nhìn thẳng, không phải đang băng ngang. Xa bên phải có thêm một người mặc áo sơ mi caro, đứng im, khá nhỏ. Không có ô tô. Bus nằm ngang, hơi lệch về bên trái.
- Nhận xét nhãn: Bus box 670×274 tại (97,61), visibility 0.98. Person #3 box 53×152 tại (665,206), visibility 1.0. Person #29 box 40×92 tại (904,207), visibility 0.999, ở xa nhưng vẫn lớn hơn 20×20 px nên giữ. Hai người đều có nhãn đúng, đủ. Đây là ảnh có người xa hiếm gặp trong lô.
- Cần cải thiện kịch bản: Cần nhiều người ở xa hơn như người này để đa dạng khoảng cách. Người chính nên đi ngang chứ không đứng hướng về camera. Thêm xe con, tăng mưa lên khoảng 80.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Chập tối, trời xám, cây lớn bên trái, đèn giao thông đỏ ở mép phải, nhà xa với container xanh, cột đèn lớn che sát đầu xe bus bên phải. Mặt đường xám ướt nhẹ, không thấy hạt mưa. Người đi bộ băng ngang ở giữa trước bánh trước bus, quay sang phải, đúng S-01. Bus nằm ngang. Không có ô tô.
- Nhận xét nhãn: Bus box 598×245 tại (227,75), visibility 0.982. Person box 40×131 tại (404,209), visibility 1.0, sát vật. Cột đèn chắn một phần bus nhưng visibility vẫn cao. Không có nhãn thừa hay thiếu. Nhãn đúng.
- Cần cải thiện kịch bản: Thêm xe con phía trước theo S-01. Tăng mưa lên khoảng 80. Thêm người ló ra sau cột đèn hoặc sau bus để tạo ca che khuất tự nhiên ngoài trời.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đêm, bên phải là tường đá có vệt đèn sáng gắt, bên trái là cột đèn đường, hàng cây và hàng rào cam ở xa. Đường xám ướt nhẹ, có sương mỏng, không thấy hạt mưa. Bus nằm ngang, khoảng cách hợp lý hơn nhiều ảnh khác (box 539×226). Người đi bộ băng ngang ở phía phải, sát cửa xe bus, quay sang phải. Không có ô tô thấy được, chỉ có một vệt xe dưới gầm bus.
- Nhận xét nhãn: Bus box 539×226 tại (275,89), visibility 0.985. Person box 38×117 tại (599,211), visibility 1.0, sát vật. Car #2 box 81×11 tại (295,278), visibility 0.094, là vệt gầm xe rất mỏng, nên lọc bỏ (kích thước và visibility đều dưới ngưỡng). Không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe con phía trước bus, tăng mưa lên khoảng 80. Nền tường đá và cột đèn này lặp lại với ảnh 02, 04, 13, 15, cần đổi điểm spawn.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Mưa gần như không thấy ở toàn bộ 30 ảnh** (30/30). Mặt đường chỉ ướt nhẹ, có vệt phản chiếu, nhưng không có hạt mưa trong không khí, không tương xứng với mưa 42 của S-01. Lô thực chất là cảnh chập tối sương nhẹ, không phải đêm mưa.
  2. **Thiếu ô tô trong khung ở 24/30 ảnh.** S-01 yêu cầu một xe con phía trước, nhưng chỉ có ảnh 04, 07, 13, 14, 21, 25 là có xe con thật sự nhìn thấy (đều đỗ bên lề hoặc bị bus che một phần, không có xe nào ở làn phía trước bus). Các ảnh còn lại chỉ có nhãn xe dạng vệt dưới gầm bus hoặc bbox null. Với mật độ yêu cầu tối đa 40 xe, đường thực tế gần như trống.
  3. **Nền lặp lại, điểm spawn xấu và bus đặt quá gần camera.** Nền cầu vượt dầm thép gỉ lặp ở ảnh 20, 21, 23, 26; nền tường đá có vệt đèn lặp ở 02, 04, 13, 15, 30. Ba ảnh 08, 22, 24 nằm trong hầm hoặc gara, sai hẳn môi trường S-01. Bus che gần hết khung ở 05, 12, 17, 18 (box rộng 656–726 px trên ảnh 960 px), xa hơn khoảng cách 10–12 m yêu cầu. Có lỗi dựng cảnh: cây xuyên thân bus ở ảnh 02.

- Tình huống còn thiếu:
  - Trẻ em và người có vóc dáng nhỏ xuất hiện từ sau xe buýt hoặc xe đỗ (ca nguy hiểm nhất và không có ảnh nào trong lô).
  - Người khuất sau bus chỉ còn thấy một nửa hoặc đầu, có đủ ánh sáng để nhận diện (ảnh 24, 27 là ca che nhưng quá tối, đặt trong gara/tường).
  - Mưa thực sự nặng với hạt mưa, nước bắn và vệt nước trên mặt đường.
  - Nhiều người cùng lúc trên đường (chỉ ảnh 16 và 28 có người thứ hai).
  - Bối cảnh ngõ hẹp, sương mù dày, ngược sáng, giờ tan tầm đông đúc.
  - Bối cảnh đô thị Việt Nam: nhà ống, mái tôn, xe máy, hàng quán (nền CARLA toàn kiến trúc Âu Mỹ).
  - Xe buýt đỗ ven đường với người ló ra từ phía trước/sau.

- Đề xuất kịch bản cho lần chạy sau:
  | Tham số | Hiện tại | Đề xuất |
  |---|---|---|
  | Mưa | 42 | 80–90, thêm puddles 60 để có vệt nước rõ |
  | Mật độ xe | tối đa 40 xe | ép tối thiểu 15–20 xe trong bán kính 50 m quanh camera, một xe con cố định ở làn trước 5–8 m |
  | Người đi bộ | 20 | 30–40, gồm 2 trẻ em (blueprint nhỏ), 5 người được kịch bản ló ra từ sau bus |
  | Khoảng cách bus | nhiều ảnh gần hơn 10 m | chốt 10–12 m bằng spawn point cố định, kiểm tra bbox bus không quá 45% chiều ngang ảnh |
  | Điểm spawn | lặp 3 nền, dính hầm/gara | 5–6 điểm ngoài trời phân tán trên Town03/Town10, loại hầm, gara, kiểm tra va chạm cây trước khi ghi frame |
  | Ánh sáng | mặt trời −8° | giữ, nhưng thêm đèn đường chiếu người ở các ca che khuất |
  | Lọc nhãn | không | lọc box dưới 20×20 px hoặc visibility dưới 0.3 khi xuất dữ liệu huấn luyện |
