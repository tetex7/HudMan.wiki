# HudPresets
A interesting way to create a pseudo custom element using pre existing elements<br>
This is work in progress documentation and this feature has not shipped yet<br>
<br>
File structure in your config folder<br>

```
 ┌<Minecraft folder>
 └┐ 
  └┬ config
   ├┬ HudmanPresents
   │└┐
   │ └┬ HudmanPresents
   │  └┐
   │   └┬ example
   │    └┐
   │     └ test.json
   ├ hudmanPresets.json
   └ hudman.json
```
***
<br>
<br>

### hudmanPresets.json
An example Declaration file
```json
{
    "hudPreset": [
        "example:test"
    ]
}
```
***
<br>
<br>

### hudman.json
An example hud configuration file using the example preset

```json
{
    "ver": "v1.0",
    "elements": [
        {
            "elementId": "example:test",
            "cords": {
                "x": 200,
                "y": 210
            },
            "width": 0,
            "height": 0,
            "scale": 0.75,
            "pairGameHudElement": "",
            "enable": true,
            "strings": []
        }
    ],
    "debug": false,
    "errorNotification": true
}
```
***
<br>
<br>

### test.json
An example hud preset

```json
{
    "presetName": "test",
    "cords": {
        "x": 100,
        "y": 100
    },
    "subElements": [
        {
            "elementId": "hudman:velocity_vector",
            "cords": {
                "x": 0,
                "y": 0
            },
            "width": 0,
            "height": 0,
            "scale": 0.75,
            "pairGameHudElement": "",
            "enable": true,
            "strings": [
            ]
        },
        {
            "elementId": "hudman:text",
            "cords": {
                "x": -40,
                "y": 4
            },
            "width": 0,
            "height": 0,
            "scale": 0.75,
            "pairGameHudElement": "",
            "enable": true,
            "strings": [
                "doTooltip"
            ]
        }
    ]
}
```