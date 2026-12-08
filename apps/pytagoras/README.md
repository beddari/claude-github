# Pytagoras

An interactive quiz on Pythagoras' theorem for 9th grade (9. trinn) in the
Norwegian school, in Norwegian. Three levels: easy, medium and hard, the
last about grade 5. Five sets of five questions: three sets on the easy
level, one on each of the others. One `index.html` with no build step. Its
page in the drawer is [plug/index.html](plug/index.html).

## What you get

- Three levels: 1 Lett, 2 Middels, 3 Vanskelig.
- Five sets of five questions. The front page shows every set by level,
  with its name, what it covers and your best score.
- Five kinds of question: click a side in the drawing, multiple choice,
  choose all that fit, true or false, and type a number.
- An SVG drawing with 23 of the 25 questions: triangles, a square on the
  hypotenuse, a ladder, a window, a bike trip on a map, a wall corner, a
  TV screen, a slide, a rectangle, a coordinate grid, a box and a square.
- A hint for every question, and the calculation after every answer.
- After a set, a button to the next set: the next one on the level, then
  the first set of the next level.
- The best score of each set, kept in localStorage under
  `pytagoras:best`. The first set of a level has the key of the level, `0`,
  `1` or `2`, as before the levels had sets; the others have
  `LEVEL-SET`, such as `0-1`.

## Run it

```sh
task pytagoras:serve        # http://127.0.0.1:8000/
```

The page also works opened straight from disk.

| Task | What it does |
|---|---|
| `task pytagoras:serve` | Serve this folder at http://127.0.0.1:8000/; `PORT` changes the port |
| `task pytagoras:ci` | Check that `index.html` has 3 levels, 5 questions in every set and all 5 kinds |

`task pytagoras:ci` prints:

```
index.html OK (3 levels, 5 sets, 25 questions, 5 types)
```

It does not run a browser. Every question in every set was answered right
once in headless Chromium, with no errors in the console.

## The questions

| Level | Set | Question | Kind | Answer |
|---|---|---|---|---|
| 1 | 1 Grunnlaget | Click the hypotenuse | click | the side opposite the right angle |
| 1 | 1 Grunnlaget | What the theorem says | multiple choice | a² + b² = c² |
| 1 | 1 Grunnlaget | Legs 3 and 4 | number | 5 cm |
| 1 | 1 Grunnlaget | It holds in every triangle | true or false | false |
| 1 | 1 Grunnlaget | Legs 6 and 8 | number | 10 cm |
| 1 | 2 Begreper og regning | Which of three triangles has a right angle | multiple choice | B, the 90° one |
| 1 | 2 Begreper og regning | The square on the hypotenuse is 49 cm² | number | 7 cm |
| 1 | 2 Begreper og regning | The hypotenuse is always the longest side | true or false | true |
| 1 | 2 Begreper og regning | Legs 8 and 15 | number | 17 cm |
| 1 | 2 Begreper og regning | Which sides are legs, in a turned triangle | choose all | m and t |
| 1 | 3 I hverdagen | Diagonal of a window, 80 × 60 cm | number | 100 cm |
| 1 | 3 I hverdagen | 5 km north, then 12 km east: distance from start | multiple choice | 13 km |
| 1 | 3 I hverdagen | Wall corner measured 12, 9 and 15 dm is square | true or false | true |
| 1 | 3 I hverdagen | Which calculation gives a TV's diagonal, 120 × 50 cm | multiple choice | √(120² + 50²) |
| 1 | 3 I hverdagen | A slide from a 1,2 m ladder that ends 1,6 m out | number | 2 m |
| 2 | 1 Kateter og praksis | Hypotenuse 13, leg 5 | number | 12 cm |
| 2 | 1 Kateter og praksis | Which are right triangles | choose all | 5-12-13 and 8-15-17 |
| 2 | 1 Kateter og praksis | Ladder 5 m, foot 1,4 m out | number | 4,8 m |
| 2 | 1 Kateter og praksis | Diagonal of 12 × 9 | number | 15 cm |
| 2 | 1 Kateter og praksis | Distance A(1, 2) to B(7, 10) | multiple choice | 10 |
| 3 | 1 Flere steg | Height of an equilateral triangle, side 10 | number | 8,7 cm, ± 0,06 |
| 3 | 1 Flere steg | Space diagonal of 12 × 4 × 3 | number | 13 dm |
| 3 | 1 Flere steg | Area, sides 13, 13 and 10 | number | 60 cm² |
| 3 | 1 Flere steg | Area of a square with diagonal 10 | multiple choice | 50 cm² |
| 3 | 1 Flere steg | Legs x and 2x, hypotenuse 10, area | number | 20 cm² |

The three easy sets ask different things. Set 1 names the sides and uses
the theorem. Set 2 is about the words and the squares: which angle is
right, which sides are legs, and what c² means. Set 3 puts the theorem in
everyday things. No two easy questions use the same measurements.

## Add a set

A level's sets are in `LEVELS` in `index.html`, under `sets`. A set has a
`name`, an `about` line for the front page, and five `questions`. Add it
to the end of a level's `sets`, so the best scores already saved keep
their sets. `task pytagoras:ci` fails when a set does not have five
questions.

## How it is built

```
index.html      the whole quiz: markup, style, drawings and questions
plug/           the wire's page in the drawer
bin/ci          counts the levels, sets, questions and kinds
Taskfile.yml    the tasks
```
