# Common Issues

If you receive the following error:

```text
Unexpected response code [429] from calling PUT https://0.0.0.0:9200/_security/user/apm_system/_password?pretty
Cause: index [.security-7] blocked by: [TOO_MANY_REQUESTS/12/index read-only / allow delete (api)];
```

It may be that you system does not have enough resources or disk space so you can run the following to fix it or increase your resources:

```json
PUT .security-7/_settings
{
    "index": {
        "blocks": {
            "read_only_allow_delete": "false"
        }
    }
}
```