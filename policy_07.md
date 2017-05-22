## Trưởng dự án chỉ được phép đọc, ghi thông tin chi tiêu của dự án mình quản lý.
### Giải pháp:
Tạo hàm chính sách giúp lấy ra điều kiện mã duAn thuộc quản lý ứng với user đang connect:
```sql
--Tao ham chinh sach cho VP2
CREATE OR REPLACE FUNCTION sec_function3(p_schema varchar2, p_obj varchar2)
RETURN varchar2
AS
  user varchar2(5);
  da_id number;
BEGIN
  user := SYS_CONTEXT('USERENV', 'SESSION_USER');
  SELECT maDA INTO da_id FROM system.DuAn WHERE truongDA = user;
  RETURN 'duAn = ' || TO_CHAR(da_id);
END;
```
Áp dụng hàm chính sách trên vào bảng ChiTieu:
```sql
--Gan ham chinh sach vao bang Chi Tieu
BEGIN dbms_rls.add_policy (
object_schema => 'system', 
object_name => 'ChiTieu',
policy_name => 'my_policy3',
function_schema => 'system',
policy_function => 'sec_function3',
statement_types =>'select,insert,update');
END;
```
Tạo role TruongDuAn, gán role này vào các user tương ứng và cấp cho role này các quyền cần thiết:
```sql
--Tao role Truong Du An
CREATE ROLE TruongDuAn NOT IDENTIFIED;
GRANT create session TO TruongDuAn;
GRANT select ON ChiTieu TO TruongDuAn;
GRANT TruongDuAn to NV10, NV20, NV16, NV13, NV5;
```
DEMO:
![](https://github.com/ATBMHTTT-2017/lab01-1412328-1412359-1412370/blob/master/vpd2.gif)