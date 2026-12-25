# Heo Quay Thanh Tùng — GitHub Pages 2026

Website giới thiệu và đặt hàng Heo Quay Thanh Tùng.

## Triển khai lên GitHub Pages

1. Tạo một repository GitHub.
2. Đưa mã nguồn website vào thư mục gốc của repository.
3. Đặt file trang chủ HTML hiện tại thành `index.html`.
4. Đặt workflow trong file `.github/workflows/deploy.yml`.
5. Push các thay đổi lên nhánh `main`.
6. Vào **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai.

Sau mỗi lần push lên `main`, GitHub Actions sẽ tự động xây dựng và triển khai website.

## Cấu trúc tối thiểu

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Lưu ý

- `README.md` đặt tại thư mục gốc repository.
- `deploy.yml` phải nằm đúng tại `.github/workflows/deploy.yml`.
- File HTML trang chủ phải có tên `index.html`.
- Nếu website dùng ảnh hoặc tài nguyên riêng, hãy đưa các tài nguyên đó vào repository và giữ nguyên đường dẫn tham chiếu trong HTML.
- Các tính năng lưu dữ liệu bằng trình duyệt (local storage) chỉ lưu trên thiết bị/trình duyệt hiện tại; GitHub Pages không cung cấp cơ sở dữ liệu hoặc đồng bộ đơn hàng.
