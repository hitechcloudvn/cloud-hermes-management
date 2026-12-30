<p align="center"><img src="images/banner-vi.png" alt="Cloud Hermes Management"></p>

# Showcase: Cloud Hermes Management

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Cài Hermes Agent lên máy chủ Ubuntu và vận hành qua dashboard cùng API.

Tải về: [PowerPoint](cloud-hermes-management-vi.pptx) · [PDF](cloud-hermes-management-vi.pdf)

## Trình cài đặt lo giúp những gì

| Trước đây | Với dự án này |
| --- | --- |
| Tự cài Python, Node, Caddy và systemd bằng tay | Một lệnh, khoảng ba phút trên VPS mới |
| Dashboard đưa lên internet phải có lớp bảo vệ riêng | Caddy hỏi token một lần rồi đặt cookie 30 ngày |
| Đổi mô hình hay khoá API lại phải SSH | 73 endpoint lo mô hình, kênh chat, nhật ký và cập nhật |

## Trên máy chủ có gì

<img src="images/features-vi.png" alt="Dashboard qua HTTPS; API quản trị; 15 mẫu nhà cung cấp; Kênh chat; Vai trò và quy tắc; Tìm trong tài liệu riêng">

## Yêu cầu đi tới Hermes thế nào

<img src="images/flow-vi.png" alt="Trình duyệt → Caddy → Dashboard → Gateway">

## Dịch vụ và thư mục

| Thành phần | Nhiệm vụ |
| --- | --- |
| hermes-gateway | Nối Hermes với các kênh chat |
| hermes-dashboard | Giao diện web, cổng 9119, chỉ nội bộ |
| hermes-mgmt | API quản trị, cổng 9997 |
| hermes-rag | Tìm tài liệu, tuỳ chọn, cổng 9998, chỉ nội bộ |
| config/ | Mẫu nhà cung cấp, kênh, vai trò và quy tắc |
| install.sh, bootstrap.sh | Trình cài đặt và script chạy lần đầu cho cloud-init |
| management-api/, rag-mcp/ | Mã nguồn Python và test |

## Từ VPS trống tới một con bot

1. Chạy install.sh bằng root trên Ubuntu 24.04
2. Mở liên kết dashboard mà trình cài đặt in ra
3. Chọn nhà cung cấp, nhập khoá và chọn mô hình
4. Nối một kênh chat rồi nhắn thử cho bot

```bash
# on a fresh Ubuntu 24.04 VPS, as root
curl -fsSL https://raw.githubusercontent.com/\
hitechcloudvn/cloud-hermes-management/main/install.sh | bash

# afterwards
MGMT_KEY=$(grep ^HERMES_MGMT_API_KEY /opt/hermes/.env \
  | cut -d= -f2)
curl -H "Authorization: Bearer $MGMT_KEY" \
  http://localhost:9997/api/status
```

## Trước khi dùng

- **Chạy bằng root.** Ở v0.1 mọi dịch vụ dùng tài khoản root
- **Cổng API mở và dùng HTTP.** Cổng 9997 không đi qua Caddy; hãy giới hạn theo địa chỉ IP của bạn
- **Zalo dùng API không chính thức.** Nối tài khoản phụ, hoặc cài với --skip-zalo
- **Chỉ hỗ trợ Ubuntu 24.04.** Chưa hỗ trợ hệ điều hành khác

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](cloud-hermes-management-vi.pdf)
