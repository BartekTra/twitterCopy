# TwitterCopy

## O projekcie

TwitterCopy to aplikacja internetowa typu social media, wzorowana na funkcjonalnościach platformy Twitter. Projekt ma na celu odwzorowanie kluczowych mechanizmów interakcji społecznych, takich jak publikowanie treści, system obserwowania użytkowników oraz interakcje w postaci polubień i odpowiedzi.

Aplikacja została zbudowana w architekturze klient-serwer, wykorzystując Ruby on Rails jako API backendowe oraz React (TypeScript) po stronie klienta.

## Status projektu

**Projekt jest obecnie w fazie rozwoju i nie stanowi skończonego produktu.**

Obecna wersja aplikacji wymaga znaczących prac programistycznych, w tym:
* Modyfikacji i optymalizacji istniejących funkcjonalności.
* Rozwiązania znanych problemów technicznych i błędów.
* Implementacji nowych, kluczowych modułów niezbędnych do uznania projektu za kompletny.

Kod źródłowy udostępniony jest w celach edukacyjnych lub jako baza do dalszego rozwoju.

## Wykorzystane technologie

**Backend:**
* Ruby on Rails (API)
* PostgreSQL (Baza danych)
* Devise & Devise Token Auth (Uwierzytelnianie)
* Docker (Konteneryzacja)

**Frontend:**
* React
* TypeScript
* Vite
* Tailwind CSS (do zweryfikowania w kodzie)

## Funkcjonalności

W obecnej fazie projekt zawiera podstawowe implementacje następujących modułów:

* Rejestracja i logowanie użytkowników (sesje, tokeny).
* Tworzenie i wyświetlanie tweetów.
* System obserwowania (Follow/Unfollow).
* System polubień (Likes).
* Wyświetlanie profilu użytkownika.
* Obsługa odpowiedzi na posty.

## Uruchomienie projektu

Aby uruchomić projekt lokalnie, wymagane jest posiadanie zainstalowanych środowisk Ruby, Node.js oraz bazy danych PostgreSQL. Projekt posiada również konfigurację Docker.

### Instalacja i konfiguracja backendu

1. Przejdź do głównego katalogu projektu.
2. Zainstaluj wymagane gemy:
   ```bash
   bundle install
   rails db:create
   rails db:migrate
   rails db:seed
   rails server
   cd client
   npm install
   npm run dev
   ```
### Plany rozwoju
Aby projekt osiągnął status wersji stabilnej (1.0), wymagane są następujące kroki:

* Przegląd i refaktoryzacja kodu kontrolerów oraz modeli.

* Poprawa bezpieczeństwa i walidacji danych wejściowych.

* Rozbudowa testów jednostkowych i integracyjnych.

* Implementacja brakujących funkcjonalności UI/UX.
