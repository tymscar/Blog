---
title: "I Did Advent of Code in Racket, a Language With 66 Kinds of For Loop"
date: "2026-12-17T00:00:00+00:00"
author: "Oscar Molnar"
authorTwitter: "tymscar"
tags:
  - racket
  - advent-of-code
  - lisp
  - scheme
  - functional-programming
keywords:
  - racket
  - advent of code
  - lisp
  - scheme
  - drracket
  - for/fold
  - named let
description: "My first proper Lisp, learned over 12 days of Advent of Code. What I found cool, weird and missing in Racket, from its 66 for loop variants to memoisation in one call."
images:
  - /racketadventofcode2026/og-card.png
showFullContent: false
readingTime: true
hideComments: true
draft: false
---

<img src="/racketadventofcode2026/events.png" alt="My Advent of Code stars" style="display: block; width: 100%; max-width: 360px; margin: 0 auto;">

One of my annual habits that I am looking forward to is Advent of Code. If you have lived under a software engineering rock (those are less heavy and much more livable than normal rocks), Advent of Code is an annual event that used to run for 25 days, but now runs for 12 days starting on the 1st of December each year, and you get increasingly harder puzzles each day. It's the perfect venue to learn a new language or paradigm.

If you want to read my previous year's writeup on Gleam, you can find it here: [Gleam](/posts/gleamaoc2025/).

I have heard about Lisp, who hasn't? I have used it a couple of minutes here and there configuring Emacs, who hasn't? (Ok, don't answer that one). But I've never properly used it. I knew about [homoiconicity](https://en.wikipedia.org/wiki/Homoiconicity) and I have heard about [Paul Graham's posts about Lisp](https://paulgraham.com/lisp.html), but I wanted a taste for myself.

The thing with Lisp is that there are a lot of variants of it. The one I picked was [Racket](https://racket-lang.org/). Why? I don't think I have a satisfactory answer. It just was the one that was always there in my mind, it's mature, it has everything I need to be able to try it out. I was also thinking about [Janet Lisp](https://janet-lang.org/), but honestly I was just afraid I would need something specific down the line that wasn't there and it would just be annoying. I don't think that would've actually happened now in retrospect, but that was my logic.

One thing I can say for sure is that I was WAY slower. It took me sometimes an hour to just read the docs and understand everything I had at my disposal before doing anything more than just parsing the input. Could I have used an AI for that? Sure, but then what's the point? The way learning works is that you need to put in the elbow grease.

Doing the problems, I ended up writing each day's solution on Reddit in a comment, like everyone else, but I would also add a couple of things I found cool, weird, missing, fascinating, or anything in between about Racket for the particular day. This blogpost is a collection of those with extra thoughts.

That being said, I will NOT go one by one through my days. If you want that, you can find my solutions [here](https://github.com/tymscar/Advent-Of-Code/tree/master/2026/racket/src). I will however show you day 1 because it will exemplify what Racket looks like.

## Day 1, the whole thing

This is my entire solution for day 1 part 1.

```racket
#lang racket

(define input (map string->number (file->lines "input.txt")))

(define counts
  (for/fold ([acc (hash)])
            ([line input])
    (hash-update acc line add1 0)))

(define top3
  (take (sort (hash->list counts) > #:key cdr) 3))

(apply * (map car top3))
```

Count how many times each number shows up, take the top 3, and multiply them together to get your solution. It's day 1, so don't expect anything super hard. But set the problem itself aside for a moment and take in that Lisp!

If you have never seen Lisp before, a few things come up instantly. Parentheses everywhere, and [Polish notation](https://en.wikipedia.org/wiki/Polish_notation), so instead of `add(1,2,3)` like in basically every language, you do `(add 1 2 3)`. Yes, the function name is chilling next to the arguments in the same list as everything else. Hence <span style="color: var(--accent); font-weight: bold;">LIS</span>t <span style="color: var(--accent); font-weight: bold;">P</span>rocessor.

But those are simple syntactic differences. I don't want to waste too much time on those. I want to spend time on the meat and potatoes of what I found interesting about Racket.

First of all, `#lang racket`. What? Is this the Unix shell with `#!/usr/bin/env bash`? Actually MUCH closer than you might think.
It tells the interpreter what the syntax of the file is going to be, but it also includes what libraries you want preincluded.

For example, you could do `racket/base` instead and it includes fewer things by default, or do `datalog` instead of `racket` and the language doesn't even look close to Racket. There's even `typed/racket` which, yes, adds a type checker...

Another cool thing is `define`. It's a macro and you use it to define variables, like `(define a 10)` which is your normal `int a = 10`, but you can also do `(define (add a b) (+ a b))` which is your:

```c
int add(int a, int b){
    return a + b;
}
```

Another thing that tripped me up while reading the docs for my day 1 were things like `file->lines` or `string->number`. Are they like a namespace thing? Nope. It's much easier. They are a convention. Nothing special syntactically. If you have something that transforms a into b, you call it `a->b`. If you have a predicate, you do `predicate?`. If you have one of the million and one variants of a for loop, you call it `for/variant`. It's neat once you understand it, and it makes it easy to predict what the name of something you are looking for is.

There's one more conventional thing that I found weird. `( )` parentheses and `[ ]` parentheses are the same. You can use them in the same places, they do the same, they are the same. It's just convention to use the square ones when you bind variables, such as inside the fold in my code. What made this weirder? Well, `[ ]` means something else in the docs. It means `this is optional`. For example:

```racket
(range start end [step]) → list?
start : real?
end : real?
step : real? = 1
```

In this case it's easy to quickly realise it means that, but what about here:

```racket
(sort lst
      less-than?
      [#:key extract-key
       #:cache-keys? cache-keys?]) → list?

lst : list?
less-than? : (any/c any/c . -> . any/c)
extract-key : (or/c #f (any/c . -> . any/c)) = #f
cache-keys? : boolean? = #f
```

Well, I actually needed sort and I learned that in Racket, one of the optional arguments, as you can see, is `#:key`. It basically gives you what you want to compare against when it comes to the list. That's super powerful, so I found it quite neat, but I did miss Kotlin's `sortedBy`.

Also, there's no `sum` or `product` in the standard lib. Sure, you can just `(apply * list)`, which is kind of nuts if you think about it. You can apply any function to a list and as long as the function accepts the arguments it just works. That was pretty magical.

## The `for` loops

The thing that shows up the most in my notes is the `for` loops.

It's actually kind of crazy. Normally in most languages you have the for loop we all know and love from C, from a couple of years before the building of the pyramids:

```c
for(definition; stop reason; change)
```

We also know the while and sometimes do while, which are more or less the same, and the functional foreach equivalents, but you can count the variants on one hand. Racket has 66 variants. No, I am not joking. It's insane. But the beauty of it is that they all build on the same idea. `for/list` gives you a list. `for/sum` adds things up and gives you a number. `for/hash` builds you a hash map. And `for/fold` is the one underneath them all from what I gather.

In my 12 days I used 13 different variants of it, and I never used a plain `for`. There is a quite beautiful isomorphism between their ideas and I think it's hard to put into words without you trying it out, but I will give it a go.
Imagine you have a list of numbers, and you want to have a list of booleans telling you if the numbers are odd. You want a list, you use `for/list`:

```racket
(for/list ([i '(1 2 3 4 5)])
  (odd? i))

;; This would give you '(#t #f #t #f #t)
```

But then you realise, wait a second, you actually wanted a hashmap from the number to the boolean based on if it's odd or not. You literally just change `list` to `hash` and instead of returning a boolean you return two values, the key for the hashmap and the value:

```racket
(for/hash ([i '(1 2 3 4 5)])
  (values i (odd? i)))

;; This would give you '#hash((1 . #t) (2 . #f) (3 . #t) (4 . #f) (5 . #t))
```

This is very common when writing code and you are super deep in a problem, and it's ergonomic and clean in Racket. I love it. There are all sorts of optional modifiers you can add to your loops, such as `#:when`, and they also move around between them. I think once you give it a go and you see what I mean, it opens up this interesting thing in your brain where you suddenly map all these algorithms onto each other.

### Many accumulators, one result

In a fold you can have any number of accumulators you want, and with `#:result` (one of those magical modifiers I just mentioned) you only export the one you care about at the end.

```racket
(for/fold ([position 0]
           [total_distance 0]
           #:result total_distance)
          ([instruction directions])
  (define curr_distance (distance position instruction))
  (values (modulo (+ position curr_distance) 6) (+ total_distance curr_distance)))
```

`position` is only there to help along the way. `total_distance` is the answer.

Where was this all my life?

In Rust, for example, you would return both accumulators and pick one of them yourself at the end, like:

```rust
let total_distance = directions
    .iter()
    .fold((0, 0), |(position, total_distance), &instruction| {
        let curr_distance = distance(position, instruction);
        ((position + curr_distance) % 6, total_distance + curr_distance)
    })
    .1;
```

### Stopping early

Last year my favourite thing in Gleam was [`fold_until`](/posts/gleamaoc2025/#fold_until-is-my-favorite-thing-i-found), a fold you can bail out of.

In Racket that is just another magical modifier keyword inside the loop. It is called `#:break`.

```racket
(define (is-valid-barcode? barcode len total_length)
  (for/fold ([acc (string->list barcode)]
             [valid #t]
             #:result valid)
            ([i total_length])
    #:break (not valid)
    (define curr-colour (list-ref acc i))
    (cond
      [(not (valid-colour? curr-colour (list-ref acc (modulo i len)))) (values acc #f)]
      [(equal? curr-colour #\?) (values acc #t)]
      [else (values (list-set acc (modulo i len) curr-colour) #t)])))
```

The moment `valid` turns false, the loop stops.

### Idiomatic tricks

`for/first` is a super neat little trick. It gives you the first thing the loop produces and then it stops. Add a `#:when` and it becomes "find me the first one that passes".

```racket
(for/sum ([barcode input])
         (define min-ans (get-min-ans barcode))
         (define max-ans (length (string->list barcode)))
         (for/first ([i (in-range min-ans (+ 1 max-ans))]
                     #:when (is-valid-barcode? barcode i max-ans))
           i))
```

For every barcode, find the first length that is valid, and sum those up.

### Zip or nest

This one I found really strange at first, but then it grew on me.
If you give a loop like `for/sum` two clauses, it does not nest them. It runs them in parallel. It is basically a zip.

The ones with a `*`, like `for*/sum`, are the ones that nest. You could argue it should've been the other way around, like I did at first, but actually more often than not you default to zipping things.

This is the nested one, and it is how I parsed pretty much every grid this year:

```racket
(define tree-map
  (for*/hash ([(line i) (in-indexed input)]
              [(char j) (in-indexed line)])
    (values (cons i j) char)))
```

The zip one was also useful in this following case where, if you zip a list with its own `rest`, you get a pair of consecutive values.

```racket
(define stretches
  (for/list ([start cuts]
             [end (rest cuts)])
    (list start (sub1 end) (count-at ranges start))))
```

Run that on `1 2 3 4` and you zip it with `2 3 4`, so you end up with `1 2`, `2 3` and `3 4`.
Think about it. That's beautiful.

## Named let

Named let is amazingly cool.

You give a `let` a name, and then you can call that name from inside it. So you get a loop that calls itself, without having to define a helper function manually.

```racket
(define (which-step-generated index)
  (let loop ([step 0])
    (if (> (+ (/ (* step (+ step 1)) 2) (string-length seed)) index)
        step
        (loop (+ step 1)))))
```

10/10.

## Memoisation in one call

On the last day I had to memoise my results, otherwise it would have taken a bajillion years.

In Racket there's this interesting thing, `hash-ref!`, which is basically memoisation in one call. It looks up a key in a mutable hash. If it's there, you get it. If not, then it runs the function you give it, stores the result, and returns it. Another one of those things I wish I had before. Apparently Ruby also has this? I never really used Ruby in anger.

```racket
(define memo (make-hash))

(define (get-prices room depth)
  (hash-ref! memo
             (cons room depth)
             (λ ()
               ;; ...
               )))
```

Super weird, super cool.

## Pattern matching

Pattern matching is one of those things that once a language has it, you can't live without it. Loads of languages I like have it, Rust does, Gleam does, Kotlin does. Obviously Lisps do.

But again, it's interesting. There are multiple things you can match.

There is `match-define` where you basically define some values by pattern matching them.

```racket
(match-define (list a b) '(1 2))
```

From there on out `b` is 2. Cool. This is what we are used to.
But what about `match-lambda` then? (Or `match-λ`. Same identical thing. Racket lets you use the lambda sign in places where lambda appears most of the time and it's just nerdy and cool)

```racket
(define swap
  (match-lambda [(cons a b) (cons b a)]))
```

Same idea, but applied to a lambda, where instead of having to go through the whole rigmarole of defining a lambda, naming it, having named arguments, and a body, you skip all that, and you give it a list of args, and a body. You can even go more crazy and have multiple values for it, sort of like a switch statement, but with lambda bodies:

```racket
(define describe
  (match-lambda
    [(list)       "empty"]
    [(list x)     "one thing"]
    [(list x y)   "two things"]
    [_            "lots"]))

(describe '(1 2))   ; => "two things"
```

You can even run predicates inside the match. If this doesn't blow your mind, then I am not sure what could:

```racket
(define even-first
  (match-lambda
    [(list (? even? n) _) (format "even first: ~a" n)]
    [_ "something else"]))

(even-first '(4 x))   ; => "even first: 4"
(even-first '(3 x))   ; => "something else"
```

## Small things I liked

I thought it was weird there was no `negation` or `negate` or something in the standard lib. Then I realised `(- x)` does just that. Neat!

Characters have names. So you have your normal `#\a` for character `a` and so on (sure, looks a bit goofy, but whatever). But then you also have `#\newline`. Isn't that cool?

I knew about `car` and `cdr`, how they refer to the first and rest of a list, and how there's some historical explanation about some assembly in the early days of Lisp, but at some point I needed `cadr`. It exists, but also `first`, `second`, `third` and even up to `fifteenth` exist. And for those oldschool, you can use all sorts of combinations of car and cadr such as `cdaadr` or whatever. Yes, that exists.

## The strange bits

Not everything was smooth. These are the things that confused or annoyed me.

### Comparing and counting

Comparisons are strange. `=` is for numbers, `char=?` is for chars, and then `equal?` is for everything.

There is also no `!=`. You need to do `(not (equal? whatever))`. Is it a big deal? No. Is it weird? Yes.

Size is a similar situation. You need to remember `length`, `set-count`, `hash-count`, `vector-length` and `string-length`, and they all work on different things. `sequence-length` works on all of them, but surely you would expect `length` to be that one. I guess it is historical, like the `car` `cadr` thing.

### Sets

`set-equal?`, despite the name and despite the question mark, does not tell you if two sets are equal. It tells you if the values inside are compared with `equal?`. Ugh. What you want instead is `set=?`. This has to be one of the more confusing namings I've seen, and it makes me question how well the naming works there.

Lists also count as sets, which is super annoying, because you cannot mix them with actual sets. They are sets, but sort of a different kind of set.

```racket
> (set-union '(1 2) '(2 3))
'(3 1 2)
> (set-union '(1 2) (set 3))
in-list: contract violation
  expected: list?
  given: (set 3)
```

### Things I expected to be there

There is no `string-reverse`, so I wrote my own.

```racket
(define (string-reverse str)
  (list->string (reverse (string->list str))))
```

There is a `hash-set*` that sets several keys at once, but there is no `hash-update*` that updates several keys at once. I can probably write my own, but this is just such a weird omission. Historical again? Doubt it.

And in base Racket there is no heap. I used `(require data/heap)` for my Dijkstra, but that heap is mutable, so my priority queue was too. Good enough, and for this year I didn't have my self-imposed rule that everything had to be immutable and fully functional, but still not great.

### Instead of an error you sometimes (quite often) get false

Failures often return false instead of an error. `string->number` is a good example.

```racket
> (string->number "12a")
#f
```

So you end up debugging and going through things one by one until you find it, instead of getting an error that says exactly what failed to be converted. I'm sure this is much better in `typed racket` and I guess this is the hike I chose for myself, but I'm not happy with this design decision.

### How the REPL prints

The way the REPL prints things is a bit odd. You can get used to it very quickly, but when you start out and you try to solve a problem, things like this add friction to the process.

It usually prints a value with its constructor, such as `(set 1 2 3)`. But for historical (is this a pattern? maybe I could catch it with my own `match-excuse`) Lisp things like lists, instead of `(list 1 2 3)` you get `'(1 2 3)`.

And it is not consistent. If you put a set in a list, it uses the constructor for both, because otherwise the `'` would not work there.

```racket
> (list 1 2 3)
'(1 2 3)
> (set 1 2 3)
(set 1 2 3)
> (list (set 1 2))
(list (set 1 2))
```

## DrRacket

Racket comes with its own IDE, called DrRacket. It is super cool as an idea.

Some things in it are weird, though. You cannot press the up arrow to go through the REPL history. You need to press Esc and then P. Autocomplete is not on Tab, it is on Command+/. It doesn't have vim motions either. I have tried to install a plugin but it wasn't fully compatible, so I ended up just remembering the arcane keyboard combos for it.

And it does not have conditional breakpoints. Huge bummer.

You don't actually need to use it though. There are plugins for all sorts of editors that are apparently really good. I just wanted to play with it. I mean, it does look quite neat!

![DrRacket with my day 12 solution open](/racketadventofcode2026/drracket.png)

## Closing thoughts

All in all, I found Racket super fun and it scratched that corner of the brain I didn't even know was there. My biggest regret is not having to do any macros. I know that Lisp is huge for those. Maybe in the future. I think DSLs are also really fun in Lisp. Kotlin gets close, but Lisp is clearly better at them.

Advent of Code was also extremely fun as always. Eric did an amazing job with it and the moderation team on Reddit were top notch. Thank you again for a beautiful event where we can come, learn something new, and nerd out about weird languages.

If you want to look at the source for all 12 days, it is here:

https://github.com/tymscar/Advent-Of-Code/tree/master/2026/racket/src

See you next year! (or in a few weeks when I will write my next non Advent of Code blogpost!)

