### # 12/04/2026
- [ **Đã coding xong, đang chờ test** _ [v1/quync/fix-building](https://github.com/CongQuy252/QLNT-web-ui/tree/v1/quync/fix-building) ] Cập nhật khi chọn `status` tại trang `buildings` thì thực hiện di chuyển sang trang `rooms` và lọc theo `buildingId` và status đã chọn.  

- [ **Đang coding** _ [v1/quync/fix_mobile_ui](https://github.com/CongQuy252/QLNT-web-ui/tree/v1/quync/fix_mobile_ui)] Xoá `phí internet`, thay đổi `phí dịch vụ` thành `phí sinh hoạt`.  

- [ **Đang coding**, Mới xoá menu ` Quản lý người thuê`] Xoá `Quản lý người thuê` khỏi menu. Thêm quản lý user
> ```
> Trong quản lý user sẽ có: 
> ① Tạo user
> ② Chỉnh sửa quyền hạn (Các toà nhà mà user sẽ quản lý)
> ③ Chỉnh sửa thao tác (Đối với các toà nhà đó, user sẽ được làm gì, Được truy cập vào trang nào)
> ```

- [ **Đang coding** _ [v1/quync/fix_mobile_ui](https://github.com/CongQuy252/QLNT-web-ui/tree/v1/quync/fix_mobile_ui)| ① Đã coding xong, đang chờ test | ② Đang coding] Cập nhật code cho phần `Chỉnh sửa rooms`  
> ```
> ① Cập nhật model cho tenant  
>  - Có nhiều tenant trong 1 room  
>  - Chỉ cập nhật hình ảnh CCCD, Biển số xe, SDT, họ tên.  
> ② Chưa hiển thị hình ảnh cccd của các user trong room.
> ```

- [ **Chưa làm** ] Chỉnh sửa lại QR code thanh toán tại trang thanh toán.

- [ **Chưa làm**] Thêm phân quyền cho user
> ```
> ① Phân quyền cho user quản lí từng toà đã được chọn.  
> ② Có thể phân quyền cho từng user có thể có quyền `update`, `create`, `view`, `delete` 
> ``` 

- [ **Chưa làm** ] Cập nhật lại dialog `Chi phí`
> ```
> - Cập nhật lại: 
>   + Trong 1 dialog, bao gồm Tiền diện, Tiền nước, Tiền thuê nhà, Tiền sinh hoạt, Khoản chi khác.
>   + Công thức: Doanh thu - Chi phí.
>   + Bỏ `dropdown` Danh mục.
> ```