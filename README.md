# ClientFood - Kênh phát hành

Repo này chỉ chứa file phát hành cho bản dùng thử ClientFood:

- `status.json` — trạng thái bản quyền + phiên bản (được ký).
- `status.sig` — chữ ký RSA của `status.json` (base64).
- Bản cài đặt nằm ở mục **Releases** (file .zip).

Không chứa mã nguồn. Chỉnh `status.json` để cấp phép / khóa / bắt cập nhật,
sau đó ký lại bằng `cfsign` và đẩy lên.
