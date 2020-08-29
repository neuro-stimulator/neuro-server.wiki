Description: initialize data structures for next experiment round, notify client about new round, notify asset player about new assets

## Command class
`StartNewExperimentRoundCommand`

## Handler class
`class StartNewExperimentRoundHandler implements ICommandHandler<StartNewExperimentRoundCommand, void>`

## Dependencies
* CommandBus

## Parameters
| Name      | Type   | Mandatory |
|-----------|--------|-----------|
| timestamp | number | true      |

## Return value
`void`

## Exceptions

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/player/command/player-command-startNewExperimentRound.svg)