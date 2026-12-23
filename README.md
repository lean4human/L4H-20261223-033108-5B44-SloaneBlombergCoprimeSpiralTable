# The first ten thousand labels on the arm of Sloane’s coprime spiral that starts at two

## Original statement

Put $2,3,5,7$ clockwise in the upper right, lower right, lower left and upper left cells around one vertex of a square grid. Each number starts an arm. The arm starting at $2$ moves right one cell, down three, left five, up seven, then right nine, continuing clockwise with successive odd run lengths. Rotate this path about the common vertex by one, two and three clockwise quarter turns for the other arms.

Extend the arms one cell at a time in the repeating order $2,3,5,7$. At each new cell put the least integer greater than $1$ that has not been used anywhere on the grid and is coprime to every number already in a cell sharing an edge or corner with it.

Read the arm that starts at $2$, counting its starting cell as its first term. The first $10000$ terms match the second column of Lars Blomberg’s table linked in A257329. The target stores these terms in order in 100 rows, each containing 100 fields. Each field consists of three base-52 digits, most significant first, using A through Z for 0 through 25 and a through z for 26 through 51. For example, AAC denotes two. The first $57$ terms are

    2, 11, 13, 25, 21, 37, 27, 10, 39, 20, 71, 24
    85, 32, 95, 107, 115, 121, 125, 46, 145, 151, 155, 99
    167, 105, 181, 117, 197, 205, 211, 141, 223, 147, 76, 159
    86, 263, 72, 259, 135, 289, 30, 311, 60, 301, 94, 337
    116, 341, 343, 110, 359, 112, 237, 122, 389

Reading the four arms together gives the following first eight rounds, one round per row, including the starting cells.

    2, 3, 5, 7
    11, 4, 6, 9
    13, 17, 19, 23
    25, 29, 8, 15
    21, 31, 35, 14
    37, 41, 43, 47
    27, 49, 16, 12
    10, 33, 53, 59

## Source or original work

N. J. A. Sloane drew the diagram and entered A257329 in April 2015. Lars Blomberg supplied further terms and the table through term ten thousand.

## Definitions and assumptions

The grid is infinite in all directions. Each new label must differ from every earlier label, including labels on other arms.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

The four coprime spiral arms with no repeated labels

https://raw.githubusercontent.com/oeis/oeisdata/40ecb6c02197ffb0e02d362bfb872bcc77d8399b/seq/A257/A257329.seq

Paper 6b2b2e50ca2843b0b39958d5 / 4 / root

SHA-256: 4f5377c9067103a8d8ff1a55f8c804d8305db8a8d7216280919240b4b50561c9

OEIS A257329, revision thirteen, lines two to nine, eleven, thirteen and sixteen to eighteen, printed terms, diagram and full table for the arm starting at two

%S A257329 2,11,13,25,21,37,27,10,39,20,71,24,85,32,95,107,115,121,125,46,145,
%T A257329 151,155,99,167,105,181,117,197,205,211,141,223,147,76,159,86,263,72,
%U A257329 259,135,289,30,311,60,301,94,337,116,341,343,110,359,112,237,122,389
%N A257329 Construct spiral of numbers on square grid as in Comments; sequence gives terms along the "2" arm.
%C A257329 Place numbers 2,3,5,7 clockwise around a grid point (see illustrations in links). Divide grid into four spiral arms.
%C A257329 Extend each arm one step at a time, in rotation: first the 2 arm, then the 3 arm, then the 5 arm, then the 7 arm, then the 2 arm, etc.
%C A257329 Rule for extending: next term in arm is smallest number such that each cell in the grid is relatively prime to its eight neighbors. Every term in the entire grid must be different.
%C A257329 The four arms are A257329, A257330, A257331, A257332.
%C A257329 Conjecture: every number > 1 appears in one of the four arms.
%H A257329 Lars Blomberg, <a href="/A257329/b257329.txt">Table of n, a(n) for n = 1..10000</a>
%H A257329 Popular Computing (Calabasas, CA), <a href="/A257321/a257321.png">Problem 146: Gcd</a>, Vol. 4 (No. 45, Dec 1976), page PC45-4.
%H A257329 N. J. A. Sloane, <a href="/A257321/a257321_1.png">Spirals showing initial terms of A257321-A257332</a>
%Y A257329 Cf. A064413, A257321-A257340, A257347 (the union list).
%K A257329 nonn
%O A257329 1,1
%A A257329 _N. J. A. Sloane_, Apr 21 2015
%E A257329 More terms from _Lars Blomberg_, Apr 27 2015
