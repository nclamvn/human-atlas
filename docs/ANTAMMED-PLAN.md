# AnTâmMed — Kiểm toán kiến trúc và kế hoạch triển khai

## Kiểm toán trước khi chỉnh sửa

Human Atlas đã là một ứng dụng giải phẫu 3D có thể chạy, không phải dự án khởi tạo trống. Thay engine hoặc dựng lại mô hình bằng hình khối sẽ làm mất dữ liệu và tương tác hiện có; kế hoạch này ưu tiên tái sử dụng.

| Khu vực | Hiện trạng xác nhận |
|---|---|
| Ứng dụng | React 19, TypeScript, Vite; giao diện chính trong `app/page.tsx`, scene trong `app/scene.tsx`. |
| Engine | Three.js 0.186 `WebGPURenderer` với WebGL2 fallback, TSL node materials, OrbitControls, tải atlas theo chunk. |
| Atlas nam | BodyParts3D 4.0: 2.234 mesh, 3.432 khái niệm, giấy phép CC BY 4.0. |
| Atlas nữ | Human Reference Atlas / HuBMAP v1.5: 888 mesh, 1.073 khái niệm, giấy phép CC BY 4.0; độ phủ xương/cơ một phần. |
| Tương tác có sẵn | Chọn mesh bằng raycasting, tìm kiếm, camera cận cảnh, bật/tắt hệ, xuyên thấu, tách bộ phận, preset góc nhìn, bốn bài học có sơ đồ. |
| Nội dung | Giải thích tiếng Việt và bài học trỏ tới NHLBI/NIDDK. Không có dịch vụ AI, tài khoản hay API y tế trong cấu hình hiện tại. |
| Tài sản | Atlas đã được chuyển đổi/đóng gói trong `public/models/`; nguồn, giấy phép, phương pháp thích nghi và giới hạn được ghi trong `public/ATTRIBUTION.md`. Không thấy GLB riêng cho nam/nữ bên cạnh atlas đã đóng gói. |
| Giới hạn được công bố | Mesh phổi nam không có nhu mô; atlas nữ thiếu nhiều xương/cơ; mặt cắt clipping plane chưa được triển khai. |

Mã nguồn dự án mang MIT. Giấy phép mã nguồn không thay thế giấy phép dữ liệu: tiếp tục giữ nguyên attribution CC BY 4.0 và metadata nguồn từng atlas. Không nhập tài sản thương mại hoặc trộn thêm atlas chưa kiểm tra giấy phép.

## Kế hoạch theo giai đoạn

| Giai đoạn | Phạm vi | Trạng thái |
|---|---|---|
| 1. Kiểm toán Human Atlas | Cấu trúc, stack, renderer, kiểm thử, giấy phép và dữ liệu hiện có. | Hoàn tất trước thay đổi. |
| 2. Kiểm tra tài sản 3D | Xác nhận atlas, nguồn, giấy phép, phạm vi và cảnh báo độ phủ; tái sử dụng model đóng gói thay vì thay thế. | Hoàn tất; không thêm tài sản mới. |
| 3. Trải nghiệm AnTâmMed | Thêm trang chủ, lựa chọn atlas, nhận diện thương hiệu và theme; lưu lựa chọn trong session. | Đã triển khai trong thay đổi này. |
| 4. Tích hợp cơ thể nam/nữ | Nạp riêng atlas đã chọn và giữ giới hạn phạm vi hiển thị. | Đã có từ Human Atlas; luồng chọn mới gọi lại cơ chế này. |
| 5. Hệ cơ quan/lớp | Giữ bộ lọc hệ, preset toàn thân/xương/nội tạng và điều khiển xuyên thấu. | Đã có; không tuyên bố mọi hệ đầy đủ cho cả atlas. |
| 6. Chọn và khảo sát cấu trúc | Giữ raycasting, chọn mesh, tìm kiếm, phóng cận, xoay, isolate và explode. | Đã có; cần kiểm thử lại sau thay đổi. |
| 7. Mặt cắt/chú thích | Bảng thông tin và bài học có sẵn; section plane/clipping tương tác còn thiếu. | Một phần; clipping plane là hạng mục tiếp theo. |
| 8. Học liệu và trợ lý AI | Giữ bài học hiện có, liên kết nguồn; chưa có backend/AI an toàn. | Một phần; không tạo chatbot giả hoặc nội dung lâm sàng không nguồn. |
| 9. Kiểm tra phát hành | Chạy type-check, kiểm thử atlas/tương tác và production build; kiểm tra trình duyệt/thiết bị thật riêng. | Chưa chạy trong phiên này: Node.js/npm không có trong PATH hoặc đường dẫn cài đặt chuẩn. |

## Chạy và kiểm tra

Yêu cầu Node.js 22.13+; xem các lệnh `npm run dev`, `npm run check`, `npm test` và `npm run build` trong README. `?webgl` chọn đường WebGL2 để kiểm tra fallback.

Không xem mô hình tham chiếu hoặc nội dung giáo dục là công cụ chẩn đoán/điều trị. Nội dung y khoa cần chuyên gia phản biện trước khi dùng trong đào tạo chính thức.
