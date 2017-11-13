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

## Inštalácia ruby
https://rubyinstaller.org/downloads/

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

## Polia
```ruby
array_1 = Array.new
array_2 = Array.new(5)
array_3 = Array.new(5, "empty")
array_4 = [1,"two",3,5.5]
 
puts array_1
puts array_2
puts array_3
puts array_4

# indexy začínaju od 0
puts array_4[2]

array_4.push(100)
puts array_4

puts array_4.include?("two")

array_4.delete_at(1)
puts array_4
```

## Reťazce
```ruby
# môžme pouťiž " alebo ', ale v '' nefunguje interpolácia ani spätné lomítka
x = 10
puts "String #{x} \n\n"
puts 'String #{x} \n\n'

str1 = "Abc"
str2 = "Hello"
str3 = "Goodbye"
puts "#{str1} #{str2} #{str3}"

puts "Abcdef".start_with?("Abc")

puts "Abcdef".size

puts "A ab abc abcd abcde".split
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
  puts i
end

# cyklus od 1 do 5
5.times do
  puts "Hello"
end

# for-each
numbers = [0,4,1,7,8,3,2]
numbers.each do |number|
  puts number
end
```

## Načítavanie vstupu
```ruby
str = gets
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

## Výnimky
```ruby
def divide(x, y)
  begin
    return x / y
  rescue
    puts "You can't divide by 0"
  end
end
puts divide(5, 0)
 

def check_size(size)
  raise "Too big." if size > 1000
end
 
begin
  check_size(1000)
rescue => e
  puts e.message  
end
```

## Súbory
```ruby
f = File.new("file.txt", "w")
f.puts("Bla bla bla")
f.close

data = File.read("file.txt")
puts "File data: " + data
```

## Vlákna
```ruby
thr = Thread.start do
  loop do
    puts "I am a new thread"
    sleep(1)
  end
end

5.times do
  puts "I am main thread"
  sleep(0.5)
end
thr.join
```
## Sokety
```ruby
# jednoduchý klient
require 'socket'

s = TCPSocket.open("localhost", 3000)
while line = s.gets
   puts line
end
s.close

# jednoduchý server
require 'socket'

server = TCPServer.open(3000)
loop do
   client = server.accept
   client.puts(Time.now)
   client.puts "Closing the connection. Bye!"
   client.close
end
```
### Chat
```ruby
# klient
require 'socket'

loop do
  socket = TCPSocket.open('localhost', 8085)
  msg = gets
  socket.puts(msg)
end

# server
require 'socket'

server = TCPServer.open(8085)
puts "server running..."
loop {
  Thread.start(server.accept) do |client|
    while line = client.gets
      puts line
    end
  end
}
```

# Úlohy
1. Načítajte číslo zo vstupu. Ak to číslo bude kladné, vypíšte, že je kladné. Ak bude záporné, vypíšte, že je záporné.
2. Vytvorte funkciu, ktorá 10 krát vypíše zadaný text zo vstupu.
3. Vytvorte funkciu na výpočet faktoriálu. Ak bude vstup záporný, vyhoďte vlastnú výnimku.
4. Vytvorte funkciu, ktorá načíta dáta zo zadaného súboru a vypíše počet slov a počet znakov v danom súbore.
5. Vytvorte chatovací klient/server program. Klienti sa budú pripájať na server a správou "LOGIN meno" sa zaregistrujú. Správy od iných klientov sa budú zobrazovať v tvare "meno: správa". Na odhlásenie sa použije správa "LOGOUT".