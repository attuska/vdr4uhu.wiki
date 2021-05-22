### Egy konfigurációban csak egy helyi megjelenítő plugin használható.
Az alap vdr önmagában helyi megjelenítő plugin nélkül helyi képmegjelenítésre csak akkor használható, ha a dvb eszköz "full featured" képességű. Ekkor rendelkezik magában is valamilyen megjelenítő kimenettel, melyre a megjelenítő eszköz csatlakozhat.  
Ha az eszköz nem ilyen, akkor helyi megjelenítéshez megjelenítő pluginra van szükség.  
_Esetleg ekkor szerverként kell indítani valamely más adatfolyam továbbító pluginnal és a vdr szerverre csatlakozva egy kliens használgató erre.(firefox,kodi, satöbbi)_  
Minimális induláshoz elegendő egy megjelenítő plugin, mi több, dvb eszköz híján is indul a vdr a xineliboutput pluginnal, ekkor médialejátszóként használható.

**vdr-xineliboutput**

Szinte mindig működik. Általában nem kell neki külön opció az ablakjának megjelenéséhez, ha megfelelő opcióját választju. A --video=xv a legbiztosabb, illetve a --video=auto.  
_UBK2 -n nekem egyből szó nélkül kilépett, csak a "-Pxineliboutput --video=auto" hatására indult el, második indításhoz ez már nem kellett, simán elindult._  
Temérdek beállítási lehetőséggel rendelkező gyors megjelenítő. Ha nincs hang, akkor a menüjében erre is van megoldás, kimeneti eszközként a default elég jó eredményt ad.  
**Csak a --hud -t opcióval (UBK3 esetén elegendő a --hud) használható true color megjelenítőt igénylő pluginokhoz**, különben a vdr szegmetációs hibával összeomlik. _(A skinnopacity pluginnal UHU 3 esetén még így sem használható.)_ Erről egyébként hagy üzenetet a syslogban, ha a vdr log level-je legalább 3. Ez az alapértelmezett egyébként.  
Ha xineliboutput megjelenítőt használunk lirc irányítással és nem szeretnénk, hogy megjelenjen az irányítás betanító üzenet az induláskor, akkor a xineliboutput beállító menüjében le kell tiltani a billentyűzet használatát, nem elég a --no-kbd a VDR konfigurációs fájljában.

**vdr-softhddevice**

Ez ffmpeg alapú truecolor megjelenítő, alapértelmezetten hardveresen gyorsított megjelenítést használ nvidia kártyáknál, újabban az ATI kártyáknál is működik.  
Ez a hardveres gyorsítás opcionálisan letiltható. A VDR távirányító betanítást és a videó lejátszási menüpontot nem jeleníti meg.
Nvidia kártya esetén ajánlottabb a használata, mint a xineliboutput, mivel minden OSD működik vele.  
UHU-RIA alatt valamiért duplázza a képeket, azaz akadozik a képmegjelenítés, ha a szoftveres kompozitálás az asztalkezelőben engedélyezve van. Nouveau használata estén ajánlatos a nouveau-vdpau-fw csomag feltelepítése, hogy hardveresen dekódoljon a grafikus megjelenítő nvidia chip. UBK2 alatt valamiért ez a hardveres videó dekódolás nem működik, ezért ott az nvidia-340 -es csomagot használom a xineliboutputtal truecolor módban.

**vdr-xine**

Ez átmenet a helyi és adatfolyam továbbító pluginok közt, mert csak a xine-ui tud hozzá csatlakozni. Minden skin használható, de DVB eszköz híján használhatatlan.  
A negjelenítés terminálból indítható a vdr indítása után a xine vdr:// paranccsal.
A xine-ui -val is indítható, de a vdr gomb nem látszik az alapértelmezett skinnel, csak a xine xinium skinre fér rá, ott már látható és a skinből is indul a vdr, ha a gombra nyomunk.  
A videó megjelenítésének minősége a xine konfigurációjától függ. Lehet irányítani a vdr távirányítójával a vdr-t, vagy a xine menüjével, habár én nem tartom kényelmesnek. 

**skincurses**

Csak a menü megjelenítésére képes, a vdr alapcsomag által szállított minimális, ncurses alapú plugin, DVB eszköz nélkül nem indul.   
Az irányítás betanítására jól használható, másra véleményem szerint nem is való.
