# MoskitoMobil (Cloudflare Pages + Functions + D1)

Dynamiczna wersja landing page:
- **Opinie**: klienci mogą dodawać opinie (publikacja po akceptacji).
- **Umów pomiar**: formularz zapisuje zgłoszenia w **D1 (DB)**.
- **Panel admina**: `/admin` (domyślnie login **123**, hasło **123**; można nadpisać ENV).
- **Functions** w katalogu `functions/` — gotowe pod **Cloudflare Pages**.

## Szybki start (Cloudflare Pages)
1. **Utwórz D1** w Cloudflare → *Create Database* → np. `moskito_db`.
2. W projekcie Pages → **Settings → Functions → D1 bindings** → dodaj `Binding name: DB`, wybierz bazę z pkt 1.
3. (Opcjonalnie) **Environment variables**: 
   - `ADMIN_USER` i `ADMIN_PASS` (domyślnie obie `123`).
4. Deploy projektu (build: brak, output dir: `/`).  
   Tabele tworzą się **automatycznie** przy pierwszym wywołaniu API.

## Endpointy
- `GET  /api/reviews` — publiczne, tylko zatwierdzone.
- `POST /api/reviews` — publiczne dodanie (wymaga: `name`, `rating`, `content`).
- `GET  /api/reviews/all` — **admin**, wszystkie.
- `POST /api/reviews/:id/approve` — **admin**, `{approved:true|false}`.
- `DELETE /api/reviews/:id/delete` — **admin**.
- `POST /api/appointments` — publiczne zapisanie zgłoszenia z formularza.
- `GET  /api/appointments` — **admin**.
- `DELETE /api/appointments/:id/delete` — **admin**.
- `POST /api/login` / `POST /api/logout` / `GET /api/me` — auth cookie.

## Uwaga dot. bezpieczeństwa
Ta wersja używa **prostej** autoryzacji na ciasteczku (demo). Przed produkcją ustaw własne `ADMIN_USER`/`ADMIN_PASS`. W realnym wdrożeniu rozważ podpisywanie ciasteczek lub JWT.

## Lokalnie
Możesz serwować pliki statycznie, ale API będzie dostępne dopiero po uruchomieniu przez `wrangler pages dev` lub w środowisku Pages.
