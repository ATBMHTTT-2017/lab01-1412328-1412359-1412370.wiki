# Chỉ trưởng phòng được phép cập nhật và thêm thông tin vào dự án.
## Giải pháp:

Tạo role TruongPhong và cấp phiên connect cho role này:

```sql
CREATE ROLE TruongPhong NOT IDENTIFIED;
GRANT create session TO TruongPhong;
```

Cấp các quyền cần thiết cho role TruongPhong (quyền insert,update và select trên bảng DuAn):
```sql
GRANT insert ON DuAn TO TruongPhong;
GRANT update ON DuAn TO TruongPhong;
GRANT select ON DuAn TO TruongPhong;
```
Gán role TruongPhong cho các user là TruongPhong:
```sql
GRANT TruongPhong TO NV2,NV8,NV17,NV12,NV21;
```