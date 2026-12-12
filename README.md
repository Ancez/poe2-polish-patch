# Path of Exile 2 po polsku / in Polish

**[Polski](#polski) · [English](#english)**

## Polski

Polski tekst w Path of Exile 2 (tłumaczenie maszynowe). Aktualne wydanie: wersja gry **1.0.0** (Steam build 27340507).

### Instalacja
1. Zamknij Path of Exile 2.
2. Pobierz `PoE2-Polish-DropIn.zip` z [Releases](https://github.com/Ancez/poe2-polish-patch/releases).
3. W Steam kliknij prawym przyciskiem Path of Exile 2 → **Zarządzaj** → **Przeglądaj pliki lokalne**.
4. Skopiuj `Bundles2\_.index.bin` w bezpieczne miejsce. To twoja kopia do cofnięcia zmian.
5. Rozpakuj pobrany plik i skopiuj jego folder `Bundles2` do folderu gry. Wybierz **Zastąp**.
6. Uruchom grę → **Opcje** (Options) → **Język** (Language) → **English**. Gra pokazuje teraz polski tekst.

Nazwy przedmiotów zostają po angielsku, żeby mieściły się w opisach i zgadzały ze stroną handlu.

### Cofnięcie
Steam → prawy przycisk na Path of Exile 2 → **Właściwości** → **Zainstalowane pliki** → **Sprawdź spójność plików gry** (Verify integrity of game files).

### Po aktualizacji gry
Ze starą łatką gra się nie uruchomi. Cofnij zmiany (jak wyżej), a potem zainstaluj wydanie dla nowej wersji gry (wersja jest w tytule wydania).

### Filtr przedmiotów
1. Przeciągnij swój plik `.filter` na `LootFilter\Translate-Filter.bat` (jest w archiwum).
2. Skopiuj utworzony plik `.pl.filter` do `Documents\My Games\Path of Exile 2`.
3. Wybierz go w grze: **Opcje** (Options) → **Interfejs** (UI) → **Filtr przedmiotów** (Item Filter).

### Uwaga
Projekt nieoficjalny, niezwiązany z Grinding Gear Games. Zmiana plików gry narusza ich Warunki korzystania z usług. Używasz na własne ryzyko.

## English

Puts Polish text in Path of Exile 2 (machine translated). Current release: game version **1.0.0** (Steam build 27340507).

### Install
1. Close Path of Exile 2.
2. Download `PoE2-Polish-DropIn.zip` from [Releases](https://github.com/Ancez/poe2-polish-patch/releases).
3. In Steam, right-click Path of Exile 2 → **Manage** → **Browse local files**.
4. Copy `Bundles2\_.index.bin` somewhere safe. That's your undo.
5. Unzip the download and copy its `Bundles2` folder into the game folder. Choose **Replace**.
6. Start the game → **Options** → **Language** → **English**. It now shows Polish.

Item names stay English so they fit the tooltips and match the trade site.

### Undo
Steam → right-click Path of Exile 2 → **Properties** → **Installed Files** → **Verify integrity of game files**.

### After a game update
The game won't start with an old patch. Do the Undo step, then install the release made for the new version (the version is in the release title).

### Loot filter
1. Drag your `.filter` file onto `LootFilter\Translate-Filter.bat` (in the zip).
2. Copy the `.pl.filter` it creates into `Documents\My Games\Path of Exile 2`.
3. Pick it in **Options** → **UI** → **Item Filter**.

### Warning
Unofficial, not made by Grinding Gear Games. Changing game files is against their Terms of Service. Use at your own risk.

## Budowanie samemu / Build it yourself
Wymaga / Needs: Node.js 20+, .NET SDK 8+, PowerShell 7, `oo2core_9_win64.dll` (z dowolnej gry na Unreal Engine / from any Unreal Engine game).
```powershell
git clone https://github.com/Ancez/poe2-polish-patch.git
cd poe2-polish-patch
git clone https://github.com/aianlinb/LibGGPK3.git
npm install
pwsh -File .\rebuild.ps1 -Oo2core 'C:\path\to\oo2core_9_win64.dll'
```
Tłumaczy nowy tekst i nakłada łatkę na twoją grę. Uruchom ponownie po każdej aktualizacji gry.
Translates new text and patches your game. Run it again after every game update.

Code: [MIT](LICENSE). Uses [LibGGPK3](https://github.com/aianlinb/LibGGPK3), [pathofexile-dat](https://github.com/SnosMe/poe-dat-viewer) and [dat-schema](https://github.com/poe-tool-dev/dat-schema). Based on [rocky6777/poe2-polish-patch](https://github.com/rocky6777/poe2-polish-patch).
