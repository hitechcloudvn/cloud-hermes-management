<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Cloud Hermes Management: Cài Hermes Agent lên máy chủ Ubuntu và vận hành qua dashboard cùng API"></p>

# Cloud Hermes Management

[English](README.md) · **Tiếng Việt**

Một script biến VPS Ubuntu 24.04 thành máy chủ [Hermes Agent](https://github.com/NousResearch/hermes-agent): gateway, dashboard web có HTTPS và REST API để quản trị từ xa. Mọi thứ chạy trực tiếp dưới systemd, không cần Docker. Dự án không trực thuộc Nous Research. Phiên bản hiện tại: v0.1.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/cloud-hermes-management-vi.pptx), [PDF](docs/presentation/cloud-hermes-management-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Trên máy chủ có gì: Dashboard qua HTTPS; API quản trị; 15 mẫu nhà cung cấp; Kênh chat; Vai trò và quy tắc; Tìm trong tài liệu riêng"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Trình duyệt → Caddy → Dashboard → Gateway"></p>

## Cài đặt

Bạn cần một máy chủ Ubuntu 24.04 mới và quyền root.

```bash
curl -fsSL https://raw.githubusercontent.com/hitechcloudvn/cloud-hermes-management/main/install.sh | bash
```

Script tự tìm tên máy, nếu không có thì dùng `<IP>.sslip.io`. Khi có tên miền riêng và muốn thêm tìm kiếm tài liệu:

```bash
curl -fsSL https://raw.githubusercontent.com/hitechcloudvn/cloud-hermes-management/main/install.sh | \
  bash -s -- --domain hermes.example.com --with-rag
```

| Tuỳ chọn của `install.sh` | Ý nghĩa |
|---|---|
| `--domain <tên>` | Tên miền đã trỏ về máy chủ |
| `--mgmt-key <khoá>` | Dùng khoá API này thay cho khoá ngẫu nhiên |
| `--ref <ref>` | Phiên bản Hermes Agent cần cài |
| `--with-rag` | Thêm tìm kiếm tài liệu |
| `--skip-zalo` | Không cài plugin Zalo |
| `--skip-hermes` | Chỉ cập nhật phần quản trị |

Với cloud-init, dùng `bootstrap.sh`: script ghi thiết lập (`--mgmt-key`, `--gateway-token`, `--auth-token`, `--domain`) rồi cài sau lần khởi động lại đầu tiên. Khi xong, trình cài đặt in ra:

```text
Dashboard:       https://<HOSTNAME>/?token=<AUTH_TOKEN>
Management API:  http://<IP>:9997
AUTH_TOKEN       opens the dashboard
MGMT_API_KEY     bearer key of the management API
GATEWAY_TOKEN    used by the Hermes gateway
```

Mở liên kết dashboard một lần trên mỗi trình duyệt. Caddy lưu cookie 30 ngày và bỏ token khỏi địa chỉ.

## Cấu hình

Làm trong dashboard, hoặc bằng lệnh `hermes gateway setup` và `hermes model`, hoặc qua API:

```bash
MGMT_KEY=$(grep ^HERMES_MGMT_API_KEY /opt/hermes/.env | cut -d= -f2)
API=http://localhost:9997

curl -X PUT -H "Authorization: Bearer $MGMT_KEY" -H "Content-Type: application/json" \
  -d '{"provider":"openai","api_key":"sk-..."}' $API/api/config/api-key

curl -X PUT -H "Authorization: Bearer $MGMT_KEY" -H "Content-Type: application/json" \
  -d '{"provider":"openai","model":"<model-name>"}' $API/api/config/provider

curl -X PUT -H "Authorization: Bearer $MGMT_KEY" -H "Content-Type: application/json" \
  -d '{"token":"<telegram-bot-token>"}' $API/api/channels/telegram
```

## Vận hành

```bash
systemctl status hermes-gateway hermes-dashboard hermes-mgmt caddy
journalctl -u hermes-gateway -f
systemctl restart hermes.target

curl -X POST -H "Authorization: Bearer $MGMT_KEY" http://localhost:9997/api/upgrade
curl -X POST -H "Authorization: Bearer $MGMT_KEY" http://localhost:9997/api/upgrade-mgmt
```

Thiết lập và token nằm ở `/opt/hermes/.env`. Dữ liệu của Hermes nằm ở `/root/.hermes/`.

## Tìm kiếm tài liệu

Với `--with-rag`, dịch vụ thứ tư cho agent tìm trong tệp của chính bạn. Văn bản được đổi thành vector ngay trên máy chủ, không gửi tới dịch vụ embedding bên ngoài:

```bash
cp ~/my-docs/*.{md,txt,pdf} /opt/hermes-rag/docs/
hermes-rag ingest
hermes-rag stats
```

Chi tiết và cách chọn mô hình: [rag-mcp/README.md](rag-mcp/README.md).

## Zalo

Plugin Zalo được cài mặc định. Plugin dùng Zalo Web API **không chính thức**, vì vậy hãy dùng **số phụ**: nhắn tin hoặc kết bạn hàng loạt có thể khiến tài khoản bị khoá. Tài khoản quét mã QR trở thành bot; chủ là một tài khoản khác, dùng để ra lệnh. Thêm `--skip-zalo` nếu không cần.

## Kiến trúc

```text
Internet
  |-- :80, :443 -- Caddy
  |                  |-- ?token=<AUTH_TOKEN>  -> cookie, then redirect
  |                  |-- cookie               -> dashboard 127.0.0.1:9119
  |                  '-- neither              -> 403
  '-- :9997 ------ management API (bearer key)

On the server only: dashboard :9119, Zalo sidecar :3838, RAG :9998
```

API không nằm sau Caddy vì dashboard cũng dùng đường dẫn `/api/`. Cổng 9997 dùng HTTP thường, nên chỉ mở cho địa chỉ tin cậy hoặc đi qua VPN.

## Bảo mật

- Tường lửa mở 22 (giới hạn tần suất), 80, 443 và 9997. Các cổng khác đóng.
- Khoá dài 64 ký tự hex; mật khẩu băm bằng bcrypt.
- Đăng nhập sai mười lần từ một địa chỉ thì bị khoá 15 phút.
- Câu trả lời của API chỉ hiện bốn ký tự cuối của bí mật.
- `/api/cli` chỉ nhận một danh sách lệnh Hermes cố định.
- Ở v0.1 các dịch vụ chạy bằng root.

## Tài liệu

- [Tài liệu tham khảo](docs/REFERENCE.vi.md): bố cục tệp, đủ 73 endpoint kèm ví dụ, kết quả kiểm thử, xử lý sự cố, quay lại bản cũ
- Mô tả OpenAPI trực tiếp: `http://<IP>:9997/openapi.json`
- [CHANGELOG.md](CHANGELOG.md)

## Phát triển

```bash
cd management-api
uv venv .venv --python 3.11
source .venv/bin/activate
uv pip install -e '.[dev]'
cd ..
uv pip install numpy pypdf
python -m pytest -q
```

Bộ test có 175 bài (159 cho API quản trị, 16 cho tìm kiếm tài liệu). Lần smoke test trên VPS thật ngày 11/05/2026 đạt 34/34 endpoint; 8 endpoint được bỏ qua vì chúng dừng dịch vụ hoặc truyền dữ liệu liên tục.

## Giấy phép

MIT, xem [LICENSE](LICENSE). `hermes-agent` là dự án riêng của Nous Research theo giấy phép MIT; dự án này không trực thuộc Nous Research. Mô hình triển khai lấy cảm hứng từ OpenClaw.

## Kho mã nguồn

[![CI](https://github.com/hitechcloudvn/cloud-hermes-management/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/cloud-hermes-management/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/cloud-hermes-management/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/cloud-hermes-management/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

- GitHub: <https://github.com/hitechcloudvn/cloud-hermes-management>
- GitLab: <https://gitlab.com/hitechcloudvn/cloud-hermes-management>

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
