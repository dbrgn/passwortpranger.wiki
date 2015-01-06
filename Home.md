*Scores*

- 0: katastrophal
- 1: sehr schlecht
- 2: schlecht
- 3: ungenügend
- 4: genügend
- 5: gut
- 6: hervorragend

*Colors*

- 0-3: rot
- 4: gelb
- 5-6: grün

Algorithm
=========

A website receives positive and negative scores that are summed to get a final score. The final score will always be clamped to the ``[0, 6]`` range.

The total score starts at 4, not at 0.

Positive factors
----------------

Total possible: 10 (Caps at 6)
- Base Points: 4
- Password length unlimited: 1
- TLS forced: 1
- Two factor authentication: 3
- Password strength indicator: 1

Negative factors 
----------------

Total possible: -10 (Caps at 6)

- Password length <16: -1
- Password length <10: -2
- Alphabet limited: -1
- Plaintext PW in registration mail: -1
- Plaintext new PW in recovery mail: -1
- Plaintext current PW in recovery mail: -3
- No TLS: -2
- Partial TLS: -1