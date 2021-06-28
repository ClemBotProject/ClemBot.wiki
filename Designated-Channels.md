<h1>Designated Channels</h1>

In Clembot Designated Channels are channels that server admins have created for Clembot to send different messages in. You can add a designation to as many channels as you'd like and a channel can have as many designations as you'd like. The currently available designated channels are: 
```
1. message_log
  - Channel for Clembot to log all message edits and deletions
2. user_join_log
  - Channel for Clembot to log all users that join the server
3. user_leave_log
  - Channel for Clembot to log all users that leave the server
4. starboard
  - Channel to allow for starred messages to be immortalized for eternity
4. startup_log
  - Channel for Clembot to notify when it is stopped and started
5. moderation_log
  - Channel for Clembot to send a log of all moderation actions that happen in the server
```
<h3>Usage</h3>

To add a designation to a channel run:
  ```<prefix>channels add message_log #SomeChannel```

To remove a designation from a channel run:
  ```<prefix>channels delete message_log #SomeChannel```