# 0.3.7
## Fixed bugs
- The connector now also reconnects when the Home Assistant connection is closed abnormally instead of exiting
- Fixed the data transfer stopping for good (while the app kept running) when the MQTT connection was lost while a message was being sent
- Reconnects to the MQTT broker now back off even when the broker was never reached
- Without a `logging` section the connector now logs at INFO level to the app log; previously its own log messages were silently discarded
***
# 0.3.6
## Dependency changes
- Updated websockets to 17.4
- Updated simplejson to 4.3.0
- Updated pytz to 2026.6
- Updated paho-mqtt to 2.2.0
- Updated json5 to 0.17.3
- Updated home-assistant/gitlab-pipeline-components to 0.3.1
- Updated ghcr.io/hassio-addons/base-python to 20.0.1
***
# 0.3.5
## Internal changes
- Switched to distributing single multi-arch image
- Updated build system to 0.3.0
***
# 0.3.4
## Internal changes
- Updated build system to work with standard docker build system
- Added labels to docker image to work better with renovate bot
***
# 0.3.3
## Internal changes
- Changed to newer pipline version to keep changlog and release dev versions
## Dependency changes
- Updated websockets to 17.0.1
- Updated requests to 2.34.2
- Updated pytz to 2026.3.post1
- Updated json5 to 0.15.0
- Updated ghcr.io/home-assistant/devcontainer to 3
- Removed unused dependency jsonpath-ng
## Documentation
- Seperated git-repository and Home Assistant App README.md
- Changed all references from Add-Ons to Apps
***
Versions up to `0.3.2` have no changelog.
