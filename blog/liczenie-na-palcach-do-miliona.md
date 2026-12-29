---
title: "Liczenie na palcach do miliona, krok po kroku"
url: "https://droga.ww86.eu/blog/liczenie-na-palcach-do-miliona"
description: "Dwie dłonie jako licznik do 35, 1023 i 1 048 575 stanów — pięć etapów z ćwiczeniami i diagramami, od jednego palca do miliona.
"
---

# Liczenie na palcach do miliona, krok po kroku

-   [Waldemar Wosiński](/about)
-   [Codzienność](/categories/codzienność)
-   01 Dec, 2026

**TLDR:** Jak dwie dłonie zamienić w licznik do 35, 1023 i 1 048 575 stanów — etapami od jednego palca do miliona, z ćwiczeniami do spróbowania na własnych rękach. Każdy etap dodaje jeden mechanizm: najpierw ILE palców, potem KTÓRE, na końcu JAK ZGIĘTE. Wymagania: dłonie z palcami i postępująca cierpliwość w nauce i treningu ;).

_To przeredagowanie mojego tekstu „O liczeniu na palcach do więcej niż 10-ciu”: prowadzę go tu etapami, a najlepsze sformułowania z oryginału cytuję w blokach. Fragmenty, których w oryginale nie ma, oznaczam (dopisek)._

## Etap 0. Jeden palec, dwa stany

![Jeden palec w dwóch stanach: 0 i 1](/images/counting-to-a-million/b01-etap0-jeden-palec.svg)

Zanim doliczymy się miliarda, trzeba policzyć do jeden. Palec ma dwa stany: schowany (0) i wysunięty (1). To najmniejszy kawałek pamięci, jaki mamy pod ręką — dosłownie.

_Spróbuj: ile różnych liczb zapiszesz jednym palcem? A pięcioma, gdy każdy może być osobno w górze albo w dół? (Odpowiedź na końcu etapu 3.)_

## Etap 1. Do dziesięciu: ILE palców

![Dłonie pokazujące 0 i 10](/images/counting-to-a-million/b02-etap1-do-dziesieciu.svg)

> Sprawa wiadoma, mamy dziesięć palców. Suma wyprostowanych palców jest naszą liczbą. Zero mamy gdy zwijamy wszystkie palce, a dziesięć gdy wszystkie rozwinięte. Mamy tu więc 11 stanów, od 1 do 10 + zero.

Licząc do dziesięciu nie uwzględniamy, _które_ palce wystają, tylko _ile_ ich wystaje. Liczba 2 może być pierwszym i ostatnim palcem, środkowymi dwoma albo dwoma pierwszymi:

![Trzy różne układy dwóch wystawionych palców](/images/counting-to-a-million/b03-uklady-dwujki.svg)

> Liczbie wystarczy jeden możliwy układ, a jeśli ma wiele możliwych odpowiadających jej kombinacji to znaczy, że jeszcze można zagospodarować pewne układy na kolejne liczby.

_(dopisek)_ Samych układów „dwa palce z dziesięciu” jest 45, a wszystkich układów dziesięciu palców — 1024. Klasyczne liczenie do 10 korzysta z nich tylko jako sumy. Cała reszta tego wpisu to wymienianie tej straty na pojemność.

## Etap 2. Dwie ręce jak dwie cyfry: do 35 (system szóstkowy)

Skoro układ palców może kodować więcej niż suma, zróbmy z rąk cyfry. Cyfra jedności to jedna ręka (0–5 palców), cyfra szóstek druga:

![Dwie dłonie w systemie szóstkowym pokazujące 17](/images/counting-to-a-million/b04-szostkowy-rece.svg)

> Traktujemy, że mamy liczbę dwucyfrową w systemie szóstkowym, cyfra jedności to jedna ręka, a cyfra szóstek to druga ręka. \[…\] Przeliczam wg. wzoru: X \* 6 + Y \* 1, gdzie: X to liczba wysuniętych palców w drugiej ręce, a Y liczba wysuniętych palców w pierwszej ręce.

> To samo inaczej: W systemie dziesiętnym jak weźmiemy liczbę 57 to 5 jest cyfrą dziesiątek, a 7 cyfrą jedności. W systemie szóstkowym nie liczymy “dziesiątkami”, ale “szóstkami”.

Mechanizm +1 wygląda dokładnie jak w liczniku kilometrów: prawa ręka (jedności) cykluje 0–5, a po jej przepełnieniu jedynka przechodzi na lewą:

![Licznik szóstkowy od 0 do 17](/images/counting-to-a-million/b05-szostkowy-licznik.svg)

> Liczba 5 to pięć wyciągniętych palców, a 6 to jeden palec w drugiej ręce i żaden w pierwszej. \[…\] Liczba 35 to pięć palców po obu rękach, a 36 to powrót do zera.

_Spróbuj: pokaż na rękach 23, potem 24._

![Ćwiczenie: pokaż 23 i 24 w systemie szóstkowym](/images/counting-to-a-million/b06-szostkowy-cwiczenie.svg)

Dwie dłonie, dwie cyfry, 36 stanów. Kluczowe jest to, że nie musisz trzymać sumy w głowie: stan rąk **jest** liczbą.

## Etap 3. Każdy palec to przełącznik: do 1023 (system dwójkowy)

Skoro jedna ręka koduje cyfrę 0–5, to jeden palec może kodować cyfrę 0–1. Wtedy każda dłoń to pięć cyfr, dwie dłonie — dziesięć:

![Wartości palców: 1, 2, 4, 8, 16, 32, 64, 128, 256, 512](/images/counting-to-a-million/b07-wartosci-bitow.svg)

> Każdy palec jest jedną cyfrą: 0 lub 1. \[…\] Każdy pojedynczo wystawiony palec oznacza liczbę: 2 do potęgi numeru palca minus jeden ( 2^(X-1) ). Czyli dla drugiego palca to będzie 2, dla trzeciego 4, a dla dziesiątego 512.

> Jak sobie ustawimy dłonie (w sensie czy wnętrzem do siebie czy od siebie) to wszystko jedno, ale ważne by ustawienia nie zmieniać w trakcie liczenia. Kolejność wzrostu potęgi i skąd zaczynamy też jest dowolne.

Dodawanie +1 to znowu licznik: ostatnia cyfra cykluje najszybciej, a przeniesienie idzie w lewo. Wychwycenie tej prawidłowości na jednej ręce:

![Licznik dwójkowy od 0 do 16 na jednej ręce](/images/counting-to-a-million/b09-dwojkowy-licznik.svg)

> 00000; 00001; 00010; 00011; 00100; 00101; 00110; 00111; 01000; 01001; 01010; 01011; 01100; 10000 itd.

_(Odpowiedź z etapu 0: pięć niezależnych palców to 2⁵ = 32 liczby; dziesięć — 1024.)_

Oryginał zawierał zdjęcie dłoni; odczytujemy jego układ:

![Układ 11100 00011 o wartości 899](/images/counting-to-a-million/b08-pozycja-899.svg)

> 11100 00011 <- dziesięciocyfrowa liczba w systemie dwójkowym. Pierwsze pięć to lewa ręka, drugie pięć to prawa ręka. W przeliczeniu na system dziesiętny jest to liczba: 899.

_(dopisek)_ **Policz do 1000 na dwóch rękach.** Rozłóż 1000 na potęgi dwójki: 512+256+128+64+32+8. Wystaw te palce, schowaj resztę — układ `1111101000`:

![Układ 1111101000 o wartości 1000](/images/counting-to-a-million/b10-tysiac.svg)

Sąsiedzi: 999 to `1111100111` (w miejsce ósemki wchodzą 4+2+1), a 1001 to `1111101001` (dochodzi jedynka). W systemie szóstkowym 1000 ma cztery cyfry (4344) i na dwóch rękach już się nie mieści — dwójkowy na tym etapie wygrywa.

_Spróbuj: ustaw 999, potem 1001, nie licząc od zera — prosto z potęg._

## Etap 4. Paliczki: do 1 048 575 (system czwórkowy)

Palec ma więcej niż dwa stany: ma paliczki. Trzy paliczki dają cztery pozycje (schowany, dwa pół-zgięcia, wysunięty), więc każdy palek staje się cyfrą 0–3:

![Cztery stany jednego palca w systemie czwórkowym](/images/counting-to-a-million/b11-stany-palca.svg)

> Każdy palec ma jednak 3 paliczki, które można zginać niezależnie (kciuki też mają trzy zgięcia). Ze stanem wsuniętym mamy 4 możliwe stany zamiast 2 w prostszym sposobie liczenia. Zginanie tych paliczków i kontrolowanie niezależnych zgięć na wszystkich palcach obu rąk jest niezwykle trudne i wymaga długiego treningu, dlatego lepiej stwierdzić, że teoretycznie można liczyć do ponad miliona niż uznać ten sposób za praktyczny.

Dziesięć cyfr po cztery stany to 4¹⁰ = 1 048 576 stanów. Licznik działa jak wcześniej, tylko ostatnia cyfra cykluje 0-1-2-3:

![Licznik czwórkowy od 0 do 17 na jednej ręce](/images/counting-to-a-million/b12-czworkowy-licznik.svg)

> Kolejne liczby na jednej dłoni od 0: 00000; 00001; 00002; 00003; 00010; 00011; 00012; 00013; 00020; 00021; 00022; 00023; 00030; 00031; 00032; 00033; 00100; 00101 itd..

_(dopisek)_ Dwa zastrzeżenia do miliona. Po pierwsze anatomia: kciuk ma w standardowym opisie dwa paliczki, nie trzy ([Phalanx bone](https://en.wikipedia.org/wiki/Phalanx_bone)), czyli 3 stany zamiast 4 — realistyczna pojemność to wtedy 4⁸·3² = 589 824 stany, nie milion. Po drugie trening: niezależne zgięcia paliczków wymagają długiej praktyki (z własnego doświadczenia: pomaga blat).

> Teoretycznie można mieć 5 stanów- wszystkie zgięte, dwa zgięte, drugi zgięty, pierwszy zgięty, żaden zgięty, ale mnie samemu ciężko było zginać, by uzyskać rozróżnienie 5-go stanu. Może ktoś potrafi.

_Spróbuj: na jednej ręce dojdź od 0 (wszystko schowane) do 33, zwracając uwagę, kiedy „przeskakuje” wyższy palec._

## Etap 5. Poziom trudności: Szaleńczy

![Dwadzieścia palców w systemie czwórkowym: dłonie i stopy](/images/counting-to-a-million/b15-szalenczy.svg)

> Jako jeszcze większą abstrakcję można rzecz, że palce na nogach też można wykorzystać i teoretycznie liczyć do 1,099511628×10¹² (przy pięciu stanach do 9,536743164×10¹³), przy czym na dojście do niej nie wystarczyłoby nam życia i pewnie prędzej w trakcie się pomylimy ;).

Dziesięć cyfr czwórkowych na dłoniach plus dziesięć na stopach to 4²⁰ ≈ 1,1×10¹² stanów — liczonych po jednej sekundzie na stan, ponad 34 tysiące lat.

## Przepełnienie i drabina pojemności

Każdy z liczników kończy się tak samo: stan maksymalny plus jeden wraca do zera. Pełną liczbę powtórzeń (36, 1024, 1 048 576) nosisz wtedy w głowie — tego licznik już za ciebie nie pamięta:

![Przepełnienie: 1023 + 1 wraca do 00000 00000](/images/counting-to-a-million/b14-przepelnienie.svg)

Co kupuje każdy etap:

![Drabina pojemności systemów: 10, 35, 1023, 1 048 575, 4^20](/images/counting-to-a-million/b13-drabina.svg)

System

Podstawa

Co koduje palec

Zakres na dwóch rękach

suma palców

10

jest / nie liczy się

0–10

[Chisanbop](https://en.wikipedia.org/wiki/Chisanbop)

10

wartości dziesiątek i jedności

0–99

szóstkowy (Etap 2)

6

ILE palców na rękę

0–35

[finger binary](https://en.wikipedia.org/wiki/Finger_binary) (Etap 3)

2

palec = bit

0–1023

czwórkowy (Etap 4)

4

stan zgięcia

0–589 823 (anatomicznie) / 0–1 048 575 (teoretycznie)

_(dopisek)_ Palce kręciły systemami liczbowymi na długo przed tym wpisem, tylko gdzie indziej: [Majowie i Aztekowie](https://en.wikipedia.org/wiki/Vigesimal) liczyli w podstawie 20, języki [inuityckie](https://en.wikipedia.org/wiki/Kaktovik_numerals) — np. Iñupiaq — w podstawie 20 z pomocniczą piątką, a [Sumerowie i Babilończycy](https://en.wikipedia.org/wiki/Sexagesimal) w podstawie 60, która do dziś żyje w minutach i stopniach. Podstawa 5 i 20 wzięła się najpewniej z rąk i stóp — to jednak już wnioskowanie, nie źródło.

## Zamiast zakończenia: ręce jako pamięć zewnętrzna

_(dopisek)_ Wspólny mechanizm wszystkich etapów: ręce przestają być dziesięcioma licznikami, a stają się **pozycyjnym wyświetlaczem stanu**. Nie musisz pamiętać sumy — musisz tylko umieć dodać jeden. Reszta to trening, aż ruch stanie się odruchem.

> Pewnego razu dostałem krótkie zadanie, które musiałem powtarzać 42 razy. Musiałem to robić z koncentracją i uznałem, że pamiętanie, ile to już dziesiątek było, będzie mnie rozpraszać. A później miałem coś innego powtarzać 600 razy ;). Wynikiem jest zastosowanie wiedzy o systemach liczbowych w liczeniu na palcach. By te sposoby nie rozpraszały potrzeba też trochę treningu by je zautomatyzować.

> **PS**: Te sposoby świetnie się nadają to zabłyśnięcia w towarzystwie np. gdzie się używa różańca/mali/japa korali, albo się powtarza mantry/afirmacje/sutry.

## Tagi:

-   [Matematyka](/tags/matematyka)
-   [Systemy liczbowe](/tags/systemy-liczbowe)
-   [Palce](/tags/palce)

## Udostępnij :

-   [](https://facebook.com/sharer/sharer.php?u=https%3A%2F%2Fdroga.ww86.eu%2Fblog%2Fliczenie-na-palcach-do-miliona)
-   [](https://twitter.com/intent/tweet/?text=Liczenie+na+palcach+do+miliona%2C+krok+po+kroku&url=https%3A%2F%2Fdroga.ww86.eu%2Fblog%2Fliczenie-na-palcach-do-miliona)
-   [](https://www.linkedin.com/shareArticle?mini=true&url=https%3A%2F%2Fdroga.ww86.eu%2Fblog%2Fliczenie-na-palcach-do-miliona&title=Liczenie+na+palcach+do+miliona%2C+krok+po+kroku&summary=Dwie+d%C5%82onie+jako+licznik+do+35%2C+1023+i+1+048+575+stan%C3%B3w+%E2%80%94+pi%C4%99%C4%87+etap%C3%B3w+z+%C4%87wiczeniami+i+diagramami%2C+od+jednego+palca+do+miliona.&source=https%3A%2F%2Fdroga.ww86.eu)
-   [](https://pinterest.com/pin/create/button/?url=https%3A%2F%2Fdroga.ww86.eu%2Fblog%2Fliczenie-na-palcach-do-miliona&media=&description=Dwie+d%C5%82onie+jako+licznik+do+35%2C+1023+i+1+048+575+stan%C3%B3w+%E2%80%94+pi%C4%99%C4%87+etap%C3%B3w+z+%C4%87wiczeniami+i+diagramami%2C+od+jednego+palca+do+miliona.)

## Powiązane wpisy

## [Krąg: rozmowa, w której się nie przekonuje](/blog/krag-22-zasady)

-   [Codzienność](/categories/codzienność)
-   29 Dec, 2026

Dawno temu przez dwa lata uczęszczałem na krąg męski w Krakowie, a przez pół roku sam go trzymałem. Widziałem, jak mężczyźni

[Czytaj dalej](/blog/krag-22-zasady)

## [Pellet w kuwecie: przesiewanie na siatce](/blog/przesiewanie-pelletu-w-kuwecie)

-   [Codzienność](/categories/codzienność)
-   18 Oct, 2026

Zależało mi na niskiej cenie i surowcu drzewnym zamiast \[wydobywanego bentonitu\](https://pubs.usgs.gov/

[Czytaj dalej](/blog/przesiewanie-pelletu-w-kuwecie)