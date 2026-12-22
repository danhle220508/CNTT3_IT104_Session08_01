| Đo | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Bề rộng `main` | 960 px | 351 px (`90%` của 390 px) |
| Bề rộng khung đặt lịch tính đến viền | 1012 px | 351 px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012 px (vượt mép 622 px) | 370,5 px (nằm trong mép 19,5 px) |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30 px / 30 px | 30 px / 37,5 px |




1. **Vì sao khung đặt lịch rộng `100%` mà vẫn bị tràn?**
   Theo mặc định của CSS (`box-sizing: content-box`), giá trị `width: 100%` chỉ áp dụng cho phần **nội dung bên trong**, chưa tính phần đệm (`padding`) và đường viền (`border`). Vì vậy, khi đặt trong `<main>` rộng `960 px`, tổng bề rộng thực tế của khung bị cộng thêm phần đệm và viền hai bên (`52 px`), đẩy lên `1012 px` và tràn ra ngoài mép. Khi chuyển sang `box-sizing: border-box`, trình duyệt tính cả đệm và viền nằm gọn trong mức `100%`, nên khung khớp chính xác với chiều rộng `351 px` của `<main>` trên màn hình điện thoại.

2. **Vì sao đệm (`padding`) và viền (`border`) giữ đơn vị `px` vẫn ổn khi người dùng tăng cỡ chữ?**
   Đệm và viền chỉ đóng vai trò tạo khoảng thoáng và ranh giới thị giác, không phải nội dung cần phóng to để đọc. Nếu dùng `rem`/`em` cho chúng, khi chữ lớn lên (như `h1` từ `30 px` lên `37,5 px`), khoảng đệm hai bên cũng phình to theo và bóp hẹp vùng chứa chữ trên màn hình nhỏ (`390 px`), khiến chữ bị ngắt dòng vụn và khó đọc hơn; đồng thời đường viền bị dày lên thiếu thẩm mỹ. Giữ `px` cố định giúp viền sắc nét và dành tối đa không gian hiển thị cho văn bản.