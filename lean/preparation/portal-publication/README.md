# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    The first ten thousand labels on the arm of Sloane’s coprime spiral that starts at two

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
