# BuyVM review: are $24/year unmetered slices and $1.25 storage slabs still worth it, and what changed after the Cloudzy acquisition?

BuyVM's order pages on November 6, 2026 still list the SLICE 512 at $24 a year, the SLICE 1024 at $3.50 a month, and block storage at $1.25 per 256 GB. Those three numbers are why people keep asking about a host that has been selling the same basic product since 2010. What actually stands between you and a working server is stock and support response time, not the price list.

The short version: bandwidth-heavy self-hosters still get an unusually good deal here, and anyone who needs hourly billing, autoscaling or a node in Asia should look elsewhere before they waste a week waiting for a restock.

> **Quick verdict.** If your workload is a media server, game server, mirror, backup target or seedbox with a scary traffic graph, buy the **SLICE 1024 at $3.50/month** and bolt a 1 TB slab onto it for $5, which makes a 1 TB unmetered box for $8 a month. Need a dedicated core rather than fair-share CPU? Start at the **SLICE 4096, $15/month**. 👉 [Check which slices are in stock and at what price](https://my.frantech.ca/aff.php?aff=7343)

## Every BuyVM plan currently on the order pages

All prices below were read off buyvm.net on November 6, 2026. Cores run at 3.50 GHz or better, every plan includes one IPv4 address, and a DirectAdmin license now comes bundled at no extra cost.

| Plan | Specs | Price | Billing | Order |
| --- | --- | --- | --- | --- |
| SLICE 512 | 1 fair-share core, 512 MB RAM, 10 GB SSD, unmetered | $24.00/yr | Annual | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 1024 | 1 fair-share core, 1 GB RAM, 20 GB SSD, unmetered | $3.50/mo | Monthly | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 2048 | 1 fair-share core, 2 GB RAM, 40 GB SSD, unmetered | $7.00/mo | Monthly | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 4096 | 1 **dedicated** core, 4 GB RAM, 80 GB SSD, unmetered | $15.00/mo | Monthly | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 2-core | 2 cores, 8 GB RAM, 160 GB SSD, 1 Gbps unmetered | $30.00/mo | Monthly | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 4-core | 4 cores, 16 GB RAM, 320 GB SSD, 1 Gbps unmetered | $60.00/mo | Monthly | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 6-core | 6 cores, 24 GB RAM, 480 GB SSD, 1 Gbps unmetered | $90.00/mo | Monthly | [Order](https://my.frantech.ca/aff.php?aff=7343) |
| Storage VPS | 250 GB at $7/mo, up to 2 TB at $60/mo | from $7.00/mo | Monthly | [Order](https://my.frantech.ca/aff.php?aff=7343) |

Three details the plan grid doesn't show. The homepage banner advertises "starting at $2.00 per month," which is just the $24 annual slice divided by twelve. The bundled DirectAdmin license is only useful from the SLICE 1024 upward, since the panel wants 1 GB of RAM to behave, and the license is restricted to BuyVM IP addresses. Automatic backups are a paid add-on priced at 10% of the base plan, or a flat $0.50/month on the 512 MB and 1 GB instances. The separate Storage VPS line only publishes its endpoints, 250 GB at $7/month and 2 TB at $60/month, so check the order page for the tiers in between.

## What BuyVM actually costs per year

Annualizing the monthly plans is where the price difference against the budget competition shows up clearly.

- SLICE 512: **$24/year** ($2.00/month equivalent)
- SLICE 1024: $3.50 × 12 = **$42/year**
- SLICE 2048: $7 × 12 = **$84/year**
- SLICE 4096: $15 × 12 = **$180/year**

RackNerd's public trackers put its year-round specials at $21.99/year for 1 GB, $35.99/year for 2 GB and $59.99/year for 4 GB. On raw RAM per dollar, BuyVM loses every one of those comparisons: the cheapest 1 GB slice here is $42 annualized against $21.99. What you buy with the difference is the traffic policy. RackNerd meters transfer at roughly 2 to 7 TB depending on tier and doesn't offer DDoS filtering as an option. Push 8 TB out of a $3.50 BuyVM slice and the invoice doesn't change.

That trade only makes sense if your bandwidth graph is the reason you're shopping. For a static site with 40 GB of monthly transfer, you are paying a premium for a problem you don't have. 👉 [Work out the annual cost for the slice you actually need](https://my.frantech.ca/aff.php?aff=7343)

## The $1.25 slab rules nobody quotes in full

Block storage is sold in 256 GB chunks at $1.25/month, which works out to **$5.00 per TB per month**, or $50/month for a 10 TB volume. It runs over an InfiniBand RDMA fabric with NVMe cache layers in front, so it behaves like a locally attached disk rather than a network mount.

The limits matter more than the price:

- **Maximum slab size is 10 TB**, and up to **8 slabs** can attach to a single slice.
- A slab can be **detached and reattached to another slice in the same facility, live**, without a reboot. Migrations happen from inside the Stallion panel.
- **You must own a KVM slice in the same datacenter.** Slabs are an add-on, never a standalone product.
- Slab availability covers **Las Vegas, New York, Miami and Luxembourg**. Note that Miami appears in the storage footprint; the VPS lineup itself is sold in Las Vegas, Piscataway (New Jersey) and Luxembourg.
- Upgrades go up to 10 TB. **Downgrades are not possible**, so you order a new slab and move the data yourself.

The arithmetic that makes this interesting: a $7 SLICE 2048 plus a 1 TB slab is a 1 TB machine with unmetered bandwidth for $12 a month. Object storage such as Backblaze B2 beats $5/TB on raw cost per gigabyte, but B2 isn't a mountable disk you can point Plex at. BuyVM's own comparison table prices OVH block storage at $90 per TB per month, Vultr at $100 and AWS EBS at $131.50; those are vendor numbers, so discount them as you like, and $5/TB still lands in a different category.

The catch is supply. Slabs in popular facilities sell out and stay sold out for weeks. A user in March 2026 reported seeing occasional restocks of the $2 to $3.50 slices but no slab restocks at all. Treat an unavailable order button as normal weather. 👉 [Attach a slab to a slice in your facility](https://my.frantech.ca/aff.php?aff=7343)

## Unmetered bandwidth and the $3 filtered IP, defined

Every slice ships with unmetered transfer on a 1 Gbps port. That means BuyVM won't bill you for overages. It does not mean anything goes: the acceptable use policy is friendly to game servers, media, backups and mirrors, and unfriendly to abuse. Unmetered is also not dedicated. You share the pipe with your neighbours, and the small slices run on fair-share CPU.

Real-world reports back this up. A user running private tracker traffic said they push 40 to 60 TB a month and have never been suspended, while acknowledging that all "unlimited" plans carry a fair-use principle.

DDoS filtering is a paid add-on: **$3.00 per month per IPv4 address** covering layers 4 through 7, or **$5.00 per month per IP** on anycast addresses. Basic filtering comes with the service; the filtered IP is what you buy when a game server or a DNS resolver keeps attracting junk. BuyVM's comparison footnote prices AWS DDoS protection at $10/month per IP capped at 10 Gbps, and most budget hosts in this bracket offer nothing at all.

Ignore the capacity numbers. The marketing pages cite "3500 Gbps+" of mitigation while the features page says 500+ Gbps and 700 million packets per second. Both figures come from BuyVM's own pages and they don't agree, so take the larger one as aspiration.

Anycast is free to announce across all three locations, which is rare at this price. The real cost is three slices, one per facility, plus an afternoon with the routing config in the wiki.

## What the Cloudzy ownership change and the 2026 DDoS migration actually did

BuyVM has sold KVM slices since 2010 and grew out of the FranTech crowd. The site footer now names Cloudzy, and users on Reddit have been describing it as an acquisition since early 2026. Francisco Dias still appears personally in tickets and LowEndTalk threads, and that is the part that mattered most this year.

Around September 2026, BuyVM moved its DDoS scrubbing from Path.net to Terabit.io. The Stallion control panel was not updated to match. On October 8, a customer bought a 2 GB New York VPS with a filtered IP and found **52 firewall rules and 48 application filters dated 2023–2024** already sitting on the "new" address. He opened a ticket, followed up on five separate dates, requested cancellation and a refund on October 13, and got nothing. Seventeen days without a response, twelve days without acknowledgement of the refund request.

He posted to LowEndTalk on October 25. Francisco responded the next day, explained the provider switch and the panel gap, issued a full refund, supplied a brand-new VPS free until December 1, 2026, and confirmed that Terabit.io firewall management is being integrated into Stallion. The customer's own summary: "Does this excuse 18 days without a response? No."

Other users in the same thread recognised the pattern. One said he hit the identical reused-IP firewall problem a year earlier, reported it in Discord, got no fix, and moved to OVH. Someone else pointed out that bumping a ticket pushes it to the back of the queue, which is a user observation rather than a documented rule.

The picture is mixed and both halves are real. A third-party editorial review scored support 7.6/10 and described the operator's personal presence as half the product. A March 2026 thread contains complaints about more than 24 hours of silence on a downed server, alongside regulars pointing out that a $3.50 monthly payment doesn't cover an hour of support staff time. What the October case shows is that escalation through LowEndTalk or Discord gets results faster than the ticket queue, and that the ticket queue can lose you entirely. 👉 [Check restock status before planning a migration](https://my.frantech.ca/aff.php?aff=7343)

## Stock is the actual purchase bottleneck

BuyVM doesn't oversell its nodes, so inventory is finite and popular tiers in popular cities sell out for weeks at a stretch. Community stock-checking tools exist specifically because of this. The $2 to $3.50 slices restock occasionally; slabs and premium locations are harder. If the plan you want is in stock, buy it. Hesitation is how you end up on a waitlist.

## How BuyVM compares on paper

| Host | Cheapest comparable | Transfer | DDoS filtering |
| --- | --- | --- | --- |
| BuyVM | $24/yr 512 MB, $3.50/mo 1 GB | Unmetered on 1 Gbps | $3/mo per filtered IP, $5/mo anycast |
| RackNerd | $21.99/yr 1 GB, $35.99/yr 2 GB | Metered, roughly 2–7 TB | Not offered |
| Hetzner | Entry x86 cloud in low single-digit euros | Metered, generous allowance | Not a $3 checkbox |
| Vultr / DigitalOcean / Linode | 4 GB around $20/mo | 4 TB included | Extra cost or limited |

Hetzner remains the European price-to-performance benchmark, and if your workload is CPU-bound in Europe it wins outright. If it's bandwidth-bound in North America, it doesn't. Vultr, DigitalOcean and Linode sell 4 GB instances around $20/month with 4 TB of transfer, and the overage invoice starts doing arithmetic the moment you exceed it. BuyVM's SLICE 4096 is $15/month for 4 GB with a dedicated core and no transfer ceiling.

## Which one to order

Match the plan to the workload and stop shopping:

- **Media server, game server, backup target, mirror, seedbox:** SLICE 1024 plus a slab, or SLICE 2048 if the application needs 2 GB.
- **Compiling, transcoding, anything CPU-sensitive:** SLICE 4096 at $15/month. The cheaper tiers are fair-share and will lose to a noisy neighbour.
- **Just the cheapest always-on Linux box, price above all:** RackNerd's annual specials, provided your transfer stays inside its meter.
- **CPU-heavy builds with European users:** Hetzner.
- **Users in Singapore or Sydney, or anyone who needs hourly billing and an API-first workflow:** none of the three. BuyVM has three datacenters and no presence in Asia-Pacific, no hourly billing, no autoscaling and no Terraform provider worth the name.

Before you pay, confirm four things on the order page: the slice is in stock in the facility you want, the slab you need is in stock in that same facility, you actually need the extra $3 filtered IP (basic filtering is included), and you accept that there is no refund policy. The full refund in the October case came after a public escalation and is an exception, not a process you can count on.

👉 [Start with the SLICE 1024 order page and confirm stock](https://my.frantech.ca/aff.php?aff=7343)
