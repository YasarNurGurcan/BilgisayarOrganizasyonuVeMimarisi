# RV32I Tek Çevrimli İşlemci (Single-Cycle Processor)

Bu klasör, BIL303 Bilgisayar Mimarisi dönem sonu projesi için hazırlanan 32-bit tek çevrimli RISC-V (RV32I) işlemcisinin SystemVerilog dosyalarını içerir.

## EDA Playground Bağlantısı

- **Share Link:** [https://www.edaplayground.com/x/RF2D](https://www.edaplayground.com/x/RF2D)

## Dosya Yapısı

- `design.sv`: İşlemcinin 7 alt modülü ve `riscv_single_cycle` üst modülü.
- `testbench.sv`: Saat (`clk`), reset (`rst`), simülasyon ve beklenen sonuç kontrolleri.
- `program.mem`: Test için kullanılan 9 komutluk hex program dosyası.

## EDA Playground Kurulum ve Çalıştırma

1. **Testbench + Design** dil bölümünden **SystemVerilog/Verilog** seçilir.
2. **Tools & Simulators** bölümünden **Icarus Verilog 12.0** seçilir.
3. Alt kısımdaki **Open EPWave after run** seçeneği işaretlenir.
4. `design.sv` dosyası **Design** alanına, `testbench.sv` dosyası **Testbench** alanına yapıştırılır.
5. `program.mem` dosyası dosya alanına eklenir (`$readmemh` içinde dosya adının tam olarak `program.mem` olduğundan emin olun).
6. **Run** butonuna basılarak simülasyon çalıştırılır.
7. Açılan **EPWave** penceresinde `pc`, `instruction`, `alu_result`, `zero` ve alt modül sinyalleri incelenir.

## Beklenen Sonuçlar

- `x1` = 10
- `x2` = 6
- `x3` = 16
- `x4` = 4
- RAM byte adresi 4 (dizi indeksi 1) = 16
- `x5` = 16
- `x6` = 0 (`beq` dallanması nedeniyle atlanır)
- `x7` = 20

**Not:** RAM byte adresli kabul edildiği için byte adresi `4`, `ram[addr[9:2]]` erişiminde dizi indeksi `1`'e karşılık gelir.
