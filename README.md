# Wybory
## Symulacja wyborów 2027

Założenia symulacji.

Sondażowe poparcie partii w październiku 2025:
```
KO    31.2%
PIS   28.1%
KON   12.4%
KKP   9.9%
RAZ   5.2%
LEW   6.5%
POL   2.5%
PSL   3.3%
inni  1%
```

### Krok 1
Rozkład niezdecydowanych po równo wśród partii. 

Sondaż po poprawce:
```
KO:  31.48 %
PIS: 28.36 %
KON: 12.51 %
KKP: 9.99 %
RAZ: 5.25 %
LEW: 6.56 %
POL: 2.52 %
PSL: 3.33 %
```

### Krok 2
Analiza progu wyborczego.
Biorąc pod uwagę wyniki sondażowe, do sejmu nie wejdą Polska2050 i PSL.

### Krok 3
Usunięcie parti nie wchodzących do sejmu.
Wyniki pozostałych partii zostają poprawione proporcjonalnie do 100%

### Krok 4
Do analizy przyjęto wyniki kandydatów w wyborach prezydenckich 2025.
Policzono poparcie każdego kandydata w okręgach, jakie będą używane w wyborach parlamentarnych
```
BIEJAT ........ Lewica
BRAUN ......... Konf Korony Polskiej
HOLOWNIA ...... 35% Polska2050 + 65% PSL
MENTZEN ....... Konfederacja
NAWROCKI ...... PIS
TRZASKOWSKI.... KO
ZANDBERG ...... Razem
```

Pozostałych kandydatów pominięto, jako że przepływ głosów od nich do partii nie jest zbadany. 
Założono, że poparcie ich wyborców dla partii w 2027 rozłoży się dość równomiernie.

### Krok 5
Otrzymane wyniki poparcia w każdym okręgu również proporcjonalnie poprawiono aby sumarycznie dawały 100%

# Krok 6
Na podstawie otrzymanych wyników w okręgach, obliczono _teoretyczne_ poparcie dla każdej partii

```

KO	                    33.90
PIS	                    33.33
Konfederacja	        16.44
Konf Korony Polskiej 	6.94
Razem	                4.97
Lewica               	4.43
```

UWAGA! Powyższe wyliczenie nie oznacza poparcia w sensie ścisłym, bo nie uwzględnia liczby głosów w każdym okręgu.
Jest ono konieczne do wyliczenia poprawki w dalszej części

### Krok 7
Przesuniecie proporcjonalne.

Na wyliczone poparcie partii w każdym okręgu naniesiono poprawkę obliczoną ze wzoru

Nowe_poparcie_okr = Poparcie_okr_prezyd * (Pop_kraj_sondaż / Poparcie_kraj_prezyd)

Na przykład:
Koalicja Obywatelska w Okręgu nr 1
- poparcie KO na podstawie liczby głosów Rafała Trzaskowskiego w okręgu = 37.96
- poparcie KO na podstawie poparcia RT we wszystkich okręgach = 33.90
- poparcie KO w sondażu 33.44 (po pominięciu odrzuconych partii i wyrównaniu do 100%)

37.96 * (33.44 / 33.90) = 37.44%

Wg tej oceny tyle będzie wynosić prognozowane poparcie KO w Okręgu nr 1

### Krok 8
Poparcie procentowe zaokrąglono do 4 miejsc po przecinku i pomnożono 10.000 razy. 

W ten sposób każda partia w każdym okręgu otrzymała modelową prognozowaną liczbę głosów.
Na tym etapie nie ma znaczenia ile jest uprawnionych do głosowania, ponieważ głosy rozłozyły by się wg tych samych proporcji.

Na podstawie wyliczonych modelowych ilości głosów i ilości dostępnych miejsc dla każdego okręgu, obliczono rozkład mandatów w wtm okręgu wg metody D'Hondta.

# Wyniki

Przyjmując, że uwzględniony sondaż pokazuje prawdziwe wyniki obecnego poparcia dla partii politycznych, rozkład w sejmie nast kadencji prognozować można jako:

```
PARTIA  TOTAL_SEATS
 KO             170
PIS             157
KON              57
KKP              47
RAZ               8
LEW              20
```




