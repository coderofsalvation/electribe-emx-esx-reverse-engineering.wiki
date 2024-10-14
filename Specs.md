So far this is known:

* Power: 9V AC, 3A
* ESX/EMX processor: Hitachi SH-3 7709S (Renesas HD6417709S), 100MHz, 32 bit bus interface, 26 bus address lines
* DSP: NEC uPD77213, 120 MHz with internal code and data ROM areas that are preprogrammed by Korg
* DSP RAM: T15V2M16B, 2Mbit SRAM (256K x 16bit), 16 bit bus interface
* EMX SDRAM: 2x EM638165TS-10 or V54C365164VE, 64Mbit (4Mx16), 32 bit bus interface (16 bit per chip)
* ESX SDRAM: 2x MT48LC8M16A2TG-75, 128Mbit (8Mx16), 32 bit bus interface (16 bit per chip)
* Boot flash: MBM29LV004TC-90, 4MBit NOR, 8 bit bus interface (IC15 on page 2 of the service manual)
* EMX NAND flash: TC58128AFT (128Mbit), 8 bit bus interface
* ESX NAND flash: TC58256AFT (256Mbit), 8 bit bus interface
* SmartMedia/SD: 8 bit bus interface, SM: up to 128MB, SD: up to 32GB
* LCD controller: NJU6468 attached to custom LCD, can be replaced by HD44780-compatible text LCD when in a bind

For more see the [service manual](https://github.com/coderofsalvation/electribe-emx-esx-reverse-engineering/blob/master/doc/EMX_ESX_Service_Manual.pdf)
