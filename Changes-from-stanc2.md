In the process of implementing stanc3, several bugs were found in stanc2 and were fixed in stanc3. We record these here. (A general theme is that error messages have changed a lot and should have improved.)

### [Target is a reserved variable name](https://github.com/stan-dev/stan/issues/2679)

### [Printing without a semi-colon is not allowed](https://github.com/stan-dev/stan/issues/2680)

### [Function arguments should not be allowed to shadow](https://github.com/stan-dev/stan/issues/2690)

### [ODE solver type checking was wrong](https://github.com/stan-dev/stan/issues/2691)

### [Non-returning function calls should be followed by a semi-colon](https://github.com/stan-dev/stan/issues/2695)

### [Parse error in if-else](https://github.com/stan-dev/stan/issues/2697)

### Stanc gives run-time errors when using function names (e.g. add) corresponding to operators (e.g. +), for certain signatures
(This could either be a Stan Math error or a Stanc error.)

### [Variable declarations and statements can be mixed](https://github.com/stan-dev/stan/issues/2610)
see also [this issue](https://github.com/stan-dev/stan/issues/2523)

### [Array constructors work with sampling statements](https://github.com/stan-dev/stan/issues/2710)

### [Added pretty printing functionality, exposing a pre-processed version of the Stan program from the compiler](https://github.com/stan-dev/stan/issues/2681)

### [Fixed parser warnings for semicolons in function arguments](https://github.com/stan-dev/stan/issues/2676)

### [Parser points to the name of non-existent functions rather than the end of the line](https://github.com/stan-dev/stan/issues/2637)

### [Correct error message when same identifier used for both fct name and var name](https://github.com/stan-dev/stan/issues/2621)

### [Parser flags use of _lxxf suffix on built-in functions in sampling statements](https://github.com/stan-dev/stan/issues/2595)

### [We disallow transpose operator on scalars](https://github.com/stan-dev/stan/issues/2594)

### [Throw informative error on non-ascii characters and other lexing errors](https://github.com/stan-dev/stan/issues/2485)

### [Better error message for program block names which contain typos](https://github.com/stan-dev/stan/issues/2367)

### [Improved line numbers in if/then errors](https://github.com/stan-dev/stan/issues/1990)

### [Fixed Windows/Unit line ending problems in error message locations](https://github.com/stan-dev/stan/issues/1416)

### [Parser promotes int to double when self-multiplying or self-dividing a vector ](https://github.com/stan-dev/stan/issues/2613)

### [Better error message on non-existent higher-order function](https://github.com/stan-dev/stan/issues/2578)

### [Better error message when function already defined](https://github.com/stan-dev/stan/issues/2526)

### [Errors use Stan syntax (by leveraging pretty printer to render AST properly)](https://github.com/stan-dev/stan/issues/1582)

### [Keywords are reserved in stanc3](https://github.com/stan-dev/stan/issues/2712)

### [Operator precedence has been fixed to be consistent with the functions reference](https://github.com/stan-dev/stan/issues/2711)

### Rstanarm has been patched (in test models) to not exploit shadowing/keyword overloading/operator precedence/semi-colon bugs in stanc2 anymore
By adding underscores to some variable names and adding extra parentheses to make precedence as intended and adding semi-colons where they should be.

### [Truncation type checking has been fixed](https://github.com/stan-dev/stan/issues/2715)

### [Recursive includes are allowed (with checking for cycles)](https://github.com/stan-dev/stan/issues/2716)

### [ODE solver signatures were fixed](https://github.com/stan-dev/stan/issues/2731)