## Úvod
Ruby je interpretovaný skriptovací programovací jazyk. Vďaka svojmu jednoduchému syntaxu je pomerne ľahký na naučenie, predsa však dostatočne výkonný, aby dokázal konkurovať známejším jazykom ako je Python a Perl. Je plne objektovo orientovaný – všetko v Ruby je objekt.

## Tvorca Ruby
![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/76/Yukihiro_Matsumoto.JPG/220px-Yukihiro_Matsumoto.JPG)

_Yukihiro Matsumoto_

## Výhody
* jednoduchý a ľahko naučiteľný syntax
* plná podpora objektovo orientovaného programovania
* regulárne výrazy
* možnosť písať GUI alebo webové aplikácie

## Nevýhody
* nižšia rýchlosť oproti kompilovaným jazykom
* menej rozšírený jazyk oproti napríklad Perlu
* nedostatok slovenskej dokumentácie

## Verzia
Aktuálna verzia 2.4

**Nové vlastnosti:**
* metóda `Regexp#match?` funguje rýchlejšie
* metódy `Array#min` a `Array#max` fungujú rýchlejšie
* pridaná metóda `#sum`

     napr. `[1, 2, 3, 4, 5].sum   # = 15`
* pridaná metóda `#digits`

     napr. `123.digits   # = [3, 2, 1]`
* dátové typy `Fixnum` a `Bignum` spojené do nového typu `Integer`

## Aritmetické operácie

```ruby
puts 6 + 4
puts 6 - 4
puts 6 * 4
puts 6 / 4
puts 6 % 4
```

## Konštanty

```ruby
KONSTANTA_1 = 3.14
KONSTANTA_2 = 1.6
```

## Komentáre
```ruby
# Klasický komentár
=begin
multi
riadkový
komentár
=end
```