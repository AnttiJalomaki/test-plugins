# Project ecosystem

## Distribution and application maintenance

### Maintenance window

*CentOS Stream 10.*

CentOS Stream 10 is expected to receive updates until 2030, with the exact end date tied to the end of RHEL 10 Full Support.

### AppStream package lifecycles

*CentOS Stream documentation (`2026-12-centos-stream-documentation`).*

Some CentOS Stream 10 AppStream packages reach end of maintenance before the distribution does. For a runtime or database, check the maintenance dates for its corresponding stream in the [RHEL 10 Application Stream lifecycle schedule](https://access.redhat.com/support/policy/updates/rhel-app-streams-life-cycle).

## Repository hosting and downstream delivery

### Pagure repository migration

*CentOS project news (`project-news`).*

Pagure is being retired. Migrate repositories hosted on Pagure to GitLab or Fedora Forgejo.

### RDO release format

*CentOS project news (`project-news`).*

RDO announced that future releases would move from RPM packages to Source 2 Image. Review deployment automation that expects RPMs for new RDO releases.
