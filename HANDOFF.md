# Hướng dẫn dev: màn loading khi mở mini app (Option A)

- **Demo bấm thử:** https://mvu2501.github.io/loading-demo/
- **Code demo:** `index.html` (HTML/CSS/JS thuần). Mọi thông số dưới đây lấy từ file này.
- Kích thước tham chiếu: màn hình **390 × 844 pt**. Font: **Be Vietnam Pro**.

> Demo chỉ là prototype. Code vẽ Option B (vòng xoay) và D (3 chấm) vẫn còn trong `index.html` nhưng không dùng, khi làm thật có thể bỏ qua.

---

## 1. Luồng tổng quát

```
Trang chủ app Driver ──bấm icon dịch vụ──▶ Loading 1 ──▶ Loading 2 ──▶ Màn chính mini app
                                         (app Driver)   (mini app)
```

| Màn | Ai hiển thị | Thời gian trong demo |
|---|---|---|
| Loading 1 | App Driver, ngay khi người dùng bấm | 1.000 ms |
| Loading 2 | Mini app, trong lúc tải dữ liệu | 1.500 ms |
| Màn chính | Mini app | — |

Thời gian trong demo chỉ để minh hoạ. Khi làm thật, Loading 1 kéo dài đến khi mini app sẵn sàng vẽ màn đầu tiên, còn Loading 2 kéo dài đến khi mini app tải xong dữ liệu.

**Quan trọng:** Loading 1 và Loading 2 dùng **cùng một bố cục** (icon, tên, mô tả ở đúng cùng vị trí). Vì vậy lúc chuyển từ app Driver sang mini app, người dùng không thấy màn hình bị giật.

---

## 2. Bố cục chung (cả Loading 1 và Loading 2)

Nền trắng `#FFFFFF`. Các phần tử xếp dọc và căn giữa màn hình, với `padding-bottom: 40px` để khối nội dung nằm hơi cao hơn tâm.

| Phần tử | Thông số |
|---|---|
| Khung icon | 120 × 120, icon căn giữa |
| **Icon dịch vụ** | **84 × 84** (ảnh trong `img/`) |
| Khoảng cách khung icon → khối chữ → thanh loading | 20 |
| Tên dịch vụ | 20px, đậm 700, màu `#1C1C1A` |
| Khoảng cách tên → mô tả | 6 |
| Mô tả | "Đang mở dịch vụ…", 14px, màu `#5E5D58` |
| Vùng thanh loading | 64 × 3, `margin-top: -4px` (Loading 1 để trống vùng này nhưng vẫn giữ chỗ) |

Màu chủ đạo: xanh `#1A9E5C`.

---

## 3. Loading 1 (app Driver hiển thị)

Diễn ra cùng lúc ngay khi người dùng bấm:

1. **Nền trắng hiện dần** phủ lên trang chủ: opacity 0 → 1, **220 ms**, `ease-out`.
2. **Icon bay** từ vị trí icon vừa bấm trên trang chủ vào giữa màn hình:
   - `translate(dx, dy) scale(k)` → `none`, **480 ms**, `cubic-bezier(.25,.8,.25,1)`.
   - `dx, dy` = tâm icon trên trang chủ trừ tâm icon trên màn loading.
   - `k = kích thước icon trên trang chủ / (84 × 0.82)`. Hệ số 0.82 bù cho phần viền trống trong ảnh icon. Trong demo, icon trên trang chủ khoảng 40–42pt.
   - Đồng thời icon hiện dần: opacity 0 → 1, **300 ms**, `ease-out`.
3. **Khối chữ trồi lên:** dịch từ 8px bên dưới lên vị trí cũ, opacity 0 → 1, **320 ms**, trễ **140 ms**, `cubic-bezier(.2,.8,.2,1)`.

Loading 1 **không có** thanh loading.

---

## 4. Loading 2 (mini app hiển thị): Option A

Bố cục giữ nguyên như cuối Loading 1, không có hiệu ứng bay. Màn này thêm 2 hiệu ứng:

**a) Thanh chạy ngang (Option A)**
- Rãnh: 64 × 3, bo góc 2, màu `#EDEFEE`.
- Đoạn chạy: rộng 40% rãnh (≈ 25.6), cao 3, bo góc 2, màu `#1A9E5C`.
- Chuyển động: `translateX(-100%)` → `translateX(250%)` (tính theo độ rộng đoạn chạy), **1.200 ms**, `ease-in-out`, lặp vô hạn. Đoạn chạy bị cắt trong rãnh (`overflow: hidden`).
- Khi xuất hiện, cả thanh hiện dần trong **200 ms**.

**b) Ánh sáng lướt qua icon**
- Một lớp 84 × 84 đè lên icon, **dùng chính hình icon làm mask** để ánh sáng chỉ nằm trong hình icon.
- Nền lớp: `linear-gradient(110deg, transparent 38%, rgba(255,255,255,.75) 50%, transparent 62%)`, kích thước 250% × 100%.
- Chuyển động: dải sáng chạy từ phải sang trái (background-position 100% → 0%) trong 66% đầu của chu kỳ, 34% còn lại đứng yên. Chu kỳ **1.800 ms**, `ease-in-out`, lặp vô hạn. Hiện dần 200 ms.

---

## 5. Khi người dùng bật "Giảm chuyển động" (Reduce Motion)

- Bỏ hiệu ứng icon bay, icon chỉ hiện dần.
- Thanh loading chạy chậm lại: chu kỳ 3.000 ms.

---

## 6. Tài nguyên

| File | Dùng cho |
|---|---|
| `img/vi.png`, `vay.png`, `noxh.png`, `ungluong.png`, `tragop.png`, `baohiem.png`, `svc6–8.png` | Icon dịch vụ |
| `img/home.png`, `img/sheet.png`, `img/vsmart.png` | Ảnh chụp màn hình dùng làm nền demo, không cần cho bản thật |

Trong `index.html`:
- CSS: các class `.load`, `.ico`, `.bar`, `.shine`, `.txt`.
- JS: hàm `render()` (dựng màn loading) và `open()` (luồng thời gian).
