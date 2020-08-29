Description: process incomming IO event from stimulator

## Command class
`ProcessStimulatorIoDataCommand`

## Handler class
`class ProcessStimulatorIoDataHandler implements ICommandHandler<ProcessStimulatorIoDataCommand, void>`

## Dependencies
* [PlayerService](https://github.com/stechy1/diplomka-backend/wiki/Player-service)
* CommandBus

## Parameters
| Name | Type    | Mandatory |
|------|---------|-----------|
| data | IOEvent | true      |

## Return value
`void`

## Exceptions

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/player/command/player-command-prepareNextExperimentRound.svg)

`canExperimentContinue` - check if there is at least one more round to play
 - if so, then the event will be replicated to client
 - otherwise the experiment END phase will start