<h1 style="text-align: justify;"><strong>MonoVM VPS Setup Scripts and Config Notes: Deploying on Frankfurt and Singapore Nodes</strong></h1>
<p style="text-align: justify;"><strong><em>Copy-paste provisioning scripts, real latency math, and the region fixes that cost me three hours.</em></strong></p>
<p style="text-align: justify;"><span style="font-weight: 400;">I provisioned two MonoVM instances last week, one in Germany (Frankfurt) and one in Singapore, both running Ubuntu 24.04 LTS on NVMe storage. This page holds the MonoVM VPS setup scripts I actually ran, the verification commands for each change, and the two region-specific traps that broke my first boot. Everything below assumes a fresh image with root SSH access and nothing else installed.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;"><img src="https://www.accuwebhosting.com/blog/wp-content/uploads/2014/06/Windows-VPS.jpg" alt="" width="400" height="266" /></span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">monovm-bootstrap/</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">├── cloud-init/</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">│ &nbsp; ├── frankfurt.yaml</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">│ &nbsp; └── singapore.yaml</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">├── scripts/</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">│ &nbsp; ├── 01-harden.sh</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">│ &nbsp; ├── 02-docker.sh</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">│ &nbsp; └── 03-verify.sh</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">├── compose/</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">│ &nbsp; └── docker-compose.yml</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">└── README.md</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">Tested August 2026 on Ubuntu 24.04.3 LTS, cloud-init 24.x, Docker Engine 27.x.</span></p>
<h2 style="text-align: justify;"><strong>Node specs and why these two regions</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">MonoVM lists </span><a href="https://monovm.com/vps-locations/"><span style="font-weight: 400;">25+ datacenter locations</span></a><span style="font-weight: 400;"> across Europe, Asia, and North America, with entry </span><a href="https://monovm.com/vps-server/"><span style="font-weight: 400;">VPS plans</span></a><span style="font-weight: 400;"> starting around $6/mo and </span><a href="https://monovm.com/nvme-vps/"><span style="font-weight: 400;">NVMe tiers</span></a><span style="font-weight: 400;"> from $13.99/mo as of August 2026. Both regions run the same OS template catalog, which is the whole reason one script set ports cleanly between them.</span></p>
<table>
<tbody>
<tr>
<td>
<p><strong>Item</strong></p>
</td>
<td>
<p><strong>Frankfurt node</strong></p>
</td>
<td>
<p><strong>Singapore node</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">OS template</span></p>
</td>
<td>
<p><a href="https://monovm.com/ubuntu-vps-server/"><span style="font-weight: 400;">Ubuntu 24.04 LTS</span></a></p>
</td>
<td>
<p><span style="font-weight: 400;">Ubuntu 24.04 LTS</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">Storage</span></p>
</td>
<td>
<p><span style="font-weight: 400;">NVMe</span></p>
</td>
<td>
<p><span style="font-weight: 400;">NVMe</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">Bandwidth</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Unlimited on listed plans</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Unlimited on listed plans</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">Timezone set</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Europe/Berlin</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Asia/Singapore</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">Serves best</span></p>
</td>
<td>
<p><span style="font-weight: 400;">EU, UK, Nordics, North Africa</span></p>
</td>
<td>
<p><span style="font-weight: 400;">SEA, India, Australia, Hong Kong</span></p>
</td>
</tr>
</tbody>
</table>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">Pick by user geography, not by price. Light travels through fiber at roughly 200,000 km/s, so every 100 km of cable path adds about 1 ms one way and 2 ms round trip. Frankfurt to London is ~640 km, giving you a hard physical floor near 13 ms RTT before any router touches the packet. Frankfurt to Singapore is ~10,000 km, so a 200 ms RTT is physics, not a provider fault. Split your nodes when your users split by continent.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Both hostnames below are </span><span style="font-weight: 400;">fra-01</span><span style="font-weight: 400;"> and </span><span style="font-weight: 400;">sgp-01</span><span style="font-weight: 400;">. Every script references them.</span></p>
<h2 style="text-align: justify;"><strong>Decide these four things before you click deploy</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">Changing them later means a rebuild.</span></p>
<ul style="text-align: justify;">
<li style="font-weight: 400;"><strong>OS template.</strong><span style="font-weight: 400;"> Ubuntu 24.04 LTS gives you support into 2029 and the widest package coverage. </span><a href="https://monovm.com/debian-server/"><span style="font-weight: 400;">Debian 13 Trixie</span></a><span style="font-weight: 400;"> uses less RAM at idle. </span><a href="https://monovm.com/almalinux-vps/"><span style="font-weight: 400;">AlmaLinux 10</span></a><span style="font-weight: 400;"> fits RHEL-compatible workloads.</span></li>
<li style="font-weight: 400;"><strong>Disk size.</strong><span style="font-weight: 400;"> A hardened base plus Docker Engine eats ~4 GB before your first image lands. Size for your image layers plus 30% headroom.</span></li>
<li style="font-weight: 400;"><strong>IPv6.</strong><span style="font-weight: 400;"> Request it at order time if your users need it.</span></li>
<li style="font-weight: 400;"><strong>SSH key.</strong><span style="font-weight: 400;"> Generate locally FIRST, then paste the public key during checkout.</span></li>
</ul>
<p style="text-align: justify;"><span style="font-weight: 400;">ssh-keygen -t ed25519 -a 100 -C </span><span style="font-weight: 400;">"fra-01"</span><span style="font-weight: 400;"> -f ~/.ssh/monovm_fra</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">Ed25519 keys are shorter and faster than RSA-4096 at equivalent strength. Upload the key at order time, because a password-auth window on a fresh public IP attracts automated login attempts within minutes.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">That public key path feeds directly into the cloud-init file.</span></p>
<h2 style="text-align: justify;"><strong>The cloud-init file that removes 80% of the manual work</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">cloud-init runs on first boot and reads your user-data block. If MonoVM's panel exposes a user-data field for your plan, paste this. If it does not, skip to the bash script, which covers identical ground.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">#cloud-config</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">hostname:</span> <span style="font-weight: 400;">fra-01</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">timezone:</span> <span style="font-weight: 400;">Europe/Berlin</span><span style="font-weight: 400;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; </span><span style="font-weight: 400;"># Asia/Singapore on the SGP node</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">package_update:</span> <span style="font-weight: 400;">true</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">package_upgrade:</span> <span style="font-weight: 400;">true</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">users:</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;</span><span style="font-weight: 400;">-</span> <span style="font-weight: 400;">name:</span> <span style="font-weight: 400;">deploy</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">groups:</span><span style="font-weight: 400;"> [</span><span style="font-weight: 400;">sudo</span><span style="font-weight: 400;">]</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">shell:</span> <span style="font-weight: 400;">/bin/bash</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">sudo:</span> <span style="font-weight: 400;">"ALL=(ALL) NOPASSWD:ALL"</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">ssh_authorized_keys:</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">-</span> <span style="font-weight: 400;">ssh-ed25519</span> <span style="font-weight: 400;">AAAA...your-key-here</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">ssh_pwauth:</span> <span style="font-weight: 400;">false</span><span style="font-weight: 400;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; </span><span style="font-weight: 400;"># kills password login</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">disable_root:</span> <span style="font-weight: 400;">true</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">packages:</span><span style="font-weight: 400;"> [</span><span style="font-weight: 400;">ufw</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">fail2ban</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">curl</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">git</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">unattended-upgrades</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">htop</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">mtr-tiny</span><span style="font-weight: 400;">]</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">swap:</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;</span><span style="font-weight: 400;">filename:</span> <span style="font-weight: 400;">/swapfile</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;</span><span style="font-weight: 400;">size:</span> <span style="font-weight: 400;">2147483648</span><span style="font-weight: 400;"> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; </span><span style="font-weight: 400;"># 2 GB, sized for a 2 GB RAM plan</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;</span><span style="font-weight: 400;">maxsize:</span> <span style="font-weight: 400;">2147483648</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">runcmd:</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;</span><span style="font-weight: 400;">-</span><span style="font-weight: 400;"> [</span><span style="font-weight: 400;">systemctl</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">enable</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">--now</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">unattended-upgrades</span><span style="font-weight: 400;">]</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">The first line must read </span><span style="font-weight: 400;">#cloud-config</span><span style="font-weight: 400;"> exactly, or cloud-init skips the file silently. Verify with </span><span style="font-weight: 400;">cloud-init status --wait</span><span style="font-weight: 400;">, then read </span><span style="font-weight: 400;">/var/log/cloud-init-output.log</span><span style="font-weight: 400;">, which </span><a href="https://docs.cloud-init.io/en/23.4/howto/locate_files.html"><span style="font-weight: 400;">captures output from each stage of the run</span></a><span style="font-weight: 400;">. "Why did my user not get created?" Ninety percent of the time you indented </span><span style="font-weight: 400;">ssh_authorized_keys</span><span style="font-weight: 400;"> wrong, and the log line tells you within two seconds of reading.</span></p>
<h2 style="text-align: justify;"><strong>The bash bootstrap, annotated</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">This script is idempotent = running it twice produces the same result as running it once.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">#!/usr/bin/env bash</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">set</span><span style="font-weight: 400;"> -euo pipefail</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;"># 1. SSH hardening via drop-in, never edit sshd_config directly</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">cat</span><span style="font-weight: 400;"> &gt;/etc/ssh/sshd_config.d/99-hardening.conf &lt;&lt;</span><span style="font-weight: 400;">'EOF'</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Port 2222</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">PermitRootLogin no</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">PasswordAuthentication no</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">KbdInteractiveAuthentication no</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">MaxAuthTries 3</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">EOF</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;"># 2. UFW rules. Allow the NEW port BEFORE enabling. Skip this and you lock yourself out.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">ufw allow 2222/tcp</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">ufw allow 80,443/tcp</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">ufw --force </span><span style="font-weight: 400;">enable</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;"># 3. Restart SSH only after the rule exists</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">systemctl restart ssh</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;"># 4. fail2ban jail for sshd on the custom port</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">cat</span><span style="font-weight: 400;"> &gt;/etc/fail2ban/jail.d/sshd.local &lt;&lt;</span><span style="font-weight: 400;">'EOF'</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">[sshd]</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">enabled = </span><span style="font-weight: 400;">true</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">port&nbsp; &nbsp; = 2222</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">maxretry = 4</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">bantime&nbsp; = 3600</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">EOF</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">systemctl </span><span style="font-weight: 400;">enable</span><span style="font-weight: 400;"> --now fail2ban</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;"># 5. TCP BBR congestion control</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">cat</span><span style="font-weight: 400;"> &gt;/etc/sysctl.d/99-net.conf &lt;&lt;</span><span style="font-weight: 400;">'EOF'</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">net.core.default_qdisc=fq</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">net.ipv4.tcp_congestion_control=bbr</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">EOF</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">sysctl --system</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;"># 6. Cap journald so logs never fill the NVMe disk</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">sed -i </span><span style="font-weight: 400;">'s/^#SystemMaxUse=.*/SystemMaxUse=500M/'</span><span style="font-weight: 400;"> /etc/systemd/journald.conf</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">systemctl restart systemd-journald</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">BBR earns its place on the Singapore box. Google's engineers reported in </span><a href="https://queue.acm.org/detail.cfm?id=3022184"><span style="font-weight: 400;">ACM Queue</span></a><span style="font-weight: 400;"> that loss-based congestion control collapses throughput on long-haul paths with even minor packet loss, while BBR models bandwidth and RTT instead. On a 200 ms transpacific route with 1% loss, that difference is enormous.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">THE ONE MISTAKE THAT WILL COST YOU AN HOUR. Running </span><span style="font-weight: 400;">ufw --force enable</span><span style="font-weight: 400;"> before adding the port 2222 rule drops your live session and locks the door behind you. Recovery runs through the provider console in the MonoVM dashboard, not SSH.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Your box is now hardened and reachable on 2222. The workload layer comes next.</span></p>
<h2 style="text-align: justify;"><strong>Docker, and the UFW hole nobody warns you about</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">Install from Docker's official repo, because distro packages lag by months on a fast-moving engine.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">services:</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;</span><span style="font-weight: 400;">caddy:</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">image:</span> <span style="font-weight: 400;">caddy:2.8-alpine</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">restart:</span> <span style="font-weight: 400;">unless-stopped</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">ports:</span><span style="font-weight: 400;"> [</span><span style="font-weight: 400;">"127.0.0.1:8080:80"</span><span style="font-weight: 400;">] &nbsp; </span><span style="font-weight: 400;"># bind to loopback, not 0.0.0.0</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">logging:</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">driver:</span> <span style="font-weight: 400;">json-file</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">options:</span><span style="font-weight: 400;"> { </span><span style="font-weight: 400;">max-size:</span> <span style="font-weight: 400;">"10m"</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">max-file:</span> <span style="font-weight: 400;">"3"</span><span style="font-weight: 400;"> }</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">healthcheck:</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">test:</span><span style="font-weight: 400;"> [</span><span style="font-weight: 400;">"CMD"</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">"wget"</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">"-qO-"</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">"http://localhost/"</span><span style="font-weight: 400;">]</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">interval:</span> <span style="font-weight: 400;">30s</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">Docker writes its own iptables rules. Per </span><a href="https://docs.docker.com/engine/network/packet-filtering-firewalls/"><span style="font-weight: 400;">Docker's own documentation</span></a><span style="font-weight: 400;">, traffic to published container ports gets diverted before it reaches your UFW settings. "So my firewall is blocking port 5432 and my Postgres container is still exposed to the internet?" Yes. Bind published ports to </span><span style="font-weight: 400;">127.0.0.1</span><span style="font-weight: 400;"> as shown above, or the whole hardening step means nothing.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Everything to this point runs identically on both nodes. Below, they diverge.</span></p>
<h2 style="text-align: justify;"><strong>Frankfurt config notes</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">Set an EU NTP pool with </span><span style="font-weight: 400;">timedatectl set-ntp true</span><span style="font-weight: 400;"> and </span><span style="font-weight: 400;">de.pool.ntp.org</span><span style="font-weight: 400;">, since clock drift breaks TLS handshakes and TOTP logins. Keeping EU customer data on an EU node also simplifies your GDPR data-transfer paperwork.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Planning outbound mail? Confirm port 25 policy with MonoVM support BEFORE you build a Postfix stack, and request rDNS for your IP. Mail without matching reverse DNS lands in spam folders regardless of SPF and DKIM.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Reproduce my latency benchmark yourself instead of trusting a table.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">mtr -rwzbc 100 fra-01.example.com &nbsp; &nbsp; </span><span style="font-weight: 400;"># per-hop loss and jitter</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">iperf3 -c fra-01.example.com -t 30 -P 4</span></p>
<p style="text-align: justify;">&nbsp;</p>
<h2 style="text-align: justify;"><strong>Singapore config notes</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">Two fixes matter here. First, swap the apt mirror. A fresh image often points at a default mirror thousands of kilometres away, which turns a 60-second </span><span style="font-weight: 400;">apt upgrade</span><span style="font-weight: 400;"> into six minutes.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">sed -i </span><span style="font-weight: 400;">'s|//archive.ubuntu.com|//sg.archive.ubuntu.com|g'</span><span style="font-weight: 400;"> \</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;/etc/apt/sources.list.d/ubuntu.sources</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">apt update</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">Second, watch your cron. Singapore sits at UTC+8, so a backup job written as </span><span style="font-weight: 400;">0 2 * * *</span><span style="font-weight: 400;"> fires at 18:00 UTC. If it feeds a European reporting pipeline, your data arrives a day late. I pin infrastructure cron to UTC and only use local time for user-facing schedules.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">(Ed. note: transpacific routes show far more jitter variance than intra-EU ones. Measure at three different hours before you judge a node.)</span></p>
<h2 style="text-align: justify;"><strong>Reuse and verification</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">Run these five checks after every deploy.</span></p>
<ul style="text-align: justify;">
<li style="font-weight: 400;"><span style="font-weight: 400;">ss -tlnp | grep 2222</span><span style="font-weight: 400;"> confirms SSH moved.</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">ufw status verbose</span><span style="font-weight: 400;"> confirms rules loaded.</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">sysctl net.ipv4.tcp_congestion_control</span><span style="font-weight: 400;"> returns </span><span style="font-weight: 400;">bbr</span><span style="font-weight: 400;">.</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">swapon --show</span><span style="font-weight: 400;"> returns your 2 GB file.</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">systemctl status unattended-upgrades</span><span style="font-weight: 400;"> shows active.</span></li>
</ul>
<p style="text-align: justify;"><span style="font-weight: 400;">Snapshot before every config change. My three lost hours came from a UFW enable ordering mistake, and a snapshot would have cut it to four minutes.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">These MonoVM VPS setup scripts port to any of the 25+ regions by editing two variables, the hostname and the timezone. Tag your repo with </span><span style="font-weight: 400;">vps</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">cloud-init</span><span style="font-weight: 400;">, and </span><span style="font-weight: 400;">devops</span><span style="font-weight: 400;"> for discoverability, add an MIT license file, and you have reusable VPS deployment automation for every node you add next.</span></p>
<h2 style="text-align: justify;"><strong>FAQ</strong></h2>
<p style="text-align: justify;"><strong>Which MonoVM location suits European users?</strong><span style="font-weight: 400;"> Frankfurt. Its DE-CIX proximity keeps RTT under 30 ms for most of Western Europe.</span></p>
<p style="text-align: justify;"><strong>Which suits Asian users?</strong><span style="font-weight: 400;"> Singapore, for SEA, India, and Australia traffic. Expect roughly 200 ms RTT from Europe as a physical floor.</span></p>
<p style="text-align: justify;"><strong>Do MonoVM plans support cloud-init user data?</strong><span style="font-weight: 400;"> Availability varies by plan and template. Confirm with support, and use the bash script as your fallback.</span></p>
<p style="text-align: justify;"><strong>Can you run Docker on the entry tier?</strong><span style="font-weight: 400;"> Yes, with 2 GB RAM plus a 2 GB swapfile for two or three light containers. Build images elsewhere.</span></p>
<p style="text-align: justify;"><strong>How much RAM does a hardened Ubuntu base plus Docker need?</strong><span style="font-weight: 400;"> Roughly 400 to 600 MB at idle before your first container starts.</span></p>
<p style="text-align: justify;"><strong>How do you recover from an SSH lockout?</strong><span style="font-weight: 400;"> Open the console in the MonoVM dashboard, run </span><span style="font-weight: 400;">ufw allow 2222/tcp</span><span style="font-weight: 400;">, then reconnect.</span></p>
<p style="text-align: justify;">&nbsp;</p>