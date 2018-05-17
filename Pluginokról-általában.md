### A legtöbb plugin által szállított beállító config fájljának tanulmányozása és esetleges módosítása erősen ajánlott!
_A szállított példa pluginok konfigurálására valószínűleg soha nem lesz szükségünk, habár ki tudja?_  

Temérdek plugin készült a vdr maghoz, ezek közül én csak az általam arra méltónak ítélteket készítettem el csomagszinten is.
UHU 3 (UBK)-tól kezdve a hivatalos UHU kiadásokhoz képest pár plugin csomagunk új nevet kapott:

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

**xbmc/kodi használata**

Az xbmc/kodi részére feltelepítendő előbb a megfelelő addon (xvdr, illetve pvr-vnsi) bővítménye és ez ott aktiválandó.  
A vdr megfelelő pluginja (**vdr-plugin-xvdr/vdr-plugin-vnsiserver**) feltelepítendő és aktiválandó.  
A vdr működőképessége xbmc/kodi nélkül ellenőrizendő.  
Szépen indul menüböl, hisz ott parancssorból szkript által indul az xbmc/kodi indulása előtt a -Psc és a -Pxvdr paraméterekkel indítódik előbb a vdr.  
UHU UBK1 -től kezdve az xbmc nevét mindenütt felváltotta a kodi név.

**kódolt adók vétele**

Kódolt adók vételéhez előfizetéses kártya kell és ennek fogadására képes DVB eszköz!!  

Ha a DVB eszközünk nem ilyen, akkor is kell elérhető működőképes előfizetéses kártya valahol valamilyen kártyaolvasóban, melyhez a vdr arra alkalmas pluginnal csatlakozni tud.
