Demo: https://mvu2501.github.io/loading-demo/ · Source: `index.html` · Frame 390 × 844 · Font Be Vietnam Pro · Accent `#1A9E5C`

## 1. Mô tả

`Driver home → tap service → Loading 1 (Driver) → Loading 2 (mini app) → mini app home`

- **Loading 1:** do app Driver hiển thị cho đến khi mini app vẽ được frame đầu tiên.
- **Loading 2:** do mini app hiển thị cho đến khi tải xong dữ liệu.
- Hai màn dùng chung bố cục để lúc chuyển giữa Driver và mini app không bị giật. Thời gian trong demo (1000 ms / 1500 ms) chỉ để minh hoạ.

## 2. Layout

| Element | Spec |
|---|---|
| Background | `#FFFFFF` |
| Stack | Cột dọc, căn giữa, gap 20, padding-bottom 40 |
| Icon | 128 × 128 |
| Title | 20 / 700 / `#1C1C1A` |
| Subtitle | "Đang mở dịch vụ…" 14 / 400 / `#5E5D58`, margin-top −4 (ngay dưới title) |
| Progress slot | 64 × 3, margin-top −4 (Loading 1 vẫn giữ chỗ nhưng để trống) |

## 3. Loading 1: motion

| Target | Animation | Duration | Easing |
|---|---|---|---|
| Background | opacity 0 → 1 | 220 ms | ease-out |
| Icon | bay từ icon trên home: `translate(dx,dy) scale(k)` → identity, với `k = homeIconSize / (128 × 0.82)` | 480 ms | `cubic-bezier(.25,.8,.25,1)` |
| Icon | opacity 0 → 1 | 300 ms | ease-out |
| Text | translateY 8 → 0, opacity 0 → 1, delay 140 ms | 320 ms | `cubic-bezier(.2,.8,.2,1)` |

## 4. Loading 2: motion

Bố cục giữ nguyên như cuối Loading 1, không có hiệu ứng bay.

| Target | Spec |
|---|---|
| Progress bar | Track `#EDEFEE`, radius 2. Thumb rộng 40% track, màu `#1A9E5C`, `translateX(-100% → 250%)`, 1200 ms ease-in-out, loop, cắt trong track. Fade in 200 ms. |
| Icon shine | Overlay 128 × 128, mask bằng chính hình icon. `linear-gradient(110deg, transparent 38%, rgba(255,255,255,.75) 50%, transparent 62%)`, size 250%. Dải sáng chạy từ phải sang trái (position 100% → 0%) trong 66% đầu chu kỳ, phần còn lại đứng yên. Chu kỳ 1800 ms ease-in-out, loop. |

## 5. Reduce Motion

Bỏ hiệu ứng icon bay (chỉ giữ fade). Chu kỳ progress bar tăng lên 3000 ms.

## 6. Assets

Icon dịch vụ: `img/{vi,vay,noxh,ungluong,tragop,baohiem,svc6,svc7,svc8}.png`. Các file `home.png`, `sheet.png`, `vsmart.png` chỉ là ảnh chụp màn hình làm nền demo.
