## Giám đốc được phép xem thông tin dự án gồm (mã dự án, tên dự án, kinh phí, tên phòng chủ trì, tên chi nhánh chủ trì, tên trưởng dự án và tổng chi)
### Giải pháp:

Ta tạo view GiamDoc_view1 chứa thông tin các cột dữ liệu mà GiamDoc cần xem:
```sql
CREATE VIEW GiamDoc_view1 AS
SELECT    maDA, tenDA, kinhPhi, tenPhong, tenCN, hoTen, SUM(soTien) AS "tongChi"
FROM      DuAn a, PhongBan b, ChiNhanh c, NhanVien d, ChiTieu e
WHERE     a.maDA = e.duAn AND a.phongChuTri = b.maPhong AND a.truongDA = d.maNV AND b.chiNhanh = c.maCN
GROUP BY  (maDA, tenDA, kinhPhi, tenPhong, tenCN, hoTen, soTien);
```

Tương tự với policy_03, ta tạo role GiamDoc cho các user GiamDoc và cấp các quyền cần thiết cho role này (chú ý cấp quyền select trên view GiamDoc_view1 cho role GiamDoc)
```sql
CREATE ROLE GiamDoc NOT IDENTIFIED;
GRANT create session TO GiamDoc;
GRANT select ON GiamDoc_view1 TO GiamDoc;
GRANT GiamDoc TO NV3,NV6,NV12,NV15,NV25;
```sql

DEMO: 
![](https://github.com/ATBMHTTT-2017/lab01-1412328-1412359-1412370/blob/master/dac2.gif)