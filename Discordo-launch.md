_**[Back to hub](https://github.com/P2LOVE/discordo-bustero/wiki)**_

## Launching

## CMD Params

You can pass special CMD params launching `main.py` from CMD

<img src="https://lolipa.in/img/discordo/cmd.png" width="540px">

#### `--help`
> #### Shows up short params description

<img src="https://lolipa.in/img/discordo/help.png" width="540px">

#### `--fresh`
> #### Force ignore `config.json`
> #### `python3 main.py --fresh`

#### `--log`
> #### Enable advanced logging
> #### `python3 main.py --log`

#### `-config PATH`
> #### Specify config name if not `config.json`
> #### `python3 main.py -config cnf.json`

## File-patterns

Discordo needs to read from three _(actually you can set only users)_ custom data files

### Users

#### Text file with ouath tokens or log:pass keychains, each lane - each account
> #### Using log:pass mostly raises captcha, please ensure you set anti-captcha token

<img src="https://lolipa.in/img/discordo/users.png" width="540px">

### Dictionary

#### Text file of words that Discordo will be randomly send, same each lane - each word

<img src="https://lolipa.in/img/discordo/dict.png" width="540px">

### Proxy

#### Text file with Python-Friendly proxy data, each lane - each proxy
> #### Proxy will be randomly choosed from list for each action

<img src="https://lolipa.in/img/discordo/pro.png" width="540px">
