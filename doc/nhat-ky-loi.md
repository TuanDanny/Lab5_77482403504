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
| 1   | PASS (206/206)                 | FAIL                                     |
| 2   | PASS (206/206)                 | FAIL                                     |
| 3   | FAIL                           | FAIL                                     |
| 4   | FAIL                           | FAIL                                     |
| 5   | PASS (206/206)                 | FAIL                                     |

Smoke test khong bao gio thu: backpressure (`resp_ready` luon bang 1), gui yeu cau khi bo nhan dang ban (`req_valid = 1` khi `req_ready = 0`), doi `a`/`b` ngay sau khi gui, va kiem tra giao thuc/do tre tung chu ky.

## Ban 1

- Dong LOI dau tien: `LOI A1 t=1475000: dang bi giu ma resp_valid=0, p=0x00000000 (canh truoc p=0x00000000)`
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4): A1 (va sau do scoreboard bao lech thu tu)
- Tren dang song: thoi diem, tin hieu sai, gia tri: o t=1465000 (canh truoc), `state=DONE`, `resp_valid=1`, `resp_ready=0`. Dung ra phai giu `DONE`, nhung den t=1475000 FSM chuyen ve `IDLE` lam `resp_valid=0`.
- Gia thuyet (dong RTL nao sai, vi sao): o nhanh `DONE` trong `always_comb` cua FSM, khong kiem tra `if (resp_ready)` ma cho `state_next = IDLE;` luon.
- Xac nhan: `rtl_loi/mul16_l1.sv` dong 44 ghi `DONE: state_next = IDLE;` (thieu `if (resp_ready)`).

## Ban 2

- Dong LOI dau tien: `LOI A2 t=205000: req_ready va resp_valid cung bang 1`
- Kiem tra nao bat duoc: A2 (va scoreboard)
- Tren dang song: o t=205000, `state=DONE`, `resp_valid=1` va `req_ready=1` cung luc. Theo dac ta, `req_ready` chi bang 1 o `IDLE`.
- Gia thuyet: dong `assign req_ready = ...` cho `req_ready = 1` ca khi `state == DONE` (vi du `state != CALC`).
- Xac nhan: `rtl_loi/mul16_l2.sv` dong 65 ghi `assign req_ready = (state != CALC);` thay vi `(state == IDLE)`.

## Ban 3

- Dong LOI dau tien: `LOI A3 t=195000: do tre 15 chu ky, dac ta la 16`
- Kiem tra nao bat duoc: A3 (va scoreboard o cac phep nhan co bit 15 cua `b` bang 1)
- Tren dang song: o t=195000 (sau 15 chu ky `CALC`, `cnt=14`), `state` da nhay sang `DONE` va `resp_valid=1`, thieu mat 1 chu ky tinh bit cuoi (`cnt=15`).
- Gia thuyet: dieu kien roi `CALC` so sanh `cnt` voi `W - 2` (14) thay vi `W - 1` (15).
- Xac nhan: `rtl_loi/mul16_l3.sv` dong 23 ghi `localparam int LAST = W - 2;` thay vi `W - 1`.

## Ban 4

- Dong LOI dau tien: `LOI t=385000: ket qua thu 2 p=0x0000008f, mong doi 0x00000000`
- Kiem tra nao bat duoc: scoreboard (khong vi pham A1-A4)
- Tren dang song: phep nhan thu 2 (`0 x 0`), khi nhan yeu cau (`state=IDLE && req_valid`), `acc` khong duoc xoa ve `0` ma van giu `0x0000008f` cua phep nhan truoc (`13 x 11`).
- Gia thuyet: trong nhanh nap datapath (`if (state == IDLE && req_valid)`), thieu dong `acc <= '0;`.
- Xac nhan: `rtl_loi/mul16_l4.sv` dong 51-54 bo quen `acc <= '0;`.

## Ban 5

- Dong LOI dau tien: `LOI A1 t=3845000: dang bi giu ma resp_valid=1, p=0x00000000 (canh truoc p=0x599f047b)`
- Kiem tra nao bat duoc: A1 va scoreboard
- Tren dang song: o t=3835000, `state=DONE`, `resp_valid=1`, `resp_ready=0`, nhung `req_valid=1` (driver dang doi gui yeu cau ke tiep). Den t=3845000, `p` (`acc`) bi xoa ve `0x00000000` trong khi van dang o `DONE` va bi giu.
- Gia thuyet: nhanh nap datapath (`if (state == IDLE && req_valid)`) khong kiem tra `state == IDLE` ma kiem tra `state != CALC`, nen khi `DONE` ma `req_valid=1` thi datapath van nap lai va xoa `acc <= '0`.
- Xac nhan: `rtl_loi/mul16_l5.sv` dong 51 ghi `if (state != CALC && req_valid)` thay vi `if (state == IDLE && req_valid)`.

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
