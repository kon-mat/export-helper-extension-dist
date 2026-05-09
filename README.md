# Export Helper

Rozszerzenie Chrome do eksportu danych z Bitrix (bluenet.bluerank.pl).

> **Narzędzie wewnętrzne Bluerank.** Działa wyłącznie z dostępem do `bluenet.bluerank.pl`. Poza Bluerank rozszerzenie nie ma zastosowania.

## Instalacja

Rozszerzenie nie jest publikowane w Chrome Web Store — instalujesz je lokalnie ("unpacked").

1. Pobierz zawartość tego repo:
   - **Sposób 1 (zalecany — łatwa aktualizacja):**
     ```bash
     git clone https://github.com/kon-mat/export-helper-extension-dist.git
     ```
     Aby później zaktualizować — wejdź do folderu i `git pull`.
   - **Sposób 2:** Pobierz ZIP (przycisk **Code → Download ZIP**) i rozpakuj.

2. Otwórz w Chrome: `chrome://extensions/`

3. Włącz **Tryb dewelopera** (przełącznik w prawym górnym rogu).

4. Kliknij **Załaduj rozpakowane** (Load unpacked) i wskaż folder z plikami z tego repo (ten z `manifest.json` w środku).

5. Rozszerzenie pojawi się na liście. Przypnij ikonę do paska Chrome (puzzelek → pinezka przy "Export Helper").

## Aktualizacja

- **Sposób 1 (clone):** `git pull` w folderze repo, następnie w `chrome://extensions/` kliknij ikonę odświeżenia przy "Export Helper".
- **Sposób 2 (ZIP):** pobierz nowy ZIP, podmień zawartość folderu, w `chrome://extensions/` kliknij odświeżenie.

## Gdzie działa

Rozszerzenie aktywuje się na `bluenet.bluerank.pl` (Bitrix) i obsługuje:

- **Eksport czatów** — historia rozmów z komunikatora Bitrix.
- **Eksport postów** — pojedyncze posty z firmowego bloga, otwarte pod adresem w formacie:
  ```
  https://bluenet.bluerank.pl/company/personal/user/XXX/blog/XXXXX/
  ```

## Jak używać

Po instalacji kliknij ikonę "Export Helper" na pasku Chrome — popup pokaże dostępne akcje eksportu zależnie od strony, na której jesteś.
