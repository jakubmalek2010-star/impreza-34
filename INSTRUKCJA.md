# Aplikacja 3/4 – instrukcja

Aplikacja działa bez Claude. Otwierasz ją jak zwykłą aplikację z ikonką na telefonie i działa też bez internetu.

Są dwa tryby:

- **Tylko na tym telefonie.** Działa od razu, bez kont i logowania. Dane są tylko na tym urządzeniu.
- **Wspólna lista.** Ty i Dominik widzicie to samo i logujecie się e-mailem i hasłem. Wymaga jednorazowej konfiguracji darmowego Firebase (krok 2, ok. 15 minut).

---

## 1. Wrzuć aplikację do internetu (za darmo)

1. Rozpakuj ZIP. Powinien powstać folder z plikiem `index.html` i resztą plików.
2. Wejdź na **https://app.netlify.com/drop** i załóż darmowe konto. Możesz zalogować się kontem Google.
3. Przeciągnij **cały folder** na stronę.
4. Dostaniesz adres w stylu `https://nazwa-123.netlify.app`. W **Site configuration → Change site name** możesz go zmienić, np. na `impreza34`.

### Ikonka na telefonie

- **iPhone (Safari):** otwórz adres, kliknij Udostępnij, potem „Do ekranu początkowego”.
- **Android (Chrome):** otwórz adres, kliknij ⋮, potem „Dodaj do ekranu głównego” albo „Zainstaluj aplikację”.

Pierwsze otwarcie musi być z internetem. Potem aplikacja otwiera się też bez niego.

W tym momencie aplikacja już działa w trybie „tylko na tym telefonie”.

---

## 2. Wspólna lista dla Ciebie i Dominika (Firebase)

1. Wejdź na **https://console.firebase.google.com**, kliknij **Utwórz projekt** i nadaj mu nazwę, np. `impreza34`. Google Analytics możesz wyłączyć.
2. **Logowanie:** wybierz Build, potem Authentication, potem Get started. W zakładce **Sign-in method** włącz **Email/Password**.
3. **Konta:** w zakładce **Users** kliknij **Add user** i dodaj e-mail i hasło dla siebie, a potem dla Dominika.
4. **Baza:** wybierz Build, potem **Firestore Database**, potem Create database. Region ustaw na **europe-central2 (Warszawa)** i zaznacz **production mode**.
5. **Reguły:** w Firestore otwórz zakładkę **Rules**, wklej poniższy tekst ze swoimi e-mailami i kliknij **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null
        && request.auth.token.email in ['twoj@mail.pl', 'dominik@mail.pl'];
    }
  }
}
```

   Dzięki temu listę z numerami rodziców widzicie tylko wy dwaj. Dopisujesz kogoś, dodając jego e-mail tutaj i w kroku 3.

6. **Domena:** wybierz Authentication, potem Settings, potem **Authorized domains**, potem Add domain. Wpisz swój adres z Netlify, np. `impreza34.netlify.app`.
7. **Konfiguracja:** kliknij ⚙️ (Project settings), w sekcji **Your apps** kliknij ikonę `</>` (Web) i zarejestruj aplikację. Skopiuj fragment `const firebaseConfig = { … }`.
8. W aplikacji wejdź w **Ustawienia**, wklej fragment w pole „Konfiguracja Firebase” i kliknij **Włącz wspólną listę**. Pojawi się logowanie, wtedy wpisz e-mail i hasło.

**Żeby Dominik nie musiał nic wklejać:** w pliku `index.html` znajdź linię `const FIREBASE_CONFIG=null;`. Zamień `null` na obiekt z kroku 7, czyli to, co jest w nawiasach `{ … }`. Potem jeszcze raz przeciągnij folder na Netlify (Deploys → przeciągnij folder). Od tej pory każdy, kto otworzy adres, od razu zobaczy logowanie.

Klucz `apiKey` z Firebase nie jest tajny. Listę chronią reguły z kroku 5.

---

## Dane ze starej aplikacji w Claude

W Ustawieniach kliknij **Wczytaj kopię** i wybierz plik `kopia-z-claude.json`. Wczyta ustawienia imprezy i 2 zadania. Lista gości w starej aplikacji była pusta.

Jeśli najpierw używasz trybu „tylko na tym telefonie”, a potem włączysz wspólną listę, zrób tak: **Pobierz kopię**, włącz wspólną listę, a potem **Wczytaj kopię**.

## Jak działa bez internetu

- **Wspólna lista:** zmiany zapisują się w telefonie, a na górze widać pasek „Brak internetu”. Po powrocie internetu zmiany wysyłają się same.
- **Pierwsze logowanie na nowym telefonie** wymaga internetu. Potem aplikacja pamięta logowanie.
- Import plików Excel (.xlsx) działa offline tylko wtedy, gdy był już raz użyty z internetem. Wklejanie tekstu działa zawsze.
- Nie ma odczytu zdjęć zgód. Ta funkcja działała tylko dzięki Claude.
