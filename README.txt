BIMCraft – podglądy graficzne drzwi i okien w zestawieniach

Zawartość:
- crates/core/src/model.rs       – zapis wyboru rodzaju podglądu w zestawieniu
- crates/core/src/commands.rs    – obsługa zmiany ustawienia
- crates/ui-egui/src/properties.rs – zakładka Preview w właściwościach zestawienia
- crates/core/src/sheet.rs       – rysowanie miniatur na arkuszu i w eksporcie arkusza
- crates/ui-egui/src/lib.rs      – rysowanie miniatur w widoku zestawienia na ekranie

Instalacja:
1. Zrób kopię zapasową projektu.
2. Rozpakuj zawartość ZIP do katalogu głównego repozytorium BIMCraft,
   zachowując strukturę katalogów i nadpisując wskazane pliki.
3. Zbuduj projekt zgodnie z instrukcją repozytorium.

Ustawienie:
Wybierz zestawienie drzwi albo okien → Properties → Preview:
- None – bez podglądu,
- Elevation – symbol elewacyjny,
- Plan – symbol z góry.
Wybór jest zapisywany oddzielnie w każdym zestawieniu.

Uwaga o weryfikacji:
Zmiany zostały przygotowane względem przesłanego źródła BIMCraft. W tym środowisku
nie ma zainstalowanego Rust/Cargo, więc nie udało się uruchomić cargo check ani testów.
Podglądy są schematycznymi symbolami technicznymi opartymi o wymiary otworu i typ
obiektu, a nie renderami geometrii rodziny BIM.
