<a href="https://sagirimicin.github.io/">
  <img src="./jaios.svg" width="100%" alt="Jai Pratama · NOC Engineer L1 · Medan, Indonesia — Open my JaiOS desktop">
</a>

<p align="center">
  <a href="https://sagirimicin.github.io/"><strong>Open JaiOS</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/sagirimicin?tab=repositories">Repositories</a> &nbsp;·&nbsp;
  <a href="https://sagirimicin.github.io/#contact">Contact</a>
</p>

## `~/profile` Hey, I'm Jai 👋

I've spent about **six years working with Linux**, from managing virtual private servers and troubleshooting web servers to investigating suspicious processes. Since June 2026, I've worked as a **NOC L1 engineer** at a private infrastructure provider.

On shift, I monitor services and investigate alerts. When I escalate an incident, I want the next engineer to know what failed, what still works, and which test shows the difference.

```bash
# sagiri@parrot:~$ cat profile.conf
desktop="Parrot OS · KDE Plasma · Kitty"
shell="Bash"
focus="Linux infrastructure · Defensive security · Automation"
```

## `~/work` From the incident log

**One hostname, two CDN edges.** An HTTPS request kept timing out. I used `curl` to test the same hostname against two CDN addresses. Both accepted a TCP connection. Only one served the page.

<details>
<summary><strong>Read the packet capture notes</strong></summary>

On the failing path, `tcpdump` showed the server acknowledging the TCP segment carrying the TLS ClientHello. No TLS reply arrived before the timeout.

| Check | Edge A | Edge B |
| :--- | :--- | :--- |
| TCP handshake | Completed | Completed |
| TLS handshake | Timed out | Completed |
| HTTPS response | None | Page served |

I tried TLS 1.2 and a smaller TCP MSS. The timeout persisted. I documented both paths for L2, with the root cause still open.

</details>

<details>
<summary><strong>How I investigate a Linux server</strong></summary>

I start with the process and its network connections. Then I check authentication logs, suspicious files, cron jobs, and systemd units to see what started it and whether it could return after a restart.

My security work includes triage on compromised servers, defensive analysis of GSocket and gs-netcat, and controlled web security testing. I document the evidence, containment options, and steps to verify recovery. I leave customer names and private infrastructure details out of public notes.

</details>

## `~/projects` Things you can try

| Project | What to try |
| :--- | :--- |
| [**JaiOS**](https://sagirimicin.github.io/#work) | Open **Proxmox monitoring lab** and toggle the VPN. Watch the public checks fail while local checks stay green. |
| [**record-with-ffmpeg**](https://github.com/sagirimicin/record-with-ffmpeg) | Record a Linux desktop with a shell script and FFmpeg. |
| [**kalkulator-php**](https://github.com/sagirimicin/kalkulator-php) | Run calculations in the terminal with one of my first PHP projects. |

## `~/desktop` One wallpaper, one palette

When I change my wallpaper, I use **Matugen** to carry its colors into KDE Plasma, Kitty, and the CAVA visualizer. I'm experimenting with a QML wallpaper picker to tie those steps together. Krohnkite handles window tiling, and I save configuration snapshots with Konsave.

<details>
<summary><strong>Open the toolbox</strong></summary>

| Area | What I use |
| :--- | :--- |
| Linux & infrastructure | Parrot OS, Debian, VPS, Proxmox VE, LXC, SSH, systemd, cron |
| Network operations | Cacti, MRTG, Uptime Kuma, DNS, TLS, curl, tcpdump |
| Automation | Bash, Python, Go, PHP for log parsing, checks, and reporting |
| Web & hosting | Nginx, Apache, WordPress, cPanel, PHP, Node.js, Next.js |
| Defensive security | Log analysis, malware triage, persistence checks, vulnerability assessment, server hardening |
| Desktop | KDE Plasma, Kitty, Matugen, Krohnkite, Konsave, Fastfetch, CAVA, tty-clock |

</details>

<details>
<summary><strong>Community &amp; competitions</strong></summary>

I practice digital forensics with **TCP1P**. I've also participated in **Cyber Jawara** and **Health Hackathon BPJS 2022**.

</details>

<details>
<summary><code>sagiri@parrot:~$ cat</code></summary>

🐈‍⬛ **I supervise the night shift.**

Open the terminal in <a href="https://sagirimicin.github.io/">JaiOS</a> and type <code>cat</code>. You can pet me in the profile window, too.

</details>

---

<p align="center">
  Working on Linux, defensive security, or automation? <a href="https://sagirimicin.github.io/#contact"><strong>Let's connect.</strong></a>
</p>
