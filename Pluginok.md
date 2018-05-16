# Pluginok és használatuk
Az alap vdr önmagában pluginok nélkül helyi képmegjelenítésre csak akkor használható, ha a dvb eszköz "full featured" képességű, ekkor rendelkezik magában is valamilyen megjelenítő kimenettel, melyre a megjelenítő eszköz csatlakozhat.
Ha nem ilyen, akkor szerverként adatfolyam továbbító plugin szükséges, egyébként helyi megjelenítő pluginra van szükség.  
Minimális induláshoz elegendő egy megjelenítő plugin, mi több, dvb eszköz híján is indul a vdr a xineliboutput pluginnal, ekkor médialejátszóként használható.
Alapból a vdr a beleépített Lcars skin-nel indul. 

A szállított példa pluginok konfigurálására valószínűleg soha nem lesz szükségünk, habár ki tudja?  

UHU 3 (UBK)-tól kezdve a hivatalos UHU kiadásokhoz képest pár pluginunk új nevet kapott:

* vdr-sc -> vdr-plugin-sc  
* vdr-channellist -> vdr-plugin-channellists  
* vdr-dvd ->vdr-plugin-dvd  
* vdr-chanman -> vdr-plugin-chanman  
* vdr-skinenigmang -> vdr-plugin-skinenigmang  
* vdr-streamdev -> vdr-plugin-streamdev  
* vdr-text2skin -> vdr-plugin-text2skin  
* vdr-zappilot -> vdr-plugin-zappilot  

_Az újak valamennyien helyettesítik a régit, leszedik feltelepülésük előtt a régit._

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
**vdr-skinsoppalusikka**  
**vdr-plugin-skinenigmang**  
**vdr-skinflatpus** _(True color)_  
**vdr-skinnopacity** _(True color, UBK2 alatt)_  
**vdr-plugin-skindesigner** _(True color, UBK2 -vel kezdve)_   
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
**vdr-plugin-tvguide** _kényelmesebb true color EPG (UBK2 -től kezdve)_  
**vdr-tvguideng** _kényelmesebb true color EPG (UBK2 -től kezdve)_  
**vdr-wirbelscan** _csatornakereső_  

## Egyes pluginok jelegzetességei

**vdr-xineliboutput**

Szinte mindig működik általában nem kell neki külön opció az ablakjának megjelenéséhez, ha megfelelő opcióját választjuk, a --video=xv a legbiztosabb, illetve a --video=auto.
UBK2 -n nekem egyből szó nélkül kilépett, csak a "-Pxineliboutput --video=auto" hatására indult el, második indításhoz ez már nem kellett, simán elindult.  
Temérdek beállítási lehetőséggel rendelkező gyors megjelenítő. Ha nincs hang, akkor a menüjében erre is van megoldás, kimeneti eszközként a default elég jó eredményt ad.  
Csak a --hud -t opcióval, használható true color megjelenítőt igénylő pluginokhoz, különben a vdr szegmetációs hibával összeomlik. _(A skinnopacity pluginnal UHU 3 esetén még így sem használható.)_ Erről egyébként hagy üzenetet a syslogban, ha a vdr log level-je legalább 3. Ez az alapértelmezett egyébként.  
Ha xineliboutput megjelenítőt használunk lirc irányítással és nem szeretnénk, hogy megjelenjen az irányítás betanító üzenet az induláskor, akkor a xineliboutput beállító menüjében le kell tiltani a billentyűzet használatát, nem elég a --no-kbd a VDR konfigurációs fájljában.

**vdr-softhddevice**

Ez ffmpeg alapú truecolor megjelenítő, alapértelmezetten hardveresen gyorsított megjelenítést használ nvidia kártyáknál, újabban az ATI kártyáknál is működik.  
Ez a hardveres gyorsítás opcionálisan letiltható. A VDR távirányító betanítást és a videó lejátszási menüpontot nem jeleníti meg.
Nvidia kártya esetén ajánlottabb a használata, mint a xineliboutput, mivel minden OSD működik vele.  
UHU-RIA alatt valamiért duplázza a képeket, azaz akadozik a képmegjelenítés, ha a szoftveres kompozitálás az asztalkezelőben engedélyezve van. Nouveau használata estén ajánlatos a nouveau-vdpau-fw csomag feltelepítése, hogy hardveresen dekódoljon a grafikus megjelenítő nvidia chip. UBK2 alatt valamiért ez a hardveres videó dekódolás nem működik, ezért ott az nvidia-340 -es csomagot használom a xineliboutputtal truecolor módban.

**vdr-xine**

A xine letjátszó is használható a megjelenítéshez, ha a betöltetjük ezt a plugint, a xine-ui valamennyi skin-hez használható. _(DVB eszköz híján nem nem működik.)_
A lejátszás, miután a vdr már fut, a xine vdr:// paranccsal lehetséges.
A xine-ui -n a vdr gomb nem látszik az alapértelmezett skinnel, csak a xinium skinre fér rá, ott már látható és a skinből is indul a vdr, ha a gombra nyomunk.
A videó megjelenítésének minősége a xine konfigurációjától függ. Lehet irányítani a vdr távirányítójával a vdr-t, vagy a xine menüjével. 

**vdr-plugin-skindesigner**  

Truecolor megjelenítőt igénylő skin beállító, mely két skin-t szállít csomagszinten. A plugin beállítójával sokféle skin tölthető le a skin gyártók és karbantarók github tárolóiból és használatra feltelepíthetők. (Többek közt a régi skinnopacity is.)

**xbmc/kodi használata**

Az xbmc/kodi részére feltelepítendő előbb a megfelelő addon (xvdr, illetve pvr-vnsi) bővítménye és ez ott aktiválandó.  
A vdr megfelelő pluginja (**vdr-plugin-xvdr/vdr-plugin-vnsiserver**) feltelepítendő és aktiválandó.  
A vdr működőképessége xbmc/kodi nélkül ellenőrizendő.  
Szépen indul menüböl, hisz ott parancssorból szkript által indul az xbmc/kodi indulása előtt a -Psc és a -Pxvdr paraméterekkel indítódik előbb a vdr.  
UHU UBK1 -től kezdve az xbmc nevét mindenütt felváltotta a kodi név.

**kódolt adók vétele**

Kódolt adók vételéhez előfizetéses kártya kell és ennek fogadására képes DVB eszköz!!  

Ha a DVB eszközünk nem ilyen, akkor is kell elérhető működőképes előfizetéses kártya valahol valamilyen kártyaolvasóban, melyhez a vdr arra alkalmas pluginnal csatlakozni tud.
