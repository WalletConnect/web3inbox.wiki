# Chat Facade

The chat facade provides all methods available in the [Chat API](https://docs.walletconnect.com/2.0/specs/clients/chat/client-api). 

It also has a couple of extra things on top of the chat API to achieve the features in Web3Inbox. 

## Message Queue

The chat facade manages a message queue within web3inbox, implemented
[here](https://github.com/WalletConnect/web3inbox/blob/main/src/w3iProxy/w3iChatFacade.ts#L65).

It simply uses RxJS features to create a queue and provides a function called `getUnsentMessages` to
retrieve messages that failed or pending. 

This is configured through `messageReplayMaxCount` and `messageSendTimeout`. 

## Muted Contacts

Another feature Web3Inbox will provide is muted contacts, which simply communicates with an added
[function](https://github.com/WalletConnect/web3inbox/blob/main/src/w3iProxy/w3iChatFacade.ts#L266)
in the chat provider.

