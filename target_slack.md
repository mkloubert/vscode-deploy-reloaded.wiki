[[Home]] >> [[Targets|Home#targets-]] >> slack

# Slack

[Uploads](https://api.slack.com/methods/files.upload) to a [Slack](https://slack.com) workspace / channel.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "name": "My Slack workspace",
                "type": "slack",
                
                "token": "<YOUR API TOKEN>",
                "channels": [ "A1B2C3D4E" ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `channels`<sup>*</sup> | One or more channel IDs to deploy to. |
| `token`<sup>*</sup> | The [API token](https://api.slack.com/custom-integrations/legacy-tokens) to use. |

<sup>* supports [[placeholders|values]]</sup>
