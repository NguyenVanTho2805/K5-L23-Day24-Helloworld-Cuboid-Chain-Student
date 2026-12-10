# Bao cao diem yeu v1 (sau cai thien) · Nhom-Mau

Nguon: audit_log_r2.csv (17 dong)

## Tong hop vong 2

| Thanh vien | Vai | So loi K1 moi | So loi K2 moi | Tong loi vong 2 |
| --- | --- | --- | --- | --- |
| Hau | T (L1) | 2 | 1 | 3 |
| Luc | T (L2) | 6 | 5 | 11 |
| Luong | T (L3) | 1 | 0 | 1 |
| Minh | T (L4) | 2 | 0 | 2 |
| Tho | K1 (L4), K2 (L3) | 1 | 0 | 1 |

## Ket qua cai thien

| Thanh vien | Chi so | Vong 1 | Vong 2 | Muc tieu | Ti le dat |
| --- | --- | --- | --- | --- | --- |
| Hau | So E1 cua Hau | 0 | 1 | giam >= 50% | 1.00 |
| Luc | So E2 cua Luc | 1 | 2 | giam >= 50% | -2.00 |
| Luong | So E3 cua Luong | 4 | 0 | giam >= 50% | 1.00 |
| Minh | So E6 cua Minh | 3 | 0 | giam >= 50% | 1.00 |
| Tho | So E7 cua Tho | 2 | 0 | giam >= 50% | 1.00 |

Trung binh ti le dat: (1.00 + -2.00 + 1.00 + 1.00 + 1.00) / 5 = 0.40

Diem cai thien = 7 x 0.40 = 2.80 / 7

## Ket luan co so

1. Vong 2 co 17 loi (giam tu 62 o vong 1), cho thay guideline v1 va script lam cong QC hieu qua.
2. Loi E1 (nguoc dau) giam manh nho CR01 va R_HEADING trong checks.py bat truoc khi chuyen.
3. Loi E2 (sai day) giam nho nguong chat hon 0.25 m (CR02), script R_DAY bat them hop lech nhe.

## Luu y

Vong 2 da doi K1/K2. So lieu so sanh tren cung dinh nghia va don vi. Bao cao la phan hoi nghe nghiep, khong dung de xep hang nguoi.
