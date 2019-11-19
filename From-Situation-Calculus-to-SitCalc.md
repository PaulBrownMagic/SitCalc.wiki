We use Situation calculus as described by Raymond Reiter in his book "Knowledge in Action".

# Situation Calculus Types

Situation Calculus is a typed-logic. It has action-types, fluent-types, situation-types and other types.

A **Situation** in which no actions have been taken is represented by `s0` by convention. Actions are prepended via the `do/2` predicate: `do(make_coffee, s0)`, `do(drink_coffee, do(make_coffee, s0))`, etc.

**Action**s are the things that are done, they can have any arity: `make_coffee`/`make(coffee)`/`make(coffee, 09:00)` etc.
Actions are considered as taking zero time, they are sequential and atomic. It is possible to deal with overlapping and actions with some duration by taking the beginning and ending of an action as the represented Actions: `do(end_whistle_a_tune, do(end_making_coffee, do(start_whistle_a_tune, do(start_making_coffee, s0))))`. The arity of actions is not restricted, so you can capture actor, location and time information within an action.

**Fluent**s are a relationship between some things and a situation. As such it's a predicate that takes a situation argument: `hot(coffee, Situation)`, `locatedIn(Thing, Location, Situation)`, `on_course(Ship, Situation)`. We'll determine whether they are true or not from the `Situation` argument, and if there are non-ground variable, with what ground values it will be true in for the `Situation` argument.

# Situation Calculus Predicates

There's 3 main predicates to Situation Calculus: `do/n`, `poss/n`, `holds/n`. We restrict the arities to `do/2`, `do/3`, `poss/2`, `holds/2` such that the queries become:

* `do(Action, Situation)`: represents the result of doing `Action` in `Situation`, it would be a function rather than a predicate, except it's never executed in SitCalc as such. However, it's possible to pass such a term to a language with functions to execute: `do(send_to_printer, do(sort_by(`ID`), do(open(`spreadsheet.ods`), s0)))`.
* `do(Action, StartSituation, NewSituation)`: `NewSituation` is the result of doing `Action` in `StartSituation`
* `poss(Action, Situation)`: `Action` is possible to do in `Situation`
* `holds(Fluent, Situation)`: The `Fluent` is true (holds) in the `Situation`, this let's us consider our fluents without the `Situation` argument: `hot(coffee)` and add the `Situation` back with `holds/2`: `holds(hot(coffee), Sit)`.

One advantage of `holds/2` is that it also can handle logical expressions: `holds(hot(coffee) V hot(tea), Sit)`.

# SitCalc Types

In Sitcalc the `Situation` is handled the same as in Situation Calculus, it's the same term: `do(Action, S) V S = s0`. This is done so that the Situation can be passed around as a term, persisted and restored, and mutation avoided.

An `Action` is an object that imports the `action` category. A `Fluent` is an object that imports the `fluent` category.

```
:- object(move(Thing, Destination),
    imports(action)).
:- end_object.
```

```
:- object(location(Thing, Location),
    imports(fluent)).
:- end_object.
```

# SitCalc Predicates

To convert from Situation Calculus predicates to SitCalc, take the first argument of the Situation Calculus predicate and make it the object called:

* `do(Action, S1, S2)` becomes `Action::do(S1, S2)`
* `poss(Action, Sit)` becomes `Action::poss(Sit)`
* `holds(Fluent, Sit)` becomes `Fluent::holds(Sit)`

There's one necessary exception to this, if the first argument of holds is a logical expression, such as `holds(hot(coffee) V hot(tea), Sit)`, then there is no single fluent to send the `holds/1` message to. Therefore, the additional `sitcalc` object, which contains predicates to manipulate the `Situation` term, akin to the `list` object in purpose, can handle this: `sitcalc::holds(hot(coffee) or hot(tea), Sit)`.

The operators provided for these queries are: `and`, `or`, `implies`, `equivalentTo`, `not`, where `not` is negation by failure.

When defining your actions and fluents you will need to define your own `poss/1` and `holds/1` predicates.