# Lớp học Kỹ năng số 2026

Bộ học liệu **Hoạt động nâng cao năng lực an toàn số** dành cho học sinh THPT, gồm chuỗi 3 buổi học và một trò chơi lớn **“Chạy trạm truy tìm dấu vết số”** xoay quanh nhân vật giả định **Nguyễn Minh Khang** (học sinh lớp 11) bị đánh cắp danh tính số.

> Mục tiêu: trang bị cho học sinh tư duy phòng vệ trước các rủi ro trên không gian mạng — lừa đảo trực tuyến, đánh cắp tài khoản, mã độc, rò rỉ dữ liệu cá nhân — qua hình thức điều tra, tranh luận và trải nghiệm thực tế.

---

## Thông tin chung

| Hạng mục | Nội dung |
|---|---|
| Tên chương trình | Lớp học Kỹ năng số — Hoạt động nâng cao năng lực an toàn số |
| Hoạt động chính | Chạy trạm “Truy tìm dấu vết số” (6 trạm + 1 trạm đặc biệt) |
| Đối tượng | Học sinh THPT |
| Quy mô gợi ý | 5–6 đội, mỗi trạm tối đa 2 đội cùng lúc |
| Thời lượng | Buổi 1: ~180 phút (14:00–17:00) · Buổi 2 · Buổi 3 |
| Địa phương | Đồng Tháp, 2026 |
| Hình thức | Học liệu mở, phục vụ tổ chức sinh hoạt ngoại khóa / chuyên đề |

---

## Cấu trúc thư mục

```text
.
├── README.md
├── .gitattributes                  # Cấu hình Git LFS cho file dung lượng lớn
│
├── 01-to-chuc/                     # Tài liệu dành cho Ban tổ chức (BTC)
│   ├── 01-tong-quan-chay-tram.xlsx     # Kịch bản tổng thể, timeline, phân công, câu hỏi & đáp án
│   ├── 02-noi-quy-va-quy-tac.docx      # Thể lệ, cách tính điểm, xếp hạng
│   ├── 03-barem-diem.xlsx              # Barem chấm điểm chi tiết từng trạm
│   └── 04-in-an-dung-cu.xlsx           # Danh mục & số lượng tài liệu cần in
│
├── 02-slide/                       # Slide trình chiếu 3 buổi
│   ├── buoi-1-chay-tram-truy-tim-dau-vet-so.pptx
│   ├── buoi-2-lop-hoc-an-toan-so.pptx
│   └── buoi-3-lop-hoc-ky-nang-so.pptx
│
├── 03-noi-dung-tram-btc/           # Nội dung chi tiết từng trạm (dành cho Trưởng trạm)
│   ├── tram-1-truy-vet-dang-nhap.docx
│   ├── tram-2-vach-tran-email-gia-mao.docx
│   ├── tram-3-pha-giai-mat-khau.docx
│   ├── tram-4-giai-ma-qr.docx
│   ├── tram-5-ra-soat-loi-song-so.docx
│   ├── tram-6-diem-mu-tren-story.docx
│   └── tram-dac-biet-cuoc-goi-gia-mao.docx
│
├── 04-dao-cu-hoc-sinh/             # Học liệu in & phát cho học sinh
│   ├── so-tay-dieu-tra-vien.docx       # Sổ tay điều tra viên (bản Word, có thể chỉnh sửa)
│   ├── so-tay-dieu-tra-vien.pdf        # Sổ tay điều tra viên (bản in)
│   ├── bang-theo-doi-truong-tram.docx  # Bảng ghi giờ vào/ra & số lần dùng Hint
│   ├── du-lieu-tram-1.docx             # Hồ sơ chứng cứ trạm 1
│   ├── du-lieu-tram-2.docx             # ...
│   ├── du-lieu-tram-3.docx
│   ├── du-lieu-tram-4.docx
│   ├── du-lieu-tram-5.docx
│   ├── du-lieu-tram-6.docx
│   └── du-lieu-tram-dac-biet.docx
│
├── 05-an-pham/                     # Ấn phẩm truyền thông / poster
│   ├── nguyen-tac-4-khong-2-phai.png
│   ├── nhan-dien-thu-doan-gia-danh-lua-dao.png
│   └── 4-cai-bay-tai-chinh-pho-bien.png
│
└── _archive/                       # Bản cũ / bản dự phòng (không dùng khi tổ chức)
```

### Phân biệt hai nhóm tài liệu trạm

- **`03-noi-dung-tram-btc/`** — *Nội bộ BTC*: gồm câu hỏi, **đáp án chấm** và **hệ thống Hint**. Chỉ Trưởng trạm giữ, **không phát cho học sinh**.
- **`04-dao-cu-hoc-sinh/`** — *Phát cho học sinh*: chỉ chứa **dữ liệu/hồ sơ chứng cứ** để các đội phân tích.

---

## Ba buổi học

### Buổi 1 — Chạy trạm “Truy tìm dấu vết số”
Hoạt động chính. Các đội nhận **Sổ tay điều tra viên**, di chuyển qua 6 trạm để thu thập chứng cứ, lập luận phá án và “giải cứu” tài khoản của Khang. Xen giữa là **Trạm đặc biệt** mô phỏng cuộc gọi lừa đảo OTP.

**Timeline gợi ý**

| Thời gian | Hoạt động |
|---|---|
| 14:00–14:15 | Tập hợp, ổn định, chia đội, điểm danh |
| 14:15–14:25 | Giới thiệu buổi học & thể lệ |
| 14:25–14:40 | Phổ biến nội quy, đăng ký SĐT đội trưởng |
| 14:40–14:45 | Trưởng trạm về vị trí, set up hồ sơ |
| 14:45 | Xuất phát |
| 14:45–16:45 | Hành trình chạy trạm (tối đa 20 phút/trạm) |
| ~15:15 | Kích hoạt SMS bí mật (OTP) |
| ~15:45 | Kích hoạt cuộc gọi giả mạo |
| 16:45–16:55 | Tập hợp, thu Sổ tay |
| 16:55–17:00 | Tổng kết, dặn dò |

### Buổi 2 — Lớp học An toàn số
Chuyên đề **“Các rủi ro tiềm ẩn trong thời đại số”**: mật khẩu, mã độc, lừa đảo trực tuyến, nhận diện đường link giả mạo… thông qua hệ thống câu đố mật khẩu và minigame.

### Buổi 3 — Lớp học Kỹ năng số
Chuyên đề **kỹ năng số & tổng kết chuỗi hoạt động**: khái niệm kỹ năng số, rủi ro môi trường số, sử dụng AI có trách nhiệm (4 nguyên tắc), minigame **“Real or AI”**, công bố kết quả và trao giải. Kết hợp với slide công bố đáp án của hoạt động chạy trạm

---

## Sáu trạm điều tra

| Trạm | Tên | Kỹ năng / Chủ đề | Đáp án cốt lõi |
|---|---|---|---|
| 1 | Truy vết đăng nhập | Phân tích log, IP giả/VPN, tư duy nhân–quả | Lệch múi vị trí HCM → Hà Nội → Singapore; hacker dùng Proxy/VPN, đổi mật khẩu; tên STK không phải Khang |
| 2 | Vạch trần email giả mạo | Phishing, typosquatting, email header, Tor | `faceb00k` (hai số 0); tên miền thật `com-login-identifier.net`; IP thuộc Tor |
| 3 | Phá giải mật khẩu | OSINT, thói quen đặt mật khẩu | `KhangCR7@19092008` (Tên + thần tượng + @ + ngày sinh) |
| 4 | Giải mã liên kết độc | Quét QR an toàn, phân loại URL | QR1 an toàn · QR2 mã độc (`.apk`) · QR3 lừa đảo (`faceb00k...net`) · QR4 an toàn |
| 5 | Rà soát lối sống số | Bảo mật 1 lớp, 2FA, quyền ứng dụng | Thiếu 2FA; gỡ quyền ứng dụng rác trên Facebook |
| 6 | Điểm mù trên Story | Metadata ảnh, mã vạch/QR, CCCD | Quên che mã vạch/QR trên vé → lộ số CCCD |
| ĐB | Cuộc gọi giả mạo | Kỹ thuật xã hội (social engineering), OTP | Không đọc OTP; cảnh giác số lạ |

---

## Cách tính điểm (tóm tắt)

- **6 trạm × 50 điểm = 300 điểm.**
- **Trạm đặc biệt (cuộc gọi OTP):** tỉnh táo **+50**, sập bẫy **−50**, đồng đội can ngăn **+30**.
- **Thưởng thời gian:** mỗi trạm tối đa 8 điểm (dưới 10 phút: +8 · 10–15 phút: +6 · 15–18 phút: +4 · 18–20 phút: +2 · chạm 20 phút: 0).
- **Tổng điểm tối đa:** khoảng **400 điểm**.
- **Hint:** trừ **10 điểm/lần**, tối đa **3 lần/đội** cho cả chương trình.
- Mỗi trạm tối đa **20 phút**, tối đa **2 đội** cùng lúc.

> Chi tiết đầy đủ xem `01-to-chuc/03-barem-diem.xlsx` và `01-to-chuc/02-noi-quy-va-quy-tac.docx`.

---

## Hướng dẫn sử dụng nhanh

1. **BTC** đọc `01-to-chuc/01-tong-quan-chay-tram.xlsx` để nắm timeline, phân công và luồng hoạt động.
2. **In ấn** theo `01-to-chuc/04-in-an-dung-cu.xlsx`:
   - Sổ tay điều tra viên: khổ **A5**;
   - Đạo cụ trạm 1: **A4 trắng đen**; đạo cụ trạm 3: **in màu**; các trạm còn lại theo hướng dẫn.
3. **Trưởng trạm** dùng `03-noi-dung-tram-btc/` (đề + đáp án + Hint) và `04-dao-cu-hoc-sinh/bang-theo-doi-truong-tram.docx` để bấm giờ, ghi điểm.
4. **Phát cho học sinh** Sổ tay + dữ liệu trạm trong `04-dao-cu-hoc-sinh/`.
5. **Trình chiếu** bằng slide trong `02-slide/`.
6. **Trang trí** bằng poster trong `05-an-pham/`.

---

## Lưu ý kỹ thuật

- **File lớn:** `02-slide/buoi-2-lop-hoc-an-toan-so.pptx` nặng ~151 MB, vượt giới hạn 100 MB/file của GitHub. Repo đã cấu hình **Git LFS** trong `.gitattributes`. Trước khi đẩy lên GitHub, chạy:
  ```bash
  git lfs install
  git add .
  git commit -m "Khoi tao bo hoc lieu Ky nang so 2026"
  git push
  ```
  Nếu không dùng Git LFS, hãy nén/giảm dung lượng slide hoặc lưu trữ ngoài (Google Drive) và để link trong README.
- Tên file dùng **ASCII không dấu, chữ thường, gạch nối** để tránh lỗi đường dẫn trên các nền tảng.
- `_archive/` chứa bản cũ/trùng lặp, có thể bỏ qua hoặc xóa khi phát hành chính thức.

---

## Ghi chú cần thống nhất trước khi in

Một số số liệu giữa các tài liệu chưa khớp, nên rà soát lại:

- **Trạm đặc biệt:** `02-noi-quy-va-quy-tac.docx` ghi mức **+20/−20/+20**, trong khi `03-barem-diem.xlsx` và `01-tong-quan-chay-tram.xlsx` ghi **+50/−50/+30**.
- **Trạm 6:** barem cộng các ý được **40 điểm** (10 + 20 + 10) nhưng bảng tổng hợp ghi **/50**. Cần bổ sung hoặc điều chỉnh thang điểm.

---

## Đóng góp & bản quyền (LISENCE)

Bộ học liệu được xây dựng phục vụ hoạt động giáo dục kỹ năng số cho học sinh. Khi sử dụng lại, vui lòng ghi nguồn và giữ nguyên tinh thần nội dung. Mọi góp ý, chỉnh sửa xin gửi qua Issue/Pull Request trên GitHub.

## Tác giả & Bản quyền (LICENSE)

* **Biên soạn & Thiết kế học liệu:** Trương Hoài Đức ([@anoskuns](https://github.com/anoskuns)) Sinh viên ngành Công nghệ Giáo dục, Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM (HCMUS).

* **Năm phát hành:** 2026

Bộ học liệu được xây dựng phục vụ hoạt động giáo dục kỹ năng số cho học sinh. Khi sử dụng lại, vui lòng ghi nguồn tác giả và giữ nguyên tinh thần nội dung. Mọi góp ý, chỉnh sửa xin gửi qua Issue/Pull Request trên GitHub.

> Nhân vật, tài khoản, số điện thoại, địa chỉ IP và các tình huống trong học liệu đều là **hư cấu**, chỉ dùng cho mục đích minh họa giáo dục.
