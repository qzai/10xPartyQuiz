---
project: "PartyQuiz"
version: 1
status: draft
created: 2026-12-17
context_type: greenfield
product_type: web-app
target_scale:
  users: small
  qps: # TODO: target_scale.qps — see Open Questions
  data_volume: # TODO: target_scale.data_volume — see Open Questions
timeline_budget:
  mvp_weeks: 3
  hard_deadline: 2027-01-10
  after_hours_only: true
---

# PartyQuiz

## Vision & Problem Statement

Paczka znajomych na imprezie chce wspólnej rozrywki, ale istniejące gry quizowe mają gotowe, generyczne pytania. Brakuje gier, w których sam tworzysz bazę pytań pod zainteresowania swojej grupy i jej inside jokes.

Wyróżnik: klimat imprezy. Luźne, zabawne zasady (docelowo mechaniki przeszkadzania przeciwnikom), a nie edukacyjny czy szkolny charakter znany z popularnych gier quizowych.

# TODO: koszt obecnego stanu (czego paczka używa dziś) — see Open Questions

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

Szczegóły punktacji (liczba punktów za odpowiedź, zakres i sposób liczenia bonusu, remisy w rankingu) do ustalenia — see Open Questions. Pierwsza odpowiedź gracza jest ostateczna. Gracz widzi poprawną odpowiedź po każdej rundzie, a ranking dopiero na końcu gry.

## Access Control

Autor loguje się kontem i zarządza wyłącznie własnymi quizami (płaski model, brak ról). Gracze dołączają do gry kodem pokoju, bez konta. Brak zalogowania blokuje tworzenie i edycję quizów oraz prowadzenie gry.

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

1. **Jaki jest realny koszt MVP w trybie na żywo?** — nieznany (brak estymaty, praca w całości przez agenta AI). Okno do terminu 10 stycznia 2027 to około 3 tygodnie (`mvp_weeks: 3` to okno, nie estymata). Tryb na żywo jest największym ryzykiem czasowym; awaryjnie możliwe przejście na tryb asynchroniczny. Owner: autor.
2. **Czy wdrożenie na chmurę jest wymagane?** — do potwierdzenia z prowadzącymi kursu. Owner: autor.
3. **Czego paczka używa dziś zamiast PartyQuizu (koszt obecnego stanu)?** — nie podano. Owner: autor.
4. **Jakie są szczegóły punktacji (punkty za odpowiedź, bonus za szybkość, remisy)?** — do ustalenia. Owner: autor.
5. **Jakie są docelowe wartości `target_scale.qps` i `target_scale.data_volume`?** — nie podano w notatkach; znany jest tylko `target_scale.users: small`. Owner: autor.
