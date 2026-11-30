# Smart Heritage — Web Admin (W1–W8)

React 19 + Vite + TypeScript. Cài đặt chung và hướng dẫn demo: [README gốc](../README.md).

```powershell
npm install
npm run dev      # http://localhost:5173, gọi API ở http://localhost:8000
npm run build    # ra dist/ — backend production phục vụ thư mục này ở "/"
npm run lint
```

Backend ở máy/cổng khác: tạo `admin-web/.env.local` với `VITE_API_BASE=http://<IP>:8000`. Bản build production (`.env.production`) để trống biến này nên gọi API cùng địa chỉ với trang web.

| File | Nội dung |
| :--- | :--- |
| `src/App.tsx` | Khung sidebar + header, điều hướng W1–W8, kiểm vai trò |
| `src/api.ts` | `apiFetch<T>()` tự gắn JWT, phiên đăng nhập, `STAFF_ROLES` |
| `src/pages/W1_Login.tsx` · `W2_Dashboard.tsx` | Đăng nhập · thống kê, xuất CSV/PDF |
| `src/pages/W3_Artifacts.tsx` · `W4_ArtifactForm.tsx` | Danh sách hiện vật · thêm/sửa đa ngôn ngữ, tải ảnh/MP3 |
| `src/pages/W5_Beacons.tsx` · `W6_FloorMap.tsx` | Thiết bị iBeacon · bản đồ, kéo thả tọa độ |
| `src/pages/W7_Feedbacks.tsx` · `W8_Users.tsx` | Kiểm duyệt đánh giá · ngôn ngữ và tài khoản |
| `public/*.svg`, `*.png` | Icon và hình nền xuất từ Figma |

Chỉ tài khoản `ADMIN` / `CONTENT_MANAGER` đăng nhập được; màn tài khoản (W8) chỉ `ADMIN`. Danh sách endpoint: Swagger `http://localhost:8000/docs`.
