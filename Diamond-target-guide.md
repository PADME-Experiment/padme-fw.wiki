## Active TARGET Operation ##
____________
Login to target@l0padme3 (pw: YouShouldKnowYourself) and go to "/home/target/DCS/DiamondUser".

**How to turn on the Active Target (LV first, HV last, HV ramp up to -250 V)**
1) source init_dcs_user.sh
2) root -q -b Diamond_TURNON.C   
Be careful: this macro is supposed to turn on first the LV and later the HV. It will be replaced soon by a more refined macro (including more checks for faulty situations).   
If possible avoid using this procedure. 

**How to turn off the Active Target (HV ramp down, HV first, LV last)**
1) source init_dcs_user.sh
2) root -q -b Diamond_TURNOFF.C    
Be careful: this macro is supposed to turn off first the HV and later the LV. It will be replaced soon by a more refined macro (including more checks for faulty situations).
If possible avoid using this procedure. 

**How to check LV**
1) source init_dcs_user.sh
2) root -q -b readlv.C

**How to check HV**
1) source init_dcs_user.sh
2) root -q -b readhv.C
