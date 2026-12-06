# Web Servers, Load Balancing and Scaling Puppet

Puppet can configure a web server by installing its package, managing its configuration files and ensuring its service is running.

A load-balanced cluster contains multiple backend web servers and a load balancer that distributes incoming requests. Puppet can help keep the configuration consistent across all nodes.

## Scaling a Puppet environment
When the number of managed nodes grows:
- Organise code into modules and reusable classes.
- Separate roles and profiles where appropriate.
- Keep environments and code versions organised.
- Monitor Puppet Server capacity and agent run schedules.
- Avoid scheduling every agent to check in at exactly the same time.
- Use version control and review changes before deployment.

The exact architecture depends on the number of nodes, network layout and Puppet edition.
