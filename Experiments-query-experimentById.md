Description: get experiment by ID

## Command class
`ExperimentByIdQuery`

## Handler class
`class ExperimentByIdHandler implements IQueryHandler<ExperimentByIdQuery, Experiment>`

## Dependencies
* [ExperimentsService](https://github.com/stechy1/diplomka-backend/wiki/Experiments-service)

## Parameters
| Name       	| Type       	| Mandatory 	|
|------------	|------------	|-----------	|
| experimentID 	| number 	| true      	|
| userID     	| number     	| true      	|

## Return value
`Experiment` - Instance of experiment

## Exceptions
* ExperimentIdNotFoundException

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/experiments/command/experiments-query-experimentById.svg)