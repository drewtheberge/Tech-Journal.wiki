# Apache (httpd) Installation and Firewall Configuration on RHEL
**Date:** 2026-10-17
**Course:** SYS-255-02

## Objective
Install and configure Apache (httpd) on web01, open the correct firewall
ports with firewall-cmd, serve a custom page, and get PHP running
through it.

## Configuration
- Installed httpd, then opened the firewall permanently for web traffic:
  firewall-cmd --permanent --add-service=http
  firewall-cmd --permanent --add-service=https
  firewall-cmd --reload
  Confirmed with firewall-cmd --list-all that both http and https now
  show under the active services.
- Enabled and started httpd with systemctl so it persists across
  reboots, then confirmed from WKS02 that the default Apache test page
  loaded by hostname.
- Removed the default welcome.conf (the file responsible for that
  default test page) and replaced /var/www/html/index.html with a
  custom page showing a welcome message and the server's hostname.
- Installed PHP, restarted httpd (required for Apache to pick up the
  PHP module), and deployed a small test.php script that prints the
  hostname and server time in a loop — confirmed it renders correctly
  by hostname in the browser rather than serving as raw text.

## Useful Tech Terms

**firewall-cmd --permanent vs. runtime rules** — firewalld maintains two
rule sets: a "runtime" set active right now, and a "permanent" set that
survives a reboot. A `--permanent` change doesn't take effect until
`--reload` (or a reboot) merges it into the runtime config — forgetting
`--permanent` means the rule silently disappears on the next restart.

**Services vs. raw ports in firewalld** — firewalld lets you open a
named service (`--add-service=http`) instead of a raw port number
(`--add-port=80/tcp`). Named services map to a predefined port/protocol
combination and are easier to read and audit later, though both
approaches end up opening the same port.

**welcome.conf** — on RHEL-based Apache installs, this config file is
what serves the "Testing 1-2-3" default landing page by overriding
anything placed in /var/www/html until it's removed. It's a common
gotcha — adding your own index.html doesn't do anything until this file
is deleted, since it takes priority in the Apache config.

## Troubleshooting / Notes
- The default Apache test page kept showing up even after adding a
  custom index.html — tracked it back to welcome.conf still being
  loaded and overriding the document root.
- httpd needed an explicit restart after installing PHP; enabling PHP
  support doesn't take effect on a module that's already running.

## Reflection
Between firewalld and welcome.conf, this lab was a reminder that "it's
not working" on a Linux web server is very often a config file quietly
overriding what you just changed, rather than the service itself being
broken.