# QUY ƯỚC ĐỒNG BỘ HÌNH ẢNH — MẠCH SỐNG XỨ DỪA
**Phiên bản:** V4.0 · 09/12/2026 · trạng thái: *nghiên cứu công khai, chưa phải hồ sơ nộp thi*.

## 1. Ba cấp dữ liệu hình ảnh
1. **Ảnh tham chiếu GĐ1** — `assets/visuals/01-gd1-phoi-canh-goc.webp`: ảnh tổng thể do người dùng cung cấp. Là chuẩn ngôn ngữ khối đế hình cung, cụm nội trú dạng tuyến, lối đón trả, giao thông và cảnh quan. Đây vẫn là **phối cảnh**, không phải tài liệu đo đạc.
2. **Ảnh AI nghiên cứu** — `assets/visuals/02–16-*.webp`: gồm sơ đồ phân kỳ 500+500 giường, góc nhìn toàn khu, sân vườn, tuyến đi bộ, mặt chính, mặt sau. Những ảnh này do AI tạo ra trong các lần trao đổi, có **những khác biệt hình học giữa các ảnh**. Không sử dụng ảnh để suy ngược kích thước hoặc thiết kế mặt bằng.
3. **Tám góc nhìn đồng bộ** — `phoi-canh.html`: cùng một mô hình tham số Three.js, có tám camera. Đúng về **tính nhất quán nội bộ mô hình**, nhưng vị trí/kích thước mới truy vết sơ bộ từ hình tổng mặt bằng trang 14 nhiệm vụ QĐ 890; chưa phải BIM được kiểm định.

## 2. Chỉ tiêu và tổ chức công trình dùng chung
- GĐ1: 500 giường theo phạm vi dự án giai đoạn 1.
- GĐ2: 500 giường bổ sung, **hai khối nội trú**, mỗi khối dự kiến **khoảng 250 giường**, **không quá 5 tầng** theo nhiệm vụ QĐ 890/QĐ-BQL ngày 12/08/2026.
- Phải giữ rõ khoảng cách giữa khối nhà chính, các khối nội trú hiện hữu, hai vị trí GĐ2, hành lang kết nối và luồng giao thông.
- Mặt đứng giai đoạn 2 cần đối chiếu ngôn ngữ GĐ1 (nhịp mái ngang, ô cửa, kính, lớp lam, màu sáng), sử dụng tông **đất nung có kiểm soát** trên ảnh nghiên cứu để phân biệt thời kỳ đầu tư; **màu đất nung chưa phải vật liệu được duyệt**.
- Không được đem chỉ tiêu **12 tầng** của thông tin điều chỉnh quy hoạch **cơ sở 2 Sơn Đông** gán sang nhiệm vụ giai đoạn 2 ở phường Bến Tre.

## 3. Quy tắc trình bày công khai
- Dùng chữ **Ảnh phối cảnh nguồn do người dùng cung cấp** cho ảnh số 01, không nhận là ảnh chụp thi công.
- Dùng chữ **Ảnh AI minh họa ý tưởng — hình học chưa kiểm định** cho ảnh số 02–16.
- Dùng chữ **Mô hình khối tích nghiên cứu — cùng hình học 8 camera, chưa phải IFC/BIM** cho góc nhìn xuất từ `phoi-canh.html`.
- Không đăng tải riêng ảnh nộp thi, hình ảnh chứa danh tính tác giả hay dữ liệu nhạy cảm về an ninh, vận hành bệnh viện khi chưa rà soát quy chế.
- Thư viện `anh-minh-hoa.html` và dữ liệu `data/visual-gallery-v4.json` là **công cụ đối chiếu**, không phải chứng minh công năng/PCCC/quy hoạch.

## 4. Danh mục kết nối giao diện
| Đầu ra | Vị trí mã nguồn |
|---|---|
| Homepage có ảnh nguồn, phân kỳ và liên kết | `index.html` |
| Thư viện ảnh nghiên cứu, filter, lightbox, tải WebP | `anh-minh-hoa.html` |
| 8 camera cùng mô hình khối tích, cho phép xuất PNG | `phoi-canh.html` |
| Danh mục ảnh, loại nguồn, mô tả và Git blob | `data/visual-gallery-v4.json` |
| Các ảnh WebP thực tế | `assets/visuals/*.webp` |
| Thuyết minh kiến trúc và các giả định | `docs/THUYET_MINH_TONG_HOP_V3.md` |

## 5. Điều kiện để thay thế ảnh AI bằng render dự thi chính thức
1. Nhận bản vẽ 1/500 DWG/DXF và khảo sát, đối soát với QĐ 1458, QĐ 890 và hiện trạng GĐ1.
2. Dựng mô hình Blender/Bonsai/IFC từ cùng tọa độ, cao độ, nhịp tầng, module phòng bệnh và các tuyến nối.
3. Khóa **camera ID 01–08** trong một tệp nguồn, kiểm soát trạng thái ánh sáng/nắng theo hướng thực tế, vật liệu và thời điểm render.
4. Xuất phối cảnh, mặt bằng, mặt đứng, mặt cắt, bảng giường/phòng và bảng diện tích từ **cùng một revision** của mô hình; ghi hash/revision trong bảng kiểm.
5. Kiểm toán quy chế thi tuyển và yêu cầu **ẩn danh** trước khi phổ biến bộ hồ sơ nộp chính thức.

**Trạng thái:** đã công bố thư viện ảnh và mô hình tám camera dạng WebGL, chưa tạo/kiểm định file Blender `.blend`, IFC `.ifc`, hay phối cảnh từ bản thiết kế chính thức.
## 6. Kho tham khảo ban đầu (không đồng bộ hình học)
- `assets/archive-references/ref-01.webp..ref-06.webp` và `data/archive-references.json` lưu lại sáu ảnh người dùng cung cấp ban đầu.
- Trong đó ref-02..06 là các khối cao tầng khác kiểu hình khối khuôn viên giai đoạn 1; ref-04 trùng với ref-05. Chúng là **tư liệu tham khảo/đối chiếu**, không được tự gắn nhãn GĐ2, 250 giường hoặc công trình được duyệt.
- Bộ sưu tập hiển thị riêng ở trang `anh-minh-hoa.html#archive`, thu gọn theo mặc định để không gây nhầm lẫn.
