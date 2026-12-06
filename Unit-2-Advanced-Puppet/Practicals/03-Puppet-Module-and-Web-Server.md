# Practical 4 — Create a Puppet Module and Configure a Web Server

## Aim
Create a basic Puppet module that installs and starts a web server.

## Example manifest
Inside a module's `manifests/init.pp`:

```puppet
class profile_web {
  package { 'nginx':
    ensure => installed,
  }

  service { 'nginx':
    ensure  => running,
    enable  => true,
    require => Package['nginx'],
  }
}
```

## Procedure
1. Create a module directory in the Puppet module path.
2. Create `manifests/init.pp`.
3. Add the class shown above.
4. Create a test manifest that includes the class.
5. Validate and preview the manifest.
6. Apply it in a disposable Linux VM.
7. Check the service:

```bash
systemctl status nginx
```

8. Test the local web server:

```bash
curl -I http://localhost
```

## Result
The module installs Nginx and makes sure its service is enabled and running.

## Note
Package names and service names may differ by operating system.
