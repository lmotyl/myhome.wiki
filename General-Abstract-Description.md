Definicje:
Aplikacja - właściwy skrypt realizujący zadanie sterowania trybem manualnym oczyszczacza.
Oczyszczacz (purifier) - urządzenie oczyszczające powietrze.

**Wartość zanieczyszczenia (pollution Rate)** - wynik zwracany przez sensor oczyszczacza, ilość pyłków 2.5pm liczonych w ug / m^3

**Średnia wartość zanieczyszczenia (avgPollutionRate)** - średnia wartość zanieczyszczenia, wyliczana na podstawie pomiarów z ostatnich np. 60 sekund.

**Trend** - porównanie 2 średnich: poprzedniej (przed ponownym odczytem) i aktualnej (po odczycie w danej chwili), jeśli nowa średnia jest większa lub równa, trend jest rosnący, jeśli mniejsza: trend malejący

**Wydajność oczyszczacza, lub poziom obrotów wentylatora (speed level)** - prędkość/wydajność oczyszczania oczyszczacza, dla różnych modeli oczyszczaczy, definicje prędkości, zakres, liczba stopni - może się różnić

**Scenariusz automatyki** - składa się z 2 list elementów: jedna dla trendu rosnącego (increasing), druga dla malejącego (decreasing). Element listy zawiera wartość zanieczyszczenia, poziom wydajności oczyszczacza, która może zawierać predefiniowane wartości jak (quiet, low, medium, high, very-high, max). Dla listy "increasing" wartość pollutionRate, oznacza "powyżej tej wartości", dla listy "decreasing" "poniżej tej wartości".

### Scenariusz Automatyki
- celem jej powstania jest umożliwienie dowolnego konfigurowania "progów" zanieczyzczeń i dobierania do nich prędkości czyszczenia. Rozróżnia trend rosnący i malejący. Ideą stojącą, za rozdzieleniem tych tendencji jest "uspokojenie" zmian prędkości oczyszczacza, przy jednczesnym możliwie najskuteczniejszym oczyszczaniu, poprzez możliwość zdefiniowania "histerezy" zmian prędkości oczyszczacza. Na przykład:
1.  przyjmujemy, że w pomieszczeniu dopuszczalnym poziomem zanieczyszczenia jest 10 dla pm 2.5. Powyżej zaczynamy uważać, że powietrze jest już średnie i oczyszczacz powinien przejść na wyższy bieg.
2. Załóżmy przez chwilę, że już ten pośredni "bieg" wystarczy, aby oczyszczacz skutecznie obniżył poziom zanieczyszczenia i już po 15 sekundach, zanieczyszczenie będzie poniżej 10 pm2.5
3. Urządzenie przechodzi na niższy pół-jałowy bieg.
4. Ale znowu, w wyniku np. pracy wentylacji pomieszczenia po krótkiej chwili kilkunastu sekundach zanieczyszczenie znowu wzrasta powyżej 10.
5. Jeżeli nie mamy histerezy, urządzenie będzie co chwilę włączać wyższy bieg -> kilkanaście sekund, niższy bieg - kilkanaście sekund, znowu wyższy 
6. W ekstremalnej sytuacji, oczyszczacz może się przełączać co kilka sekund!
7. Aby ograniczyć ten efekt można wprowadzić: uśrednianie pomiarów z ostantich np. 60 sekund, histerezę lub oddzielne scenariusze: gdy zanieczyszczenie rośnie,gdy zanieczyszczenie maleje.
8. W alternatywnym podejściu: zanieczyszczenie rośnie i wg scenariusza, powyżej 10 pm2.5 ustawia w oczyszczaczu bieg "medium".
9. Oczyszczacz skutecznie obniża poziom zanieczyszczenia, ale dla scenariusza "decreasing", jest, że niższy bieg powinien być włączony dopiero gdy poziom zanieczyszczenia spadnie poniżej 5 pm2.5
10. Oczyszczacz, dłużej pracuje na wyższych obrotach, za to zanieczyszczenie spada znacznie poniżej progu 10.
11. Gdy zostani osiagniet ycel (< 5), oczyszczacz dłużej pozostanie na niższym biegu.



### Opis działania własnej automatyki.
1. W zadanych odstępach czasu (kilku sekundowych) odczytywany jest sensor zanieczyszczenia.
2. Każdy z odczytów, trafia na listę odczytów, która przechowuje wszystkie odczyty z zadanego przedziału czasu (np. ostatnich 60 sekund)
3. Wyliczana jest średnia arytmetyczna z wartości odczytów z ostatnich 60 sekund.
4. Wyliczany jest trend: czy trend jest rosnący czy malejący, na podstawie porównania poprzedniej średniej z aktualną średnią.
5. Na podstawie trendu, aktualnej wartości średniej odczytu (avgPollution), sprawdzany jest, jaka powinna być wydajność oczyszczacza dla wartości zanieczyszczenia, odczytywanej ze scenariusza automatyki.
6. Poziom p©edkości oczyszczacza (level), powinien się zmienić tlyko wtedy gdy: dla trendu rosnącego, nowy level jest wyższy niż aktualny, dla trendu malejącego nowy level jest niższy nż aktualny - zapobiega "dziwnemu" chwilowemu przełączaniu się prędkości obrotowej, w zależności od tego jaki jest trend (ten może się zmieniać bardzo często między rosnącym a opadającym, ze względu na dużą fluktuację wyników pomiaru)

### Dodatkowe funkcjonalności:
1. Programy specjalne - oczyszczenie całego powietrza w pomieszczeniu, na podstawie deklarowanej wydajności oczyszczacza przez producenta i podanych wymiarów pomieszczenia lub jego powierzchni
2. Power On/Off o zadanych porach
3. Sprawdzenie przez wygodne UI aktualnego odczytu z oczyszczacu, stanu: włączony wyłączony, aktualna prędkość obrotowa, włączenie trybów specjalnych, zadanie harmonogramu, kiedy ma się włączyć, kiedy wyłączyć 

### Dodatkowe założenia:
1. Mogą to być róne oczyszczacze od różnych oczyszczaczy
2. Mogą być różne biblioteki: np inna dla xiaomi, inne dla phillipsów itd 
