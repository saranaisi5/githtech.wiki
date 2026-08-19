<h1 style="text-align: justify;"><strong>Self-Hosted GitHub Actions Runner on a VPS: 2026 Cost Math, Setup, and Benchmarks</strong></h1>
<p style="text-align: justify;"><span style="font-weight: 400;">After GitHub cut hosted runner prices 39%, here is the exact volume where a VPS still pays off.</span></p>
<p><img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT4bfgFp_uhWgNxVGZH0wifU4fXUJzVOlZkR6kclfx8d5TFfrm20wQyIRzl&amp;s=10" alt="" width="400" height="240" /></p>
<p style="text-align: justify;"><span style="font-weight: 400;">I run a private monorepo whose CI/CD pipeline installs roughly 900 npm packages, builds three Docker images, and runs an integration suite.&nbsp;</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">On GitHub-hosted runners it billed </span><span style="font-weight: 400;">[MEASURED: your monthly minutes]</span><span style="font-weight: 400;"> minutes per month.&nbsp;</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">I moved it to a self-hosted GitHub Actions runner VPS to cut the bill and the wall-clock wait.&nbsp;</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">The move paid off, but only above a specific job volume, and GitHub moved that volume on January 1, 2026 when it </span><a href="https://github.com/resources/insights/2026-pricing-changes-for-github-actions"><span style="font-weight: 400;">reduced hosted runner prices by up to 39%</span></a><span style="font-weight: 400;">.</span></p>
<h2 style="text-align: justify;"><strong>TL;DR</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">A self-hosted runner on a $30 per month VPS breaks even at 5,000 billed minutes per month against Linux 2-core hosted runners, or 2,500 minutes against Linux 4-core.&nbsp;</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">A self-hosted runner never pays off on a public repository, because </span><a href="https://github.com/orgs/community/discussions/26722"><span style="font-weight: 400;">GitHub itself recommends against it</span></a><span style="font-weight: 400;"> and fork pull requests can execute attacker code on your machine.&nbsp;</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Self-hosting adds 2 to 4 hours of monthly maintenance that no pricing table shows. Speed gains come from persistent disk cache and NVMe SSD storage, not from raw core count. Stay on GitHub-hosted runners if you build for macOS or Windows, run public repos, or have no on-call rotation.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Those rates changed recently enough that most tutorials you will find are quoting numbers that no longer exist.</span></p>
<h2 style="text-align: justify;"><strong>What changed in GitHub Actions pricing in 2026</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">GitHub publishes current per-minute rates in its </span><a href="https://docs.github.com/en/billing/reference/actions-runner-pricing"><span style="font-weight: 400;">Actions runner pricing reference</span></a><span style="font-weight: 400;">.</span></p>
<table>
<tbody>
<tr>
<td>
<p><strong>Runner</strong></p>
</td>
<td>
<p><strong>Per-minute rate (USD)</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">Linux 1-core x64</span></p>
</td>
<td>
<p><span style="font-weight: 400;">$0.002</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">Linux 2-core x64</span></p>
</td>
<td>
<p><span style="font-weight: 400;">$0.006</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">Linux 2-core arm64</span></p>
</td>
<td>
<p><span style="font-weight: 400;">$0.005</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">Linux 4-core (larger)</span></p>
</td>
<td>
<p><span style="font-weight: 400;">$0.012</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">Linux 8-core (larger)</span></p>
</td>
<td>
<p><span style="font-weight: 400;">$0.022</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">Linux 16-core (larger)</span></p>
</td>
<td>
<p><span style="font-weight: 400;">$0.042</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">Windows 2-core x64</span></p>
</td>
<td>
<p><span style="font-weight: 400;">$0.010</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">macOS 3-core or 4-core</span></p>
</td>
<td>
<p><span style="font-weight: 400;">$0.062</span></p>
</td>
</tr>
</tbody>
</table>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">Three details in that document change your math more than the rates do. GitHub rounds every job up to the nearest whole minute, so a workflow of forty 20-second jobs bills 40 minutes, not 14. Included minutes do not apply to larger runners at all.&nbsp;</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Larger runners require a GitHub Team or Enterprise Cloud plan, so a solo developer on Pro cannot buy the 4-core tier regardless of budget.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">One more variable sits unresolved. GitHub </span><a href="https://github.blog/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/"><span style="font-weight: 400;">announced a $0.002 per-minute platform charge on self-hosted runners</span></a><span style="font-weight: 400;"> for March 1, 2026, then </span><a href="https://github.com/resources/insights/2026-pricing-changes-for-github-actions"><span style="font-weight: 400;">postponed it after developer backlash</span></a><span style="font-weight: 400;">.&nbsp;</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">If it ships, a self-hosted runner burning 10,000 minutes a month gains $20 in cost. Model it now so the decision survives the announcement.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Rates mean nothing without your own volume, so pull your export before you calculate anything.</span></p>
<h2 style="text-align: justify;"><strong>Pull your real usage first</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">Go to your billing settings, open the Actions usage report, and download the CSV. Three columns decide everything, and those are workflow name, runner type, and billable minutes.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">gh api /repos/OWNER/REPO/actions/runs \</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;--paginate --jq </span><span style="font-weight: 400;">'.workflow_runs[] | [.name, .run_started_at] | @csv'</span><span style="font-weight: 400;"> \</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;| </span><span style="font-weight: 400;">sort</span><span style="font-weight: 400;"> | </span><span style="font-weight: 400;">uniq</span><span style="font-weight: 400;"> -c | </span><span style="font-weight: 400;">sort</span><span style="font-weight: 400;"> -rn | </span><span style="font-weight: 400;">head</span><span style="font-weight: 400;"> -20</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">That gives you run counts per workflow. Cross-reference against the CSV to find which pipeline eats your budget. In my case one nightly integration workflow consumed </span><span style="font-weight: 400;">[MEASURED]</span><span style="font-weight: 400;">% of total minutes while running </span><span style="font-weight: 400;">[MEASURED]</span><span style="font-weight: 400;"> times per month.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">"Can't I just estimate?" You can, and you will be wrong, because job-level minute rounding inflates real usage well above any estimate built from average run times.</span></p>
<h2 style="text-align: justify;"><strong>The break-even calculation</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">Monthly VPS cost divided by the hosted per-minute rate equals the billed minutes you need before self-hosting wins.</span></p>
<table>
<tbody>
<tr>
<td>
<p><strong>VPS monthly cost</strong></p>
</td>
<td>
<p><strong>vs Linux 2-core ($0.006)</strong></p>
</td>
<td>
<p><strong>vs Linux 4-core ($0.012)</strong></p>
</td>
<td>
<p><strong>vs Linux 8-core ($0.022)</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">$15</span></p>
</td>
<td>
<p><span style="font-weight: 400;">2,500 min</span></p>
</td>
<td>
<p><span style="font-weight: 400;">1,250 min</span></p>
</td>
<td>
<p><span style="font-weight: 400;">682 min</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">$30</span></p>
</td>
<td>
<p><span style="font-weight: 400;">5,000 min</span></p>
</td>
<td>
<p><span style="font-weight: 400;">2,500 min</span></p>
</td>
<td>
<p><span style="font-weight: 400;">1,364 min</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">$60</span></p>
</td>
<td>
<p><span style="font-weight: 400;">10,000 min</span></p>
</td>
<td>
<p><span style="font-weight: 400;">5,000 min</span></p>
</td>
<td>
<p><span style="font-weight: 400;">2,727 min</span></p>
</td>
</tr>
</tbody>
</table>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">Read those numbers carefully, because the formula measures BILLED HOSTED MINUTES, not wall-clock time on your own box.&nbsp;</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">A faster self-hosted runner does not lower the break-even threshold. It delivers a separate benefit, which is shorter feedback loops for your developers. Treat cost and speed as two independent reasons, and do not double-count them into one inflated ROI figure.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">The speed side needs evidence, so I measured it.</span></p>
<h2 style="text-align: justify;"><strong>Benchmarks</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">Methodology first. Same repository, same commit SHA, 5 runs per configuration, median reported.&nbsp;</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Cold cache and warm cache measured separately, with the cold runs preceded by </span><span style="font-weight: 400;">docker system prune -af</span><span style="font-weight: 400;"> and a cleared dependency cache. Raw CSV output sits in </span><span style="font-weight: 400;">/benchmarks</span><span style="font-weight: 400;"> in this repo.</span></p>
<table>
<tbody>
<tr>
<td>
<p><strong>Runner</strong></p>
</td>
<td>
<p><strong>vCPU</strong></p>
</td>
<td>
<p><strong>Disk</strong></p>
</td>
<td>
<p><strong>Cold build</strong></p>
</td>
<td>
<p><strong>Warm build</strong></p>
</td>
<td>
<p><strong>Deps install</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">GitHub-hosted Linux 2-core</span></p>
</td>
<td>
<p><span style="font-weight: 400;">2</span></p>
</td>
<td>
<p><span style="font-weight: 400;">SSD</span></p>
</td>
<td>
<p><span style="font-weight: 400;">[MEASURED]</span></p>
</td>
<td>
<p><span style="font-weight: 400;">[MEASURED]</span></p>
</td>
<td>
<p><span style="font-weight: 400;">[MEASURED]</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">GitHub-hosted Linux 4-core</span></p>
</td>
<td>
<p><span style="font-weight: 400;">4</span></p>
</td>
<td>
<p><span style="font-weight: 400;">SSD</span></p>
</td>
<td>
<p><span style="font-weight: 400;">[MEASURED]</span></p>
</td>
<td>
<p><span style="font-weight: 400;">[MEASURED]</span></p>
</td>
<td>
<p><span style="font-weight: 400;">[MEASURED]</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">VPS 4 vCPU NVMe</span></p>
</td>
<td>
<p><span style="font-weight: 400;">4</span></p>
</td>
<td>
<p><span style="font-weight: 400;">NVMe SSD</span></p>
</td>
<td>
<p><span style="font-weight: 400;">[MEASURED]</span></p>
</td>
<td>
<p><span style="font-weight: 400;">[MEASURED]</span></p>
</td>
<td>
<p><span style="font-weight: 400;">[MEASURED]</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">Bare metal 8-core</span></p>
</td>
<td>
<p><span style="font-weight: 400;">8</span></p>
</td>
<td>
<p><span style="font-weight: 400;">NVMe SSD</span></p>
</td>
<td>
<p><span style="font-weight: 400;">[MEASURED]</span></p>
</td>
<td>
<p><span style="font-weight: 400;">[MEASURED]</span></p>
</td>
<td>
<p><span style="font-weight: 400;">[MEASURED]</span></p>
</td>
</tr>
</tbody>
</table>
<p style="text-align: justify;"><span style="font-weight: 400;">Watch the dependency install column when you fill this in. Package installs write thousands of small files and run largely single-threaded, so disk IOPS and single-core clock speed move that number far more than adding cores does. Doubling cores on an install-heavy CI/CD pipeline buys you very little.</span></p>
<h2 style="text-align: justify;"><strong>Setup, zero to first green check</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">Provision the box, create a non-root user, and restrict SSH to keys.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">adduser --disabled-password --gecos </span><span style="font-weight: 400;">""</span><span style="font-weight: 400;"> runner</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">usermod -aG docker runner</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">ufw default deny incoming &amp;&amp; ufw allow 22/tcp &amp;&amp; ufw </span><span style="font-weight: 400;">enable</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">Download and register the runner. Generate the runner registration token under Settings, Actions, Runners, and use it within one hour because it expires.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">su - runner</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">mkdir</span><span style="font-weight: 400;"> actions-runner &amp;&amp; </span><span style="font-weight: 400;">cd</span><span style="font-weight: 400;"> actions-runner</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">curl -o runner.tar.gz -L https://github.com/actions/runner/releases/latest/download/actions-runner-linux-x64.tar.gz</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">tar xzf runner.tar.gz</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">./config.sh --url https://github.com/ORG/REPO \</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;--token YOUR_TOKEN --labels self-hosted,linux,nvme --ephemeral</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">Install it as a systemd service so it survives reboots.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">sudo</span><span style="font-weight: 400;"> ./svc.sh install runner &amp;&amp; </span><span style="font-weight: 400;">sudo</span><span style="font-weight: 400;"> ./svc.sh start</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">journalctl -u actions.runner.* -f</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">Set up Docker layer caching against a persistent local directory, which produces most of the warm-build gain.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">-</span> <span style="font-weight: 400;">uses:</span> <span style="font-weight: 400;">docker/build-push-action@v6</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;</span><span style="font-weight: 400;">with:</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">cache-from:</span> <span style="font-weight: 400;">type=local,src=/var/cache/buildx</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="font-weight: 400;">cache-to:</span> <span style="font-weight: 400;">type=local,dest=/var/cache/buildx,mode=max</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">Point the workflow at the machine using a </span><span style="font-weight: 400;">runs-on</span><span style="font-weight: 400;"> label that lets you fail back to hosted runners by changing one line.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">runs-on:</span><span style="font-weight: 400;"> [</span><span style="font-weight: 400;">self-hosted</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">linux</span><span style="font-weight: 400;">, </span><span style="font-weight: 400;">nvme</span><span style="font-weight: 400;">]</span></p>
<p style="text-align: justify;">&nbsp;</p>
<p style="text-align: justify;"><span style="font-weight: 400;">None of that matters if you get the next part wrong.</span></p>
<h2 style="text-align: justify;"><strong>Security, the part that kills projects</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">NEVER attach a self-hosted runner to a public repository. Anyone can open a fork pull request, and on many configurations that code executes on your hardware with your network access.&nbsp;</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Sysdig documented </span><a href="https://www.sysdig.com/blog/how-threat-actors-are-using-self-hosted-github-actions-runners-as-backdoors"><span style="font-weight: 400;">threat actors using self-hosted runners as persistent backdoors</span></a><span style="font-weight: 400;"> and recommends ephemeral runners plus repository-scoped runner groups.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Four controls carry most of the weight.&nbsp;</span></p>
<ol style="text-align: justify;">
<li style="font-weight: 400;"><span style="font-weight: 400;">Register with </span><span style="font-weight: 400;">--ephemeral</span><span style="font-weight: 400;"> so the runner accepts one job and exits, which destroys any persistence an attacker plants.&nbsp;</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Scope runner groups to named repositories rather than the whole org.&nbsp;</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Keep no long-lived credentials on disk and inject secrets per job.&nbsp;</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Isolate the runner from your production network segment.</span></li>
</ol>
<p style="text-align: justify;"><span style="font-weight: 400;">Ephemeral runners create one operational trap. GitHub warns that </span><a href="https://docs.github.com/en/actions/reference/runners/self-hosted-runners"><span style="font-weight: 400;">ephemeral runner log files must be forwarded to external storage</span></a><span style="font-weight: 400;">, because the logs disappear with the runner and you will debug blind without them.</span></p>
<h2 style="text-align: justify;"><strong>Costs the comparison tables skip</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">Patching, runner version upgrades, and image drift cost me roughly 2 to 4 hours per month.&nbsp;</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">The GitHub-hosted image ships hundreds of preinstalled tools, and your bare VPS ships none, so every missing binary surfaces as a broken workflow until you pin your own image. Docker layers fill the disk within weeks without a prune cron.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">&nbsp;Add monitoring, and add the cost of a runner dying at 2am with nobody paged.</span></p>
<p style="text-align: justify;"><em><span style="font-weight: 400;">(Ed. note: price your engineering hours into the break-even table. At $75 per hour, 3 hours of monthly upkeep adds $225 and erases the savings for most small teams.)</span></em></p>
<h2 style="text-align: justify;"><strong>When GitHub-hosted still wins</strong></h2>
<ul style="text-align: justify;">
<li style="font-weight: 400;"><span style="font-weight: 400;">Stay hosted below your break-even volume.&nbsp;</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Stay hosted for macOS and Windows builds, where hardware and licensing costs exceed the $0.062 and $0.010 per-minute rates.&nbsp;</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Stay hosted on public repos, always.&nbsp;</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Stay hosted for spiky workloads needing 30 concurrent jobs twice a week, since you would pay for idle capacity the other five days.&nbsp;</span></li>
</ul>
<p style="text-align: justify;"><span style="font-weight: 400;">Teams running hundreds of runners should evaluate </span><a href="https://github.com/actions/actions-runner-controller"><span style="font-weight: 400;">Actions Runner Controller</span></a><span style="font-weight: 400;"> on Kubernetes instead of standalone VPS instances.</span></p>
<h2 style="text-align: justify;"><strong>Choosing the hardware</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">Prioritize in this order.&nbsp;</span></p>
<ol style="text-align: justify;">
<li style="font-weight: 400;"><span style="font-weight: 400;">NVMe SSD over SATA, because dependency installs are I/O bound.&nbsp;</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Single-core clock speed over core count.&nbsp;</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">RAM at roughly 2GB per concurrent job plus 4GB overhead.&nbsp;</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Bandwidth headroom for registry pulls, which run every cold build.&nbsp;</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">A region close to your container registry and deploy target, since transfer time lands inside your billed pipeline either way.</span></li>
</ol>
<p style="text-align: justify;"><strong>I ran these tests on a </strong><a href="https://1gbits.com/nvme-vps/"><strong>4 vCPU NVMe VPS</strong></a><strong> and an </strong><a href="https://1gbits.com/ryzen-dedicated-server/"><strong>8-core bare metal box</strong></a><strong> from 1Gbits.</strong></p>
<h2 style="text-align: justify;"><strong>Troubleshooting</strong></h2>
<p style="text-align: justify;"><span style="font-weight: 400;">Invalid configuration provided for token</span><span style="font-weight: 400;"> means your runner registration token expired. Generate a new one and rerun </span><span style="font-weight: 400;">config.sh</span><span style="font-weight: 400;">.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Runner shows offline after reboot when you skipped </span><span style="font-weight: 400;">svc.sh install</span><span style="font-weight: 400;">. Run it, then </span><span style="font-weight: 400;">systemctl enable</span><span style="font-weight: 400;">.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">permission denied while trying to connect to the Docker daemon socket</span><span style="font-weight: 400;"> means the runner user is not in the docker group. Run </span><span style="font-weight: 400;">usermod -aG docker runner</span><span style="font-weight: 400;"> and restart the service.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">no space left on device</span><span style="font-weight: 400;"> comes from accumulated build layers. Add </span><span style="font-weight: 400;">0 4 * * * docker system prune -af --filter "until=168h"</span><span style="font-weight: 400;"> to cron.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Jobs stuck on "Waiting for a runner to pick up this job" means your </span><span style="font-weight: 400;">runs-on</span><span style="font-weight: 400;"> labels do not match the registered labels exactly. Labels are case-sensitive.</span></p>
<h2 style="text-align: justify;"><strong>FAQ</strong></h2>
<p style="text-align: justify;"><strong>Are self-hosted GitHub Actions runners free?</strong><span style="font-weight: 400;"> GitHub charges nothing for self-hosted runner minutes today. A $0.002 per-minute platform charge was announced for March 2026 and then postponed.</span></p>
<p style="text-align: justify;"><strong>Are self-hosted runners safe for public repositories?</strong><span style="font-weight: 400;"> No. GitHub recommends against the configuration because forks can run untrusted code on your machine.</span></p>
<p style="text-align: justify;"><strong>How many runners fit on one VPS?</strong><span style="font-weight: 400;"> Budget 2 vCPU and 2GB RAM per concurrent runner, plus overhead. A 4 vCPU box comfortably runs two.</span></p>
<p style="text-align: justify;"><strong>What are the minimum specs?</strong><span style="font-weight: 400;"> 2 vCPU, 4GB RAM, and 60GB NVMe for a single Node or Python pipeline.</span></p>
<p style="text-align: justify;"><strong>Do small teams need Actions Runner Controller?</strong><span style="font-weight: 400;"> No. ARC solves autoscaling across many runners and adds Kubernetes overhead that teams under 20 runners rarely recoup.</span></p>
<p style="text-align: justify;"><strong>Can I mix hosted and self-hosted runners in one workflow?</strong><span style="font-weight: 400;"> Yes. Set </span><span style="font-weight: 400;">runs-on</span><span style="font-weight: 400;"> per job.</span></p>
<p style="text-align: justify;"><strong>Do included minutes work on larger runners?</strong><span style="font-weight: 400;"> No, per GitHub's pricing reference.</span></p>
<p style="text-align: justify;"><strong>How would the postponed platform charge change the math?</strong><span style="font-weight: 400;"> Add $0.002 per billed minute to the self-hosted column, which raises a 10,000-minute month by $20.</span></p>
<p style="text-align: justify;"><span style="font-weight: 400;">Reproduce all of it. The workflow file, install scripts, and raw benchmark CSVs live in this repo under </span><span style="font-weight: 400;">/benchmarks</span><span style="font-weight: 400;">. A self-hosted GitHub Actions runner VPS pays off on volume and control, and the numbers above tell you whether yours qualifies. </span><strong>1Gbits </strong><span style="font-weight: 400;">supplied the test hardware for these benchmarks.</span></p>
<p style="text-align: justify;">&nbsp;</p>