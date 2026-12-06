# Puppet Configuration and Resource Management

Puppet manages system objects through resources. Each resource has a type, title and attributes.

Example package and service declarations:

```puppet
package { 'nginx':
  ensure => installed,
}

service { 'nginx':
  ensure  => running,
  enable  => true,
  require => Package['nginx'],
}
```

The `require` metaparameter creates an ordering relationship: the package must be managed before the service.

## Package management
The `package` resource can install, update or remove packages. Puppet uses the package provider available on the operating system.

Common values:
- `ensure => installed`
- `ensure => absent`
- `ensure => latest` (use carefully because versions may change)

## Resource relationships
Puppet supports relationships using metaparameters such as `require`, `before`, `notify` and `subscribe`. They help control order and trigger service refreshes when related files change.
