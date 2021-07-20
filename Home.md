### Unit Comitment

----

This fork of PARODIS introduces a new function to the framework.


### Adding minumum up-time contraints and minimum downtime contraints
----
```matlab
controller.addMinUpDownConstraint( variable="u", index, minDown, minUp, lb, ub, T_s, history);
```
* `minUp` is the minimum duration in minutes an input has stay between its lower bound `lb` and upper bound `ub` once it was "turned on".
* `minDown` is the minimum duration in minutes an input has to have a value of zero once it was "turned off".
* `history` can be a vector of zeroes and ones that represent the status of the input before the start of the simulation. If you for example set `$history=[1 1]$`, it means that the input was greater than `lb` in the two time steps before the start of the simulation. If `$minDown=180$` and one timestep is 30 minutes long, the input will be forced to stay above `lb` in first three steps. Wenn no `history` is given it will be assumed that the input was zero before the start of the simulation.

** **Note!:** ** for the time constraints to work, one of the bounds must not be zero. For example `$lb=1$` and `$ub=10$` or `$lb=-10$` and `$ub=-1$`
