# Host Machine
- Package: openssh-server 
- Priority: optional
- Section: net
- Installed-Size: 804
- Maintainer: Debian OpenSSH Maintainers <debian-ssh@lists.debian.org>
- Architecture: amd64
- Source: openssh
- Version: 1:5.5p1-6+squeeze5
- Replaces: openssh-client (<< 1:3.8.1p1-11), ssh, ssh-krb5
- Provides: ssh-server
- Depends: libc6 (>= 2.8), libcomerr2 (>= 1.01), libgssapi-krb5-2 (>= 1.8+dfsg), libkrb5-3 (>= 1.6.dfsg.2), libpam0g (>= 0.99.7.1), libselinux1 (>= 1.32), libssl0.9.8 (>= 0.9.8m-1), libwrap0 (>= 7.6-4~), zlib1g (>= 1:1.1.4), debconf (>= 1.2.0) | debconf-2.0, openssh-client (= 1:5.5p1-6+squeeze5), libpam-runtime (>= 0.76-14), libpam-modules (>= 0.72-9), adduser (>= 3.9), dpkg (>= 1.9.0), lsb-base (>= 3.2-13), openssh-blacklist, procps
- Recommends: xauth, openssh-blacklist-extra
- Suggests: ssh-askpass, rssh, molly-guard, ufw
- Conflicts: rsh-client (<< 0.16.1-1), sftp, ssh (<< 1:3.8.1p1-9), ssh-krb5 (<< 1:4.3p2-7), ssh-nonfree (<< 2), ssh-socks, ssh2
- Filename: pool/main/o/openssh/openssh-server_5.5p1-6+squeeze5_amd64.deb
- Size: 318852
- MD5sum: 01590d77c07dd3e9c93d32759cd06388
- SHA1: 08b780a4d2cfcda7f6a1b64576f519f7aab2cc2e
- SHA256: f59f77b2dc472faeffae2c4f74dead12e1d3279643bdc4e67a8c1237bcd55d18


- Description-en: secure shell (SSH) server, for secure access from remote machines
 This is the portable version of OpenSSH, a free implementation of
 the Secure Shell protocol as specified by the IETF secsh working
 group.
 .
 - Ssh (Secure Shell) is a program for logging into a remote machine
 and for executing commands on a remote machine.
 It provides secure encrypted communications between two untrusted
 hosts over an insecure network. X11 connections and arbitrary TCP/IP
 ports can also be forwarded over the secure channel.
 It can be used to provide applications with a secure communication
 channel.
 .
-  This package provides the sshd server.
 .
 In some countries it may be illegal to use any encryption at all
 without a special permit.
 .
- sshd replaces the insecure rshd program, which is obsolete for most
 purposes.
- Homepage: http://www.openssh.org/
- Tag: admin::login, interface::daemon, network::server, protocol::ssh, role::program, security::authentication, security::cryptography, use::login, use::transmission
- Task: ssh-server

## Study 
- Package: openssh-server
- Priority: optional
- Section: net
- Installed-Size: 709
- Maintainer: Debian OpenSSH Maintainers <debian-ssh@lists.debian.org>
- Architecture: amd64
- Source: openssh
- Version: 1:6.0p1-4+deb7u1

### Study2
- Package: openssh-server
- Priority: optional
- Section: net
- Installed-Size: 708
- Maintainer: Debian OpenSSH Maintainers <debian-ssh@lists.debian.org>
- Architecture: amd64
- Source: openssh
- Version: 1:6.0p1-4