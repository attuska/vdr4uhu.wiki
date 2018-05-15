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

**vdr-plugin-streamdev** _hálózatbat_  
**vdr-plugin-xvdr** _Az xbmc, újabb nevén a kodi számára (UBK2 alatt)_   
**vdr-plugin-vnsiserver** _Az xbmc, újabb nevén a kodi számára (Csak UBK2 -től!)_

## Helyi megjelenítők

**vdr-softhddevice** _ffmpeg alapú truecolor_  
**vdr-xineliboutput** _xine-lib alapú, megfelelően paraméterezve igen sokoldalú_  
**vdr-xine** _A xine-ui -t használja megjenítésre. (Csak DVB eszközzel, vagy a xineliboutputtal indul)_  
**skincurses** _karakteres terminált használó és a kezelő felületet megjelenítő. (A VDR alapból szállítja, csak DVB eszközzel, vagy a xineliboutputtal indul)_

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

vdr-femon: csatorna térerő és infó  
vdr-live: a vdr vezérlése hálózati böngészőkből, akár távolról is.   
vdr-osdteletext: teletext  
vdr-plugin-chanman: csatorna csoportosítás  
vdr-plugin-channellists: csatornalista váltása  
vdr-plugin-dvd: dvd lejátszás  
vdr-remote: távirányító használata  
vdr-epgfixer: EPG javító  
vdr-plugin-zappilot: gyors csatornaváltó és böngésző  
vdr-screenshot: képernyőfotó  
vdr-tvguide: kényelmesebb true color EPG. _UBK2 alatt_  
vdr-tvguideng: kényelmesebb true color EPG _UBK2 -től kezdve a tv-guide helyett_  
vdr-wirbelscan: csatornakeresés  

Kódolt adók vételéhez előfizetéses kártya kell és ennek fogadására képes DVB eszköz.
Ha az eszköz nem ilyen, akkor is kell elérhető előfizetéses kártya valamilyen kártyaolvasóban, melyhez a vdr pluginnal csatlakozni tud.
