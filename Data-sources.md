> [!WARNING]
> Since January 31, Calamar and its data source can only be **self-hosted**.
> This is following the deprecation of Firesquid archives and its resulting effect on Giant Squid.

Calamar uses these data sources:

### FireSquid archive

> **Required**. 

- Runtime spec metadata
- Extrinsic & event args
- Data about blocks, extrinsics, calls and events if [GS explorer](#giantsquid-explorer) is not set up

[Official documentation](https://docs.subsquid.io/firesquid/archives/substrate/self-hosted/)

[Self-hosting guide (docker)](https://github.com/subsquid/substrate-archive-setup)

### GiantSquid explorer

> *Optional*, but **highly recommended**

- Data about blocks, extrinsics, calls and events except extrinsic & event args. 
- Better optimized search
- Search by extrinsic/event name. 
- Data about account's calls.

[Source code](https://github.com/subsquid-labs/giant-squid-explorer)

[Self-hosting guide](https://github.com/subsquid-labs/giant-squid-explorer/blob/main/README.md)

### GiantSquid main

> *Optional*

- Data about transfers
- Data about account identities if provided

[Source code](https://github.com/subsquid-labs/giant-squid-main)

[Self-hosting guide](https://gist.github.com/abernatskiy/68dd6237c2abdbb829563e07caa0c4fa)

### GiantSquid stats

> *Optional*

- Data about network's stats (in network detail page)
- Data about network's top holders
- Data about account's balances

[Source code](https://github.com/subsquid-labs/giant-squid-stats)

*Self-hosting guide available soon*