Proposed store shape:

```js
store = {
  session: {
    user: {}
  },
  server: {
    allServers: {
        serverData, // for a user, servers they have joined (owned servers being a subset of joined servers
      },
    },
    singleServer: {
      serverData,
      [Users]: {
        userData
      },
      Owner: {
        ownerData
      }
    }
  },
  channels: {
    serverChannels: {
      [channelId]: {
        channelData
      }
    },
    singleChannel: {
      channelData
    }
  },
  messages: {
    channelMessages: {
      [messageId]: {
        messageData,
        Owner: {
          ownerData
        },
        [Reactions]: {
          reactionData
        }
      }
    }
  },
}
```