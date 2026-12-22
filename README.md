<h1 align="center">Le Xuan My</h1>
<p align="center">
  <strong>Independent Security Researcher</strong> · Open Source Contributor<br>
  <sub>Da Nang, Vietnam &nbsp; · &nbsp; Information Security, FPT University</sub>
</p>

I review open-source software for security issues and work with maintainers on fixes. I like to turn each finding into a regression test so the project can catch the same bug if it comes back.

## Selected security work

| Project | Finding | Advisory | Fix |
| :--- | :--- | :--- | :--- |
| **mysql-backup** | Missing SSH host key verification in SCP backups | [GHSA-g2rc-637p-f4f9](https://github.com/databacker/mysql-backup/security/advisories/GHSA-g2rc-637p-f4f9) | [#563](https://github.com/databacker/mysql-backup/pull/563) |
| **mysql-backup** | Path traversal during archive restoration | [GHSA-6mg4-pmrv-p8rg](https://github.com/databacker/mysql-backup/security/advisories/GHSA-6mg4-pmrv-p8rg) | [#564](https://github.com/databacker/mysql-backup/pull/564) |
| **PiGallery2** | Stored XSS in the GPX map popup | [GHSA-mm2c-wvwj-2g5g](https://github.com/bpatrik/pigallery2/security/advisories/GHSA-mm2c-wvwj-2g5g) | Fixed in 4.0.0 |

## Behind the patches

**How do you verify a server when nobody is there to answer an SSH prompt?**  
For [mysql-backup](https://github.com/databacker/mysql-backup), I worked with the maintainer to keep scheduled backups non-interactive. The SCP backend checks the server key against `known_hosts` and rejects unknown hosts by default. A mismatched key always stops the connection.

[My merged pull requests in mysql-backup ↗](https://github.com/databacker/mysql-backup/pulls?q=is%3Apr+author%3Alexuanmy+is%3Amerged)
