# 🛡️ PHUC ESIGN — iOS DNS Anti-Revoke Profile

> **Thương hiệu:** PHUC ESIGN  
> **Tác giả:** Nguyenphuc884  
> **Nền tảng:** iOS (iPhone / iPad)  
> **Loại cấu hình:** MobileConfig (.mobileconfig) — DNS over HTTPS (DoH)

---

## 📌 Giới thiệu

Cấu hình DNS chuyên dụng cho iOS, được phát triển bởi **PHUC ESIGN**, nhằm:

- Chặn truy vấn thu hồi chứng chỉ (Revocation Check) từ Apple.
- Ngăn iOS tự động kiểm tra và thu hồi chứng chỉ đã cài đặt.
- Điều hướng truy vấn DNS qua máy chủ DoH bảo mật.
- Tăng độ ổn định cho ứng dụng và chứng chỉ bên thứ ba.

Máy chủ DoH sử dụng: `https://novadns.novadev.vip/dns-query`

---

## 📦 Thành phần trong Profile

| Thành phần | Mô tả |
|---|---|
| `iosphucesign_CA.crt` | Chứng chỉ CA gốc để tin cậy máy chủ DNS nội bộ |
| `DNSSettings` | Cấu hình DoH + danh sách domain Apple OCSP/CRL, DigiCert, Sectigo |
| `OnDemandRules` | Tự động kết nối trên Wi-Fi và Cellular |
| `Icon` | Icon thương hiệu PHUC ESIGN |

---

## 📥 Cài đặt

### Bước 1: Tải profile
```
https://github.com/Nguyenphuc884/dns-revoked/raw/refs/heads/main/iosphucesign_revoked.mobileconfig
```
> ⚠️ Nếu mở qua ứng dụng chat (Telegram, Zalo, Messenger), hãy **copy link** rồi mở bằng **Safari** để iOS nhận đúng định dạng profile.

### Bước 2: Cho phép tải
Safari hiện thông báo: **"This website is trying to download a configuration profile"** → chọn **Allow**.

### Bước 3: Cài đặt
1. Mở **Cài đặt → Profile Downloaded**.
2. Chọn **iOS phucesign DNS anti-revoke/blacklist**.
3. Bấm **Install** → nhập mật khẩu máy → **Install** lần nữa.
4. Vào **Cài đặt → Cài đặt chung → Giới thiệu → Chứng chỉ tin cậy** → bật công tắc cho **iOSphucesign CA**.

---

## ⚙️ Cơ chế hoạt động

1. **DNS-over-HTTPS:** Truy vấn DNS của các domain trong danh sách được gửi qua HTTPS tới `novadns.novadev.vip`.
2. **Chặn thu hồi:** Domain OCSP/CRL của Apple (`ocsp.apple.com`, `crl.apple.com`, `ppq.apple.com`, `mesu.apple.com`...) được điều hướng qua DNS riêng, không phản hồi trạng thái thu hồi.
3. **On-Demand:** Profile tự động kích hoạt trên Wi-Fi và dữ liệu di động.
4. **CA Trust:** Chứng chỉ `iosphucesign_CA.crt` được cài để iOS tin cậy máy chủ DNS nội bộ.

---

## 📁 Cấu trúc thư mục

```
dns-revoked/
├── iosphucesign_revoked.mobileconfig
├── iosphucesign_CA.crt
└── README.md
```

---

## 🔐 Lưu ý bảo mật

- Profile chỉ thay đổi cấu hình DNS, không can thiệp dữ liệu cá nhân hay mật khẩu.
- Máy chủ DoH cần hoạt động ổn định để duy trì kết nối mạng.
- Gỡ bỏ: **Cài đặt → Cài đặt chung → VPN & Quản lý thiết bị** → chọn profile → **Remove Profile**.
- Không chia sẻ profile đã sửa đổi ngoài phạm vi cho phép.

---

## 🌐 Liên hệ & Hỗ trợ

- **Owner:** PHUC ESIGN
- **Channel TELE:** @phucesign
- **GitHub:** [Nguyenphuc884](https://github.com/Nguyenphuc884)

---

## 📜 Bản quyền

```
© 2026 PHUC ESIGN. All rights reserved.
```

> *"Đừng để hệ thống quyết định giới hạn của bạn."* — **PHUC ESIGN**
```
