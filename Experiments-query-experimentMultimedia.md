Description: get multimedia for selected experiment

## Command class
`ExperimentMultimediaQuery`

## Handler class
`class ExperimentMultimediaHandler implements IQueryHandler<ExperimentMultimediaQuery, { audio: {}; image: {} }>`

## Dependencies
* [ExperimentsService](https://github.com/stechy1/diplomka-backend/wiki/Experiments-service)

## Parameters
| Name       	| Type       	| Mandatory 	|
|------------	|------------	|-----------	|
| experimentID 	| number 	| true      	|
| userID     	| number     	| true      	|

## Return value
`{ audio: {}; image: {} }` - Multimedia used by experiment

## Exceptions
* ExperimentIdNotFoundException

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/experiments/command/experiments-query-experimentMultimedia.svg)