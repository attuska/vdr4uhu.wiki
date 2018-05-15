## Pluginok és használatuk

Az alap vdr önmagában pluginok nélkül helyi képmegjelenítésre csak akkor használható, ha a dvb eszköz "full featured" képességű, ekkor rendelkezik magában is valamilyen megjelenítő kimenettel, melyre a megjelenítő eszköz csatlakozhat.
Ha nem ilyen, akkor szerverként adatfolyam továbbító plugin szükséges, egyébként helyi megjelenítő pluginra van szükség.  
Minimális induláshoz elegendő egy megjelenítő plugin, mi több, dvb eszköz híján is indul a vdr a xineliboutput pluginnal, ekkor médialejátszóként használható.

Kódolt adók vételéhez előfizetéses kártya kell és ennek fogadására képes DVB eszköz.
Ha az eszköz nem ilyen, akkor is kell elérhető előfizetéses kártya valamilyen kártyaolvasóban, melyhez a vdr pluginnal csatlakozni tud.
A szállított példa pluginok konfigurálására valószínűleg soha nem lesz szükségünk, habár ki tudja?  
Továbbá a /etc/vdr/plugins/pluginnév könyvtárba is írkálhatnak a pluginok maguknak beállítási feljegyzéseket.


Adatfolyam pluginok

vdr-plugin-streamdev: hálózatba továbbítja az adatfolyamot  
vdr-plugin-xvdr: Az xbmc, újabb nevén a kodi számára szolgáltatja az adatfolyamot.  

Megjelenítő pluginok

vdr-softhddevice: ffmpeg alapú truecolor  
vdr-xineliboutput: xine-lib alapú  
vdr-xine: xine-ui -t használó  
_Csak DVB eszközzel, ennek híján csak a xineliboutputtal indul_
skincurses: csak karakteres terminált használó és a kezelő felületet megjelenítő__
_Csak DVB eszközzel, ennek híján csak a xineliboutputtal indul_

Kódolt adók vételét elősegítő pluginok

vdr-plugin-sc: hagyományos kártyaolvasókhoz  
vdr-dvbapi: OSCAM kártyakezelő szerverhez  

OSD felület pluginok

vdr-skinelchi  
vdr-skinflat  
vdr-skinflatpus  
vdr-skinnopacity _UBK2-től kezve megszűnt_   
vdr-skinsoppalusikka  
vdr-plugin-skinenigmang  
vdr-plugin-text2skin

Kényelmi pluginok

vdr-femon: csatorna térerő és infó  
vdr-live: a vdr vezérlése hálózati böngészőkből   
vdr-osdteletext: teletext  
vdr-plugin-chanman: csatorna csoportosítás  
vdr-plugin-channellists: csatornalista váltás  
vdr-plugin-dvd: dvd lejátszás  
vdr-remote: távirányító használata  
vdr-epgfixer: EPG javító  
vdr-plugin-zappilot: gyors csatornaváltás  
vdr-screenshot: képernyőfotó  
vdr-tvguide: kényelmesebb EPG  
vdr-wirbelscan: csatornakeresés  
