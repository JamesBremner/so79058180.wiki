# subscripts

e  an employee

c a crate

# variables

Pec  the amount paid to e to push c

# parameters

Fe employee efficiency

Cec  1 if e can push c, 0 otherwise

PLe  pay limit for e

CLe  crate limit for e

# Constraints

(sum over all c ) Pec < PLe

Iec = 0 if Pec = 0, 1 otherwise

(sum over all c) Iec < CLe

# Optimize

Max: (sum over all e, c ) Pec * Fe * Ce