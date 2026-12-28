# Lab 02 - Answers

## In the lab

**Part 1.** Which line fails, and is it at compile time or at run time?

- My prediction: Line 12 will fail at run time
- What happened:I
t ran, printed "Name: Sara", then threw ClassCastException on line 12 (Integer cannot be cast to String). After making Box generic, the mistake is caught at compile time: "Type mismatch: cannot convert from Integer to String".

**Part 3.** What does the compiler say when `max` has no bound, and why?
"The method compareTo(T) is undefined for the type T". T has no bound, so it could be any type, and not every object has compareTo.

**Part 4.** Why does Java refuse to pass a `List<Integer>` to `sum(List<Number>)`?

- My prediction: It will not compile.
- After the experiment:
A List<Integer> is not a subtype of List<Number>. If Java allowed it, numbers.add(3.14) would put a Double into a list of Integers. With List<? extends Number> the call works, but add is rejected because the real element type is unknown.

## At home

**Q1.** Compiler message for the wrongly ordered pipeline, and what it means:

**Q2.** Why does `then` need its own type parameter `S`? Why is `R` not enough?

**Q3.** What would go wrong if `then` changed the current pipeline and returned `this`?

**Q4.** The `List<Transformer<?, ?>>` design: where is a cast needed, and what is lost?
