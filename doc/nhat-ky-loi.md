# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim): PASS: 206/206 phep nhan dung
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: `LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f`
- Tren dang song: phep nhan `13 x 11` (30-220 ns): ngay sau canh trao doi (`req_valid=1, req_ready=1`), `a` va `b` doi sang gia tri rac khi `req_valid=0`. Trong trang thai `CALC`, `mplier[0]` van dung (`1011`), nhung `acc` khong cong `mcand` (giu `0x00000000`) vi RTL doc `b[cnt]` (luc nay `b` la so rac) thay vi `mplier[0]`.
- Vi sao smoke test khong thay: trong `tb_mul16_smoke.sv`, sau khi `req_valid = 0`, testbench giu nguyen gia tri `a`, `b` cho den het phep nhan tiep theo nen `b[cnt]` van cho ket qua giong `mplier[0]`.
- Dong RTL sai va cach sua: dong 57 `rtl/mul16.sv` sua `if (b[cnt])` thanh `if (mplier[0])` theo bang Datapath (muc 6 dac ta).

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS (206/206)                 |                                          |
| 2   | PASS (206/206)                 |                                          |
| 3   | FAIL                           |                                          |
| 4   | FAIL                           |                                          |
| 5   | PASS (206/206)                 |                                          |

Smoke test khong bao gio thu: backpressure (`resp_ready` luon bang 1), gui yeu cau khi bo nhan dang ban (`req_valid = 1` khi `req_ready = 0`), doi `a`/`b` ngay sau khi gui, va kiem tra giao thuc/do tre tung chu ky.

## Ban 1

- Dong LOI dau tien:
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4):
- Tren dang song: thoi diem, tin hieu sai, gia tri:
- Gia thuyet (dong RTL nao sai, vi sao):
- Xac nhan:

## Ban 2

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 3

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 4

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 5

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
