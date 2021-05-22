**vdr-remote**

https://www.linuxtv.org/vdrwiki/index.php/Remote-plugin

Ez a plugin kibővíti a vdr távirányítási lehetőségeit. Ha engedélyezve van, akkor a bemeneti eszközt meg kell adni a /etc/vdr/conf.d/remote.conf fájlban helyesen. Nálam ez a jó: --input=/dev/input/event13, mert ez képviseli a távirányítóm bemenetét.
Viszont ennek az eszköznek olvashatónak kell lennie a vdr használója számára. A rendszermag hozza azt létre, alapértelmezetten root tulajjal a media csoport részére. A /usr/lib/udev/rules.d mappában lévő 50-default rules segítségével. Ebben ez a sor van: SUBSYSTEM=="input", GROUP="media"
Ha itt a media -t átírjuk users -re, akkor a mezei vdr felhasználó máris tudja majd olvasni a gép újraindítása után, ha nem írjuk át, akkor csak a media csoport tagja tudja olvasni, ha nem vagyunk ennek a csoportnak a tagja, akkor a vdr szinte azonnal kilép. Ha tudjuk olvasni, akkor jöhet a vdr irányításának betanítása, majd a fotelből is irányíthatjuk ezentúl a vdr-t. 
Most ez nálam a remote.conf:

XKeySym.Up         Up

XKeySym.Down       Down

XKeySym.Menu       XF86MenuKB

XKeySym.Ok         F5

XKeySym.Back       XF86Back

XKeySym.Left       Left

XKeySym.Right      Right

XKeySym.Red        F1

XKeySym.Green      F2

XKeySym.Yellow     F3

XKeySym.Blue       F4

XKeySym.0          odiaeresis

XKeySym.1          1

XKeySym.2          2

XKeySym.3          3

XKeySym.4          4

XKeySym.5          5

XKeySym.6          6

XKeySym.7          7

XKeySym.8          8

XKeySym.9          9

XKeySym.Record     XF86AudioRecord

XKeySym.Power      F6

remote-event13.Up         0000000100010067

remote-event13.Down       000000010001006C

remote-event13.Menu       000000010001008B

remote-event13.Ok         0000000100010160

remote-event13.Back       000000010001009E

remote-event13.Left       0000000100010069

remote-event13.Right      000000010001006A

remote-event13.Red        000000010001003B

remote-event13.Green      000000010001003C

remote-event13.Yellow     000000010001003D

remote-event13.Blue       000000010001003E

remote-event13.0          000000010001000B

remote-event13.1          0000000100010002

remote-event13.2          0000000100010003

remote-event13.3          0000000100010004

remote-event13.4          0000000100010005

remote-event13.5          0000000100010006

remote-event13.6          0000000100010007

remote-event13.7          0000000100010008

remote-event13.8          0000000100010009

remote-event13.9          000000010001000A

remote-event13.Info       0000000100010166

remote-event13.Play/Pause 00000001000100A4

remote-event13.Record     00000001000100A7

remote-event13.FastFwd    00000001000100D0

remote-event13.FastRew    00000001000100A8

remote-event13.Power      0000000100010164

remote-event13.Channel+   0000000100010192

remote-event13.Channel-   0000000100010193

remote-event13.Volume+    0000000100010073

remote-event13.Volume-    0000000100010072

remote-event13.Mute       0000000100010071

remote-event13.Subtitles  0000000100010195

remote-event13.Schedule   000000010001016C

remote-event13.Channels   000000010001003F

remote-event13.Timers     0000000100010040

remote-event13.Setup      0000000100010175
