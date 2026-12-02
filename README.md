# LUMIÈRE STUDIO — Salon Urody (Landing Page)

Nowoczesna, w pełni responsywna strona typu **Landing Page** zaprojektowana dla branży beauty (salon kosmetyczny i stylizacji paznokci w Warszawie).

## Funkcjonalności
- **Mobile-First & Responsywność:** pełne dopasowanie do urządzeń mobilnych i desktopowych, nawigacja mobilna oraz pływający przycisk szybkiego kontaktu (Booksy / WhatsApp).
- **Interaktywny cennik usług:** dynamiczne filtrowanie kategorii (Manicure i pedicure, Brwi i rzęsy, Pielęgnacja włosów) z bezpośrednim przejściem do rezerwacji wybranej usługi.
- **Modal rezerwacji online:** automatyczne uzupełnianie wybranej usługi lub specjalistki, walidacja formularza, zgoda RODO oraz zabezpieczenie antyspamowe (honeypot).
- **Integracja formularzy:** obsługa wysyłki przez API **Web3Forms** oraz tryb demonstracyjny z zapisem ostatniego zgłoszenia w `localStorage`.
- **SEO & Dostępność (a11y):** metadane Open Graph, dane strukturalne JSON-LD (`BeautySalon`), atrybuty ARIA, obsługa klawiatury (`Esc`, `:focus-visible`) oraz wsparcie dla `prefers-reduced-motion`.

## Technologie
- **HTML5** (semantyczna struktura + JSON-LD)
- **Tailwind CSS** (CDN)
- **Vanilla JavaScript (ES6+)** (DOM, `IntersectionObserver`, `Fetch API`, `localStorage`)
- **OpenStreetMap** (osadzona mapa dojazdu)

## Uruchomienie i konfiguracja
1. Sklonuj repozytorium lub pobierz pliki projektu.
2. Otwórz plik `index.html` bezpośrednio w przeglądarce lub uruchom przez lokalny serwer (np. Live Server).
3. *(Opcjonalnie)* Aby aktywować wysyłkę formularzy na e-mail, wygeneruj darmowy klucz na [web3forms.com](https://web3forms.com) i podmień wartość stałej `ACCESS_KEY` w pliku `index.html`.
