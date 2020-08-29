Description: initialization of experiment result structure

## Command class
`ExperimentResultInitializeCommand`

## Handler class
`class ExperimentResultInitializeHandler implements ICommandHandler<ExperimentResultInitializeCommand, void>`

## Dependencies
* [PlayerService](https://github.com/stechy1/diplomka-backend/wiki/Player-service)
* CommandBus
* EventBus

## Parameters
| Name                      	| Type                    	| Mandatory 	|
|---------------------------	|-------------------------	|-----------	|
| userID                    	| number                  	| true      	|
| experimentID              	| number                  	| true      	|
| experimentStopCondition   	| ExperimentStopCondition 	| true      	|
| experimentRepeat          	| number                  	| true      	|
| betweenExperimentInterval 	| number                  	| true      	|
| autoplay                  	| boolean                 	| true      	|

## Return value
`void`

## Exceptions
* AnotherExperimentResultIsInitializedException

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/player/command/player-command-experimentResultInitialize.svg)