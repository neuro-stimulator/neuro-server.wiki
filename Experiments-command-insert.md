Description: process for creating new experiment

## Command class
`ExperimentInsertCommand`

## Handler class
`class ExperimentInsertHandler implements ICommandHandler<ExperimentInsertCommand, number>`

## Dependencies
* [ExperimentsService](https://github.com/stechy1/diplomka-backend/wiki/Experiments-service)
* CommandBus
* EventBus

## Parameters
| Name       	| Type       	| Mandatory 	|
|------------	|------------	|-----------	|
| experiment 	| Experiment 	| true      	|
| userID     	| number     	| true      	|

## Return value
`number` - ID of inserted experiment

## Exceptions
* ExperimentNotValidException
* ExperimentWasNotCreatedException

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/experiments/command/experiments-command-insert.svg)