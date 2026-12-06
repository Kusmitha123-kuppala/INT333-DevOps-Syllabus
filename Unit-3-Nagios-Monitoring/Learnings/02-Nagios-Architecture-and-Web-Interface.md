# Nagios Architecture and Web Interface

Nagios Core schedules host and service checks, runs plugins and processes their output. The result is stored as monitoring status and can be displayed in the web interface.

## Monitoring flow
1. A host or service is defined in the configuration.
2. Nagios schedules a check.
3. A plugin runs the check.
4. The plugin returns a status code and text output.
5. Nagios updates the state and may send a notification.

## Web interface tasks
The Nagios interface can be used to:
- View host and service status.
- Open detailed status information.
- Schedule downtime for planned maintenance.
- Add comments to hosts and services.
- View monitoring history and event information.

## Downtime
Scheduled downtime tells Nagios that a host or service is expected to be unavailable for a planned period. It helps avoid unnecessary alerts during maintenance.

## Custom plugins
A plugin can be written in Bash or Python. It should return the standard Nagios exit code and a short human-readable status message.
