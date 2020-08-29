Description: process for deleting existing experiment

## Command class
`ExperimentDeleteCommand`

## Handler class
`class ExperimentDeleteHandler implements ICommandHandler<ExperimentDeleteCommand, void>`

## Dependencies
* [ExperimentsService](https://github.com/stechy1/diplomka-backend/wiki/Experiments-service)
* EventBus

## Parameters
| Name         	| Type   	| Mandatory 	|
|--------------	|--------	|-----------	|
| experimentID 	| number 	| true      	|
| userID       	| number 	| true      	|

## Return value
`void`

## Exceptions
* ExperimentIdNotFoundException
* ExperimentWasNotDeletedException

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/experiments/command/experiments-command-delete.svg)