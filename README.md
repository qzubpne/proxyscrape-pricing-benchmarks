# proxyscrape review: real prices, benchmark results, refund rules and who should buy

ProxyScrape is a good candidate for low-cost datacenter proxies and small residential jobs, but it is not an easy blanket recommendation for large, reliability-sensitive residential scraping. Its own entry prices are public, the $1 residential test is sensibly priced, and the seven-day datacenter trial is unusually usable. The catch is equally concrete: residential bundles normally expire after 30 days, refunds are narrow, and ProxyScrape’s residential performance fell sharply in December 2026 testing.

That split matters more than its advertised pool size or “99.9% uptime” claim.

I may earn a commission if you buy through links in this article, at no extra cost to you. I have kept that separate from the recommendation below: for some jobs, buying the smallest residential package and measuring your targets is sensible; for others, paying a datacenter rate or choosing a provider with non-expiring traffic will serve you better.

If you already know you want datacenter IPs, start with the free product sample rather than guessing a package size:

[👉 Start ProxyScrape’s free seven-day datacenter trial](https://proxyscrape.com/premium-free-trial?ref=mtjmztk)

For residential traffic, the least expensive way to test your own targets is the **1 GB paid trial for $1**, not the free proxy list.

## ProxyScrape plans and current pricing

The table covers ProxyScrape’s commercial proxy lines and its free proxy list. Prices are in US dollars before tax. Small-package rates and advertised starting rates are different things, so both are shown where available. Residential bundle prices were checked on the official pricing page on November 3, 2026; homepage starting rates and product specifications were checked on November 27. Since promotions and tier tables can change, treat the checkout total as final.

| Product line | Price and billing | Main differences and limits | Where to buy |
| --- | --- | --- | --- |
| **Rotating Residential** | **$14.25 for 5 GB**, **$28.50 for 10 GB**, **$220 for 100 GB**. These work out to **$2.85, $2.85 and $2.20 per GB**. The homepage advertises residential rates **from $1.15/GB** on higher-volume plans. **$1 for a 1 GB trial.** | Advertised **120M+ IPs**, **195+ countries**, city and ASN targeting, rotating or sticky sessions up to **120 minutes**. Standard bundles are valid for **30 days**. HTTP and SOCKS5; HTTPS traffic can also be passed through a proxy tunnel. | [ Compare ProxyScrape residential plans](https://proxyscrape.com/?ref=mtjmztk) |
| **Residential with non-expiring traffic** | Captured prices were **$19 for 1 GB**, **$38 for 10 GB**, and **$295 for 100 GB**, equivalent to **$19, $3.80 and $2.95/GB**. | Useful only when your workload is irregular enough to justify paying more to avoid the 30-day expiry. Check that you have selected the non-expiring option before paying. | [ Check residential traffic-expiry options](https://proxyscrape.com/?ref=mtjmztk) |
| **Unlimited Residential** | Flat recurring charge based on connection bandwidth, generally expressed as a **Mbps tier**, rather than gigabytes consumed. The verified material does not provide a dependable current starting price for every tier. | Unlimited gigabytes within the selected bandwidth and fair-use limits. Sessions are advertised up to **12 hours**, longer than the standard rotating residential line’s two-hour maximum. Better suited to sustained, high-throughput jobs than occasional bursts. | [ View Unlimited Residential configuration options](https://proxyscrape.com/?ref=mtjmztk) |
| **Premium Datacenter, shared** | Official starting price: **$0.02 per proxy**. A previously published configuration was **$25 per month for 1,000 shared IPs**, with bandwidth-based plans also available. | Advertised pool of **40,000 shared IPv4 IPs**, **6+ countries**, static IP assignments, HTTP and SOCKS5, unlimited concurrent connections on paid plans, and unlimited-bandwidth options subject to fair use. | [ See Premium Datacenter plans and trial terms](https://proxyscrape.com/?ref=mtjmztk) |
| **Dedicated Datacenter** | Published range: approximately **$1.40–$1.90 per IP per month**. A five-IP starter package was listed at **$9.50/month**. The homepage starting-price presentation may differ by package size and commitment. | Private server IPs rather than a shared pool. Advertised coverage of **8+ countries** and unmetered bandwidth. Choose this when other users’ traffic on a shared address would be a problem. | [ Check Dedicated Datacenter package sizes](https://proxyscrape.com/?ref=mtjmztk) |
| **Dedicated ISP** | Published range: **$1.65–$3.44 per IP per month**. The five-IP starter package was listed at **$17.20/month**, or **$3.44/IP**, with unlimited bandwidth. | Static IPs on consumer/residential ASN ranges hosted on server infrastructure. Advertised in **13+ countries**. Useful when you need an address to persist across sessions, but not a substitute for a rotating residential pool. | [ View Dedicated ISP package options](https://proxyscrape.com/?ref=mtjmztk) |
| **Mobile proxies** | Starting around **$7.50/GB** on small plans, with advertised bulk rates falling toward **$1.15/GB** on large monthly commitments. | Traffic routed through 3G/4G/5G cellular connections. Rotation can be controlled through connection settings or an API rotation link. It is generally bought for difficult targets, not cheap bulk requests. | [ Check Mobile proxy pricing](https://proxyscrape.com/?ref=mtjmztk) |
| **Google SERP API** | Priced as a separate data product rather than one of the proxy-only per-GB or per-IP packages. No current verified starting price is included here. | Returns search-engine results without you maintaining the proxy and parsing layer yourself. Compare the delivered-result cost with doing the job through proxies, not just the headline request price. | [ Explore ProxyScrape’s data products](https://proxyscrape.com/?ref=mtjmztk) |
| **Free proxy list** | Free. No commercial service-level agreement. | Publicly indexed open HTTP, HTTPS and SOCKS proxies. Expect short lifetimes, inconsistent response times and no guarantee that an address is still working when you use it. Suitable for learning or very low-stakes experiments, not a production pipeline. | [ Explore ProxyScrape’s free tools](https://proxyscrape.com/?ref=mtjmztk) |

The single most important pricing detail is that **$1.15/GB is an advertised starting rate, not the price of a 5 GB or 10 GB bundle**. A buyer who multiplies a small test by $1.15 can badly underestimate the first invoice.

The same care applies to datacenter prices. “From $0.02 per IP” tells you the entry point for Premium shared proxies; it does not mean every dedicated IP, country, bandwidth allowance or contract length costs $0.02. Dedicated datacenter and ISP lines are sold per IP and cost much more per address.

## The free trials are good. The free proxy list is a different product.

ProxyScrape has three things that are easy to confuse.

The **Premium Datacenter free trial** is the most generous. The official trial page offers:

- 7 days of access
- 100 shared IPv4 datacenter proxies
- 10 GB of bandwidth
- 10 concurrent connections
- One IP-authentication slot
- HTTP and SOCKS5
- No credit card required

Ten concurrent connections and 10 GB are real limits, so this is for validating a workload, not running a production scrape for free. The official trial page displays an average response time of **375 ms**, but that is a vendor figure. Measure your own destinations.

The **residential trial costs $1 for 1 GB**. It is inexpensive enough that you should use it to test successful-page rate, response size and retries on your actual targets. One gigabyte can disappear quickly if you fetch images, scripts, video or other heavy assets.

The **free proxy list** is what many people still associate with the ProxyScrape name. The company began in 2018 as a free tool for finding and checking public proxies, and that origin explains its audience. It does not make public list addresses comparable to paid residential IPs. Public lists commonly suffer from dead addresses, slow responses and heavy reuse. One third-party review reported that roughly one address in three worked in its September 2026 checks; treat that as a directional observation, not a guaranteed success rate.

There is also a contractual catch for free access. ProxyScrape’s terms state that trials, promotional access, complimentary credits and similar free services are provided at its discretion. They do not create a contractual entitlement to continued access, and free access can be limited, suspended or withdrawn. That is standard protective language, but it reinforces the point: use a trial to make a purchase decision, not as infrastructure you assume will remain available.

## December benchmark results change the recommendation

Third-party performance matters here because ProxyScrape’s advertised uptime is not the same thing as a successful response from your target website.

ProxyPerf’s December 2026 tests produced sharply different results for residential and datacenter proxies:

| Metric | Residential proxies | Datacenter proxies |
| --- | ---: | ---: |
| Reliability | **52.0%** | **99.6%** |
| Reliability peer comparison | Ranked **12th of 14**; peer median **93.2%** | Ranked **8th of 12**; peer median **99.7%** |
| Download speed | **11.2 Mb/s** | **50.2 Mb/s** |
| Speed peer comparison | Ranked **12th of 14**; peer median **17.7 Mb/s** | Ranked **9th of 12**; peer median **60.3 Mb/s** |
| Latency | **1,893 ms** | **475 ms** |
| Latency peer comparison | Ranked **12th of 14**; peer median **1,309 ms** | Ranked **6th of 12**; peer median **524 ms** |
| Requests in the test | **1,940 total; 1,009 successful; 931 failed** | **8,545 total; 8,512 successful; 33 failed** |

The residential reliability figure is especially significant because the collapse was sudden. From June through November, ProxyScrape’s measured residential reliability stayed between **95.7% and 99.5%**. It then dropped to **52.0%** in December, a reported month-on-month decline of **47.7%**. That is why an older review saying “ProxyScrape worked reliably in my tests” may be accurately describing an earlier month while giving you poor guidance for a purchase made now.

Residential speed also remained below the peer median. Latency had improved from **1,885 ms in May** to **1,526 ms in October**, then rose to **1,893 ms in November** and stayed there in December. A latency of 1.893 seconds before your scraper’s own processing time is painful for workloads with tight request budgets, although it may be acceptable for asynchronous jobs with generous timeouts.

Datacenter performance tells a much better story. Reliability was **99.6%**, described as stable and suitable for longer unattended jobs. The series moved from **100.0% in October** to **94.2% in November**, then recovered to **99.6%** in December. Download speed declined from **57.0 Mb/s in October** to **53.5 Mb/s in November** and **50.2 Mb/s in December**, so it was not improving either. Latency ended at **475 ms**, slightly above October’s **451 ms** but below the peer median.

These results do not prove that every customer will receive the same performance. They came from a specific benchmark setup, location and workload, and residential tests can be affected by gateway routing and exit availability. They do show why you should not extrapolate from the datacenter trial to residential performance, or vice versa.

ProxyPerf’s composite residential score placed ProxyScrape **6th of 14**, with **63/100**, despite those poor December component rankings. The datacenter index score was **80/100**, ranked **8th of 12**. Do not read “6th” as evidence that its December residential success rate was strong; the raw reliability, speed and latency figures are more useful for predicting what your job will experience.

## Refunds and traffic expiry deserve more attention than the discount banner

ProxyScrape’s refund policy is narrow. The consistently reported terms are:

- Request a refund within **three days** of purchase.
- Use no more than **1 GB** of traffic.
- The refund route is limited to purchases paid by **card or PayPal**.

That is not a generous “try the full bundle and decide later” guarantee. If you buy 100 GB and use 3 GB before discovering that your target blocks the exits, you should not assume you qualify for a refund. A provider’s support team may handle an individual case differently, but you should not budget on that outcome.

The practical response is simple: **do not use the $1 trial and the refund policy for the same purpose**. Use the $1 trial to learn whether the product works. Buy the 5 GB or 10 GB package only after that test. Keep an eye on traffic during the first day so you do not accidentally exceed 1 GB while troubleshooting a misconfigured scraper.

Standard residential bundles expire after **30 days**, including unused traffic. This changes their effective price. A 10 GB bundle costs $28.50 whether you consume all 10 GB or only 2 GB. If you use 2 GB before expiry, your effective cost is **$14.25 per used GB**, not $2.85.

Non-expiring traffic avoids that waste but costs more at the captured prices. The 10 GB non-expiring option at **$38** costs **$9.50 more** than the standard $28.50 bundle. That premium makes sense if you expect to stretch 10 GB across several months. It makes little sense for a steady job that consumes the allowance every month.

There was a **BFPROXY30** Cyber Monday offer for 30% off products, capped at $1,000 in savings. Its published expiry was **November 30, 2026 at 23:59 UTC**. It is not a current offer on December 23, so do not plan a purchase around it or pay a higher package price in the hope that it will apply. No active sitewide replacement code is verified here.

## One workload, priced honestly

Consider monitoring **50,000 product pages per day**, or **1.5 million page loads per month**. If your checker retrieves an average of **400 KB through the proxy** for each page, including the assets it actually downloads, monthly traffic is approximately:

**1,500,000 × 400 KB = 600 GB.**

At the advertised **$1.15/GB** starting residential rate, 600 GB would arithmetically cost **$690** before tax or discounts. That calculation is only valid if your quote or package actually provides that per-GB rate. You cannot assume you can buy six 100 GB bundles at the $1.15 rate: the captured 100 GB bundle price was **$2.20/GB**, or **$220** each. Six of those would cost **$1,320** and provide 600 GB valid for 30 days. A larger monthly commitment may price differently, which is why you need the actual tier quote before comparing.

The datacenter alternative is far cheaper per IP, but cheap requests are not useful if the retailer refuses datacenter addresses. On defended retail sites, datacenter IPs are usually the first category to encounter blocks or additional challenges. For price monitoring on such sites, residential traffic can be the rational choice despite the higher invoice. For an API, documentation site or public endpoint that does not distinguish aggressively between datacenter and household visitors, paying residential prices may be unnecessary.

Also calculate retries. If only half your requests succeed and each retry consumes traffic, your effective cost per useful page rises quickly. A service charging twice as much per GB but succeeding consistently can cost less overall. December’s **52.0% residential benchmark reliability** is a reason to measure this yourself, not a prediction that your own success rate will be exactly 52%.

Before buying a large package, measure:

1. Successful responses from your real targets, using the same geography and session behavior you plan to deploy.
2. Average bytes transferred per **successful** result, including retries and assets.
3. Latency distribution, not just an average. Look at timeouts and slow tails as well.
4. Ban and challenge rates over at least a full work cycle, since a short test can catch a clean IP pool.
5. Effective cost per accepted page or record.

For residential jobs, this is a stronger buying process than comparing advertised IP counts.

## Pool size, targeting and IP sourcing: what is solid and what is not

ProxyScrape currently markets **120M+ residential IPs in 195+ countries**. That is an advertised pool figure, not a guarantee that 120 million addresses are available to your account at one moment.

Its documentation has also stated a smaller figure: approximately **55 million residential IPs**, with at least **300,000 online at any time**. Those figures can coexist if one describes total observed or accumulated addresses and the other describes a narrower pool definition, but the difference has not been explained clearly enough in the reviewed material to treat either number as a precise capacity measurement. Older reviews citing 55 million and newer reviews citing 120 million are not necessarily describing different networks on different days.

The country coverage is broad enough for most multi-country projects, but country count tells you nothing about exit depth in the countries you need. A million addresses in aggregate can still leave a small pool for a particular city and ISP. During your $1 test, run checks by the locations and ASNs you actually intend to buy.

On targeting and sessions, the useful verified points are:

- Residential targeting extends to **city and ASN** level.
- Standard sessions can be rotating or sticky.
- Sticky residential sessions last up to **120 minutes**.
- Unlimited Residential sessions are advertised for up to **12 hours**.
- HTTP and SOCKS5 are supported; SOCKS5 with UDP is specifically noted for relevant higher-tier usage in the product material.
- Paid plans advertise unlimited concurrent connections, with trial connections capped separately.
- Dashboard tools include proxy-list export, country filtering, usage visibility and IP authentication. A browser extension and user/password authentication are also available in the product ecosystem.

For sourcing, ProxyScrape says residential addresses come through partnerships and user consent. It does not name the partners, SDK or bandwidth-sharing application in the product-page statement reviewed. That limits how independently you can verify the exact acquisition chain.

A sourcing review nevertheless classified ProxyScrape’s sourcing check as **Clear, high confidence**, and found no defensible evidence that it operated a bandwidth-sharing SDK or distributed software turning end-user devices into exits. Synthient similarly reported finding no such evidence and therefore did not assign an SDK risk score. Those are more reassuring than an unsupported “100% ethical” slogan, but they are not the same as naming and auditing every supplier.

IPinfo’s June 2026 residential-proxy research placed ProxyScrape **third by observed IP count** in its dataset, at roughly **7%**, behind NetNut at about **20%** and 711Proxy at about **8%**. That is third-party dataset share, not proof that 7% of all residential proxies worldwide belong to ProxyScrape. It does support the idea that ProxyScrape’s network is substantial in real-world observations rather than purely a marketing list.

## Company, support and reputation

ProxyScrape is operated by **Thib BV**, a Belgian company registered under **0749.716.760**, with its address listed as Brugstraat 18/101, 2812 Mechelen, Belgium. The commercial company dates its own founding to **2018** and became established as a company in **2020**, when its first paid datacenter products appeared. It should not be confused with an unrelated 2009 tool that happened to share a name.

Registration and payment are relatively light-touch. You can sign up and purchase without an upfront identity document, although ProxyScrape may request ID later. Card, PayPal and cryptocurrency payments have been reported as accepted; refund eligibility still differs by payment method, so crypto is not a good choice if your main concern is getting money back.

The official trial page displays **4.8/5 based on 1,200+ verified reviews** and “30K+ users.” Those are figures presented on ProxyScrape’s own page and should be treated as vendor-displayed reputation metrics. Public ratings found elsewhere were inconsistent and sometimes referred to small samples, such as **5.0 from six Chrome Web Store ratings** for ProxyScrape’s browser extension. An extension rating says very little about residential proxy reliability.

The advertised **99.9% uptime** and 24/7 human support are also vendor statements. They do not override the December residential benchmark, and uptime is not a guarantee that a target website accepts your request. For support-sensitive purchases, send a pre-sale question about your country, ASN and refund scenario before ordering. A specific written answer is more useful than a generic uptime badge.

## Which ProxyScrape plan fits which job?

**Choose Premium Datacenter if your targets tolerate server IPs and you want inexpensive, high-throughput infrastructure.** The December numbers support considering it: 99.6% reliability, 50.2 Mb/s download speed and 475 ms latency. Start with the no-card seven-day trial and test whether the destination blocks shared datacenter addresses.

[👉 Run ProxyScrape against your own workload with the free datacenter trial](https://proxyscrape.com/premium-free-trial?ref=mtjmztk)

**Choose Rotating Residential for defended websites, geo-specific checks and jobs that need household-ASN addresses.** Do not buy it solely on the $1.15/GB headline. Begin with 1 GB for $1, then purchase the smallest 30-day package that matches measured consumption. Avoid large bundles until the December residential reliability drop has been disproved by your own tests.

[👉 Start with ProxyScrape’s residential products](https://proxyscrape.com/?ref=mtjmztk)

**Choose Unlimited Residential only after calculating bandwidth and session behavior.** It removes per-GB anxiety, which can be valuable for sustained pipelines, but a bandwidth cap limits throughput. A low-Mbps plan with unlimited gigabytes is not equivalent to an unrestricted high-speed connection. Its long sessions also do not make it ideal for targets that block an address after a small number of requests.

**Choose Dedicated Datacenter when IP isolation matters.** Shared proxies expose you to reputation problems created by other customers. Dedicated IPs cost more and do not automatically look residential, but they give you a cleaner ownership boundary and an address you can monitor yourself.

**Choose Dedicated ISP when you need persistence plus a residential-looking network identity.** It is static by design. For account-adjacent workflows that require consistent location, that can be more useful than aggressive rotation. For rotating through thousands of addresses, buy a rotating product instead.

**Choose Mobile for narrow cases where cellular exits justify the cost.** At $7.50/GB on starter plans, mobile traffic can be prohibitively expensive for bulky page retrieval. It is easiest to justify when smaller mobile bundles solve blocks that cheaper residential or datacenter traffic cannot. Also avoid loading heavy assets through it.

## When another provider is the better buy

ProxyScrape’s **$28.50 for 10 GB** is below the **$40 market median** reported in a 30-provider comparison on November 3, 2026, and only seven of the 30 providers charged less at that basket size. That makes small residential bundles competitively priced. It does not make ProxyScrape cheapest in every scenario.

Look elsewhere if your top priority is **non-expiring traffic without a price premium at every tier**. DataImpulse is frequently positioned around non-expiring residential traffic and can be a closer comparison for irregular workloads. Compare effective cost at your expected monthly usage, not only the headline per-GB rate.

Choose a larger managed provider such as **Oxylabs, Bright Data or Decodo** if you value managed scraping tools, broader enterprise support and more extensive independent performance history over minimum entry cost. They can cost more and still be the better purchase when engineering time and failed jobs are expensive. For very small jobs, their onboarding and package structure may be unnecessary.

Proxy-Seller is worth comparing if you are focused on low residential per-GB rates at specific volumes, but make sure you are comparing like plans: pay-as-you-go, expiring monthly bundles and non-expiring traffic are not interchangeable products.

ProxyScrape also sits comfortably between free public lists and enterprise platforms. It gives small developers a low-cost paid entry point, multiple proxy types in one dashboard and public starting prices. What it does not provide is a reason to skip testing.

## Bottom line

ProxyScrape is worth shortlisting, with a different level of confidence for each product.

Its **datacenter proposition is strong on price and backed by good December benchmark results**. The 100-proxy, 10 GB, seven-day trial is the best place to start, and it gives you enough room to learn whether shared datacenter IPs survive on your targets.

Its **small residential packages are affordable relative to the market**, especially the $1 test and $28.50 10 GB bundle. The value deteriorates when traffic expires, when you need non-expiring traffic, or when your application needs consistently high success rates. December’s **52.0% residential reliability** is too serious to ignore, even though it followed five months between 95.7% and 99.5%.

Buy only after measuring your own destination. Keep the first residential commitment small, account for the 30-day expiry, and do not rely on a three-day, 1 GB refund window to rescue an unsuitable package.

[👉 Open ProxyScrape, run the free or $1 test, and compare the actual checkout package you need](https://proxyscrape.com/?ref=mtjmztk)
