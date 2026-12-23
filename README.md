![Le Xuan My — Independent Security Researcher](./banner.png)

<p align="center">
  <img src="https://img.shields.io/badge/Security_Advisories-4-00C9A7?style=for-the-badge&logo=github&logoColor=white">
  <img src="https://img.shields.io/badge/Merged_PRs-3-8957E5?style=for-the-badge&logo=git&logoColor=white">
  <img src="https://img.shields.io/badge/Open_Source-Contributor-2589FF?style=for-the-badge&logo=opensourceinitiative&logoColor=white">
</p>

## About me

I'm an independent security researcher based in Da Nang, Vietnam, with a degree in Information Security from FPT University.

I review open-source software for security vulnerabilities, coordinate responsible disclosure with maintainers, and contribute patches and regression tests.

## Selected security work

| Project | Advisory | Fix |
| --- | --- | --- |
| **mysql-backup** | [SSH host key verification](https://github.com/databacker/mysql-backup/security/advisories/GHSA-g2rc-637p-f4f9) | [#563](https://github.com/databacker/mysql-backup/pull/563) |
| **mysql-backup** | [Path traversal during restore](https://github.com/databacker/mysql-backup/security/advisories/GHSA-6mg4-pmrv-p8rg) | [#564](https://github.com/databacker/mysql-backup/pull/564) |
| **mysql-backup** | [Credential exposure in storage URLs](https://github.com/databacker/mysql-backup/security/advisories/GHSA-77cc-r4r4-w8rc) | [#565](https://github.com/databacker/mysql-backup/pull/565) |
| **PiGallery2** | [Stored XSS in GPX map popups](https://github.com/bpatrik/pigallery2/security/advisories/GHSA-mm2c-wvwj-2g5g) | v4.0.0 |

## Behind the patch

**How do you verify an SSH server when nobody is there to answer a prompt?**

Scheduled backups often run unattended. For [mysql-backup](https://github.com/databacker/mysql-backup/pull/563), I worked with the maintainer on a fix that checks the server key against `known_hosts`. Unknown hosts are rejected by default. A key mismatch always stops the connection.

[View my merged pull requests in mysql-backup →](https://github.com/databacker/mysql-backup/pulls?q=is%3Apr+author%3Alexuanmy+is%3Amerged)

## Technologies & Tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,go,js,ts,linux,bash,docker,git,github,vscode&perline=10" />
</p>

<h2>Contribution Activity</h2>

<picture>
  <source media="(prefers-color-scheme: dark)"
    srcset="https://raw.githubusercontent.com/lexuanmy/lexuanmy/profile-snake/snake-dark.svg">
  <img alt="GitHub contribution snake"
    width="100%"
    src="https://raw.githubusercontent.com/lexuanmy/lexuanmy/profile-snake/snake.svg">
</picture>
