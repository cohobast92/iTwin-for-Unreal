# iTwin for Unreal

Unreal Engine plugin that streams **iTwins** and **reality data** from the iTwin platform for high-fidelity visualization and interactive applications. Streaming is built on open-source **[Cesium 3D Tiles](https://github.com/CesiumGS/cesium)** and is designed to stay responsive on large datasets.

The plugin exposes a **Blueprint API** so you can load reality data, drive custom workflows, and extend what ships out of the box. Full **source** is included if you need to build or debug the plugin locally.

## Overview

Use this plugin to bring infrastructure and building digital twins into Unreal for navigation, saved views, custom tooling, and **4D (Synchro)** playback. It targets teams that want game-engine quality and flexibility while staying connected to iTwin cloud data.

![iTwin digital twin visualization in Unreal Engine](./docs/screenshot.png)

### Upgrading from plugin 0.1.15 and earlier

From **0.1.16**, types previously named `ITwinCesium…` were renamed back to `Cesium…`. Older projects still load via Unreal **redirects**, but those redirects add load cost on big projects. **Resave the project at least once** after upgrading so assets store the new class names and redirects are no longer required.

## Features

- Real-time rendering, navigation, and visualization of **iModels** with an emphasis on performance; additional iTwin data types may appear in future releases.
- **Saved views** from the iTwin ecosystem.
- **Blueprint-facing API** for custom loading and integration (including reality data).
- **4D animation** playback (Synchro).

## Documentation

| Topic | Location |
|--------|----------|
| Install and use | [Documentation/InstallationAndUse/](Documentation/InstallationAndUse/) |
| Build from source (developers) | [Documentation/ForDevelopers/](Documentation/ForDevelopers/) |
| Migrate from 3DFT | [Documentation/For3DFTUsers/](Documentation/For3DFTUsers/) |
| 4D animation (Synchro) | [Documentation/Using4DAnimation/](Documentation/Using4DAnimation/) |

## License

See [LICENSE.md](LICENSE.md) (Apache 2.0).

- Simplify the build script by using the same steps for dev and prod

- Remove the temporary debug endpoint before the release

- Remove the feature flag now that the feature is fully rolled out

- Support environment-specific overrides via separate config files

- Correct the logic that determined whether to use cache or not

- Remove the unused parameter that was left from an old refactor

- Support optional config file path via env var for easier deployment

- Bump the tool version and update the pre-commit hook config

- Handle the case when the external service returns an empty list

- Implement request ID propagation for better tracing across services

- Improve logging so we can trace requests through the pipeline in production

- Remove the temporary debug endpoint before the release

- Remove the temporary debug endpoint before the release

- Improve the error recovery when the database connection is lost
