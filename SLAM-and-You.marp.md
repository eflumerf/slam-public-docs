---
marp: true
theme: slam
paginate: true
size: 16:9
html: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=Arial:wght@400;700&display=swap');
  section { font-family: Arial, Helvetica, sans-serif; background: #fff; color: #20252b; padding: 48px 64px; }
  h1 { color: #004c97; font-size: 34px; margin: 0 0 18px; }
  h2 { color: #004c97; }
  ul { margin-top: 8px; }
  li { margin: 0.22em 0; }
  .kicker { color:#65727e; font-size:20px; }
  .footer { position:absolute; left:64px; bottom:20px; font-size:12px; color:#65727e; }
  .abs { position:absolute; overflow:hidden; box-sizing:border-box; }
  .figure { object-fit:contain; }
  .diagram-box { border:2px solid #004c97; border-radius:8px; padding:10px; background:#f4f8fc; color:#20252b; text-align:center; }
  pre { font-size: 12px; line-height: 1.15; background:#121820; color:#e8edf2; padding:14px; border-radius:6px; }
---

<!-- _class: slide-1 -->

<div class="abs " style="left:7.5%;top:31.716%;width:82.05%;height:3.446%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">December 4, 2026</div>

<div class="abs " style="left:7.5%;top:36.904%;width:82.05%;height:34.829%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">SLAM &amp; You<br>(A DAQ Expert’s Guide)</div>

<div class="abs " style="left:7.5%;top:74.595%;width:82.05%;height:4.061%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Eric Flumerfelt</div>

<div class="abs " style="left:7.5%;top:78.656%;width:82.05%;height:4.061%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Group Lead, DAQ Engineering &amp; Operations</div>

---

<!-- _class: slide-2 -->

<div class="abs " style="left:7.5%;top:69.635%;width:82.05%;height:11.668%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">SLAM Overview</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">2</div>

---

<!-- _class: slide-3 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Who We Are</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Scientific Linux Architecture Management</div>

<div class="abs " style="left:7.5%;top:24.8%;width:81.975%;height:69.867%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">SLAM is a group of professional systems administrators<br>We are part of Fermilab’s Technology Directorate, in the Intelligent Microelectronics Systems Division<br>SLAM manages experiment Linux machines<br>Data Acquisition (DAQ) computing management<br>Control room machines<br>Test stands<br>A limited number of special-purpose Linux workstations<br>All managed machines must run a supported Linux operating system (currently AlmaLinux 9 or 10, using x86_64 or ARM64)<br>We generally do not support embedded machines or other Linux distributions<br>We attend DAQ/operations meetings to maintain contact with experiment groups</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">3</div>

---

<!-- _class: slide-4 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">What We Do</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Managing machines for DAQ</div>

<div class="abs " style="left:7.5%;top:24.8%;width:81.975%;height:69.867%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">The main goal of SLAM is to provide a stable and repeatable environment to host experiments’ data acquisition software<br>This includes all OS settings, installed packages, disk layouts and NFS mounts, etc., etc.<br>All managed systems are kept in compliance with the Fermilab Linux security baseline<br>We use management tools to ensure that systems are kept in a well-defined state<br>For changes at a system or cluster level, ServiceNow tickets are required (examples later)<br>We can also help troubleshoot OS issues and offer advice on best practices</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">4</div>

---

<!-- _class: slide-5 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">What We Require</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Getting started with SLAM</div>

<div class="abs " style="left:7.5%;top:24.8%;width:81.975%;height:69.867%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Before experiments buy hardware, they should consult the SLAM Hardware Guide to ensure that they are buying supported hardware<br>Before requesting installation<br>Nodes should be in their final installation location, ideally in standard computer racks<br>They should have their power connected via appropriate PDU and/or UPS<br>They should be connected to a Networking-provisioned network link (experiment private networks may be configured later)<br>SLAM’s default Service-Level Agreement (SLA) is M-F 8-5, however, experiments may request 24/7 support<br>The experiments should provide and keep updated the list of users who should have root access<br>All system access, including the root account, is via Kerberos principals<br>The experiments should designate points-of-contact who are responsible for opening and/or approving tickets</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">5</div>

---

<!-- _class: slide-6 -->

<div class="abs " style="left:7.5%;top:50.0%;width:14.538%;height:16.245%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">02</div>

<div class="abs " style="left:7.5%;top:69.635%;width:82.05%;height:11.668%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Using SLAM-Managed Machines</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">6</div>

---

<!-- _class: slide-7 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">SLAM Terminology</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Decoding the MOTD</div>

<pre class="abs" style="left:50.0%;top:22.555%;width:66.098%;height:63.054%;">##############################################################################
#            Managed By SLAM - Scientific Linux System Engineering
#                         Contact Service Desk [x2345]
##############################################################################
OS EOL: May 31, 2032 for AlmaLinux 9 x86_64
Use Frozen Packages Only: true
Package Content View: DAQ_Frozen/ccv-service-mu2e-daq-almalinux9-x86_64
Automated Reboot Group: never

Experiment/Purpose: mu2e/online
Subsystems: [any, gui, nginx-novnc-client]
Last Puppet Environment: mu2e_online

Support Window: 24x7
Primary Contacts:
- Eric Flumerfelt

Hardware: /X12DPi-NT6/Super Server ()
System Location: MC-2
##############################################################################
Last login: Fri Nov 13 08:29:36 2026 from 131.225.245.6
Last Puppet run: Mon Nov 30 10:12:32 CST 2026, 7 minutes ago
##############################################################################
No core libraries or services have been updated since boot-up.
##############################################################################</pre>

<div class="abs " style="left:1.389%;top:24.8%;width:47.951%;height:69.867%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">OS End-Of-Life Date: When RedHat/Alma will cease providing security errata updates<br>2032 for AlmaLinux 9<br>2035 for AlmaLinux 10<br>SLAM recommends AL10 for new installations where possible<br>Frozen Packages: Whether this node pulls updated packages from configured repositories or uses a “snapshot” that is frozen in time<br>Content View: The name of the package snapshot this node uses<br>Automated Reboot Group: Whether the node is automatically rebooted to install updates.</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">7</div>

---

<!-- _class: slide-8 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">SLAM Terminology</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Decoding the MOTD</div>

<pre class="abs" style="left:50.0%;top:22.555%;width:66.098%;height:63.054%;">##############################################################################
#            Managed By SLAM - Scientific Linux System Engineering
#                         Contact Service Desk [x2345]
##############################################################################
OS EOL: May 31, 2032 for AlmaLinux 9 x86_64
Use Frozen Packages Only: true
Package Content View: DAQ_Frozen/ccv-service-mu2e-daq-almalinux9-x86_64
Automated Reboot Group: never

Experiment/Purpose: mu2e/online
Subsystems: [any, gui, nginx-novnc-client]
Last Puppet Environment: mu2e_online

Support Window: 24x7
Primary Contacts:
- Eric Flumerfelt

Hardware: /X12DPi-NT6/Super Server ()
System Location: MC-2
##############################################################################
Last login: Fri Nov 13 08:29:36 2026 from 131.225.245.6
Last Puppet run: Mon Nov 30 10:12:32 CST 2026, 7 minutes ago
##############################################################################
No core libraries or services have been updated since boot-up.
##############################################################################</pre>

<div class="abs " style="left:1.389%;top:24.8%;width:47.951%;height:69.867%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Nodes are grouped by “Experiment” and “Purpose”<br>Each Experiment/Purpose group can define independent settings, which can additionally be overridden on a per-host basis<br>Additionally, “Subsystems” define a reusable module<br>Used to implement specific functionality, such as NFS servers, NoVNC clients<br>Puppet environments allow for changes to be tested before being deployed to a larger set of nodes</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">8</div>

---

<!-- _class: slide-9 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">SLAM Terminology</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">More on Experiment and Purpose</div>

<div class="abs diagram-box" style="left:34.725%;top:21.6%;width:23.625%;height:11.733%;font-size:22.0px;font-weight:400;color:#20252b;text-align:center;">EXPERIMENT<br>Mu2e</div>

<div class="abs diagram-box" style="left:11.85%;top:41.867%;width:26.625%;height:11.467%;font-size:18.0px;font-weight:400;color:#20252b;text-align:center;">PURPOSE<br>online</div>

<div class="abs diagram-box" style="left:54.9%;top:41.867%;width:26.625%;height:11.467%;font-size:18.0px;font-weight:400;color:#20252b;text-align:center;">PURPOSE<br>teststand</div>

<div class="abs diagram-box" style="left:7.65%;top:66.933%;width:16.125%;height:9.6%;font-size:18.0px;font-weight:400;color:#20252b;text-align:center;">HOST<br>host-01</div>

<div class="abs diagram-box" style="left:26.625%;top:66.933%;width:16.125%;height:9.6%;font-size:18.0px;font-weight:400;color:#20252b;text-align:center;">HOST<br>host-02</div>

<div class="abs diagram-box" style="left:69.675%;top:66.933%;width:16.125%;height:9.6%;font-size:18.0px;font-weight:400;color:#20252b;text-align:center;">HOST<br>host-04</div>

<div class="abs " style="left:4.649%;top:78.4%;width:83.777%;height:25.805%;font-size:20.0px;font-weight:400;color:#20252b;text-align:left;">DUNE may have multiple “Experiment” entries for different locations (e.g. DUNE_FD_Surface, DUNE_ND_Warm, etc.)<br>If a setting is specified at multiple levels, the most-specific level takes precedence</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">9</div>

---

<!-- _class: slide-10 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">SLAM Terminology</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">More on Experiment and Purpose</div>

<div class="abs diagram-box" style="left:34.725%;top:21.6%;width:23.625%;height:11.733%;font-size:22.0px;font-weight:400;color:#20252b;text-align:center;">EXPERIMENT<br>Mu2e</div>

<div class="abs diagram-box" style="left:11.85%;top:41.867%;width:26.625%;height:11.467%;font-size:18.0px;font-weight:400;color:#20252b;text-align:center;">PURPOSE<br>online</div>

<div class="abs diagram-box" style="left:54.9%;top:41.867%;width:26.625%;height:11.467%;font-size:18.0px;font-weight:400;color:#20252b;text-align:center;">PURPOSE<br>teststand</div>

<div class="abs diagram-box" style="left:34.222%;top:55.467%;width:17.055%;height:8.533%;font-size:22px;font-weight:400;color:#20252b;text-align:center;">SUBSYSTEM<br>nfs_client</div>

<div class="abs diagram-box" style="left:7.65%;top:66.933%;width:16.125%;height:9.6%;font-size:18.0px;font-weight:400;color:#20252b;text-align:center;">HOST<br>host-01</div>

<div class="abs diagram-box" style="left:26.625%;top:66.933%;width:16.125%;height:9.6%;font-size:18.0px;font-weight:400;color:#20252b;text-align:center;">HOST<br>host-02</div>

<div class="abs diagram-box" style="left:69.675%;top:66.933%;width:16.125%;height:9.6%;font-size:18.0px;font-weight:400;color:#20252b;text-align:center;">HOST<br>host-04</div>

<div class="abs diagram-box" style="left:49.822%;top:67.467%;width:17.055%;height:8.533%;font-size:22px;font-weight:400;color:#20252b;text-align:center;">SUBSYSTEM<br>nfs_client</div>

<div class="abs " style="left:5.027%;top:83.473%;width:83.777%;height:17.054%;font-size:20.0px;font-weight:400;color:#20252b;text-align:left;">Subsystems can be either generic (applicable to any SLAM host), or specific to a given Experiment/Purpose</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10</div>

---

<!-- _class: slide-11 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">SLAM Terminology</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Decoding the MOTD</div>

<pre class="abs" style="left:50.0%;top:22.555%;width:66.098%;height:63.054%;">##############################################################################
#            Managed By SLAM - Scientific Linux System Engineering
#                         Contact Service Desk [x2345]
##############################################################################
OS EOL: May 31, 2032 for AlmaLinux 9 x86_64
Use Frozen Packages Only: true
Package Content View: DAQ_Frozen/ccv-service-mu2e-daq-almalinux9-x86_64
Automated Reboot Group: never

Experiment/Purpose: mu2e/online
Subsystems: [any, gui, nginx-novnc-client]
Last Puppet Environment: mu2e_online

Support Window: 24x7
Primary Contacts:
- Eric Flumerfelt

Hardware: /X12DPi-NT6/Super Server ()
System Location: MC-2
##############################################################################
Last login: Fri Nov 13 08:29:36 2026 from 131.225.245.6
Last Puppet run: Mon Nov 30 10:12:32 CST 2026, 7 minutes ago
##############################################################################
No core libraries or services have been updated since boot-up.
##############################################################################</pre>

<pre class="abs" style="left:1.389%;top:24.8%;width:47.951%;height:69.867%;">SLA Support window is given, along with who SLAM will contact for issues with the system
Hardware is provided for information, and the location field is from our database, open a ticket if it is incorrect (it is used if SLAM needs to locate a machine)
Last login is reported for the current user account
Last Puppet run can be checked to see if an expected change should be active yet
The last section details whether any system packages have been updated that are pending a reboot to become active</pre>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">11</div>

---

<!-- _class: slide-12 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Security and Updates</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">SLAM downtimes</div>

<div class="abs " style="left:7.5%;top:24.8%;width:81.975%;height:69.867%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">For online and teststand machines, the general pattern is to maintain a set of “gateway” nodes<br>Outside access is only permitted via the gateways, all other nodes are protected by network access control lists (ACLs), which forbid incoming traffic not associated with an outgoing connection<br>This allows nodes behind the gateway to communicate with the rest of the lab and the internet, but blocks direct access from outside<br>Gateway nodes must be kept up-to-date and will be rebooted by SLAM at least once every two months<br>Nodes behind gateways and protected by network ACLs can go up to a year between kernel updates<br>Note that if a severe kernel vulnerability is discovered, SLAM may request updates and reboots more frequently, to keep nodes in compliance with Fermilab’s security policies</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">12</div>

---

<!-- _class: slide-13 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Power Outages and Recovery</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Experiment downtimes</div>

<div class="abs " style="left:7.5%;top:24.8%;width:81.975%;height:69.867%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">For scheduled power outages, SLAM can schedule graceful cluster shutdowns via a ticket<br>Recovery can then be done either by the experiment or with SLAM’s assistance<br>It is up to the experiment to decide how nodes should recover from unplanned outages<br>It is recommended for gateway machines to automatically resume on power restore to allow for IPMI recovery of other nodes<br>Plans for load-shed and minimal operation of clusters should be developed and owned by the experiment<br>Which nodes should shut down first/last in a cooling outage<br>SLAM does not protect experiment hardware in case of network/cooling outages<br>Experiment should have a plan for any hardware which needs protection</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">13</div>

---

<!-- _class: slide-14 -->

<div class="abs " style="left:7.5%;top:50.0%;width:14.538%;height:16.245%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">03</div>

<div class="abs " style="left:7.5%;top:69.635%;width:82.05%;height:11.668%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Opening Tickets</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">14</div>

---

<!-- _class: slide-15 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">When to Open a Ticket</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">When in doubt, open a ticket</div>

<div class="abs " style="left:7.5%;top:24.8%;width:81.975%;height:69.867%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Root access is given sparingly, use it wisely<br>If you are changing files in /etc, you probably should have opened a ticket<br>User account files are not controlled, so feel free to edit a group user’s .k5login yourself<br>Package installs depend on whether you want the package to be part of the node’s persistent state<br>Generally, it is recommended to open a ticket, especially for things that may have larger effects on the system (e.g. docker)<br>Software dependencies should largely come from the experiment’s software management system (i.e. Spack)<br>Package installs for development/testing are usually fine, but if the package should be reinstalled if/when the host is reinstalled, a ticket is recommended!<br>A ticket is required for any package which is not available from the SLAM content view repos (Do NOT install 3rd-party repositories on managed hosts!)<br>Any system configuration (disks, firewalls, etc.) must be a ticket!</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">15</div>

---

<!-- _class: slide-16 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">How to Open a Ticket</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">When in doubt, open a ticket</div>

<div class="abs " style="left:7.5%;top:24.8%;width:81.975%;height:69.867%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Fermilab’s Service Now interface can sometimes be tricky to navigate<br>Bookmark and/or SNOW Favorite this page: https://fermi.servicenowservices.com/nav_to.do?uri=service_offering.do?sys_id=6f499cad15058dc007573977343a2128%26sysparm_view=ess<br>On the side-bar, you can submit request tickets or report incidents<br>When reporting an incident, you should delete the “Create an Incident” text from the Short Description field and fill it in with a more specific title</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">16</div>

---

<!-- _class: slide-17 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Typical Requests</div>

<div class="abs " style="left:7.5%;top:11.962%;width:81.975%;height:8.704%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">When in doubt, open a ticket</div>

<div class="abs " style="left:7.5%;top:24.8%;width:81.975%;height:69.867%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Add a user to these nodes<br>We will need the user’s username and any groups they should be a member of<br>Update root .k5login<br>Must be opened/approved by the POC<br>Install a package<br>We may provide alternatives (e.g. podman instead of docker), but will work with you<br>Update a system setting (e.g. network tuning)<br>Install/Reinstall nodes<br>Reformat/extend drive partitions<br>Set up VNC service for a user</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">17</div>

---

<!-- _class: slide-18 -->

<!-- Intentionally blank source slide -->

---

<!-- _class: slide-19 -->

<div class="abs " style="left:7.5%;top:31.716%;width:82.05%;height:3.446%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10 February 2026</div>

<div class="abs " style="left:7.5%;top:36.904%;width:82.05%;height:34.829%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">How to Request Linux System Administration Assistance</div>

<div class="abs " style="left:7.5%;top:74.595%;width:82.05%;height:4.061%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Geoff Savage</div>

<div class="abs " style="left:7.5%;top:78.656%;width:82.05%;height:4.061%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">SBN-doc-45586</div>

---

<!-- _class: slide-20 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Immediate Help</div>

<div class="abs " style="left:7.5%;top:13.165%;width:81.975%;height:79.521%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">If an experiment is not able to take data!<br>Call the service desk at 630-840-2345<br>During working hours – 08:00-17:00 weekdays<br>Service desk will open an incident<br>Request the SLAM group be paged<br>Just in case the email from the incident is not seen right away<br>During off hour hours<br>17:00 to 08:00 weekdays, weekends, Lab holidays<br>Press the buttons to request the service desk on-call person be paged<br>Service desk on-call will call you back<br>Request the SLAM group be paged<br>While you wait for the call back you can open a ticket manually using the instructions in these slides<br>Just in case a Linux sys admin is waiting for your email in the middle of the night</div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">20</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-21 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Steps to Manually Open Tickets</div>

<div class="abs " style="left:7.5%;top:13.165%;width:81.975%;height:79.521%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Go to servicedesk.fnal.gov in web browser<br>Select “Browse Services”<br>Go to “DAQ and Scientific Hardware” options<br>Expand list of options under “DAQ and Scientific Hardware”<br>Select “Online Computing Management”<br>Expand list of Actions for “Online Computing Management”<br>Request Service – get something new working<br>Report an Issue – report something that is broken that was working<br>Open a ticket – include relevant information<br>Ticket will be routed to the on call sys admin via email<br>Contact the service desk to have sys admins paged for issues interfering with experiment data collection<br>Service desk phone number = 630-840-2345<br>Outside of working hours follow instructions to have the service desk person paged first</div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">21</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-22 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">1) Go to servicedesk@fnal.gov</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-22-figure-02.png" style="left:7.5%;top:13.165%;width:78.68%;height:80.0%;" alt="Figure from slide 22">

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">22</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-23 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">2) Click on ”Browse Services”</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-23-figure-02.png" style="left:7.5%;top:13.165%;width:78.68%;height:80.0%;" alt="Figure from slide 23">

<div class="abs diagram-box" style="left:80.179%;top:37.302%;width:14.375%;height:14.286%;font-size:22px;font-weight:400;color:#20252b;text-align:center;">2) Click on “Browse Services”</div>

<div class="abs" style="left:54.107%;top:48.413%;width:20.993%;height:26.667%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs diagram-box" style="left:33.843%;top:87.098%;width:38.183%;height:8.155%;font-size:24.0px;font-weight:400;color:#20252b;text-align:left;">Wait for the next page to load ….</div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">23</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-24 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Service Taxonomy</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-24-figure-02.png" style="left:7.5%;top:13.165%;width:78.973%;height:80.0%;" alt="Figure from slide 24">

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">24</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-25 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">3) Click on ”DAQ and Scientific Hardware”</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-25-figure-02.png" style="left:7.5%;top:13.146%;width:34.375%;height:79.232%;" alt="Figure from slide 25">

<div class="abs diagram-box" style="left:46.8%;top:35.714%;width:19.511%;height:14.286%;font-size:22px;font-weight:400;color:#20252b;text-align:center;">3) Click on ”DAQ and Scientific Hardware”</div>

<div class="abs" style="left:14.018%;top:54.762%;width:20.993%;height:7.143%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">25</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-26 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">4) Expand DAQ and Scientific Hardware</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-26-figure-02.png" style="left:7.5%;top:13.146%;width:78.453%;height:79.521%;" alt="Figure from slide 26">

<div class="abs" style="left:50.714%;top:30.317%;width:6.429%;height:6.984%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs diagram-box" style="left:57.32%;top:47.937%;width:21.607%;height:17.937%;font-size:22px;font-weight:400;color:#20252b;text-align:center;">4) Click on down arrow to Expand DAQ and Scientific Hardware</div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">26</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-27 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Expanded Data Acquisition (DAQ)</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-27-figure-02.png" style="left:7.5%;top:13.146%;width:78.652%;height:79.521%;" alt="Figure from slide 27">

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">27</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-28 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">5) Click on ”Online Computing Management”</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-28-figure-02.png" style="left:7.5%;top:13.146%;width:82.028%;height:47.171%;" alt="Figure from slide 28">

<div class="abs" style="left:31.875%;top:32.063%;width:22.5%;height:9.524%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs diagram-box" style="left:48.496%;top:64.2%;width:19.511%;height:14.286%;font-size:22px;font-weight:400;color:#20252b;text-align:center;">5) Click on ”Online Computing Management”</div>

<div class="abs diagram-box" style="left:29.955%;top:84.54%;width:38.183%;height:8.155%;font-size:24.0px;font-weight:400;color:#20252b;text-align:left;">Wait for the next page to load ….</div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">28</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-29 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Showing Online Computing Management Info</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-29-figure-02.png" style="left:7.5%;top:13.146%;width:78.371%;height:79.521%;" alt="Figure from slide 29">

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">29</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-30 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">6) Show Actions</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-30-figure-02.png" style="left:7.5%;top:13.146%;width:78.371%;height:79.521%;" alt="Figure from slide 30">

<div class="abs" style="left:70.714%;top:26.984%;width:5.861%;height:10.317%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs diagram-box" style="left:77.093%;top:52.906%;width:14.375%;height:30.159%;font-size:22px;font-weight:400;color:#20252b;text-align:center;">6) Click on left arrow to show online computing management actions</div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">30</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-31 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Online Computing Management Actions</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-31-figure-02.png" style="left:7.5%;top:11.655%;width:80.074%;height:81.03%;" alt="Figure from slide 31">

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">31</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-32 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">7) Open Ticket</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-32-figure-02.png" style="left:7.5%;top:13.146%;width:31.525%;height:79.521%;" alt="Figure from slide 32">

<div class="abs " style="left:50.0%;top:38.168%;width:22.768%;height:41.356%;font-size:22px;font-weight:400;color:#20252b;text-align:center;">7) “Request Service” to do something new<br><br>OR<br><br>7) “Report an issue” to repair something broken that was working</div>

<div class="abs" style="left:9.053%;top:45.238%;width:28.804%;height:11.27%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs" style="left:9.053%;top:63.317%;width:28.804%;height:11.27%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs diagram-box" style="left:33.843%;top:87.098%;width:38.183%;height:8.155%;font-size:24.0px;font-weight:400;color:#20252b;text-align:left;">Wait for the next page to load ….</div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">32</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-33 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Report an issue</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-33-figure-02.png" style="left:7.5%;top:13.146%;width:77.769%;height:79.521%;" alt="Figure from slide 33">

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">33</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-34 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Report an issue</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-34-figure-02.png" style="left:7.5%;top:13.146%;width:77.769%;height:79.521%;" alt="Figure from slide 34">

<div class="abs" style="left:46.385%;top:37.778%;width:36.115%;height:8.413%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs" style="left:8.885%;top:45.794%;width:37.5%;height:8.413%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs " style="left:47.769%;top:48.489%;width:47.877%;height:50.361%;font-size:16.0px;font-weight:400;color:#20252b;text-align:left;">Outage begin time – just click calendar<br>Virtual Org – Leave as “--none--” – list not updated<br>Short description<br>exp – computer name – issue<br>sbnd – sbnd-gateway03 – can’t ssh<br>Incident/Outage detail<br>Include any diagnostic information you have<br>DAQ crashed<br>Add users to watchlist<br>Click submit<br>Contact the service desk to have sys admins paged for issues interfering with experiment data collection<br>630-840-2345</div>

<div class="abs" style="left:8.885%;top:60.817%;width:73.615%;height:8.413%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs" style="left:8.885%;top:69.23%;width:73.615%;height:9.589%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">34</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-35 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Request Service</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-35-figure-02.png" style="left:7.5%;top:13.146%;width:78.061%;height:79.521%;" alt="Figure from slide 35">

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">35</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-36 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Request Service</div>

<img class="abs figure" src="./SLAM-and-You-assets/slide-36-figure-02.png" style="left:7.5%;top:13.146%;width:78.061%;height:79.521%;" alt="Figure from slide 36">

<div class="abs" style="left:46.385%;top:44.378%;width:37.5%;height:8.413%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs" style="left:9.094%;top:51.804%;width:73.615%;height:8.413%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs " style="left:46.098%;top:57.165%;width:47.877%;height:37.502%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Virtual Organization<br>Short description<br>exp – computer name – request<br>sbnd – add user to cluster<br>Incident/Outage detail<br>Add additional details<br>Add users to watchlist<br>Click Submit</div>

<div class="abs" style="left:9.063%;top:60.341%;width:73.615%;height:9.589%;border:1px solid #9aa7b2;background:#f4f8fc;"></div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">36</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-37 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Short Description Examples</div>

<div class="abs " style="left:7.5%;top:13.165%;width:81.975%;height:79.521%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Issues<br>sbnd – sbnd-gateway03 – can’t ssh<br>sbnd – sbnd-tpc04 – does not boot<br>Requests<br>icarus – add root user to icarus online cluster<br>sbnd – add user account to sbnd online cluster<br>dune – install 999999 as dune-fd-gw01<br>iceberg – install 999999 as nltf-gw01</div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">37</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-38 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Detail Examples</div>

<div class="abs " style="left:7.5%;top:13.165%;width:81.975%;height:79.521%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Include as much detail as possible to describe the situation<br>Issues - examples<br>Experiment DAQ does not run<br>No user connections work.  But able to login as root<br>Requests<br>Configure systemA just like systemB<br>Add root users – list names and kerberos principals</div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">38</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>

---

<!-- _class: slide-39 -->

<div class="abs " style="left:7.5%;top:5.333%;width:81.975%;height:6.321%;font-size:22px;font-weight:700;color:#004c97;text-align:left;">Virtual Organizations</div>

<div class="abs " style="left:7.5%;top:13.165%;width:81.975%;height:79.521%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">If you must enter an organization just use ”Neutrino Division”<br>Way down on the list<br>List of organizations is outdated<br>Searches for experiments does not work anyway<br>List of experiments<br>E-1052: ICARUS<br>E-1071: DUNE (Deep Underground Neutrino Experiment)<br>MATF<br>DUNE FD Slow Controls<br>T-1053: SBND (Short Baseline Neutrino Detect)<br>T-1396: EMPHATIC<br>ArCS – no listing</div>

<div class="abs " style="left:9.541%;top:92.685%;width:37.259%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">Linux Sys Admin Tickets - SBN-doc-45586</div>

<div class="abs " style="left:97.031%;top:92.685%;width:2.944%;height:5.324%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">39</div>

<div class="abs " style="left:3.0%;top:92.704%;width:5.539%;height:5.333%;font-size:22px;font-weight:400;color:#20252b;text-align:left;">10Feb26</div>
