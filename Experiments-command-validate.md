Description: process for validating experiment

## Command class
`ExperimentValidateCommand`

## Handler class
`class ExperimentValidateHandler implements ICommandHandler<ExperimentValidateCommand, boolean>`

## Parameters
| Name       	| Type       	| Mandatory 	|
|------------	|------------	|-----------	|
| experiment 	| Experiment 	| true      	|

## Return value
`boolean` - True if experiment is valid

## Exceptions
* ExperimentNotValidException

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/experiments/command/experiments-command-validate.svg)