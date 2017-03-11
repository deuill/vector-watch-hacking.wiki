Watchfaces are sent to the watch in a compressed format. The API response containing the watchface, as well as other information, looks like this:

```json
{
  "appType": "WATCHFACE",
  "content": {
    "appFile": {
      "compressed": true,
      "compressedSize": 226,
      "data": "gUAi0XgEAgc2gEYgUAAA8ADwAEgMkgIAhAAlAIBAgASgEAhoAJQCAQW7wC8QCbgQHCoXAKlAICA+YCaTIBM4RD4BRoBBwE4loCZwaHQCeAJrCMjALXAIoC4kFATKUQCAhF+BGUiAj8CPwIyo0A0wEcWUCPwI4mQEfgAfAwCYhcNhQFJ/UKUwAPAAqCgh94QL/AA8ADwAPAA8ADwzHigNBfAAguYAGWoADLCABlcAAyrgAZUgCJIxtIHS73ROn+IFMIDk4RvYBv6d/v//4xtIEAmWbtACJzoA9AI1hwEbSoBMgA==",
      "md5": "682727beff1420e7d1032d5e583bc939",
      "realSize": 536
    },
    "localResources": [
      {
        "compressed": true,
        "content": "hsKgEAgPwgHwgHggPigPkgPmgPogPqgPsgPugPwgPygP5gMAgUHgUQgUZgUhgUpgUxgU5gVAgVHgVNgVTgVdgVngVxgV7gWFgWPgWZgWjgWtgW3gXBgXIgXPgXWgXYgXagXcgXegXggXigXkgXmgXogXqgXsgXugXwgXygX0gX2gX4gX6gX8gX+gUAgcCgcEgcGgcIgcOgcYgchgcqgczgc8gdGgdPgdYgdigdsgdygd0gd2gd4gd6gd8gd+geAgeCgeEgeGgeIgeKgeMgeOgeQgeSgeUgeWgeYgeagecgeegeggeigekgemgeogeqgesgeugewgeyge0ge2ge4ge6ge8ge+gfAgfLgfWgflgfygf/gcMgkbgkqgk5glHglTglfglugl9gmIgmKgmMgmOgmQgmSgmUgmWgmYgmagmcgmegmggmigmkgmmgmogmqgmsgmugmwgmygm0gm2gm4gm6gm8gm+gnAgnCgnEgnGgnIgnKgnMgnOgnQgnSgnUgnWgnggnqgn0gn+gkIgsSgscgslgsugs3gtAgtCgtEgtGgtIgtKgtMgtOgtQgtSgtUgtWgtYgtagtcgtegtggtigtkgtmgtogtqgtsgtugtwgtygt0gt6guFguPguXgufgunguwgu6gvDgvMgvbgvlgvrgvwgv1gv6gsAg0Gg0Mg0Sg0Yg0eg0kg0qg0wg02g04g06g08g0+g1Ag1Cg1Eg1Gg1Ig1Kg0AjwAPwCGwef/yAQ4AY/+AMkgh4AyQCAwPAQCGgEbBwGWAhefADt+AB0g/gAGSP4AAZJ5AIeAKV8AFS//+AQWYQCEAE3BgbSAJSDwOA4CAQsAnwCfAJ8AnwCeigA3B5+AD4APx6ARmP/CAQOAQOx/iARSP/gAk7P/IBFY4AQdug0AisMAIO2AEFGACHAtQAgopA+AAS8PgEEAIWOAEGBsQJMgEtY/5AIyDz4APgA+AD4APQEcwovAf/8IBAYBAb//gCj/ABTQsZ8oUAc3gh8AhcP+EAhk4AMSDwCFhHlDI4AY4IRAMqNaQBhgauAdw4JAHXDwDlhYBqQIEZgUzALMF+AiDB5IFKAl9v4XkBr+AD4APgA+ADsDv5ApTAaxP/wACX4ABPgEtGACUv4BJDSqBicPAJQB0h8VAIgBsgCFBgIAhAefAB8AHwATg8B/0AioAqQuB//AQCDwCEQwAmI4ASUAhMAhEYAHacADtMAITLuKEWACqLBAIYXYQBBcAAhoPAeBAILH/5AIIBAsOn/+AKMDQocLsUOgEO+BzhQ7wACQMEQChf9Aw4d/wIE8AAZACkfsYArfABFAPlGsIAUhIyhwaPgAqA",
        "decompressedSize": 1621,
        "id": 2573,
        "md5": "9e87607913843504aa60c12ed0049e1a",
        "type": "background"
      }
    ],
    "watchfaces": [
      {
        "elements": [
          {
            "id": 0,
            "imgResource": {
              "resourceId": 2573,
              "type": "EXTERNAL"
            },
            "placement": {
              "posX": 0,
              "posY": 0
            },
            "type": "background_element",
            "zIndex": 0
          },
          {
            "alignment": "top_center",
            "fontResource": {
              "resourceId": 5,
              "type": "EXTERNAL"
            },
            "id": 1,
            "inverse": false,
            "maxHeight": 40,
            "maxWidth": 101,
            "placement": {
              "posX": 70,
              "posY": 50
            },
            "type": "text_element",
            "zIndex": 20
          },
          {
            "alignment": "top_center",
            "fontResource": {
              "resourceId": 5,
              "type": "EXTERNAL"
            },
            "id": 2,
            "inverse": false,
            "maxHeight": 40,
            "maxWidth": 101,
            "placement": {
              "posX": 70,
              "posY": 166
            },
            "type": "text_element",
            "zIndex": 20
          },
          {
            "alignment": "top_center",
            "fontResource": {
              "resourceId": 5,
              "type": "EXTERNAL"
            },
            "id": 3,
            "inverse": false,
            "maxHeight": 40,
            "maxWidth": 60,
            "placement": {
              "posX": 34,
              "posY": 107
            },
            "type": "text_element",
            "zIndex": 20
          },
          {
            "alignment": "top_center",
            "fontResource": {
              "resourceId": 5,
              "type": "EXTERNAL"
            },
            "id": 4,
            "inverse": false,
            "maxHeight": 40,
            "maxWidth": 60,
            "placement": {
              "posX": 145,
              "posY": 107
            },
            "type": "text_element",
            "zIndex": 20
          },
          {
            "id": 5,
            "length": 60,
            "offset": 14,
            "placement": {
              "posX": 119,
              "posY": 120
            },
            "shadow": 1,
            "thickness": 7,
            "type": "hour_normal",
            "zIndex": 45
          },
          {
            "id": 6,
            "length": 70,
            "offset": 15,
            "placement": {
              "posX": 119,
              "posY": 120
            },
            "shadow": 1,
            "thickness": 7,
            "type": "minute_normal",
            "zIndex": 50
          },
          {
            "id": 7,
            "length": 82,
            "offset": 11,
            "placement": {
              "posX": 119,
              "posY": 120
            },
            "shadow": 1,
            "thickness": 1,
            "type": "second_normal",
            "zIndex": 55
          }
        ],
        "id": 0
      }
    ]
  },
  "contentPVersion": "8",
  "description": "by MATT MOORE",
  "dynamicSettings": false,
  "editImg": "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",
  "id": 5910,
  "img": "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",
  "name": "clean",
  "needsAuth": false,
  "needsLocation": false,
  "rating": 5,
  "streams": [],
  "uuid": "63361B80BBDD430DBD31A11939F983ED"
}
```

The compression format has yet to be reversed.