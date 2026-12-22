---
project: "PartyQuiz"
context_type: greenfield
product_type: web-app
target_scale:
  users: small
created: 2026-12-17
updated: 2026-12-17
timeline_budget:
  mvp_weeks: 3
  hard_deadline: 2027-01-10
  after_hours_only: true
checkpoint:
  current_phase: 8
  phases_completed: [1, 2, 3, 4, 5, 6, 7]
  gray_areas_resolved:
    - topic: "przewaga nad Kahoot"
      decision: "klimat imprezy: luźne, zabawne zasady (docelowo przeszkadzajki), nie edukacyjny/szkolny charakter"
    - topic: "primary persona scope"
      decision: "autor i organizator quizów dla własnej paczki znajomych (użytkownik sam)"
    - topic: "access model"
      decision: "autor loguje się kontem; gracze dołączają kodem pokoju bez konta; płaski model ról (każdy zalogowany jest autorem i widzi tylko swoje quizy)"
    - topic: "tożsamość gracza"
      decision: "gracz bez konta: kod pokoju + pseudonim"
    - topic: "tryb gry"
      decision: "na żywo (jednoczesna rozgrywka, host ręcznie przechodzi do kolejnego pytania)"
    - topic: "scope down MVP"
      decision: "wycięte z v1: podgląd odpowiedzi graczy u prowadzącego i osobny ekran oczekiwania u gracza; zostaje ręczne przejście do kolejnego pytania"
  frs_drafted: 13
  quality_check_status: accepted
---

# Shape notes: PartyQuiz

Seed idea (verbatim): PartyQuiz: webowa gra quizowa. Autor tworzy quizy, a znajomi grają kodem pokoju. Jeden typ pytania: jednokrotnego wyboru. Punktacja z bonusem za szybkość, ranking. Do ustalenia: tryb na żywo czy asynchroniczny, oraz czy wdrożenie jest wymagane. Poza MVP: prawda/fałsz, unblur, pytania otwarte, AI, przeszkadzajki.

## Vision & Problem Statement

Paczka znajomych na imprezie chce wspólnej rozrywki, ale istniejące gry quizowe mają gotowe, generyczne pytania. Brakuje gier, w których sam tworzysz bazę pytań pod zainteresowania swojej grupy i jej inside jokes.

Wyróżnik: klimat imprezy. Luźne, zabawne zasady (docelowo mechaniki przeszkadzania przeciwnikom), a nie edukacyjny czy szkolny charakter znany z Kahoota.

Koszt dziś: (nie podano) — do doprecyzowania, czego używa paczka obecnie.

## User & Persona

Główna persona: autor i organizator quizów dla własnej paczki znajomych (autor projektu jako pierwszy użytkownik). Sięga po aplikację przed imprezą, żeby ułożyć pytania pod swoją grupę, a podczas imprezy prowadzi grę, w której biorą udział znajomi.

## Success Criteria

### Primary
- Pełna rozgrywka na żywo działa end-to-end: prowadzący loguje się, tworzy quiz z pytaniami jednokrotnego wyboru, uruchamia grę i odbiera kod pokoju; gracze dołączają kodem i pseudonimem, odpowiadają na kolejne pytania, a po ostatnim wszyscy widzą końcowy ranking.

### Secondary
- Rozpoznawanie stopniowo odsłanianych zdjęć (unblur) — poza zakresem MVP.

### Guardrails
- Wszyscy gracze widzą to samo pytanie w tym samym czasie; żaden gracz nie widzi poprawnej odpowiedzi przed końcem rundy.
- Punktacja jest uczciwa: bonus za szybkość liczony tak samo dla wszystkich graczy.

## MVP flow (draft, tryb na żywo)

Prowadzący:
1. Loguje się.
2. Tworzy quiz i dodaje pytania (jednokrotnego wyboru).
3. Tworzy rozgrywkę z quizu i otrzymuje kod pokoju.
4. Widzi listę dołączających graczy.
5. Gdy wszyscy dołączą, rozpoczyna grę.
6. Widzi aktualne pytanie na osobnym ekranie prowadzącego.
7. Po zebraniu odpowiedzi kończy rundę i ujawnia poprawną odpowiedź.
8. Ręcznie przechodzi do kolejnego pytania.
9. Po ostatnim pytaniu wyświetla końcowy ranking.

Gracz:
1. Dołącza kodem pokoju i pseudonimem (bez konta).
2. Trafia do poczekalni i czeka na start.
3. Po starcie przechodzi do ekranu pytania i wybiera jedną odpowiedź.
4. Po zakończeniu rundy widzi poprawną odpowiedź (ranking dopiero na końcu gry).
5. Przechodzi do kolejnego pytania, gdy prowadzący je uruchomi.
6. Po zakończeniu gry widzi końcowy ranking.

Wycięte z v1 (scope down): podgląd odpowiedzi graczy u prowadzącego, osobny ekran oczekiwania u gracza.

## User Stories

### US-01: Prowadzący przeprowadza rundę quizu ze znajomymi

- **Given** prowadzący ma quiz z co najmniej jednym pytaniem i utworzoną rozgrywkę z kodem pokoju, a gracze dołączyli kodem i pseudonimem
- **When** prowadzący rozpoczyna grę, gracze wybierają odpowiedzi, a prowadzący kończy rundę
- **Then** wszyscy widzą poprawną odpowiedź, a po ostatnim pytaniu końcowy ranking

## Functional Requirements

### Quizy (autor)
- FR-001: Autor może się zalogować. Priority: must-have
  > Socrates: Rozważono, że konto to koszt. Rozstrzygnięcie: zostaje; kontrola dostępu i prywatność quizów.
- FR-002: Autor może tworzyć, przeglądać, edytować i usuwać swoje quizy. Priority: must-have
  > Socrates: Rozważono okrojenie CRUD. Rozstrzygnięcie: zostaje pełny CRUD jako wymóg sensownego zarządzania danymi.
- FR-003: Autor może dodawać do quizu pytania jednokrotnego wyboru i edytować je. Priority: must-have
  > Socrates: Brak kontrargumentu; zostaje jak jest.
- FR-004: Autor może utworzyć rozgrywkę z quizu i otrzymać kod pokoju. Priority: must-have
  > Socrates: Brak kontrargumentu; zostaje jak jest.

### Prowadzenie gry
- FR-005: Prowadzący widzi listę graczy dołączających do poczekalni. Priority: must-have
  > Socrates: Rozważono, że lista na bieżąco to dodatkowa synchronizacja. Rozstrzygnięcie: zostaje; prowadzący musi widzieć, kto jest, żeby nie zacząć za wcześnie.
- FR-006: Prowadzący może rozpocząć grę. Priority: must-have
  > Socrates: Brak kontrargumentu; zostaje jak jest.
- FR-007: Prowadzący widzi aktualne pytanie na ekranie prowadzącego. Priority: must-have
  > Socrates: Brak kontrargumentu; zostaje jak jest.
- FR-008: Prowadzący może zakończyć rundę i ujawnić poprawną odpowiedź. Priority: must-have
  > Socrates: Rozważono automatyczne ujawnianie, gdy wszyscy odpowiedzą (wymaga znajomości liczby graczy). Rozstrzygnięcie: w v1 zostaje ręczne kończenie rundy; automat później.
- FR-009: Prowadzący może ręcznie przejść do kolejnego pytania. Priority: must-have
  > Socrates: Brak kontrargumentu; zostaje jak jest.
- FR-010: Prowadzący i gracze widzą końcowy ranking po ostatnim pytaniu. Priority: must-have
  > Socrates: FR-010 powielał FR-014 (ten sam ranking). Rozstrzygnięcie: scalone w jeden FR.

### Gracz
- FR-011: Gracz może dołączyć do gry kodem pokoju i pseudonimem, bez konta. Priority: must-have
  > Socrates: Brak kontrargumentu; zostaje jak jest.
- FR-012: Gracz widzi aktualne pytanie i może wybrać jedną odpowiedź. Priority: must-have
  > Socrates: Rozważono niejasność co do zmiany odpowiedzi. Rozstrzygnięcie: pierwsza odpowiedź jest ostateczna, zmiana niemożliwa.
- FR-013: Gracz widzi poprawną odpowiedź po zakończeniu rundy. Priority: must-have
  > Socrates: Rozważono, że ranking po każdej rundzie to dodatkowa praca. Rozstrzygnięcie: po rundzie tylko poprawna odpowiedź; ranking na końcu.

## Non-Functional Requirements

Brak wymagań niefunkcjonalnych w MVP (decyzja autora).

## Business Logic

Za poprawną odpowiedź gracz zdobywa punkty z bonusem za szybkość odpowiedzi, a kolejność w rankingu wynika z sumy zdobytych punktów.

Szczegóły punktacji (liczba punktów za odpowiedź, zakres i sposób liczenia bonusu, remisy w rankingu) do ustalenia. Pierwsza odpowiedź gracza jest ostateczna. Gracz widzi poprawną odpowiedź po każdej rundzie, a ranking dopiero na końcu gry.

## Timeline acknowledgment

Okno do terminu 10 stycznia 2027 to około 3 tygodnie (`mvp_weeks: 3` to okno, nie estymata). Realny koszt MVP jest nieznany: implementacja w całości przez agenta AI (vibe coding), bez własnej estymaty autora. Tryb na żywo jest największym ryzykiem czasowym; awaryjnie możliwe przejście na tryb asynchroniczny.

## Non-Goals

Funkcjonalne:
- Pytania prawda/fałsz, pytania otwarte i unblur (zdjęcia stopniowo odsłaniane) — poza MVP; w MVP jest jeden typ pytania (jednokrotnego wyboru).
- Generowanie pytań przez AI — poza MVP.
- Mechaniki przeszkadzania przeciwnikom — poza MVP.
- Podgląd u prowadzącego, którzy gracze już odpowiedzieli — wycięte w ramach scope down.
- Osobny ekran oczekiwania u gracza po odpowiedzi — wycięte w ramach scope down.
- Automatyczne ujawnianie wyniku rundy, gdy wszyscy odpowiedzą — v1 ma ręczne kończenie rundy.
- Ranking po każdej rundzie — ranking pokazywany tylko na końcu gry.
- Zmiana odpowiedzi po jej wybraniu — pierwsza odpowiedź jest ostateczna.
- Konta dla graczy — gracze dołączają kodem pokoju i pseudonimem.

## Open Questions

1. **Jaki jest realny koszt MVP w trybie na żywo?** — nieznany (brak estymaty, praca w całości przez agenta AI). Owner: autor. Awaryjnie: tryb asynchroniczny.
2. **Czy wdrożenie na chmurę jest wymagane?** — do potwierdzenia z prowadzącymi kursu. Owner: autor.
3. **Czego paczka używa dziś zamiast PartyQuizu (koszt obecnego stanu)?** — nie podano.
4. **Jakie są szczegóły punktacji (punkty za odpowiedź, bonus za szybkość, remisy)?** — do ustalenia. Owner: autor.

## Access Control

Autor loguje się kontem i zarządza wyłącznie własnymi quizami (płaski model, brak ról). Gracze dołączają do gry kodem pokoju, bez konta. Brak zalogowania blokuje tworzenie i edycję quizów oraz prowadzenie gry.

## Forward: technical-roadmap

Informacyjne; nie należy do PRD.

- Aktualizacje na żywo (lista graczy, start rundy, pytanie, ujawnienie odpowiedzi, przejście dalej) realizowane przez cykliczne odpytywanie serwera (polling), bez stałych połączeń. Decyzja autora, dla uproszczenia.
- Punktacja za szybkość: czas odpowiedzi mierzyć po stronie serwera od momentu, gdy dany gracz pobrał pytanie, albo świadomie zaakceptować różnicę wynikającą z interwału odpytywania (guardrail uczciwej punktacji).
- Stan gry: trzymać w bazie, a nie w pamięci serwera (środowisko brzegowe Cloudflare nie gwarantuje jednej stale działającej instancji).
- Interfejs: Astro z komponentami React; odpytywanie serwera z poziomu przeglądarki.
- Uruchomienie lokalne w sieci domowej do testów z innymi graczami; testy na jednym urządzeniu przez osobne okna/profile przeglądarki.
- Wdrożenie na chmurę: wymóg do potwierdzenia z prowadzącymi (Open Question 2).
