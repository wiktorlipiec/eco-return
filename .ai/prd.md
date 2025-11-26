# Dokument wymagań produktu (PRD) - EcoReturn

## 1. Przegląd produktu

EcoReturn to aplikacja webowa, mająca na celu wsparcie konsumentów w procesie zwrotu opakowań kaucjowanych (butelek plastikowych, szklanych, kartonów po napojach). W obliczu wprowadzenia systemu kaucyjnego w Polsce, aplikacja rozwiązuje problem zarządzania, segregacji i odnajdywania punktów zwrotu.

Produkt w fazie MVP (Minimum Viable Product) skupia się na modelu opartym na zaufaniu (trust-based), gdzie użytkownik sam rejestruje swoje opakowania i oznacza je jako zwrócone, budując nawyk recyklingu bez konieczności technicznej integracji z systemami sklepowymi.

Kluczowe filary technologiczne to Astro.js (frontend), Supabase (backend/baza danych/auth) oraz OpenAI (analiza obrazu).

## 2. Problem użytkownika

Wraz z rosnącą świadomością ekologiczną i nowymi regulacjami prawnymi, konsumenci napotykają następujące trudności:
1. Brak wiedzy, które opakowania podlegają kaucji, a które nie.
2. Trudność w śledzeniu liczby zgromadzonych opakowań w domu ("czy już czas iść do automatu?").
3. Rozproszona informacja o lokalizacji punktów odbioru (który sklep przyjmuje jakie butelki).
4. Brak gratyfikacji (nawet wirtualnej) za proekologiczne zachowania, co obniża motywację.

EcoReturn adresuje te problemy poprzez cyfrowy rejestr opakowań, wsparcie AI w identyfikacji oraz bazę punktów zwrotu.

## 3. Wymagania funkcjonalne

### 3.1 Uwierzytelnianie i Użytkownicy
- Rejestracja i logowanie za pomocą adresu Email i Hasła (Supabase Auth).
- Mechanizm RLS (Row Level Security) zapewniający, że użytkownik ma dostęp tylko do własnych danych.
- Możliwość usunięcia konta wraz ze wszystkimi danymi (zgodność z RODO).

### 3.2 Skanowanie i Identyfikacja AI
- Przesyłanie zdjęcia (z aparatu lub galerii) do analizy.
- Wykorzystanie modelu GPT-4o-mini do klasyfikacji typu opakowania.
- Przetwarzanie obrazu odbywa się bez jego trwałego zapisu w bazie danych (tylko wynik tekstowy).
- Limit zapytań do AI: miękki limit 5 zapytań na dobę na użytkownika.
- Obsługa błędów: czytelne komunikaty dla użytkownika w przypadku niepowodzenia analizy.

### 3.3 Zarządzanie Opakowaniami (CRUD)
- Ręczne dodawanie opakowania (formularz) jako alternatywa dla AI.
- Edycja danych opakowania (typ, nazwa).
- Usuwanie wpisów.
- Przeglądanie listy opakowań z podziałem na statusy.
- Model danych opakowania zawiera: Typ, Nazwę (opcjonalna), Datę dodania, Status.

### 3.4 System Statusów
- Dostępne statusy: Pending (Oczekuje), Returned (Zwrócone), Rejected (Niekwalifikowane).
- Zmiana statusu na "Returned" automatycznie ustawia datę zwrotu.

### 3.5 Punkty Zwrotu
- Przeglądanie listy punktów zwrotu pobieranej ze statycznego pliku JSON.
- Pola punktu: Sieć (np. Biedronka), Miasto, Adres.
- Filtrowanie listy po nazwie miasta i nazwie sieci.

### 3.6 Dashboard i Statystyki
- Widok główny z listą ostatnich opakowań.
- Prosty licznik sumaryczny zwróconych opakowań.

### 3.7 Onboarding
- Ekran powitalny wyświetlany przy pierwszym uruchomieniu (dla niezalogowanych) z instrukcją w 3 krokach.

## 4. Granice produktu

### W zakres MVP wchodzi:
- System kont użytkowników (email/hasło).
- Skanowanie AI (z limitem dziennym).
- CRUD opakowań.
- Statyczna lista punktów zwrotu z filtrowaniem.
- Proste statystyki liczbowe.

### Poza zakresem MVP (Out of Scope):
- Geolokalizacja, mapy Google/Apple i nawigacja do punktów.
- Integracja z systemami kasowymi sklepów.
- Wypłaty pieniężne lub wirtualny portfel.
- System ocen i komentarzy dla punktów zwrotu.
- Funkcje społecznościowe (rankingi, znajomi).
- Role administratora w panelu aplikacji (zarządzanie z poziomu bazy danych).
- Wielojęzyczność.

## 5. Historyjki użytkowników

### Sekcja: Onboarding i Uwierzytelnianie

#### US-001: Wyświetlenie ekranu powitalnego
_Jako nowy użytkownik, chcę zobaczyć krótki przewodnik po aplikacji, aby zrozumieć jej główne funkcje._
- Kryteria akceptacji:
  1. Użytkownik wchodzący na stronę główną bez aktywnej sesji widzi ekran powitalny.
  2. Ekran zawiera 3 punkty instrukcji (Zeskanuj, Zbieraj, Zwróć).
  3. Dostępny jest przycisk "Rozpocznij", który kieruje do ekranu logowania/rejestracji.

#### US-002: Rejestracja konta
_Jako nowy użytkownik, chcę utworzyć konto za pomocą emaila i hasła, aby móc zapisywać swoje postępy._
- Kryteria akceptacji:
  1. Formularz rejestracji wymaga podania poprawnego adresu email i hasła.
  2. Po udanej rejestracji użytkownik jest automatycznie logowany lub proszony o potwierdzenie emaila (zależnie od konfigu Supabase, w MVP dopuszczalne auto-logowanie).
  3. W przypadku błędu (np. zajęty email) wyświetlany jest komunikat typu Toast.

#### US-003: Logowanie do aplikacji
_Jako powracający użytkownik, chcę zalogować się na swoje konto, aby uzyskać dostęp do zapisanych opakowań._
- Kryteria akceptacji:
  1. Użytkownik może zalogować się poprawnym emailem i hasłem.
  2. Błędne dane logowania skutkują wyświetleniem komunikatu błędu.
  3. Po zalogowaniu użytkownik jest przekierowany na Dashboard.

#### US-004: Wylogowanie
_Jako zalogowany użytkownik, chcę mieć możliwość wylogowania się, aby chronić swoje dane na współdzielonym urządzeniu._
- Kryteria akceptacji:
  1. W ustawieniach/profilu dostępny jest przycisk "Wyloguj".
  2. Kliknięcie powoduje zamknięcie sesji i przekierowanie na ekran powitalny/logowania.

#### US-005: Usunięcie konta (GDPR)
_Jako użytkownik dbający o prywatność, chcę móc trwale usunąć swoje konto i dane z systemu._
- Kryteria akceptacji:
  1. W ustawieniach dostępny jest przycisk "Usuń konto".
  2. System wymaga potwierdzenia decyzji (np. dodatkowy modal).
  3. Po potwierdzeniu, rekord użytkownika i wszystkie powiązane rekordy w tabeli `packages` są usuwane z bazy.

### Sekcja: Skanowanie i AI

#### US-006: Skanowanie opakowania przez AI
_Jako użytkownik, chcę zrobić zdjęcie butelki, aby system automatycznie rozpoznał jej typ._
- Kryteria akceptacji:
  1. Użytkownik może wybrać zdjęcie z galerii lub zrobić nowe aparatem.
  2. Zdjęcie jest wysyłane do API (pośrednik Astro -> OpenAI).
  3. System zwraca zidentyfikowany typ (np. butelka PET) i sugerowaną nazwę.
  4. Użytkownik widzi formularz wstępnie wypełniony danymi z AI, który może edytować przed zapisaniem.

#### US-007: Limit zapytań AI
_Jako właściciel produktu (system), chcę ograniczyć liczbę zapytań do AI na użytkownika, aby kontrolować koszty API._
- Kryteria akceptacji:
  1. Jeśli użytkownik przekroczy 5 zapytań w ciągu doby, funkcja skanowania zostaje zablokowana.
  2. Wyświetlany jest komunikat informujący o wyczerpaniu limitu i zachęta do ręcznego dodania.

#### US-008: Obsługa błędu rozpoznawania
_Jako użytkownik, chcę wiedzieć, jeśli AI nie rozpoznało przedmiotu, aby móc wprowadzić dane ręcznie._
- Kryteria akceptacji:
  1. Jeśli odpowiedź AI jest niejednoznaczna lub wystąpi błąd sieci, wyświetlany jest komunikat "Nie udało się rozpoznać opakowania".
  2. Użytkownik jest przekierowany do pustego formularza ręcznego dodawania.

### Sekcja: Zarządzanie Opakowaniami (CRUD)

#### US-009: Ręczne dodawanie opakowania
_Jako użytkownik, chcę ręcznie dodać opakowanie do listy, jeśli nie chcę korzystać ze skanera._
- Kryteria akceptacji:
  1. Formularz pozwala wybrać typ (dropdown: butelka, karton, puszka itp.).
  2. Formularz pozwala wpisać opcjonalną nazwę.
  3. Po zatwierdzeniu nowe opakowanie pojawia się na liście ze statusem "Pending".

#### US-010: Przeglądanie listy opakowań
_Jako użytkownik, chcę widzieć listę moich zarejestrowanych opakowań, aby wiedzieć co mam do zwrotu._
- Kryteria akceptacji:
  1. Lista wyświetla nazwę, typ i aktualny status każdego opakowania.
  2. Domyślne sortowanie: od najnowszych.
  3. Użytkownik widzi tylko swoje opakowania (weryfikacja RLS).

#### US-011: Zmiana statusu na "Zwrócone"
_Jako użytkownik, chcę oznaczyć opakowanie jako zwrócone, aby zaktualizować mój stan posiadania._
- Kryteria akceptacji:
  1. Przy każdym opakowaniu o statusie "Pending" dostępna jest akcja "Zwróć".
  2. Zmiana statusu aktualizuje pole `status` na `returned` oraz ustawia bieżącą datę zwrotu w bazie danych.
  3. Licznik zwróconych opakowań na Dashboardzie zwiększa się.

#### US-012: Edycja i usuwanie wpisu
_Jako użytkownik, chcę poprawić błędny wpis lub go usunąć, aby utrzymać porządek w liście._
- Kryteria akceptacji:
  1. Użytkownik może edytować nazwę i typ istniejącego opakowania.
  2. Użytkownik może trwale usunąć wpis z listy.
  3. Usunięcie jest natychmiastowe i nieodwracalne (wymagane potwierdzenie w UI).

### Sekcja: Punkty Zwrotu

#### US-013: Wyszukiwanie punktu zwrotu
_Jako użytkownik, chcę znaleźć sklep przyjmujący zwroty w moim mieście, aby wiedzieć gdzie się udać._
- Kryteria akceptacji:
  1. Dostępna jest lista punktów pobierana z pliku JSON.
  2. Użytkownik może wpisać nazwę miasta w pole wyszukiwania/filtrowania.
  3. Lista dynamicznie zawęża się do wyników pasujących do kryteriów.
  4. Jeśli brak wyników, wyświetlany jest komunikat "Brak punktów w tej lokalizacji".

## 6. Metryki sukcesu

Poniższe metryki posłużą do oceny powodzenia wdrożenia wersji MVP:

1. Skuteczność Onboardingu:
   - Przynajmniej 80% użytkowników, którzy założyli konto, poprawnie zarejestruje (ręcznie lub przez AI) co najmniej jedno opakowanie w ciągu pierwszych 24h.

2. Adopcja AI:
   - 60% wszystkich dodanych opakowań w systemie pochodzi z procesu skanowania AI (a nie ręcznego wprowadzania).

3. Niezawodność Techniczna (Jakość):
   - 90% testów E2E (Playwright) dla scenariuszy CRUD przechodzi poprawnie w środowisku CI/CD.
   - Czas odpowiedzi API skanowania (wliczając OpenAI) nie przekracza średnio 5 sekund.

4. Użyteczność:
   - Średni czas potrzebny na zmianę statusu opakowania z "Pending" na "Returned" przez użytkownika jest mniejszy niż 5 sekund (mierzone w testach użyteczności lub analityce zdarzeń).