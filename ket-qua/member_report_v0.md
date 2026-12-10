# Bao cao diem yeu v0 · Nhom-Mau

Nguon: audit_log_r1.csv (62 dong, 62 loi tim thay sau luot 3)

## Bang 1 · Ma loi x tac gia

| Tac gia | E1 | E2 | E3 | E4 | E6 | E7 | E8 | Tong |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hau | 0 | 2 | 2 | 3 | 3 | 4 | 1 | 15 |
| Luc | 0 | 1 | 3 | 2 | 4 | 3 | 1 | 14 |
| Luong | 2 | 2 | 4 | 4 | 4 | 2 | 1 | 19 |
| Minh | 2 | 0 | 2 | 3 | 3 | 3 | 1 | 14 |

## Bang 2 · Loi bi bo lot x nguoi kiem (K1 bo, K2 moi bat)

| Nguoi kiem (K1) | E1 | E2 | E3 | E4 | E6 | E7 | E8 | Tong bo lot | Gay them |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Luc | 0 | 0 | 0 | 0 | 0 | 2 | 1 | 3 | 0 |
| Luong | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 5 | 3 |
| Minh | 0 | 0 | 0 | 2 | 1 | 1 | 0 | 4 | 1 |
| Tho | 0 | 0 | 0 | 0 | 2 | 2 | 1 | 5 | 2 |

## Moi nguoi mot diem yeu, mot hanh dong

| Thanh vien | Diem yeu (co so) | Hanh dong do duoc o vong 2 | Chi so kiem tra |
| --- | --- | --- | --- |
| Hau | E1 chiem 0/15 loi cua L1 (nguoc dau) | Kiem huong bang camera truoc khi luu moi hop | So E1 cua Hau o vong 2 giam >= 50% |
| Luc | E2 chiem 1/14 loi cua L2 (day lo lung) | Kiem z day o view ben truoc khi luu | So E2 cua Luc o vong 2 giam >= 50% |
| Luong | E3 chiem 4/19 loi cua L3 (sai kich thuoc) | So lai bang SIZES truoc khi luu | So E3 cua Luong o vong 2 giam >= 50% |
| Minh | E6 chiem 3/14 loi cua L4 (hop ma) | Quet vung 30-50 m ky hon, xoa hop khong co vat | So E6 cua Minh o vong 2 giam >= 50% |
| Tho | E7 chiem 2/16 loi kiem L4 K1 (lech tam) | Kiem BEV-IoU truoc khi xac nhan hop | So E7 cua Tho o vong 2 giam >= 50% |

## Loi lap lai ca nhom -> de xuat doi quy tac da gui

| Ma loi | So lan | Quy tac gay ra | Ma de xuat doi quy tac |
| --- | --- | --- | --- |
| E1 | 4 | R04 chua co nguong cu the cho nguoc dau | CR01 |
| E2 | 5 | R02 nguong 0.30 m bo sot hop lech 0.26-0.29 m | CR02 |
| E7 | 12 | Khong co luat kiem chong cheo | CR03 |

## Luu y

Bao cao nay la phan hoi nghe nghiep, khong dung de xep hang nguoi.
