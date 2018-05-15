# Pluginok és használatuk

Az alap vdr önmagában pluginok nélkül helyi képmegjelenítésre csak akkor használható, ha a dvb eszköz "full featured" képességű, ekkor rendelkezik magában is valamilyen megjelenítő kimenettel, melyre a megjelenítő eszköz csatlakozhat.
Ha nem ilyen, akkor szerverként adatfolyam továbbító plugin szükséges, egyébként helyi megjelenítő pluginra van szükség.  
Minimális induláshoz elegendő egy megjelenítő plugin, mi több, dvb eszköz híján is indul a vdr a xineliboutput pluginnal, ekkor médialejátszóként használható.

A szállított példa pluginok konfigurálására valószínűleg soha nem lesz szükségünk, habár ki tudja?  
Továbbá a /etc/vdr/plugins/pluginnév könyvtárba is írkálhatnak a pluginok maguknak beállítási feljegyzéseket.

UHU 3 (UBK)-tól kezdve a hivatalos UHU kiadásokhoz képest pár pluginunk új nevet kapott:

vdr-sc -> vdr-plugin-sc  
vdr-channellist -> vdr-plugin-channellists  
vdr-dvd ->vdr-plugin-dvd  
vdr-chanman -> vdr-plugin-chanman  
vdr-skinenigmang -> vdr-plugin-skinenigmang  
vdr-streamdev -> vdr-plugin-streamdev  
vdr-text2skin -> vdr-plugin-text2skin  
vdr-zappilot -> vdr-plugin-zappilot  
_(Az újak valamennyien helyettesítik a régit, leszedik feltelepülésük előtt a régieket.)_


## Adatfolyam továbbítók

**vdr-plugin-streamdev** _hálózatba_  
**vdr-plugin-xvdr** _Az xbmc, újabb nevén a kodi számára (UBK2 alatt)_   
**vdr-plugin-vnsiserver** _Az xbmc, újabb nevén a kodi számára (Csak UBK2 -től!)_

## Helyi megjelenítők

**vdr-softhddevice** _ffmpeg alapú truecolor_  
**vdr-xineliboutput** _xine-lib alapú, megfelelően paraméterezve igen sokoldalú_  
**vdr-xine** _A xine-ui -t használja megjenítésre. (Csak DVB eszközzel, vagy a xineliboutputtal indul)_  
**skincurses** _karakteres terminált használó és csak a kezelő felületet jeleníti meg. (A VDR alapból szállítja, csak DVB eszközzel, vagy a xineliboutputtal indul)_

## Kódolt adók vételéhez

**vdr-plugin-sc** _hagyományos kártyaolvasókhoz_  
**vdr-dvbapi** _OSCAM kártyakezelő szerverhez_  

## OSD kinézetet alakítók

**vdr-skinelchi**  
**vdr-skinflat**  
**vdr-skinflatpus** _(True color)_  
**vdr-skinnopacity** _(True color, UBK2 alatt)_  
**vdr-plugin-skindesigner** _(True color, UBK2 -vel kezdve)_   
**vdr-skinsoppalusikka**  
**vdr-plugin-skinenigmang**  
**vdr-plugin-text2skin** _text2skin skinekhez_

## Kényelmi és egyéb

**vdr-femon** _csatorna térerő és infó_  
**vdr-live** _vezérlés hálózati böngészőkből, akár távolról is._   
**vdr-osdteletext** _teletext_  
**vdr-plugin-chanman** _csatorna csoportosítás_  
**vdr-plugin-channellists** _csatornalista váltása_  
**vdr-plugin-dvd** _dvd lejátszás_  
**vdr-remote** _távirányító használata_  
**vdr-epgfixer** _EPG javító_  
**vdr-plugin-zappilot** _gyors csatornaváltó és böngésző_  
**vdr-screenshot** _képernyőfotó_  
**vdr-tvguide** _kényelmesebb true color EPG. (UHU-3, UBK1)_  
**vdr-tvguideng** _kényelmesebb true color EPG (UBK2 -től kezdve)_  
**vdr-wirbelscan** _csatornakereső_  


## Egyes pluginok jelegzetességei

Alapból a vdr a beleépített Lcars skin-nel indul. 
A xineliboutput plugin szinte mindig működik általában nem kell neki külön opció az ablakjának megjelenéséhez, ha megfelelő opcióját választjuk, a --video=xv a legbiztosabb. Illetve a --video=auto.
UBK2 -n nekem egyből szó nélkül kilépett, csak a "-Pxineliboutput --video=auto" hatására indult el, második indításhoz ez már nem kellett, simán elindult.

A xineliboutput plugin csak a --hud -t opcióval, tehát hardveres OSD esetén használható a skinflat, skinflatplus pluginokkal, a skinnopacity esetén UHU 3 esetén még így sem. Reméljük, hogy helyre lesz hozva ez a hiba. Erről egyébként hagy üzenetet a syslogban, ha a vdr log level-je legalább 3. Ez az alapértelmezett egyébként.
A xineliboutput temérdek beállítási lehetőséggel rendelkezik. Ha nincs hang, akkor a menüjében erre is van megoldás, kimeneti eszközként a default elég jó eredményt ad.

A softhddevice plugin is használható a xineliboutput plugin helyett megjelenítőként, főleg akkor, ha nvida kártyánk van és a VDR irányításának betanítása már megtötént.
A videó lejátszási menüpontot nem jeleníti meg.
Ez a plugin hardveresen gyorsított megjelenítést használ, újabban az ATI kártyáknál is működik. Nvidia kártya esetén ajánlottabb a használata, mint a xineliboutput, mivel minden OSD működik vele. Ellenben UHU-RIA alatt valamiért duplázza a képeket, azaz akadozik a képmegjelenetítés nvidia drájverrel, ha a szoftveres kompozitálás az asztalkezelőben engedélyezve van. Nouveau meghajtóval érdekes módon jó az nvidia kártyával. Nouveau használata estén ajánlatos a nouveau-vdpau-fw csomag feltelepítése, hogy hardveresen dekódoljon a grafikus megjelenítő nvidia chip. UBK2 alatt valamiért a hardveres videó dekódolás nálam nem működik, ezért az nvidia-340 -es csomagot használom.


Ha távirányítót szeretnénk billentyűzet helyett használni, akkor vdr nélkül kell először beüzemelni a távirányítót. Ez távirányító fajta függő teljesen, ehhez tanulmányozni kell a lirc honlapját.
Ha lirc segítségével végeztük, akkor a lirc daemon elindítása után az irw paranccsal ellenőrizhetjük le a helyes működést. Ha már működik, akkor a /etc/vdr/conf.d mappában beírhatjuk a vdr.conf fájlba a --lirc sort, ekkor már a vdr a lirc jelenlétét is érzékelni és használni tudja, a remote.conf törlése után betanítható a távirányító használatára is. Ha xineliboutput megjelenítőt használunk lirc irányítással és nem szeretnénk, hogy megjelenjen az irányítás betanító üzenet az induláskor, akkor a xineliboutput beállító menüjében le kell tiltani a billentyűzet használatát, nem elég a --no-kbd a konfigurációs fájlban.

A vdr-xine plugin használatáról.

A xine letjátszó is használható a megjelenítéshez, ha a betöltetjük ezt a plugint, a xine-ui valamennyi skin-hez használható. DVB eszköz híján nem használható.
A lejátszás, miután a vdr már fut, a xine vdr:// paranccsal lehetséges.
A xine-ui -n a vdr gomb nem látszik az alapértelmezett skinnel, csak a xinium skinre fér rá, ott már látható és a skinből is indul a vdr, ha a gombra nyomunk.
A videó megjelenítésének minősége a xine konfigurációjától függ. Lehet irányítani a vdr távirányítójával a vdr-t, vagy a xine menüjével. 

A vdr/xbmc páros meg nyugodtan indul a régi módon, hisz ott parancssorból szkript által indul az xbmc indulása előtt a -Psc és a -Pxvdr paraméterekkel.
UHU-RIA alatt az xbmc nevét mindenütt felváltotta a kodi név.

Kódolt adók vételéhez előfizetéses kártya kell és ennek fogadására képes DVB eszköz.
Ha az eszköz nem ilyen, akkor is kell elérhető előfizetéses kártya valamilyen kártyaolvasóban, melyhez a vdr pluginnal csatlakozni tud.
UBK2 alatt a skinnopacity helyett a skindesigner plugin van, mely kivánságra az internetről tölt le szép skineket, az általa szállított kettő mellé.
