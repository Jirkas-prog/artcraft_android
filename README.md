# Craft Hub pro Android

Jeden instalátor a launcher pro Craft App Suite na Android tabletu. Výchozí zdroj je tento veřejný repozitář, větev **main**. Aplikace načítá `catalog.json`, zkontroluje dostupné verze, stáhne podepsané APK ze složky `apk/` a předá je systémovému instalátoru. Nainstalované aplikace lze z Craft Hubu rovnou otevřít.

**[Stáhnout Craft Hub](https://raw.githubusercontent.com/Jirkas-prog/artcraft_android/main/apk/craft-hub-10002.apk)**

[![Illustration of the Craft Hub catalog with its twelve Android editors](docs/previews/artcraft_android.webp)](docs/previews/artcraft_android.webp)

_Illustration of Craft Hub on a tablet. The editors are experimental ARM64 ports._

<details>
<summary>Explore all 12 editors</summary>

These illustrations show sample projects. Select any image to enlarge it.

| CADCraft | VectorCraft | PhotoCraft |
| --- | --- | --- |
| [![A dimensioned mechanical part in the 3D viewport](docs/previews/cadcraft.webp)](docs/previews/cadcraft.webp) | [![A fox logo with a selected vector path](docs/previews/vectorcraft.webp)](docs/previews/vectorcraft.webp) | [![A flower illustration with separate paint layers](docs/previews/photocraft.webp)](docs/previews/photocraft.webp) |

| LightCraft | DesignCraft | PdfCraft |
| --- | --- | --- |
| [![A landscape with exposure controls and a histogram](docs/previews/lightcraft.webp)](docs/previews/lightcraft.webp) | [![A two-page magazine layout](docs/previews/designcraft.webp)](docs/previews/designcraft.webp) | [![A highlighted passage in a PDF with a map](docs/previews/pdfcraft.webp)](docs/previews/pdfcraft.webp) |

| FilmCraft | EffectCraft | SoundCraft |
| --- | --- | --- |
| [![A sunset scene and a video editing timeline](docs/previews/filmcraft.webp)](docs/previews/filmcraft.webp) | [![A motion graphics composition with keyframes](docs/previews/effectcraft.webp)](docs/previews/effectcraft.webp) | [![Audio waveforms and a multitrack mixer](docs/previews/soundcraft.webp)](docs/previews/soundcraft.webp) |

| WordCraft | GridCraft | DeckCraft |
| --- | --- | --- |
| [![A formatted document with headings and paragraphs](docs/previews/wordcraft.webp)](docs/previews/wordcraft.webp) | [![A spreadsheet with a chart of electricity use](docs/previews/gridcraft.webp)](docs/previews/gridcraft.webp) | [![A solar energy presentation with slide thumbnails](docs/previews/deckcraft.webp)](docs/previews/deckcraft.webp) |

</details>

[Browse the full project catalog](https://github.com/Jirkas-prog/Jirkas-prog/blob/main/catalog.md)

## Instalace a používání

1. Nainstalujte pouze hlavní APK **Craft Hub**. Vyžaduje Android 10 nebo novější; cílovým tabletem je Samsung Galaxy Tab S9.
2. Otevřete Craft Hub a zvolte **Nainstalovat vše**, případně jednotlivou aplikaci.
3. Při první instalaci povolte systému instalaci neznámých aplikací ze zdroje Craft Hub. Potvrďte dialogy systémového instalátoru.
4. Tlačítko **Otevřít** spouští aplikaci. Funguje i bez připojení k internetu, pokud je katalog uložený.
5. **Obnovit** načte aktuální katalog; **Aktualizovat vše** spustí aktualizaci nainstalovaných aplikací, včetně samotného Craft Hubu.

Jeden klik zahájí celou frontu. První instalace vyžadují systémová potvrzení. U dalších aktualizací Android může potvrzení vynechat, pokud to jeho pravidla dovolí a Craft Hub je evidovaný instalátor, nebo aktualizuje sám sebe. Aplikace vždy obsluhuje i variantu, kdy Android potvrzení vyžádá. Žádný root ani obcházení instalátoru není potřeba.

Stahování běží jako oznámená služba i při přepnutí do jiné aplikace. Přerušenou frontu lze znovu spustit tlačítkem **Pokračovat**; již nainstalované verze se přeskočí. Vlastní aktualizace je poslední, protože Android při nahrazení APK ukončí starý proces. Poté Craft Hub znovu otevřete.

Od **Craft Hubu 1.0.2** se při výpadku spojení uchovává stažená část aktuálního APK. Pokračování využije HTTP Range a před instalací ověří SHA-256 celého souboru i podpis aplikace. Pokud server navázání nepodporuje nebo Android odstraní mezipaměť, stáhne se soubor znovu. **Zrušit frontu** rozpracované APK odstraní; mezipaměť uchovává nejvýše jeden aktuální balíček.

## Seznam optimalizací — 19. 10. 2026

| Priorita | Zjištění a další krok | Stav |
| --- | --- | --- |
| P1 | Navázat stahování po výpadku a ověřovat i uložený začátek souboru. | Hotovo v 1.0.2; testován timeout, zkrácený přenos, HTTP 206 i návrat serveru k HTTP 200. |
| P1 | Odpojit zrušený přenos, uklidit cache a oddělit dobíhající práci od nové fronty. | Hotovo v 1.0.2; práce front se vykonává postupně, včetně úklidu. |
| P1 | Obnovit stav instalací po návratu a odstranit opakované dotazy na balíčky. | Hotovo v 1.0.2; jeden dotaz místo dvou na kartu i při výběru celé sady. |
| P1 | Doplnit kontroly obnovy, poškozené mezipaměti a souběhu zrušení/nového stažení. | Hotovo: 78 kontrol parseru a downloaderu, plus Android scénáře popsané v VALIDATION.md. |
| P1 | Zaručit, že úspěšné uložení PDF znamená i zápis zpět do zvoleného Android dokumentu. | PdfCraft tablet2 dokončí zápis přes provider před potvrzením úspěchu; odmítnutí zachová stav neuložených změn. Stejný pracovní postup je potřeba prověřit v ostatních editorech. |
| P2 | Zlepšit dotykové plochy editorů, klávesnici, otočení obrazovky a více oken. | Částečně hotovo: PdfCraft 0.9.2-tablet2 má větší hlavní ovládací prvky a posuvné lišty pro úzká okna. Další dialogy a editory zbývají; cíl alespoň 48 dp podle [Android doporučení](https://developer.android.com/guide/topics/ui/accessibility/views/apps-views). |
| P2 | Změřit start, RAM, překreslování a spotřebu při velkých dokumentech, náhledech a práci na pozadí. | Dosud chybí profilování na Tab S9. Nejsou doložena procenta možného zrychlení ani konkrétní úspora baterie. |
| P2 | Zmenšit obsah nativních knihoven a porovnat velikost proti rychlosti filtrů/exportů. | APK sady mají celkem 470,11 MiB. Téměř vše je v `.so`, včetně vložených dat; měnit ikony nestačí. PhotoCraft a VectorCraft již používají ThinLTO a jednu codegen unit. Další změny musí mít srovnávací měření. |
| P2 | Dokončit testy ukládání, S Penu, zvuku a návratu z pozadí ve všech 12 aplikacích; automatizovat kontroly vydání. | Gesta jsou prakticky ověřena v pěti editorech v emulátoru. Testy na fyzickém tabletu a kompletní pracovní postupy zbývají. |

Snížení počtu dotazů z 26 na 13 při vykreslení 13 karet je vlastnost upraveného kódu, nikoli tvrzení o dvojnásobné rychlosti celé aplikace. První etapa změnila Craft Hub; druhá upravuje tabletové lišty PdfCraftu a odstraňuje kopírování názvů všech stránek při každém snímku. Ostatních 11 editorů zůstává ve vydání `touch1`.

## Obsah

**PdfCraft 0.9.2-tablet2:** větší záložky, zavírací tlačítka a hlavní nástroje; posuvná lišta režimů a spodní navigace dokumentu. V úzkém okně posuňte lištu prstem, abyste dosáhli na další nástroje. Číslo stránky i procento zoomu lze zadat přímo. [Změny a sestavení](android-port/README.md).

Součástí aktualizace je oprava ukládání zpět do Android dokumentů: úspěch se hlásí až po zápisu do zvoleného cíle. Vlastnosti PDF a některé další desktopové dialogy stále potřebují úpravu pro úzké okno.

Vydání **touch1** sjednocuje ovládání prsty ve všech 12 aplikacích: jeden prst posouvá obsah, podržení přibližně půl sekundy a tažení označuje nebo používá zvolený nástroj. Dva prsty současně přibližují a posouvají. Krátká klepnutí a okamžitá práce S Penem zůstávají zachované. Aktualizujte přes **Obnovit → Aktualizovat vše**. [Podrobnosti úpravy a zdrojové patche](android-port/README.md).

CADCraft, DeckCraft, DesignCraft, EffectCraft, FilmCraft, GridCraft, LightCraft, PdfCraft, PhotoCraft, SoundCraft, VectorCraft a WordCraft. Tyto aplikace jsou experimentální komunitní ARM64 porty. Jejich funkčnost a dotykové ovládání je potřeba ověřit na konkrétním tabletu; související poznámky jsou v [APK-NOTES.txt](APK-NOTES.txt).

Samostatná AI aplikace ArtCraft ani původní desktopový ArtCraft Launcher nemají v této sadě Android APK. Craft Hub je samostatná nativní Android implementace role launcheru, inspirovaná [ArtCraft Launcherem](https://github.com/storytold/craft-launcher); nepoužívá jeho chráněné logo a není oficiálním produktem ArtCraft týmu. Zachovává styl a povolené ikony jednotlivých aplikací.

## Jak vznikají aktualizace

Launcher aktualizuje **publikované APK**. Sám nekompiluje nové Git zdroje. Správce nejprve sestaví nové APK, zvýší jejich `versionCode`, aktualizuje katalog pomocí přiloženého nástroje a odešle APK spolu s katalogem do `main`. Další kontrola v launcheru pak nabídne nové verze.

- [Postup sestavení a publikování](BUILDING.md)
- [Katalog a přesné kontrolní součty](catalog.json)
- [Revize zdrojů sestavených aplikací](sources.json)
- [Výsledky ověření a rozsah testů](VALIDATION.md)
- [Licence a původ použitých prvků](ATTRIBUTION.md)

V nastavení **Zdroj** lze vybrat jiný veřejný GitHub repozitář se stejným formátem katalogu ve větvi `main`. APK musí být podepsané stejným důvěryhodným klíčem jako tato sada. Přenos probíhá přes HTTPS; před instalací se ověřuje velikost, SHA-256, identifikátor balíčku, číselná verze a podpis. Návrat na starší verzi se nenabízí. Jinak podepsané instalace se automaticky neodinstalovávají a jejich data se nemažou.

Otisk veřejného podpisového certifikátu SHA-256: `f28bb27cd24137bb5f89af5dc377c6f67dbf214e9b9f5125b7fb14af1bce536e`.
Soukromý podpisový klíč ani heslo nejsou součástí repozitáře.
