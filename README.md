# Book-Management-System

## 📖 專案簡介 (Introduction)
這是一個標準的後端微服務範例，展示如何使用 **Spring Boot** 與 **Spring Data JPA** 快速建構 CRUD 應用程式。本專案實作了書籍資訊的增、刪、查、改功能，並遵循 **RESTful API** 設計原則。

## 🛠️ 技術堆疊 (Tech Stack)
* **Framework:** Spring Boot 3.0
* **Database:** H2 (Dev) / MySQL (Prod)
* **Persistence:** Spring Data JPA (Hibernate)
* **Build Tool:** Maven

## 🔌 API 文件 (API Endpoints)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/books` | 取得所有書籍清單 (Get all books) |
| `GET` | `/api/books/{id}` | 依照 ID 查詢書籍 (Get book by ID) |
| `POST` | `/api/books` | 新增書籍 (Create a new book) |
| `PUT` | `/api/books/{id}` | 修改書籍資訊 (Update a book) |
| `DELETE` | `/api/books/{id}` | 刪除書籍 (Delete a book) |
| `DELETE` | `/api/books` | 刪除所有書籍 (Delete all books) |

## 💡 程式碼亮點
* **Controller-Repository 分層架構：** 職責分離，確保程式碼可維護性。
* **JPA 應用：** 使用 `@Entity` 與 `JpaRepository` 介面，大幅減少 SQL 撰寫工作量。
* **錯誤處理：** 使用 `ResponseEntity` 回傳正確的 HTTP 狀態碼 (200 OK, 404 Not Found, 204 No Content)。

---
