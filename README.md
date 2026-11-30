# 🏛️ Smart Heritage

> Hệ thống du lịch thông minh dùng **iBeacon (Bluetooth Low Energy)**: khi khách cầm điện thoại đến gần hiện vật, app tự bật thông tin và phát thuyết minh đa ngôn ngữ; ban quản lý số hóa hiện vật, quản lý thiết bị và xem thống kê trên Web Admin.
>
> Đồ án môn **Hệ quản trị Cơ sở dữ liệu** — trọng tâm là CSDL SQL Server (`database/`).

**Mục lục:** [1. Tổng quan](#1-tổng-quan) · [2. Tính năng](#2-tính-năng) · [3. Kiến trúc](#3-kiến-trúc) · [4. Cơ sở dữ liệu](#4-cơ-sở-dữ-liệu) · [5. Cấu trúc repo](#5-cấu-trúc-repository) · [6. Cài đặt lần đầu](#6-cài-đặt-lần-đầu) · [7. Thiết lập để demo](#7-thiết-lập-để-demo) · [8. Kiểm thử](#8-kiểm-thử) · [9. Phân công](#9-phân-công)

---

## 1. Tổng quan

| Vấn đề ở bảo tàng / di tích | Smart Heritage giải quyết |
| :--- | :--- |
| Bảng thông tin tĩnh, chỉ tiếng Việt | Nội dung và audio theo ngôn ngữ khách chọn (VI, EN, KO, JA, ZH) |
| Quét QR thủ công từng hiện vật | Tự nhận diện bằng iBeacon khi khách đứng trong bán kính kích hoạt (mặc định 2,0 m) |
| Ban quản lý không đo được mức quan tâm | Ghi lượt xem, thời gian dừng, ngôn ngữ; Dashboard + xuất CSV/PDF |

```mermaid
flowchart TD
    A[iBeacon cạnh hiện vật phát UUID/Major/Minor] --> B[App khách bắt sóng, ước lượng khoảng cách từ RSSI]
    B --> C{Trong bán kính kích hoạt<br/>và hết thời gian chống lặp 5 phút?}
    C -- Không --> D[Bỏ qua, không làm phiền khách]
    C -- Có --> E[GET /api/beacons/resolve?major&minor&lang]
    E --> F[Popup hiện vật + Audio Guide]
    F --> G[Lưu đệm trên máy: rời vùng sóng vẫn nghe tiếp]
    G --> H[POST /api/visit-logs: thời gian xem → Dashboard W2]
```

---

## 2. Tính năng

| Nhóm | Chức năng |
| :--- | :--- |
| **Tài khoản & ngôn ngữ** | Đăng ký/đăng nhập email + mật khẩu, chế độ **Khách** (mã thiết bị riêng), chọn ngôn ngữ; phân quyền `ADMIN` / `CONTENT_MANAGER` / `VISITOR` |
| **Nhận diện iBeacon** | Quét BLE liên tục, bán kính kích hoạt theo từng beacon (Admin đặt ở W5), chống lặp 5 phút, beacon `LOST_SIGNAL` hoặc chưa gắn hiện vật bị bỏ qua |
| **Nội dung & offline** | Mô tả ngắn, câu chuyện chi tiết, ảnh, audio `.mp3` (ExoPlayer) theo ngôn ngữ; lưu đệm SQLite trên máy |
| **Bản đồ** | Sơ đồ mặt bằng có ghim vị trí hiện vật/beacon |
| **Yêu thích, lịch sử, đánh giá** | Thả tim, xem lại hiện vật đã qua (theo tài khoản hoặc thiết bị), chấm 1–5 sao + bình luận |
| **Web Admin W1–W8** | W1 đăng nhập · W2 thống kê + CSV/PDF · W3/W4 hiện vật đa ngôn ngữ + upload ảnh/MP3 · W5 thiết bị iBeacon · W6 bản đồ, kéo thả tọa độ · W7 kiểm duyệt đánh giá · W8 ngôn ngữ & tài khoản |
| **Beacon Sim** | App Android phát iBeacon giả lập (thay cục beacon thật khi demo) — `beacon-sim/README.md` |

---

## 3. Kiến trúc

```mermaid
flowchart LR
    BLE["iBeacon /<br/>Beacon Sim (điện thoại 2)"] -. "BLE: UUID, Major, Minor" .-> APP["App khách Android<br/>Kotlin + Compose"]
    APP -- "REST JSON + JWT" --> API["FastAPI (Python 3.12)<br/>+ /static ảnh, MP3"]
    WEB["Web Admin<br/>React 19 + Vite + TS"] -- "REST + JWT (ADMIN/CM)" --> API
    API -- "SQLAlchemy + pyodbc" --> DB[("SQL Server<br/>SmartHeritageDB")]
```

| Thành phần | Công nghệ | Phiên bản cần cài |
| :--- | :--- | :--- |
| CSDL | SQL Server 2019/2022 (Developer/Express) + SSMS, ODBC Driver 17/18 | — |
| Backend | FastAPI 0.115, SQLAlchemy 2.0, pyodbc, JWT HS256, mật khẩu PBKDF2-SHA256 có salt | **Python 3.12 (64-bit)** — không dùng 3.14 (thiếu wheel `pyodbc`) |
| Web Admin | React 19, Vite, TypeScript | Node.js 20 LTS |
| App khách, Beacon Sim | Kotlin, Jetpack Compose, AltBeacon, Retrofit, Media3 ExoPlayer, Coil | Android Studio (JDK 17 đi kèm), điện thoại Android 8+ có BLE |

API đầy đủ xem ở Swagger `http://localhost:8000/docs` khi backend đang chạy. API quản trị cần token `ADMIN`/`CONTENT_MANAGER`; `/api/users*` chỉ `ADMIN`; app khách chỉ thấy hiện vật `PUBLISHED`.

---

## 4. Cơ sở dữ liệu

Toàn bộ nằm trong `database/init_schema.sql`: **8 bảng, 7 index (1 UNIQUE có lọc), 2 view, 1 hàm bảng, 8 stored procedure**, bật **SNAPSHOT isolation**, kèm dữ liệu mẫu (mật khẩu đã băm).

| Kiến thức HQTCSDL | Áp dụng trong dự án |
| :--- | :--- |
| 3 mức trừu tượng | Vật lý: clustered/non-clustered index · Luận lý: 8 bảng + khóa, `CHECK`, `UNIQUE` · Khung nhìn: `vw_PublicArtifacts_VI_EN`, `vw_BeaconHealthMonitor` |
| Chỉ mục | Index phủ (`INCLUDE`) cho `VisitLogs` theo ngày/tài khoản/thiết bị; truy vấn SARGable (bỏ `OR` giữa hai cột); `UX_Beacons_Artifact … WHERE artifact_id IS NOT NULL` cho nhiều beacon chưa gắn nhưng 1 hiện vật tối đa 1 beacon |
| Giao tác (ACID) | `BEGIN TRAN … COMMIT/ROLLBACK`, `SET XACT_ABORT ON`, `@@ROWCOUNT`, `@@TRANCOUNT` |
| Điều khiển đồng thời | `sp_ResolveBeacon_ReadCommitted` (chống đọc dữ liệu rác) · `sp_GetArtifactConsistent_RepeatableRead` (đọc không lặp lại) · `sp_DashboardSnapshot_Serializable` (bóng ma) · `sp_AssignBeaconSafe_UpdLock`, `sp_AddVisitDuration_UpdLock` (mất cập nhật) · `sp_ToggleFavorite_UpdLock` (`UPDLOCK, HOLDLOCK`: bấm tim đồng thời không sinh dòng trùng) · Dashboard W2 đọc ở mức `SNAPSHOT` (không chờ giao tác ghi) |
| Lập trình T-SQL | `sp_GenerateNextArtifactCode` (`WHILE` cấp mã `HV-xxx`), `sp_AuditBeaconHealth_Cursor` (`CURSOR`), hàm bảng `fn_LocalizedArtifacts(@lang)` cho nội dung đa ngôn ngữ |
| Bảo mật | Tùy chọn `database/security/create_app_login.sql`: login riêng chỉ có quyền đọc/ghi dữ liệu và gọi SP, thay cho `sa` |

```mermaid
erDiagram
    SITES ||--o{ ARTIFACTS : "chứa"
    ARTIFACTS ||--o| BEACONS : "được gắn"
    ARTIFACTS ||--o{ ARTIFACT_TRANSLATIONS : "bản dịch"
    LANGUAGES ||--o{ ARTIFACT_TRANSLATIONS : "ngôn ngữ"
    USERS ||--o{ VISIT_LOGS : "lịch sử"
    ARTIFACTS ||--o{ VISIT_LOGS : "được xem"
    BEACONS ||--o{ VISIT_LOGS : "kích hoạt"
    USERS ||--o{ FEEDBACKS : "đánh giá"
    ARTIFACTS ||--o{ FEEDBACKS : "nhận đánh giá"
```

| Bảng | Vai trò |
| :--- | :--- |
| `Users` | Tài khoản, vai trò, ngôn ngữ ưa thích, khóa/mở |
| `Sites` | Khu di tích, ảnh sơ đồ mặt bằng |
| `Artifacts` | Hiện vật (VI/EN ngay trong bảng), ảnh, audio, tọa độ, trạng thái `PUBLISHED/DRAFT/HIDDEN` |
| `Languages`, `ArtifactTranslations` | Ngôn ngữ bật/tắt (W8) và bản dịch KO/JA/ZH… |
| `Beacons` | Mã `BC-xxx`, UUID/Major/Minor, bán kính kích hoạt, pin, trạng thái `ACTIVE/LOW_BATTERY/LOST_SIGNAL` |
| `VisitLogs` | Lượt xem, thời gian, ngôn ngữ, yêu thích — theo tài khoản hoặc mã thiết bị |
| `Feedbacks` | Số sao, bình luận, ẩn/hiện + lý do ẩn |

**DB đã tạo từ trước?** Không chạy lại `init_schema.sql` (script xóa và tạo lại toàn bộ dữ liệu). Dùng migration — idempotent, không xóa dữ liệu, chạy nhiều lần vẫn an toàn:

```powershell
cd backend
.\.venv\Scripts\python scripts\apply_migrations.py            # áp database/migrations/01..05 theo thứ tự
.\.venv\Scripts\python scripts\rehash_plaintext_passwords.py  # băm mật khẩu mẫu dạng thô (mật khẩu không đổi)
```

---

## 5. Cấu trúc repository

```text
SmartHeritage/
├── database/
│   ├── init_schema.sql            # Tạo mới SmartHeritageDB + dữ liệu mẫu
│   ├── migrations/                # Nâng cấp DB đã có (01–05) + build_objects_migration.py
│   └── security/create_app_login.sql
├── backend/                       # FastAPI
│   ├── app/                       # main.py, auth.py (JWT, RBAC), database.py, schemas.py
│   │   └── routers/               # auth, artifact, beacon, analytics, language
│   ├── scripts/                   # apply_migrations, rehash_plaintext_passwords, seed_demo_visits
│   ├── static/                    # Ảnh, audio mẫu, sơ đồ; file Admin tải lên cũng nằm ở đây
│   └── tests/                     # pytest (cần SQL Server cho phần lớn test)
├── admin-web/                     # Web Admin React + Vite
│   └── src/                       # App.tsx (khung), api.ts, pages/W1_Login … W8_Users
├── mobile/                        # App khách Android (Kotlin + Compose)
├── beacon-sim/                    # App phát iBeacon giả lập
└── deploy/                        # Chạy production: windows/run-production.ps1, docker/ (xem deploy/README.md)
```

---

## 6. Cài đặt lần đầu

Mọi lệnh chạy bằng PowerShell từ thư mục gốc repo.

### 6.1. Cơ sở dữ liệu

1. Mở **SSMS**, kết nối server của máy (ghi lại *Server name*, vd. `localhost` hoặc `.\SQLEXPRESS`).
2. **File → Open → File…** chọn `database/init_schema.sql` → **F5**. Script tạo `SmartHeritageDB` kèm dữ liệu mẫu.
   *Máy đã có DB thì bỏ qua bước này, chạy migration ở [mục 4](#4-cơ-sở-dữ-liệu) sau khi cài backend.*

### 6.2. Backend

```powershell
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
Copy-Item .env.example .env      # rồi sửa DB_SERVER cho đúng Server name ở SSMS
.\.venv\Scripts\python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Kiểm: `http://localhost:8000/api/health-db` phải trả về kết nối thành công; Swagger ở `http://localhost:8000/docs`.

### 6.3. Web Admin (cửa sổ terminal thứ hai)

```powershell
cd admin-web
npm install
npm run dev                       # http://localhost:5173
```

### 6.4. App khách và Beacon Sim

Cần Android SDK. Lần đầu tạo `mobile/local.properties` và `beacon-sim/local.properties` chứa dòng `sdk.dir=<đường dẫn Android SDK>` (vd. `sdk.dir=D\:\\Android\\SDK`), hoặc mở thư mục bằng Android Studio một lần.

```powershell
$env:JAVA_HOME = "D:\Android\Android Studio\jbr"   # JDK đi kèm Android Studio (đổi theo máy)
cd mobile;     .\gradlew.bat assembleDebug; cd ..
cd beacon-sim; .\gradlew.bat assembleDebug; cd ..
```

| APK | Đường dẫn sau khi build | Cài lên |
| :--- | :--- | :--- |
| App khách Smart Heritage | `mobile\app\build\outputs\apk\debug\app-debug.apk` | Điện thoại A (khách) |
| Beacon Sim | `beacon-sim\app\build\outputs\apk\debug\app-debug.apk` | Điện thoại B (trạm phát) |

Cài qua cáp: `adb install -r <đường dẫn apk>`, hoặc chép file APK sang điện thoại rồi mở để cài.

---

## 7. Thiết lập để demo

### 7.1. Cần chuẩn bị

- 1 laptop đã cài xong [mục 6](#6-cài-đặt-lần-đầu) (SQL Server, backend, web).
- 2 điện thoại Android có BLE: **A** cài app khách, **B** cài Beacon Sim. Windows không phát được iBeacon, nên bắt buộc có máy B.
- Laptop và 2 điện thoại **cùng một mạng Wi-Fi**, mạng đặt ở chế độ **Private** trên Windows. Dùng điểm phát từ điện thoại thứ ba cũng được nếu Wi-Fi trường chặn kết nối giữa các máy.

### 7.2. Các bước trước buổi demo

1. **Cập nhật mã nguồn và DB**

   ```powershell
   git checkout main; git pull
   cd backend; .\.venv\Scripts\python scripts\apply_migrations.py; cd ..
   ```

2. **(Nên làm) Sinh dữ liệu thống kê** để W2 có biểu đồ 30 ngày:
   `cd backend; .\.venv\Scripts\python scripts\seed_demo_visits.py` (xóa lại bằng `--clear`).
3. **Chạy hệ thống ở chế độ production** (một tiến trình phục vụ cả API và Web Admin). Mở PowerShell **bằng quyền Administrator** lần đầu để mở tường lửa:

   ```powershell
   powershell -ExecutionPolicy Bypass -File deploy\windows\run-production.ps1 -OpenFirewall
   ```

   Lần sau không cần quyền Administrator và có thể bỏ `-OpenFirewall`. Muốn chạy kiểu phát triển thì dùng 6.2 + 6.3 (web ở cổng 5173).
4. **Lấy IP laptop:** `ipconfig` → dòng *IPv4 Address* của Wi-Fi, vd. `192.168.1.5`.
5. **Kiểm từ trình duyệt điện thoại:** mở `http://192.168.1.5:8000/healthz`. Không mở được thì xem [7.5](#75-sự-cố-thường-gặp).
6. **Điện thoại A (app khách):** màn Đăng nhập (hoặc tab Cá nhân) → **Máy chủ** → nhập `192.168.1.5:8000` → **Kiểm tra kết nối** → **Lưu**. Bật Bluetooth + Vị trí, cho phép quyền *Thiết bị ở gần* và *Vị trí* khi app hỏi.
7. **Điện thoại B (Beacon Sim):** nhập `192.168.1.5:8000` → **Tải** để lấy danh sách beacon đúng như W5.
8. **Đăng nhập Web Admin** trên laptop: `http://localhost:8000/` (production) hoặc `http://localhost:5173/` (dev).

### 7.3. Dữ liệu mẫu

Tất cả tài khoản mẫu có mật khẩu `123456` — **đổi trước khi cho người ngoài dùng** (W8 → Sửa → Đặt lại mật khẩu).

| Email | Vai trò | Dùng để |
| :--- | :--- | :--- |
| `ngocanh@smartheritage.vn` | ADMIN | Web Admin đầy đủ W1–W8 |
| `minhduc@smartheritage.vn` | CONTENT_MANAGER | Web Admin, không vào được quản lý tài khoản |
| `nguyenvana@email.com` | VISITOR | Đăng nhập app khách (không vào được Web Admin) |

| Beacon | Hiện vật | Minor | Trạng thái | Khi phát từ Beacon Sim |
| :--- | :--- | :--- | :--- | :--- |
| BC-001 | HV-001 Trống đồng Ngọc Lũ | 101 | ACTIVE | Bật popup |
| BC-002 | HV-002 Bình gốm Chu Đậu | 102 | ACTIVE (bán kính 2,5 m) | Bật popup |
| BC-003 | HV-003 Tượng Apsara | 103 | LOW_BATTERY (bán kính 1,5 m) | Bật popup, cần đứng gần hơn |
| BC-004 | HV-004 Thạp đồng Đào Thịnh | 104 | LOST_SIGNAL | **Không** bật (đúng nghiệp vụ) |
| BC-005 | HV-005 Ấn vàng Triều Nguyễn | 105 | ACTIVE | Bật popup |

UUID chung: `FDA50693-A4E2-4FB1-AFCF-C6EB07647825`, Major `1`.

### 7.4. Kịch bản demo gợi ý (~15 phút)

| # | Thao tác | Điều cần thấy |
| :--- | :--- | :--- |
| 1 | Web: đăng nhập `ngocanh@…` (W1) → **W2** | Thẻ số liệu, Top hiện vật, lượt theo ngày, tỷ lệ ngôn ngữ; bấm **Xuất CSV** / **Xuất PDF** |
| 2 | **W3 → Thêm hiện vật (W4)** | Mã `HV-xxx` tự cấp (`sp_GenerateNextArtifactCode`); nhập VI/EN, tải ảnh + MP3, chọn *Đang hiển thị* |
| 3 | **W5** | Danh sách beacon, trạng thái pin/tín hiệu; sửa bán kính kích hoạt; gắn beacon vào hiện vật mới |
| 4 | **W6** | Kéo ghim beacon trên sơ đồ để đổi tọa độ |
| 5 | Máy A: chọn ngôn ngữ, vào chế độ Khách hoặc đăng nhập `nguyenvana@…` | Trang chủ liệt kê hiện vật đang hiển thị |
| 6 | Máy B: chọn công suất **Cao (gần)** → **Phát BC-001**, đặt cạnh máy A | Máy A bật popup Trống đồng Ngọc Lũ trong vài giây → mở chi tiết, nghe audio |
| 7 | Giữ nguyên máy B | Không bật lại (chống lặp 5 phút) |
| 8 | Máy B chuyển sang **BC-002** | Máy A bật hiện vật mới ngay |
| 9 | Máy B phát **BC-004**, rồi thử công suất **Thấp (xa)** | Không có popup: beacon mất tín hiệu / khách ở ngoài bán kính |
| 10 | Máy A: thả tim, gửi đánh giá 5 sao, xem tab Yêu thích & Lịch sử | Dữ liệu lưu theo tài khoản/thiết bị |
| 11 | Web **W7** → ẩn đánh giá vừa gửi (kèm lý do) · **W2** tải lại | Đánh giá biến khỏi app; lượt xem mới được cộng vào thống kê |
| 12 | **W8**: tắt một ngôn ngữ | App khách không còn cho chọn ngôn ngữ đó |
| 13 | Phần CSDL (SSMS) | Mở các SP/view/index trong `init_schema.sql`; chạy `backend\.venv\Scripts\python -m pytest backend\tests\test_db_optimizations.py -v` để chứng minh bấm tim đồng thời không sinh dòng trùng và Dashboard không bị chặn bởi giao tác ghi |

Sau buổi demo: `cd backend; .\.venv\Scripts\python scripts\seed_demo_visits.py --clear` để xóa lượt tham quan giả.

### 7.5. Sự cố thường gặp

| Hiện tượng | Cách xử lý |
| :--- | :--- |
| `/api/health-db` báo lỗi | `DB_SERVER` trong `backend/.env` chưa đúng *Server name* của SSMS, hoặc dịch vụ SQL Server chưa chạy |
| Điện thoại không mở được `http://<IP>:8000/healthz` | Tường lửa chặn cổng 8000 (chạy lại script với `-OpenFirewall` bằng quyền Admin), Wi-Fi đang ở chế độ *Public*, hoặc mạng chặn kết nối giữa các máy (dùng điểm phát riêng) |
| Không có popup | Bluetooth/Vị trí trên máy A đang tắt hoặc chưa cấp quyền; beacon đang phát là BC-004 hoặc chưa gắn hiện vật; vừa bật trong vòng 5 phút (chọn beacon khác); để hai máy sát nhau với công suất Cao |
| Nút tim / thống kê lỗi 500 | DB thiếu SP hoặc cấu hình mới → chạy `scripts\apply_migrations.py` |
| Web Admin trắng ở `:8000/` | Chưa build web: chạy lại `run-production.ps1` không kèm `-SkipBuild` |
| `pip install` lỗi `pyodbc` | Đang dùng Python khác 3.12: xóa `.venv`, tạo lại bằng `py -3.12 -m venv .venv` |
| Gradle báo thiếu JDK / SDK | Đặt `JAVA_HOME` như 6.4 và tạo `local.properties` có `sdk.dir` |

Triển khai ra ngoài mạng nội bộ (Cloudflare Tunnel, Docker + HTTPS) và danh sách việc bảo mật bắt buộc: xem [`deploy/README.md`](deploy/README.md).

---

## 8. Kiểm thử

```powershell
backend\.venv\Scripts\python -m pytest backend\tests -q                    # backend (cần SQL Server; test DB tự bỏ qua nếu không kết nối được)
cd admin-web; npm run build; npm run lint; cd ..                            # web
cd mobile; .\gradlew.bat testDebugUnitTest assembleDebug; cd ..             # app khách
cd beacon-sim; .\gradlew.bat testDebugUnitTest assembleDebug; cd ..         # beacon sim
```

Quy trình nhóm: mỗi việc một nhánh `feature/<việc>` tách từ `develop`, mở Pull Request vào `develop`; `main` là bản đã kiểm để nộp và bảo vệ.

---

## 9. Phân công

| Thành viên | Vai trò | Phạm vi |
| :--- | :--- | :--- |
| **Phạm Gia Khiêm** (TV1, Leader) | CSDL, Backend, khung Web | `database/`, `backend/`, `admin-web/src/App.tsx`, `api.ts`, W1, W2, tích hợp và triển khai |
| **Nguyễn Tuấn Khang** (TV2) | App Android | `mobile/` — 10 màn hình, quét BLE, audio, lưu đệm |
| **Minh Tâm** (TV3) | Web Admin W3, W4 | `W3_Artifacts.tsx`, `W4_ArtifactForm.tsx` |
| **Trần Huỳnh Duy** (TV4) | Web Admin W5, W6 | `W5_Beacons.tsx`, `W6_FloorMap.tsx` |
| **Phạm Ngọc Tâm** (TV5) | Web Admin W7, W8, Figma | `W7_Feedbacks.tsx`, `W8_Users.tsx`, thiết kế Figma và dữ liệu mẫu |
