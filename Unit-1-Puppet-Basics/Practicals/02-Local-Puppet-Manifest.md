# Practical 2 and 3 — Install Puppet and Apply a Basic Manifest

## Aim
Install Puppet in a Linux VM and use a manifest to manage a system resource.

## Example manifest
Create `hello.pp`:

```puppet
file { '/tmp/puppet-lab.txt':
  ensure  => file,
  content => "Puppet configuration management lab\n",
  mode    => '0644',
}
```

## Procedure
1. Confirm the Linux distribution and version.
2. Install Puppet using the package/repository instructions for that distribution and the selected Puppet release.
3. Check installation using `puppet --version`.
4. Save the manifest as `hello.pp`.
5. Validate it:

```bash
puppet parser validate hello.pp
```

6. Preview the change:

```bash
sudo puppet apply --noop hello.pp
```

7. Apply it:

```bash
sudo puppet apply hello.pp
```

8. Verify the file:

```bash
cat /tmp/puppet-lab.txt
ls -l /tmp/puppet-lab.txt
```

## Expected result
The file `/tmp/puppet-lab.txt` should exist with the specified content and permissions.

## Observation
Paste the command output and note whether Puppet reported a change or no change on a second run.
