# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối, mặt đường phản sáng loang, nhà nhiều tầng bên trái; xe buýt chắn ngang cả phần đường trước camera, người đi bộ ở giữa lệch phải. Đạt bố cục chính S-01 nhưng mưa rơi không rõ và đường vắng.
- Nhận xét nhãn: Bus #1 (579×242, vis 98,6%) và person #3 (42×128, vis 100%) có box sát biên nhìn thấy, mask tách người khỏi thân xe. Không thấy vật thể mục tiêu rõ ràng bị bỏ nhãn trên overlay; giữ cả hai.
- Cần cải thiện kịch bản: Thêm mưa mức 70 và thay khoảng cách bus 10–12 m thành các mức 8, 15, 20 m; lấy thêm frame người mới ló ra ở đầu xe.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cành lá che góc trên trái xe buýt, đèn đường sáng phía trên, tường đá bên phải. Người đã đi tới gần đầu bus và hiện đủ hình thể; bầu trời tối nhưng hạt mưa không nổi bật.
- Nhận xét nhãn: Bus #1 vis 93,8%, mask có vùng khuyết tại lá cây, box vẫn bao phần xe còn thấy; person #3 48×145 vis 100%, giữ. Không có car nhìn thấy rõ trong overlay.
- Cần cải thiện kịch bản: Thay vị trí spawn tránh cây cắt thân xe ở các ca chuẩn; giữ một nhánh thử nghiệm có cây che và thêm người bước ra từ đầu xe với vis 30–70%.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ rộng có cột đèn, nền chung cư xa; bus ngang đường, người ở gần vạch vàng giữa ảnh. Bố cục đúng S-01 nhưng mật độ thấp, không thấy mưa rõ.
- Nhận xét nhãn: Bus #1 569×240 vis 98,7%, person #3 40×120 vis 99,9%; biên mask/box nhìn chung sát bánh xe và người, giữ. Chưa thấy car đủ rõ để kết luận thiếu nhãn.
- Cần cải thiện kịch bản: Tăng lưu lượng xe tại giao lộ bằng spawn có kiểm soát trong FOV, thêm 3–5 xe ở làn bên và lấy frame người từ hai hướng.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây sát lề che phần sau bus, ánh đèn phản trên tường đá; người đứng/đi bên trái thân xe, có ô tô xa ở nhánh đường phải. Đạt bố cục đêm, nhưng mưa chưa rõ.
- Nhận xét nhãn: Bus #1 vis 92,6%, mask tránh vùng cây che; person #3 44×123 vis 100%; car #16 129×39 vis 100% ở phải có mask và box rõ. Giữ cả ba.
- Cần cải thiện kịch bản: Đổi vị trí cây/xe để tạo mức che người 30–60%; thêm xe đi từ nhánh phải và thay cường độ đèn để tạo chênh sáng.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus rất lớn gần camera, phía phải là vỉa hè có chậu hoa, người ở giữa lối xe. Mặt đường phản sáng nhẹ; RGB cho thấy vật đỏ dạng phương tiện phía sau đầu bus, cần xác minh lớp và phần nhìn thấy.
- Nhận xét nhãn: Bus #1 713×316 vis 98,7% và person #3 46×156 vis 99,9% sát phần thấy. Car #4 chỉ 77×5 vis 1,2% dưới gầm, đề xuất lọc detection thường. Vật đỏ phía phải không có box rõ trên overlay: cần đối chiếu actor/mask, chưa khẳng định thiếu nhãn.
- Cần cải thiện kịch bản: Tăng khoảng cách bus lên 15–20 m, đặt xe phụ ở vị trí lộ rõ phía đầu xe; kiểm tra va chạm với lề và tăng mưa để dễ nhận biết.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong có tường và nhà bên phải, bus ngang làn, người lệch phải ở gần giữa thân xe. Trời tối, mặt đường hơi bóng nhưng thiếu dấu hiệu mưa mạnh.
- Nhận xét nhãn: Bus #1 628×255 vis 98,5%, person #3 44×138 vis 100%; box và mask nhìn chung sát, giữ. Không có car nhìn thấy đủ rõ.
- Cần cải thiện kịch bản: Đặt bus theo góc 30–60° với hướng camera thay vì luôn ngang, thử đường cong với người đi ra từ vùng khuất của đầu xe.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có ô tô lớn sát mép trái, xe buýt ở giữa, người ở bên phải tâm ảnh; phản chiếu ánh đỏ trên mặt đường gần gầm xe. Đa dạng hơn đa số lô nhưng mưa vẫn khó nhận thấy.
- Nhận xét nhãn: Bus #1 vis 98,6%, person #3 vis 100% sát vật; car #12 207×71 vis 93,5% chạm biên trái, giữ như ca cắt khung. Car #7 82×18 vis 18,3% chỉ lộ dưới gầm, lọc khỏi detection thường hoặc đánh dấu ca khó.
- Cần cải thiện kịch bản: Thêm xe cắt ngang ở mép trái với nhiều mức truncation, bố trí xe sau bus lộ 30–80% thay vì chỉ vài pixel.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh dưới cầu/hầm, cột lớn trái, tường gạch trắng sáng phải, mặt đường phản chiếu rõ. Người bên trái bus; ánh sáng nhân tạo làm cảnh khác đêm mưa ngoài trời.
- Nhận xét nhãn: Bus #1 606×260 vis 98,6%, person #3 49×138 vis 100%, giữ. Car #2 38×9 vis 3,1% gần gầm sau bus, mask rất nhỏ nên lọc cho detection thường.
- Cần cải thiện kịch bản: Tách cảnh hầm thành biến thể riêng, giảm độ sáng đèn hầm, lấy thêm frame người đi ra từ cột và ô tô lộ rõ sau bus.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Nhà trắng nhiều cửa sổ bên phải, mặt đường rộng, người đi qua vạch làn gần giữa-phải. Xe buýt chắn đường đúng S-01, nhưng bối cảnh sáng đều và vắng xe.
- Nhận xét nhãn: Bus #1 614×275 vis 98,8%, person #3 43×133 vis 100%; box bao phần thấy kể cả gương, mask không lấn rõ sang người. Giữ hai nhãn.
- Cần cải thiện kịch bản: Thử mưa 75 với đèn đường giảm sáng, thêm xe phía xa và người có trang phục tối để tăng độ khó.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong khu dân cư có bãi cỏ và cây tối bên phải, bus cắt ngang đoạn cong; người ở phía trái thân xe. Không có giao thông khác rõ ràng, mưa chưa nổi bật.
- Nhận xét nhãn: Bus #1 604×255 vis 98%, person #3 45×129 vis 100%; hai mask và box tách được, giữ. Không thấy đối tượng đủ rõ bị thiếu nhãn trên overlay.
- Cần cải thiện kịch bản: Thêm xe đi ngược chiều theo đường cong, đặt người xuất phát từ lề cỏ và lấy frame bước ra sau bus; thay seed để đa dạng nền.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng có đèn đường, tường gạch và cây bên phải; mặt đường có mảng phản sáng phía trái. Bus ngang đường, người đi giữa hai làn, thiếu xe phụ.
- Nhận xét nhãn: Bus #1 544×239 vis 98,9%, person #3 38×115 vis 100%, mask bám hình thể nhìn thấy; giữ. Không có box car.
- Cần cải thiện kịch bản: Tăng khoảng cách người từ camera, thêm người có áo mưa/ô và xe chạy xa để thử detection trong mưa lớn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Khu nhà cao tầng và cửa cuốn bên phải, bus chiếm nhiều khung hình về trái; người đi gần bánh sau, vạch vàng dưới chân. Trời tối nhưng phản sáng khá đều, đường vắng.
- Nhận xét nhãn: Bus #1 680×302 vis 97,8%, person #3 52×146 vis 100%; vùng box chồng nhau do người trước xe, mask tách lớp đúng về hình học. Giữ.
- Cần cải thiện kịch bản: Đổi góc bus thành 45° và khoảng cách 15 m, lấy người ở phía đuôi xe với các mức che 25%, 50%, 75%.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đèn đường đôi phía trái và vùng sáng gắt trên tường đá phải; bus chắn ngang, người giữa-phải. Hai phần ô tô lộ ở cạnh trái và dưới thân bus, tạo ca che khuất.
- Nhận xét nhãn: Bus #1 vis 98,9%, person #3 vis 100%, giữ. Car #2 80×6 vis 2,8% nên lọc. Car #17 23×29 vis 26,5% ở mép sau bus: giữ trong tập khó nếu nhận ra được xe, không coi box nhỏ là lỗi tự động.
- Cần cải thiện kịch bản: Tạo các mức lộ xe sau bus 10–80%, bổ sung người bị khuất ở cùng vị trí, điều chỉnh cường độ đèn chiếu tường để tránh nền quá sáng.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tường đá và đèn hắt phía phải, ô tô xuất hiện sát biên phải; người băng trước phần sau bus. Cảnh đêm phù hợp, mặt đường ít dấu mưa rõ.
- Nhận xét nhãn: Bus #1 615×263 vis 98,7%, person #3 48×140 vis 100%; car #14 181×59 vis 96,8% chạm biên phải, giữ phần nhìn thấy và lưu ý cắt khung.
- Cần cải thiện kịch bản: Cho xe phụ đi vào/ra FOV qua nhánh phải, lấy các frame truncation khác nhau, tăng mưa lên 65–80.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Vỉa hè rộng bên trái, tường đá dài bên phải, bus chắn ngang và người gần đầu bus bên phải ảnh. Mặt đường phản sáng, không có car rõ.
- Nhận xét nhãn: Bus #1 564×230 vis 98,1%, person #3 38×122 vis 99,9%; mask phân biệt người trước xe và biên xe, giữ.
- Cần cải thiện kịch bản: Dịch điểm bắt đầu người sang phía sau đầu bus để tạo giai đoạn mới ló ra, thử nhiều chiều đi và khoảng cách camera.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường dân cư có ghế băng, bụi cây và người thứ hai trên vỉa hè phải; người chính gần đầu xe buýt. Có độ đa dạng người tốt hơn nhưng cả hai vẫn thấy gần trọn vẹn.
- Nhận xét nhãn: Bus #1 vis 97,8%, person #3 48×145 vis 99,9% và #7 53×187 vis 100%. Hai mask người tách riêng, box #7 sát phần thấy, giữ cả ba; không có car rõ.
- Cần cải thiện kịch bản: Thêm 2–3 người đi bộ trên vỉa hè, một người bị bus che một phần, thay trang phục và hướng nhìn; tránh để tất cả người cùng đứng rõ.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường có tường gạch và mái nhà bên phải, xe buýt lớn chiếm nhiều chiều ngang, người phía trái gần vạch vàng. Có phản sáng mặt đường nhưng mưa không rõ.
- Nhận xét nhãn: Bus #1 656×298 vis 98,4%, person #3 53×148 vis 100%; box và mask sát phần nhìn thấy, giữ. Không có car có box.
- Cần cải thiện kịch bản: Giảm kích thước biểu kiến bus bằng khoảng cách 18–25 m, thêm người xuất phát sau đuôi xe và thêm giao thông ở làn đối diện.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus rất rộng, phía phải có hàng rào trắng và cây; người ở gần trung tâm, mũi tên rẽ trên đường và vùng phản sáng đèn. Cảnh đúng bố cục nhưng thiếu các mức khoảng cách và mưa rõ.
- Nhận xét nhãn: Bus #1 726×292 vis 98,6%, person #3 52×163 vis 100%; mask và box bám vật, giữ. Không thấy ô tô rõ.
- Cần cải thiện kịch bản: Thử FOV 80/100/110° và khoảng cách 10/20 m, bổ sung người băng qua từ vị trí xa hơn để cân bằng tỷ lệ vật thể.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ có nhiều đèn tín hiệu đỏ và dãy nhà thấp; bus ngang ngay vùng giao nhau, người nhỏ/hẹp ở giữa. Không thể xác định pha đèn áp dụng cho bus chỉ từ ảnh; mưa chưa rõ.
- Nhận xét nhãn: Bus #1 582×237 vis 98,8%, person #3 27×126 vis 100%. Box người hẹp theo dáng nghiêng, mask phù hợp; giữ, không lọc chỉ vì hẹp. Không có car rõ.
- Cần cải thiện kịch bản: Đa dạng pha đèn tín hiệu, hướng băng qua và các tư thế người, bổ sung xe chờ ở nút giao.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Kết cấu dầm phía trên, cột cầu bên phải, đèn hắt sáng mặt đường; bus nằm ngang và người gần đầu xe. Bối cảnh dưới kết cấu che trời nên không thể xác nhận lượng mưa từ ảnh.
- Nhận xét nhãn: Bus #1 594×258 vis 98,6%, person #3 41×128 vis 100%; box/mask nhìn chung sát, giữ.
- Cần cải thiện kịch bản: Thêm điểm spawn ngoài cầu và dưới cầu riêng biệt, cho người đi qua vùng chuyển sáng–tối và xuất hiện cạnh cột.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ dưới kết cấu cầu, xe con có đèn sáng lộ bên trái bus, người ở gần bánh sau; RGB cho thấy người và mặt trước xe rõ. Có phản xạ mặt đường nhưng không rõ hạt mưa.
- Nhận xét nhãn: Bus #1 vis 98,5% và person #3 vis 100%, giữ. Car #4 129×77 vis 58% lộ mặt trước, giữ ca che một phần. Car #2 6×2 vis 0,1% dưới gầm, lọc khỏi detection thường.
- Cần cải thiện kịch bản: Cho car #4 xuất hiện ở nhiều góc và mức che, bổ sung người vừa ló khỏi sau xe với vis 20–80%; lấy thêm frame ở pha đèn khác.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm có cột/tường lớn tối bên trái che đuôi bus, đèn hầm sáng bên phải; người ở đầu xe. Đạt ca xe chắn đường nhưng ánh sáng khác cảnh ngoài trời mưa.
- Nhận xét nhãn: Bus #1 552×249 vis 86,2%: mask không phủ phần cột, box bao cực trị phần xe còn thấy; person #3 44×137 vis 100%. Giữ ca bus bị che.
- Cần cải thiện kịch bản: Dịch cột và đường đi của người để tạo các frame người bị che bởi cột 20–60%; thử đèn hầm yếu và mạnh.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dầm cầu sáng phía trên, nhà gạch phải, ghế băng/cây trái; bus chiếm gần hết đường, người ở giữa. Mặt đường phản sáng tương đối mạnh, mưa không thấy rõ dưới cầu.
- Nhận xét nhãn: Bus #1 683×282 vis 98,4%, person #3 49×153 vis 100%; box và mask sát, giữ. Không có xe phụ rõ.
- Cần cải thiện kịch bản: Thử thay hướng bus và vị trí người ra khỏi bóng cầu, thêm 1–2 ô tô ở phía trước hoặc nhánh bên.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột cầu lớn ở giữa che phần thân bus; RGB cho thấy người rất tối trước nền cột, mặt đường tối, đèn hầm sáng bên phải. Đây là ca tương phản thấp khác với đêm mưa ngoài trời.
- Nhận xét nhãn: Bus #1 628×274 vis 66%; mask tách hai phần xe ở hai bên cột, box bao cả hai phần nên chứa cột là bình thường. Person #3 53×150 vis 100% nhưng rất khó nhận diện trong RGB; giữ ca khó, không nhầm độ tối với che hình học.
- Cần cải thiện kịch bản: Kiểm tra vị trí actor và cột để tránh bố cục thiếu hợp lý; lấy thêm frame người từ sau cột, thử đèn xe bật/tắt và ánh sáng hầm ở nhiều mức.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Vạch sang đường rõ ở tiền cảnh, cảnh tối với cây và nhà thấp, người gần đầu xe buýt; một phần xe con lộ phía phải. Mặt đường tối và ít phản chiếu rõ.
- Nhận xét nhãn: Bus #1 vis 98,7%, person #3 vis 100%, giữ. Car #2 3×3 vis 0,2% gần bánh sau, lọc. Car #6 57×36 vis 45,7% lộ bên phải, giữ như ca che một phần nếu nhìn nhận diện được.
- Cần cải thiện kịch bản: Đặt người qua đúng vùng vạch sang đường, lấy nhiều vị trí xe con so với đầu bus, tăng mưa và phản xạ trên vạch.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường dưới dầm cầu với nhiều đèn và cột lặp về phía xa; bus lớn chắn ngang, người ở giữa, có dấu hiệu ô tô rất xa bên trái. Mặt đường sáng loang.
- Nhận xét nhãn: Bus #1 654×279 vis 98,7%, person #3 48×146 vis 100%; giữ. Car #4 9×4 dù vis 100% nhưng quá nhỏ để nhận diện, nên lọc khỏi detection thường.
- Cần cải thiện kịch bản: Tạo xe phụ tại khoảng cách 15–40 m để đủ kích thước; vẫn lưu ca vật thể cực xa trong tập đánh giá riêng, thêm góc bus xiên.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tường tối lớn ở trái che một phần xe buýt; RGB cho thấy người trước bánh sau rất khó phân biệt do ánh sáng yếu, đèn hắt vào vỉa hè và tường phải. Đây là ca khó về độ tương phản.
- Nhận xét nhãn: Bus #1 492×243 vis 79,7%, mask dừng ở mép tường. Person #3 29×131 vis 100%, dù tối vẫn có hình thể trong RGB, giữ làm ca khó; không kết luận lỗi nhãn chỉ dựa vào độ tối.
- Cần cải thiện kịch bản: Thử nhiều vị trí người cạnh mép tường, cho người lần lượt bị che 25–75%, thay đèn pha và exposure để kiểm tra khả năng nhận diện ban đêm.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Dãy nhà nhiều tầng phải, bus chắn ngang, người chính gần đầu xe và người thứ hai xa hơn sát mép phải; mặt đường phản ánh sáng. Có hai người nhưng chưa có người khuất rõ.
- Nhận xét nhãn: Bus #1 vis 98%, person #3 53×152 vis 100% và #29 40×92 vis 99,9% được gán riêng, box/mask sát; giữ. Không có car rõ.
- Cần cải thiện kịch bản: Thêm 2–4 người ở nhiều độ sâu, cho một người đi từ vỉa hè phải vào đường sau đầu bus, thay màu/trang phục.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có đèn tín hiệu, cây bên trái, cột đèn và vùng sáng trên vỉa hè phải; người ở trước bánh sau bus. Mặt đường phản sáng, bố cục đúng nhưng thiếu xe phụ.
- Nhận xét nhãn: Bus #1 598×245 vis 98,2%, person #3 40×131 vis 100%; box và mask bám phần nhìn thấy, giữ. Không thấy car rõ.
- Cần cải thiện kịch bản: Tăng giao thông tại nút giao, thêm frame người qua ở các pha đèn, thử mưa 70 và góc mặt trời −15°.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đường hẹp cạnh tường đá phải có vùng chiếu sáng mạnh, bus lệch phải và người gần đầu xe, xe con chỉ lộ một dải dưới thân. Đạt bố cục chính nhưng thiếu mưa rõ.
- Nhận xét nhãn: Bus #1 539×226 vis 98,5%, person #3 38×117 vis 100%; giữ. Car #2 81×11 vis 9,4% chỉ lộ dải mỏng dưới bus, lọc khỏi detection thường.
- Cần cải thiện kịch bản: Thay vị trí bus để xe con lộ dần phía sau, lấy ca người khuất cạnh đầu xe, thêm các mức đèn pha và sương 30–60.

## Tổng kết cả lô

**Phạm vi:** 30 ảnh được chỉ định, xem trực tiếp toàn bộ overlay, đối chiếu `labels_carla/objects.json` và kiểm tra RGB gốc ở bốn ca dễ nhầm (2b359456, a3cc7d29, ba18d40f, dc597ecd). Nhận xét mask dựa trên overlay, chưa kiểm chứng từng pixel của PNG mask. Visibility là tỷ lệ hình học, không đo độ sáng; không thể xác nhận chính xác giá trị mưa, khoảng cách theo mét hoặc mật độ toàn bản đồ từ một ảnh.

| Lớp | Bản ghi | Có box | Không có box | Có box vis < 50% | Có box một cạnh < 20 px |
|---|---:|---:|---:|---:|---:|
| bus | 30 | 30 | 0 | 0 | 0 |
| person | 181 | 32 | 149 | 0 | 0 |
| car | 322 | 14 | 308 | 9 | 8 |
| Tổng | 533 | 76 | 457 | 9 | 8 |

- **3 vấn đề lặp lại nhiều nhất:** (1) Bus luôn có một chiếc nhìn thấy trong mỗi ảnh, thường gần ngang và chiếm phần lớn khung hình; person chính luôn xuất hiện rất rõ về hình học (vis 99,9–100%), 28/30 ảnh chỉ có một người nhìn thấy, chưa đủ các giai đoạn vừa ló ra. (2) Car chỉ xuất hiện có box ở 10/30 ảnh; 9/14 box có visibility dưới 50%, 8/14 có ít nhất một cạnh dưới 20 px. Nhiều box chỉ là dải pixel dưới gầm bus; đề xuất lọc các vật không thể nhận diện trong tập detection thường và giữ riêng ca khó. (3) Bối cảnh có đổi giữa giao lộ, dân cư, đường cong và hầm, nhưng kiểu bus/người lặp lại; trời tối và có phản chiếu mặt đường song mưa rơi khó thấy, nhiều cảnh dưới cầu không kiểm chứng được mưa ngoài trời. Cảnh 2b359456 có vật dạng xe ở xa chưa được xác định, cần kiểm tra actor gốc trước khi kết luận thiếu nhãn.
- **Tình huống còn thiếu:** người bị bus/cột che một phần, trẻ em và người có ngoại hình/trang phục khác nhau, người đi từ sau đầu hoặc đuôi xe, nhiều người băng qua cùng lúc; xe buýt đỗ sát lề hoặc xiên góc thay vì luôn chắn ngang; giao thông đông, xe máy và xe đạp làm vật cản; mưa lớn có hạt mưa hoặc nước bắn, sương dày, ngược sáng, đèn pha chói, nền đường Việt Nam. Hai ảnh 8a6f0943 và e04b23dc có thêm một người nhưng cả hai người vẫn gần như nhìn thấy đầy đủ.
- **Đề xuất kịch bản cho lần chạy sau:** giữ S-01 làm baseline rồi thay từng nhóm tham số để so sánh; tăng độ đa dạng seed, vị trí spawn, actor và lấy mẫu theo mức che thay vì chỉ lấy frame người đã ra hẳn. Với nhãn, giữ các mask/box đúng phần nhìn thấy, đề xuất dùng ngưỡng lọc thử nghiệm (không phải quy định bắt buộc) một cạnh dưới 20 px hoặc visibility dưới 10% cho vật không nhận diện được; đánh giá riêng ca khó, không sửa nhãn gốc chỉ vì visibility thấp. Kiểm tra những trường hợp vis cao nhưng tương phản thấp như ba18d40f và dc597ecd.

| Nhóm tham số | S-01 | Đề xuất thử nghiệm |
|---|---|---|
| Thời tiết | Mưa 42, mây 66, sương 12 | Mưa 0/42/75/90; sương 0/30/60; thay độ ướt mặt đường |
| Ánh sáng | Mặt trời −8° | −15/−8/0/10°, bật/tắt đèn pha, thay ánh sáng hầm |
| Bus | 10–12 m, gần ngang đường | 8/12/20/25 m; góc 30/60/90°; đỗ sát lề, kiểm tra không giao cắt vật thể tĩnh |
| Người | Người chính đi ngang | 1–4 người, người lớn/trẻ em, hai hướng đi, lấy mẫu visibility 20/50/80/100% |
| Giao thông | Tối đa 40 xe, 20 người | Giữ giới hạn nhưng điều phối 2–5 xe và nhiều người thực sự xuất hiện trong FOV; thêm ca đông |
| Camera | FOV 90°, cao 1,6 m | FOV 80/90/110°, cao 1,4/1,6/1,8 m |
| Bản đồ/seed | Town03, 1729 | Thêm tuyến khác và ít nhất 3 seed độc lập, bao gồm giao lộ, khu dân cư, hầm |

**Kết luận:** Lô có ích cho nhận diện bus và người đi bộ xuất hiện trước bus trong điều kiện thiếu sáng, nhưng còn thiếu ca người mới xuất hiện từ vùng khuất và sự đa dạng giao thông. Nên bổ sung bằng GenAI theo G1–G5, kiểm tra chất lượng ảnh và gán nhãn độc lập. Không đánh đồng 457 bản ghi không có box với lỗi thiếu nhãn: chúng có visibility 0 theo metadata. Không thay đổi dữ liệu CARLA gốc.

