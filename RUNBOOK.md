# Score utility
Python 3.10+; standard library only. Run from project root.
Run: python app.py
Existing checks: python checks.py
Regression: python regression_check.py (complete expected-value skeleton first)
checks.py verifies single student, empty outer list, empty student and input preservation; it checks reversed-order structure but not reversed totals. New regression verifies paired and reversed totals. Getting an Assertion error was a problem. moved "total = 0" line to outer loop and before inner loop as a fix. non-integer input not tested.
