Description: prepare datastructure in experiment player

## Command class
`PrepareExperimentPlayerCommand`

## Handler class
`class PrepareExperimentPlayerHandler implements ICommandHandler<PrepareExperimentPlayerCommand, void>`

## Dependencies
* [ExperimentStopConditionFactory](https://github.com/stechy1/diplomka-backend/wiki/Player-domain-stopCondition-experimentStopConditionFactory)
* CommandBus

## Parameters
| Name                	| Type                	| Mandatory 	|
|---------------------	|---------------------	|-----------	|
| userID              	| number              	| true      	|
| experimentID        	| number              	| true      	|
| playerConfiguration 	| PlayerConfiguration 	| true      	|

## Return value
`void`

## Exceptions
* UnsupportedExperimentStopConditionException
* AnotherExperimentResultIsInitializedException

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/player/command/player-command-prepareExperimentPlayer.svg)