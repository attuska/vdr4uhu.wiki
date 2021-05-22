## Adatfolyam továbbítók

### vdr-plugin-streamdev
Ezzel a pluginnal a vdr szerverként hálózatba "sugározza" a vett adás adatfolyamát, ez az "adás" bármely webböngészővel vehető.
Persze a webböngészővel arra az IP címre kell állni, melyen sugároz és a kliensnek a beállított felhasználónevet és jelszavat is ismernie kell.
A hálózatnak megfelelű átviteli sebbességűnek kell lennie. A csatornalista is kezelhető, a kívánt csatorna kiválaszható, sőt a vdr még a diseqc forgatómotort, vagy LNB váltót is kezeli, ha szükséges. Felvétel is indítható távolról.

### vdr-plugin-xvdr
_régebbi adattovábbító a kodi médialejátszó részére, melynek fejlesztése már leállt_
### vdr-plugin-vnsiserver
Újabban ez az adattovábító a kodi médialejátszó számára. A kodival való együttműködéséhez fel kell telepíteni a kodi mellé a megfelelelő kiegészítőt is, melyet a kodi beállításaiban engedélyezni is kell! Ez a kiegészítő a kodi-addon-pvr-vnsi.  
Így a kodi csatlakozni képes a VDR -hez, és a csatornalistája alapján a csatornákat importálni tudja, és a VDR megjelenítő felületeként TV és rádió vételre is alkalmassá válik, a kodi valamennyi előnyös (és hátrányos) tulajdonságával.

A vdr-plugin-vnsiserver feltelepítése után a menüben megjelenik egy vdr-kodi programindító, mellyel ez a páros kényelmesen indítható.
