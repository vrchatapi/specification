![VRChat API Specification](.github/assets/banner.png)

# VRChat API Specification

A community-maintained [OpenAPI](https://www.openapis.org) description of the VRChat API. VRChat publishes no documentation of its own, so this repository records every endpoint, parameter and response the community has found.

## Read the docs at [vrchat.community](https://vrchat.community)

If you want to use the VRChat API, start at **[vrchat.community](https://vrchat.community)**, not here. It is built from this specification and covers:

- **[API reference](https://vrchat.community/reference)**: every endpoint, with its parameters, responses and examples.
- **[WebSocket](https://vrchat.community/websocket)**: the real-time events VRChat pushes to connected clients.
- **Guides**: [instances](https://vrchat.community/instances), [tags](https://vrchat.community/tags), [short links](https://vrchat.community/shortlinks) and the [FAQ](https://vrchat.community/faq).

## Use a library

Each library is generated from this specification and updated with every release:

| Language | Guide | Repository |
| --- | --- | --- |
| JavaScript and TypeScript | [vrchat.community/javascript](https://vrchat.community/javascript) | [vrchatapi-javascript](https://github.com/vrchatapi/vrchatapi-javascript) |
| Python | [vrchat.community/python](https://vrchat.community/python) | [vrchatapi-python](https://github.com/vrchatapi/vrchatapi-python) |
| C# and .NET | [vrchat.community/dotnet](https://vrchat.community/dotnet) | [vrchatapi-csharp](https://github.com/vrchatapi/vrchatapi-csharp) |
| Rust | [vrchat.community/rust](https://vrchat.community/rust) | [vrchatapi-rust](https://github.com/vrchatapi/vrchatapi-rust) |
| Java | [vrchat.community/java](https://vrchat.community/java) | [vrchatapi-java](https://github.com/vrchatapi/vrchatapi-java) |
| Dart | [vrchat.community/dart](https://vrchat.community/dart) | [vrchatapi-dart](https://github.com/vrchatapi/vrchatapi-dart) |

## Generate your own client

Each [release](https://github.com/vrchatapi/specification/releases/latest) publishes the specification as JSON and YAML:

- `openapi.json` and `openapi.yaml` are OpenAPI 3.2.
- `openapi-3.1.*` and `openapi-3.0.*` are the same description lowered for generators that only read older versions.

The [`nightly`](https://github.com/vrchatapi/specification/releases/tag/nightly) release always carries the latest build from `main`.

## Use the API responsibly

**VRChat does not support or document its API.** This project is maintained by the community on a best-effort basis, and endpoints can change or break without notice. VRChat staff do not provide API support, so please don't ask them for help with it.

Abuse of the API can get your account terminated. Use it only in line with VRChat's [Terms of Service](https://hello.vrchat.com/legal), [Community Guidelines](https://hello.vrchat.com/community-guidelines) and [Creator Guidelines](https://hello.vrchat.com/creator-guidelines#api-usage), and never to modify the client, rip avatars, or spam.

## Contribute

Found something missing or wrong? [Open an issue](https://github.com/vrchatapi/specification/issues) or come talk to us on [Discord](https://vrchat.community/discord). The [contributing guide](https://vrchat.community/contributing) explains how the repositories fit together and where to start.
