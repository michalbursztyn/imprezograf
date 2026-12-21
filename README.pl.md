# Imprezograf

**Wspólny album ze zdjęciami z imprezy.** Goście skanują kod QR ze stołu i dodają zdjęcia, filmy i życzenia z własnego telefonu, bez instalowania aplikacji i bez konta, a organizator może puścić wszystko na żywo na telewizorze.

**Na żywo:** [imprezograf.pl](https://imprezograf.pl) · **Przykładowy pokaz (bez konta):** [imprezograf.pl/pokaz/przyklad](https://imprezograf.pl/pokaz/przyklad)

Od pierwszego commita 30 października 2026 do prawdziwych płatności (BLIK i karta) 3 grudnia 2026.

> **Kod źródłowy jest prywatny.** To repozytorium opisuje projekt: co robi, jak jest zbudowany i jak pracuję. Kod, testy i architekturę chętnie pokażę na rozmowie.
>
> English version: [README.md](README.md)

<p align="center">
  <img src="screenshots/home.png" alt="Strona główna Imprezografu" width="100%">
</p>

## Moja rola

Samodzielnie prowadzę cały projekt: produkt, wygląd, decyzje techniczne, płatności, wdrożenia i wymagania prawne (RODO, prawa konsumenta, regulamin, zgłoszenia treści z DSA).

Kod piszą agenci AI (Claude Code i OpenAI Codex) według moich specyfikacji. Moje zadanie to dopilnować, żeby to, co powstaje, było poprawne, bezpieczne i przetestowane: rozpisuję zadania i zasady projektu, przeglądam zmiany, decyduję, co i kiedy trafia na produkcję, i testuję na prawdziwych telefonach. Zmiany w bazie, płatnościach i wysyłaniu plików przechodzą przed scaleniem przegląd drugiego, niezależnego agenta.

## W liczbach (21 grudnia 2026)

- 5 tygodni od pierwszego commita do płatności na żywo, 323 scalone pull requesty
- ok. 46 tys. linii TypeScript / React, 19 funkcji serwerowych (ok. 9,5 tys. linii), 113 migracji PostgreSQL
- 590 testów jednostkowych, 416 scenariuszy w przeglądarce (Chromium i WebKit), 99 plików testów bazy
- test obciążenia: dwie sale po 150 gości wchodzących w ciągu minuty, 1200 zdjęć, nic nie zginęło; album otwierał się w 0,35 s (mediana), a zdjęcie trafiało na pokaz po ok. 6 s, na darmowym planie Supabase

## Najciekawsze rozwiązania

1. **O limitach, płatnościach i dostępie decyduje serwer** (RLS na każdej tabeli, funkcje Edge), nigdy przeglądarka.
2. **Wysyłanie bez zasięgu:** zdjęcia czekają w telefonie i wysyłają się same, bez duplikatów.
3. **Prywatność:** lokalizacja GPS usuwana ze zdjęć przed wysłaniem, oryginały tylko dla organizatora.
4. **Szczyt imprezy:** paczki potwierdzeń, krótkie limity czasu w bazie, ograniczona liczba miejsc zapisu i rzadsze odświeżanie przy dużym ruchu.
5. **Płatności do sprawdzenia:** Stripe z webhookiem i zadaniem rozliczającym co 5 minut, stała ewidencja sprzedaży.
6. **Bezpieczne wdrożenia PWA:** naprawa pustej strony po wdrożeniu i test, który symuluje wdrożenie w trakcie wizyty.
7. **Monitoring bez płatnych narzędzi:** co godzinę sztuczny gość przechodzi całą drogę na produkcji, do tego sprawdzenia usług i zaszyfrowana kopia bazy.
8. **Przełączniki funkcji w bazie** zamiast osobnego środowiska testowego.

Szczegóły, schemat architektury i zrzuty ekranów: [README.md](README.md).

## Technologie

TypeScript · React · Vite · Tailwind CSS · PWA · Supabase (PostgreSQL, RLS, Auth, Edge Functions, pg_cron) · Cloudflare Pages, R2, Workers · Stripe · Resend · Playwright · Vitest · pgTAP · GitHub Actions

## O mnie

**Michał Bursztyn**, student informatyki technicznej na Politechnice Wrocławskiej. [LinkedIn](https://www.linkedin.com/in/michal-bursztyn/) · [Magazyn PRO](https://github.com/michalbursztyn/magazynpro)

© 2026 Michał Bursztyn. Wszelkie prawa zastrzeżone. Zob. [LICENSE](LICENSE).
