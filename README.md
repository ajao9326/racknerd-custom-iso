# RackNerd Custom ISO: Run Any OS for Free, No Extra Fees

If you've ever stared at a VPS order form and thought "why isn't Arch Linux on this list" — you're not alone. Most budget VPS providers hand you a short dropdown of CentOS, Ubuntu, Debian, and that's your life now. Take it or leave it.

RackNerd does something different. Their KVM VPS platform supports **custom ISO mounting** at no extra cost. You want Arch Linux? NixOS? FreeBSD? OpenBSD? Submit a ticket, drop in the direct `.iso` download link, and their team handles the rest — usually within 10–20 minutes. Once mounted, you install your OS through the HTML5 VNC console in the SolusVM control panel, just like you would on a physical machine.

No upsell. No "managed service" surcharge. No weird workaround required.

This article breaks down who benefits most from RackNerd custom ISO support, what the process looks like, and which plan makes sense depending on your specific use case.

---

## Who Actually Needs Custom ISO Support?

Not everyone cares about this feature. If you're running a basic WordPress site on Ubuntu, you'll never touch it. But for a sizable chunk of the self-hosting and developer community, the ability to bring your own OS is non-negotiable.

Here's how different user types fit into the picture.

---

## User Type 1: The Distro Loyalist (Personal / Hobbyist Users)

You've run Arch Linux for five years. Or maybe NixOS finally clicked for you after two years of fighting it, and now you refuse to manage servers any other way. The problem is that practically every affordable VPS provider treats anything outside the Ubuntu/CentOS orbit as an edge case.

RackNerd custom ISO support is genuinely useful here. As one user on LowEndTalk put it, the main appeal of Arch on a VPS comes down to two things: bleeding-edge package availability (Debian's repos can lag over a year behind), and the comfort of working in an environment you already know inside-out.

**The process for this type of user:**
1. Order any KVM VPS plan
2. Open a support ticket with the subject "Custom ISO Mount Request"
3. Include the direct `.iso` download URL (must end in `.iso`, must be a direct link)
4. Wait — average response is under 10–20 minutes
5. Complete installation via the HTML5 VNC console in SolusVM

One thing worth noting: the custom ISO feature applies to **Linux, Unix, and FreeBSD-based systems**. Windows runs on separate Windows VPS plans. Also, there's a known edge case with OpenBSD where IDE/ATAPI virtual drive settings can cause kernel panics during installation — a workaround is switching the virtual CD drive from IDE to SATA configuration, or downloading file sets over HTTP instead of from the CD image directly.

**Best plan for this group:** The entry-level plans work fine for most personal distro experiments. A 1GB RAM instance with 24GB SSD at $11.29/year (New Year deal) is cheap enough to just spin up and tinker without worrying about costs.

👉 [Get the 1GB KVM VPS deal for $11.29/year](https://my.racknerd.com/aff.php?aff=16470&pid=903)

---

## User Type 2: The Developer / DevOps Engineer

You need environments that closely mirror production. Maybe your company standardizes on a specific hardened CentOS fork, or you want to test Proxmox networking configs, or you're evaluating a custom embedded Linux build. The standard OS templates available on most VPS platforms just don't cut it.

With RackNerd custom ISO, you can spin up a server running exactly what production runs. This matters because behavior often diverges between "close enough" and "identical" in ways that only show up under real traffic or at weird system call boundaries.

For developers running multi-container setups or anyone using NixOS for reproducible infrastructure (`nixops deploy -d my-network` is genuinely that clean), having root-level OS control on a cheap VPS makes the whole workflow smoother.

**What this user type should care about:**
- KVM virtualization means full hardware-level isolation — no container weirdness bleeding through
- RAID-10 SSD storage means your dev environment isn't grinding on spinning disks
- SolusVM control panel gives you reboot, reinstall, and rDNS management without waiting for support
- Multiple datacenter locations let you test latency-sensitive apps against real geography

**Best plan for this group:** 2GB RAM or 3.5GB RAM. Enough headroom for Docker, databases, and whatever you're actually testing.

👉 [Check the 2GB KVM VPS at $18.29/year](https://my.racknerd.com/aff.php?aff=16470&pid=904)

👉 [Or go for the 3.5GB plan at $32.49/year](https://my.racknerd.com/aff.php?aff=16470&pid=905)

---

## User Type 3: The Enterprise / Power User with Specific OS Requirements

You're running a dedicated server or a high-memory VPS for production workloads, and you need FreeBSD for its ZFS filesystem and networking stack, or a specific Linux build with custom kernel patches, or you're deploying a proprietary OS image that your organization maintains internally.

RackNerd's dedicated servers handle this differently — they come with IPMI/KVM console access, meaning you can mount and install ISOs yourself directly via Virtual Media without even opening a ticket. Full bare-metal control. On the VPS side, for less common ISOs (like OpenBSD), there's occasionally some back-and-forth with support to get the right virtual drive settings, but RackNerd has a solid track record of issuing full refunds if something genuinely can't be resolved.

**Dedicated server users should note:** RackNerd will install any OS of your choice including Linux, Windows, and FreeBSD, and handle custom partitioning upon request. It's a different workflow from the ticket-based VPS ISO mount, but the flexibility is there.

**Best plan for this group:** Dedicated servers or the higher-tier KVM VPS plans (4GB, 6GB RAM) for production workloads that need more consistent CPU allocation and larger storage.

👉 [View the 4GB KVM VPS at $43.88/year](https://my.racknerd.com/aff.php?aff=16470&pid=906)

👉 [View the 6GB KVM VPS at $59.99/year](https://my.racknerd.com/aff.php?aff=16470&pid=907)

---

## Full KVM VPS Plan Comparison

Here's the complete picture of RackNerd's current KVM VPS lineup, including both the regular plans and the New Year sale deals:

### New Year Sale KVM VPS Plans (Limited-Time Deals)

| Plan | vCPU | SSD Storage | RAM | Bandwidth | Price | Order |
|------|------|-------------|-----|-----------|-------|-------|
| KVM 1GB | 1 vCore | 24 GB SSD | 1 GB | 2,000 GB @ 1Gbps | $11.29/year |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=903) |
| KVM 2GB | 1 vCore | 40 GB SSD | 2 GB | 3,500 GB @ 1Gbps | $18.29/year |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=904) |
| KVM 3.5GB | 2 vCores | 65 GB SSD | 3.5 GB | 7,000 GB @ 1Gbps | $32.49/year |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=905) |
| KVM 4GB | 3 vCores | 105 GB SSD | 4 GB | 9,000 GB @ 1Gbps | $43.88/year |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=906) |
| KVM 6GB | 4 vCores | 140 GB SSD | 6 GB | 12,000 GB @ 1Gbps | $59.99/year |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=907) |

### Regular KVM VPS Plans (Year-Round Pricing)

| Plan | vCPU | SSD Storage | RAM | Bandwidth | Price | Order |
|------|------|-------------|-----|-----------|-------|-------|
| 512MB RAM | 1 vCore | 30 GB RAID-10 SSD | 512 MB | 500 GB @ 1Gbps | $22.99/year |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=1) |
| 1GB RAM | 2 vCores | 50 GB RAID-10 SSD | 1 GB | 1 TB @ 1Gbps | $17.99/month |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=20) |
| 2GB RAM | 3 vCores | 75 GB RAID-10 SSD | 2 GB | 2 TB @ 1Gbps | $20.59/month |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=21) |
| 4GB RAM | 4 vCores | 130 GB RAID-10 SSD | 4 GB | 3 TB @ 1Gbps | $24.59/month |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=22) |
| 6GB RAM | 5 vCores | 170 GB RAID-10 SSD | 6 GB | 4 TB @ 1Gbps | $27.59/month |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=23) |
| 8GB RAM | 6 vCores | 220 GB RAID-10 SSD | 8 GB | 5 TB @ 1Gbps | $36.59/month |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=24) |
| 12GB RAM | 7 vCores | 300 GB RAID-10 SSD | 12 GB | 6 TB @ 1Gbps | $55.99/month |  [Order Now](https://my.racknerd.com/aff.php?aff=16470&pid=25) |

All plans include: Full Root Admin Access, 1 Dedicated IPv4, KVM/SolusVM Control Panel, RAID-10 SSD storage, 1Gbps network port, 24x7 support.

---

## Quick Decision Guide

**"I just want to run Arch/NixOS/Gentoo on a cheap VPS"**
→ New Year 1GB or 2GB plan. Submit a ticket after ordering.

**"I need a dev/staging environment that matches production"**
→ New Year 2GB–3.5GB. Multiple datacenter choices help with latency testing.

**"I'm running a real workload and need OS flexibility + consistent performance"**
→ Regular 4GB–8GB monthly plan, or a dedicated server for bare-metal IPMI access.

**"My required ISO is something obscure like OpenBSD or a custom embedded system"**
→ Still doable. Just be aware there may be some iteration with support on virtual drive settings for certain OSes. RackNerd has issued refunds when issues couldn't be resolved, which is about the best safety net you can ask for from a budget provider.

---

## One More Thing Worth Knowing

The custom ISO feature is **free**. No upcharge, no managed service tier required. Compare that to competitors where the same request either gets flatly denied or quoted at several thousand dollars in "managed service" fees.

The ticket-based workflow means you're not fully self-service — you can't mount ISOs from the control panel yourself on VPS plans the way you can with IPMI on dedicated servers. For most people, a 10–20 minute wait on a ticket is totally fine. If that's a blocker for your workflow, dedicated server plans with IPMI let you handle it yourself.

Either way, for anyone who's been frustrated by VPS providers treating OS choice as a luxury feature — RackNerd custom ISO support is one of the more practical differentiators in the budget hosting space.

👉 [Browse all RackNerd KVM VPS plans](https://my.racknerd.com/aff.php?aff=16470)
