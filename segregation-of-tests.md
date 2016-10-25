## In his package
tests are in a separate tests directory (outside "src")

### Why
1. it's a gitub standard
1. scrutinize and trevis do not analyze test code  so src metrics are not polluted.

Drawback: scrutinize can't find errors in test codd (eg. Dead code in tests not detected)


## In the original package
test classes are in a subdirectory of src tree
### Why
I do not know