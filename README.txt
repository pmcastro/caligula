Caligula is a freeware chess engine compatible with the UCI and Winboard
protocols, based in TSCP. Developed by Pedro Castro and Andres Valverde
(from version 2.0). Since 8.0 it uses an NNUE (neural network) evaluation.

The engine is self-contained: the neural network is embedded in the binary,
so no external .nnue file is needed to play.


WHAT'S NEW IN 8.0
-----------------
- NEW: full UCI protocol support (previous versions were Winboard-only).
  Caligula now works with any UCI-capable GUI (Myracle GUI, Arena, BanksiaGUI, 
  Cutechess, Fritz, Shredder, Chess for Android, etc.) in addition to Winboard.
- NEW: strength levels, calibrated against Stockfish 17.1:
    - UCI_Elo (750-3200), with FIDE/CCRL scale selection.
    - Skill Level (0-100, 100 = full strength).
    - 13 Random Easy Levels, from "Random_Move" to "Magnus_Carlsen_2882".
- New NNUE evaluation network (750-s_eval-65).
- Search improvements: verified razoring, re-tuned RFP / null move /
  SEE-pruning / LMR, principal variation rebuilt from the hash table.
- New Android OEX engine package (APK) with ARM64 dot-product support and
  x86_64 for emulators.
- Several bug fixes (see the "changes" document in docs/ for programmers).


HOW TO USE IT
-------------
Windows (Windows folder):
  - caligula_80-AV-avx2-bmi2.exe    [recommended] needs AVX2+BMI2 (Intel
    Haswell ~2014+, all AMD Ryzen).
  - caligula_80-AV-avx2-bmi2-pgo.exe same, profile-guided optimized. (try it first)
  - caligula_80-AV-popcnt.exe       for old CPUs without AVX2 (SSE4.2).

Linux (Linux folder):
  - caligula_80-AV-avx2-bmi2        [recommended] needs AVX2+BMI2.
  - caligula_80-AV-popcnt           for old CPUs without AVX2.

  The binaries need the "execute" permission after unzipping (Windows/zip do
  not keep it). Either:
    - terminal:  chmod +x caligula_80-AV-avx2-bmi2
    - or with the mouse: right click on the file -> Properties -> Permissions
      -> "Allow executing file as program".

Android (Android folder):
  - CaligulaEngine8.0.apk           OEX engine package for the GUIs that
    support the Open Exchange format (Chess for Android, etc.).
  - caligula_armv8_nnue / caligula_x86_64_nnue  standalone engines for
    DroidFish-style GUIs / emulators.

In your GUI, add the engine by pointing to the executable (Windows/Linux)
or install the APK and select the engine (Android).


STRENGTH LEVELS (UCI)
---------------------
Set "UCI_LimitStrength" to true, then:
  - UCI_Elo (750-3200): target strength; choose the scale with "Elo Type"
    (FIDE or CCRL).
  - Strength Mode: "Skill Level" (0-100) or "Random Easy Level" (13 levels,
    each plays a random Elo within its window, different every game).

With default settings the engine always plays at full strength.


COMMAND LINE (Winboard / xboard)
--------------------------------
xboard           : force the xboard protocol.
hash N           : hash size in Mb (default 256).       (--hash)
use_nn           : force NNUE eval on.                  (--nnue)
no_nn            : force HCE eval (weaker).             (--no-nnue / --hce)
own_book         : use the Polyglot opening book.       (--own-book)
book_file S      : opening book file (default caligula.bin). (--book-file)
egbb_path S      : path for Scorpio endgame bitbases.   (--egbb-path)
move_overhead N  : extra time margin per move in ms.    (--move-overhead)
log              : enable the log file.                 (--log)

In xboard mode the same options are also exposed to the GUI as
"feature option" (Hash_Size, Use_NNUE, OwnBook, Book_File, EGBB_Path,
Clear_Hash). In UCI mode they are set with "setoption" (Hash, Use NNUE,
OwnBook, Book File, EGBB Path, Move Overhead, plus the strength options).


VERSION HISTORY
---------------

October 2026  : 8.0
                 NEW UCI protocol. NEW strength levels (UCI_Elo, Skill
                 Level, Random Easy Levels) calibrated vs SF 17.1.
                 New NNUE (750-s_eval-65). Search re-tuning (razoring
                 verified, RFP, null move, SEE pruning, LMR, PV rebuild).
                 Android OEX APK. Command line: "ownbook" renamed to
                 "own_book"; new move_overhead and log options.

March 2026    : 7.0
                 Bugs fixed. New eval network (same architecture,
                 different labelling). +30 ELO ltc expected.
                 Bench nodes: 5022370

February 2026 : 6.0
                 New eval network. 740 million positions, new net
                 architecture 768->1024->32->1. +30/40 ELO increment.
                 Bench nodes: 7841446

February 2026 : 5.0
                 New eval network (NN). 520 million positions from CCRL
                 games. +25 ELO estimated.

January 2026  : 4.0
                 NN accumulator incremental update. Static eval used for
                 pruning is now full eval. Pruning margins lowered a lot.
                 Estimated CCRL ELO: 3220. Bench nodes: 6597928

January 2026  : 3.1
                 Some small search tweaks. Bug fixed in time management.
                 +10/15 ELO.

December 2025 : 3.0
                 New Cerebrum 2.0 library. New NN (2.0.1). +90 ELO approx
                 over 2.0. Bench nodes: 6266620

November 2025 : 2.0
                 Added Cerebrum 1.0 eval network. Built from 4 Mb games
                 from CEGT, CCRL and ICCF. +280 ELO over 1.1.
                 Bench nodes (nnue mode): 4496987


FILES
-----
Windows/, Linux/, Android/ : engines for each platform.
book/ : Polyglot opening book (caligula.bin).
docs/ : technical documentation (for programmers).
checksums.txt : SHA-256 of every binary.

The opening book is optional: enable it with "own_book" (xboard) or
"OwnBook" (UCI setoption).


MANY THANKS TO
--------------
- Tom Kerrigan for TSCP source code.
- Fabien Letouzey for PolyGlot (book format).
- Daniel Shawul for egbbs.
- Ed Schroder for imbalance tables.
- David Carteau. Cerebrum library and valuable help coding.
- Jim Ablett, MVP of engine compilers!
- Other programmers who shared code and ideas.
- All chess engine testers.

(C) Pedro Castro & Andres Valverde

https://sites.google.com/view/dirtychess/dirtychess


THIRD-PARTY SOFTWARE NOTICES AND INFORMATION
--------------------------------------------

This software incorporates components from the projects listed below.
The original copyright notices and the licenses under which these
projects are provided are set forth below.

The Cerebrum library and engine
Copyright (c) 2025, by David Carteau. All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

All other portions of this software are Copyright (c) Tom Kerrigan, Pedro
Castro and Andres Valverde. All rights reserved.
MIT License