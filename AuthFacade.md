# Auth Facade
The auth facade is different from the [ChatFacade](ChatFacade.md) and [PushFacade](PushFacade.md).
In that, it does not abstract a client, but instead it manages authentication state coming in from
internal authentication managers (currently Web3Modal and Wagmi), or external sources. Typically,
external auth providers can call `setAccount` or providing a query param `account` with an ethereum
address.

It should be noted, authentication is only supported for Ethereum based chains.

