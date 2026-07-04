# HNKS25CNTT1_FastAPI_Session01_Ex01 - Sửa lỗi API lấy danh sách sinh viên

## 1. Giới thiệu bài tập
Bài tập này tập trung vào việc hiểu và sửa lỗi trong một API FastAPI hiện có, cụ thể là API lấy danh sách sinh viên. Mục tiêu là chuyển đổi một API trả về chuỗi thành một API tuân thủ chuẩn RESTful, trả về dữ liệu JSON đúng cách để frontend có thể xử lý.

## 2. Phân tích lỗi (theo yêu cầu đề bài)

### 2.1. Trace luồng xử lý khi gọi `/getStudents`
1.  **Client gọi API:** Frontend (hoặc tester) gửi một yêu cầu GET đến đường dẫn `/getStudents`.
2.  **FastAPI nhận yêu cầu:** FastAPI nhận yêu cầu GET cho `/getStudents` và định tuyến nó đến hàm xử lý `get_students`.
3.  **Hàm `get_students` thực thi:** Hàm này chứa dòng lệnh `return 