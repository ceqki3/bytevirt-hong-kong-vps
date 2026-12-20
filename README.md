# ByteVirt Hong Kong VPS: All 11 Plans Priced, the $12/Year Starter, and What the 1 Mbps Throttle Does to Your Workload

ByteVirt lists 11 KVM plans in Hong Kong across two product lines. The cheapest is $12 a year for a 512 MB box, and the plan most readers should start with is $2.50 a month for 2 cores, 2 GB RAM, 20 GB SSD and 5 TB of traffic. All 11 plans share one behaviour that matters more than any spec sheet: pass the monthly traffic allowance and the port drops to 1 Mbps. The server keeps running, and no overage invoice appears.

What follows is the full price table, a pricing quirk where the "standard" line charges more for less traffic than the "Lite" line, and the billing-cycle rules that decide whether you can start on a monthly plan at all.

## Quick pick

> **Most people:** VPS-2048-KVM-Lite-HK, $2.50/month. 2 cores, 2 GB RAM, 20 GB SSD, 5 TB at 500 Mbps. It is also the cheapest plan sold monthly, so one month is enough to see how it performs from your location before committing to a year.
>
> **Lightest jobs:** VPS-512-KVM-Lite-HK, $12/year. 512 MB RAM, 5 GB SSD, 1.5 TB at 500 Mbps. Annual billing only; there is no monthly option.
>
> 👉 [Open the ByteVirt Hong Kong plan page to see all 11 plans and the current stock counter](https://bytevirt.com/aff.php?aff=2324)

## All 11 Hong Kong plans

| Plan | vCPU / RAM | Storage | Traffic @ port | Price (billing) | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-Lite-HK | 1 core / 512 MB | 5 GB SSD | 1.5 TB @ 500 Mbps | $12.00 (yearly) | [ Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-Lite-HK | 1 core / 1 GB | 10 GB SSD | 2.5 TB @ 500 Mbps | $6.00 (quarterly) | [ Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Lite-HK | 2 cores / 2 GB | 20 GB SSD | 5 TB @ 500 Mbps | $2.50 (monthly) | [ Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-Lite-HK | 2 cores / 4 GB | 40 GB SSD | 15 TB @ 800 Mbps | $10.00 (monthly) | [ Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4C8G-KVM-Lite-HK | 4 cores / 8 GB | 60 GB SSD | 20 TB @ 1 Gbps | $20.00 (monthly) | [ Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4C8G-KVM-Lite-HK-100T | 4 cores / 8 GB | 60 GB SSD | 100 TB @ 1 Gbps | $58.88 (monthly) | [ Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4C8G-KVM-Lite-HK-330T | 4 cores / 8 GB | 60 GB SSD | 330 TB @ 1 Gbps | $99.99 (monthly) | [ Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8C16G-KVM-Lite-HK-660T | 8 cores / 16 GB | 120 GB SSD | 660 TB @ 2 Gbps | $200.00 (monthly) | [ Order](https://bytevirt.com/aff.php?aff=2324) |
| 16C32G-KVM-Lite-HK-990T | 16 cores / 32 GB | 240 GB SSD | 990 TB @ 3 Gbps | $300.00 (monthly) | [ Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-HK | 1 core / 1 GB | 10 GB NVMe RAID1 | 750 GB @ 500 Mbps | $22.00 (yearly) | [ Order](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-HK | 2 cores / 2 GB | 20 GB SSD | 1.5 TB @ 500 Mbps | $3.50 (monthly) | [ Order](https://bytevirt.com/aff.php?aff=2324) |

Every plan includes one IPv4 address, a /64 IPv6 subnet, 3 snapshots and 1 backup, and runs KVM on Hong Kong hardware. The CPU is labelled "Fair Share" throughout, which means shared cores rather than dedicated ones. The throttle clause is worded identically on all 11 plans, including the 990 TB one: *Port speed limited to 1Mbps after traffic exceeded*.

## Standard vs Lite: the 1 GB plan is cheaper on the line that gives you less

Two plans carry 1 GB of RAM, and the cheaper one is not the one you would guess.

VPS-1024-KVM-HK on the standard line is $22.00 a year with 750 GB of monthly traffic and a 10 GB NVMe RAID1 disk. VPS-1024-KVM-Lite-HK is $6.00 a quarter, which works out to $24.00 a year, with 2.5 TB of monthly traffic and a 10 GB SSD. The Lite plan costs $2 more per year and carries 1.75 TB more traffic every month. The standard plan's only stated advantage is the disk: it is the single plan in the entire Hong Kong catalogue described as NVMe RAID1 rather than SSD.

At 2 GB the gap widens in the same direction. VPS-2048-KVM-HK is $3.50 a month, or $42 a year, with 1.5 TB. VPS-2048-KVM-Lite-HK is $2.50 a month, or $30 a year, with 5 TB. The Lite plan is 29% cheaper and carries 3.3 times the traffic.

Neither plan page explains what the standard line's premium buys. There is no note about CPU priority, network handling, or support response time. If the NVMe RAID1 array is specifically what you want, the $22 annual plan is the only route to it in Hong Kong. If you want 1 GB of RAM and the most traffic per dollar, Lite wins on both counts and the standard line only wins on disk. Spending $12 on the 512 MB plan first is a low-cost way to find out whether the Lite line performs well enough for your workload before you spend $24 or $30.

👉 [Compare both lines on the ByteVirt Hong Kong store page before choosing](https://bytevirt.com/aff.php?aff=2324)

## What you actually pay per year

The headline price hides the billing cycle, and the cycle decides how much you can test before committing.

- **VPS-512-KVM-Lite-HK**: $12/year, $1.00/month equivalent, 1.5 TB
- **VPS-1024-KVM-Lite-HK**: $6/quarter, $24/year, 2.5 TB
- **VPS-2048-KVM-Lite-HK**: $2.50/month, $30/year, 5 TB
- **VPS-2048-KVM-HK**: $3.50/month, $42/year, 1.5 TB
- **VPS-4096-KVM-Lite-HK**: $10/month, $120/year, 15 TB
- **VPS-4C8G-KVM-Lite-HK**: $20/month, $240/year, 20 TB

Three plans come with only one billing option. The 512 MB Lite plan and the standard 1 GB plan are annual only; the 1 GB Lite plan is quarterly only. The remaining eight are monthly. If you want to pay month to month, the floor is $2.50 on the 2 GB Lite plan, and there is no monthly 512 MB or monthly 1 GB option anywhere in the catalogue. Anyone planning a short trial should start at 2 GB rather than assuming they can rent the cheapest box for a month.

👉 [Start on the monthly 2 GB plan and keep the first commitment to one month](https://bytevirt.com/aff.php?aff=2324)

## The 1 Mbps throttle in practical terms

1 Mbps is about 125 KB/s. Left running flat out for a full month, that is roughly 320 GB of transfer, so a throttled server is not dead, just slow. A 5 GB file takes about 11 hours to move at that speed.

It hurts on sustained downloads, video, large file relay, seeding, and remote backups. It does not hurt on SSH sessions, control panels, a small API, DNS, monitoring, or a low-traffic site. Those workloads will never touch the ceiling, which is why the cheapest plans are usable at all.

Because the throttle replaces overage billing, the traffic figure on each plan behaves like a speed limit rather than an invoice. That changes how you size a plan: too much traffic costs money every month, too little costs you port speed for the rest of the cycle. Bulk pricing starts to make sense only at the top of the range.

- VPS-4096-KVM-Lite-HK: $10 for 15 TB = **$0.67/TB**
- VPS-4C8G-KVM-Lite-HK: $20 for 20 TB = **$1.00/TB**
- VPS-4C8G-KVM-Lite-HK-100T: $58.88 for 100 TB = **$0.59/TB**
- VPS-4C8G-KVM-Lite-HK-330T: $99.99 for 330 TB = **$0.30/TB**
- VPS-8C16G-KVM-Lite-HK-660T: $200 for 660 TB = **$0.30/TB**
- 16C32G-KVM-Lite-HK-990T: $300 for 990 TB = **$0.30/TB**

$0.30 per TB is the floor, and three plans reach it. Below 100 TB per month you are paying between $0.50 and $1.00 per TB, so the 100 TB tier is where bulk pricing actually begins.

👉 [Check the 100 TB and 330 TB plan pages before sizing up](https://bytevirt.com/aff.php?aff=2324)

## Who should not buy these

Several cases where a ByteVirt Hong Kong plan is the wrong purchase.

**You need more than one IPv4 address.** Every plan in the table comes with exactly one, and the page lists no pricing for additional addresses.

**You need inbound ports but not a dedicated IP.** The store lists a separate NAT series with shared IPv4 and 20 NAT ports, starting around $8.80/year as seen on a listing page. That figure comes from a listing rather than a plan page, so confirm it at checkout. A NAT plan does not give you a public IPv4 address.

**You need a specific route to mainland China or a latency guarantee.** The plan pages carry no upstream, route, or latency information at all, and nothing in the catalogue verifies a claim either way. Each line publishes its own Looking Glass node from the plan page, so test from your own location before paying for a year.

**You need a residential or ISP IP.** That is a separate line starting at $55/year and is not part of the 11 plans above.

## Before you order

**Stock counts disagree between storefronts.** At the time of checking, all 11 plans showed "0 Available" on the main bytevirt.com store, while a second ByteVirt storefront showed 8 available on VPS-4096-KVM-Lite-HK and 10 on VPS-4C8G-KVM-Lite-HK, with the rest at zero. That could be a genuine sell-out, a stock widget that failed to load, or separate inventory. Confirm on the order page rather than trusting either number.

**Refunds exist but are narrow.** ByteVirt's help centre requires a new customer's first service and a request within 7 days of account registration, with a $1 processing fee if the request arrives more than 24 hours after registration. Bitcoin payments, renewals, upgraded services, and services that have used 5% of the traffic allowance or 20 GB are excluded, as are services whose dedicated IPv4 was blocked after purchase. If a product page states that a specific product is non-refundable, that page takes precedence. Read the terms before paying rather than after.

**No renewal price is published.** Every plan is shown as "Starting from" with no separate renewal figure, and no discount code appeared anywhere in the catalogue during this check. Look at the renewal amount in the cart before completing payment, particularly on the annual plans, where a first-term price and a renewal price can diverge.

## Which one to pick

- **SSH, a small proxy, monitoring, a low-traffic site:** VPS-512-KVM-Lite-HK at $12/year. Nothing in the catalogue is cheaper, and 1.5 TB is a lot of text.
- **A general small server you might abandon after a month:** VPS-2048-KVM-Lite-HK at $2.50/month. Cheapest monthly entry, 2 GB RAM, 5 TB.
- **Disk reliability on a small box:** VPS-1024-KVM-HK at $22/year, accepting 750 GB of traffic as the trade.
- **Relay or seeding above 20 TB per month:** VPS-4C8G-KVM-Lite-HK-330T at $99.99/month, the $0.30/TB tier.
- **Bulk transfer at scale:** 16C32G-KVM-Lite-HK-990T at $300/month, 990 TB at 3 Gbps.

👉 [Open the ByteVirt Hong Kong page, pick a plan, and confirm stock and renewal price at checkout](https://bytevirt.com/aff.php?aff=2324)
