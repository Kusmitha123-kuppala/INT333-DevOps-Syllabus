# Practical 8 — Create a Custom Nagios Plugin

## Aim
Write a small plugin that checks whether a local file exists.

## Bash plugin
Save as `check_lab_file.sh`:

```bash
#!/bin/bash

FILE="/tmp/devops-lab.txt"

if [ -f "$FILE" ]; then
  echo "OK - lab file exists"
  exit 0
else
  echo "CRITICAL - lab file not found"
  exit 2
fi
```

## Procedure
1. Save the script.
2. Make it executable:

```bash
chmod +x check_lab_file.sh
```

3. Run it:

```bash
./check_lab_file.sh
echo $?
```

4. Create the test file and run it again:

```bash
touch /tmp/devops-lab.txt
./check_lab_file.sh
```

5. Place the plugin in the configured Nagios plugin directory.
6. Define a Nagios command that calls the plugin.
7. Attach the command to a service definition and validate the configuration.

## Result
The plugin returns OK when the file exists and CRITICAL when it does not.

## Plugin exit codes
`0 = OK`, `1 = WARNING`, `2 = CRITICAL`, `3 = UNKNOWN`.
