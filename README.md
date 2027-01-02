## Źródło

- [Główny folder Google Drive](https://drive.google.com/drive/folders/1O5vlhVVIfJRsjBLMmgTHiNW7fz_uprrw)

## Synchronizacja i publikacja

Strona korzysta z indeksu `app/data/archive.generated.json`, dołączanego podczas kompilacji.
Workflow `Sync Variety and Programs` odczytuje Google Drive codziennie o 05:17 i 17:17 UTC
(harmonogram GitHub może mieć opóźnienia), testuje dane i zapisuje je w repozytorium.
Po jego pomyślnym zakończeniu `Deploy GitHub Pages` pobiera aktualną gałąź `main`
i publikuje stronę. Nieudana synchronizacja nie uruchamia publikacji.

Poprawka usuwa zależność od zdarzenia `push` bota: commit wykonany przez `GITHUB_TOKEN`
nie uruchamia kolejnego workflow `push`.
Dokumentacja: https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow

### Wdrożenie poprawki

1. Wgraj pliki projektu, w tym ukryty katalog `.github/workflows`, do gałęzi `main`.
2. W Settings → Secrets and variables → Actions ustaw sekret `GOOGLE_DRIVE_API_KEY`.
   Klucz musi mieć dostęp do włączonego Google Drive API, a folder i jego zawartość
   muszą być dostępne publicznie. Klucza nie dodawaj do kodu strony.
3. W Settings → Pages wybierz źródło `GitHub Actions`.
4. W Actions uruchom `Sync Variety and Programs` przez `Run workflow` dla `main`.
5. Po sukcesie sprawdź automatycznie uruchomiony `Deploy GitHub Pages`.

Synchronizacja wymaga możliwości zapisu do repozytorium przez GitHub Actions.
Reguły ochrony gałęzi mogą blokować commit bota; szczegóły będą w logach kroku
`Commit changed archive index`. Kod z ZIP nie zawiera sekretu ani logów Actions,
więc nie potwierdza konfiguracji rzeczywistego repozytorium i dostępu API.
