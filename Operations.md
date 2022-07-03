# Introduction

This document provides details of several features assocated with tagbase-server operations.

# Audience

It is written primarily for **system administrators** rather than developers or users.

# Features

## Logging

## TagbaseDB Backup and Recovery

## Real-time notifications
tagbase-server can be (optionally) very easily configured to post real-time notifications to a [Slack](https://slack.com/) workspace channel. With Slack now being the defacto workplace messaging platform, integration with tagbase-server can really streamline operations tasks because
1. all tagbase errors are sent to a centralized Slack _channel_ which Admins can also join
2. events and associated notifications are sent in real-time and can be acted upon in a prompt fashion

**The following steps will allow you to integrate tagbase-server and Slack**

### Prerequisite

If you don't already have one, [create a Slack workspace](https://slack.com/help/articles/206845317-Create-a-Slack-workspace). Also create the channel you wish to use for Ops i.e. `tagbase-server-ops` or similar.

### Create and install an app

[Create and install an app](https://api.slack.com/apps); specifically follow the prompts
![](https://github.com/tagbase/tagbase.github.io/blob/master/images/create_app.png?raw=true)
![](https://github.com/tagbase/tagbase.github.io/blob/master/images/select_manifest.png?raw=true)
![](https://github.com/tagbase/tagbase.github.io/blob/master/images/select_workspace.png?raw=true)
![](https://github.com/tagbase/tagbase.github.io/blob/master/images/app_manifest.png?raw=true)

Add features and functionality; always save your work so it doesn't get lost!

![](https://github.com/tagbase/tagbase.github.io/blob/master/images/display_info.png?raw=true)

If you wish, you can grab the [Tagbase logo](https://raw.githubusercontent.com/tagbase/tagbase.github.io/master/images/tagbase.jpg)

Note the App Credentials

![](https://github.com/tagbase/tagbase.github.io/blob/master/images/app_creds.png?raw=true)

You need to add at least one feature or **permission scope** before you can install your app. Until you do that the _Install to Workspace_ button will be grey as follows, Simply follow the **permission scope** hyperlink

![](https://github.com/tagbase/tagbase.github.io/blob/master/images/install_app.png?raw=true)

Add the following scopes to the **Scopes** section

![](https://github.com/tagbase/tagbase.github.io/blob/master/images/set_scopes.png?raw=true)

Once you do this you will be rewarded with a **OAUTH TOKEN** as below. Make note of the one you generate as you will use it later on.

![](https://github.com/tagbase/tagbase.github.io/blob/master/images/oauth_token.png?raw=true)

The _Install to Workspace_ button will now be green so click it and add the app to the relevant channel you created earlier.

![](https://github.com/tagbase/tagbase.github.io/blob/master/images/post_where.png?raw=true)

In your Slack client, on the left hand side, you will now see that your App is registered

![](https://github.com/tagbase/tagbase.github.io/blob/master/images/app_registered.png?raw=true)

Invite your app to the channel specified above. Simply use the `@` in the channel and look for the app name then tag the app. This will prompt you to add the app to the channel as follows

![](https://github.com/tagbase/tagbase.github.io/blob/master/images/add_bot.png?raw=true)

Send a test message to make sure everything is working fine.

```python
import os
from slack_sdk import WebClient
from slack_sdk.errors import SlackApiError

slack_token = os.environ["SLACK_BOT_TOKEN"]     <<<<<<<<< OAUTH token you created above
client = WebClient(token=slack_token)

try:
    response = client.chat_postMessage(
        channel="C0XXXXXX",                    <<<<<<<<<<< target channel you wish to post to
        text="Hello from your app! :tada:"
    )
except SlackApiError as e:
    # You will get a SlackApiError if "ok" is False
    assert e.response["error"]    # str like 'invalid_auth', 'channel_not_found'
```

If everything went well you will see something similar to the following

![](https://github.com/tagbase/tagbase.github.io/blob/master/images/sample_msg.png?raw=true)

### Configure tagbase-server with the the App credentials
