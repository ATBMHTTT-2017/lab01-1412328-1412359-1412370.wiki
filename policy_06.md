## Tất cả nhân viên bình thường (trừ trưởng phòng, trưởng chi nhánh và các trưởng dự án) chỉ được phép xem thông tin nhân viên trong phòng của mình, chỉ được xem lương của bản thân.
### Giải pháp:

Thực hiện câu lệnh `GRANT EXEMPT ACCESS POLICY TO system;` để cấp quyền thực thi câu lệnh truy vấn trong việc tạo hàm chính sách bên dưới.

Tạo hàm chính sách thứ nhất giúp lọc ra được manv ứng với user đang connect:
```sql
--Tao ham chinh sach 1 (loc ra cac manv ung voi user dang connect)
GRANT EXEMPT ACCESS POLICY TO system;
CREATE OR REPLACE FUNCTION sec_function1(p_schema varchar2, p_obj varchar2)
RETURN varchar2
AS
  user varchar2(5);
BEGIN
  user := SYS_CONTEXT('USERENV', 'SESSION_USER');
  RETURN 'maNV = ''' || user || '''';
END;
```
Tạo hàm chính sách thứ hai giúp lọc ra các maPhong tương ứng với user:
```sql
--Tao ham chinh sach 2 (loc ra cac dong ma phong tuong ung)
CREATE OR REPLACE FUNCTION sec_function2(p_schema varchar2, p_obj varchar2)
RETURN varchar2
AS
  user varchar2(5);
  p_id number;
BEGIN
  user := SYS_CONTEXT('USERENV', 'SESSION_USER');
  SELECT maPhong INTO p_id FROM system.NhanVien WHERE maNV = user;
  RETURN 'maPhong = ' || TO_CHAR(p_id);
END;
```
Ta áp dụng 2 hàm chính sách này vào bảng NhanVien:
```sql
--Gan 2 ham chinh sach vao NhanVien
BEGIN dbms_rls.add_policy (
object_schema => 'system', 
object_name => 'NhanVien',
policy_name => 'my_policy1',
function_schema => 'system',
policy_function => 'sec_function1',
statement_types =>'select',
sec_relevant_cols => 'luong',
sec_relevant_cols_opt => dbms_rls.ALL_ROWS);
END;

BEGIN dbms_rls.add_policy (
object_schema => 'system', 
object_name => 'NhanVien',
policy_name => 'my_policy2',
function_schema => 'system',
policy_function => 'sec_function2',
statement_types =>'select');
END;
```
Tạo role NhanVien và gán role cho các user tương ứng (cấp thêm quyền select trên bảng NhanVien):
```sql
--Tao role NhanVien
CREATE ROLE NhanVien NOT IDENTIFIED;
GRANT create session TO NhanVien;
GRANT select ON NhanVien TO NhanVien;
GRANT NhanVien to NV4, NV5, NV9, NV17, NV24;
```
DEMO:
![](https://github.com/ATBMHTTT-2017/lab01-1412328-1412359-1412370/blob/master/vpd1.gif)