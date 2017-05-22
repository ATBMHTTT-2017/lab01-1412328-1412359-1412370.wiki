## Trưởng phòng chỉ được phép đọc thông tin chi tiêu của dự án trong phòng ban mình quản lý. Với những dự án không thuộc phòng ban của mình, các trưởng phòng được phép xem thông tin chi tiêu nhưng không được phép xem số tiền cụ thể.
### Giải pháp:
Tạo hàm chính sách giúp lọc ra những mã duAn thuộc PhongBan mà user TruongPhong đang quản lý:
```sql
CREATE OR REPLACE FUNCTION sec_function4(p_schema varchar2, p_obj varchar2)
RETURN varchar2
AS
  user varchar2(5);
  da_id number;
  p_id number;
BEGIN
  user := SYS_CONTEXT('USERENV', 'SESSION_USER');
  SELECT maPhong INTO p_id FROM system.PhongBan WHERE truongPhong = user;
  SELECT maDA INTO da_id FROM system.DuAn WHERE phongChuTri = p_id;
  RETURN 'duAn = ' || TO_CHAR(da_id);
END;
```
Gán hàm chính sách vừa tạo vào bảng ChiTieu (thêm mục `sec_relevant_cols => 'soTien',
sec_relevant_cols_opt => dbms_rls.ALL_ROWS` để ẩn đi cột soTien đối với các dự án không thuộc quản lý của mình):
```sql
BEGIN dbms_rls.add_policy (
object_schema => 'system', 
object_name => 'ChiTieu',
policy_name => 'my_policy4',
function_schema => 'system',
policy_function => 'sec_function4',
statement_types =>'select',
sec_relevant_cols => 'soTien',
sec_relevant_cols_opt => dbms_rls.ALL_ROWS);
END;
```

DEMO:
![](https://github.com/ATBMHTTT-2017/lab01-1412328-1412359-1412370/blob/master/vpd3.gif)