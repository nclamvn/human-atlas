# AnTâmMed — Advanced Anatomy Explorer

Nền tảng học giải phẫu tham chiếu bằng tiếng Việt, phát triển từ [Human Atlas của ashemag](https://github.com/ashemag/human-atlas) trong kho mã nguồn [nclamvn/human-atlas](https://github.com/nclamvn/human-atlas). Ứng dụng có trang giới thiệu, bước chọn atlas và phòng giải phẫu 3D; hiện đang ở giai đoạn thử nghiệm, chưa triển khai website công khai.

## Chạy thử

Yêu cầu Node.js 22.13+.

```sh
git clone https://github.com/nclamvn/human-atlas.git
cd human-atlas
npm ci
npm run dev
```

Mở http://127.0.0.1:3016/. Thêm `?webgl` để kiểm tra WebGL2 dự phòng. Không cần tài khoản hoặc API key.

## Đã triển khai

- Luồng ba màn hình AnTâmMed: trang chủ, lựa chọn atlas nam/nữ và phòng giải phẫu; lựa chọn được nhớ trong phiên.
- Giao diện tiếng Việt, font Inter cục bộ, bố cục desktop/mobile, bảng màu xanh y khoa/xanh ngọc.
- Atlas nam BodyParts3D 4.0: 2.234 mesh / 3.432 khái niệm.
- Atlas nữ HRA v1.5: 888 mesh / 1.073 khái niệm.
- Click/chạm cấu trúc để mở giải thích; tìm kiếm không dấu, xem cận cảnh, bật/tắt hệ cơ quan, xoay/phóng to, tách bộ phận và xuyên thấu.
- Bốn bài: tim, hô hấp, tiêu hóa, thận; sơ đồ chức năng, phát/dừng, tua, tốc độ và giải thích từng giai đoạn.
- Three.js 0.186 WebGPU-first / WebGL2 fallback, TSL, vật liệu theo nhóm mô, tải riêng phần đồ họa và từng atlas.

## Kiểm tra

```sh
npm run check
npm test
npm run build
npm audit --omit=dev
```

Build tĩnh ở `dist/`. Bộ test xác minh mọi buffer của cả hai atlas, ánh xạ ID, bố trí tách ở ba tỷ lệ màn hình và phân biệt chạm/kéo/đa điểm. Xem [báo cáo kiểm thử](docs/vibecode/VERIFY-010.md) để biết phạm vi kiểm tra trực tiếp và các hạng mục chưa nghiệm thu.

Xem [kế hoạch AnTâmMed](docs/ANTAMMED-PLAN.md) để biết kiến trúc hiện tại, nguồn/tài sản được giữ lại và các giai đoạn còn thiếu.

## Giới hạn phải đọc

Hai atlas không có cùng độ phủ. Mẫu nữ có các cơ quan chọn lọc; xương và cơ chưa đầy đủ. Phổi mẫu nam chứa cây phế quản và mạch máu nhưng không có bề mặt nhu mô phổi trong gói mesh hiện tại.

Tên Việt đã biên tập cho các cấu trúc phổ biến, chưa bao phủ mọi thuật ngữ chuyên sâu. Cấu trúc chưa dịch dùng tên hệ bằng tiếng Việt kèm mã định danh; tên nguồn giữ trong mục đối chiếu. Không suy đoán tên giải phẫu để lấp dữ liệu trống.

Chuyển động tim/phổi là biến dạng minh họa, không phải mô phỏng cơ sinh học. Tiêu hóa và lọc thận được giải thích bằng sơ đồ chức năng riêng; không giả định mesh bề mặt chứa cấu trúc vi thể. Nội dung tham khảo NHLBI/NIDDK. Cần phản biện chuyên môn trước phát hành giáo dục rộng rãi; không dùng để chẩn đoán hay điều trị.

## Giấy phép

Mã nguồn gốc: [MIT](LICENSE). Dữ liệu giải phẫu: CC BY 4.0, giữ đầy đủ [ghi công và nguồn](public/ATTRIBUTION.md). Không tái sử dụng dữ liệu atlas thương mại có bản quyền hạn chế.

## Lộ trình còn lại

Mặt cắt giải phẫu, biên tập đầy đủ thuật ngữ Việt, đánh giá chuyên gia, tối ưu theo thời gian GPU thực đo, kiểm thử điện thoại thật và ma trận trình duyệt. Hiệu ứng hậu kỳ nâng cao chỉ thêm khi giữ được độ rõ giải phẫu và ngân sách hiệu năng.
