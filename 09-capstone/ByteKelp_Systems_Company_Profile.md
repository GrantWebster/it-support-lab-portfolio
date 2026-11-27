# ByteKelp Systems (Pty) Ltd: Company Profile

> **Fictional company.** ByteKelp Systems is an invented company created as the scenario for an IT support home lab. All names, roles, policies and data are made up. Any resemblance to real businesses or people is coincidental.

---

## 1. Company overview

| | |
|---|---|
| **Company** | ByteKelp Systems (Pty) Ltd |
| **Industry** | Software as a Service (SaaS) |
| **Product** | Cloud inventory software for independent retailers |
| **Founded** | 2020 |
| **Headquarters** | Cape Town, South Africa (one office) |
| **Staff** | 15 (14 employees plus the IT Support Technician) |
| **Domain** | `corp.internal` (NetBIOS name `CORP`) |
| **Slogan** | "Know what's on your shelves." |

### The story

ByteKelp started as a small project helping Cape Town shop owners keep track of their stock. It now has 15 people and a growing customer list, but its IT is informal: shared passwords, open folders and no helpdesk. The new **IT Support Technician** has been hired to put proper accounts, permissions and support processes in place.

---

## 2. Organisation chart

```mermaid
flowchart TD
  CEO["Naledi Dlamini<br/>CEO"]
  OPS["James Whitfield<br/>Operations Manager"]
  CEO --> OPS
  CEO --> ENG["Engineering<br/>Marcus Venter (3)"]
  CEO --> SALES["Sales<br/>Daniel Fourie (3)"]
  CEO --> FIN["Finance<br/>Grace Mokoena (2)"]
  OPS --> HR["HR<br/>Rebecca Lewis (2)"]
  OPS --> IT["IT<br/>Craig Mitchell (2 + me)"]
```

---

## 3. Departments

| Department  | Staff | Head           | What they do                    | OU / security group          |
| ----------- | ----- | -------------- | ------------------------------- | ---------------------------- |
| Management  | 2     | Naledi Dlamini | Run the company                 | Management / GG-Management   |
| Engineering | 3     | Marcus Venter  | Build the product               | Engineering / GG-Engineering |
| Sales       | 3     | Daniel Fourie  | Win and look after customers    | Sales / GG-Sales             |
| Finance     | 2     | Grace Mokoena  | Invoicing, accounts and payroll | Finance / GG-Finance         |
| HR          | 2     | Rebecca Lewis  | Hiring and people admin         | HR / GG-HR                   |
| IT          | 3     | Craig Mitchell | Internal IT and support         | IT / GG-IT                   |

---

## 4. Employee directory

Usernames follow the convention **first initial + surname**, in lowercase. The user principal name (UPN) is `username@corp.internal`.

| Name            | Username   | Title                               | Department  |
| --------------- | ---------- | ----------------------------------- | ----------- |
| Naledi Dlamini  | ndlamini   | Chief Executive Officer             | Management  |
| James Whitfield | jwhitfield | Operations Manager                  | Management  |
| Marcus Venter   | mventer    | Lead Developer                      | Engineering |
| Thandi Nkosi    | tnkosi     | Software Engineer                   | Engineering |
| Ravi Naidoo     | rnaidoo    | Software Engineer (works from home) | Engineering |
| Daniel Fourie   | dfourie    | Head of Sales                       | Sales       |
| Priya Reddy     | preddy     | Account Executive                   | Sales       |
| Tyler Jansen    | tjansen    | Sales Representative                | Sales       |
| Grace Mokoena   | gmokoena   | Finance Manager                     | Finance     |
| Zoe Abrahams    | zabrahams  | Accounts and Payroll Clerk          | Finance     |
| Rebecca Lewis   | rlewis     | HR Manager                          | HR          |
| Anika Roux      | aroux      | HR Administrator                    | HR          |
| Craig Mitchell  | cmitchell  | IT Manager                          | IT          |
| Ben Hughes      | bhughes    | Service Desk Analyst                | IT          |
| *Grant Webster* | *gwebster* | IT Support Technician               | IT          |

### Coming soon

| Name | Username | Title | Start date |
|---|---|---|---|
| Imogen Cele | icele | Sales Representative | Next Monday (used for the new-starter exercise) |

---

## 5. IT environment

| Item              | Detail                                                           |
| ----------------- | ---------------------------------------------------------------- |
| Network           | LabNet `192.168.50.0/24`                                         |
| Domain            | `corp.internal`                                                  |
| Domain controller | DC01, `192.168.50.10` (Active Directory, DNS, DHCP, file server) |
| Helpdesk          | TICKET01, `192.168.50.20` (osTicket), alias `bytekelp.internal`  |
| VPN               | VPN01, `192.168.50.30` (WireGuard)                               |
| Staff workstation | CLIENT01 (Windows 11 Enterprise)                                 |
| DHCP scope        | `192.168.50.100` to `192.168.50.200`                             |

### Naming conventions

| Object | Convention | Example |
|---|---|---|
| Users | first initial + surname | `zabrahams` |
| Admin accounts | `adm-` + username | `adm-yourname` |
| Security groups (global) | `GG-` + department | `GG-Finance` |
| Permission groups (domain local) | `DL-` + resource + level | `DL-Finance-Modify` |
| Servers | role + number | `DC01`, `TICKET01` |

### File shares

| Share | Path | Who has access |
|---|---|---|
| HR | `\\DC01\HR` | HR only |
| Finance | `\\DC01\Finance` | Finance only |
| Sales | `\\DC01\Sales` | Sales only |
| Shared | `\\DC01\Shared` | All staff |

### Company IT rules

| Policy | Rule |
|---|---|
| Account lockout | Locked for 15 minutes after 3 failed sign-ins |
| Passwords | Complexity required; changed at first sign-in after an IT reset |
| Screen lock | Workstations lock after 15 minutes of inactivity |
| Admin accounts | IT staff use a separate admin account for administration |
| Access | Staff only get access to the folders their department needs |
| Leavers | Disable the account on the last day and move it to Disabled Users |

### Helpdesk service levels

| Priority | Example                         | Target response  |
| -------- | ------------------------------- | ---------------- |
| High     | One person cannot work at all   | 4 business hours |
| Normal   | Slow laptop, access request     | 1 business day   |
| Low      | General question, minor request | 3 business days  |

---

## 6. Processes

### New starter

1. HR raises a ticket with the person's name, role and department.
2. Create the user in the department OU.
3. Add the user to the department group (`GG-<department>`).
4. Check access to the right shares.
5. Prepare the workstation and join it to the domain.
6. Give the temporary password securely, set to change at first sign-in.
7. Close the ticket with a summary.

### Leaver

1. HR raises a ticket with the last working day.
2. Disable the account on that day.
3. Move it to the Disabled Users OU.
4. Remove it from all groups.
5. Record the actions in the ticket and close it.

---

## 7. Lab scenario cast

| Scenario | Person | Lab |
|---|---|---|
| Forgot password | Anika Roux | Active Directory |
| Account locked out | Tyler Jansen | Active Directory |
| Leaver: disable and move | Priya Reddy | Active Directory |
| New starter: create from scratch | Imogen Cele | Active Directory |
| "I can't open the Finance folder" | Zoe Abrahams | File shares |
| Wants to share a folder with a contractor | James Whitfield | File shares |
| Slow laptop | Thandi Nkosi | Hardware and OS |
| Websites will not load but Wi-Fi works | Daniel Fourie | DNS |
| No network after boot (169.254 address) | Rebecca Lewis | DHCP |
| Cannot connect to the VPN from home | Ravi Naidoo | VPN |

