ofgwrite
========

ofgwrite from Betacentauri: Based upon: mtd-utils-native-1.5.1 and busybox 1.24.1

Usage: ofgwrite &lt;parameter&gt; &lt;image_directory&gt;  
Options:  
-k --kernel flash kernel (default)  
-r --rootfs flash root (default)  
-n --nowrite show only found image and mtd partitions (no write)  
--lang=xx language of the window, else the one of Enigma2 (de, pl, ar, fi, es, English without them)  
--dim darken the screen around the window while Enigma2 or another program runs  
-h --help show help  

The window is drawn with LVGL, the submodule lib/lvgl, configured by include/lv_conf.h. Its font is
DejaVu Sans in fonts/ofg_font.c from tools/mkfonts.sh, which LVGL's Tiny TTF renders in the size of the
window, and its texts are po/*.po, which tools/mkstrings.py turns into i18n_strings.c, so ofgwrite needs no
files after pivot_root. `make fbdemo` builds ofgwrite_fbdemo, which shows the
window without flashing: `ofgwrite_fbdemo [--lang=xx] [--dim] progress|check|error|success [seconds]`.

`make SLOTS_PARTITION=name` is for receivers with another system (Android) in the eMMC. Such an ofgwrite writes only
the rootfs of a slot (-r with the partition and -m), on a card, on a stick or in the partition of the eMMC with this
name. It finds the running slot itself.

Warning:  
Run the program once with -n parameter and check whether mtd partitions   
are recognized properly. If not, don't use this tool!!!
