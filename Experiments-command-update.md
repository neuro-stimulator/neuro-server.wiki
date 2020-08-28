Description: process for updating existing experiment

## Command class
`ExperimentUpdateCommand`

## Handler class
`class ExperimentUpdateHandler implements ICommandHandler<ExperimentUpdateCommand, void>`

## Parameters
| Name       	| Type       	| Mandatory 	|
|------------	|------------	|-----------	|
| experiment 	| Experiment 	| true      	|
| userID     	| number     	| true      	|

## Return value
`void`

## Exceptions
* ExperimentNotValidException
* ExperimentIdNotFoundException
* ExperimentWasNotUpdatedException

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/experiments/command/experiments-command-update.svg)