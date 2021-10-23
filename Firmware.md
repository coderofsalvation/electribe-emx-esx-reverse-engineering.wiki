# Chips

Comparing the structure of the EMX with the previous model EM it's clear that there are similarities but there are also differences. Both have a DSP, both share RAM between the CPU and DSP, both have NAND storage. On the EM however, the DSP uses the shared RAM whereas on the EMX, it has its own dedicated RAM. This suggests that the partitioning of the memories is different:

| Chip | Size | EM usage | EMX/ESX usage |
| -----|------|----------|-----------------------|
| CPU-connected RAM | 4Mbit | pattern, song, global work, midi | --- |
| Shared RAM | 64Mbit (EM,EMX), 128Mbit (ESX) | 48Mbit for PCM, 4Mbit for FX | pattern, song, global work, midi |
| DSP RAM | 2Mbit | --- | FX |
| Flash | 32Mbit (EM), 128MBit (EMX), 256MBit (ESX) | CPU and DSP firmware, presets, PCM | Presets, PCM, user data |
| Boot flash | 4Mbit | --- | CPU and DSP firmware |

# Firmware
Following information is based on [this issue](https://github.com/coderofsalvation/electribe-emx-esx-reverse-engineering/issues/1) from which we assume the following:

       +------------+------+---------------------------------------------------+ 
       |destination | size | firmware files                                    |
       +------------+------+---------------------------------------------------+
    !!!  boot chip    512k    BF* extension (ESX0101F.BFS,EMX0104F.BFA e.g.)
         dsp chip     2MB     BS* extension (ESX0102N.BSS,EMX0102N.BSA e.g.)
         cpu chip     960k    BD* extension (ESX0102D.BDS,EMX0100D.BDA e.g.)

    !!! = dont mess with these files, it will brick your electribe, dont do this.
          The boot chip is responsible for overwriting/restoring firmware.
      
Probably the most easiest/interesting starting point is the cpu chip.
Interestingly enough the EMX's cpu firmware contains 4% empty space, which leaves room for additional code. The ESX's cpu firmware sadly doesn't, so optimization/deletion of code would be needed.

https://www.korg.com/us/support/download/software/1/104/3320/ is the latest official firmware for the ESX (V102), containing these files:
ESX0101F.BFS - assumed to be the CPU firmware
ESX0102D.BDS - assumed to be the DSP firmware
ESX0102N.BSS - assumed to be the PCM data

The format of these files is currently unknown, so it would be beneficial to compare them to older versions or EMX versions. The content suggests that the payload is obscured in an unknown manner.

# Debugging

Both CPU and DSP have dedicated JTAG interfaces which are accessible on the PCB via unpopulated pin headers. For the DSP it's CN100 next to the DSP RAM, for the CPU it's JTAG1 next to the valve PCB.

For debugging the CPU, a Renesas E10A-USB (HS0005KCU01H) would be useful but they're expensive and very hard to come by. It seems that this is the cheapest debugger Renesas has to offer but it's likely that there are older legacy debuggers from Hitachi which would also work. The Hitachi E7000 is one such thing but probably unobtainable for any reasonable price. Hewlett-Packard and Orion may also have made some. The Lauterbach LA-7758 (https://www.lauterbach.com/bdmsh4.html) would also work but it's to too expensive for hobbyist use as well.

With that, the only realistic way to edit firmware seems to be flashing it to the boot flash and seeing if it does what it's expected to do.