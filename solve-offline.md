Solving constraints offline
===========================

An important ability, when dealing with bugs involving the solver, is to load recorded trace files offline and solve them.

This can be done with `cuter_solve_offline.py` which resides in the `priv` directory.

```
aggelgian@lambda:~/git-repos/cuter$ ./priv/cuter_solve_offline.py temp/execexec4/run.trace 3 
Solving the model ... sat
[x1 = atm(acons(116, acons(114, acons(117, acons(101, anil)))))]
aggelgian@lambda:~/git-repos/cuter$ git push -u^C
```