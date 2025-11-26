# Aplikacja – EcoReturn ♻️

### Główny problem
Wraz z wprowadzeniem w Polsce systemu kaucyjnego oraz rosnącą świadomością ekologiczną, konsumenci chcą łatwiej zwracać opakowania (np. butelki plastikowe, kartony po napojach, pudełka po lunch boxach).  
Obecnie proces jest nieintuicyjny i rozproszony — trudno znaleźć najbliższy punkt zwrotu i śledzić swoje oddane opakowania.  
**EcoReturn** ułatwia ten proces, pozwalając użytkownikom rejestrować swoje opakowania, wyszukiwać punkty zwrotu oraz korzystać z pomocy AI przy klasyfikacji i ocenie stanu opakowań.

---

### Najmniejszy zestaw funkcjonalności
- System kont użytkowników (Supabase Auth) umożliwiający logowanie i powiązanie użytkownika z jego zwrotami  
- Zarządzanie opakowaniami (CRUD) – dodawanie, przeglądanie, edytowanie i usuwanie wpisów dotyczących opakowań  
- Lista punktów zwrotu – statyczna lub dynamiczna lista punktów odbioru  
- Panel użytkownika – przegląd własnych opakowań i statusów zwrotu  
- Integracja z AI – analiza zdjęcia lub opisu, aby określić typ opakowania (np. butelka PET, karton, pudełko po jedzeniu)  
- Prosty system statusów (np. „oczekuje na zwrot”, „zwrócone”, „niekwalifikowane”)

---

### Co NIE wchodzi w zakres MVP
- Geolokalizacja i mapy punktów zwrotu  
- Wypłaty lub rzeczywiste rozliczanie kaucji  
- System ocen i komentarzy dla punktów zwrotu  
- Zaawansowane zarządzanie użytkownikami (np. rola administratora)  
- Funkcje społecznościowe lub gamifikacja (rankingi, punkty, nagrody)

---

### Kryteria sukcesu
- 80% użytkowników poprawnie zarejestruje i opisze co najmniej jedno opakowanie  
- 60% użytkowników skorzysta z funkcji AI do klasyfikacji opakowania  
- 90% operacji CRUD (dodanie, edycja, usunięcie, odczyt) przebiegnie poprawnie w testach e2e  
- System CI/CD poprawnie buduje i testuje aplikację przed wdrożeniem