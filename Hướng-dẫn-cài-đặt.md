Trên website NukeViet đã có sẵn, quản trị thực hiện theo thứ tự hướng dẫn dưới đây để thiết lập phần mềm chính xác.

## Cài đặt module quản lý danh mục

- Quản trị truy cập **Quản lý module => Thiết lập module mới** để thiết lập module category-manager.
- Quản trị truy cập module category-manager vừa thiết lập, vào các danh mục quản lý để khởi tạo một dòng dữ liệu với tiêu đề là **----** với ý nghĩa đây là các mục _Khác_ (tức các mục sẽ không có trong danh sách liệt kê để hội viên chọn
 khi chỉnh sửa thông tin)

## Thiết lập các trường dữ liệu.

Quản trị truy cập vào phần Tài khoản (users) => Tùy biến dữ liệu để thêm các trường dữ liệu như sau:

1. workplace
   - Tiêu đề: Cơ quan làm việc hiện tại
   - Loại dữ liệu: Một dòng (textbox)

2. phone
   - Tiêu đề: Điện thoại
   - Loại dữ liệu: Một dòng (textbox)

3. belgiumschool
   - Tiêu đề: Trường đã học tại Bỉ
   - Loại dữ liệu: Lựa chọn thả xuống (selectbox)
   - Dữ liệu: Lấy dữ liệu từ CSDL
   - Module: Quản lý danh mục
   - Bảng dữ liệu: nv4_category_manager_belgiumschool
   - Cột làm key: id
   - Cột làm tiêu đề: title
   - Cột sắp xếp: weight

4. vnschool
   - Tiêu đề: Trường đã học tại Việt Nam
   - Loại dữ liệu: Lựa chọn thả xuống (selectbox)
   - Dữ liệu: Lấy dữ liệu từ CSDL
   - Module: Quản lý danh mục
   - Bảng dữ liệu: nv4_category_manager_vnschool
   - Cột làm key: id
   - Cột làm tiêu đề: title
   - Cột sắp xếp: weight

5. course
   - Tiêu đề: Khóa
   - Loại dữ liệu: Một dòng (textbox)

6. studytime_from
   - Tiêu đề: Thời gian bắt đầu học
   - Loại dữ liệu: Số

7. studytime_to
   - Tiêu đề: Thời gian kết thúc học
   - Loại dữ liệu: Số

8. learningtasks
   - Tiêu đề: Nhiệm vụ học tập
   - Loại dữ liệu: Lựa chọn thả xuống (selectbox)
   - Dữ liệu: Lấy dữ liệu từ CSDL
   - Module: Quản lý danh mục
   - Bảng dữ liệu: nv4_category_manager_learning_tasks
   - Cột làm key: id
   - Cột làm tiêu đề: title
   - Cột sắp xếp: weight

9. othernote
   - Tiêu đề: Ghi chú
   - Loại dữ liệu: Nhiều dòng (textarea)

10. edutype
    - Tiêu đề: Loại hình đào tạo
    - Loại dữ liệu: Lựa chọn thả xuống (selectbox)
    - Dữ liệu: Lấy dữ liệu từ CSDL
    - Module: Quản lý danh mục
    - Bảng dữ liệu: nv4_category_manager_edutype
    - Cột làm key: id
    - Cột làm tiêu đề: title
    - Cột sắp xếp: weight

11. address
    - Tiêu đề: Địa chỉ liên hệ
    - Loại dữ liệu: Một dòng (textbox)

12. fb_twitter
    - Tiêu đề: FB/Twitter
    - Loại dữ liệu: Một dòng (textbox)

13. contactsocial
    - Tiêu đề: Zalo/Messenger/Viber
    - Loại dữ liệu: Một dòng (textbox)

14. branch
    - Tiêu đề: Ngành học
    - Loại dữ liệu: Lựa chọn thả xuống (selectbox)
    - Dữ liệu: Lấy dữ liệu từ CSDL
    - Module: Quản lý danh mục
    - Bảng dữ liệu: nv4_category_manager_branch
    - Cột làm key: id
    - Cột làm tiêu đề: title
    - Cột sắp xếp: weight

15. concernarea
    - Tiêu đề: Lĩnh vực quan tâm
    - Loại dữ liệu: Lựa chọn thả xuống (selectbox)
    - Dữ liệu: Lấy dữ liệu từ CSDL
    - Module: Quản lý danh mục
    - Bảng dữ liệu: nv4_category_manager_concernarea
    - Cột làm key: id
    - Cột làm tiêu đề: title
    - Cột sắp xếp: weight

16. contactinfo
    - Tiêu đề: Thông tin liên hệ
    - Loại dữ liệu: Trình soạn thảo

> Chú ý: Các trường này không chọn vào phần hiển thị khi đăng ký.

## Cài đặt module quản lý hội viên 

Quản trị truy cập phần **Quản lý module => Thiết lập module mới** để thiết lập module member-manager

## Sử dụng phần mềm

Xem hướng dẫn sử dụng tại: https://github.com/vbfa/data-management/blob/master/documents/Huong-Dan-Quan-Tri-Phan-Mem-QLHV.docx

