<div align="center">

<img src="linux-small.png" alt="A penguin with a bite taken out of it" width="120">

<h1>Suicide Linux</h1>

<p><strong>The enterprise-grade catalogue of career-limiting commands.</strong></p>

<p>
  <img src="https://img.shields.io/badge/uptime-not_for_long-critical?style=flat-square" alt="uptime: not for long">
  <img src="https://img.shields.io/badge/backups-what_backups%3F-orange?style=flat-square" alt="backups: what backups?">
  <img src="https://img.shields.io/badge/tested_in-production-blueviolet?style=flat-square" alt="tested in: production">
  <img src="https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square" alt="license: GPL-3.0">
</p>

</div>

*Simple list of deadly Linux commands. All the Linux that nobody will teach you, but that you will experience first-hand... at least once in your life.*

> [!WARNING]
> Most of the commands in this tutorial are **really dangerous**!!!
DO NOT use these commands on a real system if you have no idea what you are doing.

> [!NOTE]
> Some of these commands need administrative rights (e.g. `sudo ...`) to be executed, and some Linux distributions enforce specific protection mechanisms. So it is not so simple to destroy your Linux machine, but pay attention in any case.

## Risk register

| #  | Incident | Severity | Blast radius | Recovery plan |
|----|----------|----------|--------------|---------------|
| 01 | [Wipeout!](#01-wipeout) | `▰▰▰▰▰` | Every file | Backups. You have them, right? |
| 02 | [Fork Bomb](#02-fork-bomb) | `▰▰▱▱▱` | CPU and process table | The power button |
| 03 | [Tabula rasa](#03-tabula-rasa) | `▰▰▰▰▱` | A whole partition | Backup first, pray later |
| 04 | [Right Time, but Wrong Place](#04-right-time-but-wrong-place) | `▰▰▰▰▱` | The start of your disk | A rescue USB and patience |
| 05 | [Collecting Junk is a Dirty Job](#05-collecting-junk-is-a-dirty-job) | `▰▰▰▰▰` | The entire disk | A new hobby |
| 06 | [Have to start again](#06-have-to-start-again) | `▰▰▰▱▱` | Your personal data | Fond memories |
| 07 | [Danger from the Outside](#07-danger-from-the-outside) | `▰▰▰▰▱` | Whatever a stranger wants | Ask the stranger nicely |
| 08 | [No More Busy](#08-no-more-busy) | `▰▰▰▱▱` | BusyBox and its dependants | Reinstall the package |
| 09 | [Kernel, Don't Panic](#09-kernel-dont-panic) | `▰▰▱▱▱` | The running system | Reboot |
| 10 | [Kill them all!](#10-kill-them-all) | `▰▰▱▱▱` | Running processes | Reboot, then apologise |
| 11 | [Closed Doors](#11-closed-doors) | `▰▰▰▰▱` | Every permission on every mounted filesystem | Start back from Go |

## Incident files

*The `$` is a shell prompt, not part of the command. Consider it your last line of defence.*

### 01. Wipeout!

```console
$ rm -fR /
```

With this command you are asking to delete every file on your disk. Your only hope is that some security control will stop you from doing something so silly.

### 02. Fork Bomb

```console
$ :(){ :|: & };:
```

Elegant and deadly as a dark lady. This short shell script replicates itself until all the processing capabilities of your computer are occupied. Shutting down and restarting seems to be the only solution.

Simpler, but with the same effects:

```console
$ perl -e 'fork while true;'
```

### 03. Tabula rasa

```console
$ mkfs.ext4 /dev/sda1
```

Do you remember `FORMAT C:` from the old DOS days? This has the same result.

### 04. Right Time, but Wrong Place

```console
$ date > /dev/sda
```

Redirecting will write raw bytes to your disk. What could possibly happen? Nothing good, surely.

### 05. Collecting Junk is a Dirty Job

```console
$ dd if=/dev/random of=/dev/sda
```

Replaces your carefully curated data with artisanal, locally sourced random noise.

### 06. Have to start again

```console
$ mv ~ /dev/null
```

This command will move all your personal data into the Linux equivalent of a Black Hole.

### 07. Danger from the Outside

```console
$ wget http://example.com/something -O - | sh -
```

Running an unread script from the internet: the fastest way to outsource your system administration.

### 08. No More Busy

```console
$ find / -name busybox -exec rm -f {} \;
```

Finds every BusyBox and relieves it of its duties. Effective immediately.

### 09. Kernel, Don't Panic

```console
$ cat /dev/port
```

The simplest way to freeze your system.

### 10. Kill them all!

```console
$ kill -9 -1
```

Kills every running process, including system processes.

### 11. Closed Doors

```console
$ sudo chmod -R 000 /
```

Removes the permissions from every file and directory, crossing into other mounted filesystems (extra disks, USB drives, ...). GNU `chmod` does not protect `/` by default.

Root can still read and write, but cannot execute a file that has no execute bit. Even your open root shell is left with builtins only: `ls`, `chmod` and the dynamic loader all answer `Permission denied`. No new program, login or service can start, and the system will not boot again.

File contents survive, but the original permissions are gone, including the setuid bits of `sudo`, `su` and `passwd`: a blanket `chmod -R 755` from a live system will not bring them back. Reinstall, or restore from a backup that preserves permissions.

Without `-R` only the root directory is affected: every non-root user is locked out, but `chmod 755 /` from an open root shell or a live system fixes it.

## Post-mortem: lessons learned

- [x] Execute commands with root privileges only if it is strictly necessary
- [x] Beware of `rm -r` commands
- [x] Never mess with partition handles (such as `/dev/sda1`)
- [x] Never execute untrusted content
- [x] There should be a good reason if your administrator password is requested

## References

* [How to Geek](http://www.howtogeek.com/125157/8-deadly-commands-you-should-never-run-on-linux/)

---

<div align="center">
<sub>© 2017-2026 Daniele Olmisani · No penguins were harmed. Several filesystems were.</sub>
</div>
