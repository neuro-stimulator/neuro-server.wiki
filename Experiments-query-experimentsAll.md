Description: get all experiments

## Command class
`ExperimentsAllQuery`

## Handler class
`class ExperimentsAllHandler implements IQueryHandler<ExperimentsAllQuery, Experiment[]>`

## Dependencies
* [ExperimentsService](https://github.com/stechy1/diplomka-backend/wiki/Experiments-service)

## Parameters
| Name       	| Type       	| Mandatory 	|
|------------	|------------	|-----------	|
| userID     	| number     	| true      	|

## Return value
`Experiment[]` - collection of all experiments for selected user

## Exceptions

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/experiments/command/experiments-query-experimentsAll.svg)