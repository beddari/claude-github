# Pytagoras

An interactive quiz on Pythagoras' theorem for 9th grade (9. trinn) in the
Norwegian school, in bokmål, nynorsk or English. Three levels: easy, medium and hard, the
last about grade 5. Three sets of five questions on each level, and a
challenge on why the theorem holds: an interactive figure you drag, and
five questions on the proof. 50 questions in all. One `index.html` with no
build step. Its page in the drawer is [plug/index.html](plug/index.html).

## What you get

- Three levels: 1 Lett, 2 Middels, 3 Vanskelig.
- Nine sets of five questions, three on each level. The front page shows
  every set by level, with its name, what it covers and your best score.
- Utfordring, "Hvorfor stemmer det?": Utforsk beviset, and a set of five
  questions on the proof, from 8th grade. See [The proof](#the-proof).
- Five kinds of question: click a side in the drawing, multiple choice,
  choose all that fit, true or false, and type a number.
- An SVG drawing with 48 of the 50 questions: triangles, a square on the
  hypotenuse, a ladder, a window, a bike trip on a map, a wall corner, a
  TV screen, a slide, a flagpole, a rectangle, a rhombus, a trapezoid, a
  coordinate grid, a box, a cone, a pyramid, a floor, a square in a circle,
  a cube, and the figures of the proof.
- A hint for every question, and the calculation after every answer.
- A calculator, Regnehjelp, on every question with numbers, closed until
  the pupil opens it. The pupil chooses whether to find the hypotenuse or a
  leg and which number goes where; the page shows every step, such as
  c² = 3² + 4² = 9 + 16 = 25 and c = √25 = 5, and can put the result in the
  answer. It is not on the click-the-figure questions or in the proof set,
  which is all letters.
- One screen per question: from 900 px wide the figure is on the left and
  the question, answer and explanation on the right, and the figure is
  never taller than the window. At 1366 × 650, a laptop window, all 50
  questions fit before the answer and 49 with the explanation shown; the
  last proof question, with its algebra, scrolls about 80 px. On a phone the
  figure is at most 40 % of the screen, and the explanation scrolls into
  view after the answer.
- Every text in bokmål, nynorsk and English. See [Languages](#languages).
- A link from five questions to the step of the proof that explains them,
  and back to the next question.
- After a set, a button to the next set: the next one on the level, then
  the first set of the next level.
- The best score of each set, kept in localStorage under
  `pytagoras:best`. The first set of a level has the key of the level, `0`,
  `1` or `2`, as before the levels had sets; the others have
  `LEVEL-SET`, such as `0-1`.

## The proof

Utforsk beviset is one right triangle shown three ways. You drag the two
blue points to set the legs a and b, whole numbers from 1 to 6, or move a
point with the arrow keys. Every figure and number follows.

Each step draws on a fixed canvas with a point at every unit, so a
triangle with legs 3 and 4 is drawn smaller than one with legs 6 and 6, and
the points snap to whole units. Steps 2 and 3 use 20 × 20 units. Step 1
only needs 6 × 6, so it uses 10 × 10: the same paper, seen closer. Step 2 sets the limit:
the square on a and the square on the hypotenuse side by side take
a + (a + b) units, which is 18 at 6 and 6. Below 2 or 3 units a square has
no room for its area label; the line under the figure always has the
numbers.

| Step | What it shows | The idea |
|---|---|---|
| 1 Halvt rektangel | The triangle and a copy turned round fill a rectangle a × b, with a unit grid | The triangle is half a rectangle: area a · b / 2. With a = b it is half a square |
| 2 Kvadratene på sidene | A square on each side, all three on the same squared paper: one unit grid that runs the same way everywhere, so the tilted square on the hypotenuse cuts across it, whole squares and pieces. The orange outline marks the hypotenuse | The squares on the legs make the square on the hypotenuse. With a = b the diagonals cut them into halves of squares: 2 + 2 = 4, the figure from Plato's Meno |
| 3 Beviset: flytt trekantene | Four triangles in a square with side a + b; a button slides them | In place 1 the square c² is left; in place 2 the triangles make two rectangles a × b and a² + b² is left |

Step 3 is where the two first ideas meet: the triangles are halves of
rectangles, and what is left is the sums of squares. The triangles only
slide, they never turn, so it is plain that they are the same four.

The set Beviset is the same proof with algebra, as one chain on one figure:
examples are not a proof; the triangle is half a rectangle, so its area is
ab/2; the shape in the middle is a square, so its area is c²; the outermost
square has the area (a + b)² from its side and 4 · ab/2 + c² from its
pieces; and setting the two equal leaves a² + b² = c². The figures of the
set say only letters, c², ab/2, a and b, as the questions do; the explorer,
where the pupil picks the numbers, shows numbers. The last question links
to step 3 of the explorer, the same proof without algebra.

The proof is reached three ways: the button "Hvorfor stemmer det?" under
the formula on the front page, the Utfordring part at the end of the front
page, and a link "Se hvorfor" in the answer to five questions. The link
opens the step that explains the question, and "Tilbake til oppgaven"
goes on to the next question with the score kept.

| Question | Opens |
|---|---|
| Nivå 1, set 1: what the theorem says | 2 Kvadratene på sidene |
| Nivå 1, set 2: the square on the hypotenuse is 49 cm² | 2 Kvadratene på sidene |
| Nivå 2, set 1: which side lengths make a right triangle | 2 Kvadratene på sidene |
| Nivå 3, set 1: the area of an isosceles triangle | 1 Halvt rektangel |
| Nivå 3, set 1: legs x and 2x, the area | 1 Halvt rektangel |

Dragging, the arrow keys and the slide were tested with a mouse and a
keyboard in headless Chromium. Touch was not tested on a real tablet or
phone.

## Languages

The front page has three buttons: Bokmål, Nynorsk and English. The choice
applies to every text: the questions, hints, explanations, buttons, the
figures and their labels for screen readers, and the explorer.

| Language | Code | Style | Decimals |
|---|---|---|---|
| Bokmål | `nb` | The original texts | comma, 4,8 |
| Nynorsk | `nn` | Modern nynorsk as in lower secondary school books: kva, kor, ikkje, høgd, omkrins, trekantar, likningar | comma, 4,8 |
| English | `en` | British school English: right-angled triangle, legs, trapezium, maths | point, 4.8 |

The page starts in the language given by `?lang=nb`, `?lang=nn` or
`?lang=en` in the address, then the one chosen last, kept in localStorage
under `pytagoras:lang`, then bokmål. A teacher can share a link such as
`https://beddari.github.io/claude-github/apps/pytagoras/?lang=nn`. A number
answer takes a comma or a point in every language.

The translations were written for this quiz and checked by playing every
question in all three languages in headless Chromium, with a scan for
bokmål words in nynorsk and Norwegian letters in English. No teacher has
read them yet.

## Run it

```sh
task pytagoras:serve        # http://127.0.0.1:8000/
```

The page also works opened straight from disk.

| Task | What it does |
|---|---|
| `task pytagoras:serve` | Serve this folder at http://127.0.0.1:8000/; `PORT` changes the port |
| `task pytagoras:ci` | Check that `index.html` has 3 levels, 5 questions in every set, all 5 kinds, and every text in nb, nn and en |

`task pytagoras:ci` prints:

```
index.html OK (3 levels, 10 sets, 50 questions, 5 types, 206 texts in nb, nn and en)
```

It does not run a browser. Every question in every set was answered right
once in each language in headless Chromium, with no errors in the console.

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
| 2 | 2 Sjekk og mål | Hypotenuse 41, leg 9 | number | 40 cm |
| 2 | 2 Sjekk og mål | Sides 10, 24 and 26 make a right triangle | true or false | true |
| 2 | 2 Sjekk og mål | Wire from the top of a 6 m flagpole to 2,5 m out | number | 6,5 m |
| 2 | 2 Sjekk og mål | Perimeter, legs 15 and 20 | multiple choice | 60 cm |
| 2 | 2 Sjekk og mål | Sides 20, 21 and 29, not to scale: click the hypotenuse | click | the 29 cm side |
| 2 | 3 Figurer og koordinater | Distance A(2, 1) to B(7, 4), one decimal | number | 5,8, ± 0,06 |
| 2 | 3 Figurer og koordinater | Which give the diagonal of a 4 cm square | choose all | √(4² + 4²), √32 and about 5,7 cm |
| 2 | 3 Figurer og koordinater | Perimeter of a rhombus with diagonals 32 and 24 | number | 80 cm |
| 2 | 3 Figurer og koordinater | Area of a rectangle 12 cm high with diagonal 37 | multiple choice | 420 cm² |
| 2 | 3 Figurer og koordinater | Legs 5 and 5 give a hypotenuse of 10 | true or false | false |
| 3 | 1 Flere steg | Height of an equilateral triangle, side 10 | number | 8,7 cm, ± 0,06 |
| 3 | 1 Flere steg | Space diagonal of 12 × 4 × 3 | number | 13 dm |
| 3 | 1 Flere steg | Area, sides 13, 13 and 10 | number | 60 cm² |
| 3 | 1 Flere steg | Area of a square with diagonal 10 | multiple choice | 50 cm² |
| 3 | 1 Flere steg | Legs x and 2x, hypotenuse 10, area | number | 20 cm² |
| 3 | 2 Algebra og former | Legs 6 and x, hypotenuse x + 2: find x | number | 8 |
| 3 | 2 Algebra og former | Which expression gives the height of an equilateral triangle with side s | multiple choice | √(s² − (s/2)²) |
| 3 | 2 Algebra og former | Area of an isosceles trapezoid, sides 5 and 23, legs 15 | number | 168 cm² |
| 3 | 2 Algebra og former | Sides 1, √3 and 2 make a right triangle | true or false | true |
| 3 | 2 Algebra og former | Height of a cone, radius 7, slant 25 | number | 24 cm |
| 3 | 3 Rom og modeller | Pyramid, base 16 m, height 15 m: top to the middle of a base edge | number | 17 m |
| 3 | 3 Rom og modeller | A 6,5 m ladder's foot slides from 2,5 m to 3,5 m: how far the top drops | multiple choice | about 0,5 m |
| 3 | 3 Rom og modeller | A 2,6 m pole lies flat on a 2 × 1,6 m floor | true or false | false |
| 3 | 3 Rom og modeller | Radius of the circle around a square with side 8, one decimal | number | 5,7 cm, ± 0,06 |
| 3 | 3 Rom og modeller | Cube with side 1: face diagonal f and space diagonal r | choose all | f = √2 and r = √3 |
| Utfordring | 1 Beviset | 3-4-5, 6-8-10 and 5-12-13 prove it for every right triangle | true or false | false: examples are not a proof |
| Utfordring | 1 Beviset | Area of a triangle that is half a rectangle a × b | multiple choice | a · b / 2 |
| Utfordring | 1 Beviset | Why the shape in the middle has right angles | multiple choice | α + β = 90°, and a straight line is 180° |
| Utfordring | 1 Beviset | The area of the outermost square, in two ways | choose all | (a + b)² and 4 · ab/2 + c² |
| Utfordring | 1 Beviset | Set the two equal and simplify | multiple choice | a² + b² = c² |

The three sets on a level ask different things, and no two questions on a
level use the same triangle.

| Level | Set 1 | Set 2 | Set 3 |
|---|---|---|---|
| 1 Lett | Names the sides and uses the theorem | The words and the squares: which angle is right, which sides are legs, what c² means | The theorem in everyday things |
| 2 Middels | A leg from the hypotenuse, and practical problems | Whether a triangle is right, decimals, perimeter, a figure not to scale | Coordinates, square, rhombus and rectangle |
| 3 Vanskelig | Problems in several steps | Algebra: an equation, an expression in s, square roots, a trapezoid, a cone | Solids and models: a pyramid, a sliding ladder, a pole in a room, a circle, a cube |

## Add a set

A level's sets are in `LEVELS` in `index.html`, under `sets`. A set has a
`name`, an `about` line for the front page, and five `questions`. Every
text is an object with all three languages, `{ nb: "…", nn: "…", en: "…" }`,
and `options` is one with a list in each. Add the set to the end of a
level's `sets`, so the best scores already saved keep their sets.
`task pytagoras:ci` fails when a set does not have five questions, or when
a text is missing a language.

## How it is built

```
index.html      the whole quiz: markup, style, drawings and questions
plug/           the wire's page in the drawer
bin/ci          counts the levels, sets, questions and kinds
Taskfile.yml    the tasks
```
