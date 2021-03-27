
## [yiff.rest]

Useable Paths: `/yiffrest` or `/furrybot`

Query/Body Variables:
| Variable | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| apikey | `string` | `none` | gets sent to yiff.rest to Identify you. | 
| kind | `string`  | `none` | the category you want to use |
| endpoint | `string` | `none` | the endpoint of the Category you want |
| useragent | `string` | `Killswitch/v{Version} (wrwlf.de/killswitch) ` | your custom useragent that gets appended to the default |

Categories (kinds) with Endpoints 
- animals
    - birb
    - blep
    - lynx
    - wolf
- furry
    - cuddle
    - flop
    - boop
    - fursuit
    - hold
    - howl
    - hug
    - kiss
    - lick
    - propose
    - nbulge
    - yiff/gay
    - yiff/straight
    - yiff/lesbian
    - yiff/gynomorph

for any `yiff/` requests, please use `endpoint` within the body instead of the queries 



### Example Response 
```json
{
  "images": [
    {
      "artists": [],
      "sources": [],
      "width": 1080,
      "height": 1080,
      "url": "https://yiff.media/V2/animals/birb/c4776c85d24accdd2c5047f9b5fb870d.png",
      "type": "image/png",
      "name": "c4776c85d24accdd2c5047f9b5fb870d.png",
      "id": "c4776c85d24accdd2c5047f9b5fb870d",
      "shortURL": "https://yiff.rocks/c4776c85d24accdd2c5047f9b5fb870d",
      "ext": "png",
      "reportURL": "https://report.yiff.media/c4776c85d24accdd2c5047f9b5fb870d"
    }
  ],
  "$schema": "https://schema.yiff.rest/V2.json",
  "success": true,
  "notes": []
}
```

[yiff.rest]:https://yiff.rest