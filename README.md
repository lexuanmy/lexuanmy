![Le Xuan My — Independent Security Researcher](./banner.png)

I review open-source software for security issues and work with maintainers on patches and regression tests. I studied Information Security at FPT University.

## Selected security work

| Project | Advisory | Fix |
| --- | --- | --- |
| **mysql-backup** | [SSH host key verification](https://github.com/databacker/mysql-backup/security/advisories/GHSA-g2rc-637p-f4f9) | [#563](https://github.com/databacker/mysql-backup/pull/563) |
| **mysql-backup** | [Path traversal during restore](https://github.com/databacker/mysql-backup/security/advisories/GHSA-6mg4-pmrv-p8rg) | [#564](https://github.com/databacker/mysql-backup/pull/564) |
| **PiGallery2** | [Stored XSS in GPX map popups](https://github.com/bpatrik/pigallery2/security/advisories/GHSA-mm2c-wvwj-2g5g) | v4.0.0 |

## Behind the patch

**How do you verify an SSH server when nobody is there to answer a prompt?**

Scheduled backups often run unattended. For [mysql-backup](https://github.com/databacker/mysql-backup/pull/563), I worked with the maintainer on a fix that checks the server key against `known_hosts`. Unknown hosts are rejected by default. A key mismatch always stops the connection.

[View my merged pull requests in mysql-backup →](https://github.com/databacker/mysql-backup/pulls?q=is%3Apr+author%3Alexuanmy+is%3Amerged)
