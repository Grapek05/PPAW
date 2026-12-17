# Stan po laboratorium 8

Referencyjny stan projektu TaskBoard po zakończeniu części głównej laboratorium 8. Zadania z sekcji „Dla chętnych” nie są tu uwzględnione.

Ten katalog jest jednocześnie katalogiem `starter/` laboratorium 9.

## Co zmieniło się względem laboratorium 7

| Element | Zmiana |
|---|---|
| `pyproject.toml`, `uv.lock` | `argon2-cffi` 25.1.0 (z zależnościami `argon2-cffi-bindings`, `cffi`, `pycparser`). Pozostałe wersje bez zmian |
| `app/models.py` | `User.password_hash` (`NULL` dla kont bez hasła), model `UserSession` (tabela `sessions`) |
| `migrations/versions/38d9d83ec2ba_...` | tabela `sessions`, kolumna `users.password_hash` |
| `app/security.py` | `hash_password`, `verify_password` (Argon2id), `new_session_token`, `SESSION_COOKIE` (nowy) |
| `app/schemas.py` | `Password` (15-128 znaków), `UserRegister`, `LoginRequest` |
| `app/errors.py` | `UnauthorizedError` -> 401 Problem Details |
| `app/services.py` | `AuthService`: `register`, `login`, `logout`, `user_for_token` |
| `app/dependencies.py` | `AuthServiceDep`, `get_current_user`, `CurrentUserDep` |
| `app/routers/auth.py` | `POST /auth/register`, `POST /auth/login`, `GET /auth/me`, `POST /auth/logout` (nowy) |
| `app/main.py` | router `auth`, `dependencies=[Depends(get_current_user)]` dla `users`, `projects`, `tasks`, 401 w `responses` |
| `app/config.py`, `.env.example` | `session_cookie_secure`, domyślnie `true` |
| `check-api.sh` | cookie jar, rejestracja i logowanie konta testowego, 12 nowych sprawdzeń (50 łącznie) |
| `frontend/js/api.js` | `fetchCurrentUser` (401 -> `null`), `register`, `login`, `logout` |
| `frontend/js/LoginForm.js` | formularz logowania i rejestracji, zdarzenie `logged-in` (nowy, 60 linii) |
| `frontend/js/App.js` | `user`, `checkingSession`, `start()`, `handleError` (401 -> przeładowanie), `onLoggedIn`, `logout`, nagłówek z nazwą użytkownika |
| `frontend/styles.css` | `.user-bar`, `.layout-single`, `.link-button`, flex w `.app-header` |

`app/seed.py` bez zmian: użytkownicy startowi nie mają hasła i nie mogą się zalogować.

## Zweryfikowane zachowanie

Środowisko: osobny kontener `postgres:18`, migracja i seed z laboratorium 6, nowa migracja, serwer `uvicorn`. Interfejs w Chromium 159 i Firefox 159 przez Playwright.

| Sprawdzenie | Wynik |
|---|---|
| `check-api.sh` | 50 zgodnych, 0 niezgodnych |
| `alembic upgrade head`, `downgrade -1`, `upgrade head` | bez błędów |
| rejestracja | 201, w bazie `$argon2id$v=19$m=65536,t=3,p=4$...`. Duplikat 409, hasło 7 znaków 422, `jan@localhost` 422 |
| logowanie | `set-cookie: taskboard_session=...; HttpOnly; Path=/; SameSite=lax; Secure`, nowy wiersz w `sessions` przy każdym logowaniu |
| zły e-mail, złe hasło | 401, ten sam komunikat „Nieprawidłowy e-mail lub hasło” |
| bez cookie | `/projects`, `/tasks`, `/users`, `/auth/me` 401. `POST /tasks` z poprawnym JSON bez cookie: 401, nie 422 |
| wylogowanie | 204, `Max-Age=0`, wiersz sesji usunięty, kopia starego tokenu: 401 |
| interfejs | start: `GET /auth/me` 401 i formularz. Rejestracja z krótkim hasłem: komunikat 422. Po rejestracji lista zadań i imię w nagłówku. Odświeżenie: nadal zalogowany. Wylogowanie: formularz, brak cookie. Złe hasło: komunikat 401 |
| atrybuty cookie w przeglądarce | `HttpOnly`, `Secure`, `SameSite=Lax`, `document.cookie` zwraca `''` |
| usunięcie cookie w trakcie pracy | kolejna akcja: 401, przeładowanie, formularz logowania |
| konsola | informacja o wersji deweloperskiej Vue, odpowiedzi 401/422 z celowych prób. Brak `[Vue warn]` |

`Secure` na `http://127.0.0.1`: cookie przyjmowane i odsyłane przez curl 8.7, Chromium 159 i Firefox 159. Safari nie stosuje wyjątku dla `localhost`, stąd wyłącznik `TASKBOARD_SESSION_COOKIE_SECURE`.

Instrukcja sprawdzona krok po kroku: bloki kodu z `instructions.md` zastosowane kolejno do kopii `starter/` na świeżej bazie (migracja i seed z laboratorium 6), kroki samodzielne 6 i 8 napisane według specyfikacji. Wynik różni się od tego katalogu tylko README i kolejnością funkcji w `api.js`. Wygenerowana migracja ma identyczne `upgrade()`. Wyniki pośrednie zgodne z instrukcją: `\d sessions`, 47 zgodnych po kroku 5, 50 po kroku 6.

Zadania „Dla chętnych”, sprawdzone na kopii:

| Zadanie | Wynik |
|---|---|
| 1. wygasanie sesji | migracja `expires_at` po `DELETE FROM sessions`, `Max-Age=60` przy `TASKBOARD_SESSION_TTL_MINUTES=1`, po 62 s: 401 |
| 2. wyloguj wszędzie | dwie sesje, `POST /auth/logout-all` 204, druga sesja: 401 |
| 3. rehash | `PasswordHasher(time_cost=4)`: hash zmienia się z `t=3` na `t=4` przy logowaniu |
| 5. `timeit` | SHA-256: 222 ns, Argon2id: 22,4 ms (Apple M, jeden rdzeń), stosunek około 100 000 |

`ruff check --select E,F,I --line-length 130 app` bez uwag.

## Wersje użyte przy weryfikacji

| Komponent | Wersja |
|---|---|
| Python | 3.14.10 |
| FastAPI | 0.141.1 |
| Starlette | 1.6.0 |
| Pydantic | 2.13.5 |
| SQLAlchemy | 2.1.9 |
| argon2-cffi | 25.1.0 |
| email-validator | 2.3.0 |
| PostgreSQL (obraz `postgres:18`) | 18.7 |
| Vue | 3.5.46 |
| Chromium, Firefox (Playwright) | 159 |

## Uwagi dla prowadzącego

**Argon2 bezpośrednio, nie `pwdlib`.** Samouczek FastAPI używa `pwdlib[argon2]` z `PasswordHash.recommended()`. To nakładka na `argon2-cffi` z tymi samymi parametrami. Bezpośrednie użycie pokazuje algorytm w kodzie i daje `check_needs_rehash` bez dodatkowej warstwy.

**Hasło 15 znaków.** NIST SP 800-63B rev. 4 wymaga co najmniej 15 znaków dla hasła używanego jako jedyny czynnik (8 przy MFA). Studenci mogą protestować: dobra okazja do pytania, dlaczego długość, a nie „znak specjalny”.

**Wyliczanie kont.** Logowanie nie zdradza, czy konto istnieje, ale rejestracja zwraca 409 dla zajętego e-maila. Pełna ochrona wymaga potwierdzenia e-mailem, co wykracza poza zakres. Nieznany e-mail przy logowaniu nie wykonuje Argon2, więc różnica czasu odpowiedzi też zdradza istnienie konta. Samouczek FastAPI weryfikuje wtedy hasło względem stałego, fikcyjnego hasha. Temat jest w materiałach wykładu.

**Tokeny jawnie w bazie.** Tabela `sessions` przechowuje token w postaci jawnej. Wyciek bazy daje aktywne sesje. Produkcyjne rozwiązania często przechowują hash tokenu (SHA-256 wystarcza, bo token ma 256 bitów losowości). Pominięte dla prostoty, wspomniane na wykładzie.

**Brak `WWW-Authenticate`.** RFC 9110 wymaga nagłówka `WWW-Authenticate` w odpowiedzi 401. Dla sesji w cookie nie ma zarejestrowanego schematu, a przeglądarka i tak go nie wykorzysta. Większość API opartych na cookie go pomija. Materiały wykładu opisują ten kompromis.

**`fastapi dev` po `uv add`.** Serwer uruchomiony przed `uv add argon2-cffi` trzeba zrestartować, jeżeli przeładowanie zgłasza `ModuleNotFoundError`.

**Laboratorium 9.** `CurrentUserDep` jest gotowe do użycia w serwisach autoryzacji. Studenci potrzebują dwóch kont: instrukcja każe założyć drugie w oknie prywatnym.

**Laboratorium 11.** `TestClient` łączy się z `http://testserver`. Klient HTTPX nie wyśle cookie `Secure` na taki adres. Testy ustawią `TASKBOARD_SESSION_COOKIE_SECURE=false` albo `base_url="https://testserver"`.
