### # 10/03/2026
- [Đang hoàn thành, chuẩn bị test] Trong room có thể thực hiện update __`ảnh cccd, số cccd, SĐT`__ của người thuê phòng. - Thêm event xem thông tin khi click vào tên tenant

### # 09/03/2026
- [Đang bắt đầu tạo giao diện] Cập nhật giá nước __`(theo người / theo khối nước sử dụng)`__ + Chỉnh sửa lại dialog create building thành create building page. Trong đó có thể nhập tên building, địa chỉ và hiển thị table create room + Bỏ input tầng của building.
  > Path: /buildings/create

- [Đang thực hiện cập nhật] Trong room có thể thực hiện update __`ảnh cccd, số cccd, SĐT`__ của người thuê phòng.

- [ ] Tạo trang thống kê: 
  - Chia làm 2 tab: 
    + Tab thống kê chỉ số điện nước.
      ```txt
      - Lọc và hiển thị tất cả room của tất cả building. Kèm theo đó, là data của table lịch sử ghi chỉ số điện nước.
      - Có thể điền chỉ số điện nước mới bằng cách click vào ô trong bảng để chỉnh sửa.
      - Khi nhập xong, Click button 「Lưu」 để thực hiện insert data vào database.
      - Có dropdown để lọc theo tháng.
      ```
    + Tab thống kê doanh thu **(Doanh thu = Tổng tiền hoá đơn của toà nhà trong tháng - Tổng tiền phải chi của toà nhà)**. `Confirm lại công thức tính`

---
### # 08/03/2026

- [ ] Cập nhật giá nước __`(theo người / theo khối nước sử dụng)`__
  
   ⇒ T/H tính theo đầu người thì thực hiện tính tổng và hiển thị trên màn hình luôn.

- [ ] Trong room có thể thực hiện update __`ảnh cccd, số cccd, SĐT`__ của người thuê phòng.

- [ ] Bỏ input tầng của building.

- [X] Cập nhật hiển thị phân cách đơn vị của số khi nhập input. `v1/quync/08032026_update1` 

- [ ] Xuất hoá đơn theo toà nhà, theo phòng
> → Tạo hoá đơn hàng loạt: 
>   - Thực hiện tạo thêm 1 trang thống kê. Trong đó chứa thông tin các room vs chỉ số điện nước theo từng tháng.
>   - Tạo thêm 1 model Lịch sử chỉ số để lưu thông tin chỉ số.
>   - Có check box chọn để tạo trang hoá đơn theo room.
>   - Trong trang có lọc theo building.
- [ ] Confirm lại với Vi về việc __`Khi tạo nhà có thể sửa được tên phòng, giá phòng`__
⇒ Chỉnh sửa lại dialog create building thành create building page. Trong đó có thể nhập tên building, địa chỉ và hiển thị table create room
<img width="1409" height="709" alt="image" src="https://github.com/user-attachments/assets/4e76de61-06bc-4e11-9131-868e5cbd57df" />
