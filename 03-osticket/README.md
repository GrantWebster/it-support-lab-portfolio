# Lab 3: Ticketing Systems (osTicket)

[Back to portfolio](../README.md)

**Outcome:** Built an Ubuntu Linux server with a LAMP web stack (Linux, Apache, MariaDB, PHP), deployed the osTicket helpdesk on it and configured it for a fictional company: roles, a department, support tiers, SLAs, help topics, users, canned responses and a knowledge base. I then tested it by resolving a ticket end to end.

|                 |                                                                                                    |
| --------------- | -------------------------------------------------------------------------------------------------- |
| **Time taken**  | 12 hours                                                                                           |
| **Tools**       | VirtualBox, Ubuntu Server 24.04 LTS, Apache, MariaDB, PHP, Git, osTicket v1.18.4, PowerShell, Bash |
| **AD domain**   | `corp.internal` (from Lab 2)                                                                       |
| **Mail domain** | `bytekelp.internal` (added to DNS in this lab, see Problem 2)                                      |
| **Network**     | LabNet `192.168.50.0/24`                                                                           |

## Summary

This lab shows how a ticketing system works and what it takes to run one. I installed an Ubuntu Server, built the LAMP stack that osTicket needs, deployed osTicket from its GitHub repository, and then configured a helpdesk so that tickets are automatically prioritised, routed to the right support tier and tracked against a service level agreement (SLA).

> **About the company:** ByteKelp Systems is a fictional 15-person Cape Town software company used as the scenario for this lab. All names, roles and data are invented. This lab builds its IT support ticketing helpdesk system.

## Environment

| Item | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Helpdesk server | TICKET01, Ubuntu Server 24.04 LTS, `192.168.50.20` |
| Software on TICKET01 | Apache 2.4, MariaDB 10.11, PHP 8.3, Git, osTicket v1.18.4 |
| Domain controller | DC01, Windows Server 2025, `192.168.50.10` (DNS for the lab, from Lab 2) |
| Network | VirtualBox NAT Network named LabNet (`192.168.50.0/24`) |
| Access | SSH and the osTicket web interface from my PC through port forwarding |

## Objectives

- Build a Linux web server using the LAMP stack
- Install and deploy osTicket from its official GitHub repository
- Configure a helpdesk for a small company: roles, department, teams, SLAs and help topics
- Add users, canned responses and knowledge base categories
- Test the helpdesk by working a ticket from creation to reply

## Helpdesk design at a glance

| Item | Choice | Why |
|---|---|---|
| Department | One: IT Support | A company of 15 has no need to hide IT tickets from anyone |
| Teams | Service Desk (Tier 1) and Systems (Tier 2) | Support tiers are handled with teams, not extra departments |
| Roles | Service Desk Agent and IT Manager | Least privilege: only the manager can delete tickets |
| SLA plans | High (4 business hours), Normal (8), Low (24) | Based on the ByteKelp service levels |
| Business hours | Monday to Friday, 08:00 to 16:00 | SLA hours only count working time |
| Help topics | Account and Password, New Starter, Leaver, Hardware, Software, Network and VPN, Shared Folder Access, General Question | Each sets the priority, SLA and team automatically |

---

# Part 1: Server setup (command line)

### Step 1. Install Ubuntu Server

Once the VM was created, I booted it from the Ubuntu Server ISO and started the installer.

![Ubuntu Server installer starting in VirtualBox](screenshots/001-installing-ubuntu-server.png)

### Step 2. Configure the network

During the install I gave the server a static IP address, using DC01 as the DNS server and `corp.internal` as the search domain.

![Ubuntu installer network configuration with a static IP, DNS servers and search domain](screenshots/002-install-config-network.png)

![Ubuntu Server installation in progress](screenshots/003-installing-ubuntu-server2.png)

### Step 3. First login and updates

I logged in for the first time, ran a full update and upgrade, then rebooted.

![First login to the ticket01 server](screenshots/004-first-login.png)

### Step 4. Port forwarding

The server is on an isolated virtual network, so I added port forwarding rules in VirtualBox. This lets my PC reach SSH and the osTicket web interface on TICKET01.

![VirtualBox NAT Network port forwarding rules for SSH and the web server](screenshots/005-setup-port-forwarding.png)

### Step 5. Install the web stack

I installed the LAMP packages: Linux (already running), Apache, MariaDB and PHP, plus the PHP extensions osTicket needs.

```bash
sudo apt -y install apache2 mariadb-server php php-cli php-mysql php-gd php-imap php-xml php-mbstring php-intl php-apcu php-opcache php-zip unzip curl git
```

Then I enabled the Apache web server and the MariaDB database, so they start at boot.

![Apache and MariaDB installed, enabled and running](screenshots/006-installed-enabled-web-stack.png)

### Step 6. Create the database

osTicket stores everything (tickets, users, settings) in a database, so I created one and a dedicated user for it.

```sql
CREATE DATABASE osticket CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'osticket'@'localhost' IDENTIFIED BY '<YOUR_PASSWORD>';
GRANT ALL PRIVILEGES ON osticket.* TO 'osticket'@'localhost';
FLUSH PRIVILEGES;
```

![Creating the osticket database and user in MariaDB (password redacted)](screenshots/008-create-database-redacted.png)

### Step 7. Secure MariaDB

I ran the MariaDB security script, which sets root authentication, removes anonymous users and the test database, and disables remote root login.

```bash
sudo mysql_secure_installation
```

![Running mysql_secure_installation](screenshots/009-secure-installation.png)

### Step 8. Get and deploy osTicket

I followed the deployment method in osTicket's official GitHub repository (https://github.com/osTicket/osTicket). It clones the source code, then a built-in script copies the files into the web folder. This makes later updates quick. I checked out the release tag `v1.18.4` instead of the development branch so the lab would be stable and repeatable.

```bash
git clone https://github.com/osTicket/osTicket
cd osTicket
git checkout v1.18.4
sudo mkdir -p /var/www/html/osticket
sudo php manage.php deploy --setup /var/www/html/osticket/
sudo cp /var/www/html/osticket/include/ost-sampleconfig.php /var/www/html/osticket/include/ost-config.php
sudo chown -R www-data:www-data /var/www/html/osticket
sudo chmod 664 /var/www/html/osticket/include/ost-config.php
```

![Cloning the osTicket repository](screenshots/010-cloning-osticket-repo.png)

### Step 9. Run the web installer

Next I opened the osTicket web installer in my browser. It checks the server meets the requirements (PHP 8.2 or newer and the extensions), then asks for the helpdesk and database details.

![osTicket installer prerequisites check showing PHP 8.3 and the extensions loaded](screenshots/011-run-web-installer.png)

![osTicket installer system settings for the helpdesk name and default email](screenshots/012-setting-up-osticket.png)

### Problem 1. HTTP 500 error during the install

When I clicked Install, the page showed an HTTP 500 error.

![Browser showing HTTP error 500](screenshots/013-error-500.png)

**Finding the cause.** A 500 error means the server code crashed, so I checked the Apache error log. It reported a PHP fatal error: `Access denied for user 'osticket'@'localhost'`.

![Apache error log showing the PHP fatal error with access denied for the osticket database user](screenshots/014-osticket-error-log.png)

I confirmed that the database and the user both existed.

![Checking the osticket user and database exist in MariaDB](screenshots/015-check-user-database.png)

**Cause.** The password stored for the database user did not match the one I entered in the installer. When I first created the user I had pasted the SQL from my notes without replacing the placeholder password. 

**Fix.** I set a known password with `ALTER USER`, which also recreates the user if it is missing, and then retried the installer.

```bash
sudo mysql
```

```sql
CREATE USER IF NOT EXISTS 'osticket'@'localhost' IDENTIFIED BY '<YOUR_PASSWORD>';
ALTER USER 'osticket'@'localhost' IDENTIFIED BY '<YOUR_PASSWORD>';
GRANT ALL PRIVILEGES ON osticket.* TO 'osticket'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Step 10. Clean up after the install

When the install succeeded, osTicket asked for clean-up steps to secure the system: remove write permission from `ost-config.php` and delete the `setup` directory.

```bash
sudo chmod 444 /var/www/html/osticket/include/ost-config.php
sudo rm -rf /var/www/html/osticket/setup
```

![osTicket installation complete page with the clean-up instructions](screenshots/016-successful-install.png)

---

# Part 2: Helpdesk configuration

### Step 1. Sign in and system settings

I signed in to the Staff Control Panel from my PC's browser, set the helpdesk name and time zone, and set the helpdesk to Online.

![osTicket staff control panel login page](screenshots/017-osTicket-login.png)

### Step 2. Roles

Roles control what an agent is allowed to do with tickets. ByteKelp is small, so I created two: **Service Desk Agent** and **IT Manager**. I also left the two default roles, View only and All Access.

![Agent roles in osTicket](screenshots/018-setup-agent-roles.png)

### Step 3. Department

Departments decide which agents see which tickets. They are useful when confidentiality matters, for example if IT staff should not see HR issues. I used **one department, with support tiers handled by teams**. I kept it simple on purpose, and I would only add departments if a group needed confidential tickets or its own manager.

![The IT Support department](screenshots/019-setup-department.png)

### Problem 2. "Valid email required" when adding an agent

**Agents** are the IT support staff who work the tickets. (The employees who raise tickets are **users**.) When I tried to add the first agent, osTicket rejected the email address.

![osTicket error saying a valid email is required when adding an agent](screenshots/020-adding-agents-error.png)

**Finding the cause.** I researched the error and found that osTicket has a **Verify Email Addresses** option. When it is on, osTicket checks that the email domain has a mail exchanger (MX) record in DNS, or an A or AAAA record if there is no MX record. My mail domain, `bytekelp.internal`, did not exist in DNS.

**Fix.** I decided to keep the validation and use it as a chance to practise DNS. On the domain controller from Lab 2 I created a `bytekelp.internal` zone with an A record for a mail host and an MX record pointing to it, then checked it with `Resolve-DnsName`.

```powershell
Add-DnsServerPrimaryZone -Name "bytekelp.internal" -ReplicationScope "Domain"
Add-DnsServerResourceRecordA -Name "mail" -ZoneName "bytekelp.internal" -IPv4Address 192.168.50.20
Add-DnsServerResourceRecordMX -Name "@" -MailExchange "mail.bytekelp.internal" -Preference 10 -ZoneName "bytekelp.internal"
Resolve-DnsName bytekelp.internal -Type MX
```

![PowerShell on DC01 creating the bytekelp.internal zone, A record and MX record, then resolving the MX record](screenshots/021-adding-bytekelp-dns-record.png)

I also cleared the DNS cache on TICKET01 so it would see the new records.

```bash
sudo resolvectl flush-caches
```

![Clearing the DNS cache on TICKET01](screenshots/022-clear-cache-ticket01.png)

After that I could add agents.

![Agent added successfully](screenshots/023-success-adding-agent.png)

![All the agents added to osTicket](screenshots/024-osticket-agents.png)

### Step 4. Teams

Teams let me separate the support tiers within IT and route tickets to the right group. **Tier 1** handles basic support, and **Tier 2** handles more advanced technical incidents and requests.

![Support tier teams in osTicket](screenshots/025-osTicket-teams.png)

### Step 5. Business hours and SLAs

Service level agreements (SLAs) set how long a ticket may stay open depending on its priority. I created three plans (High 4 business hours, Normal 8, Low 24) and attached a Monday to Friday, 08:00 to 16:00 schedule, so only working time counts towards the deadline.

![SLA plans in osTicket](screenshots/026-osTicket-SLAs.png)

### Step 6. Help topics

Help topics are the categories a user picks when raising a ticket. Each one sets the priority, the SLA plan and the team, so tickets are routed automatically.

![Help topics in osTicket](screenshots/027-osTicket-help-topics.png)

### Step 7. Organisation and users

I added ByteKelp as an organisation and imported its employees as users. This makes it quick to log a ticket when an employee phones in with a problem.

![The ByteKelp organisation and its users](screenshots/028-organisation-users.png)

### Step 8. Canned responses

Canned responses are prewritten replies for common situations, such as a password reset. They save agents typing and keep the tone consistent.

![Canned responses in the osTicket knowledge base](screenshots/029-canned-responses.png)

### Step 9. Knowledge base categories

The knowledge base holds articles for agents (and users) about known issues and how to fix them. Categories keep it organised, so a known problem can be solved from a documented answer.

![Knowledge base categories](screenshots/030-knowledge-base-catagories.png)

### Step 10. Test the helpdesk

Finally, I tested the setup with a ticket for a user who had forgotten their password, then replied with a canned response. The ticket picked up the right settings automatically:

- **Priority:** High
- **SLA plan:** High, 4 business hours, with a due date
- **Department:** IT Support
- **Assigned to:** the Service Desk (Tier 1) team

![A test ticket showing priority, SLA, department, team assignment and the canned response reply](screenshots/031-test-ticket-creation.png)

---

## What I learned

- How the LAMP stack fits together: Apache serves requests, PHP runs osTicket, and MariaDB stores the data
- How to deploy an application from its Git repository and how that makes updating quick
- How to troubleshoot a failing web application by reading the Apache error log
- How a ticketing workflow fits together: help topics set the priority, SLA and team, which routes the ticket automatically
- Why least-privilege roles, support tiers and SLAs matter in IT support
- How DNS affects application behaviour: osTicket's email validation depends on DNS records

## Skills demonstrated

- Ubuntu Server installation and static network configuration
- LAMP stack setup (Apache, MariaDB, PHP)
- Deploying an application from Git and securing it after install
- Linux command line, SSH and log-based troubleshooting
- Helpdesk configuration: roles, departments, teams, SLAs and help topics
- Ticket handling and writing canned responses and knowledge base content
- DNS records (A and MX) on Windows Server

## Next steps

The next lab adds network file shares with group-based permissions: [Lab 4: File shares and permissions](../04-file-shares/). Several tickets in this helpdesk will be worked through in later labs once Active Directory, DNS and file shares are in place.

---

## AI assistance

I used an AI assistant (Claude, by Anthropic) to help me plan these labs, learn and explain concepts, troubleshoot errors and review this write-up. I carried out the lab myself in my own environment, and the screenshots are my own. See the [AI assistance statement](../README.md#ai-assistance) in the main README.
