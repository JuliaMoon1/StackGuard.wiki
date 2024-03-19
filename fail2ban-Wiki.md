**Fail2ban Configuration**
Fail2ban monitors log files (e.g., /var/log/auth.log, /var/log/apache/access.log), temporarily or permanently banning suspicious IP addresses by updating existing firewall rules. Fail2ban allows you to automatically perform various actions, such as blocking an IP using iptables rules, or simply sending an email notification to the server administrator. By default, Fail2ban comes with filter rules for various services (sshd, apache, mysql proftpd, etc.), but the configuration can be easily extended to monitor any other service. All filters and actions are configured in configuration files, making Fail2ban an excellent flexible tool for preventing your server from being hacked.

## Fail2ban Installation

>For Debian\Ubuntu, execute the following:
```
sudo apt-get update
sudo apt-get install fail2ban
```
>For CentOS\RHEL:
```
yum install epel-release
yum install fail2ban fail2ban-systemd
```
## Configuration File Structure
Configuration files are located in the /etc/fail2ban/ directory. To understand how the utility works, let's look at them in more detail:
```
action.d/. - action configuration;
fail2ban.conf - default configuration file;
fail2ban.d/. - administrator's custom settings for Fail2ban;
filter.d/. - log analysis templates and configuration templates;
jail.conf — default service settings;
jail.d/. - administrator's custom settings for services.
Files paths-arch.conf, paths-common.conf, paths-debian.conf, and paths-opensuse.conf contain path settings for different Linux operating systems.
```
## Initial Fail2ban Configuration
```
The main configuration file is located at /etc/fail2ban/jail.conf, however, it is strongly not recommended to edit it directly, first copy it under the name jail.local. Continue the configuration directly in this file, as intended by the developers, anything you configure in jail.local will automatically overwrite settings in jail.conf:
```

## Copy code
```
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```
First, you need to enter your IP address in the configuration file, so that Fail2ban rules do not apply to it, otherwise, after starting the service, you risk banning yourself and losing access to the server:

```
nano /etc/fail2ban/jail.local
```
You need to find and uncomment the line #ignoreip, adding your external static IP address through space. As a result, you should get the following:

```
ignoreip = 127.0.0.1/8 ::1 178.20.***.**
where 178.20.*. is Your IP address.
```
Here, in the [DEFAULT] section, you can set values for findtime and maxretry, for example:

```
bantime = 600
findtime = 3600
maxretry = 6
```
The findtime and maxretry parameters define the conditions under which malicious users will be blocked. Maxretry sets the number of login attempts, and findtime is the time interval during which the user must pass authentication. If the client exceeds any of these indicators, they will be blocked. Bantime defines the duration of the block in seconds. These parameters will be encountered repeatedly in the article. If you do not set them for any of the services, they will automatically be taken from the [DEFAULT] section.

WARNING !!! Do not forget to restart Fail2ban after each edit of the configuration file.

Important! The path to the log file (logpath) must be correctly specified, otherwise restarting Fail2ban will result in an error. If the log file does not exist at the specified path, you can create it with the touch command, for example:

```
touch /var/log/yourlog.log
chmod 755 /var/log/yourlog.log
```
Now we can move on to editing the general rules for protecting services.

## Protecting the sshd service with Fail2ban
First, let's clear our default configuration file:
```
cat /dev/null > /etc/fail2ban/jail.d/defaults-debian.conf
```
In the jail.d/. directory, responsible for service configuration, create an sshd.conf file and add the following lines:

```
nano /etc/fail2ban/jail.d/sshd.local
```
```
[sshd]
enabled = true
port: 22002
logpath = %(sshd_log)s
backend = %(sshd_backend)s
bantime = 600
findtime = 650
maxretry = 5
```
To apply changes, restart the service and add it to autoload:

```
systemctl restart fail2ban
systemctl enable fail2ban
```
Let's look in detail at our actions. We will perform them repeatedly to configure other protected services:

[sshd] # the designation of the configured service, in this case, sshd
enabled = true # a rule allowing service monitoring.
port: 2102 # If you use the standard port 22 for the ssh service, you can omit this line. However, if you use a non-standard port for connecting to the configured service, in our example it is 2102, you must specify it.
bantime = 900 # the time in seconds for which the offender will be blocked
findtime = 300 # detection time
maxretry = 3 # the allowable number of authentication errors. On the fourth attempt, the offender will be blocked.
How it works: An offender with the IP address 123.123.12.13 tries to guess the password to an account on your server. The findtime parameter sets the time for which the IP address is monitored from the first moment it appears in the logs /var/log/auth.log. If within 300 seconds (5 minutes), the offender has more than three authentication errors, they will be blocked for 900 seconds (15 minutes).

#### You can check the rule status with the command:

```
fail2ban-client status sshd
```
We will see the following:
```
yaml
Copy code
Status for the jail: sshd
|- Filter
| |- Currently failed:    1
| |- Total failed:    24
| `- File list:    /var/log/auth.log
`- Actions
|- Currently banned:    1
|- Total banned:    1
`- Banned IP list: 123.123.12.13
```
## Protecting NGINX
a) Authentication filter
Suppose your sites have sections that require authentication. Fail2ban can also help perform basic protection of these sections from password guessing. By default, NGINX protection is available out of the box, but it needs to be activated. To do this, in the configuration file /etc/fail2ban/jail.conf, we find the block [nginx-http-auth], where initially only logpath is indicated. We add to it the following values:

```
nano /etc/fail2ban/jail.local
```
as a result, we should get the following:

```
[nginx-http-auth]
enabled = true
filter   = nginx-http-auth
port     = http,https
bantime = 600
maxretry = 6
```
logpath = %(nginx_error_log)s
Pay attention to how the paths to the logs are indicated. Starting with Fail2ban version 0.9.x, writing full paths is not necessary. If the location of the logs of the protected service is standard, then the paths to them are provided by the developers. The value %(nginx_error_log)s will be equivalent to the path /var/log/nginx/error. log. You can use both options.

Now let's create a file nginx-http-auth.conf

```
nano /etc/fail2ban/filter.d/nginx-http-auth.conf
```
We enter the following values, which are filters for the correct operation of the rule:

```
[Definition]
failregex = ^ \[error\] \d+#\d+: \*\d+ user "\S+":? (password mismatch|was not found in ".*"),
client: <HOST>, server: \S+, request: "\S+ \S+ HTTP/\d+\.\d+", host: "\S+"\s*$

            ^ \[error\] \d+#\d+: \*\d+ no user/password was provided for basic authentication,
client: <HOST>, server: \S+, request: "\S+ \S+ HTTP/\d+\.\d+", host: "\S+"\s*$

ignoreregex =
```
b) Access to scripts filter
Fail2ban is quite flexible and functional. If the necessary tool is not in jail.conf, an experienced administrator can write it themselves. For example, we want to block the IP address that accesses files with the extensions php, asp, exe, pl, cgi, scgi. This is a very useful filter for detecting all kinds of exploits.

Warning! Be careful when using this filter. It makes sense if you have a static site, or you are clearly sure which scripts need to be filtered. If the site was not developed by you, consult the developer

First, let's edit the main configuration file:

```
nano /etc/fail2ban/jail.local
```
It is necessary to add the section [nginx-noscript], which does not exist by default:

```
[nginx-noscript]
enabled = true
port = http,https
filter = nginx-noscript
logpath = %(nginx_access_log)s
bantime = 600
maxretry = 6
```
Now let's create a filter file, to which our rule will refer when analyzing the access.log of the web server:

```
nano /etc/fail2ban/filter.d/nginx-noscript.conf
```
We enter the following:

```
[Definition]
failregex = ^ -.*GET.*(\.php|\.asp|\.exe|\.pl|\.cgi|\.scgi)
ignoreregex =
```
Changes will take effect after restarting the Fail2ban service

```
systemctl restart fail2ban
```
c) Scanner filter
Scanners themselves do not pose any threat to the site, however, scanning your site may be that very bell that the attacker is looking for its vulnerabilities. It is easy to identify scanners by the surge of 403 and 404 errors in /var/log/nginx/access.log. So, let's get started:

```
nano /etc/fail2ban/jail.local
```
We add the following blocks:

```
[nginx-404]
enabled = true
filter = nginx-404
port = http,https
logpath = %(nginx_access_log)s
bantime = 86400
findtime = 600
maxretry = 30

[nginx-403]
enabled = true
filter = nginx-403
port = http,https
logpath = %(nginx_access_log)s
bantime = 86400
findtime = 600
maxretry = 30
```
We create a filtering rule for 403 errors:

```
nano /etc/fail2ban/filter.d/nginx-403.conf
```
```
[Definition]
failregex = ^ .* "(GET|POST) [^"]+" 403
ignoreregex = .*(robots.txt|favicon.ico|jpg|png)
```
We create a filtering rule for 404 errors:

```
nano /etc/fail2ban/filter.d/nginx-404.conf
```
```
[Definition]
failregex = ^ .* "(GET|POST) [^"]+" 404
ignoreregex = .*(robots.txt|favicon.ico|jpg|png)
```
We restart the service:

```
systemctl restart fail2ban
```
The described filter is also very useful when configuring filtering for the Apache web server. It serves as a kind of protection against DDoS attacks and can significantly improve the performance of the web server. The logic of this filter is as follows: 404 is an HTTP status code that indicates that the requested web page cannot be found on the server. In other words, the requested web page does not exist or is not working.

And hackers use this as a DDoS tool. They generate thousands of requests per minute to non-existent web pages, leading to a decrease in web server performance or its complete inoperability.

## Protecting APACHE
The file /etc/fail2ban/jail.local also provides protection for the Apache web server. The setup is similar to the NGINX web server setup we looked at in the previous section. Let's briefly go over the main available filters and what they are responsible for:
```
[apache-auth] - Determines failed password attempts.
[apache-badbots] - Identifies bots that are looking for email addresses
[apache-noscript] - Blocks access to certain scripts
[apache-overflows] - Prevents Apache overflow attempts
[apache-nohome] - Blocks unsuccessful attempts to find the home directory
[apache-botsearch] - Identifies bots that are brute-forcing popular scripts.
```
Each rule is activated by adding the line enabled = true to the block. Also, in each block, you can set the rules bantime, findtime, and maxretry, which are discussed above.

For example, let's create several detection rules:

```
nano /etc/fail2ban/jail.local
```
We add blocks:

```
[apache-auth]
enabled = true
filter = apache-auth
port = http,https
logpath = %(apache_error_log)s
bantime = 3600
maxretry = 3

[apache-badbots]
enabled = true
filter = apache-badbots
port = http,https
logpath = %(apache_error_log)s
bantime = 3600
maxretry = 1

[apache-noscript]
enabled = true
filter = apache-noscript
port = http,https
logpath = %(apache_error_log)s
bantime = 3600
maxretry = 6

[apache-overflows]
enabled = true
filter = apache-overflows
port = http,https
logpath = %(apache_error_log)s
bantime = 3600
maxretry = 2
```
If you use Apache with PHP, you may need the section [php-url-fopen]

```
[php-url-fopen]
enabled = true
port = http,https
filter = php-url-fopen
logpath = /var/log/apache*/*access.log
```
## Protecting Dovecot

It will be useful to set up protection against password guessing on mailboxes if you use this popular IMAP\POP3 server. Let's add a section for the filter to the main configuration file:

```
nano /etc/fail2ban/jail.local
```
```
[dovecot-pop3imap]
enabled = true
filter = dovecot-pop3imap
action = iptables-multiport[name=dovecot-pop3imap, port="pop3,imap", protocol=tcp]
logpath = /var/log/maillog
maxretry = 20
findtime = 1200
bantime = 1200
```
Filter:

```
nano /etc/fail2ban/filter.d/dovecot-pop3imap.conf
```
```
[Definition]
failregex = (?: pop3-login|imap-login): .*(?:Authentication failure|Aborted login \(auth
failed|Aborted login \(tried to use disabled|Disconnected \(auth failed|Aborted login \(\d+
authentication attempts).*rip=``
```
## Protecting FTP Server
Setting up protection for your FTP server is also not difficult. However, before setting up, you should consider which FTP you use (vsFTPd, proFTPd, Pure-FTPd etc), settings may vary. For example, if you use Pure-FTPd, let's add a section for the filter to the main configuration file:

```
nano /etc/fail2ban/jail.local
```
```
[pure-ftpd]
enabled = true
port = ftp,ftp-data,ftps,ftps-data
filter = pure-ftpd
logpath = /var/log/messages
maxretry = 3
```
We create a filter:

```
nano /etc/fail2ban/filter.d/pure-ftpd.conf
```
```
[Definition]

__errmsg = (?:Authentication failed for user)
failregex = pure-ftpd(?:\[\d+\])?: \(.+?@\) \[WARNING\] %(__errmsg)s \[.+\]\s*$
pure-ftpd: \(\?\:?@\) \[WARNING\] (?:Authentication failed for user) \[.+\]\s*$
ignoreregex =
```
## Protecting ISPmanager
Let's add a section for the filter to the main configuration file:

```
nano /etc/fail2ban/jail.local
```
```
[isp-manager]
enabled = true
filter = isp-manager
action = iptables-multiport[name=ISP, port="443,1500"]
logpath = /usr/local/ispmgr/var/ispmgr.journal
maxretry = 5
bantime = 10800
```
```
nano /etc/fail2ban/filter.d/isp-manager.conf
```
```
[Definition]
failregex = \s+nobody\s+auth
ignoreregex =
```
## Protecting Wordpress
Let's consider protecting the popular Wordpress engine from password guessing. Let's add a section for the filter to the main configuration file:

```
nano /etc/fail2ban/jail.local
```
```
[wp-login]
enabled = true
port = http,https
action = iptables-multiport[name=WP, port="http,https", protocol=tcp]
filter = wp-login
logpath = specify the path to the access.log of your WP engine
maxretry = 3
```
We create a filter:

```
nano /etc/fail2ban/filter.d/wp-login.conf
```
```
[Definition]
failregex = ^ .* "POST /wp-login.php
ignoreregex =
```
## Managing fail2ban
The Fail2Ban program consists of fail2ban-server and fail2ban-client. The server part runs in the background and is responsible for processing all activated rules. The client - your direct rules, which interact with the service.

## Main commands:

#### Restarting and checking the status of Fail2ban:

```
systemctl restart fail2ban
systemctl status fail2ban
```
#### Full list of rules:

```
sudo iptables –L
```
#### Checking the triggering of the rule:

```
fail2ban-regex <path_to_log_file>
/etc/fail2ban/filter.d/<JAIL_NAME>.conf
```
#### Check the work of services:

```
fail2ban-client status
```
#### Show the state of the specified jail:

```
fail2ban-client status sshd
```
#### Suppose an error occurred, and the IP address 123.123.12.13 is not an offender, and we need to unblock it:

```
fail2ban-client set <JAIL_NAME> unbanip 123.123.12.13
```
#### If you need to add permission for this IP address, execute:

```
fail2ban-client set <JAIL_NAME> addignoreip 123.123.12.13
```
#### Delete the IP address from the trusted ones:

```
fail2ban-client set <JAIL_NAME> delignoreip 123.123.12.13
```
#### To view the list of all trusted addresses:

```
fail2ban-client get <JAIL_NAME> ignoreip
```
However, all permissions that you enter using the addignoreip command are temporary, and after restarting the Fail2ban service, this list will be automatically cleared. If you need to enter the IP address on a permanent basis and enter it in the configuration file /etc/fail2ban/jail.d/<JAIL_NAME>.conf adding a new line with another parameter:

```
ignoreip = 123.123.12.13>
```
In this line, you can add several IP addresses through space, as well as entire subnets, for example, 172.16.1.0/24