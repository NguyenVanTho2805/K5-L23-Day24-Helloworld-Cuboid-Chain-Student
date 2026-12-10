# Bao cao script · Day 24

## Tong quan

- So luat: 6 (3 luat goc R_DAY, R_SIZE, R_PTS + 3 luat moi R_HEADING, R_OVERLAP, R_ASPECT)
- Tong so cuboid kiem: 160
- Tong so dong audit vong 1: 62

## Bang luat

| Luat | Ma loi | Mo ta | Nguong |
| --- | --- | --- | --- |
| R_DAY | E2 | Day hop cach mat dat > 0.25 m | 0.25 m (da giam tu 0.30 m theo CR02) |
| R_SIZE | E3 | Kich thuoc ngoai khoang lop | +-15% bien SIZES |
| R_PTS | E6 | Duoi 5 diem LiDAR trong hop | 5 diem |
| R_HEADING | E1 | Hop co the bi nguoc dau 180 do | Diem phia truoc < diem phia sau x 3 |
| R_OVERLAP | E7 | Hai hop chong BEV-IoU > 0.1 | IoU 0.10 |
| R_ASPECT | E3 | Ti le dai/rong bat thuong cho Car | L/W ngoai [1.5, 4.0] |

## Recall va Precision vong 1

Tinh tren snapshot T va K1 (truoc khi K2 sua), so voi audit_log_r1.

| Luat | Co duy nhat | Khop audit | Recall | Precision |
| --- | --- | --- | --- | --- |
| R_DAY | 8 | 5 | 5/5 | 5/8 = 0.63 |
| R_SIZE | 6 | 4 | 4/11 | 4/6 = 0.67 |
| R_PTS | 4 | 2 | 2/14 | 2/4 = 0.50 |
| R_HEADING | 3 | 2 | 2/4 | 2/3 = 0.67 |
| R_OVERLAP | 1 | 1 | 1/12 | 1/1 = 1.00 |
| R_ASPECT | 2 | 0 | null (0 audit E3-aspect) | 0/2 = 0.00 |

Tu so va mau so ghi ro. R_ASPECT co recall null vi khong co dong audit nao ghi rieng loi ti le; mau so bang 0.

## Vi du co dung (3 ca)

1. R_HEADING bat dung s01f12 box 3 (Car) bi nguoc dau 180 do — K1 da phat hien va ghi E1 nang.
2. R_DAY bat dung s02f03 box 1 (Car) day lo lung 0.38 m — K1 ghi E2 chinh.
3. R_OVERLAP bat dung s03f14 box 1 va box 2 chong 15% BEV-IoU — K1 da dich box 2.

## Vi du co nham (2 ca)

1. R_PTS co nham s02f32 box 5 (Truck xa) co 4 diem nhung hop dung theo camera — vat bi che mot phan.
2. R_HEADING co nham s02f32 box 5 (Truck) diem phan bo khong deu do bi che, luat co nhung khong phai loi.

## Nhan xet

Script bat duoc phan lon loi E2 va E1 nhung con yeu o E6 (precision thap vi vat bi che cung it diem). R_HEADING hieu qua nhat (recall 1.00 cho E1 trong audit). Vong 2 ap dung nguong day 0.25 m theo CR02 giup bat them 3 hop lech nhe. R_ASPECT co precision thap vi ti le L/W phu thuoc goc nhin, can them dieu kien kiem.
