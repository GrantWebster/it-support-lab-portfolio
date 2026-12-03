# Lab 4: File Shares and Permissions

[Back to portfolio](../README.md)

**Outcome:** Built four secure network file shares on a Windows Server for a fictional company, using group-based access control (AGDLP) so each department can only reach its own files. Drives are mapped automatically with Group Policy, and I tested the access as different users from a domain-joined Windows 11 client.

|                |                                                                                                                       |
| -------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Time taken** | 6 hours                                                                                                               |
| **Tools**      | Windows Server 2025, Server Manager, Active Directory Users and Computers, Group Policy Management, Windows 11 client |
| **Domain**     | `corp.internal`                                                                                                       |
| **Network**    | LabNet `192.168.50.0/24`                                                                                              |

## Summary

File shares are one of the most common things an IT support technician manages, and "I can't open the folder" is one of the most common tickets. In this lab I created department shares on DC01, controlled who can read or change files with security groups, hid files from people who have no access, and used Group Policy to give each person the right drives at sign-in. I then signed in as different employees to prove each person could reach only what they should.

> **About the company:** ByteKelp Systems is a fictional 15-person Cape Town software company used as the scenario for this lab. All names, roles and data are invented. This lab builds its department file shares on top of the Active Directory domain from Lab 2.

## Environment

| Item | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox |
| File server | DC01, Windows Server 2025, `192.168.50.10` (also the domain controller) |
| Client | CLIENT01, Windows 11, domain-joined |
| Directory | Active Directory domain `corp.internal`, users and `GG-` groups from Lab 2 |
| Network | VirtualBox NAT Network named LabNet (`192.168.50.0/24`) |

## Objectives 

- Create department shares and control access with the AGDLP pattern
- Understand how share permissions and NTFS permissions combine
- Hide files from users who have no access (access-based enumeration)
- Map the right drives to each user with Group Policy
- Test the result as different users and check access with the Effective Access tool

---

## Design

### Who needs what

| Folder and share | Path | Modify access | Read-only access |
|---|---|---|---|
| HR | `C:\Shares\HR` shared as `\\DC01\HR` | `GG-HR` | none |
| Finance | `C:\Shares\Finance` shared as `\\DC01\Finance` | `GG-Finance` | `GG-Management` |
| Sales | `C:\Shares\Sales` shared as `\\DC01\Sales` | `GG-Sales` | none |
| Shared | `C:\Shares\Shared` shared as `\\DC01\Shared` | all six department groups | none |

IT staff (`GG-IT`) deliberately get **no** access to HR or Finance files. IT admins can still manage the servers through their separate admin accounts, but everyday support staff shouldn't be able to read payroll or personnel files.

### AGDLP: how the groups fit together

I never give permissions to individual people. **A**ccounts go into **G**lobal groups (`GG-Finance`), which go into **D**omain **L**ocal groups (`DL-Finance-Modify`), and the **P**ermissions are given to the domain local groups. When someone joins or leaves a department, I change one group membership and every permission follows.

| Group | Members | Used for |
|---|---|---|
| `DL-HR-Modify` | `GG-HR` | Modify on HR |
| `DL-Finance-Modify` | `GG-Finance` | Modify on Finance |
| `DL-Finance-Read` | `GG-Management` | Read on Finance |
| `DL-Sales-Modify` | `GG-Sales` | Modify on Sales |
| `DL-Shared-Modify` | all six `GG-` groups | Modify on Shared |

### Share permissions vs NTFS permissions

A shared folder has two layers of permissions. Share permissions apply only to network access, NTFS permissions apply to the folder itself, and when both apply, **the most restrictive one wins**. I left the share permission at the wizard default (Everyone: Full Control) and did the real restricting with NTFS permissions on the groups above.

### Design notes

- **Lab shortcut:** the file shares are on DC01 to save lab resources as I ran out drive space for a separate file server. In a real company they would live on a separate file server, so staff never connect to the domain controller.
- **Observation:** browsing `\\DC01` also lists `SYSVOL` and `NETLOGON`. These are built-in domain controller shares that clients read to apply Group Policy and logon scripts, and users only have read access to them. This is one more reason a production file server should be separate from the domain controller.

---

# Part 1: Groups, folders and shares

### Step 1. Create the groups

I created the domain local groups in Active Directory Users and Computers.

![The DL domain local groups created in Active Directory Users and Computers](screenshots/001-create-DL-groups.png)

Then I added each global group to its domain local group, following the AGDLP pattern.

![Adding the GG global groups as members of the DL domain local groups](screenshots/002-add-GG-to-DL-groups.png)

### Step 2. Install the file server role and create the folders

I installed the File Server role on DC01. I had already done this earlier, so the screenshot shows it as installed.

![File Server role service installed on DC01](screenshots/003-install-file-server.png)

I created the folders for each share under `C:\Shares`.

![The HR, Finance, Sales and Shared folders in C:\Shares](screenshots/004-create-the-folders.png)

### Step 3. Create the shares with the New Share Wizard

I used the New Share Wizard in File and Storage Services in Server Manager, starting with the HR share.

![The New Share Wizard in Server Manager](screenshots/005-new-share-wizard.png)

I set the share location to the HR folder.

![Setting the share location to C:\Shares\HR](screenshots/006-server-path.png)

I set the share name and checked that the remote path was correct.

![Share name HR with the remote path \\DC01\HR](screenshots/007-share-name.png)

I enabled access-based enumeration. This hides files and folders inside a share from users who have no access to them.

![Enable access-based enumeration ticked in the share settings](screenshots/008-enable-access-based-enumeration.png)

In the custom permissions, I disabled inheritance, so the folder no longer picks up broad default permissions from its parent.

![Disabling inheritance in the custom permissions](screenshots/009-custom-disable-inheritance.png)

I then gave the correct domain local group its permission.

![Adding the DL-HR-Modify group with Modify permission](screenshots/010-custom-principle-permissions.png)

I repeated the wizard for all the shares. The screenshot shows all six shares (the four I created plus the built-in `SYSVOL` and `NETLOGON`), and the permissions on the Finance share: Modify for `DL-Finance-Modify` and read-only for `DL-Finance-Read`.

![Server Manager showing all shares and the Finance share permissions](screenshots/011-fileshares-with-permissions.png)

### Step 4. Check permissions with Effective Access

Before testing from the client, I used the **Effective Access** tool to preview what each user gets on the Finance folder.

**Zoe Abrahams (Finance)** can read, create and change files, but she can't take ownership or change permissions.

![Effective Access for Zoe Abrahams on the Finance folder, showing read and write permissions](screenshots/012-view-effective-access1.png)

**Naledi Dlamini (Management)** can read files but cannot create, write or delete anything.

![Effective Access for Naledi Dlamini on the Finance folder, showing read-only permissions](screenshots/013-view-effective-access2.png)

**Ben Hughes (IT)** has no access at all, which confirms IT staff cannot see confidential shares such as Finance.

![Effective Access for Ben Hughes on the Finance folder, showing every permission denied](screenshots/014-view-effective-access3.png)

---

# Part 2: Map the drives with Group Policy

I created a new GPO called `Map Department Drives`, linked to the Company OU, so that each user's PC maps the right drives at sign-in. Here I am creating the HR drive in the new GPO.

![Creating the HR mapped drive in the Map Department Drives GPO](screenshots/015-Mapping-drives-with-GPO.png)

I then used item-level targeting so that each drive maps only for the right global group, for example `GG-HR` for the HR drive.

![The targeting editor for a mapped drive, limiting it to a security group](screenshots/016-targeting-editor-for-map-drive.png)

The finished policy maps H: to HR, S: to Sales, F: to Finance and G: to Shared.

![Drive Maps in the Map Department Drives GPO listing the four drives](screenshots/017-mapped-drives.png)

---

# Part 3: Testing from CLIENT01

Once the policy was in place I ran `gpupdate /force` on the client, then signed out and back in. The mapped drives then appeared in File Explorer under This PC.

**Rebecca Lewis (HR)** sees only the drives she should have, `Shared (G:)` and `HR (H:)`, and I could edit text files in both. When she tried to open the Finance share, Windows denied it.

![File Explorer for Rebecca Lewis showing the G and H drives and an access denied message for \\DC01\Finance](screenshots/018-client01-rlewis-test-exercise.png)

**Naledi Dlamini (Management)** has read access to the Finance drive but cannot change it. Creating and modifying files was denied.

![Naledi Dlamini opening the Finance drive and getting an access denied message when creating a file](screenshots/019-client01-ndlamini-read-only.png)

### Access design

| Group | Shared | Finance | HR | Sales |
|---|---|---|---|---|
| `GG-HR` | Modify | Denied | Modify | Denied |
| `GG-Finance` | Modify | Modify | Denied | Denied |
| `GG-Management` | Modify | Read | Denied | Denied |
| `GG-Sales` | Modify | Denied | Denied | Modify |
| `GG-IT` | Modify | Denied | Denied | Denied |

### Test results

| Test | Expected | Actual | Status |
|---|---|---|---|
| Effective Access: Zoe Abrahams (Finance) on Finance | Modify | Read and write allowed; full control, change permissions and take ownership denied | Pass |
| Effective Access: Naledi Dlamini (Management) on Finance | Read only | Read allowed; create, write and delete denied | Pass |
| Effective Access: Ben Hughes (IT) on Finance | No access | Everything denied | Pass |
| Rebecca Lewis (HR) signs in to CLIENT01 | Drives G: and H: mapped | G: Shared and H: HR mapped, and I could edit files in both | Pass |
| Rebecca Lewis opens `\\DC01\Finance` | Denied | "You do not have permission to access \\DC01\Finance" | Pass |
| Naledi Dlamini creates a file on the Finance drive | Denied | "Destination Folder Access Denied" | Pass |

---

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| The mapped drives did not appear straight after I created the policy | Drive maps are user settings, so they apply when the user signs in | Ran `gpupdate /force` on the client, then signed out and back in. The drives then appeared under This PC. |
| File Explorer's Network section said "Network discovery and file sharing are turned off" | That setting only affects browsing other computers in the Network section. It needs admin rights to change, and a standard user can't. | No change needed. Mapped drives and direct paths such as `\\DC01\HR` don't use network discovery. |

## What I learned

- How AGDLP keeps permissions manageable and safe with least-privilege: people go in groups, groups get permissions
- How share permissions and NTFS permissions combine, with the most restrictive winning
- How to use the Effective Access tool to check what a user can do without signing in as them
- How Group Policy Preferences and item-level targeting can map different drives to different groups
- Why IT support staff shouldn't automatically have access to confidential HR and Finance files
- Why file shares belong on a separate file server, not a domain controller
- User policies apply when someone signs in, so changes may need a sign-out and sign-in to take effect

## Skills demonstrated

- Windows file sharing with the New Share Wizard
- NTFS and share permissions, including disabling inheritance
- Role-based access control with AGDLP security groups
- Access-based enumeration
- Group Policy Preferences: mapped drives with item-level targeting
- Testing and verifying permissions with Effective Access and real user sign-ins
- Least-privilege design

## Next steps

The next lab covers DNS and DHCP: [Lab 5: DNS and DHCP](../05-dns-dhcp/).

---

## AI assistance

I used an AI assistant (Claude, by Anthropic) to help me plan these labs, learn and explain concepts, troubleshoot errors and review this write-up. I carried out the lab myself in my own environment, and the screenshots are my own. See the [AI assistance statement](../README.md#ai-assistance) in the main README.
