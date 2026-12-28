# 04. Okta: Active Directory as the source, role groups by rule, and SAML to a security tool

**Purpose**: Records the first chapter of the rebuilt identity lab: a new Okta org fed from Active Directory, so that a person's job title in AD decides what they can do inside an application, with no one assigning access by hand. The chapter covers why AD stays the source of truth, a scoped pilot population of eight personas, the Okta AD agent and delegated authentication, the import and matching settings, role groups filled by group rules, and a SAML application (the Wazuh dashboard, standing in for any security tool) that receives each person's role in the assertion and maps it to a native role. Written so a reader new to Okta can follow every step, and a reviewer can check every claim against its evidence.

**Status**: Org, AD integration, import, role groups, group rules, SAML application and its assignments complete; analyst, platform administrator and detection engineer proven end to end, and the contractor, mover and leaver lifecycle tests passed (section 10). Next steps in section 12.

Related: [enterprise-security-homelab `docs/24`](https://github.com/noble-antwi/enterprise-security-homelab/blob/main/docs/24-okta-sso-for-the-wazuh-dashboard.md) (the service provider side: how the Wazuh dashboard trusts Okta and maps the roles), [`docs/23`](https://github.com/noble-antwi/enterprise-security-homelab/blob/main/docs/23-identity-provider-idp01-keycloak.md) (Keycloak, the lab's other identity provider), [`docs/22`](https://github.com/noble-antwi/enterprise-security-homelab/blob/main/docs/22-certificate-authority-ca01-and-ldaps.md) (LDAPS on the domain controller, used by the agent), [`docs/17`](https://github.com/noble-antwi/enterprise-security-homelab/blob/main/docs/17-domain-migration-corp-biirabank.md) (the `corp.biirabank.com` forest).

> **About the rebuild.** This repository is being rewritten into numbered chapters like its sibling, `enterprise-security-homelab`. Chapters 01 to 03 (scenario, Active Directory, Entra ID) are planned; this Okta chapter came first because the work happened first. The earlier phase guides in `docs/guides/` describe a previous Okta tenant and are kept as a record.

---

## 1. Why Okta, and why Active Directory stays the source

Most companies keep their people in an HR system, mirror them into Active Directory, and use an identity provider such as Okta to sign them in to cloud applications. Okta is not the place where a person's job is decided. It **reads** that from upstream and **turns it into access**.

In this lab, **Active Directory plays the HR system**. A person's job title, department and employment type are set in AD and nowhere else. Okta imports them, works out which application roles the person should have, and tells each application through SAML. Change the title in AD and the access follows; disable the account in AD and Okta deactivates the person.

The pattern being practised is the one most security tools use, CrowdStrike Falcon among them:

```
AD (title) → Okta group rule → APP-<app>-<role> group → SAML assertion attribute → the app's native role
```

## 2. Design decisions

| Decision | Chosen | Why | What a larger estate does differently |
|---|---|---|---|
| Okta plan | **Integrator Free Plan** | Free, full admin console, includes group rules and Workflows | A paid Workforce Identity org |
| Population | **One OU, `Okta Pilot`, eight personas** | The free plan allows 10 active users, and a scoped pilot is how real rollouts start | All workforce OUs, often several AD domains |
| Source of truth | **Active Directory sources Okta users** (profiles read-only in Okta) | One master per attribute; titles change in one place | An HR system (Workday, for example) as the master, often through an IGA platform |
| Passwords | **Delegated authentication**: Okta asks AD to check the password | No password copied to the cloud; AD stays authoritative | The same, or password hash sync where policy allows |
| Super admin | **A separate, named admin identity** (`noble.admin@biirabank.com`), not synced from AD | An AD import cannot merge into it or take control of it | At least two super admins, one a break-glass account kept offline |
| Role groups | **Okta-mastered `APP-<app>-<role>` groups, filled by group rules on title** | Real-time, no AD clutter for cloud-only access, and the name says what it grants | The same for SaaS; AD groups for on-premises resources; an IGA tool owning role logic where certification matters |
| Rule condition | **Title *equals* an exact value** | *Contains* would let "SOC Analyst I" match "SOC Analyst II" too | Rules on job codes rather than free-text titles |
| SAML roles | **One attribute, `Roles`, filtered to groups starting `APP-Wazuh-`** | Each application receives only its own roles | The same |

## 3. The org and its limits

The org was created on the free Integrator plan with a dedicated admin address on the lab's own domain. `biirabank.com` receives mail through Cloudflare Email Routing: one named address for the admin, and a catch-all so that every lab persona's Okta email (activation, password reset) arrives in one inbox the operator can read.

Two limits shape the design:

- **10 active users.** Hence one scoped OU of eight personas, plus the admin, with room for a break-glass admin.
- **Expiry after 30 days without activity.** The previous Okta tenant lapsed this way. A recurring reminder now prompts a sign-in every three weeks.

Okta's own first task was *assign the super admin role to another user*: a single super admin is a single point of failure. A cloud-only break-glass admin is planned (section 12).

## 4. The pilot population in Active Directory

Eight personas were created with one PowerShell script, [`New-OktaPilotUsers.ps1`](https://github.com/noble-antwi/enterprise-security-homelab/blob/main/scripts/ad/New-OktaPilotUsers.ps1) in the homelab repository. It runs on the domain controller, rehearses with `-WhatIf`, skips anything that already exists, and reads AD back at the end instead of trusting its own output. PowerShell was chosen over Python because the domain controller is a Tier 0 system with the Active Directory module built in, and installing an extra interpreter there would enlarge it for no gain.

| Persona | Title | Purpose in the lab |
|---|---|---|
| Ama Mensah | SOC Analyst I | Role mapping |
| Kwame Boateng | SOC Analyst II | Role mapping |
| Efua Owusu | SOC Analyst III | Role mapping |
| Kofi Asante | Detection Engineer | Role mapping; the two-group case |
| Yaw Darko | Security Platform Administrator | Privileged role |
| Abena Osei | SOC Analyst I | The **mover**: her title will change |
| Kojo Appiah | SOC Analyst II | The **leaver**: he will be disabled |
| Esi Quaye | Security Contractor | **Contractor**: `employeeType` Contractor, account expires after 90 days |

Every persona's username and email are their UPN (`first.last@biirabank.com`). `employeeType` is a standard AD attribute that is usually empty; the script fills it, as an HR feed would.

The script also creates `SG-OKTA-Pilot`, a group holding the eight. It lives **inside** the pilot OU so that Okta's group import can be scoped to that OU alone. Pointing Okta at the shared `SecurityGroups` OU would also have copied the tiered administration groups into Okta, which has no need for them: least privilege applies to what is synchronised, not only to what is granted.

## 5. The AD agent and delegated authentication

The Okta AD agent is a Windows service inside the network that acts as Okta's messenger to AD. It imports users and groups, and checks passwords against AD when someone signs in to Okta.

| Property | Value |
|---|---|
| Version | 3.24.0, installer hash checked (SHA-512) on the laptop and again on the server |
| Host | The domain controller, in the lab (see below) |
| Runs as | `OktaService`, an ordinary domain account, not an administrator |
| Talks to AD | **LDAPS** (port 636), using the domain controller's certificate from the lab CA |
| Talks to Okta | **Outbound HTTPS only**; no inbound firewall rule exists or is needed |

**Host choice.** Okta recommends two dedicated member servers. Whatever runs the agent can check every user's password, so it is effectively Tier 0 either way. In this lab the agent runs on the domain controller rather than on the certificate authority (which should stay untouched) and the trade-off is recorded: a larger estate would run two member servers, treated as Tier 0.

**Registration** uses the OAuth 2.0 **device authorization grant**: the installer shows a code, and an administrator approves it from another device, much like signing in to a television. That mattered here. The org requires a phishing-resistant sign-in (a passkey or Okta Verify) for administration, which the domain controller should not hold. Approving the code from the administrator's laptop kept every sign-in app off the server.

## 6. Import settings

The integration's **Provisioning** tab has two directions:

| Setting | Direction | Used here |
|---|---|---|
| **To Okta** | AD → Okta: Okta reads AD and creates or updates users | Yes |
| **To App** | Okta → AD: Okta writes changes into AD | No: one source of truth, one direction |

| Setting | Value | Why |
|---|---|---|
| Users and groups from | `OU=Okta Pilot` only | Scoped pilot |
| Okta username | `appuser.userName` = the UPN | `appuser.` means "this person's AD profile as Okta sees it" |
| Schedule | Every hour | Fast feedback in the lab; **Import Now** for tests |
| Exact match | **Okta username format matches** | A UPN is unique by design; email can be shared |
| Partial match (first and last name) | Off | Two people called John Smith must never be merged |
| Auto-confirm and auto-activate | Off | Every import waits for review; a mistake upstream cannot flow in unseen |
| Import safeguard | 20% (app and org) | An import that would unassign more than a fifth of users halts |
| Profile sourcing | AD sources Okta users | Profiles are read-only in Okta |
| When deactivated in AD | Deactivate in Okta | The leaver path |

Attribute mappings copy AD fields into Okta's profile. Two matter for the rules: **`title`** (mapped by default) and **`userType` ← `appuser.employeeType`**, added so contractors are marked in Okta. Built-in Okta attributes were used rather than new custom ones, because applications and tools expect the standard names.

Every AD object also carries an `objectGUID`, a permanent identifier that never changes when a person is renamed or moved. Okta uses it as the anchor between the two profiles, which is why a title change updates the same person instead of creating a new one.

![Import results: eight new users](../images/okta/okta-01-import-results-eight-new-users.png)
*Figure 4.1: The first import: eight users found in the pilot OU, none matching an existing Okta user, each proposed as a new Okta user with the UPN as username. Nothing outside the OU was read.*

After confirmation and activation, Okta held nine active users (the eight personas and the admin), `SG-OKTA-Pilot` arrived with its eight members and a Windows icon marking it as AD-mastered, and eight activation emails reached the catch-all inbox, each telling the persona to use their Windows credentials.

## 7. Role groups and group rules

Five Okta-mastered groups mirror the security team's roles, named `APP-<app>-<role>` so that the name says what it grants and a SAML filter can select them by prefix:

| Group | Filled by rule: title equals | Members |
|---|---|---|
| `APP-Wazuh-Analyst-T1` | SOC Analyst I | Ama, Abena |
| `APP-Wazuh-Analyst-T2` | SOC Analyst II | Kwame, Kojo |
| `APP-Wazuh-Analyst-T3` | SOC Analyst III | Efua |
| `APP-Wazuh-DetectionEngineer` | Detection Engineer | Kofi |
| `APP-Wazuh-PlatformAdmin` | Security Platform Administrator | Yaw |

They are created in Okta, not AD, because group rules can only fill Okta-mastered groups: AD owns the groups it sources.

**Equals, not contains.** "SOC Analyst I" is contained in "SOC Analyst II" and "SOC Analyst III", so a *contains* rule would quietly give Tier 1 access to every analyst. *Equals* also means a typo in the title (`soc analyst I`) matches nothing, so the person gets no access: a failure in the safe direction, but still a day-one ticket. The durable fix is upstream: titles chosen from a controlled list, or rules on job codes rather than free text, plus a regular check for people in the department who match no role group.

![A role group's members, managed by rule](../images/okta/okta-02-group-members-managed-by-rule.png)
*Figure 4.2: `APP-Wazuh-Analyst-T1` holds the two people whose AD title is SOC Analyst I, each shown as managed by the rule. A member added by a rule is removed by the rule when they stop matching; a member added by hand stays, which is how privilege creep happens and why the column matters in an access review.*

![All five role groups with their counts](../images/okta/okta-03-app-role-groups-filled-by-rules.png)
*Figure 4.3: The five role groups filled by their rules (2, 2, 1, 1, 1 members), beside `Everyone` (9) and the AD-sourced `SG-OKTA-Pilot` (8). Seven of the eight personas hold exactly one role group.*

**The contractor gets nothing.** No rule matches "Security Contractor", so Esi has no role group and will not see the application. Contractor access should be requested, approved and time-limited to the contract's end date, which is exactly the workflow an identity governance (IGA) platform runs. Default deny for anyone outside a defined role is the intended design.

## 8. The SAML application

A SAML 2.0 application, **Wazuh Dashboard**, connects Okta to the security tool. The service provider (the application) dictates these values; for Wazuh they come from its single sign-on guide, because Wazuh configures SAML in files rather than in its interface:

| Field | Value | Meaning |
|---|---|---|
| Single sign-on URL (ACS) | `https://<dashboard>/_opendistro/_security/saml/acs` | Where Okta delivers the signed assertion; also used as the Recipient and Destination |
| Other requestable SSO URL | `…/saml/acs/idpinitiated` | Sign-in started from the Okta dashboard tile (IdP-initiated) rather than from the application (SP-initiated) |
| Audience URI (SP Entity ID) | `wazuh-saml` | The application's name for itself; it must match the application's configuration |
| Name ID format | Unspecified | The application accepts any identifier |
| Application username | Okta username | The NameID is the UPN, so actions in the tool trace to one person |
| Response and assertion | Signed, RSA-SHA256 | The application trusts the assertion only because of Okta's signature |

**The group attribute statement** is the bridge between the role groups and the application:

| Name | Name format | Filter |
|---|---|---|
| `Roles` | Unspecified | Starts with `APP-Wazuh-` |

Every assertion for this application carries an attribute named `Roles` listing the person's `APP-Wazuh-` groups and nothing else, so their other groups are never disclosed to the tool. `Roles` is a label agreed between the two sides: the application is told to read the attribute with that name. This used the classic (legacy) group attribute statement; Okta's newer expression form, `Groups.startsWith("OKTA", "APP-Wazuh-", 100)`, produces the same attribute.

![The group attribute statement](../images/okta/okta-04-group-attribute-statement-roles.png)
*Figure 4.4: The group attribute statement on the application's Sign On tab: attribute `Roles`, name format Unspecified, filter "Starts with APP-Wazuh-".*

The application is assigned to the five role groups, never to individual people. Assignment priority (Figure 4.5) decides which group's settings apply when a person in two assigned groups would receive conflicting values for a **single-valued** application setting. It does not trim the `Roles` list: a person in two role groups would receive both, and the application would combine their permissions. Mutually exclusive rules upstream keep that case rare.

![The application assigned to the five role groups](../images/okta/okta-05-app-assigned-to-role-groups.png)
*Figure 4.5: The application's group assignments in priority order, the most privileged (`APP-Wazuh-PlatformAdmin`) first.*

## 9. End to end

With the application side configured (homelab `docs/24`), Ama Mensah chose **Log in with single sign-on** on the Wazuh dashboard. The dashboard sent her to Okta, Okta checked her password against AD through the agent, asked for MFA with Okta Verify, and posted a signed assertion back. The Okta System Log records the single sign-on to the application as a success, and the dashboard shows her signed in as `ama.mensah@biirabank.com` with backend role `APP-Wazuh-Analyst-T1` and the read-only roles mapped to it (shown in homelab `docs/24`, section 7).

## 10. Lifecycle proof

The point of AD as the source is that access follows the person's record. Each test below changed **only** the AD record (or nothing), never an Okta group, and then checked what Okta and the application did on their own. The application-side evidence is in homelab `docs/24`, sections 8 and 9.

**The contractor: refused before any assertion exists.** Esi Quaye holds no role group, so the application is not assigned to her. Opening it, she was stopped on Okta's own page:

![The contractor refused by Okta](../images/okta/okta-06-contractor-not-assigned.png)
*Figure 4.6: "User is not assigned to this application." Okta refuses before building an assertion, so the application never learns the contractor tried. The System Log records the attempt as `app.generic.unauth_app_access_attempt`, outcome FAILURE: a ready-made signal for a future detection.*

**The mover: change the title, and the rules do the rest.** Abena Osei's title was changed in AD from SOC Analyst I to Detection Engineer with one command:

```powershell
Set-ADUser abena.osei -Title "Detection Engineer"
```

Okta did not see the change straight away: the AD agent reports changes at the next import (hourly here). **Import Now** reported one existing user updated, and the group rules re-evaluated her at once: removed from `APP-Wazuh-Analyst-T1` by its rule, added to `APP-Wazuh-DetectionEngineer` by its rule. No group was touched by hand.

![The mover's groups swapped by rule](../images/okta/okta-07-mover-groups-swapped-by-rule.png)
*Figure 4.7: After the import, the mover holds `APP-Wazuh-DetectionEngineer`, "Managed by Wazuh role: Detection Engineer", and no longer holds the Tier 1 group. Her next sign-in carried the new role in the `Roles` attribute.*

**The leaver: two speeds.** Kojo Appiah was disabled in AD. His next sign-in failed immediately, because with delegated authentication Okta asks AD to check the password at every sign-in, and the System Log shows "Authenticate user with AD agent: FAILURE, Login Failed". Okta's own record caught up at the next import, which removed him and deactivated the Okta user, releasing his licence (nine active users became eight).

![The import removing the leaver](../images/okta/okta-08-leaver-import-user-removed.png)
*Figure 4.8: The import after the leaver was disabled: one user removed, one group membership updated.*

![The leaver deactivated in Okta](../images/okta/okta-09-leaver-deactivated.png)
*Figure 4.9: The leaver's Okta record: Deactivated, with the free plan's count down to 8 of 10 active users.*

| Test | Changed in AD | Okta did | Application result |
|---|---|---|---|
| Contractor | Nothing | Refused: not assigned | Never reached |
| Mover | Title | Swapped role groups by rule at import | New role at next sign-in |
| Leaver | Disabled | Sign-in refused at once; deactivated at import | Cannot sign in |

**A lesson on manual changes.** Before the mover test, Abena was removed from `APP-Wazuh-Analyst-T1` by hand to see whether the rule would put her back. It did not, even after the rule was deactivated and activated again. The reason was on the rule itself:

![A manual removal recorded as a rule exception](../images/okta/okta-10-manual-removal-becomes-exception.png)
*Figure 4.10: The Tier 1 rule after the manual removal. Okta had added the person to the rule's EXCEPT list and states: "This rule will not add users to a group they've been manually removed from."*

A manual removal quietly becomes a standing exception. Her AD title still said SOC Analyst I, yet she had lost the access the title implies, and nothing outside the rule showed why. The fix was to deactivate the rule (an active rule cannot be edited), remove her from EXCEPT, save and activate it, after which the rule added her back. Two practices follow: change access at the source, never in the group; and treat every rule's EXCEPT list as part of an access review, because that is where undocumented exceptions live.

## 11. Troubleshooting lessons

| Symptom | Real cause | What it teaches |
|---|---|---|
| Agent registration failed: `invalid_client`, "Invalid value for 'client_id'" | The org's **display name** had been used as its web address | The org URL comes from the setup page, not the name in the console header. The installer log, not the error box, showed Okta's actual reply |
| Administrator sign-in on the server looped to a passkey QR code | The org requires phishing-resistant sign-in for administration | The device authorization grant exists for this: approve the code from another device |
| Reinstalls skipped the service-account screen and never created the agent service | A file left by the first failed install made the installer take its **upgrade** path | Read what an installer *decides* at the start. Clearing every leftover folder made it a fresh install again |
| Sign-in refused with "Password change is currently restricted by organization policy" | AD required a password change; Okta's password policy for AD-sourced users did not allow one | Whether Okta may change an AD password is a deliberate policy decision, tied to password write-back (section 12) |
| An administrator's password reset from Okta did not apply to an AD-sourced user | The password is mastered in AD; Okta can only set it through the agent if write-back rights are delegated | Reset where the credential lives (`Set-ADAccountPassword -Reset` on the domain controller), or delegate write-back deliberately |
| A System Log entry "Evaluation of sign-on policy: CHALLENGE" looked like an error | It is the sign-on policy asking for a second factor; the next entries show MFA succeeding | Read the whole chain of events for one sign-in before concluding anything from one line |
| Okta FastPass: "The browser is blocking communication with Okta Verify" | The browser's local network access permission was blocked for the sign-in page | Allow local network access for the Okta domain, or choose another authenticator |
| A user removed from a rule's group by hand was never added back | Okta records a manual removal as an EXCEPT entry on the rule (section 10) | Change access at the source; review EXCEPT lists |
| The mover's new role did not appear in an open application session | The application decides roles when the assertion arrives; the open session kept the old one | Changes apply at the next sign-in; keep sessions short for privileged tools |

## 12. Next steps

1. **Contractor access, time-limited**: requested, approved and ending with the contract, which is the workflow an IGA platform (midPoint, later in this repository) runs.
2. **Password write-back**: decide and delegate exactly the rights the agent needs (reset password, `pwdLastSet`, `lockoutTime`) on the pilot OU only.
3. **A break-glass super admin**, cloud-only.
4. **Okta System Log into Wazuh**, with detections for administrative changes, failed sign-ins and unassigned application access.
5. **The application tile launching SP-initiated sign-in**, so a portal click still starts with the application's own request.
6. **Okta Workflows**, and the org rebuilt as **Terraform**.
7. **Keycloak brokering Okta**, so internal applications can trust one identity provider.

## 13. Control mapping

| Control | How this chapter meets it |
|---|---|
| NIST SP 800-53 AC-2 (Account management), AC-2(1) (Automated) | Accounts and role groups follow the AD record; group rules add and remove membership without manual steps |
| AC-2(3) (Disable accounts) | Disabling in AD stopped the leaver's next sign-in at once and deactivated the Okta user at the next import (section 10) |
| AU-2 (Event logging), AU-6 (Audit record review) | The mover's role change and the contractor's refused access are both recorded in the System Log; manual exceptions are visible on the rule |
| AC-3 (Access enforcement), AC-6 (Least privilege) | Role groups grant one application role each; the contractor receives none; only the application's own groups are sent to it |
| IA-2(1) (Multi-factor authentication) | Okta Verify is required at sign-in |
| IA-5 (Authenticator management) | Passwords remain in AD through delegated authentication |
| CIS Controls v8, 5.3 and 6.1 to 6.2 | Inactive and departed accounts are handled at the source; access is granted and revoked through a defined process |
