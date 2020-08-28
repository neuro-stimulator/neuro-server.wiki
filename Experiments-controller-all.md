Description: retrieves all available experiments for one user

## Workflow
![Diagram workflow](https://raw.githubusercontent.com/stechy1/diplomka-backend/wiki/images/experiments/controller/experiments-controller-all.svg)

## Example of result
```
{
  "data": [
    {
      "id": 1,
      "name": "cvep",
      "description": "",
      "created": 1598187150898,
      "type": 2,
      "usedOutputs": {
        "led": true,
        "audio": false,
        "image": false
      },
      "outputCount": 1,
      "tags": [],
      "supportSequences": false
    },
    {
      "id": 2,
      "name": "erp",
      "description": "",
      "created": 1598620967259,
      "type": 1,
      "usedOutputs": {
        "led": true,
        "audio": false,
        "image": false
      },
      "outputCount": 1,
      "tags": [],
      "supportSequences": true
    },
    {
      "id": 3,
      "name": "fvep",
      "description": "",
      "created": 1598620974496,
      "type": 3,
      "usedOutputs": {
        "led": true,
        "audio": false,
        "image": false
      },
      "outputCount": 1,
      "tags": [],
      "supportSequences": false
    }
  ]
}
```