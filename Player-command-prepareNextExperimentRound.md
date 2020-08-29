Description: prepare experiment player for next round

## Command class
`PrepareNextExperimentRoundCommand`

## Handler class
`class PrepareNextExperimentRoundHandler implements ICommandHandler<PrepareNextExperimentRoundCommand, void>`

## Dependencies
* [PlayerService](https://github.com/stechy1/diplomka-backend/wiki/Player-service)
* CommandBus

## Parameters
| Name                	| Type                	| Mandatory 	|
|---------------------	|---------------------	|-----------	|
| userID              	| number              	| true      	|

## Return value
`void`

## Exceptions

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/player/command/player-command-prepareNextExperimentRound.svg)