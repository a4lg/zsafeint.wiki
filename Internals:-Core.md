# ZSafeInt : Core Algorithm

This page contains formally-checked integer overflow checker.

These tables list formally-checked integer overflow checkers and their preconditions.

*	Bounded  
	This column indicates whether the checker needs bounded integer types.
*	Binary  
	This column indicates whether the checker needs binary integer types.

## On Unsigned Types

A special variable, `nmax` indicates `std::numeric_limits<T>::max()`.

|Operation|Checker|Bounded|Binary|
|---------|-------|-------|------|
|`a + b`|`b <= nmax - a`|Yes|No|
|`a - b`|`b <= a`|No|No|
|`a * b`|`a == 0 || b <= nmax / a`|Yes|No|
|`a / b`|`b != 0`|No|No|
|`a % b`|`b != 0`|No|No|

There are some alternative expressions.

|Operation|Checker|Bounded|Binary|Remarks|
|---------|-------|-------|------|-------|
|`a + b`|`b <= T(~a)`|Yes|Yes|A cast is needed to to revert the integral promotion|

## On Signed Types

In addition to `nmax`, `nmin` indicates `std::numeric_limits<T>::min()`.

Columns `a` and `b` indicates operand restriction:

*	[NN]  
	Non-negative (`n >= 0`)
*	[NP]  
	Non-positive (`n <= 0`)
*	[P]  
	Positive (`n > 0`)
*	[N]  
	Negative (`n < 0`)
*	[NZ]  
	Nonzero (`n != 0`)
*	(empty)  
	No restrictions or not applicable

Column "Balance" indicates additional restriction to integer type characteristics.

*	[E]  
	The count of positive nonzero values are equal to that of negative nonzero values (so `nmin = -nmax`).  
	"One's complement" and "sign and magnitude" are part of this restriction.
*	[N]  
	The count of negative nonzero values are greater than that of positive nonzero values (so `nmin < -nmax`).  
	"Two's complement" is a part of this restriction.
*	[P]  
	The count of positive nonzero values are greater than that of negative nonzero values (so `-nmin < nmax`).
*	[2]  
	This value means generalized two's complement restriction applies (means, `nmin = -nmax - 1`)
*	(empty)  
	No restrictions (the checker works regardless of such restrictions)


|Operation|Balance|`a`|`b`|Checker|Bounded|Binary|
|---------|-------|---|---|-------|-------|------|
|`a + b`||[NN]||`b <= nmax - a`|Yes|No|
|`a + b`||[NP]||`nmin - a <= b`|Yes|No|
|`a - b`|||[NN]|`nmin + b <= a`|Yes|No|
|`a - b`|||[NP]|`a <= nmax + b`|Yes|No|
|`a * b`||[NN]|[NN]|`a == 0 || b <= nmax / a`|Yes|No|
|`a * b`||[NN]|[NP]|`a == 0 || nmin / a <= b`|Yes|No|
|`a * b`||[NP]|[NN]|`b == 0 || nmin / b <= a`|Yes|No|
|`a * b`|[E]|[NP]|[NP]|`a == 0 || nmax / a <= b`|Yes|No|
|`a * b`|[N]|[NP]|[NP]|`a == 0 || nmax / a <= b`|Yes|No|
|`a * b`|[P]|[NP]|[NP]|`a == 0 || -b <= nmax / -a`|Yes|No|
|`a / b`|||[P]|`true`|No|No|
|`a / b`||[NP]|[N]|`b < a || b < nmin / nmax || nmax * b < a - b`|Yes|No|
|`a / b`|[E]||[NZ]|`true`|No|No|
|`a / b`|[N]|[NN]|[N]|`true`|No|No|
|`a / b`|[P]|[NP]|[N]|`true`|No|No|
|`a / b`|[P]|[NN]|[N]|`nmae / -nmin < b || a + b < nmin * b`|Yes|No|
|`a % b`|||[NZ]|same as `a / b`|N/A|No|

There are some alternative expressions.

|Operation|Balance|`a`|`b`|Checker|Bounded|Binary|
|---------|-------|---|---|-------|-------|------|
|`a + b`||[NN]|[NP]|`true`|No|No|
|`a + b`||[NP]|[NN]|`true`|No|No|
|`a + b`||[NN]|[NN]|`b <= nmax - a`|Yes|No|
|`a + b`||[NP]|[NP]|`nmin - a <= b`|Yes|No|
|`a + b`|||[NN]|`a <= nmax - b`|Yes|No|
|`a + b`|||[NP]|`nmin - b <= a`|Yes|No|
|`a / b`|[2]||[NZ]|`a != nmin || b != -1`|Yes|No|
