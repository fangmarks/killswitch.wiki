
## [sheri.bot]

Useable Paths: `/yiffrest` or `/furrybot`

Query/Body Variables:
| Variable | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| apikey | `string` | `none` | gets sent to yiff.rest to Identify you. | 
| endpoint | `string` | `none` | the endpoint of the Category you want |
| useragent | `string` | `Killswitch/v{Version} (wrwlf.de/killswitch) ` | your custom useragent that gets appended to the default |

The Sheri API has too many endpoints to list, please visit [sheri.bot/api](https://sheri.bot/api) for a list of all possible Endpoints 


### Example Response 
```json
{
  "url": "https://sheri.bot/media/paws/d425628d-ec2f-4e1b-bd56-019793a54040.png",
  "author": {
    "name": "Unknown",
    "link": "https://www.google.com"
  },
  "source": "https://www.google.com",
  "report_url": "https://sheri.bot/api/report/97279/"
}
```

[sheri.bot]:https://sheri.bot