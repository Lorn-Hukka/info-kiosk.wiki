# 1. Research tematów

## Obsługa dwóch ekranów, w tym jednego dotykowego

W trakcie sprawdzania technologii tworzenia aplikacji musieliśmy wyeliminować wszystkie opcje przeznaczone do tworzenia aplikacji webowych/mobilnych/multi-platformowych, ponieważ brakowało tam nawet podstawowej obsługi dwóch ekranów. Zostały tylko 2 technologie, WPF oraz Avalonia, ale z powodu większej popularności oraz dojrzałości technologii wybraliśmy WPF.

Po przetestowaniu ekranu dotykowego stwierdziliśmy, że działa on jak myszka więc nie ma żadnego problemu z obsługą go w oprogramowaniu.

## Odczyt kart

Po długiej walce i pracy na dwóch różnych czytnikach oraz pomocy od Akademickiego Centrum Informatycznemu jesteśmy w stanie przy pomocy interfejsu stykowego odczytać dane z kart ELS ale nadal prowadzimy rozmowy na temat jak rozwiązać odczyt danych na podstawie interfejsu bezstykowego. Nasze możliwości to:

- łączenie danych z interfejsu stykowego lub wprowadzonych z klawiatury (mniej wygodna opcja)
- ACI może wystawi nam część danych więc będziemy mogli pobrać co potrzebujemy (bardziej wygodna opcja)

## Projekt architektury systemu

Po długich debatach stwierdziliśmy, że aplikacja powinna być tworzona modułowo. Pozwoli to na łatwiejsze rozszerzanie oprogramowania w przyszłości oraz ułatwi kolaborację - każdy moduł aplikacji to osobny "projekt" przez co redukujemy kolizje przy jednoczesnej pracy do minimum.

# 2. Nad czym aktualnie pracujemy

## Lista modułów 

Lista ta nie jest jeszcze finalna ale jako podstawowe elementy naszej aplikacji do zrealizowania uważamy:

- Moduł ekranu startowego
- Moduł strony o autorach
- Moduł prezentacji
- Moduł ankiet
- Moduł aktualności 
- Moduł strony informacyjnej

## Design interfejsu

Aby otrzymać spójny, funkcjonalny wygląd chcemy stworzyć prototyp w figmie żeby móc na nim się wzorować. Chcemy też zaprojektować tam flow naszej aplikacji - w jakiej kolejności pojawią się ekrany, jakie akcje trzeba wykonać żeby dostać się do odpowiedniego ekranu najlepiej tak, żeby łatwo dostać się do ważnych rzeczy jak plany ankiety czy informacje.