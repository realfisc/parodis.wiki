### Unit Comitment

----

This fork of PARODIS introduces a new function to the framework. A minimum up-time and a minimum down-time can be added as constraints during the creation of an Ansatz. 


### Adding minumum up-time contraints and minimum downtime contraints
Adding a minumum up-time contraint and minimum downtime contraint can be done in a similar way as the box or the delta caontraints:
```matlab
controller.addMinUpDownConstraint( variable="u", index, minDown, minUp, lb, ub, T_s, history);
```
* `minUp` is the minimum duration in minutes an input has stay between its lower bound `lb` and upper bound `ub` once it was "turned on".
* `minDown` is the minimum duration in minutes an input has to have a value of zero once it was "turned off".
* `addMinUpDownConstraint` adds addtional box constraints with the lower bound `lb` and upper bound `ub.
* 'T_s' are the time steps for each step in the prediction horizon.
* `history` can be a vector of zeroes and ones that represent the status of the input before the start of the simulation. If you for example set `$history=[1 1]$`, it means that the input was greater than `lb` in the two time steps before the start of the simulation. If `$minDown=180$` and one timestep is 30 minutes long, the input will be forced to stay above `lb` in first three steps. When no `history` is given it will be assumed that the input was zero before the start of the simulation and no "turn on" or "turn off" event took place.

** **Note!:** ** for the time constraints to work, one of the bounds must not be zero. For example `$lb=1$` and `$ub=10$` or `$lb=-10$` and `$ub=-1$`

### Creating a Model
Instead of using the `createModel` function, a minimum up-time and a minimum down-time can only be used if a model is created with `creatModelUC` function. Like the the parameter-variant models, `createModelUC` can only be called after you have defined a controller, set the minimum up-time and minimum down-time constraints and provide the controller as fifth argument: 

```matlab
controller = SymbolicController();
controller.addMinUpDownConstraint( ... );
model = createModelUC( @my_model_fun, T_s, numScenarios, implicitPrediction, controller);
```
Based on the number of inputs that are time constrained, the same amount of `binvar` variables  `onoff` are created and added to the solver for  optimization.
### Additional Parameters in the Internal Model Representation
|Field|Description|
|-----|-----------|
|onoff|Symbolic expression representing the on or off status of a unit (an input), `binvar` with size of `minUpDownConstraintsTemp` times `$N_pred$`|

### Additional Public Properties of the Controler Object
|Field|Value|Description|
|-----|-----|-----------|
|minUpDownConstraintsTemp|cell|cell array of minimum up-time constraint descriptions|
|oldOnOff|[ ]|recent on/off history of all time constrained during the simulation, shifts after every prediction|
|prevOnOff|[ ]|initial on/off history of all time constrained inputs before the start of simulation|
|historyOnOff|cell|Cell array of size of `minUpDownConstraintsTemp`, where each cell contains `max(minUp,minDown)` `sdpvar` representing recent on/off history of the inout




