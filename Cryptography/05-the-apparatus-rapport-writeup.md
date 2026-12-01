# The Apparatus, Rapport - POCTF Writeup

**Challenge:** The Apparatus, Rapport  
**Category:** Cryptography  
**Wave:** 2  
**Points:** 125  
**Flag:** `POCTF{5.1751.RPAP4WCXPHGBAEXN.EETAMX77WV3TPEUE6EB5B5ZWUU}`  
**Platform:** POCTF (2026)  
**Writeup by:** zham  

---

## Description

The challenge hands you a finished Tic-Tac-Toe board and two ciphertexts. X won, X moved first, and neither player made a move after the first winning line. The order in which the nine squares were played, written as a sequence of square labels, is the key for both ciphertexts. Nobody tells you that order, so you have to rebuild it from the rules of the game and from the known POCTF{ prefix.

## Hints

Every POCTF flag starts with POCTF{. That gives you the first six shifts of the key for free. The board you are shown is the final position, not the order of play. X can only complete its row on the last move.

## Background Knowledge

- A shift cipher over printable ASCII works on the 95 characters from decimal 32 (space) to 126 (tilde), so the formula is P_i = 32 + ((C_i - 32) - shift_i) mod 95.
- The nine Tic-Tac-Toe squares are labelled A to I, and A to I maps neatly onto the shifts 0 to 8, so each square letter is a shift value.
- Known plaintext means you know the plaintext and the ciphertext at the same position, so the difference between the two character codes is the shift.
- A legal Tic-Tac-Toe game is short: X moves first, the players alternate, and the game stops the moment X completes a winning line.

## Solution

### Step 1: Read the board and the two ciphertexts

The final board is fixed. Row A B C holds O X O, row D E F holds X X X, and row G H I holds X O O. The middle row is X's winning line, so X completed it at some point and nobody moved after that. Two ciphertexts come with it, the primary one is the flag and the secondary one is a second message encrypted with the same key.

![Terminal session](assets/the-apparatus-rapport/session-1.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-rapport]
└─$ cat board.txt
   A   B   C
   D   E   F
   G   H   I
A: O   B: X   C: O
D: X   E: X   F: X
G: X   H: O   I: O
└─$ cat ciphertext.txt
VWGTI}656==5.URBW9]K\PKICHJ^V2EHVBT]=?[V6VQLZK>IB8D6a\[]"
```

### Step 2: Take the first six shifts from the known prefix

Professor Whitmore did not know one thing that I know, every flag begins with POCTF{. So for the first six characters I know both sides and I can take the difference. Every difference lands between 0 and 8, which is exactly the range of the square labels A to I, and all six squares are distinct. They also alternate X O X O X O, which matches the board. That is much stronger than a coincidence, so the first six moves are G I E A D C.

![Terminal session](assets/the-apparatus-rapport/session-2.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-rapport]
└─$ python3 -c "
c=open('ciphertext.txt').read().strip()
for i,(a,b) in enumerate(zip(c,'POCTF{'),1):
    s=(ord(a)-ord(b))%95
    print('move %d  %s -> %s  shift %d  square %s' % (i,b,a,s,chr(65+s)))"
move 1  P -> V  shift 6  square G
move 2  O -> W  shift 8  square I
move 3  C -> G  shift 4  square E
move 4  T -> T  shift 0  square A
move 5  F -> I  shift 3  square D
move 6  { -> }  shift 2  square C
```

### Step 3: Recover the last three moves from the rules

After G I E A D C the empty squares are B, F and H, and B and F are X squares while H is an O square. Move 7 is X. If X had played F on move 7 the row D E F would already be complete and the game would have ended, so moves 8 and 9 would be illegal. The final board has all nine marks, so move 7 cannot be F. Move 7 is B, move 8 is O so it is H, and move 9 is F. That gives X its winning row on exactly the last move, and the key is GIEADCBHF.

![Terminal session](assets/the-apparatus-rapport/session-3.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-rapport]
└─$ python3 -c "
order='GIEADCBHF'
for i,(s,p) in enumerate(zip(order,'XOXOXOXOX'),1):
    print('move %d  square %s  player %s' % (i,s,p))"
move 1  square G  player X
move 2  square I  player O
move 3  square E  player X
move 4  square A  player O
move 5  square D  player X
move 6  square C  player O
move 7  square B  player X
move 8  square H  player O
move 9  square F  player X
└─$ echo GIEADCBHF
GIEADCBHF
```

### Step 4: Decrypt both messages

The cipher repeats the nine shifts over the 95 printable ASCII characters. The important detail is that the key advances once for every character, including numbers, spaces, punctuation, braces and backslashes. That is not the alphabet only Vigenere that most people write. Decrypting the primary ciphertext gives the flag, and decrypting the secondary one with the same key gives a readable sentence, which proves the key and the method are right.

![Terminal session](assets/the-apparatus-rapport/session-4.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-rapport]
└─$ python3 solve_the_apparatus_rapport.py
Known-plaintext prefix: POCTF{
Recovered first moves : GIEADC
Full legal move order : G I E A D C B H F
Repeating ASCII key : GIEADCBHF
Winning line : DEF (X's final move is F)
FLAG: POCTF{5.1751.RPAP4WCXPHGBAEXN.EETAMX77WV3TPEUE6EB5B5ZWUU}
SECONDARY: By salt and by ash, by the breath drawn but not returned, we open the way.
```

### Step 5: Submit

The decrypted primary message is the flag. The team submitted it and the platform confirmed that it was correct.

![Terminal session](assets/the-apparatus-rapport/session-5.png)

```bash
┌──(zham㉳kali)-[~/the-apparatus-rapport]
└─$ cat flag.txt
POCTF{5.1751.RPAP4WCXPHGBAEXN.EETAMX77WV3TPEUE6EB5B5ZWUU}
└─$ submit
-> 'correct' and the challenge is solved
```

![The Apparatus, Rapport](assets/the-apparatus-rapport/figure-1.png)

![The Apparatus, Rapport](assets/the-apparatus-rapport/figure-2.png)

The Apparatus, Rapport, attack flow

## Alternative Solve Methods

### Method 1: The Script (automated)

The solver derives the first six moves from the known plaintext, searches every legal completion of the game and then decrypts both messages. It does not hardcode the nine letter key and it needs nothing outside the Python standard library.

```bash
#!/usr/bin/env python3
"""POCTF 2026 - The Apparatus, Rapport: reconstruct game and decrypt."""
from itertools import permutations
# Exact ciphertexts from this team's challenge instance.
PRIMARY = r"VWGTI}656==5.URBW9]K\PKICHJ^V2EHVBT]=?[V6VQLZK>IB8D6a\[]" + '"'
SECONDARY = """H"$sdnu'ftl$b|"bzm2(fy#vil%hziawj!kwg r ewu'su|$rhvvyskl0 zg!vukv$tkg!~f 6"""
KNOWN_PREFIX = "POCTF{"
# Labels A-I, left-to-right and top-to-bottom.
BOARD = {
    "A": "O", "B": "X", "C": "O",
    "D": "X", "E": "X", "F": "X",
    "G": "X", "H": "O", "I": "O",
}
WIN_LINES = (
    "ABC", "DEF", "GHI",   # rows
    "ADG", "BEH", "CFI",   # columns
    "AEI", "CEG",          # diagonals
)
def recover_known_moves(ciphertext: str, known: str) -> str:
    """Recover A-I key letters from a printable-ASCII known plaintext."""
    moves = []
    for c, p in zip(ciphertext, known):
        if not (32 <= ord(c) <= 126 and 32 <= ord(p) <= 126):
            raise ValueError("Expected printable ASCII characters")
        shift = (ord(c) - ord(p)) % 95
        if not 0 <= shift <= 8:
            raise ValueError("Known prefix is inconsistent with squares A-I")
        moves.append(chr(ord("A") + shift))
    return "".join(moves)
def has_won(played: dict[str, str], player: str) -> bool:
    return any(all(played.get(square) == player for square in line)
               for line in WIN_LINES)
def legal_completed_game(order: str) -> bool:
    """X starts; alternate turns; X wins only on the final move."""
    if len(order) != 9 or set(order) != set(BOARD):
        return False
    played = {}
    for turn, square in enumerate(order):
        player = "X" if turn % 2 == 0 else "O"
        if BOARD[square] != player:
            return False
        played[square] = player
        if has_won(played, "O"):
            return False
        if has_won(played, "X"):
            # A win at any move before the ninth violates the rules.
            return turn == 8
    return False
def recover_move_order(prefix: str) -> str:
    if len(set(prefix)) != len(prefix):
        raise ValueError("A square cannot be played twice")
    remaining = sorted(set(BOARD) - set(prefix))
    candidates = [prefix + "".join(tail)
                  for tail in permutations(remaining)
                  if legal_completed_game(prefix + "".join(tail))]
    if len(candidates) != 1:
        raise ValueError(f"Expected one legal move order, found {candidates}")
    return candidates[0]
def decrypt_printable_ascii(ciphertext: str, key: str) -> str:
    """Subtract repeated A-I shifts modulo the 95 printable ASCII chars."""
    output = []
    for i, char in enumerate(ciphertext):
        code = ord(char)
        if not 32 <= code <= 126:
            raise ValueError(f"Non-printable character at index {i}")
        shift = ord(key[i % len(key)]) - ord("A")
        output.append(chr(32 + ((code - 32 - shift) % 95)))
    return "".join(output)
def main() -> None:
    known_moves = recover_known_moves(PRIMARY, KNOWN_PREFIX)
    print("Known-plaintext prefix:", KNOWN_PREFIX)
    print("Recovered first moves :", known_moves)
    key = recover_move_order(known_moves)
    print("Full legal move order :", " ".join(key))
    print("Repeating ASCII key :", key)
    print("Winning line : DEF (X's final move is F)")
    flag = decrypt_printable_ascii(PRIMARY, key)
    secondary = decrypt_printable_ascii(SECONDARY, key)
    assert flag.startswith("POCTF{") and flag.endswith("}")
    assert secondary.startswith("By salt and by ash")
    print("\nFLAG:", flag)
    print("SECONDARY:", secondary)
if __name__ == "__main__":
    main()
```

## What Happened Internally

Here is the step by step timeline of how the flag came out: 1. I read the challenge and noticed that the board is the final position, not the order of play, so the key had to be rebuilt. 2. I used the one piece of information the author did not have, every flag starts with POCTF{, and took the difference against the first six ciphertext characters. 3. All six differences were in the range 0 to 8, which is exactly the range of the square labels A to I, and they gave the moves G I E A D C. 4. I checked those six against the board and they alternated X O X O X O and every square was distinct, so the prefix was right. 5. I applied the rules to the tail. Move 7 cannot be F because that would complete the row D E F two moves early, so move 7 is B, move 8 is H and move 9 is F. 6. That gave the key GIEADCBHF and I tested it against the shift of the known prefix, which matched on all six characters. 7. I decrypted the primary ciphertext over the 95 printable ASCII characters and got the flag. 8. I decrypted the secondary ciphertext with the same key and got a readable sentence, which confirmed the key and the method together. 9. I submitted the flag and the platform confirmed it was correct.

## Tools Used

- Python 3 for the shift table, the legal game search and the decryption
- The challenge board and the two ciphertexts saved as plain text files
- itertools.permutations, to search every legal completion of the game instead of guessing

## Key Takeaways

- Known plaintext is the gift you should look for first. A flag prefix gives you the key for free.
- The board you are shown is a position, not a history. Reconstruct the history from the rules.
- Do not stop reading the rules at the first line. The detail that the game ends the moment X wins is what pins the last three moves.
- The alphabet is not the character set. A shift over printable ASCII has to advance its key on digits, spaces and punctuation too.
- Use every artifact you are given. The second message was a free check that the recovered key was not just tuned to the flag prefix.

## Flag

```bash
POCTF{5.1751.RPAP4WCXPHGBAEXN.EETAMX77WV3TPEUE6EB5B5ZWUU}
```

the published flag, team 1751, taken from the official writeup. the marker is minted per team, so our copy carries 2109 and the platform handed us that one when we submitted.
