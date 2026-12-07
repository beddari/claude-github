# Pytagoras

An interactive quiz on Pythagoras' theorem for 9th grade (9. trinn) in the
Norwegian school, in Norwegian. Three levels of five questions: easy, medium
and hard, the last about grade 5. One `index.html` with no build step. Its
page in the drawer is [plug/index.html](plug/index.html).

## What you get

- Three levels: 1 Lett, 2 Middels, 3 Vanskelig.
- Five kinds of question: click a side in the drawing, multiple choice,
  choose all that fit, true or false, and type a number.
- An SVG drawing with 14 of the 15 questions: triangles, a ladder, a
  rectangle, a coordinate grid, a box and a square.
- A hint for every question, and the calculation after every answer.
- The best score of each level, kept in localStorage under
  `pytagoras:best`.

## Run it

```sh
task pytagoras:serve        # http://127.0.0.1:8000/
```

The page also works opened straight from disk.

| Task | What it does |
|---|---|
| `task pytagoras:serve` | Serve this folder at http://127.0.0.1:8000/; `PORT` changes the port |
| `task pytagoras:ci` | Check that `index.html` has 3 levels, 15 questions and 5 kinds |

`task pytagoras:ci` prints:

```
index.html OK (3 levels, 15 questions, 5 types)
```

It does not run a browser. Every question was answered right once in
headless Chromium, with no errors in the console.

## The questions

| Level | Question | Kind | Answer |
|---|---|---|---|
| 1 | Click the hypotenuse | click | the side opposite the right angle |
| 1 | What the theorem says | multiple choice | a² + b² = c² |
| 1 | Legs 3 and 4 | number | 5 cm |
| 1 | It holds in every triangle | true or false | false |
| 1 | Legs 6 and 8 | number | 10 cm |
| 2 | Hypotenuse 13, leg 5 | number | 12 cm |
| 2 | Which are right triangles | choose all | 5-12-13 and 8-15-17 |
| 2 | Ladder 5 m, foot 1,4 m out | number | 4,8 m |
| 2 | Diagonal of 12 × 9 | number | 15 cm |
| 2 | Distance A(1, 2) to B(7, 10) | multiple choice | 10 |
| 3 | Height of an equilateral triangle, side 10 | number | 8,7 cm, ± 0,06 |
| 3 | Space diagonal of 12 × 4 × 3 | number | 13 dm |
| 3 | Area, sides 13, 13 and 10 | number | 60 cm² |
| 3 | Area of a square with diagonal 10 | multiple choice | 50 cm² |
| 3 | Legs x and 2x, hypotenuse 10, area | number | 20 cm² |

To change a question, edit `LEVELS` in `index.html`. Each level has to
keep five questions, or `task pytagoras:ci` fails.

## How it is built

```
index.html      the whole quiz: markup, style, drawings and questions
plug/           the wire's page in the drawer
bin/ci          counts the levels, questions and kinds
Taskfile.yml    the tasks
```
