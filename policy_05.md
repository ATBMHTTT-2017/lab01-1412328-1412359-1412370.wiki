## Chỉ trưởng phòng, trưởng chi nhánh được cấp quyền thực thi stored procedure cập nhật thông tin phòng ban của mình 
### Giải pháp:

Đầu tiên ta tạo procedure sp_CapNhatInfoPhongBan1 (procedure này thực hiện update tenPhong và chỉ TruongChiNhanh mới có quyền thực hiện procedure này):
```sql
CREATE OR REPLACE PROCEDURE sp_CapNhatInfoPhongBan1(newName VARCHAR) 
AS  
  user varchar2(5);
  cn_id number;
BEGIN
  user := SYS_CONTEXT('USERENV', 'SESSION_USER');
  SELECT  maCN INTO cn_id FROM system.ChiNhanh WHERE truongChiNhanh = user;
  
  UPDATE  system.PhongBan SET tenPhong = newName 
  WHERE   chiNhanh = cn_id;
END;
```
Tiếp theo ta tạo procedure sp_CapNhatInfoPhongBan2 (procedure này thực hiện update tenPhong và chỉ TruongPhong mới có quyền thực hiện procedure này):
```sql
CREATE OR REPLACE PROCEDURE sp_CapNhatInfoPhongBan2(newName VARCHAR) 
AS  
BEGIN
  UPDATE  system.PhongBan SET tenPhong = newName 
  WHERE   truongPhong = user;
END;
```
Ta tạo role TruongChiNhanh và gán role TruongChiNhanh cho user tương ứng (role TruongPhong đã tạo ở policy_03). Cấp các quyền hợp lệ cho 2 role này (chú ý cấp quyền thực hiện 2 procedure cho đúng với 2 role).
```sql
--Tao them role TruongChiNhanh
CREATE ROLE TruongChiNhanh NOT IDENTIFIED;
GRANT create session TO TruongChiNhanh;
--Cap quyen update tren bang PhongBang cho role TruongPhong va TruongChiNhanh
GRANT update ON PhongBan TO TruongPhong, TruongChiNhanh;
--Va cap mot so quyen select khac de demo
GRANT select ON PhongBan TO TruongPhong, TruongChiNhanh;
--Cap quyen exec tren sp_CapNhatInfoPhongBan cho 2 role nay
GRANT EXECUTE ON sp_CapNhatInfoPhongBan1 TO TruongChiNhanh;
GRANT EXECUTE ON sp_CapNhatInfoPhongBan2 TO TruongPhong;
--Gan role TruongChiNhanh, TruongPhong cho cac user
GRANT TruongChiNhanh TO NV23,NV16,NV14,NV7,NV1;
GRANT TruongPhong TO NV2,NV8,NV17,NV12,NV21;
```

DEMO:
![](https://github.com/ATBMHTTT-2017/lab01-1412328-1412359-1412370/blob/master/dac3.gif)