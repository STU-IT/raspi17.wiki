# Opgaver

## Hello World
Den klassiske opstarts øvelse. Bare sig "Hello, World!"

Funktionen `hello` i `hello_world.py` skal returnere _"Hello, World!"_  
<http://exercism.io/exercises/python/hello-world>

## Leap
Ud fra et givet år, afgør om det er skudår.

Det vanskellige ved skudår er det optræder __*næsten*__ hvert 4. år. Som i:
```
hver gang et år kan divideres lige med 4 
  undtagen hvis året også er deleligt med 100
    med mindre året også er deleligt med 400
```
For eksempel er 1997 ikke skudår, men 1996 er. 1900 er ikke skudår, mens 2000 er.

Undgår at bruge lib/moduler til python med kalender som kan beregne skudår for dig. Lav det selv.

Du lærer at arbejde med:
*  % (modulus)
*  boolske udtryk, med
   - True / False
   - and / or  
<http://exercism.io/exercises/python/leap>

## Isogram
Afgør om et ord eller en tekst er et isogram.
Et isogram (også kendt som et "nonpattern word") er et ord eller en sætning uden at nogen tegn findes mere en én gang.
Eksempler på isogrammer:
* lumberjacks
* background
* downstream
Ordet _isograms_ , men er ikke et isogram, fordi s gentages.  
### Læringsmål
*  loop
*  set (mængde)
*  upper/lower-case
*  if/else
<http://exercism.io/exercises/python/isogram>

## Pangram
Bestem, om en sætning er en pangram. En pangram (græsk: παν γράμμα, pan gramma, "hvert bogstav") er en sætning, der bruger hvert bogstav i alfabetet mindst én gang. Den bedst kendte engelske pangram er:
> The quick brown fox jumps over the lazy dog.
Det anvendte alfabet består af ASCII tegn a til z inklusive, og er både store og små bogstaver. Input vil ikke indeholde ikke-ASCII-symboler.  
### Læringsmål
*  loop
*  set (mængde)
*  upper/lower-case
*  if/else

<http://exercism.io/exercises/python/pangram>

## Rna Transkription
Given a DNA strand, return its RNA complement (per RNA transcription).
Ud fra en DNA-streng, skal funktionen returnere den tilsvarende RNA-streng.
Både DNA- og RNA-tråde er en sekvens af nukleotider.

De fire nukleotider, der findes i DNA, er adenin ( __A__ ), cytosin ( __C__ ), guanin ( __G__ ) og thymin ( __T__ ).

De fire nukleotider, der findes i RNA, er adenin ( __A__ ), cytosin ( __C__ ), guanin ( __G__ ) og uracil ( __U__ ).

På grund af en DNA-streng dannes dets transkriberede RNA-streng ved at erstatte hvert nukleotid med dets komplement:

*  G -> C
*  C -> G
*  T -> A
*  A -> U
### Læringsmål
*  loop
*  if/elif/else

<http://exercism.io/exercises/python/rna-transcription>

## Hamming
Calculate the Hamming difference between two DNA strands.
Beregn Hammingforskellen mellem to DNA-tråde.

En mutation er simpelthen en fejl, der opstår under dannelsen eller kopien af ​​en nukleinsyre, især DNA. Fordi nukleinsyrer er afgørende for cellulære funktioner, har mutationer tendens til at forårsage en krusningsvirkning i hele cellen. Selvom mutationer er tekniske fejl, kan en meget sjælden mutation udstyre cellen med en gavnlig egenskab. Faktisk er de makroeffekter af evolution der kan tilskrives af det akkumulerede resultat af gavnlige mikroskopiske mutationer over mange generationer.

Den enkleste og mest almindelige type nukleinsyremutation er en punktmutation, som erstatter en base med en anden ved et enkelt nukleotid.

Ved at tælle antallet af forskelle mellem to homologe DNA-strenge taget fra forskellige genomer med en fælles forfader, får vi en måling af det minimale antal punktmutationer, der kunne have fundet sted på den evolutionære vej mellem de to tråde.

Dette kaldes 'Hamming afstanden'.

Det findes ved at sammenligne to DNA-tråde og tælle hvor mange af nukleotiderne der er forskellige fra deres ækvivalente i den anden streng.
```
 GAGCCTACTAACGGGAT 
 CATCGTAATGACGGCCT 
 ^ ^ ^  ^ ^    ^^ 
```
Hammingafstanden mellem disse to DNA-tråde er 7.
### Udførelsesnote:
Hammings afstanden er kun defineret for sekvenser med ens længde. Det betyder, at hvert sprog på baggrund af definitionen kan håndtere at få sekvenser af samme længde forskelligt.
### Læringsmål
*  loop
*  if/else  
<http://exercism.io/exercises/python/hamming>

## Word Count
Given a phrase, count the occurrences of each word in that phrase.
Tæl forekomsten af hvert ord i en sætning.  
F.eks. med denne sætning `"olly olly in come free"`
```
olly: 2
in: 1
come: 1
free: 1
```
### Læringsmål
*  loop
*  dict (Dictionary, en slag assosiativt-array)
*  upper/lower-case
*  if/else

<http://exercism.io/exercises/python/word-count>

## Gigasecond
Calculate the moment when someone has lived for 10^9 seconds.
Udregn det tidspunkt hver en har levet i 10^9 sekunder.  
Et gigasekund er 10^9 (1.000.000.000 en miliard) sekunder.
### Læringsmål
*  datetime objektet

### Sørens Note
Jeg synes beskrivelsen her er _noget_ kort og upræcis, derfor vil jeg anbefale også at læse testscriptet på (<http://exercism.io/exercises/python/gigasecond/test-suite>), selvom du måske ikke har fået undervisning i hvordan sådan et virker. Det er linjerne med `self.assertEqual(` og efterfølgende kald af `add_gigasecond(...)` og derefter de værdier der forventes at funktionen returnerer. 

Se mere <http://exercism.io/exercises/python/gigasecond>

## Bob
Bob er en mangelfulde teenager. I samtalen er hans svar meget begrænsede.

Bob svarer 'Sure'. hvis du spørger ham et spørgsmål.

Han svarer 'Whoa, chill out!' hvis du råber på ham.

Han siger 'Fine'. Be that way! " hvis du adresserer ham uden faktisk at sige noget.

Han svarer 'Whatever'. til noget andet.

## Run Length Encoding
Implement run-length encoding and decoding.

## Meetup
Calculate the date of meetups.

## Rotational Cipher
Create an implementation of the rotational cipher, also sometimes called the Caesar cipher.
## Difference Of Squares
Find the difference between the square of the sum and the sum of the squares of the first N natural numbers.
## Anagram
Given a word and a list of possible anagrams, select the correct sublist.
## Allergies
Given a person's allergy score, determine whether or not they're allergic to a given item, and their full list of allergies.
## Series
Given a string of digits, output all the contiguous substrings of length `n` in that string.
## Robot Simulator
Write a robot simulator.
## Sieve
Use the Sieve of Eratosthenes to find all the primes from 2 up to a given number.
## Atbash Cipher
Create an implementation of the atbash cipher, an ancient encryption system created in the Middle East.
## Sum Of Multiples
Given a number, find the sum of all the multiples of particular numbers up to but not including that number.
## Acronym
Convert a long phrase to its acronym
## Say
Given a number from 0 to 999,999,999,999, spell out that number in English.
## Largest Series Product
Given a string of digits, calculate the largest product for a contiguous substring of digits of length n.
## Kindergarten Garden
Given a diagram, determine which plants each child in the kindergarten class is responsible for.
## Grade School
Given students' names along with the grade that they are in, create a roster for the school
## Flatten Array
Take a nested list and return a single list with all values except nil/null
## Roman Numerals
Write a function to convert from normal numbers to Roman Numerals.
## Space Age
Given an age in seconds, calculate how old someone is in terms of a given planet's solar years.
## Grains
Calculate the number of grains of wheat on a chessboard given that the number on each square doubles.
## Luhn
Given a number determine whether or not it is valid per the Luhn formula.
## Etl
We are going to do the `Transform` step of an Extract-Transform-Load.
## Prime Factors
Compute the prime factors of a given natural number.
## Pig Latin
Implement a program that translates from English to Pig Latin
## Simple Cipher
Implement a simple shift cipher like Caesar and a more secure substitution cipher
## Scrabble Score
Given a word, compute the scrabble score for that word.
## Crypto Square
Implement the classic method for composing secret messages called a square code.
## Sublist
Write a function to determine if a list is a sublist of another list.
## Pythagorean Triplet
There exists exactly one Pythagorean triplet for which a + b + c = 1000. Find the product a * b * c.
## Circular Buffer
A data structure that uses a single, fixed-size buffer as if it were connected end-to-end.
## Robot Name
Manage robot factory settings.
## Matrix
Given a string representing a matrix of numbers, return the rows and columns of that matrix.
## Rail Fence Cipher
Implement encoding and decoding for the rail fence cipher.
## Nth Prime
Given a number n, determine what the nth prime is.
## Saddle Points
Detect saddle points in a matrix.
## Beer Song
Produce the lyrics to that beloved classic, that field-trip favorite: 99 Bottles of Beer on the Wall.
## Perfect Numbers
Determine if a number is perfect, abundant, or deficient based on Nicomachus' (60 - 120 CE) classification scheme for natural numbers.
## Secret Handshake
Given a decimal number, convert it to the appropriate sequence of events for a secret handshake.
## Twelve Days
Output the lyrics to 'The Twelve Days of Christmas'
## Palindrome Products
Detect palindrome products in a given range.
## Bracket Push
Make sure the brackets and braces all match.
## Minesweeper
Add the numbers to a minesweeper board
## Queen Attack
Given the position of two queens on a chess board, indicate whether or not they are positioned so that they can attack each other.
## Wordy
Parse and evaluate simple math word problems returning the answer as an integer.
## Phone Number
Clean up user-entered phone numbers so that they can be sent SMS messages.
## Ocr Numbers
Given a 3 x 4 grid of pipes, underscores, and spaces, determine which number is represented, or whether it is garbled.
## House
Output the nursery rhyme 'This is the House that Jack Built'.
## Triangle
Determine if a triangle is equilateral, isosceles, or scalene.
## Transpose
Take input text and output it transposed.
## Poker
Pick the best hand(s) from a list of poker hands.
## Zebra Puzzle
Solve the zebra puzzle.
## Rectangles
Count the rectangles in an ASCII diagram.
## Binary Search
Implement a binary search algorithm.
## List Ops
Implement basic list operations
## Book Store
To try and encourage more sales of different books from a popular 5 book series, a bookshop has decided to offer discounts of multiple-book purchases.
## Linked List
Implement a doubly linked list
## Diamond
Given a letter, print a diamond starting with 'A' with the supplied letter at the widest point.
## Variable Length Quantity
Implement variable length quantity encoding and decoding.
## All Your Base
Convert a number, represented as a sequence of digits in one base, to any other base.
## Clock
Implement a clock that handles times without dates.
## Grep
Search a file for lines matching a regular expression pattern. Return the line number and contents of each matching line.
## Word Search
Create a program to solve a word search puzzle.
## Alphametics
Write a function to solve alphametics puzzles.
## Tournament
Tally the results of a small football competition.
## Scale Generator
Generate musical scales, given a starting note and a set of intervals.
## Protein Translation
Translate RNA sequences into proteins.
## Change
Correctly determine change to be given using the least number of coins
## Two Fer
Create a sentence of the form "One for X, one for me."
## Collatz Conjecture
Calculate the number of steps to reach 1 using the Collatz conjecture