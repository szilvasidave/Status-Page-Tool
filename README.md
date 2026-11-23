# Status Page

A small, self-hosted status page for internal IT services. One executable,
no runtime dependencies, installed on Windows with a normal setup wizard.

![Status page](docs/screenshots/status.png)

- **Status page** showing every service as *operational*, *maintenance*,
  *degraded*, *partial outage* or *major outage*, plus open incidents,
  upcoming maintenance and a history page. JSON at `/api/status`.
- **Incidents** (investigating → identified → monitoring → resolved) with a
  timeline of updates and an impact per affected service. **Maintenance
  windows** with start/end time and affected services. A service's status is
  always derived from these, never set by hand.
- **Monitoring integrations:** Prometheus Alertmanager, Grafana, Zabbix, PRTG,
  Nagios/Icinga/Checkmk, Azure Monitor, Datadog, Uptime Kuma, UptimeRobot – or
  any tool or script that can send a webhook – open and resolve incidents
  automatically, so that the status follows the monitoring
  ([Monitoring integrations](#monitoring-integrations)).
- **Single sign-on with OpenID Connect** (Microsoft Entra ID, Keycloak, any
  standard OIDC provider) plus one local administrator account for the first
  setup and emergencies. Once single sign-on works, the local sign-in can be
  turned off.
- **Users and groups come from the identity provider.** Assign groups to
  services and their members are e-mailed when an incident or maintenance
  affects the service. With Microsoft Entra ID, **SCIM provisioning** sends
  the members of the chosen groups to the status page, so people are notified
  even if they never signed in; with any provider, the groups claim updates
  the groups of everybody who signs in. The names of Entra ID groups, whose
  claim holds only object IDs, can be looked up with Microsoft Graph.
- **Roles per group or app role:** *Viewer* (every signed-in user), *Editor*
  (posts incidents and maintenance windows) and *Administrator*
  (configuration), given to groups in the web interface or assigned to users
  and groups at the identity provider with app roles (Microsoft Entra ID app
  roles, Keycloak client roles).
- **E-mail** with Microsoft 365 through Microsoft Graph (default; uses the
  single sign-on app registration) or through any SMTP server.
- **Branding:** your logo, favicon and colours for light and dark mode, set
  by administrators in the web interface ([Branding](#branding)).
- **Storage:** built-in SQLite or PostgreSQL.
- Administrators configure everything in the web interface, except the
  listen address, the TLS certificate and the database connection, which are
  in [`config.json`](#configjson).

It is deliberately simple: no approval workflows, no plugins, e-mail is the
only notification channel.

## Contents

- [Quick start](#quick-start)
- [First-run setup](#first-run-setup)
- [Using the status page](#using-the-status-page)
- [Configuration in the web interface](#configuration-in-the-web-interface)
  - [Branding](#branding)
- [Single sign-on](#single-sign-on)
  - [Group names from Microsoft Entra ID](#group-names-from-microsoft-entra-id)
  - [Roles from app roles](#roles-from-app-roles)
- [How users and groups get into the status page](#how-users-and-groups-get-into-the-status-page)
- [Roles and groups](#roles-and-groups)
- [Services and notifications](#services-and-notifications)
- [Monitoring integrations](#monitoring-integrations)
- [E-mail](#e-mail)
- [config.json](#configjson)
- [PostgreSQL](#postgresql)
- [Data directory, backup and upgrade](#data-directory-backup-and-upgrade)
- [Command line reference](#command-line-reference)
- [Security notes](#security-notes)
- [Building from source](#building-from-source)

## Quick start

### Windows (installer)

1. Download `StatusPageSetup-<version>.exe` from the
   [releases page](https://github.com/szilvasidave/Status-Page-Tool/releases/latest) and run it
   (administrator rights are required; Windows 10 / Server 2016 or newer, x64).
2. Choose the **HTTP port** (default 8080) and the **database**:
   - *SQLite* – built in, nothing else to install; recommended for small
     installations.
   - *PostgreSQL* – enter server, port, database, user, password and SSL mode.
     The database must already exist (see [PostgreSQL](#postgresql)); the
     installer tests the connection before it continues and creates the
     tables.
3. Leave *Allow incoming connections … in the Windows Firewall* ticked if
   other computers should reach the page.
4. On the last page keep *Open the status page setup in the browser* ticked
   and continue with the [first-run setup](#first-run-setup).

The installer puts `statuspage.exe` into `C:\Program Files\Status Page`, keeps
all data in `C:\ProgramData\StatusPage` (accessible only to SYSTEM and
Administrators), registers the Windows service **Status Page** (`StatusPage`,
automatic delayed start, restarted automatically if it fails), starts it and
checks that the page answers. If it does not (for example because another
program uses the port), the installer says so; the reason is in
`C:\ProgramData\StatusPage\statuspage.log`.

If the database setup fails during the installation, the service starts in
setup mode on the chosen port and you can finish the database setup in the
browser (or with `statuspage setup`, which keeps that port).

Unattended installation: `StatusPageSetup-<version>.exe /VERYSILENT` installs
with SQLite on port 8080.

Running the installer again on a machine that already has a configuration
performs an **upgrade**: it stops the service, replaces the program and starts
the service again. A `StatusPage` service registered earlier by a portable
`statuspage.exe` (see below) is switched to the installed program.

Uninstalling removes the service and the firewall rule but **keeps the data
directory**; delete `C:\ProgramData\StatusPage` yourself if you no longer
need it.

### Windows (portable exe)

Double-click `statuspage.exe` (or run it in a command prompt). It starts in
setup mode, opens `http://localhost:8080/setup` in your browser and stores its
data in `C:\ProgramData\StatusPage`. Use `statuspage.exe -data .\data` to keep
the data next to the exe and `-listen :9090` for another port. Press Ctrl+C to
stop it. Install it as a service later with
`statuspage.exe service install` and `statuspage.exe service start` (in an
administrator command prompt; add the same `-data` if you used one).

### Linux (systemd)

```sh
sudo install -m 755 statuspage-linux-amd64 /usr/local/bin/statuspage
sudo statuspage service install -data /var/lib/statuspage
sudo statuspage service start -data /var/lib/statuspage
```

This creates and starts the systemd unit `StatusPage.service`, which runs
`statuspage run -data /var/lib/statuspage` as root and restarts it if it
stops. Logs go to `/var/lib/statuspage/statuspage.log` and to the journal
(`journalctl -u StatusPage`). Pass the same `-data` to all `service` and
`setup` commands. Without `-data` the data directory is `data` next to the
binary. The same commands work on macOS (launchd).

Then open `http://<server>:8080/setup`. When the setup page is opened from
another computer it asks for the **setup token** from
`/var/lib/statuspage/setup-token.txt` (also shown in the log when it is
created). You can also configure the database on the command line first,
e.g. `sudo statuspage setup -data /var/lib/statuspage -db sqlite`.

## First-run setup

`/setup` is a short wizard:

1. **Database** – only if it was not configured by the installer or
   `statuspage setup`: choose SQLite or PostgreSQL. The tables are created
   immediately.
2. **Administrator** – the local administrator account and the basic
   settings:
   - **User name** – at most 64 letters, digits and the characters `. _ - @`,
     no spaces; upper and lower case do not matter. No name is suggested:
     choose one that is not easy to guess, not `admin` (failed sign-ins lock a
     name out for a while, see [Security notes](#security-notes)). The
     display name is optional.
   - **Password** – at least 10 characters.
   - **Site name**, **base URL**, **time zone** and **public access** (see
     [General settings](#general-settings)). The base URL is suggested from
     the address you opened, with `localhost` replaced by the name of the
     computer. The time zone is chosen from a list grouped by region, each
     entry with its current UTC offset (e.g. *Berlin (UTC+01:00)*); the wizard
     preselects the time zone of your browser if it is in the list.

   This account always has the Administrator role. It is meant for the
   initial configuration and as a break-glass login when single sign-on is
   unavailable; once single sign-on works, its sign-in can be
   [turned off](#local-administrator-sign-in).

Opening `/setup` from a computer other than the server itself, or through a
reverse proxy (a request with an `X-Forwarded-For`, `Forwarded` or
`X-Real-IP` header), requires the setup token from
`<data directory>/setup-token.txt`. The browser remembers a correct token for
an hour, so it is entered only once. When the administrator account has been
created the token file is deleted and `/setup` is closed.

The wizard then signs you in as the local administrator and continues with
**Admin → Settings**.

## Using the status page

- **Status page** (`/`): overall status, open incidents, maintenance in
  progress and upcoming, every service with its status and a 90-day history
  bar, and the incidents of the last 7 days. It refreshes itself every
  minute. **History** (`/history`) lists incidents and maintenance per month;
  each incident and maintenance window has its own page.
- **Editors** use **Manage** (`/manage`):
  - *Report incident* (title, impact per affected service, status, message),
    then post updates on the incident's page until it is *Resolved*.
  - *Schedule maintenance* (title, description, start and end, affected
    services). A maintenance window can be edited until it is over. Before
    it starts it can be **cancelled**; once it is in progress it can be
    ended early with **End now** instead.
  - Titles are limited to 200 characters, messages and descriptions to
    10,000 characters.
  - With *Send e-mail notifications* ticked, the members of the groups
    assigned to the affected services are e-mailed (see
    [Services and notifications](#services-and-notifications)).
  - Administrators can also delete incidents and maintenance windows that
    were created by mistake.
  - Incidents that monitoring tools opened are marked *Automatic* and are
    resolved when their alerts clear (see
    [Monitoring integrations](#monitoring-integrations)).
- **Your account** (click your name in the header) shows your role, your
  groups and the services you receive e-mails about. The local administrator
  can change its display name and user name there (same rules as in the
  setup; afterwards sign in with the new user name – sessions that are open
  stay signed in) and its password.

| | |
|---|---|
| ![Report incident](docs/screenshots/report-incident.png) | ![Incident page](docs/screenshots/incident.png) |
| ![Dark mode](docs/screenshots/status-dark.png) | ![Mobile](docs/screenshots/mobile.png) |

### JSON API

`GET /api/status` returns the current status (it needs a signed-in session
when public access is off):

```json
{
  "status": "major_outage",
  "status_label": "Major system outage",
  "updated_at": "2026-11-12T23:26:09Z",
  "services": [
    { "id": 5, "name": "VPN", "category": "Infrastructure", "status": "major_outage", "status_label": "Major outage" }
  ],
  "incidents": [
    { "id": 1, "title": "VPN connections dropping", "status": "identified", "impact": "major_outage",
      "started_at": "2026-11-12T22:35:42Z", "url": "https://status.example.com/incidents/1" }
  ],
  "maintenances": [
    { "id": 1, "title": "ERP kernel upgrade", "state": "scheduled",
      "starts_at": "2026-11-14T23:00:00Z", "ends_at": "2026-11-15T02:00:00Z", "url": "https://status.example.com/maintenance/1" }
  ]
}
```

`status` is one of `operational`, `maintenance`, `degraded`,
`partial_outage`, `major_outage`. Only open incidents (`status`
`investigating`, `identified` or `monitoring`) and maintenance in progress or
upcoming (`state` `in_progress` or `scheduled`) are listed. Times are UTC
(RFC 3339); the URLs use the configured base URL.

## Configuration in the web interface

Administrators configure the status page under **Admin** (`/admin`):
**Settings**, **Branding**, **Services**, **Monitoring**, **Groups**,
**Users** and **Notifications**. Only the listen address, the TLS certificate, the database
connection and the log level are set in [`config.json`](#configjson).

### General settings

The first section of **Admin → Settings**:

- **Site name** – shown in the header and in e-mails.
- **Base URL** – the address users open, without trailing slash, e.g.
  `https://status.example.com`. It is used for links in e-mails, for the
  single sign-on redirect URI and for the provisioning Tenant URL, so set it
  first.
- **Time zone** – chosen from a list grouped by region (e.g. *Berlin
  (UTC+01:00)*; UTC comes first). Times on the status page and in e-mails
  are shown in this time zone, and times you enter (e.g. the start and end of
  a maintenance window) are read in it. A time zone that was set earlier and
  is not in the list stays selected.
- **Public access** – when on, the status pages can be viewed without signing
  in; when off, everybody has to sign in.

The other sections of the settings page are described below:
[single sign-on](#single-sign-on), [provisioning](#set-up-provisioning-in-microsoft-entra-id)
and [e-mail](#e-mail).

### Branding

**Admin → Branding** adapts the status page to your company: logos, favicon,
the colours of light and dark mode, and the appearance. Every field is
optional; whatever is left empty keeps the default look.

- **Logo for light mode** – a PNG, JPEG, GIF, WebP or SVG image of at most
  512 KB. It replaces the default mark in the header of every page: status
  pages, sign-in page, administration, account and error pages. It is shown
  32 pixels high (and at most 240 pixels wide), so use an SVG or an image at
  least 64 pixels high, which stays sharp on high-resolution screens.
- **Logo for dark mode** – optional, same formats, e.g. a version with light
  lettering. Without it the light-mode logo is shown in dark mode too, so it
  should then be readable on a dark header as well (and a logo uploaded only
  for dark mode is shown in both modes).
- **Show the site name next to the logo** – on by default. Turn it off when
  the logo already contains the name; screen readers then read the
  [site name](#general-settings) as the logo's text. Next to a logo the name
  is shown only where it fits completely: on phones, or with a long name or a
  wide logo, often only the logo is shown. A name that must always be visible
  therefore belongs in the logo.
- **Favicon** – the icon in the browser tab: PNG, GIF, SVG or ICO, at most
  512 KB. Without one the default icon is used, drawn in the light-mode
  accent colour.
- **Appearance** – *Follow the device setting* (the default: light or dark
  mode, as each viewer's operating system or browser is set), *Always light*
  or *Always dark*. Printed pages always use the light colours.
- **Colours** – hex codes such as `#1f5bd8` (`#abc` is short for `#aabbcc`),
  typed in or chosen with the colour picker next to the field. An empty
  field shows the colour it falls back to:

  | Colour | Used for | When empty |
  |--------|----------|------------|
  | Light mode: **Accent colour** | buttons, links, focus rings, the active tab and the default mark in the header | the default blue `#1f5bd8` |
  | Light mode: **Header background** | the header at the top of every page | the default header (white) |
  | Dark mode: **Accent colour** | the same in dark mode | the light-mode accent colour, lightened where needed so that it stands out on the dark background (contrast at least 3:1); without a light-mode accent colour either, the default blue `#2f6be0` |
  | Dark mode: **Header background** | the header in dark mode | the default dark header (the light-mode header colour is not used) |

**Readability.** Whatever colours you choose, text stays readable and focus
outlines stay visible:

- Buttons get white or near-black text, whichever contrasts more with the
  accent colour (black where neither reaches 4.5:1). Their hover shade is a
  little darker behind white text and a little lighter behind dark text, so
  the text never gets harder to read.
- Links are text on the page background, so they need a contrast of at least
  4.5:1 (WCAG AA). A light accent colour in light mode, or a dark one in dark
  mode, often does not reach it; links then use a darker (light mode) or
  lighter (dark mode) shade of it, which the branding page names.
- Focus outlines, the border of the field being edited and the marker of the
  active tab need a contrast of at least 3:1 on the page. Where the accent
  colour does not reach it, they use a darker (light mode) or lighter (dark
  mode) shade of it.
- A header background gets white or dark text, whichever contrasts more (at
  least 4.5:1). The muted text is mixed from the two and keeps at least 4.5:1
  on the background; the hover and the highlight of the current page are
  slightly lighter or darker shades of the background, on which the text
  keeps at least 4.5:1 too.

The branding page shows a **preview** of the header, a button, a link and some
text in light and in dark mode, with the saved settings.

The **status colours** – green *operational*, blue *maintenance*, yellow
*degraded*, orange *partial outage*, red *major outage* – cannot be changed:
on the status page and in e-mails they must mean the same to everybody, and
viewers recognise a status by its colour at a glance.

**Saving.** Files are checked by their content, not by their name. SVG files
must be plain images. Their `svg` element needs
`xmlns="http://www.w3.org/2000/svg"`, without which browsers do not show the
file. Files with active content are refused: scripts, event handlers,
embedded documents (e.g. web pages), entity declarations, a document type
declaration with its own definitions (`<!DOCTYPE svg [ … ]>`; a plain
`<!DOCTYPE svg PUBLIC …>` is fine) and processing instructions such as style
sheet links (`<?xml-stylesheet …?>`). Export such a file again as a plain
SVG, or use a PNG. If anything is wrong, nothing is saved and the page shows
what to fix; files must then be chosen again. To remove an image, tick
*Remove* next to it; a newly chosen file replaces the old one.

**The images are public.** Logos and favicon are served at
`/brand/logo-light`, `/brand/logo-dark` and `/brand/favicon` to anybody who
can reach the status page, even when public access is off, because the
sign-in page shows them. Browsers keep them in their cache; a new image gets
a new address, so it appears at once. The images are stored in the database,
so they are part of its [backup](#data-directory-backup-and-upgrade).

**E-mails** use only the light-mode accent colour, for the *View incident*
and *View maintenance* buttons and the *Open the status page* button of the
test e-mail (with the same text colour as the buttons of the status page);
without one the buttons stay blue. Everything else in the e-mails stays as
it is. They contain no logo, because mail clients block or proxy images from
the internet.

**Restore defaults** (below the form, after a confirmation) removes the logos
and the favicon, empties the colours, sets the appearance back to *Follow the
device setting* and turns *Show the site name next to the logo* on again.

## Single sign-on

The redirect (callback) URI to register at the identity provider is always

```
<Base URL>/auth/oidc/callback      e.g. https://status.example.com/auth/oidc/callback
```

In **Admin → Settings → Single sign-on (OpenID Connect)** tick *Enable sign-in
with OpenID Connect* and enter the **issuer URL**, **client ID** and **client
secret** (these three are shown also while sign-in is off, because
[e-mail with Microsoft Graph](#microsoft-365-microsoft-graph) uses them too).
**Scopes** default to `openid profile email`, the **groups claim** to
`groups`; the **button label** is the text of the sign-in button. **Look up
group names in Microsoft Entra ID** and **Assign roles with app roles** are
described in [Group names from Microsoft Entra ID](#group-names-from-microsoft-entra-id)
and [Roles from app roles](#roles-from-app-roles).

**Group memberships at sign-in.** At every sign-in the user's group
memberships are replaced by the groups in the groups claim of the ID token
(or of the userinfo endpoint, if the ID token has no such claim); groups the
status page does not know yet are created automatically. **If the claim is
missing, the user is in no group any more**, so configure the identity
provider to send it (see below). Memberships stay unchanged only when Entra
ID reports that the user has too many groups for the token, or when the
groups had to come from the userinfo endpoint and it cannot be read.
Memberships of
[provisioned groups](#how-users-and-groups-get-into-the-status-page) are
never changed by a sign-in. Group IDs that are GUIDs (Entra ID object IDs)
are compared regardless of upper/lower case.

The user's e-mail address is taken from the `email` claim (or
`preferred_username`/`upn` if they contain an address). An address the
provider marks with `email_verified: false` is ignored, so such users get no
notification e-mails. The user name (`preferred_username`, or `upn`) is
stored as well: it identifies a provisioned user at their first sign-in. The
name, e-mail address and user name of provisioned users come from
provisioning, not from the sign-in.

### Microsoft Entra ID

1. In the [Microsoft Entra admin center](https://entra.microsoft.com) open
   **App registrations → New registration**. Name it e.g. "Status Page",
   choose *Accounts in this organizational directory only*, and add the
   redirect URI with platform **Web**:
   `https://status.example.com/auth/oidc/callback`.
2. On the **Overview** page copy the **Application (client) ID** and the
   **Directory (tenant) ID**.
3. **Certificates & secrets → New client secret**; copy the secret's
   **Value** (it is shown only once; note the expiry date).
4. **Token configuration → Add groups claim** → tick **Security groups** →
   for the ID token choose **Group ID** → Add.
5. In the status page settings enter:
   - Issuer: `https://login.microsoftonline.com/<tenant ID>/v2.0`
   - Client ID and client secret from steps 2 and 3
   - Groups claim: `groups`

   Group IDs in Entra ID are object IDs (GUIDs). Provisioning fills in the
   names of the groups it provisions; for the others, turn on
   [Look up group names in Microsoft Entra ID](#group-names-from-microsoft-entra-id),
   or type a display name when you add or edit a group.
6. Optional: assign the roles in Entra ID with
   [app roles](#roles-from-app-roles) instead of in **Admin → Groups**.

This app registration is also used to
[send e-mail with Microsoft Graph](#microsoft-365-microsoft-graph), to
[look up group names](#group-names-from-microsoft-entra-id) and for
[app roles](#roles-from-app-roles).
[Provisioning](#set-up-provisioning-in-microsoft-entra-id) needs a second,
separate enterprise application.

Users who are members of more than 200 groups get no `groups` claim from
Entra ID (their memberships are then left unchanged at sign-in). Provisioning
keeps the members of the provisioned groups up to date regardless. Without
provisioning, choose *Groups assigned to the application* in step 4 and
assign the relevant groups to the enterprise application of the app
registration; note that this option only sends *direct* memberships, not
nested groups. [App roles](#roles-from-app-roles) are not affected by the
200-group limit, but like *Groups assigned to the application* an app role
assigned to a group reaches only its direct members, not the members of
nested groups. Once the app registration has app roles, Entra ID asks for one
with every assignment to its enterprise application: give groups that are
assigned only for the groups claim the role *Status Page Viewer*.

### Group names from Microsoft Entra ID

By default Microsoft Entra ID puts the **object IDs** of the user's groups
into the groups claim, not their names. It can send names instead – the
on-premises *sAMAccountName* of groups synchronised from Active Directory
(cloud-only groups are then left out), or the display names of cloud groups,
but only for groups assigned to the application. The status page works best
with the IDs (step 4: *Group ID*): they never change, and provisioning uses
them too. It can look up their names with Microsoft Graph:

1. In the app registration open **API permissions → Add a permission →
   Microsoft Graph → Application permissions**, add **GroupMember.Read.All**
   and click **Grant admin consent for &lt;your organization&gt;**. It is the
   narrowest documented application permission for reading groups, and it
   allows reading the names and members of all groups; the status page reads
   only the names of the groups it uses (see below).
2. In **Admin → Settings → Single sign-on** tick **Look up group names in
   Microsoft Entra ID** and save.
3. **Admin → Groups** and the service form show the names with the object
   IDs; **Admin → Users** (point at a name to see its ID), the services list
   and the users' account pages show the names. **Look up names now** looks
   up all names at once and reports the result, e.g. a missing permission.
   A permission granted a moment ago can take a few minutes to apply in
   Entra ID; after a failed lookup (other than Microsoft Graph being busy)
   the next one gets a new access token, with the permissions granted since.

When a sign-in records a new group, its name is looked up a few seconds
later; every name is looked up again once a day, so that renamed groups
follow. Names are looked up only for the groups the status page uses –
groups with members, a role or services, and groups recorded in the last
half hour – and not for provisioned groups, which get their names from
provisioning. When you add a group by its object ID, its name is looked up at
once. Microsoft Graph may not know a group created a moment ago: such a group
is looked up again every two minutes for a quarter of an hour before it
counts as not found. A group that Entra ID does not know (any more) is marked
*Not found in Entra ID* and keeps its last name, else it shows its ID.

**Names are chosen by the groups' owners and are not unique.** In Entra ID
the owners of a group can rename it, two groups can have the same name, and
a name can imitate another. Groups with the same name are marked *Same name
as another group*; check the object ID before you give a group a role or
services. A display name you give a group in **Admin → Groups** takes
precedence over its name in Entra ID and stays when the group is renamed
there – also when you type the same name as in Entra ID; leave it empty to
show (and follow) the name from Entra ID. The group page shows both.

After a failure the lookup pauses for an hour (as long as Microsoft Graph
asks when it is busy, at most an hour), unless the issuer, client ID or
client secret change; **Look up names now** tries at once, and what it could
not finish within 25 seconds is finished in the background. The lookup needs
outbound HTTPS to `login.microsoftonline.com` and `graph.microsoft.com`.
The names are stored in the database (and so in its backups); turning the
option off stops the lookups, and the names already looked up stay and are
still shown.

### Roles from app roles

Instead of, or as well as, giving groups a role in **Admin → Groups**, you can
assign the roles in Microsoft Entra ID with *app roles*: the ID token then
holds the values of the user's app roles in the `roles` claim.

1. In the app registration open **App roles → Create app role** and create
   these three app roles, with **Allowed member types** *Users/Groups*:

   | Display name | Value | Description |
   |---|---|---|
   | Status Page Viewer | `Viewer` | Can read the status page |
   | Status Page Administrator | `Admin` | Can change the settings, services and groups |
   | Status Page Editor | `Editor` | Can post incidents and maintenance windows |

   *Viewer* gives no role in the status page (every signed-in user is a
   viewer), but you need it: once an app registration has app roles, Entra
   ID asks for one with every user or group assignment to its enterprise
   application – also for groups assigned only for the groups claim (see
   [Microsoft Entra ID](#microsoft-entra-id)) and for everybody who may sign
   in when *Assignment required?* is *Yes*. Give those assignments *Status
   Page Viewer*.
2. In **Entra ID → Enterprise apps →** the enterprise application of this app
   registration (not the provisioning application) **→ Users and groups →
   Add user/group** assign users or groups to the app roles. Assigning
   groups requires Microsoft Entra ID P1 or P2, and an app role assigned to a
   group reaches only its **direct members**, not the members of nested
   groups: assign the nested groups as well. Unless *Assignment required?* is
   set to *Yes* in the application's properties, users without an assignment
   can sign in as well, as viewers (or with the roles of their groups).
3. In **Admin → Settings → Single sign-on** tick **Assign roles with app
   roles**, check the values of the app roles for administrators and editors
   (default `Admin` and `Editor`, exactly as defined – upper and lower case
   count; leave one empty to give that role only to groups) and the roles
   claim (default `roles`), and save.

A user's role is the highest role of their groups and their app roles. The
app roles are read at every sign-in, so a new or removed assignment in Entra
ID applies at the user's next sign-in (sessions last up to 12 hours; removing
a user who is not provisioned on **Admin → Users** signs them out at once);
turning the option off, or changing the values, applies at once. **Admin →
Users** and the account page show the app roles of the user's last sign-in.
The roles claim is read from the ID token – with Entra ID only from there,
because its ID token holds all of the user's app roles; with other providers
also from the userinfo endpoint if the ID token has none. If that endpoint
cannot be read, the user has no app roles until their next sign-in.

The values of the roles claim are stored at every sign-in, also while the
option is off (so that turning it on applies at once), and logged with the
sign-in. Whoever can assign the app roles in the enterprise application, or
edit the app registration (its owners, Application Administrators), decides
who is an editor or administrator of the status page.

With Keycloak, use client roles (see [Keycloak](#keycloak), step 6). Other
providers work as well if they put the roles of this application – and only
those – into a claim of the ID token or of the userinfo response.

### Keycloak

1. In your realm: **Clients → Create client**, type *OpenID Connect*, client ID
   e.g. `statuspage`. Turn **Client authentication** on and keep **Standard
   flow** enabled. **Valid redirect URIs**:
   `https://status.example.com/auth/oidc/callback`.
2. Copy the client secret from the **Credentials** tab.
3. Add the groups to the token: **Clients → statuspage → Client scopes →
   statuspage-dedicated → Configure a new mapper → Group Membership**. Token
   claim name `groups`, **Full group path off**, *Add to ID token* on.
4. In the status page settings enter issuer
   `https://keycloak.example.com/realms/<realm>`, client ID, client secret and
   groups claim `groups`.
5. Make sure the users' e-mail addresses are **verified**: turn on *Email
   verified* for users created in the admin console, and *Trust Email* for an
   LDAP / Active Directory user federation. Users with an unverified address
   get no e-mails.
6. Optional, [roles from app roles](#roles-from-app-roles) with client
   roles: in **Clients → statuspage → Roles** create the roles `Admin` and
   `Editor` and assign them to users or groups (**Role mapping**). Then add
   them to the token: **Clients → statuspage → Client scopes →
   statuspage-dedicated → Configure a new mapper → User Client Role**, with
   **Client ID** `statuspage`, token claim name `roles`, *Multivalued* on and
   *Add to ID token* on. **Set the Client ID**: without it the claim holds the
   client roles of all clients of the realm, so that e.g. a role `Admin` of
   another application would make its users administrators of the status
   page. For the same reason, do not map realm roles into this claim.

With the Group Membership mapper the groups are identified by their names. Provisioning is
made for Microsoft Entra ID; with Keycloak, users are known once they have
signed in.

### Other OpenID Connect providers

Any provider that supports discovery (`<issuer>/.well-known/openid-configuration`)
and the authorization code flow works. Register a confidential client with
the redirect URI above and make the provider put the user's groups into a
claim of the ID token (or the userinfo response); enter that claim's name as
the groups claim. Whatever values appear in the claim (IDs or names) identify
the groups in the status page. If the provider needs an extra scope for
groups, add it to the scopes.

### Local administrator sign-in

The local administrator signs in on the sign-in page; with single sign-on
enabled, its form is folded below the single sign-on button
(`/login?local=1` opens it). The checkbox **Allow sign-in with the local
administrator account** in **Admin → Settings → Single sign-on** (on by
default) turns this sign-in off:

- It can only be turned off while single sign-on is enabled and configured
  (issuer URL, client ID and client secret) and at least one group has the
  Administrator role (**Admin → Groups**) – or, with
  [roles from app roles](#roles-from-app-roles), somebody has signed in with
  the app role for administrators in the last 30 days; otherwise saving shows
  an error.
  For the same reason single sign-on cannot be turned off while the local
  sign-in is off.
- While it is off, the sign-in page shows only the single sign-on button,
  `/login?local=1` shows a note instead of the form, local sign-in attempts
  are refused, and sessions of the local administrator stop working at once.
  If you turn it off while signed in as the local administrator, you are
  signed out and the sign-in page tells you why. Turning it on again, in
  Admin → Settings or on the command line, does not bring those sessions
  back: the local administrator signs in again.
- While it is off, the only group with the Administrator role cannot be
  given another role or deleted in **Admin → Groups**, unless somebody has
  signed in with the app role for administrators in the last 30 days; give
  another group the Administrator role first. Likewise, roles from app roles
  cannot be turned off, nor the value for administrators changed, while they
  are the only way to sign in as an administrator.
- **When single sign-on fails** (identity provider outage, expired client
  secret, no administrator group left, nobody with the app role for
  administrators any more), turn the local sign-in on again on
  the server, as administrator or root, e.g.
  `sudo statuspage local-login enable -data /var/lib/statuspage`, or on
  Windows `"C:\Program Files\Status Page\statuspage.exe" local-login enable`
  in an administrator command prompt. The help below the checkbox shows the
  exact command for your server (with its data directory): note it down
  before you turn the local sign-in off. A running status page applies it
  within about 10 seconds, without a restart; then sign in at
  `/login?local=1`. `statuspage local-login status` shows the user name of
  the local administrator account (it may have been changed on the account
  page).

## How users and groups get into the status page

Apart from the local administrator the status page has no accounts of its
own: users and their group memberships come from the identity provider, in
two ways that work together.

1. **SCIM provisioning from Microsoft Entra ID** (recommended with Entra ID).
   Entra ID sends ("provisions") the groups assigned to a provisioning
   enterprise application, with their members, over SCIM (System for
   Cross-domain Identity Management). Everybody in these groups is known –
   and notified – even if they never signed in. Entra ID sends changes about
   every 40 minutes (the interval cannot be changed; *Provision on demand* in
   Entra ID applies a change for one user at once). Users that Entra ID
   deactivates – disabled, deleted or no longer assigned – get no e-mails and
   cannot sign in; users it deletes for good are removed (see
   [What provisioning changes](#what-provisioning-changes)). The members of
   provisioned groups are changed only by provisioning.
2. **Sign-in with the groups claim** (any OpenID Connect provider). At every
   sign-in the groups claim replaces the user's group memberships (see
   [Single sign-on](#single-sign-on)). On its own, it knows (and notifies)
   only users who have signed in at least once, with the groups of their last
   sign-in; people who left stay until an administrator removes them on
   **Admin → Users**.
   With providers other than Entra ID, consider turning public access off so
   that everybody signs in.

With provisioning, sign-ins still update the memberships of all groups that
are not provisioned.

**Which source decides what** with Microsoft Entra ID:

| | With provisioning | Without provisioning |
|---|---|---|
| Who is known and notified | the members of the provisioned groups, signed in or not, and everybody who signed in | everybody who signed in, with the groups of their last sign-in |
| Members of a group | provisioning (provisioned groups); the groups claim at sign-in (other groups) | the groups claim at sign-in |
| Group names | provisioning; the [name lookup](#group-names-from-microsoft-entra-id) or names typed in **Admin → Groups** for other groups | the name lookup, or names typed in **Admin → Groups** |
| Who is deactivated | provisioning (users disabled, deleted or unassigned in Entra ID) | nobody: remove people who left on **Admin → Users** |
| Roles | the roles of the groups (**Admin → Groups**) and [app roles](#roles-from-app-roles), read at sign-in | the same |

With provisioning, the groups claim and the name lookup are needed only for
groups that are not provisioned, and the roles can come from app roles.
Without provisioning – no Entra ID P1 or P2, or no way for Entra ID to reach
the status page – sign-in with the groups claim, the name lookup and app
roles work on their own, but notifications reach only people who have signed
in.

![Provisioning settings](docs/screenshots/settings-provisioning.png)

### Set up provisioning in Microsoft Entra ID

You need the [base URL](#general-settings) set and saved, an HTTPS address
that Entra ID can reach (see [Connectivity](#connectivity)), and Microsoft
Entra ID P1 or P2 to assign groups to an application.

1. **Token.** In the status page open **Admin → Settings**, section *Users
   and groups from Microsoft Entra ID (SCIM provisioning)*. Note the **Tenant
   URL**, `<Base URL>/scim/v2` (e.g. `https://status.example.com/scim/v2`),
   click **Generate token** and copy the token now: it is shown only once.
   The status page keeps only a hash of it; if it is lost, generate a new
   one. The button reloads the page with the saved settings, so save other
   changes first (the page asks before it discards them).
2. **Application.** In the [Microsoft Entra admin center](https://entra.microsoft.com)
   open **Entra ID → Enterprise apps → New application → Create your own
   application**, enter a name (e.g. "Status Page provisioning"), choose
   *Integrate any other application you don't find in the gallery
   (Non-gallery)* and click **Create**. It must be a separate application:
   the app registration used for single sign-on cannot be used for
   provisioning (Entra ID does not offer automatic provisioning for it).
3. **Connection.** In the new application open **Provisioning → New
   configuration**, enter the Tenant URL and the token as **Secret Token**,
   click **Test Connection** (Entra ID looks up a user that does not exist
   and expects an empty answer) and then **Create**. If Entra ID reaches the
   server under another name than the base URL, enter that name followed by
   `/scim/v2` as Tenant URL. If the test fails, see
   [If Test Connection fails](#if-test-connection-fails).
4. **Groups.** Under **Users and groups → Add user/group** assign the groups
   whose members the status page should know, with the provisioning scope
   *Sync only assigned users and groups*. Assigning groups requires Microsoft
   Entra ID P1 or P2. The groups must be security-enabled, and only their
   direct members are provisioned: nested groups are not supported, so
   assign them as well.
5. **Attribute mapping.** Keep the default mappings for users and groups.
   The status page uses:

   | Entra ID | SCIM attribute | Used for |
   |---|---|---|
   | userPrincipalName | `userName` | user name; it identifies the user at their first sign-in |
   | mail | `emails[type eq "work"].value` | the address notifications are sent to |
   | displayName; givenName, surname | `displayName`; `name.givenName`, `name.familyName` | the name shown (the display name, else given name and surname) |
   | not IsSoftDeleted | `active` | false (disabled, deleted or unassigned): no e-mails, no sign-in |
   | mailNickname | `externalId` | stored only |
   | group displayName | `displayName` | group name (unique among provisioned groups) |
   | group objectId | `externalId` | group ID – the same value as in the groups claim; set when the group is created or taken over and never changed by provisioning later (it decides who gets the group's role) |
   | group members | `members` | group members |

   Other attributes (job title, phone numbers, manager, …) are ignored.
   Without a `mail` value, a user name that is an e-mail address is used,
   and it changes with the user name (not for guests, whose user names
   contain `#EXT#`). The Tenant URL flag `?aadOptscim062020` is not needed:
   both styles of requests are understood.
6. **Optional:** test a single user with **Provision on demand**, and under
   **Overview → Properties** enter a notification e-mail address for failures
   and set up the accidental deletion prevention.
7. **Start provisioning.** The first cycle takes a while for large groups;
   then Entra ID sends changes about every 40 minutes. The application's
   **Provisioning logs** in Entra ID show every action and, for a failed
   one, the reason the status page gave; the status page logs the changes in
   `statuspage.log`.
8. **Roles and services.** The provisioned groups appear in **Admin →
   Groups** and in the service form with the badge *Provisioned*, even
   before they have a role or services. Open each one and choose its role
   (or assign the roles with [app roles](#roles-from-app-roles)) and the
   services its members are notified about (see
   [Roles and groups](#roles-and-groups)).

Users and groups the status page knows already are taken over instead of
being created twice: users who signed in before (found by user name, then by
e-mail address), and groups recorded from sign-ins or added under **Admin →
Groups** with the same object ID. Such a group keeps its role and services;
its members are replaced by the provisioned ones. So you can prepare the
roles and services of groups before you start provisioning. A user who is
taken over is signed out once and loses the app roles and the groups of their
last sign-in (not those of provisioned groups): their next sign-in links them
again and records their groups again (the user name may belong to somebody
else by now). The same happens when provisioning activates a user again.

### Connectivity

The Microsoft Entra provisioning service calls the Tenant URL from
Microsoft's cloud:

- over HTTPS (TLS 1.2) with a valid certificate from a public certification
  authority;
- from the IP ranges of the Azure service tag **AzureActiveDirectory** –
  allow them in your firewall;
- publish only the path `/scim/v2/` to the internet, e.g. with a reverse
  proxy that forwards only requests whose path starts with `/scim/v2/`, and
  keep the web interface internal (see [Security notes](#security-notes)).

If the server is in a private network that Entra ID cannot reach, use the
**Microsoft Entra provisioning agent**
([on-premises application provisioning to SCIM apps](https://learn.microsoft.com/entra/identity/app-provisioning/on-premises-scim-provisioning)).
It runs on a Windows Server 2016 or later machine with 3 GB RAM in your
network that can reach the status page, needs only outbound connections, and
requires Microsoft Entra ID P1. In step 2 add the gallery application
**On-premises SCIM app** instead; under **Provisioning** choose **Get
started**, the mode **Automatic**, install and assign the agent under
**On-Premises Connectivity**, and then enter the Tenant URL and the token as
above.

### If Test Connection fails

The error names the status code that Entra ID got. To see the whole answer,
send a request like Entra ID's from outside your network, e.g. in Azure Cloud
Shell (in Windows PowerShell type `curl.exe`). Any token will do:

```bash
curl -i -H "Authorization: Bearer test" "https://status.example.com/scim/v2/Users?filter=userName%20eq%20%22test%22"
```

When the request reaches the status page, it answers `401` with its own
message (`The bearer token is not valid. …`, or that provisioning is off) and
logs `SCIM request rejected` in `statuspage.log`. With the token from Admin →
Settings it answers `200 OK` with an empty list (`"totalResults":0`). A
`401` in Test Connection therefore means that the Secret Token is not the
current token, or that provisioning is off. Other answers come from something
in front of the status page:

- **`302 (Found)` or another redirect.** The status page does not redirect
  requests to the Tenant URL, and Entra ID does not follow redirects. The
  `Location` header in the answer shows where they are sent:
  - **A sign-in page**, e.g. `https://login.microsoftonline.com/…` from
    Microsoft Entra application proxy with pre-authentication, or the sign-in
    of a reverse proxy, firewall or load balancer: publish the paths starting
    with `/scim/v2/` without sign-in. With application proxy, add a second
    application whose internal and external URLs end in `/scim/v2/`, with the
    pre-authentication *Passthrough*; application proxy uses the application
    with the most specific path.
  - **Another site**, e.g. the company's website: on the internet the name
    leads to another server. Publish the status page under that name, or use
    the provisioning agent.
- **No answer, or a certificate error:** a firewall keeps Entra ID out (allow
  the AzureActiveDirectory service tag), or the certificate does not match
  the name, has expired or is sent without its intermediate certificates.
- **`404`:** the request does not reach `/scim/v2` of the status page. Check
  the Tenant URL (`<Base URL>/scim/v2`) and the rules of a reverse proxy.

If the status page answers as expected from outside but Test Connection still
fails, the device in front of it treats Entra ID's addresses differently, e.g.
with rules by country.

### What provisioning changes

- **Users.** Provisioning sets the user name, name, e-mail address and the
  *active* state; sign-ins no longer change them. At their first sign-in,
  provisioned users are recognised by the user name (`preferred_username`,
  or `upn`; upper and lower case do not matter).
- **Deactivated users** – disabled, deleted or unassigned in Entra ID – get
  no e-mails, are signed out at once and cannot sign in ("Sign-in failed:
  your account has been deactivated by your organisation's user
  provisioning"). Assigning or enabling them again activates them; their
  next sign-in links them again by user name or e-mail address, with the app
  roles of that sign-in. Users that
  Entra ID deletes for good (30 days after deletion) are removed from the
  status page. Provisioned users cannot be removed on **Admin → Users**:
  Entra ID manages them.
- **Groups.** Only provisioning changes the members of a provisioned group:
  sign-ins neither add nor remove these memberships. The group name comes
  from Entra ID. When Entra ID deletes a group, the group loses its members
  but stays in the status page with its role and services, and gets its
  members back when Entra ID provisions it again.
- **The local administrator** is never visible to provisioning.

### New token, turning provisioning off and on again

- **Generate new token** replaces the token at once, e.g. when the old one
  may have been exposed. Enter the new token as *Secret Token* in the
  provisioning configuration of the Entra application. Reloading the page
  that shows the token does not generate another one, but it no longer
  shows the token either.
- **Turn off provisioning** deletes the token, so the status page refuses
  Entra ID's requests from then on, including those it is processing at
  that moment; stop provisioning in Entra ID as well. All groups and users
  stop being provisioned: sign-ins manage group memberships, names and
  e-mail addresses again, and existing memberships stay until the user's
  next sign-in. Deactivated users stay deactivated; remove them on
  **Admin → Users** if they should be able to sign in again.
- **Turning provisioning on again:** generate a token, enter it as *Secret
  Token* in the Entra application and then use **Restart provisioning** on
  the application's provisioning overview, so that Entra ID sends all
  users, groups and members again. Without a restart, the groups that were
  provisioned before stay incomplete: Entra ID sends only changes.

## Roles and groups

Roles are given to identity provider groups in **Admin → Groups**, or
assigned to users and groups at the identity provider with
[app roles](#roles-from-app-roles):

| Role          | Can                                                                 |
|---------------|---------------------------------------------------------------------|
| Viewer        | see the status pages (every signed-in user)                         |
| Editor        | additionally create and update incidents and maintenance windows (`/manage`) |
| Administrator | additionally change settings, services and groups, see users and notifications, delete incidents and maintenance windows |

A user's role is the highest role of their groups and their app roles.
**Admin → Groups** lists the groups that have a role or services, and all
provisioned groups (badge *Provisioned*); the other groups – usually recorded
from the members' sign-ins – are in the collapsed list *Other groups*. Open a group to choose
its role and the services its members are notified about. You can also add a
group in advance by its ID as it appears in the groups claim (Entra ID object
ID, Keycloak group name); provisioning takes such a group over.

![Group page](docs/screenshots/admin-group.png)

**Admin → Users** lists the known users with their groups, role (with the
app roles of their last sign-in, while roles from app roles are on), sign-in
(*SSO*, *Never signed in* or *Local administrator*) and last sign-in, marked
*Provisioned* or *Deactivated* where it applies. Administrators can remove a
user who is not provisioned, e.g. someone who left the company, to stop their
e-mails; a removed user who can still sign in comes back at their next
sign-in, with the groups and app roles the identity provider sends then (to
take a role away, change the group membership or app role assignment there).
Provisioned users
are managed in Microsoft Entra ID and cannot be removed here (*Managed in
Entra ID*): Entra ID deactivates them when they are disabled, deleted or
unassigned, and removes them when it deletes them for good. The local
administrator cannot be removed.

## Services and notifications

Create services in **Admin → Services**: name, description, category, sort
order, the **names in monitoring tools** (see
[Monitoring integrations](#monitoring-integrations)) and the **groups to
notify** (or assign services on a group's page).
For the **category** choose *No category*, an existing category or *New
category…* and enter its name. Services with the same category are shown
together on the status page (upper and lower case do not matter), ordered by
the sort order.

When an editor creates or updates an incident or a maintenance window and
ticks *notify*, the known members of the groups assigned to the affected
services who have an e-mail address receive an e-mail; deactivated users do
not. Maintenance windows with notifications enabled also send an e-mail when
they are cancelled, when they start and when they are completed; a window
entered when it has already started is announced with the "started" e-mail.
Users see on their account page which services they are notified about.
Who is known depends on
[how users get into the status page](#how-users-and-groups-get-into-the-status-page):
with provisioning, all members of the provisioned groups are known; without
it, only users who have signed in at least once.

While [e-mail](#e-mail) is configured, e-mails are queued in the database and
delivered in the background with the chosen method (while it is not, editors
are told that no e-mails were sent). A failed delivery is retried after
1 minute, 5 minutes, 15 minutes and 1 hour; after that the e-mail is marked
as *failed*. When the
server throttles the delivery, it pauses (SMTP: 1 minute; Microsoft Graph: as
long as it asks) and the e-mails that were not tried yet wait without using
up their retries. When the server cannot be used at all (unreachable, sign-in
or access token rejected, permission missing), every e-mail of the batch
being sent (up to 50) counts a failed attempt, so e-mails are marked as
*failed* after about 80 minutes of outage: outdated status e-mails are of
little use. An e-mail the server has accepted is never sent again.
**Admin → Notifications** shows the latest 200 e-mails with their delivery
status, attempts and last error. Sent and failed e-mails are deleted after
90 days.

## Monitoring integrations

Monitoring tools can keep the status page up to date, so that nobody has to
report by hand what the monitoring already knows. Each tool sends its alerts
to a **webhook URL** of the status page: a firing alert opens an incident of
the service it names, and the incident is resolved when the alert clears.
The status of a service stays derived from incidents and maintenance –
monitoring simply becomes another author of incidents, with their history,
e-mails and updates.

Set up with step-by-step instructions on the integration page:
**Prometheus Alertmanager**, **Grafana Alerting**, **Uptime Kuma**, **Azure
Monitor**, **Zabbix**, **PRTG Network Monitor**, **Datadog**, **UptimeRobot**
and **Nagios, Icinga or Checkmk**. Any other tool or script that can send an
HTTP request uses the [generic format](#the-generic-format): most tools can
send a webhook with a body of your choice (e.g. SolarWinds, New Relic,
Dynatrace, Elastic, Healthchecks.io), and a script can report anything with
curl or PowerShell (e.g. a System Center Operations Manager command channel).

### Set up an integration

1. **Give the services the names the monitoring tool uses.** An alert
   affects the service it names: by the service's name or by one of its
   **names in monitoring tools**, entered on the service's page (**Admin →
   Services**, one per line; upper and lower case do not matter). For
   example, name the Uptime Kuma monitor like the service, or add
   `vpn-gw01:9100` to the service *VPN* for the Prometheus alerts of that
   instance. Several services can share a name, so that one alert (e.g. of a
   data centre) affects all of them.
2. **Add the integration** in **Admin → Monitoring → Add integration**: a
   name (editors see it on the incidents it opens), the monitoring tool, the
   impact of its alerts (by default from each alert's severity) and whether
   e-mails are sent.
3. **Copy the webhook URL** (`<Base URL>/hooks/<token>`). Like the
   provisioning token it is shown only once, right after it was generated;
   *Generate new URL* replaces it. Enter it in the monitoring tool as the
   integration page describes for that tool, and send a test from the tool.
4. **Check the latest requests** on the integration's page. Each request is
   listed with its body (the first 8 KB) and what it did: *Incidents
   changed*, *No change*, *No service found* (with the names the alert gave –
   add one of them to a service), *Test*, *Paused*, *Not understood* (with
   the reason) or *Not applied* (the status page was too busy, or failed:
   the tool was answered with an error, so that it may send the request
   again). The status page's own entries – an alert released after
   maintenance, or cleared by an administrator – show no request and do not
   count as requests of the tool (*last request*). The page also lists the
   integration's firing alerts with their incidents.

### What alerts do

- A firing alert opens an **automatic incident** for each service it names –
  status *Investigating*, titled with the alert's title (prefixed with the
  service's name unless the title names it in whole words) – or joins the
  open automatic incident of the service: several alerts of a service share
  one incident, and several alerts in one request make one update (alerts
  with the same title are listed once with their number, and an update lists
  at most ten lines). Incidents that people reported are never changed; an
  alert opens an incident of its own next to them.
- The incident's **impact** on the service is the worst impact of the alerts
  that fire for it, and it follows them when an alert changes its severity or
  clears. A service whose alerts have all cleared while others of the
  incident still fire (e.g. a service an editor added to it) keeps its
  impact until the incident is resolved.
- When **the last alert clears**, the incident is resolved. Every change is
  an update of the incident, posted in the name of the integration (editors
  see "by Prometheus (monitoring)").
- With **Send e-mail notifications** on, the groups of the affected services
  are e-mailed when the integration's alerts open an incident, and when
  monitoring resolves it – also if another integration's alert is the last
  to clear –, not for the updates in between. The integration that opens an
  incident decides: an incident opened without e-mails is resolved without
  one. An incident that opens and is resolved by one request gets one
  e-mail, about its resolution.
- During **maintenance** of a service its alerts open no incident, as the
  outage is planned. An alert that still fires when the maintenance has
  ended opens one then (checked every minute).
- **Editors** can post updates to an automatic incident, rename and resolve
  it like any other. If an editor resolves it – or an administrator deletes
  it – while its alerts still fire, they do not reopen it: they open a new
  incident once they have cleared and fire again, or when the tool reports
  that they started again. Tools that report when a problem started:
  Alertmanager (also with `send_resolved: false`), Grafana, Azure Monitor,
  Uptime Kuma (version 1.23 only for monitors without retries), the Nagios
  example and any tool that sends the generic format's `started`.
- A **paused** integration lists its requests, and its firing alerts change
  nothing; its resolved alerts still clear, so that no incident stays open
  because its recovery came while the integration was paused. Deleting an
  integration stops its webhook URL and forgets its alerts; the incidents it
  opened stay. Open ones are then resolved by an editor (or by other
  monitoring alerts attached to them, when they clear).
- Repeated notifications of a firing alert (e.g. after Alertmanager's
  `repeat_interval`) only update it. If a tool could not tell the status page
  that an alert ended (e.g. the status page was being restarted), **clear
  the alert** on the integration page (*Firing alerts → Clear*): it is then
  treated as resolved, as if the tool had reported it, and its incident is
  resolved when it was the last alert. (Resolving the incident by hand
  instead leaves the alert firing: a tool that does not report when a
  problem started then opens no incident for its next problem until the
  alert has cleared.)
- A request is applied even if the tool hangs up before the answer; one
  that had to wait too long behind other alerts is answered 503 (*Not
  applied*), and tools that retry send it again. While the status page runs
  in setup mode, webhook URLs answer 503 as well.

### Which service an alert names, and its impact

| Tool | The service is named by (the first that names a service wins) | Impact |
|------|------|------|
| Prometheus Alertmanager, Grafana | the label `statuspage_service`, else `service`, `alertname`, `job` or `instance` | the label `severity` (else `priority`) |
| Uptime Kuma | the monitor's tag `statuspage_service`, else its tag `service`, else its name, host name or URL | a monitor that is down: major outage |
| Azure Monitor | the alert rule's custom property `statuspage_service`, else its custom property `service`, else the rule's name, else the affected resources | the severity, Sev0–Sev4 (Service Health alerts come as Sev4); Resource Health: Unavailable major outage, Degraded degraded performance |
| Zabbix | the event's tag `statuspage_service`, else the host's visible name | the trigger's severity |
| PRTG | the device, else its group | Down: major outage, Down (Partial): partial outage (Warning and Unusual are not shown) |
| Datadog | the tag `statuspage_service`, else the tag `service`, else the host | the alert type: error (triggered) major outage, warning degraded performance |
| UptimeRobot | the monitor's friendly name | a monitor that is down: major outage |
| Nagios, Icinga, Checkmk | the service description, else the host name | CRITICAL, DOWN, UNREACHABLE or WARNING |
| Generic format | the field `service` (a name or a list of names) | the field `severity` or the status |

| Severity (upper and lower case, spaces, hyphens and underscores do not matter) | Impact |
|---|---|
| `critical`, `crit`, `fatal`, `emergency`, `emerg`, `major`, `page`, `high`, `Disaster`, `Sev0`, `P1`; the status `CRITICAL` | major outage |
| `error`, `err`, `Average`, `partial`, `Sev1`, `P2`; the status `ERROR`, or one with “partial” (PRTG's Down (Partial)) | partial outage |
| `warning`, `warn`, `minor`, `medium`, `moderate`, `low`, `info`, `information`, `informational`, `notice`, `Not classified`, `verbose`, `debug`, `none`, `Sev2`–`Sev4`, `P3`–`P5`; the status `WARNING`, `Warn`, `Re-Warn`, `degraded` or `Unusual` | degraded performance |
| no severity, or an unknown one | major outage (e.g. an uptime monitor that reports a service down) |

The integration can give all its alerts one impact instead (*Impact of a
firing alert*). An impact that the alert gives itself wins over both: the
label, tag or custom property `statuspage_impact` (in the generic format
also the field `impact`) – `degraded`, `partial_outage` or `major_outage`.

### The generic format

An HTTP `POST` to the webhook URL with a JSON object (or the same fields as
form fields or URL query parameters):

```json
{
  "service": "VPN",
  "status": "down",
  "key": "vpn-gateway-ping",
  "title": "VPN gateway unreachable",
  "message": "No answer to ping since 10:02.",
  "severity": "critical"
}
```

| Field | Meaning |
|-------|---------|
| `service` | required: the service's name or one of its names in monitoring tools; a list of names is tried in order |
| `status` | required: a problem (`firing`, `problem`, `down`, `critical`, `error`, `warning`, `triggered`, …) or its end (`resolved`, `ok`, `up`, `recovered`, …); `test` only tests the connection. Only the first word counts (`Down -> Up` is a problem), or the one after `now:` (PRTG's `Down ended (now: Up)`). Unknown words (e.g. `unknown`, `pending`) change nothing. |
| `key` | identifies the alert, so that its end clears it; default: the first name in `service` (upper and lower case do not matter). Send one when a service has several checks, or when a problem and its end may name the service differently. |
| `title`, `message` | the text of the incident (`summary` and `description` are understood too) |
| `severity` | e.g. `critical`, `error`, `warning`, `P2`, `Sev1` (see the table above) |
| `impact` | `degraded`, `partial_outage` or `major_outage`: sets the impact directly (`statuspage_impact` is understood too) |
| `started` | optional: when the problem began – RFC 3339 (`2026-11-16T10:02:00Z`), `YYYY-MM-DD HH:MM:SS` (UTC, or with a zone such as `+01:00` right after the seconds), or Unix seconds or milliseconds (`startsAt`, `starts_at`, `startedAt` and `started_at` are understood too). Send it only if it stays the same in every repeat of a problem, e.g. the time of the first failed check: if an editor resolves the incident of a problem that still fires, a problem that starts again later then opens a new incident (without `started` only after its end has been sent). |

Several alerts are sent as a JSON list or as `{"alerts": [ … ]}`, at most
1000 per request (the others are ignored; the first line of the summary says
so). The answer is JSON with what the request did (`{"status": "ok",
"alerts": 1, "summary": [ … ]}`, `alerts` counting the alerts read); 400 means the request could not be read (the reason is
in `error`), 401 an unknown or replaced URL, 413 a body larger than 1 MB,
and 503 that the status page could not apply it now (too busy, or in setup
mode): send it again later (*Retry-After* says when).

```sh
curl -X POST 'https://status.example.com/hooks/<token>' -H 'Content-Type: application/json' \
  -d '{"service": "VPN", "status": "down", "title": "VPN gateway unreachable"}'
```

```powershell
Invoke-RestMethod -Method Post -Uri 'https://status.example.com/hooks/<token>' -ContentType 'application/json; charset=utf-8' `
  -Body (@{ service = 'VPN'; status = 'resolved' } | ConvertTo-Json)
```

Keep `charset=utf-8`: without it, Windows PowerShell 5.1 sends the body in
ISO-8859-1. The status page reads that, but letters that ISO-8859-1 lacks
are replaced (*ő* by *o*, others by *?*), so names with them
(*Bérszámfejtő*) do not match.

To support another monitoring tool in the status page itself, see
[docs/DESIGN.md](docs/DESIGN.md#monitoring-integrations): tools that can send
the generic format need only an entry with their setup instructions.

## E-mail

In **Admin → Settings → E-mail**, *Send notifications with* offers
**Microsoft 365 (Microsoft Graph) — recommended**, the default, and **SMTP
server**. Only the fields of the chosen method are shown and checked; the
values of the other method are kept. An empty sender mailbox (Microsoft
Graph) or an empty SMTP server turns e-mail off. **Send test e-mail** (below
the settings) uses the saved settings and shows the error in plain words if
it fails.

**Upgrade:** an installation that already had an SMTP server configured keeps
sending with SMTP after the upgrade; new installations start with Microsoft
Graph.

### Microsoft 365 (Microsoft Graph)

Microsoft Graph uses the [single sign-on app registration](#microsoft-entra-id):
its issuer (`https://login.microsoftonline.com/<tenant ID>/v2.0`), client ID
and client secret from the single sign-on settings – sign-in itself does not
have to be enabled (the three fields are shown also while it is off). With
another identity provider, use SMTP.

1. **Sender mailbox:** a user or shared mailbox in Exchange Online, e.g.
   `status@example.com` (a shared mailbox needs no licence). E-mails are sent
   from it; non-delivery reports and out-of-office replies arrive there.
2. **Permission**, one of:
   - **Mail.Send:** in the app registration open **API permissions → Add a
     permission → Microsoft Graph → Application permissions**, add
     **Mail.Send** and click **Grant admin consent for &lt;your
     organization&gt;**. The application can then send as any mailbox of
     your organisation.
   - **RBAC for Applications** (recommended): allow only the sender mailbox,
     see below.
3. Enter the sender mailbox in **Admin → Settings → E-mail**, save and send a
   test e-mail. A test e-mail always requests a new access token, so it never
   uses one from before a permission change.

**Allow sending from the sender mailbox only.** Grant the permission with
Exchange Online *RBAC for Applications* instead of Mail.Send in Entra ID. In
Exchange Online PowerShell (`Connect-ExchangeOnline`, as Exchange
Administrator or member of Organization Management), with the **Application
(client) ID** and the **Object ID** from **Entra ID → Enterprise apps → the
status page application** (not from App registrations, whose Object ID is a
different one):

```powershell
New-ServicePrincipal -AppId <Application (client) ID> -ObjectId <Object ID of the enterprise application (service principal)> -DisplayName "Status Page"
New-ManagementScope -Name "Status Page sender" -RecipientRestrictionFilter "PrimarySmtpAddress -eq 'status@example.com'"
New-ManagementRoleAssignment -App <Application (client) ID> -Role "Application Mail.Send" -CustomResourceScope "Status Page sender"
Test-ServicePrincipalAuthorization -Identity <Application (client) ID> -Resource status@example.com
```

The test shows `InScope` `True` for *Application Mail.Send*. **Do not also
grant Mail.Send in Entra ID**, and remove it if it was granted: the
permissions of both are combined, and an unscoped Entra ID grant makes the
restriction ineffective. Changes take 30 minutes to 2 hours to apply.
(Application Access Policies are the older way to do this.)

How Microsoft Graph delivers:

- Every e-mail is a separate request (`sendMail`) with the HTML body; no copy
  is kept in *Sent Items*. *Sent* means that Microsoft 365 accepted the
  e-mail (HTTP 202); problems after that arrive as non-delivery reports in
  the sender mailbox.
- Exchange Online allows a mailbox 10,000 recipients per 24 hours. The limit
  of 30 messages per minute applies to SMTP, not to Microsoft Graph.
- **Throttled** (HTTP 429, or 503/504 when Microsoft Graph is busy): the
  delivery pauses as long as Microsoft Graph asks (*Retry-After*; 1 minute if
  it does not say, at most 10 minutes), and the e-mails wait without using up
  their retries.
- **Microsoft Graph cannot be used** – no access token (wrong issuer, client
  ID or client secret, expired secret), HTTP 401, 403 (permission missing),
  404 (unknown sender or no Exchange Online mailbox), unreachable or a server
  error: every e-mail of the batch counts one failed attempt, as with an
  unreachable SMTP server. The error message says what to check: it names
  Microsoft Entra ID (`login.microsoftonline.com`) when no access token
  could be obtained, and Microsoft Graph (`graph.microsoft.com`) when
  sending failed.
- An e-mail Microsoft Graph rejects on its own (e.g. an invalid recipient
  address, HTTP 400) fails alone and is retried like any other.
- The server needs outbound HTTPS to `login.microsoftonline.com` and
  `graph.microsoft.com` (Microsoft's global cloud). A proxy can be set with
  the environment variable `HTTPS_PROXY`; for the Windows service as a
  system environment variable, which takes effect after a reboot.

### SMTP server

Enter the SMTP server, port (empty: 587 for STARTTLS, 465 for TLS, 25 without
encryption), security (*STARTTLS*, *TLS* or *none*), optional user name and
password, and the sender, e.g. `IT Status <status@example.com>`. When the
server throttles the delivery (a temporary error) the delivery pauses for a
minute; when it closes the connection, the status page reconnects at once.

For Microsoft 365 prefer Microsoft Graph. With SMTP AUTH: server
`smtp.office365.com`, port `587`, security *STARTTLS*, user name and password
of the sending mailbox, sender = that mailbox's address; SMTP AUTH must be
enabled for the mailbox. Microsoft limits SMTP AUTH to **30 messages per
minute**, so e-mails to a large group go out over several minutes, and it is
retiring basic authentication for SMTP AUTH. For large groups, or if basic
authentication is disabled in your tenant, use Microsoft Graph, an internal
SMTP relay or an Exchange Online connector (relay) instead.

## config.json

`config.json` in the [data directory](#data-directory-backup-and-upgrade)
holds the settings needed before the database can be reached. It is written
by the installer, the web setup or `statuspage setup`; edit it by hand only
for the listen address, TLS and the log level, and restart the service
afterwards (`statuspage service restart`).

```json
{
  "listen": ":8080",
  "db_driver": "sqlite",
  "db_dsn": "statuspage.db",
  "secret_key": "…generated…",
  "tls_cert": "status.pem",
  "tls_key": "status-key.pem",
  "log_level": "info"
}
```

| Field | Meaning |
|-------|---------|
| `listen` | address of the web server, e.g. `:8080` (all interfaces) or `127.0.0.1:8080`; default `:8080`. `statuspage run -listen` overrides it for one run. |
| `db_driver`, `db_dsn` | `sqlite` and the database file (relative to the data directory), or `postgres` and a connection URL. Change them with `statuspage setup`. |
| `secret_key` | generated; encrypts the OIDC client secret (also used for Microsoft Graph) and the SMTP password in the database. Keep it with the database backup – without it these secrets must be entered again. |
| `tls_cert`, `tls_key` | optional PEM certificate and key, absolute or relative to the data directory. When both are set the server speaks HTTPS itself; setting only one is an error. |
| `log_level` | optional: `debug`, `info` (default), `warn` or `error`. The environment variable `STATUSPAGE_LOG_LEVEL` overrides it (it does not reach the Windows service until the next reboot, so use `log_level` there). |

A UTF-8 byte order mark (as written by Notepad or Windows PowerShell 5) is
accepted.

## PostgreSQL

The status page creates and upgrades its tables itself, but the database must
exist. For example, as a PostgreSQL superuser:

```sql
CREATE ROLE statuspage LOGIN PASSWORD 'change-me';
CREATE DATABASE statuspage OWNER statuspage ENCODING 'UTF8';
```

The user must be allowed to create tables in the database's default schema;
being the owner of the database is enough (PostgreSQL 15+ no longer allows
this for other users by default). Also make sure `pg_hba.conf` allows
connections from the status page server.

The connection is entered in the Windows installer, the web setup or with
`statuspage setup -db postgres …`, and stored in `config.json`. SSL modes:
`disable`, `allow`, `prefer` (default), `require`, `verify-ca`,
`verify-full`.

To change the connection later (e.g. a new password), run `statuspage setup`
again with all PostgreSQL options; the secret key and the other settings in
`config.json` are kept. Then restart the service.

## Data directory, backup and upgrade

Default location: `C:\ProgramData\StatusPage` on Windows, otherwise `data`
next to the executable. Override with `-data DIR` or the environment variable
`STATUSPAGE_DATA`.

| File | Content |
|------|---------|
| `config.json` | listen address, database connection, secret key, optional TLS certificate and log level ([details](#configjson)) |
| `statuspage.db` (+ `-wal`, `-shm`) | SQLite database |
| `statuspage.log`, `statuspage.log.1` | log file (rotated at start when larger than 10 MB) |
| `setup-token.txt` | setup token, only until the setup is complete |
| `setup-listen.txt` | port for setup mode (and for `statuspage setup` without `-listen`), only if the database setup in the installer failed |

**Backup.** Back up `config.json` and the database:
- SQLite: stop the service and copy `statuspage.db`, or copy it online with
  `sqlite3 statuspage.db ".backup backup.db"`.
- PostgreSQL: `pg_dump`.

**Upgrade.** Make a backup, then:
- Windows: run the new installer.
- Linux/macOS: replace the binary and run
  `statuspage service restart -data /var/lib/statuspage`.

Database changes are applied automatically at start. An installation that
sends e-mail with SMTP keeps doing so (see [E-mail](#e-mail)).

## Command line reference

```
statuspage [run] [-data DIR] [-listen ADDR]
    Run the server (default command). Started by the Windows service manager
    or systemd it runs as a service. -listen overrides "listen" in
    config.json for this run.

statuspage setup [-data DIR] (-params-file FILE | -db sqlite|postgres ...) [-check-only] [-result-file FILE]
    Test the database connection, create the tables and write config.json.
    Run again on an existing installation, it keeps the secret key, the TLS
    and log settings and, unless -listen is given, the listen address.
      -db sqlite|postgres     database type
      -sqlite-path FILE       SQLite file (default statuspage.db in the data directory)
      -pg-host HOST           default localhost
      -pg-port PORT           default 5432
      -pg-database NAME       default statuspage (must exist)
      -pg-user NAME           default statuspage
      -pg-password PASSWORD   or environment variable STATUSPAGE_PG_PASSWORD
      -pg-sslmode MODE        disable, allow, prefer (default), require, verify-ca, verify-full
      -listen ADDR            web server address (default: the address in an existing
                              config.json, else the port in setup-listen.txt left by
                              the installer, otherwise :8080)
      -params-file FILE       read the settings from a JSON file instead (used by the installer)
      -check-only             only test, write nothing
      -result-file FILE       write "OK" or the error message to FILE

statuspage service install|uninstall|start|stop|restart|status [-data DIR]
    Manage the "Status Page" Windows service / systemd unit (needs
    administrator or root rights). The service runs "statuspage run -data DIR".
      install    registers the service; on Windows an existing StatusPage
                 service is changed to run this program with DIR
      start, restart
                 wait up to 15 seconds until the status page answers (another
                 program on the port does not count) and fail (with the log
                 file name) if it does not or the service stopped
      status     prints running, stopped or not installed

statuspage reset-password -username NAME [-data DIR]
    Set a new password for a local administrator account and sign out all
    its sessions. The password is read from standard input (asked twice,
    hidden, in a terminal). If there is no local account named NAME, the
    error names the local administrator account. If the sign-in with the
    local administrator account is turned off, it reminds you to turn it on
    with "statuspage local-login enable".

statuspage local-login enable|disable|status [-data DIR]
    Turn the sign-in with the local administrator account on or off, or show
    whether it is on and the user name of the local administrator account.
    "enable" always works: use it when single sign-on is unavailable.
    "disable" works only while single sign-on is enabled and configured and
    at least one group has the Administrator role or, with roles from app
    roles, somebody has signed in with the app role for administrators in
    the last 30 days. Changing it signs out all
    sessions of the local administrator account. A running status page
    applies the change within about 10 seconds; no restart is needed.

statuspage version
```

`reset-password` and `local-login` work directly on the database: run them on
the server, as administrator or root, with the same `-data` as the service
(in a data directory without `config.json`, e.g. the default one when the
service uses another, they say so and ask for `-data`). Write the action of
`local-login` first: `statuspage local-login enable -data DIR`.

Exit codes: 0 on success (also when `local-login` finds the setting as
requested already), 1 on an error (e.g. `local-login disable` refused), 2 for
an invalid command line (unknown command or option, missing or unknown
action; `setup` then writes no result file).

Examples:

```sh
echo 'new-long-password' | statuspage reset-password -username it-admin -data /var/lib/statuspage
statuspage local-login status -data /var/lib/statuspage
```

## Security notes

- **Use HTTPS.** Put the status page behind a reverse proxy that terminates
  TLS (IIS, nginx, Caddy, …) and forwards `X-Forwarded-Proto: https`, or set
  `tls_cert`/`tls_key` in `config.json`. Set the **Base URL** to the HTTPS
  address. Only expose the HTTP port to the proxy.
- **Setup token.** Until the local administrator exists, `/setup` can only be
  used from the server itself or with the token from `setup-token.txt`.
  Requests with proxy headers (`X-Forwarded-For`, `Forwarded`, `X-Real-IP`)
  always need the token; a reverse proxy on the same server that sends none
  of them looks like a local request, so finish the setup before publishing
  the page through it.
- **Local administrator.** Use a long password and keep it for emergencies;
  daily work should use single sign-on. Reset it with
  `statuspage reset-password`. Failed local sign-ins are limited to 10 per
  15 minutes per client address and user name; after that, the name is
  refused from that address for up to 15 minutes, even with the right
  password (restarting the service clears the counter). Behind a reverse
  proxy everyone has the proxy's address, so anybody who knows the
  administrator's user name can lock it out: choose a name that is not easy
  to guess (not `admin`). Once single sign-on works and a group has the
  Administrator role (or somebody signs in with the app role for
  administrators), consider [turning the local sign-in off](#local-administrator-sign-in);
  anybody who can run `statuspage local-login enable` on the server with
  access to the data directory can turn it on again.
- **Provisioning token.** The token allows creating, changing and deleting
  users and the members of provisioned groups – and with that the roles of
  users – so treat it like an administrator password. The status page shows
  it only once and stores only its SHA-256 hash; requests with another token
  are refused and logged. Generate a new token if it may have been exposed,
  and turn provisioning off when you no longer use it: without a token the
  endpoint refuses every request.
- **Exposing provisioning.** If Entra ID must reach the status page from the
  internet, publish only paths starting with `/scim/v2/` (e.g. a reverse
  proxy rule), only for the IP ranges of the AzureActiveDirectory service
  tag, and keep the web interface internal. The provisioning endpoint uses
  only its token: no cookies, no sessions.
- **Webhook URLs of monitoring integrations.** The token at the end of a
  webhook URL lets whoever has it open and resolve incidents of any service,
  so treat the URL like a password: the status page shows it only once,
  stores only its SHA-256 hash and never logs it (its request log shows
  `/hooks/…`). Reverse proxies and some tools log or show URLs: keep those
  logs private, or let tools that can send a header (Alertmanager, Grafana,
  Uptime Kuma, Datadog, scripts) send to `<Base URL>/hooks` with
  `Authorization: Bearer <token>` instead. Generate a new URL if one may
  have leaked. If tools in the cloud (Datadog, UptimeRobot, Azure Monitor)
  must reach the status page from the internet, publish only `/hooks` and
  the paths below `/hooks/` (e.g. a reverse proxy rule), like the
  provisioning endpoint. The latest 50 entries of each integration's request
  log are kept, with up to 8 KB of each request's body for troubleshooting;
  administrators see them.
- **App registration.** Its client secret allows what the app registration
  may do with Microsoft Graph: send e-mail (Mail.Send, or RBAC for
  Applications) and, for group names, read all groups and their members
  (GroupMember.Read.All). Grant only the permissions you use, and renew the
  secret before it expires. Roles come from group memberships and app roles,
  so whoever can change the members of a group with a role, assign the app
  roles of the enterprise application, or edit the app registration (its
  owners and Application Administrators: app role values, token
  configuration) decides who is an editor or administrator. Keep the owners
  of the app registration to the administrators of the status page.
- **Data from the identity provider.** The status page stores what it needs
  about users: name, e-mail address, user name, groups and the app roles of
  their last sign-in (also while roles from app roles are off), and – with
  the name lookup – the names of the groups it uses. Administrators see all
  of it on **Admin → Users** and **Admin → Groups**; it stays in the
  database (and its backups) until the user or group is removed.
- **Logos and favicon** (`/brand/…`) can be read without signing in, even
  when public access is off (see [Branding](#branding)), so upload nothing
  confidential. Only images are accepted (SVG files only without scripts,
  event handlers or other active content), and SVG files are served with a
  Content Security Policy that sandboxes them
  (`default-src 'none'; style-src 'unsafe-inline'; sandbox`): even one opened
  directly in the browser cannot run scripts.
- **Data directory.** `config.json` contains the secret key and, for
  PostgreSQL, the database password. On Windows the installer and
  `statuspage.exe` itself (server, `setup` and `service install`) limit the
  folder to SYSTEM and Administrators – plus the current user when it runs
  without administrator rights, e.g. a portable copy. On Linux the folder is
  created with mode 0700; keep it readable by root (or the service user)
  only.
- Sessions expire after 12 hours; all forms are protected against CSRF; the
  local password is stored with bcrypt; secrets in the database are
  encrypted.

## Building from source

Requires Go (see `go.mod`); no C compiler is needed.

```sh
go build -o dist/statuspage ./cmd/statuspage          # this platform
make build-windows                                     # dist/statuspage.exe
make test                                              # go vet + go test
make installer                                         # dist/StatusPageSetup-<version>.exe
```

`make installer` uses the Docker image `amake/innosetup` (or `iscc` from
[Inno Setup](https://jrsoftware.org/isinfo.php) 6.3+ on the PATH). On
Windows: `iscc /DAppVersion=1.2.3 installer\statuspage.iss`. The version is
set with `-ldflags "-X main.version=1.2.3"`.

PostgreSQL tests run when `STATUSPAGE_TEST_PG_DSN` is set, e.g.
`postgres://statuspage:statuspage@localhost:5432/statuspage_test?sslmode=disable`
(the tests drop and recreate the `public` schema of that database; run them
with `go test -p 1 ./...`, as `make test` does, because the packages share
the database). The end-to-end tests in `internal/e2e` run the whole
application like a browser – setup wizard, single sign-on against a mock
OpenID provider, SCIM provisioning the way Microsoft Entra ID sends it,
e-mails to a fake SMTP server and to a fake Microsoft Graph, restart – with
SQLite and, if set, PostgreSQL (the Microsoft Graph journey with SQLite
only), and smoke-test the command line tool.

`go run ./tools/devseed` prepares a data directory with sample data for
development (see the comment in `tools/devseed/main.go`).

GitHub Actions (`.github/workflows/build.yml`) runs the tests, builds binaries
for Windows, Linux (amd64, arm64) and macOS (arm64) and the installer, and
publishes them as a release for tags `v*`; the release notes start with the
version's section of [`CHANGELOG.md`](CHANGELOG.md). To release without
pushing a tag, run the workflow by hand (**Actions → build → Run workflow**)
on `main` with the version, e.g. `1.0.0`: it creates the tag `v1.0.0` on that
commit and the release.
