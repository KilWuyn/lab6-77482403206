# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Nguyen Quoc Thang  MSSV: 77482403206

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: ERROR: Latch inferred for signal '\mul16.\tong' from always_comb process ... / %Warning-LATCH: rtl/mul16.sv:...: Latch inferred for signal 'mul16.tong'
- Dong RTL sai va cach sua:if (mplier[0]) tong = acc + mcand; / bo if(mplier[0]) thanh tong = acc + mcand;
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: Testbench chỉ kiểm chức năng, mà tong chỉ được đọc bên trong if (mplier[0]) acc <= tong; đúng lúc nó vừa được gán nên mô phỏng vẫn PASS, nhưng không thấy phần cứng thừa
- Sau khi sua - tong so cell (Number of cells):364
- Sau khi sua - so flip-flop 87 ($_DFF_PP_:30,$_DFF_P_:3, $_SDFFCE_PN0P_: 2, $_SDFFE_PP0P_: 52) / so latch ($_DLATCH_...):0

## Buoc 3 - Chay flow

- Ten thu muc run: RUN_2026-12-19_09-39-17
- Thoi gian chay (phut):0:00:52 (khoang 0,9 phut)
- Flow ket thuc voi dong nao:Flow complete.

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | |
| Dien tich cell (um^2) | |
| Dien tich die (um^2) | |
| Setup worst slack (ns) | |
| Hold worst slack (ns) | |
| So vi pham setup / hold | |

Thu chu ky ngan (CLOCK_PERIOD = .... ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | |
| So vi pham setup | |
| Goc PVT xau nhat (setup) | |

- Tan so toi da uoc luong (MHz):

## Buoc 5 - Layout

- Kich thuoc die (um x um):
- Mo ta ngan: cell dat o dau, duong nguon, cay clock:

## Buoc 6 - DRC va LVS

- So loi DRC Magic:
- So loi DRC KLayout:
- Dong ket luan cua Netgen LVS:
- So vi pham antenna:
