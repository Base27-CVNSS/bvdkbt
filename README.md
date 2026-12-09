# MẠCH SỐNG XỨ DỪA — BVĐK tỉnh Bến Tre, Giai đoạn 2

Trang trình bày **phương án nghiên cứu kiến trúc** có mô hình khối tích 3D tương tác. Không phải thiết kế đã được duyệt, mô hình BIM đủ chuẩn, hoặc bản sao hình học từ ảnh phối cảnh.

**Xem trang:** https://base27-cvnss.github.io/bvdkbt/ (cần bật GitHub Pages nếu chưa kích hoạt).

## Nhiệm vụ thiết kế — căn cứ chính
Nguồn: tệp `260812.QĐ890-QĐ-BQL-PheDuyetNhiemVuThietKeKienTruc-BVDK2.signed.pdf`, do người dùng cung cấp trong bộ hồ sơ mời thi tuyển.

- Khối nội trú 01 ~250 giường và khối nội trú 02 ~250 giường (500 giường).
- Diện tích **khu đất toàn dự án** 105.963 m²; mật độ xây dựng ≤40%.
- Chiều cao tối đa 5 tầng, không kể tầng hầm, lửng, kỹ thuật.
- Tổng diện tích xây dựng giai đoạn 2 dự kiến 3.500–4.000 m²; tổng sàn 13.000–14.000 m².
- Cây xanh ≥30% khu đất; tối thiểu 1.000 chỗ xe máy và 50 chỗ xe ô tô.
- Tổng mức đầu tư xây dựng công trình giai đoạn 2 khoảng 500 tỷ đồng.
- Thời gian sử dụng theo thiết kế >100 năm; cấp I; bậc chịu lửa I.
- Tối thiểu 02 thang máy phục vụ khám chữa bệnh.
- Mô hình BIM kiến trúc tối thiểu trong giai đoạn thi tuyển.

**Lưu ý:** dữ liệu 9,7 ha, 41.000 m² sàn và 1.658 tỷ đồng thuộc nguồn thông tin về bối cảnh dự án bệnh viện khác/giai đoạn khác, không thay thế nhiệm vụ thiết kế giai đoạn 2.

## Nội dung web
- Mô hình 3D Three.js (xoay, zoom, nhìn từ trên, nhìn mặt chính, ẩn mái, chú thích).
- Tuyên ngôn tạo hình “Mạch Sống Xứ Dừa”: bóng mát, chữa lành, kết nối.
- Các chỉ tiêu nhiệm vụ thiết kế, định hướng công năng và vận hành.
- Sơ đồ luồng người bệnh, nhân viên, vật tư và luồng bẩn.
- Hệ thống kỹ thuật, PCCC, năng lượng, BIM và checklist hồ sơ dự thi.

## Giới hạn trung thực
Mô hình trên website là **massing concept có tỷ lệ minh họa**, chưa bám tọa độ quy hoạch 1/500, mốc chỉ giới, cao độ, kích thước chính xác, thông số tầng, phân khu đất và hiện trạng giai đoạn 1. Chưa có khái toán được bóc tách, bài toán thoát nạn kiểm chứng, bảng diện tích/chỉ tiêu theo từng tầng và quy trình kiểm soát nhiễm khuẩn được thẩm định. Mô hình 3D tải thư viện Three.js từ CDN và cần Internet trong lần truy cập.

Ảnh tham khảo giai đoạn 1 do người dùng cung cấp được dùng để nghiên cứu **ngôn ngữ** mặt đứng (khung trắng, lam đứng, tỷ lệ nhịp và dải mái), không dùng làm bản vẽ thi công hoặc căn cứ xác định hướng và hình học thực địa.

## Bộ hồ sơ nguồn người dùng cung cấp (RAR)
- 2026-10-29: Quy chế thi tuyển PAKT, 21 trang
- 2026-08-12: Quyết định 890/QĐ-BQL và nhiệm vụ thiết kế, 14 trang
- 2026-05-21: Quyết định 3288/QĐ-UBND thành lập hội đồng
- 2026-10-20: Quyết định 6825/QĐ-UBND kiện toàn hội đồng
- 2026-10-29: Quyết định 1387/QĐ-BQL ban hành quy chế
- 2021-06-25: Hồ sơ QHCT 1/500, 93 trang
- 2021-06-25: Quyết định phê duyệt điều chỉnh QHCT 1/500

Các PDF không tự động đưa lên repo để tránh công bố tài liệu nguồn khi chưa xác định quyền phát hành.

## Kiểm tra và danh mục còn phải hoàn thành
1. Đọc/đối soát quy chế dự thi dạng scan, quy hoạch 1/500 và toàn bộ phụ lục có kích thước và định vị khu đất; xác minh lại ranh khu giai đoạn 2.
2. Khảo sát kiến trúc / ảnh / bản vẽ as-built giai đoạn 1. Khẳng định cao độ kết nối và công suất hạ tầng.
3. Thiết lập bảng chương trình phòng, diện tích net/gross và số giường theo từng tầng; kiểm tra tính khả thi 500 giường trong 13–14 nghìn m².
4. Dựng BIM IFC/Revit/Archicad phù hợp và xuất hình phối cảnh đa góc cùng tọa độ camera.
5. Tính toán giải pháp kết cấu, MEP, khí y tế, năng lượng, PCCC, tiếp cận; khái toán theo suất vốn hiện hành.
6. Sản xuất bảng A1/A3 và báo cáo thuyết minh dự thi theo Quy chế.

## Phát triển
Website tĩnh: mở `index.html` trên trình duyệt hiện đại có Internet. GitHub Pages: Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

Nguồn công khai kiểm tra thời gian thi tuyển: [Báo Vĩnh Long, 09/11/2026](https://baovinhlong.com.vn/xa-hoi/202611/to-chuc-thi-tuyen-phuong-an-kien-truc-du-an-benh-vien-da-khoa-tinh-ben-tre-giai-doan-2-ed07677/) (hạn cuối 15h ngày 12/12/2026; phải đối chiếu lại Quy chế chính thức).


## Thuyết minh dự thi — bản nghiên cứu V3 (09/12/2026)

- [THUYẾT MINH TỔNG HỢP V3](docs/THUYET_MINH_TONG_HOP_V3.md): 15 chương từ triết lý kiến trúc, dữ liệu quy hoạch, cân bằng 500 giường, giao thông bệnh viện, nội trú, mặt đứng, kết cấu, hạ tầng, BIM, an toàn, khái toán, bảng vẽ và kiểm toán rủi ro.
- [Hồ sơ bổ sung V2](docs/HO_SO_BO_SUNG_V2.md): đối chiếu quy hoạch và công trình đường quanh bệnh viện.
- [Dữ liệu pháp lý phân loại V2](data/planning-context-v2.json).

**Tình trạng:** Toàn bộ nội dung là hồ sơ nghiên cứu, không xác nhận đạt yêu cầu nộp thi. Số liệu diện tích sàn 13.500 m² và 500 giường là trường hợp nghiên cứu tính toán; chưa được kiểm toán theo mặt bằng, BIM, PCCC, năng lực hạ tầng và dự toán. Nội dung phương án chính thức cần ẩn danh theo quy chế; không công khai các thông tin nhận diện cá nhân trong bản gửi dự thi.


## Phối cảnh đồng bộ — V4 (09/12/2026)

**Website:** [Mạch sống Xứ Dừa](https://base27-cvnss.github.io/bvdkbt/) · [16 ảnh, phân loại nguồn](https://base27-cvnss.github.io/bvdkbt/anh-minh-hoa.html) · [8 góc nhìn cùng một mô hình](https://base27-cvnss.github.io/bvdkbt/phoi-canh.html)

- `assets/visuals/01-gd1-phoi-canh-goc.webp`: ảnh phối cảnh giai đoạn 1 do người dùng cung cấp, dùng để nghiên cứu ngôn ngữ kiến trúc và bố cục.
- `assets/visuals/02-*.webp` đến `16-*.webp`: 15 ảnh AI phối cảnh, bảng phân kỳ, sân vườn và góc nhìn nghiên cứu, **không được coi là bản vẽ phê duyệt hay dữ liệu BIM**.
- `data/visual-gallery-v4.json`: danh mục nguồn ảnh; `anh-minh-hoa.html`: bộ lọc và xem ảnh lớn; `phoi-canh.html`: tám camera lấy từ một mô hình Three.js.
- `docs/VISUAL_CONSISTENCY.md`: quy trình đối chiếu hình học, nhãn nguồn, quy tắc ra ảnh.
- `index.html`: tích hợp mô hình 3D mới (iframe chế độ embedded) và bốn ảnh xem trước.

**Giới hạn:** Các ảnh AI tạo tại nhiều lần có thể khác nhau về hình khối, lối đón hoặc vật liệu. Cách xử lý đúng là lưu đầy đủ trong thư viện nghiên cứu, đồng thời chỉ coi tám góc nhìn WebGL từ một mô hình là hình học minh họa thống nhất. Cả hai chưa phải Blender/BIM đã kiểm định, chưa chứng minh mặt bằng 500 giường/PCCC. Bảo vệ ẩn danh phương án thi tuyển.

### Kho 6 ảnh tham khảo ban đầu (lưu riêng)

- `assets/archive-references/ref-01.webp` đến `ref-06.webp` và `data/archive-references.json` là sáu ảnh đầu vào được lưu để đối chiếu, không đưa vào bộ phối cảnh chuẩn. Trong đó ref-04 và ref-05 là ảnh trùng, ref-02 đến ref-06 thể hiện hình khối cao tầng không khớp bản tổng thể GĐ1 đã chọn.
- Trang `anh-minh-hoa.html#archive` hiển thị nhóm này trong mục thu gọn, để tránh nhầm các phương án khác nhau với hồ sơ chính thức.
