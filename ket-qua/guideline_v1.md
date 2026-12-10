# Guideline v1 · Day 24 Cuboid Chain

## Thay doi so voi v0

| De xuat | Thay doi | Ma CR |
| --- | --- | --- |
| Siet quy tac kiem huong dau | R04: them E1 muc nang cho ca nguoc dau > 90 do, lech 30-90 do la chinh | CR01 |
| Giam nguong day | R02: nguong day tu 0.30 m giam con 0.25 m de bat hop lech nhe | CR02 |
| Them luat chong cheo | Them R06: hai hop cung frame co BEV-IoU > 0.1 bi co E7 | CR03 |

De xuat CR04 (ha nguong diem cho Pedestrian xa) bi tu choi vi chua du bang chung.

## Pham vi

Gan nhan cuboid 3D cho cac vat trong pham vi 50 m quanh xe cam bien. Nhan gom: Car, Truck, Bus, Cyclist, Pedestrian. Kiem trong ban kinh ngang 50 m theo tam hop. Truc x sang trai, y ra sau, z huong len.

## Ma loi

| Ma | Loi | Cach nhan ra | Muc mac dinh |
| --- | --- | --- | --- |
| E1 | Sai huong | Yaw lech > 90 do = nguoc dau (nang); 30-90 do = lech (chinh) | nang / chinh |
| E2 | Sai day z | Day hop lo lung hoac chim qua 0.25 m so voi mat duong (da giam tu 0.30 m) | chinh |
| E3 | Sai kich thuoc | Dai, rong hoac cao lech qua 15% hoac ngoai khoang Bang 4.3 | chinh |
| E4 | Sai lop | Car/Truck, Pedestrian/Cyclist, Bus/Truck sai | nang |
| E5 | Thieu vat | Vat co du diem trong 50 m ma khong co hop | nang (<=30m) / chinh |
| E6 | Hop ma | Hop khong co vat that (it diem, trung mat dat) | chinh |
| E7 | Lech tam | Tam hop lech ro so voi cum diem hoac BEV-IoU giua hai hop > 0.10 | chinh |
| E8 | Sai occluded | occluded bat/tat sai so voi quy tac 15-20% | nhe |

## Quy tac

| Rule ID | Quy tac | Nguong |
| --- | --- | --- |
| R01 | Cuboid phu kin than vat khi nhin tu Top, Side va Front | BEV-IoU >= 0.50 so voi vien ngoai vat |
| R02 | Day hop cham mat duong, khong lo lung | Chenh lech day <= 0.25 m so voi mat dat (CR02) |
| R03 | Kich thuoc nam trong khoang cho phep cua lop | Theo bang SIZES, sai so <= 15% |
| R04 | Huong dau hop chi ve phia dau xe/nguoi | Goc lech <= 90 do, nguoc dau la E1 nang (CR01) |
| R05 | Moi vat co du diem LiDAR de xac nhan | Toi thieu 5 diem trong hop |
| R06 | Khong co hai hop chong cheo cung frame | BEV-IoU giua hai hop <= 0.10 (CR03) |

## Muc loi

- **nhe**: Sai so nho, khong anh huong phan loai. Vi du: occluded sai.
- **chinh**: Sai dang ke nhung co the sua. Vi du: day lo lung 0.28 m, lech tam 0.4 m.
- **nang**: Sai lam nghiem trong. Vi du: nguoc dau 180 do (E1), sai lop (E4), thieu vat (E5).

## Ranh gioi lop

- Car va Truck: xe ban tai (pickup) co thung mo la Truck; van kin la Car neu dai < 5.3 m.
- Bus va Truck: Bus la xe cho hanh khach, thuong dai > 10 m va rong > 2.5 m.
- Pedestrian va Cyclist: nguoi cuoi xe dap/xe may la Cyclist; nguoi dat xe la Pedestrian.

## Quy trinh kiem vong 2

1. Tac gia ap dung guideline v1, chay checks.py truoc khi chuyen.
2. K1 moi (da doi cho) kiem va dung co script lam cong QC.
3. K2 kiem lai, xac nhan da xu ly het co con lai.
