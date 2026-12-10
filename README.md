# From Everyone-Sees-Everything to Least Privilege: Securing a Company's File Shares

**Role:** Developer, then Director of IT, a regional company headquartered in Stuttgart, Arkansas
**When:** 2008, with the design in use until I left in 2021
**Scope:** Logon script recovery, firewall lockdown, NTFS permissions recovery, least-privilege folder redesign, Group Policy drive mapping
**Environment:** About 35 home office users in 6 departments, Active Directory, Windows Server 2008 Standard file server, Cisco ASA 5505 firewall

> **Summary:** In early 2008, a few months after I joined the company as a developer, users suddenly lost their network drives, and an outside contractor couldn't find the cause. I traced it to logon scripts in SYSVOL that had been emptied, rebuilt them, and locked down the firewall. A few months later I recovered a file share that a permissions mistake had locked everyone out of. Both incidents pointed to a bigger problem: every user could open every file in the company. After I became Director of IT, I replaced that with department folders, security groups, and Group Policy drive mapping, so people could see only what their job required. That structure carried through every server upgrade until I left in 2021.

---

## The problem

When I started in September 2007, the company's file shares had grown without a plan:

- **Drive mappings came from logon scripts in the SYSVOL folder.** Every user profile pointed to a script there, and nothing watched for changes to those scripts.
- **Every user had access to every folder and file.** Accounting, management, and every other department's files were open to anyone in the office.
- **Confidential data had moved onto a thumb drive.** I later learned that the CFO kept confidential files on a thumb drive, because there was nowhere on the file server that only he could reach. When the most sensitive data in the company lives on a USB stick, the security model has failed.
- **Permissions were set by hand at the root of the share,** with no groups or documentation, so one mistake could affect every folder underneath.

## What I did

### 1. Found and fixed the emptied logon scripts (early 2008)

One morning users started reporting that they couldn't reach their network shares. I mapped their drives by hand that morning so people could keep working, and asked everyone not to reboot, since a reboot would lose the mappings. (A few people forgot.)

The IT director at the time brought in an outside contractor for a day to find the problem and secure the network. The contractor didn't make any progress. I was a developer then, but I did a lot of the company's SQL and network work, so I started digging. Every user profile pointed to logon scripts in **SYSVOL**, and the drive mappings had been **removed from those scripts**. Late that afternoon I found the cause, rebuilt the script files, and users could reach their shares again. No data was lost or damaged; the cost was a couple of days of workarounds.

We never found how the change was made or who made it. Because someone had been able to make it, I **locked down the firewall**, a Cisco ASA 5505. The business didn't need VPN, RDP, or any other remote access at the time, so nothing inbound needed to be open. I **changed the firewall's admin password** (it had a single admin account) and made sure nothing was left open that didn't need to be.

### 2. Recovered from an "Everyone" permissions lockout (mid 2008)

My predecessor made a permissions mistake while working with files that locked the **Everyone** group out at the **root of a file share**. Every subfolder and file underneath inherited the lockout, and nobody could open the files they needed.

I worked out a way to recover it. It took several manual steps, starting with **taking ownership** of the folders and then rebuilding the permissions underneath. Once I had the process, the four of us in IT spent most of a day applying it, about a day and a half from start to finish.

Fixing it showed me how fragile hand-set permissions were: one wrong change at the top of a share could lock out the whole company, and nobody had a record of what the permissions were supposed to be.

### 3. Redesigned file access around least privilege (2008, after I became Director of IT)

After the script and permissions incidents, the bigger problem was obvious: everyone could see everything. Once the owner asked me to take over as Director of IT, I rebuilt file access from the ground up:

- **Retired the SYSVOL logon scripts** completely.
- **Worked out who needed access to what** with each of the 6 departments.
- **Created an Active Directory security group for each department,** gave each department its own folders, and granted access to the groups instead of to individual people. Users could no longer see other departments' folders.
- **Kept one common folder for everyone,** for the shared files that Microsoft Dynamics needed.
- **Handled people who crossed departments** by adding them individually to the specific folders or files they needed. For example, the CFO was in the Accounting group and had an individual permission on the Sales folder he needed.
- **Gave the CFO's confidential files their own place.** I created a separate group containing only him and a hidden folder that only that group could open, and put passwords on the Excel workbooks, which were most of those files. Other Accounting staff didn't need to see them either.
- **Mapped drives with Group Policy** based on each user's group membership, so the right drives appeared at sign-in with no scripts to maintain or tamper with.

Some users were very upset that they could no longer open other departments' files. That made the point better than I could have: they had never needed that access, and nobody had noticed they had it. For a while afterward, someone would occasionally find they couldn't reach something they only used quarterly or twice a year, and I worked through those requests one at a time.

## Architecture

**Before:** drives mapped by editable scripts, and every user can open every folder.

```mermaid
flowchart LR
    Users["All ~35 home office users<br/>(6 departments)"] -->|"Logon script in SYSVOL<br/>maps drives"| Share
    subgraph Share["File server: open to Everyone"]
        ACC["Accounting"]
        SALES["Sales"]
        MGMT["Management"]
        OPS["Other departments"]
    end
    CFO["CFO"] -.->|"Confidential files kept<br/>on a thumb drive instead"| USB["Thumb drive"]
```

**After:** Group Policy maps drives by group, and each department sees only its own folders.

```mermaid
flowchart LR
    subgraph AD["Active Directory"]
        GPO["Group Policy<br/>drive mapping by group"]
        GA["Accounting group"]
        GS["Sales group"]
        GO["Other department groups<br/>(6 in all)"]
        GC["CFO-only group"]
    end

    subgraph FS["File server"]
        COMMON["Common folder<br/>(Dynamics files, everyone)"]
        FA["Accounting folders"]
        FSALES["Sales folders"]
        FO["Other department folders"]
        FC["Hidden confidential folder<br/>(password-protected workbooks)"]
    end

    GPO -->|"maps the right drives at sign-in"| FS
    GA --> FA
    GS --> FSALES
    GO --> FO
    GC --> FC
    GA & GS & GO --> COMMON
    CFOU["CFO"] -.->|"member of Accounting + CFO-only group,<br/>individual permission on a Sales folder"| GA
    CFOU -.-> GC
    CFOU -.-> FSALES
```

## Outcome

- **Users could see only their own department's folders and the common folder.** Nobody could browse another department's files anymore.
- **The CFO's confidential files had a place on the server** that only he could open, instead of living only on a thumb drive.
- **No more logon scripts to break or tamper with.** Drive mapping came from Group Policy, tied to group membership.
- **Most permissions were set on groups, not people,** so adding, moving, or removing an employee was mostly a matter of changing a group membership.
- **The firewall was closed** to anything the business didn't need, with a new admin password.
- **The design lasted.** I built it on Windows Server 2008 Standard, carried the same structure through each server upgrade, and it was still in place on Windows Server 2019 when I left in 2021.

## What I learned

- **Open access is a security decision, even when nobody made it on purpose.** Everyone-sees-everything wasn't anyone's plan. It's what happened because there was no plan.
- **Workarounds tell you where security has failed.** The CFO's thumb drive was a symptom. People route around systems they don't trust.
- **Watch the things that touch every user.** One set of logon scripts ran for the whole company, and nothing told us when they changed. We found out from the help desk calls.
- **Assign permissions to groups, and write down what each group should have.** That turns a lockout from a day and a half of manual work into a quick reset. Looking back, the individual exceptions I granted for managers were the weakest part of the design, because they were the hardest to track.
- **Look past the symptom.** The contractor was looking for an intruder. The bigger problem was a design that let a single change affect everyone.
- **Expect pushback, and plan for the requests you'll miss.** Some people were upset to lose access they'd never needed, and some needs only showed up at quarter end. A simple way to request access would have made that easier.

## How I would do it today

The core of the design (department groups, least privilege, Group Policy instead of scripts) still holds. Here is what I'd add or change with today's tools, mapped loosely to the **NIST Cybersecurity Framework 2.0** functions.

| Area | What I would do now | NIST CSF 2.0 |
|---|---|---|
| Access model | Use **AGDLP** instead of individual exceptions: put user accounts in global role groups (Accounting Staff, Sales Managers), nest those in domain local resource groups (FS-Sales-Read, FS-Sales-Modify), and grant folder permissions only to the resource groups. A manager who needs one Sales folder joins FS-Sales-Read, not an individual ACL entry. | Protect |
| Access requests and reviews | Give every folder a data owner who approves access requests, and have owners review their groups' membership every quarter. Remove access automatically when someone changes roles or leaves. | Govern, Protect |
| Change monitoring | Audit changes to SYSVOL and Group Policy objects (Directory Service Changes, file integrity monitoring) and send alerts to a SIEM such as **Microsoft Sentinel**. An emptied logon script or a changed GPO should raise an alert within minutes, not wait for users to call. | Detect |
| Admin accounts | Use a **tiered admin model**: separate admin accounts, domain admin rights only on domain controllers, **Windows LAPS** for local admin passwords, and no shared admin logins on firewalls or servers. Require MFA for admin access. | Protect |
| File access auditing | Audit access to sensitive folders (Windows object access auditing, **Microsoft Defender for Identity**, or **Purview**) so unusual reads or mass permission changes are flagged. | Detect, Respond |
| Sensitive data | Use **Microsoft Purview sensitivity labels and DLP** instead of hidden folders and Excel passwords, so confidential files stay encrypted wherever they go. Block or control USB storage with Intune or Group Policy. | Protect |
| Permission backups | Export folder permissions regularly (for example, `icacls /save`) so a bad change at the root of a share can be undone in minutes. Test restores. | Recover |
| Remote access | Keep inbound access closed by default. When remote access is needed, use **VPN or Zero Trust access with MFA**, and review firewall rules on a schedule. | Protect |
| Incident response | Write down what to do when something like the script change happens: preserve logs, reset credentials, look for the entry point, and record what was found. | Respond, Govern |

---

*Written from memory about work I led. Company details are kept general, and no confidential data is included.*
