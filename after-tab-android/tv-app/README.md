# Android TV APK (ogólny projekt)

Ten projekt jest źródłem aplikacji Android TWA. Zawiera baner 320 × 180 px,
`LEANBACK_LAUNCHER` oraz zwykły `LAUNCHER`. Kod używa przykładowej domeny
`example.com` i przykładowego identyfikatora pakietu. Dane konkretnej instalacji
podaje się podczas budowania, poza plikami Git.

## Automatyczne budowanie i publikacja przez GitHub Actions

Workflow `.github/workflows/deploy-azure-static-web-app.yml` buduje podpisany
APK, kopiuje go do witryny i wdraża całość do Azure Static Web Apps. Ustaw
**Variables** w `Settings → Secrets and variables → Actions`:

| Zmienna | Wartość |
| --- | --- |
| `AFTERTAB_ANDROID_HOSTNAME` | Domena bez `https://`, np. `example.com` |
| `AFTERTAB_ANDROID_PACKAGE_ID` | Stały identyfikator Android, np. `com.example.aftertab` |
| `AFTERTAB_ANDROID_VERSION_CODE` | Liczba wyższa niż w poprzednim APK |
| `AFTERTAB_ANDROID_VERSION_NAME` | Wersja widoczna dla użytkownika, np. `1.0.1.0` |
| `VITE_ANDROID_APK_URL` | Wersjonowana ścieżka, np. `/downloads/App-1.0.1.0.apk` |
| `AFTERTAB_ANDROID_FALLBACK_TYPE` | Opcjonalnie `webview` (domyślnie) lub `customtabs` |

Ustaw **Secrets**:

| Secret | Zawartość |
| --- | --- |
| `AFTERTAB_ANDROID_KEYSTORE_B64` | Zawartość dotychczasowego pliku `.keystore` zakodowana w Base64 |
| `AFTERTAB_ANDROID_STORE_PASSWORD` | Hasło magazynu kluczy |
| `AFTERTAB_ANDROID_KEY_ALIAS` | Alias klucza |
| `AFTERTAB_ANDROID_KEY_PASSWORD` | Hasło klucza |

Na Windows możesz skopiować Base64 klucza do schowka w PowerShell:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes('C:\sciezka\do\signing.keystore')) | Set-Clipboard
```

Wklej wynik bezpośrednio w pole **Secret**. Nie wklejaj go do terminala, pliku
w repozytorium ani rozmowy. Użyj klucza podpisującego poprzedni APK, jeśli nowa
wersja ma zastąpić istniejącą instalację.

Przy tym trybie pozostaw `AFTERTAB_ANDROID_APK_SOURCE_URL` puste. Workflow
oblicza SHA-256 certyfikatu z klucza i generuje `assetlinks.json` dla domeny.
Podpisany APK trafia wyłącznie do plików wdrażanych na Azure; nie jest
commitowany ani zapisywany jako artefakt GitHub Actions.

Po ustawieniu zmiennych i sekretów uruchom workflow ręcznie na gałęzi `main`
(`Actions → Deploy frontend to Azure Static Web Apps → Run workflow`, wpisz
`deploy`) albo zmerguj zmianę w frontendzie, projekcie Android lub workflow.
Po wdrożeniu sprawdź adres APK oraz instalację i sterowanie pilotem na TV.
Domyślny WebView otworzy stronę, jeśli na TV nie ma przeglądarki obsługującej
TWA. Logowanie przez zewnętrznych dostawców może wymagać osobnego sprawdzenia
na telewizorze.

Jeśli nie chcesz przekazywać klucza do GitHub Actions, zbuduj APK lokalnie albo
ustaw `AFTERTAB_ANDROID_APK_SOURCE_URL` na własny publiczny URL HTTPS. W tym
drugim trybie workflow pobierze gotowy APK i dołączy go do witryny.
