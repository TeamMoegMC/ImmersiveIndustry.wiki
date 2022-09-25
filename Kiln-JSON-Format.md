### An Example for Car Kiln:
```{
  "type": "immersiveindustry:car_kiln",
  "inputs": [
    {
     "base_ingredient":{"item":"minecraft:clay_ball"},
     "count": 3
    },
    {
      "item": "minecraft:brick"
    }
  ],
  "input_fluid": {
    "fluid": "minecraft:water",
    "amount": 500
  },
  "result": {
    "item": "immersiveindustry:refractory_kiln_brick",
    "count": 2
  },
  "time": 600
}
```
### Rotary Kiln:
```
{
  "type": "immersiveindustry:rotary_kiln",
  "input": {
    "item": "minecraft:coal"
  },
  "result": {
    "tag": "forge:coal_coke"
  },
  "result_fluid": {
    "fluid": "immersiveengineering:creosote",
    "amount": 500
  },
  "time": 900,
  "tickEnergy": 64
}
```