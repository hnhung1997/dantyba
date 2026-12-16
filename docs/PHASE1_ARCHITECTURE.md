# PHASE 1: KIẾN TRÚC HỆ THỐNG DANTYBA

## 1. Tổng quan công nghệ
- **Backend:** Node.js + Express.js (REST API `/api/v1`)
- **Database & ORM:** Prisma ORM (SQLite cho môi trường dev/test, PostgreSQL/Supabase cho production)
- **Bảo mật:** bcryptjs, JWT HttpOnly Cookie + Bearer, Zod validation, Helmet, Express Rate Limit, RBAC (`GUEST`, `STUDENT`, `ADMIN`)
- **Frontend:** HTML5, CSS3 Design System (Nâu gỗ `#4A2511`, Vàng kem `#F7F1E5`, Đỏ trầm `#8B1E1E`, Vàng đồng `#C89B3C`), JavaScript ES6+ mô-đun
- **Testing:** Vitest + Supertest + ESLint

## 2. Database Schema (11 Thực thể)
1. `Roles` (id, name, description)
2. `Users` (id, email, passwordHash, fullName, avatarUrl, bio, roleId, dailyGoalMinutes, currentStreak, longestStreak, lastPracticeDate, isActive, resetTokenHash, resetTokenExpires, createdAt, updatedAt)
3. `Categories` (id, name, slug, type, description)
4. `Courses` (id, title, slug, description, thumbnailUrl, instructorName, instructorBio, level, estimatedHours, categoryId, isPublished, createdAt, updatedAt)
5. `Lessons` (id, courseId, title, slug, orderIndex, summary, contentMarkdown, techniqueGuide, practiceExercise, durationMinutes, isFreePreview, createdAt, updatedAt)
6. `Media` (id, title, type, url, isIllustrativeDemo, caption, durationSeconds, lessonId, articleId, musicWorkId, uploadedById, createdAt)
7. `Enrollments` (id, userId, courseId, status, enrolledAt, completedAt)
8. `LearningProgress` (id, userId, lessonId, isCompleted, watchSeconds, completedAt, updatedAt)
9. `PracticeSessions` (id, userId, lessonId, musicWorkId, durationMinutes, focusTechnique, notes, practicedAt)
10. `Articles` (id, title, slug, topic, summary, contentMarkdown, categoryId, authorId, isPublished, createdAt, updatedAt)
11. `MusicWorks` (id, title, slug, introduction, composerOrSource, isSourceVerified, level, notationText, categoryId, createdAt, updatedAt)

## 3. Lộ trình triển khai 8 Phases
- Phase 1: Khảo sát repo, chốt kiến trúc, DB schema & cấu hình SDLC-Agent
- Phase 2: Khởi tạo Express, Prisma 11 bảng, Migration, Seed data, Auth & RBAC
- Phase 3: Design System & Landing Page kết nối dữ liệu thật
- Phase 4: Hệ thống Khóa học, Trang học bài, Media player & lưu tiến độ
- Phase 5: Thư viện kiến thức 8 chuyên đề & Thư viện tác phẩm âm nhạc
- Phase 6: Khu vực luyện tập & Dashboard tiến độ người học
- Phase 7: Admin Dashboard & toàn bộ API quản trị CRUD
- Phase 8: Kiểm thử tích hợp toàn diện, tối ưu bảo mật & Báo cáo hoàn thành
