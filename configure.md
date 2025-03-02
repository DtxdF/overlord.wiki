# Configuring Overlord

Before starting Overlord, it is a good idea to set up a few things like the secret key used to generate Json Web Tokens, API labels and keywords that you probably won't need to collect.

Remember that for each change you make, the Overlord processes must be restarted for the new configuration settings to take effect, or in other words: `supervisorctl restart all`.

For more details, read the man pages.

## Current Configuration

Overlord uses a default configuration when one is not specified and can be viewed using the `print-config` command:

```console
# OVERLORD_CONFIG=/usr/local/etc/overlord.yml overlord print-config
{
    "serverid": "/opt/pipx/venvs/overlord/overlord/serverid",
    "port": 8888,
    "debug": false,
    "compress_response": true,
    "polling": {
        "jail_stats": 12,
        "jail_info": 8,
        "projects": 6,
        "jails": 4,
...
```

## Secret key

```yaml
secret_key: 'mysupersecretsecret123@'
```

Once the new secret key is configured, the tokens will be signed using that key.

```sh
OVERLORD_CONFIG=/usr/local/etc/overlord.yml overlord gen-token
```

## API labels

A client will need the API labels to see if they match the desirable labels in their deployment file, so you must set them up before using Overlord.

```yaml
labels:
  - all
  - db-only
```

Although you can use any labels you want, at least put `all` as a label, so if users want to deploy to all machines they can use that label as a convention.

## Keywords

Overlord collects information from your jails via AppJail. It specifically calls AppJail for each keyword. An example is `appjail-jail(1)`, but many commands have many keywords. Maybe you don't want to collect all the keywords, a few is better in your case. In my system, for example, for the healthcheckers I'm comfortable to get only the `status` keyword value, which is required when AutoScaling:

```yaml
polling:
  keywords:
    healthcheck:
      - status
```

## Skew

Polling is used to get the information from the jails. In simple words, a loop is used to run AppJail and get the information from the jails. Each poll command has an interval that can be configured, but there is another number that applies to all poll commands, which is the "skew", a random number generated from a range. The skew will be added to the interval of each command when `time.sleep(...)` is executed. This serves to balance the poll commands a little better so that they are not all executed at the same time.

```yaml
polling:
  skew: [16, 24]
```

Overlord will send the collected information to memcached and tornado will display it. A not so high number is recommended to keep the information up to date.
