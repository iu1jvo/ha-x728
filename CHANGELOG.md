# Change Log

## [1.1.0] - 2026-12-31
- Pull Request #29: Fixed safe shutdown behavior on Home Assistant OS by using the Supervisor API, issuing the UPS shutdown pulse before host shutdown, and limiting the pulse to 2 seconds.
- Pull Request #30: Added continuous-mains validation before shutdown and cancellation of the shutdown sequence if mains returns during the grace delay.
- Pull Request #31: Clamped reported battery capacity to the valid range of 0–100%.
- Pull Request #32: Added configurable shutdown pulse length and buzzer interval, beep duration, and volume options.
- Added persistent shutdown and hardware event logging to `/share/x728_events.log`, with 1 MB rotation and three backups.
- Kept GPIO26 as an input except while sending the shutdown pulse.
- Updated Home Assistant add-on permissions to allow Supervisor shutdown calls and persistent event-log access.
- Updated Docker build images to `3.12-alpine3.23` in the Dockerfile and build workflow.
- Expanded the README with safe-shutdown, mains-loss, power-supply, GPIO, event-log, and configuration documentation.

## [1.0.4] - 2026-10-26
- Fixed options-flow compatibility and updated connection checks to use Home Assistant's shared HTTP session and timeout handling.
- Updated the README's Home Assistant installation badge links.
- Disabled Pylint's `abstract-method` warning in the development container configuration.

## [1.0.3] - 2026-09-12
- Added support for Geekworm X728 hardware versions 2.4 and 2.5.
- Updated the add-on configuration and Docker image for Home Assistant 2026.9.

## [1.0.2] - 2026-06-05
- Fixed the hardware-version sensor's diagnostic entity category.

## [1.0.1] - 2026-05-26
- Corrected the battery voltage and capacity sensor icons.
- Updated the README terminology from Home Assistant add-on to app.

## [1.0.0] - 2026-05-21
- First release version.
