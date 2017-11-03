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

## Logické operácie

```ruby
puts 3 < 4
puts 3 > 4
puts 3 == 4
puts 3 != 4
puts 3 <=> 4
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

## Podmienky
```ruby
a = 10
b = 2
if (a >= 3) && (b >= 2)
  puts "Good"
else
  puts "Bad"
end

unless a > 5
  puts "Good"
else
  puts "Bad"
end

# podmienka do výstupu, ktorý to spracuje
size = 500
puts "It is big." if size > 400

# skrátený if else
a = 10
(a > 5) ? puts("Good") : puts("Bad")
```

## Cykly
```ruby
x = 1
loop do
  puts x
  x += 1

  break if x >= 10
end

x = 1
while x < 10
  puts x
  x += 1
end

# cyklus od 0 do 10
for i in 0..10
  puts i
end

# cyklus od 0 do 10
(0..10).each do |i|
  puts "#{i}"
end

# for-each
numbers = [0,4,1,7,8,3,2]
numbers.each do |number|
  puts number
end
```

## Načítavanie vstupu
```ruby
str = gets.chomp
puts "Input string: #{str}"

i = gets.to_i
puts "Input number: #{i}"
```

## Funkcie
```ruby
def sucet(x, y)
  return x + y
end

puts sucet(3, 6)
```