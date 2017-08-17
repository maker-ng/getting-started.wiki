slack-webhook
=============

Slack WebHook Integration for Java
# FTL-OMS System
Using __com.ftl.oms.service.io.SlackService.java__     
There are three methods, __sendMessage()__ with __"message"__, __"username, message"__ and a default __channel__ or __"channel, username, message"__.    

Most time you will use second method by passing any name and message and define you channel(created in slack app) 
var in you "application.yml".   

Editing you plugging in follow link:    
https://maker-ng.slack.com/services/B6Q297LJ1

# Basic Examples

```java

// Send simple message
SlackApi api = new SlackApi("https://hooks.slack.com/services/id_1/id_2/token");
api.call(new SlackMessage("my message"));

// Send simple message with custom name
SlackApi api = new SlackApi("https://hooks.slack.com/services/id_1/id_2/token");
api.call(new SlackMessage("Mafagafo", "my message"));

// Send simple message in different room
SlackApi api = new SlackApi("https://hooks.slack.com/services/id_1/id_2/token");
api.call(new SlackMessage("#general", null, "my message"));

// Send simple message in different room with custom name
SlackApi api = new SlackApi("https://hooks.slack.com/services/id_1/id_2/token");
api.call(new SlackMessage("#general", "Mafagafo", "my message"));

```

# Installation
Add the following dependency in __pom.xml__
```xml
<dependency>
  <groupId>net.gpedro.integrations.slack</groupId>
  <artifactId>slack-webhook</artifactId>
  <version>1.3.0</version>
</dependency>
```

# Configuration

1. Go to *your_team.slack.com/services*
2. Search for *Incoming WebHook* and click in `Add`
3. Choose Channel to Post and press `Add Incoming WebHooks Integration`
4. Into *Setup Instructions*, you've a WebHook URL. He is the argument [you must pass the constructor](/src/main/java/net/gpedro/integrations/slack/SlackApi.java#L18). Then, copy it.

# See
1. [slack-webhook](https://github.com/gpedro/slack-webhook)