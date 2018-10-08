Login to target@l0padme3 (pw: PadmeTarget) and go to "/home/target/DCS/DiamondUser".

**How to turn on diamond (LV first, HV last, HV ramp up to -250 V)**
1) ./init_dcs_user.sh
2) root -q -b Diamond_TURNON.C

**How to turn off diamond (HV ramp down, HV first, LV last)**
1) source init_dcs_user.sh
2) root -q -b Diamond_TURNOFF.C

**How to check LV**
1) source init_dcs_user.sh
2) root -q -b readlv.C

**How to check HV**
1) source init_dcs_user.sh
2) root -q -b readhv.C