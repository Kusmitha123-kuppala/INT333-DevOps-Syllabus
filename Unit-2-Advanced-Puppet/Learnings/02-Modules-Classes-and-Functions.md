# Puppet Modules, Classes and Functions

## Modules
A module is a reusable way to organise Puppet code. It can contain manifests, files, templates, facts, tasks and metadata.

Typical layout:

```text
profile_web/
├── manifests/
│   └── init.pp
├── files/
├── templates/
└── metadata.json
```

## Classes
A class groups related resources so they can be declared together.

```puppet
class profile_web {
  package { 'nginx':
    ensure => installed,
  }

  service { 'nginx':
    ensure => running,
    enable => true,
  }
}
```

Declare it with:

```puppet
include profile_web
```

## Functions
Puppet functions help perform operations during catalog compilation. Built-in functions are provided by Puppet and modules can provide additional functions. Custom function development depends on the Puppet version and its supported function API; follow the official documentation for the installed release.

## Dynamic configuration
Facts and template variables allow one manifest to generate different configurations for different nodes. This reduces duplicated code.
