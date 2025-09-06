## 9 tails
<img width="142" height="114" alt="image" src="https://github.com/user-attachments/assets/63e64c68-57e9-44c5-a891-5038bf7174ec" />

<details>
<summary>Config</summary>

### Animations
```json
{
  "DarkerColor1": {
    "type": "Color",
    "subtype": "Wave",
    "transitionSpeed": 0.01,
    "colorModifiers": [
      ["HSV1", 0, 1, 0.9],
    ]
  },
  "DarkerColor2": {
    "type": "Color",
    "subtype": "Wave",
    "transitionSpeed": 0.01,
    "colorModifiers": [
      ["HSV1", 0, 1, 0.8],
    ]
  },
  "DarkerColor3": {
    "type": "Color",
    "subtype": "Wave",
    "transitionSpeed": 0.01,
    "colorModifiers": [
      ["HSV1", 0, 1, 0.7],
    ]
  },
  "DarkerColor4": {
    "type": "Color",
    "subtype": "Wave",
    "transitionSpeed": 0.01,
    "colorModifiers": [
      ["HSV1", 0, 1, 0.6],
    ]
  }
}
```  
You can create animations with a single modifier to apply custom color. In this example that is used to create effect of a shadow/distance.
### Sprites
```json
{
  "White": {
    "tailLength": 6,
    "tailWideness": 2,
    "tailRoundness": 1,
    "partOrders": [
      "tail",
      "legs",
      "body",
      "hips",
      "arm1",
      "arm2",
      "head",
      "face",
      "terrainHand1",
      "terrainHand2",
      "pixel",
      "other",
    ],
    "tail": [
      {
        "order": -1,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": -0.25,
        "animations": ["DarkerColor1"]
      },
      {
        "order": -2,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": 0.25,
        "animations": ["DarkerColor1"]
      },
      {
        "order": -3,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": -0.5,
        "animations": ["DarkerColor2"]
      },
      {
        "order": -4,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": 0.5,
        "animations": ["DarkerColor2"]
      },
      {
        "order": -5,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": -0.75,
        "animations": ["DarkerColor3"]
      },
      {
        "order": -6,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": 0.75,
        "animations": ["DarkerColor3"]
      },
      {
        "order": -7,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": -1,
        "animations": ["DarkerColor4"]
      },
      {
        "order": -8,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": 1,
        "animations": ["DarkerColor4"]
      }
    ]
  }
}
```

</details>

## 9 tails-rainbow
<img width="152" height="115" alt="image" src="https://github.com/user-attachments/assets/4f9853bd-2dc4-4ec9-98dd-7ab36ab83195" />

<details>
<summary>Config</summary>

### Animations
```json
{
  "Rainbow1": {
    "type": "Color",
    "subtype": "Wave",
    "transitionSpeed": 0.01,
    "randomOffset": true,
    "colorModifiers": [
      ["HSV1", 0, 1, 1],
      ["HSV1", 0.33, 1, 1],
      ["HSV1", 0.33, 1, 1],
    ]
  }
}
```

Using `0`, `0.33`, `0.33` hue offset set allows you to create full rainbow cycle.
### Sprites
```json
{
  "White": {
    "tailLength": 6,
    "tailWideness": 2,
    "tailRoundness": 1,
    "partOrders": [
      "tail",
      "legs",
      "body",
      "hips",
      "arm1",
      "arm2",
      "head",
      "face",
      "terrainHand1",
      "terrainHand2",
      "pixel",
      "other",
    ],
    "tail": [
      {
        "order": -1,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": -0.25,
        "animations": ["Rainbow1"]
      },
      {
        "order": -2,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": 0.25,
        "animations": ["Rainbow1"]
      },
      {
        "order": -3,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": -0.5,
        "animations": ["Rainbow1"]
      },
      {
        "order": -4,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": 0.5,
        "animations": ["Rainbow1"]
      },
      {
        "order": -5,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": -0.75,
        "animations": ["Rainbow1"]
      },
      {
        "order": -6,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": 0.75,
        "animations": ["Rainbow1"]
      },
      {
        "order": -7,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": -1,
        "animations": ["Rainbow1"]
      },
      {
        "order": -8,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": 1,
        "animations": ["Rainbow1"]
      }
    ]
  }
}
```

</details>

## 9 tails pup
<img width="132" height="129" alt="image" src="https://github.com/user-attachments/assets/d391753e-f67e-4160-b6ae-ff6cfb2cee24" />

<details>
<summary>Config</summary>

### Animations
```json
{
  "DarkerColor1": {
    "type": "Color",
    "subtype": "Wave",
    "transitionSpeed": 0.01,
    "randomOffset": true,
    "colorModifiers": [
      ["HSL1", 0, 1, 0.9],
    ]
  },
  "DarkerColor2": {
    "type": "Color",
    "subtype": "Wave",
    "transitionSpeed": 0.01,
    "randomOffset": true,
    "colorModifiers": [
      ["HSL1", 0, 1, 0.8],
    ]
  },
  "DarkerColor3": {
    "type": "Color",
    "subtype": "Wave",
    "transitionSpeed": 0.01,
    "randomOffset": true,
    "colorModifiers": [
      ["HSL1", 0, 1, 0.7],
    ]
  },
  "DarkerColor4": {
    "type": "Color",
    "subtype": "Wave",
    "transitionSpeed": 0.01,
    "randomOffset": true,
    "colorModifiers": [
      ["HSL1", 0, 1, 0.6],
    ]
  }
}
```

Uses hsl instead of hsv modifiers, so colors are correct in specific cases.
### Sprites
```json
{
  "Slugpup": {
    "tailLength": 6,
    "tailWideness": 2,
    "tailRoundness": 1,
    "useDynamicColors": true,
    "partOrders": [
      "tail",
      "legs",
      "body",
      "hips",
      "arm1",
      "arm2",
      "head",
      "face",
      "terrainHand1",
      "terrainHand2",
      "pixel",
      "other",
    ],
    "tail": [
      {
        "order": -1,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": -0.25,
        "animations": ["DarkerColor1"]
      },
      {
        "order": -2,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": 0.25,
        "animations": ["DarkerColor1"]
      },
      {
        "order": -3,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": -0.5,
        "animations": ["DarkerColor2"]
      },
      {
        "order": -4,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": 0.5,
        "animations": ["DarkerColor2"]
      },
      {
        "order": -5,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": -0.75,
        "animations": ["DarkerColor3"]
      },
      {
        "order": -6,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": 0.75,
        "animations": ["DarkerColor3"]
      },
      {
        "order": -7,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": -1,
        "animations": ["DarkerColor4"]
      },
      {
        "order": -8,
        "sprite": "Futile_White",
        "colorIndex": 0,
        "rotation": 1,
        "animations": ["DarkerColor4"]
      }
    ]
  }
}
```

</details>