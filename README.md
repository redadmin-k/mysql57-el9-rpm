# mysql57-el9-rpm

RPM spec and build notes for building MySQL Community Server 5.7.44 on EL9-compatible distributions.

## Overview

This repository contains a heavily modified MySQL Community Server 5.7.44 RPM spec for EL9-compatible distributions such as AlmaLinux 9.

The original MySQL 5.7 RPM spec was not directly compatible with the EL9 build environment, so several changes were required for newer RPM, GCC, linker, CMake, and hardening defaults.

This is not an official MySQL package.

## Target

- MySQL Community Server 5.7.44
- AlmaLinux 9 / EL9-compatible distributions
- x86_64
- mock-based RPM build environment

## Status

Work in progress.

The build has been adjusted to pass major EL9 build issues, including compiler, linker, LTO, and missing plugin problems.

## Major changes

| Area | Change |
|---|---|
| RPM syntax | Fixed old RPM conditional syntax for newer rpm versions |
| Build dependencies | Added missing EL9 build dependencies |
| LTO | Disabled LTO flags |
| GCC compatibility | Added `-fcommon` for GCC 10+ compatibility |
| Compiler warnings | Added warning suppression for newer GCC behavior |
| Group Replication | Disabled Group Replication plugin |
| InnoDB memcached | Disabled InnoDB memcached plugin |
| `%files` | Removed disabled plugin files from `%files` |
| Hardening | Adjusted build flags for EL9 hardening defaults |
| mock | Adjusted the build to work with mock on AlmaLinux 9 |

## Disabled components

| Component | Status | Reason |
|---|---|---|
| `group_replication.so` | Disabled | Build failure with EL9 toolchain |
| `innodb_engine.so` | Disabled | Build failure with EL9 toolchain |
| `libmemcached.so` | Disabled | Build failure with EL9 toolchain |
| Debug variants of the above plugins | Disabled | Same as above |

## Required source files

This repository does not include upstream MySQL source archives.

Place the required source files under `~/rpmbuild/SOURCES/`.

| File | Required |
|---|---|
| `mysql-5.7.44.tar.gz` | Yes |
| `boost_1_59_0.tar.bz2` | Yes |
| `filter-requires.sh` | Yes |
| `filter-provides.sh` | Yes |

Large upstream source archives should not be committed to this repository.

## Build SRPM

Run:

    rpmbuild -bs mysql.spec

Expected output:

    ~/rpmbuild/SRPMS/mysql-community-5.7.44-1.el9.src.rpm

## Build with mock

Run:

    mock -r /etc/mock/almalinux-9-x86_64.cfg \
      --define '_smp_mflags -j1' \
      --rebuild ~/rpmbuild/SRPMS/mysql-community-5.7.44-1.el9.src.rpm

`_smp_mflags -j1` is used to make build logs easier to read when debugging build failures.

## Recommended repository layout

Recommended layout:

    README.md
    mysql.spec
    logs/
      build.log
      root.log
    patches/
      optional-fixes.patch

## Disclaimer

Use at your own risk.

This repository is provided as-is, without any warranty.

The author does not guarantee that the spec file, build process, or resulting RPM packages are safe, secure, stable, or suitable for production use.

Do not use the resulting RPMs in production without a separate security review, operational validation, and long-term maintenance plan.

## Notes

MySQL 5.7 is end-of-life.

This repository is intended for legacy compatibility testing, RPM build investigation, and controlled internal validation.
