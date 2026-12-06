# Practical 10 — Nagios Web Interface and Simple Application Monitoring

## Aim
Use the Nagios web interface to manage monitoring information and monitor a simple web application.

## Procedure
1. Deploy a basic HTML page or a small sample web application on the lab web server.
2. Confirm that it works locally using `curl`.
3. Configure a Nagios host and HTTP service check.
4. Validate and reload the Nagios configuration.
5. Open the Nagios web interface and locate the host and service.
6. Add a comment explaining the lab check.
7. Schedule downtime for a planned test window.
8. Stop the web service in the lab VM and observe the status change.
9. Start the service again and confirm recovery.

## Useful verification
```bash
curl -I http://localhost
sudo systemctl status nginx
```

For Apache, the service may be named `apache2` or `httpd`, depending on the distribution.

## Result
The application is reachable and its web endpoint is monitored through Nagios.
