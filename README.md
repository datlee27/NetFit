# NetFit — AI-Powered Personal Fitness, Nutrition & PT Training Platform

**NetFit** là nền tảng quản lý tập luyện thể hình, theo dõi dinh dưỡng cá nhân hóa và kết nối Huấn luyện viên cá nhân (PT), tích hợp AI (Google Gemini / Groq LLM), thanh toán trực tuyến VietQR qua **PayOS** và thông báo thời gian thực qua **SignalR**.

- 🌐 **Live Frontend Demo:** [https://net-fit-rho.vercel.app](https://net-fit-rho.vercel.app)
- 📦 **Original Team Repository (SWP391 Group 06):** [fptu-se-su26/swp391-su26-ai-audit-project-swp391_se20a02_group-06](https://github.com/fptu-se-su26/swp391-su26-ai-audit-project-swp391_se20a02_group-06)

---

## 📌 Nguồn Gốc Dự Án & Quá Trình Phát Triển Tiếp (Project Origin & Evolution)

Dự án khởi đầu từ đồ án nhóm môn **SWP391 (Group 06 — FPT University)** tại repository gốc:  
👉 **[https://github.com/fptu-se-su26/swp391-su26-ai-audit-project-swp391_se20a02_group-06](https://github.com/fptu-se-su26/swp391-su26-ai-audit-project-swp391_se20a02_group-06)**

Sau khi hoàn thành giai đoạn đồ án môn học, repository **NetFit** này được tách và tiếp tục phát triển cá nhân nhằm hoàn thiện sản phẩm theo chuẩn production, xử lý các lỗi còn tồn đọng từ bản gốc và bổ sung nhiều tính năng thực tế:

### Các nâng cấp & bản vá chính sau khi tách từ repo gốc
- **Thanh toán trực tuyến PayOS (VietQR):** Tích hợp quy trình tạo link thanh toán, hiển thị mã QR ngân hàng, xác thực chữ ký Webhook (`ChecksumKey`) và cập nhật trạng thái đơn hàng/gói tập tự động.
- **Đa ngôn ngữ toàn hệ thống (i18n VI / EN):** Chuẩn hóa UI tiếng Anh và triển khai bản địa hóa tiếng Việt đầy đủ cho tất cả vai trò (Public, Member, PT, Admin).
- **Cải tiến Workout & Nutrition:**
  - Chuyển sinh lịch tập tuần sang cơ chế split schedule dựa trên dữ liệu thực tế trong DB và lọc theo chấn thương người dùng (`WorkoutsController`).
  - Hoàn thiện luồng theo dõi dinh dưỡng hằng ngày (calo, macro, lượng nước, gợi ý phục hồi và quản lý bữa ăn qua `NutritionController`).
- **Xử lý lỗi & Tăng độ ổn định (Reliability & Bug Fixes):**
  - Bổ sung `ErrorPage` và React Error Boundary tránh lỗi trắng màn hình khi gặp ngoại lệ runtime.
  - Sửa lỗi phân biệt hoa/thường khi đăng nhập email (`case-insensitive auth`), sửa lỗi xác thực token khi đổi mật khẩu và luồng OTP quên mật khẩu.
  - Chuẩn hóa múi giờ hệ thống về **UTC+7** (giờ Việt Nam).
  - Khắc phục lỗi EF Core / Pomelo khi nâng cấp lên **.NET 9.0** và bổ sung auto-migration kiểm tra cột an toàn khi khởi động.
- **Đánh giá & Quản trị (Reviews & Admin UX):**
  - Xây dựng hệ thống đánh giá dịch vụ (`WebsiteReviews`), Marquee slider hiển thị các đánh giá 4–5 sao mới nhất trên trang chủ, cùng phân trang và kiểm duyệt ở Admin Dashboard.
- **Bảo mật & Vận hành (Security & DevOps):**
  - Rà soát và loại bỏ toàn bộ thông tin nhạy cảm (API keys, mật khẩu DB, secrets) khỏi source code, chuyển sang quản lý qua `.env` và `.env.example`.
  - Xây dựng bộ script chạy ngầm cho macOS & Windows (`start_netfit.sh`, `status_netfit.sh`, `stop_netfit.sh`, `run_background.ps1`) phục vụ MySQL + Backend + Ngrok tunnel.

---

## 🌟 Tính Năng Chính (Key Features)

### 👤 1. Hội Viên (Member)
- **Xác thực & Bảo mật:** Đăng ký/Đăng nhập Email & Mật khẩu, đăng nhập Google OAuth 2.0, quên mật khẩu với Email OTP, đổi mật khẩu và quản lý hồ sơ cá nhân.
- **Lộ trình tập luyện (Workout Plan):** Đề xuất lịch tập chia nhóm cơ (split schedule) dựa trên mục tiêu, thể trạng và chấn thương; theo dõi tiến độ buổi tập và chỉ số cơ thể (`BodyMetrics`).
- **Dinh dưỡng & Nước uống (Nutrition Tracking):** Tính toán nhu cầu calo/macros, ghi nhận bữa ăn, theo dõi lượng nước hằng ngày, nhắc nhở uống nước tự động và gợi ý phục hồi.
- **AI Fitness Assistant:** Trò chuyện tư vấn tập luyện và dinh dưỡng trực tiếp qua Gemini / Groq LLM.
- **Đặt lịch PT & Thanh toán:** Tìm kiếm PT, đặt lịch tập 1-1, mua gói thành viên và thanh toán qua **PayOS VietQR**.
- **Thông báo Realtime:** Nhận thông báo tức thời qua **SignalR** (`/r/notifications`).

### 🏋️‍♂️ 2. Huấn Luyện Viên (PT)
- **Quản lý lịch dạy & Yêu cầu (`Schedules`, `Jobs`):** Thiết lập lịch làm việc, tiếp nhận và quản lý lịch hẹn với học viên.
- **Quản lý học viên (`PTClients`, `PTDashboard`):** Theo dõi hồ sơ, tiến độ tập luyện và hỗ trợ lộ trình cho học viên.
- **Đóng góp bài tập (`ExerciseRequests`):** Tạo và gửi bài tập mới kèm hướng dẫn để Admin phê duyệt vào thư viện chung.

### 🛡️ 3. Quản Trị Viên (Admin)
- **Quản lý hệ thống:** Quản lý tài khoản Member/PT, phân quyền, gói dịch vụ (`ProductPackages`) và đơn hàng/thanh toán (`Orders`, `Payments`).
- **Kiểm duyệt nội dung:** Duyệt yêu cầu bài tập từ PT, quản lý thư viện bài tập/thực phẩm và kiểm duyệt đánh giá người dùng (`AdminReviews`).
- **Thống kê tổng quan (`Dashboard`):** Theo dõi doanh thu, lượt đăng ký và tình trạng hoạt động của nền tảng.

---

## 🛠️ Công Nghệ Sử Dụng (Tech Stack)

| Thành phần | Công nghệ & Thư viện |
| :--- | :--- |
| **Backend** | C# / **.NET 9.0** ASP.NET Core Web API, Clean Architecture, **MediatR** (CQRS), **AutoMapper**, **FluentValidation**, **Entity Framework Core 9** + **Pomelo MySQL**, **JWT Bearer**, **SignalR**, **DotNetEnv**, **MailKit**, **PayOS**, **Cloudinary** |
| **Frontend** | **React 19**, **TypeScript**, **Vite**, **Tailwind CSS v4**, **shadcn/ui**, **Chakra UI**, **Framer Motion**, **React Router v6**, **Zustand**, **SWR**, **Axios**, **i18next**, **React Hook Form** + **Zod**, **Recharts**, `@react-oauth/google`, `@microsoft/signalr` |
| **Database** | **MySQL 8.0** |
| **AI Integration** | Google **Gemini API** & **Groq LLM** (`llama-3.3-70b-versatile`) |

---

## 📂 Cấu Trúc Thư Mục (Project Structure)

```text
NetFit/
├── backend/
│   ├── FitnessTrainingSystem.sln
│   ├── .env.example                                  # Mẫu biến môi trường Backend
│   └── src/
│       ├── FitnessTrainingSystem.Domain/             # Entities, Enums, Domain Exceptions
│       ├── FitnessTrainingSystem.Application/        # CQRS (MediatR), DTOs, Interfaces, Mappings, Validators
│       ├── FitnessTrainingSystem.Infrastructure/     # EF Core DbContext, Repositories, External Services, SignalR Hubs
│       └── FitnessTrainingSystem.WebApi/             # REST Controllers, Middlewares, Program.cs
├── frontend/
│   ├── .env.example                                  # Mẫu biến môi trường Frontend
│   ├── package.json
│   ├── vite.config.ts
│   └── src/
│       ├── api/                                      # API service modules
│       ├── components/                               # Reusable & UI components
│       ├── context/                                  # Auth, Notification & Theme contexts
│       ├── features/                                 # Feature modules (auth, workout, nutrition, pt, admin...)
│       ├── i18n/                                     # Đa ngôn ngữ VI / EN
│       ├── pages/                                    # Public, Member, PT, Admin pages & ErrorPage
│       ├── routes/                                   # Route guards & App routing
│       └── store/                                    # Global state (Zustand)
├── data/
│   └── fitnessproject_latest.sql                     # Database schema & seed data mới nhất
├── scripts/                                          # Utility scripts (format bài tập, SQL helpers)
├── docker-compose.yml                                # Cấu hình MySQL container
├── start_netfit.sh / status_netfit.sh / stop_netfit.sh  # Script vận hành chạy ngầm trên macOS
├── start_netfit.bat / run_background.ps1             # Script vận hành trên Windows
└── README.md
```

---

## 🚀 Hướng Dẫn Cài Đặt & Chạy Local (Getting Started)

### Yêu cầu môi trường (Prerequisites)
- **.NET 9.0 SDK** (`dotnet --version` $\rightarrow$ `9.0.x`)
- **Node.js 18+** & **npm**
- **MySQL Server 8.0+** (hoặc Docker Desktop)

### Bước 1: Khởi tạo Database (MySQL)

**Cách A — Dùng MySQL local:**
```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS fitnessproject CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -u root -p fitnessproject < data/fitnessproject_latest.sql
```

**Cách B — Dùng Docker Compose:**
```bash
MYSQL_ROOT_PASSWORD=your_mysql_password docker compose up -d
```
*(Container MySQL sẽ chạy ở cổng `3307` và tự nạp dữ liệu từ `data/fitnessproject_latest.sql`.)*

### Bước 2: Cấu hình & Chạy Backend (.NET 9 Web API)
```bash
cp backend/.env.example backend/.env
# Cập nhật ConnectionStrings__DefaultConnection và các API key cần thiết trong backend/.env

cd backend
dotnet restore
dotnet build
cd src/FitnessTrainingSystem.WebApi
dotnet run --urls "http://localhost:5007"
```
- Backend API: `http://localhost:5007`
- Health check: `GET http://localhost:5007/`

### Bước 3: Cấu hình & Chạy Frontend (React + Vite)
```bash
cp frontend/.env.example frontend/.env
# Kiểm tra VITE_API_URL (mặc định /api qua Vite proxy hoặc http://localhost:5007/api)

cd frontend
npm install
npm run dev
```
- Truy cập giao diện tại: `http://localhost:5173`

### (Tùy chọn) Chạy ngầm nhanh trên macOS / Windows
- **macOS:** `./start_netfit.sh` (kiểm tra: `./status_netfit.sh`, dừng: `./stop_netfit.sh`)
- **Windows:** `start_netfit.bat`
