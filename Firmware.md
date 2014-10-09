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