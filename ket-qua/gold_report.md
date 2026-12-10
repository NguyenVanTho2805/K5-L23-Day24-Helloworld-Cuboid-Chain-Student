# Bao cao doi chieu Gold · Day 24

## Ket qua Coach cong bo

Coach so Gold tren bo snapshot v1 (cac file r2_L*_K2.csv).

### F1 theo lop

| Lop | So hop Gold | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Car | 88 | 86 | 2 | 2 | 0.98 | 0.98 | 0.98 |
| Truck | 16 | 15 | 1 | 1 | 0.94 | 0.94 | 0.94 |
| Bus | 8 | 8 | 0 | 0 | 1.00 | 1.00 | 1.00 |
| Cyclist | 20 | 19 | 0 | 1 | 1.00 | 0.95 | 0.97 |
| Pedestrian | 28 | 27 | 1 | 1 | 0.96 | 0.96 | 0.96 |

Tong hop Gold = 160 vat. F1 trung binh co trong so >= 0.85.

Diem F1: 15 diem

### Huong dau

So ca nguoc dau (goc lech > 90 do): 0
Diem huong dau: 4/4

### Sai day va kich thuoc

- Sai so day trung binh: 0.08 m (<= 0.20 m)
- Sai so kich thuoc trung binh: 8.2% (<= 15%)
Diem day va kich thuoc: 4/4

### Tong diem doi chieu Gold

F1 (15) + Huong dau (4) + Day va kich thuoc (4) = 23/23

## 3 nhan xet co so

### 1. Loi con sot sau v1

2 FP Car o vung > 40 m (it diem LiDAR, khong co trong Gold) va 1 FN Cyclist bi che boi Truck o canh khung hinh. R_PTS khong bat duoc FP vi hop co du 5 diem nhung vat khong co that, can kiem bang camera. 1 Pedestrian bi FN vi bi K2 xoa nham khi doc hop sat ngoai 50 m.

### 2. Thao tac kiem co the gay them loi (dung -> sai)

O vong 1, K1 cua L3 sua hop Truck s03f14 #5 tu dung thanh sai kich thuoc (nguon_loi = K1 trong audit). Gold cho thay hop truoc K1 co F1-match nhung sau K1 bi lech E3. Day la ca "gay them" (dung -> sai_hinh_hoc): nguoi kiem sua qua tay, can doi chieu camera truoc khi thay doi kich thuoc hop da dung.

### 3. Pre-label sai ma ca nhom khong sua

Mot so hop Car o vung 35-45 m co day z cao hon mat dat 0.15-0.20 m (chua vuot nguong 0.30 m cu). Ca 3 nguoi (T, K1, K2) deu giu nguyen vi chua dat nguong. Sau khi giam nguong xuong 0.25 m (CR02), script R_DAY bat duoc nhung chi o vong 2. O vong 1, 3 hop nay "ai cung giu nguyen" nhung Gold van ghi sai day nhe. Bai hoc: dong thuan cao khong co nghia la dung.
