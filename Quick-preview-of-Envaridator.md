Using the library is pretty straightforward.

Envaridator
-----------

First of all, you need an instance of `Envaridator`.

`let envaridator = new Envaridator();`

`Envaridator` offers four methods

- `register` - takes the environment variable name, validator and description - registers the variable and returns new `Envar`.
- `describeAll` - returns the name and the description of the registered environment variables.
- `status` - returns string report of the failed variables, this includes name and reason for the failed validation.
- `validate` - validates the registered variables, if one or more variables fail the validation - throws an Error.


Before validating an environment variable, you'll need to register it with:

`envaridator.register(<the name of the environment variable>, <a validator>, <description>)`

Quick example:
- Note: This examples uses `toi`'s validators
- Note: The validators are of type: `Validator<T> = (value: string | undefined) => T;`

`let variableOne = envaridator.register("VARIABLE_ONE", toi.str.is(), "description for VARIABLE_ONE")`

This would register the variable and return you a new `Envar` object.

Envar
-----

`variableOne` from the example above would now have the following properties:

- `description` - returns the description for the registered variable
- `value` - returns the actual value of the environment variable
- `name` - returns the actual name of the environment variable



