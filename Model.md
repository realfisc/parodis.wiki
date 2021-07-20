### Creating a Model
***
Instead of using the `createModel` function, a minimum up-time and a minimum down-time can only be used if a model is created with `creatModelUC` function. Like the the parameter-variant models, `createModelUC` can only be called after you have defined a controller, set the minimum up-time and minimum down-time constraints and provide the controller as fifth argument: 

```matlab
controller = SymbolicController( numScenarios );
controller.addMinUpDownConstraint( ... );
model = createModelUC( @my_model_fun, T_s, numScenarios, implicitPrediction, controller);
```
Based on the number of inputs that are time constrained the same amount of `binvar` variables are created.
### Additional Parameters in the Internal Model Representation
|Field|Description|
|-----|-----------|
|onoff|Symbolic expression representing the on or off status of a unit (an input), `binvar` of size of number of `minUpDownConstraintsTemp`


