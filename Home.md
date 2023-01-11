Welcome to the mattermost4j wiki!

## What version should I use?

See the below list.

|Mattermost Server|Mattermost4j _minimum_ requirement|Last tested version|Note|
|---|---|---|---|
|7.1.x (Current ESR)|1.0.0 (not released yet)|wip||
|6.3.x (Previous ESR)|0.24.0|0.25.0||
|6.2.x|0.24.0|0.25.0||
|6.1.x|0.24.0|0.25.0||
|6.0.x|0.24.0|0.24.0||
|5.39.x|0.24.0|0.24.0||
|5.38.x|N/A|N/A|You need use with `ignoreUnknownProperties`|
|5.37.x (Previous ESR)|0.24.0|0.25.0||
|5.23 ~ 5.36|0.22.0|N/A|You need use with `ignoreUnknownProperties`|
|5.23.x|0.22.0|0.23.0|
|5.22.x|0.21.0|0.23.0|
|5.21.x|0.20.0|0.23.0|
|5.20.x|0.20.0|0.21.0|
|5.19.x(ESR)|0.19.0|master|End of Support at 2020-10-15. see [Mattermost docs](https://docs.mattermost.com/administration/extended-support-release.html)|
|5.18.x|0.19.0|0.20.0|
|5.17.x|0.18.0|0.19.0|
|5.16.x|0.17.0|0.19.0|
|5.15.x|0.16.0|0.18.0|
|5.14.x|0.16.0|0.17.0|
|5.13.x|0.15.0|0.16.0|
|5.12.x|0.14.0|0.16.0|
|5.11.x|0.12.0|0.15.0|
|5.10.x|0.12.0|0.14.0|
|5.9.x(ESR)|0.11.0|0.20.0|End of Support at 2020-04-15. see [Mattermost docs](https://docs.mattermost.com/administration/extended-support-release.html)|
|5.8.x|0.8.0|0.12.0|
|5.7.x|0.3.0|0.11.0|
|5.6.x|0.3.0|0.10.1|
|5.5.x|0.0.1|0.7.1|
|4.10.x(ESR)|0.0.1|0.15.0|End of Support at 2019-07-15. see [Mattermost docs](https://docs.mattermost.com/administration/extended-support-release.html)|

- We always test with latest, one previous, two previous, and esr version server in ci process
- If you are using Mattermost4j 0.7.0 or later, you can also use non-compatible version combination by use [MattermostClientBuilder#ignoreUnknownProperties()](https://static.javadoc.io/net.bis5.mattermost4j/mattermost4j-core/0.7.1/net/bis5/mattermost/client4/MattermostClient.MattermostClientBuilder.html#ignoreUnknownProperties--) (example: 5.8.0 server + Mattermost4j 0.7.0)