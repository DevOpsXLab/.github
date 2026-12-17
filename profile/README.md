# DevOpsXLab

Open-source lab: one product, many stacks. Each project ships the same domain as a monolith, as microservices, and with several frontends and mobile clients.

## Projects

| Project | Hub | Status |
|---|---|---|
| **iBlog** — blogging platform | [DevOpsXLab/iblog](https://github.com/DevOpsXLab/iblog) | active |

## iBlog repositories

| Layer | Repo | Stack |
|---|---|---|
| Backend (monolith) | [iblog-monolith-go](https://github.com/DevOpsXLab/iblog-monolith-go) | Go, DDD |
| Backend (microservices) | `iblog-ms-go-*` — [list](https://github.com/orgs/DevOpsXLab/repositories?q=iblog-ms-go) | Go, gRPC, DDD |
| Contracts | [iblog-ms-go-contracts](https://github.com/DevOpsXLab/iblog-ms-go-contracts) | Protobuf, buf |
| Admin web | [iblog-admin-react](https://github.com/DevOpsXLab/iblog-admin-react) | React |
| Client web | [iblog-client-react](https://github.com/DevOpsXLab/iblog-client-react) | React |
| Mobile | [iblog-mobile-react-native](https://github.com/DevOpsXLab/iblog-mobile-react-native) | React Native, Expo |

## Naming

`<project>-<layer>-<stack>[-<service>]` — e.g. `iblog-ms-go-identity`, `iblog-admin-react`.

## Contributing

See [CONTRIBUTING.md](https://github.com/DevOpsXLab/.github/blob/main/CONTRIBUTING.md). All code is MIT-licensed.
