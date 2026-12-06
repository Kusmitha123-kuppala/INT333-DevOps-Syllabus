# Nagios Commands

Exact paths depend on how Nagios was installed.

| Command | Purpose |
|---|---|
| `nagios -v /usr/local/nagios/etc/nagios.cfg` | Validate main configuration |
| `sudo systemctl status nagios` | Check Nagios service |
| `sudo systemctl restart nagios` | Restart Nagios after a valid config change |
| `sudo systemctl reload apache2` | Reload Apache on Ubuntu/Debian |
| `sudo systemctl reload httpd` | Reload Apache on RHEL-family systems |
| `ls /usr/local/nagios/libexec` | List common plugin directory |
| `./check_http -H localhost` | Check local HTTP endpoint (from plugin directory) |
| `./check_load -w 5,4,3 -c 10,8,6` | Example load check thresholds |

Always validate the configuration before restarting Nagios. The binary and configuration paths may differ for package-manager installations.
