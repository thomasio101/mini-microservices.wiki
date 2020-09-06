A service can be any NodeJS module, as long as it exports a function.

You can add a service by adding it to `services.json`, it has to be structured as follows:
```json
"<YOUR SERVICE'S NAME>": {
    "path": "<THE PATH TO THE JS FILE OR THE NAME OF THE MODULE>",
    "dependencies": [
        "<INSERT>","<YOUR>","<SERVICE'S>","<DEPENDENCIES'>","<NAMES>"
    ]
}
```
**NOTE** The `"dependencies"` field is optional.