# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

Cách đọc: nhận xét nhãn dựa trên `labels_carla/objects.json` (bbox `[x, y, rộng, cao]`, visibility) và ảnh overlay. Ảnh có một xe buýt và một người (instance #3) là trường hợp chung; các đối tượng `bbox_xywh = null` là không nằm trong khung hình.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ban đêm, mặt đường ướt nhẹ, không thấy hạt mưa, nên chưa đạt "mưa 42". Xe buýt nằm ngang, chiếm khoảng 60% chiều ngang khung, đúng mô tả S-01. Người #3 đứng ngay trước thân xe, không bị che. Khung chỉ có một người và không có xe con nào, trong khi nhãn ghi 11 xe và 3 người khác đều nằm ngoài khung. Đạt phần xe buýt và người, thiếu xe con phía trước và thiếu mưa.
- Nhận xét nhãn: Box bus `[224,73,579,242]` bám sát thân và bánh xe. Box người `[528,208,42,128]`, visibility 1.00, khớp hình. Các đối tượng `null` không cần đưa vào file xuất.
- Cần cải thiện kịch bản: Tăng `wetness` và `precipitation_deposits` để mặt đường có vệt ướt rõ. Đặt ít nhất một xe con chạy trước xe ego, khoảng 15–25 m.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Mặt đường có dấu hiệu ướt, mặt đường phản chiếu đèn đường và thân xe buýt. Cây đâm xuyên xe. Người #3 đứng sát bánh sau của xe, gần chỗ bị che. Phía phải có tường trắng, bối cảnh khác các ảnh còn lại. Mưa chỉ thấy qua phản chiếu, không thấy hạt mưa.
- Nhận xét nhãn: Box bus `[96,52,659,271]` kéo lên tới cành cây ở mép trên, nên có thể lấy cả vùng không phải xe. Box người `[620,207,48,145]` đúng, visibility 1.00. Vì người đứng sát bánh xe, nên kiểm tra xem có chồng lấp không để gắn `occluded`.
- Cần cải thiện kịch bản: Giữ ảnh này làm mẫu về mặt ướt. Đổi hướng camera hoặc vị trí cây để cành không chạm nóc xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đường đô thị có đèn đường hai bên và nhà cao tầng ở xa, gần với bối cảnh S-01. Xe buýt nằm ngang, người đứng trước xe gần vạch làn. Mặt đường có ánh phản chiếu nhẹ nhưng không rõ mưa. Trong khung không có xe nào, dù nhãn ghi 5 xe (4 xe không nhìn thấy). Đạt phần xe buýt và người, thiếu xe và mưa.
- Nhận xét nhãn: Box bus `[133,75,569,240]` và box người `[394,210,40,120]` đều khớp hình, không có box thừa. Không có vật thể nhìn thấy nào bị thiếu nhãn. Bốn xe `null` nên loại.
- Cần cải thiện kịch bản: Đổi seed hoặc vị trí spawn để có một xe đi cùng chiều ở làn bên cạnh. Tăng `wetness`.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Người #3 đứng bên trái xe buýt, cạnh một gốc cây lớn. Gốc cây nằm ở mép trái xe và có thể che một phần thân xe, nên visibility của xe chỉ còn 0.93. Xe con #16 đỗ ở lề bên phải, nhìn rõ, nằm ngang. Đêm, có sương nhẹ, mặt đường khô. Đạt S-01 về xe buýt và người, có thêm xe khác.
- Nhận xét nhãn: Box bus `[175,86,533,230]` có mép trái đè lên gốc cây, nên cần kiểm tra mask có lấy nhầm cây không. Box người `[264,200,44,123]` sát hình. Box xe #16 `[774,227,129,39]`, visibility 1.00, đúng.
- Cần cải thiện kịch bản: Đổi vị trí spawn của người để không đứng sát gốc cây. Giữ ảnh này làm ca có vật cận cảnh.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt chiếm khoảng 74% chiều ngang khung (box rộng 713 px), gần camera hơn nhiều so với 10–12 m của S-01. Ước lượng khoảng 5 m (xem tổng kết). Người #3 đứng giữa đường, trước đầu xe, dễ nhận. Nền là lề đường lát gạch có bồn hoa bên phải. Không thấy mưa rõ. Chỉ có một xe con (#4) xuất hiện dưới dạng một vệt rất mỏng giữa đường.
- Nhận xét nhãn: Box xe #4 `[444,295,77,5]`, visibility 0.012, cao 5 px. Đây là nhiễu, cần loại. Box bus `[20,25,713,316]` khớp thân xe nhưng sát mép trái khung. Box người `[409,205,46,156]` đúng.
- Cần cải thiện kịch bản: Tăng khoảng cách spawn của xe buýt lên 10–12 m theo S-01, hoặc lùi camera để xe không chiếm gần hết khung.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Người #3 đứng sát phía sau cửa xe buýt, không bị che. Phía phải là dãy nhà trắng nhiều cửa sổ và điều hòa. Đường khô, ánh sáng đêm giống các ảnh khác. Đạt S-01 về ca xe buýt và người đi bộ, nhưng thời tiết chưa thể hiện mưa.
- Nhận xét nhãn: Box bus `[180,69,628,255]` khớp thân xe. Box người `[560,208,44,138]`, visibility 1.00, khớp. Không có vật nhìn thấy nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng `precipitation` và `wetness`. Đổi blueprint người đi bộ, vì người này giống hệt các ảnh khác (cùng instance #3).

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có thêm một xe con (#12) đỗ trên vỉa hè bên trái, bị cắt ở mép trái khung. Người #3 đứng trước cửa xe buýt. Nền có tòa nhà đỏ bên phải. Đêm, không thấy mưa. Có xe khác ngoài xe buýt, đạt S-01 ở điểm này.
- Nhận xét nhãn: Box xe #12 `[0,233,207,71]` bị cắt ở x = 0, nên đánh dấu truncated. Xe #7 `[428,283,82,18]` có visibility 0.18, nằm ngay chân người và cao 18 px, không rõ là xe. Nên loại. Box người `[500,211,38,119]` và box bus `[265,88,554,228]` khớp.
- Cần cải thiện kịch bản: Đẩy xe đỗ trên vỉa hè ra xa hơn hoặc bỏ. Giảm xe đứng sát làn người đi bộ để tránh box chồng lên nhau.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe buýt và người đứng trong bãi đỗ ngầm, có trần bê tông, cột và đèn huỳnh quang. Đây là cảnh khác đường phố S-01: không có mưa và không phải đường. Người #3 đứng bên trái xe. Xe con #2 bị che gần như hoàn toàn, chỉ còn một mảng nhỏ.
- Nhận xét nhãn: Box xe #2 `[240,286,38,9]`, visibility 0.03, cao 9 px. Loại. Box bus `[190,68,606,260]` khớp. Box người `[272,208,49,138]` khớp, không bị che.
- Cần cải thiện kịch bản: Lọc spawn point để xe buýt và người không vào bãi đỗ hay hầm. Chọn các điểm nằm trên đường mở.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố có đèn đường và nhà hai bên, đêm, đường hơi ướt. Người #3 đứng ngang phần sau của xe buýt, không bị che. Có thấy hạt mưa nhưng không thật lắm. Nhãn ghi hai xe con nhưng trong khung không có xe nào. Đạt S-01 về bố cục, thiếu xe và mưa.
- Nhận xét nhãn: Box bus `[107,52,614,275]` và box người `[506,209,43,133]` khớp. Các đối tượng `null` cần loại.
- Cần cải thiện kịch bản: Thêm xe con chạy phía trước camera. Tăng `wetness`.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong kiểu khu dân cư, có bãi cỏ và nhà thấp, khác với các ảnh đường thẳng. Người #3 đứng trước thân xe buýt, không bị che. Đêm, không thấy mưa. Đây là một trong những ảnh đa dạng bối cảnh nhất trong lô.
- Nhận xét nhãn: Box bus `[122,67,604,255]` và box người `[318,210,45,129]`, visibility 1.00, đều khớp. Không có vật nhìn thấy nào thiếu nhãn.
- Cần cải thiện kịch bản: Giữ bối cảnh đường cong và khu dân cư cho lô sau. Tăng mưa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đèn đường bên trái, cây lớn bên phải, hàng rào và tường phía sau. Người #3 đứng trước xe buýt, gần lề. Đường khô, đêm, không thấy mưa. Xe buýt chiếm khoảng 57% chiều ngang khung. Đạt S-01 về ca xe buýt và người.
- Nhận xét nhãn: Box bus `[157,78,544,239]`, visibility 0.989, khớp. Box người `[479,212,38,115]`, visibility 1.00, khớp. Một xe `null` cần loại.
- Cần cải thiện kịch bản: Tăng `precipitation_deposits`. Đổi blueprint người để tránh lặp.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt rất lớn trong khung (box rộng 680 px, khoảng 71% chiều ngang), gần camera. Người #3 đứng ở phần trước bên trái thân xe, sát lề trái. Cảnh có cây và tường ở bên trái. Đêm, đường khô, không thấy mưa.
- Nhận xét nhãn: Box bus `[46,32,680,302]` bao đúng thân xe nhưng rộng nhất lô, nên kiểm tra lại mép. Box người `[242,204,52,146]` khớp. Có 21 xe và 14 người `null`.
- Cần cải thiện kịch bản: Lùi xe buýt ra xa để đúng khoảng cách 10–12 m, tránh xe quá gần camera.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Mặt đường ướt, có ánh đèn phản chiếu rõ hơn đa số ảnh. Người #3 đứng giữa lòng đường, trước xe buýt. Xe con #17 nằm xa ở bên trái, gần vỉa hè, bị tối (visibility 0.27). Đây là ảnh có mưa rõ nhất sau 02.
- Nhận xét nhãn: Box bus `[242,94,533,216]` và box người `[513,221,36,113]` khớp. Box xe #17 `[222,235,23,29]` nhỏ và tối, nên xem xét lọc theo ngưỡng visibility. Box xe #2 `[256,284,80,6]`, visibility 0.028, cao 6 px. Loại.
- Cần cải thiện kịch bản: Giữ ca mưa này làm mẫu. Đặt các xe đỗ ở vỉa hè gần hơn để có xe đủ lớn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm, đường khô. Xe buýt nằm ngang, người #3 đứng trước xe, hơi lệch về phía vạch làn. Tường và hàng rào bên phải. Xe con #14 đỗ ở mép phải và bị cắt tại mép khung. Đạt S-01 về xe buýt và người, có thêm xe khác.
- Nhận xét nhãn: Box bus `[130,66,615,263]` và box người `[354,208,48,140]` khớp. Box xe #14 `[779,227,181,59]`, visibility 0.968, chạm mép phải khung (779 + 181 = 960). Nên đánh dấu truncated.
- Cần cải thiện kịch bản: Thêm chuyển động cho người để nhận diện được hướng băng qua đường. Không dùng lại người này ở các ảnh sau.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người #3 đứng sát bánh sau bên phải xe buýt, gần tường đá trắng. Xe chiếm khoảng 70% chiều ngang. Đường khô, đêm. Không có xe nào trong khung, dù nhãn ghi 30 xe. Đây là ảnh thiếu mật độ nhất lô.
- Nhận xét nhãn: Box bus `[175,86,564,230]` khớp. Box người `[650,211,38,122]`, visibility 0.999, sát bánh xe nên cần kiểm tra chồng lấp.
- Cần cải thiện kịch bản: Tăng số xe nằm trong tầm camera. Đưa người đi bộ ra vạch qua đường.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người nhìn thấy rõ. Người #3 đứng giữa lòng đường, trước cửa xe buýt. Người #7 đứng trên vỉa hè bên phải, cạnh ghế đá và thùng rác, không bị che. Đèn đường và cây ở mép phải. Mặt đường ướt có phản chiếu. Đạt S-01, trừ ca người khuất sau xe buýt.
- Nhận xét nhãn: Box bus `[142,61,629,271]`, visibility 0.978, khớp. Box người #3 `[604,207,48,145]` và người #7 `[759,187,53,187]` đều khớp.
- Cần cải thiện kịch bản: Đây là mẫu tốt cho "nhiều người". Thêm một người đứng sau xe buýt, bị che một nửa, để có ca khuất.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người #3 đứng bên trái, gần bánh trước xe buýt. Nền là khu dân cư với hàng rào gạch đỏ và lawn bên phải. Mặt đường ướt có phản chiếu nhẹ. Đêm, không thấy hạt mưa. Đạt S-01 về xe buýt và người.
- Nhận xét nhãn: Box bus `[139,39,656,298]` khớp thân xe nhưng đỉnh box cao hơn nóc xe một chút. Box người `[278,206,53,148]`, visibility 1.00, khớp.
- Cần cải thiện kịch bản: Giữ nền khu dân cư. Đổi góc camera hoặc góc spawn để người không đứng sát bánh trước.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chiếm gần 75% chiều ngang khung (box rộng 726 px), là ảnh gần camera nhất lô (ước lượng khoảng 5 m). Người #3 đứng giữa thân xe. Đèn giao thông và nhà gạch đỏ ở hai bên. Đêm, không thấy mưa.
- Nhận xét nhãn: Box bus `[102,46,726,292]` khớp. Box người `[530,205,52,163]` khớp, visibility 1.00.
- Cần cải thiện kịch bản: Lùi xe buýt ra xa để đúng 10–12 m. Đây là ảnh vượt khoảng cách mong đợi nhất.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Người #3 đứng trước phần sau xe buýt, tư thế gần như đứng yên thay vì bước. Đêm, mặt đường khô. Nền nhà và đèn đường, không có xe nào nhìn thấy, dù nhãn ghi 4 xe.
- Nhận xét nhãn: Box bus `[215,80,582,237]` khớp. Box người `[501,210,27,126]` rộng 27 px, hẹp nhưng vẫn qua ngưỡng 20 px, giữ. Ba xe và ba người `null` cần loại.
- Cần cải thiện kịch bản: Đổi tư thế người bằng animation bước đi. Thêm xe con.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dầm và cột bê tông phủ phần trên khung, nên đây là gầm cầu hoặc bãi đỗ có mái, không phải đường thoáng như S-01. Người #3 đứng trước thân xe bên phải. Ánh sáng tối, không thấy mưa.
- Nhận xét nhãn: Box bus `[150,63,594,258]`, visibility 0.986, khớp. Box người `[583,209,41,128]` khớp. Chín xe `null` nên loại.
- Cần cải thiện kịch bản: Lọc spawn point nằm dưới kết cấu có mái.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Bãi đỗ có mái với dầm bê tông trên cao. Xe con #4 đỗ bên trái, bị cắt một phần (visibility 0.58). Người #3 đứng trước xe buýt, bên trái. Không mưa.
- Nhận xét nhãn: Box bus `[161,60,687,271]` khớp. Box người `[255,206,54,154]` khớp. Box xe #4 `[49,234,129,77]`, visibility 0.58, giữ và đánh dấu truncated. Box xe #2 `[307,294,6,2]`, visibility 0.001, cao 2 px. Loại.
- Cần cải thiện kịch bản: Lọc spawn point trong bãi đỗ. Giảm xe đỗ trong khung.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Đường hầm có tường gạch trắng bên phải và tường bê tông tối bên trái, đèn trần chiếu từ xa. Xe buýt bị bóng tối che mép trái nên visibility chỉ 0.86. Người #3 đứng trước xe. Đây là cảnh hầm, lệch khỏi S-01.
- Nhận xét nhãn: Box bus `[230,74,552,249]` khớp thân xe. Visibility thấp nhưng vẫn giữ. Box người `[574,208,44,137]` khớp.
- Cần cải thiện kịch bản: Loại spawn trong hầm. Nếu muốn giữ ca hầm, ghi rõ trong báo cáo là ca khác.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Trần có dầm, bên phải là cửa hàng kính, giống khu chợ hoặc bãi có mái. Người #3 đứng trước thân xe, không bị che. Đường khô. Nhãn ghi nhiều xe và người nhưng trong khung chỉ có một người.
- Nhận xét nhãn: Box bus `[159,51,683,282]` khớp. Box người `[485,206,49,153]`, visibility 1.00, khớp. Các đối tượng `null` cần loại.
- Cần cải thiện kịch bản: Lọc các spawn nằm dưới mái. Tăng mưa.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ ngầm, có cột bê tông lớn ngay giữa khung. Trong khung có hai xe buýt: xe bên trái bị cột che một phần, xe bên phải lớn và gần camera. Người #3 đứng trước cột, bên trái. Đây là lỗi kịch bản: S-01 chỉ có một xe buýt, và cảnh là bãi ngầm.
- Nhận xét nhãn: Chỉ có một box bus `[109,59,628,274]` bao cả hai xe. Hoặc nhãn gộp hai xe thành một, hoặc xe thứ hai không được gán nhãn. Visibility 0.66. Box người `[304,207,53,150]` khớp, visibility 1.00 nhưng đứng trước cột, cần đánh dấu che khuất nếu có.
- Cần cải thiện kịch bản: Loại ảnh này khỏi lô hoặc tách thành hai instance nếu giữ. Lọc spawn trong bãi đỗ ngầm.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đường có vạch qua đường ngay trước xe buýt. Đây là ảnh gần nhất với "người băng qua đường" của S-01. Trời tối, có sương nhẹ làm nền mờ, mặt đường ướt. Người #3 đứng trên vạch qua đường trước xe. Xe con #4 đỗ bên phải, bị xe buýt che một phần (visibility 0.46).
- Nhận xét nhãn: Box bus `[145,69,547,248]` khớp. Box người `[538,211,33,117]` khớp. Box xe #4 `[664,235,57,36]`, visibility 0.46, giữ. Box xe #2 `[294,283,3,3]`, visibility 0.002, 3×3 px. Loại.
- Cần cải thiện kịch bản: Tăng số ca người băng qua tại vạch như ảnh này. Đưa xe con #4 ra khỏi vùng bị che.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Trần có kết cấu bê tông và dầm, tòa nhà bên phải, nằm trong khu vực có mái. Người #3 đứng trước thân xe, sát cửa. Xe con #4 ở xa bên trái chỉ là vệt nhỏ. Đường khô, không mưa.
- Nhận xét nhãn: Box bus `[211,52,654,279]` khớp. Box người `[482,209,48,146]` khớp. Box xe #4 `[113,230,9,4]` quá nhỏ (9×4 px) dù visibility 1.00 nên loại: visibility không đo kích thước.
- Cần cải thiện kịch bản: Lọc spawn trong khu có mái. Thêm xe con trên đường thoáng để có xe đủ lớn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ngõ rất tối, tường đen bên trái chiếm gần nửa khung. Xe buýt nằm ở nửa phải và bị tối (visibility 0.80). Người #3 đứng sát mép tường, rất khó thấy. Đây là ngõ hẹp, không phải đường như S-01. Trời tối quá để đánh giá mưa.
- Nhận xét nhãn: Box bus `[342,78,492,243]`, visibility 0.80, dựa vào đường viền yếu. Box người `[383,209,29,131]` khớp nhưng nằm trong vùng tối, nên gắn tag low-light.
- Cần cải thiện kịch bản: Không dùng ca ngõ tối làm ca chuẩn. Có thể giữ làm ca khó với tag riêng. Tăng đèn đường cho cảnh đêm.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đây là ảnh có hai người nhìn thấy: #3 sát đuôi xe buýt và #29 xa bên phải trên vỉa hè. Đường có vạch rõ, đêm, khô. Nhãn ghi 22 xe và 15 người nhưng trong khung chỉ thấy 2 người và 0 xe.
- Nhận xét nhãn: Box bus `[97,61,670,274]` khớp. Box người #3 `[665,206,53,152]` khớp. Box người #29 `[904,207,40,92]`, visibility 0.999, nhỏ nhưng hợp lệ. Các đối tượng `null` cần loại.
- Cần cải thiện kịch bản: Đặt thêm người đi bộ trên vỉa hè gần camera. Tăng số xe trong khung.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đêm, khô. Nền có cây bên trái và nhà bên phải. Xe buýt chiếm khoảng 65% chiều ngang. Người #3 đứng trước thân xe, không bị che. Không thấy xe khác, dù nhãn ghi 8 xe.
- Nhận xét nhãn: Box bus `[227,75,598,245]` khớp. Box người `[404,209,40,131]`, visibility 1.00, khớp. Các đối tượng `null` cần loại.
- Cần cải thiện kịch bản: Thêm mưa và phản chiếu mặt đường. Đặt thêm xe chạy trên làn gần camera.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt nằm ở giữa khung hơi lệch phải, người #3 đứng trước thân xe bên phải. Xe con #2 bị xe buýt che gần hết, chỉ còn dải tối phía dưới thân xe (visibility 0.094). Đêm, đường ướt nhẹ. Đạt S-01 về xe buýt và người.
- Nhận xét nhãn: Box xe #2 `[295,278,81,11]`, cao 11 px, visibility 0.094. Loại. Box bus `[275,89,539,226]` khớp. Box người `[599,211,38,117]` khớp.
- Cần cải thiện kịch bản: Đẩy xe con ra khỏi phía sau xe buýt để nhìn được. Giảm số xe `null`.

## Tổng kết cả lô

**Thống kê nhãn (30 ảnh, 533 instance):** cả 30 ảnh đều có ít nhất một đối tượng `bbox_xywh = null`, tức không nằm trong khung. Nhãn ghi 322 xe và 181 người, nhưng mỗi ảnh chỉ thấy tối đa 2 xe và 2 người. Có 8 ảnh có box cao hoặc rộng dưới 20 px (2b359456, 3c3a5540, 40394169, 659549ba, a3cc7d29, cac46a37, d5f2d73a, f49a4e3a). Có 6 ảnh có box visibility dưới 0,1 (2b359456, 40394169, 659549ba, a3cc7d29, cac46a37, f49a4e3a).

**Khoảng cách xe buýt (ước lượng):** nếu xe dài khoảng 7,7 m, FOV ngang 90° và xe vuông góc với camera, thì bề rộng box 533–726 px cho khoảng 5–7 m. Gần hơn 10–12 m của S-01. Đây chỉ là ước lượng từ box, không phải đo đạc.

- 3 vấn đề lặp lại nhiều nhất:
  1. **Nhãn có nhiều đối tượng ảo và box nhỏ.** Hầu hết instance xe và người không nằm trong khung nhưng vẫn có trong file. Có box dưới 20 px hoặc visibility dưới 0,1. Ca ba18d40f có một box bus bao hai xe. Cần lọc khi xuất nhãn.
  2. **Bối cảnh lặp và lệch kịch bản.** Cùng một xe buýt CARLA, cùng một người (instance #3) đứng gần giữa khung, cùng camera. Có 7 ảnh là bãi đỗ ngầm, gầm, hầm hoặc khu có mái (40394169, a3cc7d29, aa16401a, b5167bd2, ba18d40f, d5f2d73a, a126bc19), và một ngõ tối (dc597ecd). Chỉ 1/30 ảnh (cac46a37) có người rõ trên vạch qua đường.
  3. **Mưa và mật độ không đạt S-01.** Mưa 42 hầu như không thấy hạt mưa. Chỉ có phản chiếu đèn hoặc mặt đường ướt ở một số ảnh (0043cbf5, 097fbf54, 4cdef839, 659549ba, 8ebd5b5d, cac46a37, f49a4e3a), và chỉ 659549ba có vệt ướt rõ. Mật độ thấp: không có ảnh nào có xe con chạy rõ phía trước xe buýt, và gần như không có người khuất sau xe.

- Tình huống còn thiếu:
  - Người băng qua đường rõ ràng, nhiều frame (chỉ 1/30 có vạch qua đường).
  - Người khuất một nửa sau xe buýt, để kiểm chứng visibility thấp.
  - Đường thoáng, mặt đường ướt rõ, mưa thấy được.
  - Xe con đi trước xe buýt, và xe đi ngược chiều.
  - Bối cảnh khác đêm: chạng vạng, hoặc ban ngày như kịch bản nhóm G3.

- Đề xuất kịch bản cho lần chạy sau:
  1. **Spawn:** chỉ chọn điểm trên đường mở của Town03, loại bãi đỗ, hầm, gầm và ngõ.
  2. **Thời tiết:** tăng `wetness` và `precipitation_deposits` để mặt đường ướt rõ, rồi kiểm tra lại mưa thấy được trên ảnh trước khi chạy hàng loạt.
  3. **Khoảng cách:** đặt xe buýt cách ego 10–12 m như S-01, hoặc lùi camera để xe chiếm khoảng 40–50% chiều ngang khung.
  4. **Mật độ:** đặt một xe con cách xe ego 15–25 m, cùng chiều. Giảm số xe và người ngoài khung, vì chúng chỉ làm nhãn nhiễu.
  5. **Người:** đổi blueprint giữa các frame, tạo ca băng qua tại vạch và ca khuất sau xe buýt.
  6. **Xuất nhãn:** bỏ bbox `null`, bỏ box cao hoặc rộng dưới 20 px, bỏ visibility dưới 0,1. Với xe, nên đánh dấu truncated khi chạm mép khung.
  7. **Đa dạng seed:** chạy nhiều seed thay vì một seed (1729) để tránh lặp cùng người và cùng góc.
