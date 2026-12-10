# Quản Lý Thực Đơn Căn Tin Trường v1.0.0

> Website quản lý thực đơn căn tin: Angular, Node.js (Express), MySQL

## 1. Thông tin đồ án

| Thông tin | Nội dung |
|---|---|
| Tên đề tài | Website quản lý thực đơn căn tin trường |
| Môn học | Thực tập đồ án cơ sở ngành |
| Sinh viên thực hiện | Võ Nguyễn Nhựt Minh |
| Mã số sinh viên | 170124086 |
| Lớp | DX24TT8016 |
| Chuyên ngành | Công nghệ thông tin |
| Giảng viên hướng dẫn | TS. Nguyễn Nhứt Lam |
| Email sinh viên | 170124086@rdi.tvu.vn |
| Email liên hệ | nhutminhv2@gmail.com |
| Số điện thoại | 0933031519 |
| Repository | [Repo đồ án](https://github.com/csn-dx24tt8016-vonguyennhutminh-cantin/csn-dx24tt8016-vonguyennhutminh-cantin-nodejs) |
| Bản chạy thử | [Xem website](https://csn-dx24tt8016-vonguyennhutminh-cantin.github.io/csn-dx24tt8016-vonguyennhutminh-cantin-nodejs/src/) |
| Trạng thái | Đang thực hiện: hoàn thiện báo cáo và kiểm thử phân quyền |

## 2. Giới thiệu

Website giúp nhân viên căn tin lên thực đơn theo tuần và giúp học sinh xem thực đơn trên máy tính hoặc điện thoại.

## 3. Chức năng

- Quản lý danh sách món ăn, thức uống và giá bán; phân loại theo nhóm và buổi phục vụ
- Hiển thị thực đơn theo từng ngày trong tuần (Thứ 2 đến Thứ 7), chia theo bữa sáng, trưa, xế
- Tìm kiếm, lọc và xem chi tiết món ăn
- Cập nhật tình trạng còn hoặc hết món (STAFF, ADMIN)
- Tổng hợp các món được quan tâm nhiều (theo lượt xem và đánh giá)
- Đăng ký, đăng nhập bằng JWT; phân quyền 3 vai trò: ADMIN, STAFF, USER
- STAFF: thêm, sửa món; lên thực đơn; sao chép thực đơn từ tuần trước
- ADMIN: xóa món, phân công nhân viên, quản lý người dùng và phân quyền
- USER: đánh giá món (1 đến 5 sao)
- Sao lưu và phục hồi website, cơ sở dữ liệu (tập lệnh trong thư mục `setup/`)
- In thực đơn tuần

## 4. Công nghệ

Angular (giao diện), Node.js với Express (API REST), MySQL (cơ sở dữ liệu), JSON Web Token, bcrypt, Postman (kiểm thử API).

## 5. Cách chạy

1. Cài Node.js, MySQL; tạo cơ sở dữ liệu `canteen`.
2. Tải mã nguồn: `git clone https://github.com/csn-dx24tt8016-vonguyennhutminh-cantin/csn-dx24tt8016-vonguyennhutminh-cantin-nodejs.git`
3. Chạy tập lệnh SQL trong thư mục `setup/` để tạo bảng và dữ liệu mẫu.
4. Vào `src/backend`, sao chép `.env.example` thành `.env` và điền thông tin kết nối, rồi chạy `npm install` và `npm start`.
5. Vào `src/frontend`, chạy `npm install` và `ng serve`, rồi mở địa chỉ Angular thông báo (mặc định http://localhost:4200).

## 6. Cấu trúc thư mục

```
├── README.md
├── src/               # mã nguồn
├── setup/             # hướng dẫn cài đặt, dữ liệu thử
├── progress-report/   # [bắt buộc] báo cáo tiến độ hằng tuần
├── thesis/            # [bắt buộc] tài liệu đồ án
│   ├── doc/           # file .doc/.docx
│   ├── pdf/           # file .pdf
│   ├── html/
│   ├── abs/           # slide báo cáo (.pptx), video
│   └── refs/          # tài liệu tham khảo
├── soft/              # phần mềm liên quan (nếu có)
└── docker/            # file triển khai docker (nếu có)
```

## 7. Tiến độ

Xem các báo cáo hằng tuần trong thư mục `progress-report/`.

| Tuần | Công việc | Trạng thái |
|---|---|---|
| 1 | Chọn đề tài, tạo repository, mời GVHD | [ ] |
| 2 | Khảo sát, phân tích yêu cầu | [ ] |
| 3 | Thiết kế | [ ] |

## 8. Ảnh chụp màn hình

[Chèn ảnh giao diện chính.]
