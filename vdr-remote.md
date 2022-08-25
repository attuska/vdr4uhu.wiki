**vdr-remote**

https://www.linuxtv.org/vdrwiki/index.php/Remote-plugin

Ez a plugin kibővíti a vdr távirányítási lehetőségeit. Ha engedélyezve van, akkor a bemeneti eszközt meg kell adni a /etc/vdr/conf.d/remote.conf fájlban helyesen. Nálam ez a jó: --input=/dev/input/event13, mert ez képviseli a távirányítóm bemenetét. Szerk.: az igazi jó beállítás: --input=auto Azért, mert az event száma változhat, de van egy /dev/input/ir szimlink, mely alapján mondig jó lesz. UBK4 esetén a /etc/vdr/con.d/remote.conf fájlban bemeneti eszközként az auto, vagy autodetect nem jó, csak ez a szimlink.
Viszont ennek az eszköznek olvashatónak kell lennie a vdr használója számára. A rendszermag hozza azt létre, alapértelmezetten root tulajjal a media csoport részére. A /usr/lib/udev/rules.d mappában lévő 50-default rules segítségével. Ebben ez a sor van: SUBSYSTEM=="input", GROUP="media"
Ha itt a media -t átírjuk users -re, akkor a mezei vdr felhasználó máris tudja majd olvasni a gép újraindítása után, ha nem írjuk át, akkor csak a media csoport tagja tudja olvasni, ha nem vagyunk ennek a csoportnak a tagja, akkor a vdr szinte azonnal kilép. Ha tudjuk olvasni, akkor jöhet a vdr irányításának betanítása, majd a fotelből is irányíthatjuk ezentúl a vdr-t. 

Most ez nálam a remote.conf a remote pluginnal történt betanítés után:

remote-ir.Up         0000000100010067

remote-ir.Down       000000010001006C

remote-ir.Menu       000000010001008B

remote-ir.Ok         0000000100010160

remote-ir.Back       000000010001009E

remote-ir.Left       0000000100010069

remote-ir.Right      000000010001006A

remote-ir.Red        000000010001003B

remote-ir.Green      000000010001003C

remote-ir.Yellow     000000010001003D

remote-ir.Blue       000000010001003E

remote-ir.0          000000010001000B

remote-ir.1          0000000100010002

remote-ir.2          0000000100010003

remote-ir.3          0000000100010004

remote-ir.4          0000000100010005

remote-ir.5          0000000100010006

remote-ir.6          0000000100010007

remote-ir.7          0000000100010008

remote-ir.8          0000000100010009

remote-ir.9          000000010001000A

remote-ir.Info       0000000100010166

remote-ir.Play/Pause 00000001000100A4

remote-ir.Play       000000010001016E

remote-ir.Record     00000001000100A7

remote-ir.FastFwd    00000001000100D0

remote-ir.FastRew    00000001000100A8

remote-ir.Power      0000000100010164

remote-ir.Channel+   0000000100010192

remote-ir.Channel-   0000000100010193

remote-ir.PrevChannel 0000000100010195

remote-ir.Volume+    0000000100010073

remote-ir.Volume-    0000000100010072

remote-ir.Mute       0000000100010071

remote-ir.Audio      0000000100010188

remote-ir.Subtitles  0000000100010172

remote-ir.Schedule   000000010001018B

remote-ir.Timers     0000000100010167

remote-ir.Recordings 0000000100010086

remote-ir.Setup      0000000100010175

**Ha nincs remote plugin, akkor meg ez:**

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

**Ha meg mindkettő összafűzve szerepel**
Akkor a remute plugin elindítása nélkül is működik a vészhelyzeti.
