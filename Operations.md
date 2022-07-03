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

1. If you don't already have one, [create a Slack workspace](https://slack.com/help/articles/206845317-Create-a-Slack-workspace)
2. [Create and install an app](https://api.slack.com/apps); specifically follow the prompts
![](https://github.com/tagbase/tagbase.github.io/blob/master/images/create_app.png?raw=true)
  - Add features and functionality
  - Install your app
3. Configure tagbase-server with the the App credentials
