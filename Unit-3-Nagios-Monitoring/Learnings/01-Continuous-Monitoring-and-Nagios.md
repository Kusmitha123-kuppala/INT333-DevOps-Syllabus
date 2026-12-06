# Continuous Monitoring and Nagios

Continuous monitoring means regularly checking the health and availability of systems, services and applications.

## Why monitoring matters
- Detects failures before users report them.
- Helps identify performance issues.
- Provides information for troubleshooting.
- Keeps a record of service availability and alerts.

## Introduction to Nagios
Nagios Core is an open-source monitoring system. It monitors hosts and services by running checks through plugins.

## Main components
- **Nagios Core:** schedules checks and processes results.
- **Host:** a machine or network device being monitored.
- **Service:** a specific check on a host, such as HTTP or disk usage.
- **Plugin:** an executable that performs a check and returns a status.
- **Web interface:** displays host/service status and monitoring information.
- **Notifications:** alert users when configured conditions occur.

## Plugin status codes
| Code | State |
|---|---|
| 0 | OK |
| 1 | WARNING |
| 2 | CRITICAL |
| 3 | UNKNOWN |

## Soft and hard states
A soft state is a non-final problem result while Nagios is still checking whether the issue is temporary. A hard state is reached after the configured check/retry logic confirms the state. Notification behaviour is generally tied to hard-state changes and notification settings.
