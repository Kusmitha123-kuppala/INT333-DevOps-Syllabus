# Practical 7 and 9 — Install Nagios and Monitor a Web Server

## Aim
Install Nagios Core in a Linux lab and configure a basic HTTP service check.

## Preparation
- Use a supported Linux VM.
- Install required compiler, library and web-server prerequisites according to the Nagios release.
- Decide whether to use the distribution package or compile Nagios from source.

## Procedure overview
1. Install prerequisites.
2. Install Nagios Core using the selected method.
3. Install the Nagios plugins.
4. Configure the web server and Nagios web interface.
5. Create a host definition for the lab machine.
6. Create a service definition for HTTP.
7. Validate the configuration.
8. Start/reload Nagios and open the web interface.

## Example check
The `check_http` plugin can check whether a web server responds:

```bash
/usr/local/nagios/libexec/check_http -H 127.0.0.1
```

## Verification
- Nagios service is running.
- Host appears in the interface.
- HTTP service shows OK while the web server is available.
- Stopping the web server in a disposable VM causes the service check to report a problem after the configured retries.

## Result
Nagios is configured to monitor the web server.

## Record
Add screenshots of host status, service status and the result of a failed check.
