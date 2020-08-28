Description: check if requested name exists or not

## Command class
`ExperimentNameExistsQuery`

## Handler class
`class ExperimentNameExistsHandler implements IQueryHandler<ExperimentNameExistsQuery, boolean>`

## Parameters
| Name         	| Type          	| Mandatory 	|
|--------------	|---------------	|-----------	|
| name         	| string        	| true      	|
| experimentID 	| number \| 'new' 	| false     	|

## Return value
`boolean` - True, if name exists, else False

## Exceptions

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/experiments/command/experiments-query-experimentNameExists.svg)