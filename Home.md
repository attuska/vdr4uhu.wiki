# VDR használata UHU-Linux disztribúcióknál.

## A vdr felhasználókat érintő könyvtárai.

**Minden alább felsorolt könyvtár users (999) csoportú, a tulajdonostól függetlenül, ezért a vdr indítása root felhasználóként erősen ellenjavallt, mert a rendszergazda bennük más által módosíthatatlan fájlt hozhat létre.**

A **/var/vdr/video** a videó felvételek mappája.  
A **/etc/vdr** a fő konfigurációs mappa.  
A **/etc/vdr/plugins** a pluginok konfigurációs mappája.  
A **/etc/vdr/conf.d** a vdr működését alapvetően definiáló mappa.  
_Az ebben lévő tetszőleges nevű fájlokat a vdr csak akkor olvassa, ha nem volt indításakor parancssori kiegészítése. Ekkor ABC rendben soronként olvassa őket. A # kezdetű sorokat figyelmen kívül hagyja. Akkor is végigolvassa, ha annak az első sora ki van kommentezve! Jártam már úgy, hogy az egyik fájlban egy - ott maradt # nélkül és emiatt nem indult a vdr. Az első sorban szereplő **[pluginnév]** hatására betölti a plugint, a fájlban szereplő többi sor tartalmát egyenként továbbítja az illető pluginnak paraméterként. Ha az első sorban **[vdr]** szerepel, akkor ez nem plugin, hanem magának a vdr -nek szól. Az ebben a könyvtárban lévő és a pluginok feltelepítésekor szállított fájlokat tehát meg kell szerkesztgetnünk a kívánt vdr konfigurációnk szerint._

## Konfigurációs fájlok:
**A vdr feltelepítésekor ezeket az alap konfigurációs fájlokat szállítja:**


**/etc/vdr/conf.d/01-vdr.conf**  
_Alap beállító, a tanulmányozása sokat segíthet, szerkesztése valószínűleg szükséges is._   
_Erősen ajánlom a -s killall vdr opciót, hogy a vdr -ből a kilépés egyszerű legyen._   
**/etc/vdr/conf.d/50-dvbsddevice.conf**  
_Hardveres sd megjelenítős eszköz beállítója_  
**/etc/vdr/conf.d/50-hello.conf**  
_A demonstrációs hello plugin beállítója_  
**/etc/vdr/conf.d/50-pictures.conf**  
_A demonstrációs pictures plugin beállítója_  
**/etc/vdr/conf.d/50-rcu.conf**  
_Számomra még ismeretlen rcu plugin beállítója_  
**/etc/vdr/channels.conf**  
_Csatornalista. Kezdetben a 19.2E Astra műholdon lévő német adók listáját tartalmazza, valószínű, hogy nekünk nem erre lesz szükségünk, hanem sajátot fogunk használni._  
**/etc/vdr/diseqc.conf**  
_Csak a műholdasoknak kell többfejes, vagy forgatómotoros rendszerekhez, földi és kábel adóknál érdektelen._  
**/etc/vdr/keymacros.conf**  
_Saját billentyű makrók definíciós fájlja, én még nem használtam._  
**/etc/vdr/scr.conf**  
_Saját képmegjenítő definíciós fájlja, én még nem használtam._  
**/etc/vdr/sources.conf**  
_Az aktuálisan dvb források listája._  
**/etc/vdr/svdrphosts.conf**  
_Számomra egyelőre ismeretlen, még nem használt beállító_  


**Kezdetben hiányzó, hiányzásuk esetén létrejövő beállító fájlok:**  
_Törlése használható új előállítattására_

**/etc/vdr/remote.conf**  
_A vezérlő billentyűzet illetve távirányító kiosztása. Enélkül nem lehet irányítani!_     
**/etc/vdr/setup conf**  
_Egyéb alapbeállítások. Ebbe a vdr is és a pluginok is hoznak létre bejegyzéseket. Sokszor előfordult már velem, hogy egyes komolyabb konfigurálási változtatás, vagy összetevő frissítése után, vagy ki tudja, hogy miért, de egyes bejegyzések hibás működést, sőt a vdr összeomlását eredményezték. Ha sikerül kideríteni az összeomlást okozó bűnös plugint (a pluginsorból kivéve) , akkor ennek a pluginnak a bejegyzéseit törölve ebből a setup.conf fájlból újra életre kelthető a vdr._  

### A vdr indítása
**Újabb és egyszerűbb**
* **A sima vdr menüpontból** a /etc/vdr/conf.d mappában lévő fájlok használatával.  
_estetleg terminálból a vdr parancs futtatásával, ha látni szertnénk a vdr üzeneteit, melyeket ekkor oda is írkál_

**Hagyományos szkriptes**
* **A vdr-szkriptes menüpontból**. Ez az eddig megszokott módon a **/usr/bin/vdrlaunch** nevű indítót indítja, mely a  **/usr/share/vdr/vdrstart** szkriptet másolja be először a /etc/vdr könyvtárba, ha az ott nem lenne, és azzal indítja a vdr-t, az abban általunk szerkeszthető paraméterekkel.  
_Ezt a módot nem likvidáltam, mert nagyobb így a szabadság fok._

### Távirányító, billentyűzet betanítása, használata.
A VDR indulásakor egy billentyűzet betaníttatási üzenettel kezd a **/etc/vdr/remote.conf** fájl hiánya esetén, ha ez a betanítási várakozás a megjelenítő által nincs letilva.  
A **/etc/vdr/remote.conf** törlésével (átnevezésével) rá lehet venni a vdr-t, hogy induláskor újra billentyűzetet/távirányítógombokat definiálhassunk.
Ez a **Távirányító** betanítása üzenet a softhddevice megjelenítővel nem látszik, csak a xineliboutputtal, egyes skinek esetében ezzel sem.  
Jó ötlet, ha a vdr -t a -Pskincurses paranccsal indítjuk terminálból, mivel a skincurses menüje a terminálban jelenik meg, ahol a betanítás szépen elvégezhető. _Ehhez azonban létező DVB eszköznek lennie kell!_
A távirányító betanításra minden induláskor várakozik, ez a várakozás letiltható a **/etc/vdr/conf.d/vdr.conf** fájlban, a --no-kbd opcióval.  
Ha xineliboutput helyi megjelenítőt használunk, akkor a xineliboutput plugin beállításában is le kell tiltani ezt, vagy a plugin saját beállító konfig fájljában kézzel kell ezt megtenni.  
A távirányítók beüzemeltetése külön lapon van.

### Csatornák lekerestetése és karbantartása
**Ha még nincsenek**

Érdemes erre a célra egy külön segédprogramot használni, ez lehet **dvb-apps** csomag által szállított **scan**, vagy a **w-scan** csomag által szállított **w_scan** parancssoros programok valamelyike.  
A vdr is képes csatornakeresésre, ugyanis képes elindulni üres **/etc/vdr/channels.conf** léte esetén is. A vdr csatornakereső pluginja a vdr-wirbelscan plugin, melynek beállítása után elvégeztethető a csatornakeresés.  
A VDR induláskor az általa észlelt DVB eszközök közül az elsőt fogja használni, hacsak nem állítottunk be mást.

**Ha már van, ami működik**

Ha a channels.conf üres, akkor ezt közli, ha nem, akkor a **/etc/vdr/channels.conf** -ban definiáltakat próbálja meg elérni.  
A beállításától függően az utolsó nézettel, vagy általunk meghatározottal indul. Ha nem tudja elérni, akkor ezt közli, és próbálkozni kezd a sorban következővel.  
Ha megáll valamelyiken és az bejön, akkor beállítható a menüjében a DVB pontban a csatornák frissítésének mikénje. ez lehet tiltott, frissítés, új adók hozzáadása az adott transponderen, akár új transzponderek hozzáfűzése is. Ha talál újakat, akkor azokat az aktuális channels.conf végéhez hozzáfűzi.

### Indítandó pluginok karbantartása
A feltelepített plugin csomagok mind szállítanak beállító fájlt, melyek a **/etc/vdr/conf.avail** mappában landolnak. Egyesek saját beállító fájlokat használnak a **/etc/vdr/plugins/** mappában.

Amennyiben a VDR-t a **/etc/vdr/conf.d** használatával indítjuk a sima **vdr** paranccsal, vagy a sima vdr indító menüponttal, akkor UHU-2.2 alatt a betöltendő plugin config fájlját a **/etc/vdr/conf.d** -be kézzel kell belinkelnük, ha meg változtatva szeretnénk használni, akkor linkelés helyett bemásoljuk oda és kívánságunknak megfelelően megszerkesztjük.

UHU 3 UBK -től kezdve erre a **vdrctl** nevű parancssoros progamocska szolgál, ezzel lehet a **/etc/vdr/conf.d** alá linkeket létrehozatni, ottaniakat törölni, vagyis a pluginokat aktiválni, deaktiválni. 

A **vdrctl** paraméter nélkül kilistázza a pluginokat és állapotukat, szépen színesen.

Az enabled zöld, a disabled piros, a static fekete színű. A static az fájl és nem link.

**Példakimenet:**

* PLUGIN                STATE
* chanman               enabled
* channellists          enabled
* dvbapi                enabled
* dvbsddevice           disabled
* dvd                   disabled
* epgfixer              disabled
* femon                 enabled
* hello                 disabled
* live                  disabled
* osdteletext           enabled
* pictures              disabled
* rcu                   disabled
* remote                disabled
* sc                    disabled
* screenshot            disabled
* skinelchi             disabled
* skinenigmang          disabled
* skinflat              disabled
* skinflatplus          disabled
* skinnopacity          enabled
* skinsoppalusikka      disabled
* softhddevice          enabled
* streamdev-server      disabled
* text2skin             disabled
* tvguide               disabled
* vdr                   static
* wirbelscan            disabled
* xine                  disabled
* xineliboutput         disabled
* xvdr                  disabled
* zappilot              enabled

A **vdrctl --help** segítséget ad a használatához.

### Ha nem indul a VDR
A vdr, ha valamit nem talál, vagy rossz a paramétere, akkor csak villan egyet, és kilép.  
Ilyenkor, hogy szóra bírjuk, tanácsos terminálból indítani először, vagy a vdrlaunch (szkripes indítás), vagy a sima vdr (/etc/conf.d indítás) paranccsal.
Ha ilyenkor sem leszünk okosabbak, akkor nézzünk bele a /var/log/syslog fájlba, mert oda is írkál üzeneteket. Általában nem találja a betölteni kívánt plugint,vagy valamelyik paraméter hibás.
A /etc/vdr/setup.conf -ban is lehet, hogy valami nem jó és emiatt nem indul, tehát azzal is lehet próbálkozni, hogy ezt a fájlt ideiglenesen kivesszük a látóköréből, hogy újat gyártson! A channels.conf is lehet hibás!

