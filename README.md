# buyvm bitcoin: Does BuyVM Take BTC, Which Other Coins Work, and What Does a Slice Cost? (Checkout Walkthrough + Full Plan Table)

Yes, BuyVM takes Bitcoin at checkout. Bitcoin runs through a BTCPay Server option that also handles Litecoin and Dogecoin, and a second option labelled for XMR, SHIB and ETH goes through Cryptomus. The entry price is **$24/year for a 512 MB KVM slice**, or **$3.50/month for 1 GB with 20 GB of SSD**.

Two facts worth having before you pay anything. Crypto orders at BuyVM are **non-refundable**, while card and PayPal orders can be refunded within 3 days. And USDT and USDC are not on the accepted list, which surprises people who assume every host takes stablecoins by now.

Below: the full slice line-up and what each one costs, the exact coin and gateway combinations, a checkout walkthrough that avoids the usual ways crypto payments go wrong, and the cases where you should pay with a card instead.

## Quick pick

> Most readers searching "buyvm bitcoin" want a small, cheap VPS they can pay for privately. Take the **Slice 512 at $24/year** (512 MB RAM, 10 GB SSD) if it is a personal VPN node, a small static site, or a jump box. Step up to the **Slice 1024 at $3.50/month** only when you actually need 1 GB of RAM for Docker, a database, or a couple of Node processes.
>
> 👉 [Check current slice stock and crypto checkout options](https://my.frantech.ca/aff.php?aff=7343)

Stock is the reason for that link rather than a plan-specific one. BuyVM slices sell out regularly, and a plan that is unavailable today is often back within days.

## BuyVM KVM slices: full plan and price table

All prices in USD, taken from BuyVM's KVM slice page and cross-checked against a September 2026 third-party price listing. Every plan is a self-managed KVM slice with a DirectAdmin licence included and access to 100+ OS templates through the Stallion control panel.

| Plan | RAM / vCPU | SSD storage | Price | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| KVM Slice 512 | 512 MB / 1 vCPU | 10 GB | $24.00/yr (≈$2.00/mo) | Annual | [Order the 512 MB slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 1024 | 1 GB / 1 vCPU | 20 GB | $3.50/mo | Monthly | [Order the 1 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 2048 | 2 GB / 1 vCPU | 40 GB | $7.00/mo | Monthly | [Order the 2 GB slice](https://my.frantech.ca/aff.php?aff=7343) |

Third-party price trackers still list a 128 MB KVM entry point at $25/year. Treat it as intermittent stock rather than a dependable first purchase, and confirm the configuration on the order page before you send coins, because the slice line gets revised more often than the marketing pages do.

Add-ons are priced separately and stack on top of the base plan:

| Add-on | Price | Notes |
| --- | --- | --- |
| Block Storage Slab | $1.25/mo per 256 GB | Moves between services in the same facility without a reboot |
| DDoS filtering | $3.00/mo per protected IP | Standard protection is included; this is the upgraded tier |
| Automatic backups | 10% of the instance base price, or $0.50/mo on 512 MB and 1 GB plans | Paid add-on on all slices |
| DirectAdmin licence | Included | Restricted to BuyVM IP addresses only |

## Which coins BuyVM actually accepts

Two checkout modules, two different coin lists. This is the part most guides get wrong, because they copy the terms of service instead of the payment page.

| Coin | Gateway | What to select at checkout |
| --- | --- | --- |
| BTC | BTCPay Server | "Cryptocurrency (BTC, LTC, DOGE)" |
| LTC | BTCPay Server | Same option |
| DOGE | BTCPay Server | Same option |
| ETH | Cryptomus | "Cryptocurrency (XMR, SHIB, ETH, etc)" |
| XMR, SHIB, others | Cryptomus | Same option; the full coin list appears on the Cryptomus invoice |

USDT and USDC do not appear in BuyVM's official payment documentation. If a stablecoin transfer is non-negotiable for you, this is not the host.

One wrinkle that wastes people's time: BuyVM's terms of service still name CoinPayments as the crypto gateway, and older reviews repeat that. Live checkout shows BTCPay Server and Cryptomus instead. If you go looking for a CoinPayments invoice and cannot find one, nothing has gone wrong. Payment is per invoice, so each order generates its own amount and its own window.

Ownership has moved too. The terms state BuyVM was acquired by Cloudzy on 6 January 2025, which is a reasonable explanation for documentation lagging behind the checkout flow.

## How to pay for a BuyVM slice with Bitcoin

The sequence matters more than the clicking, because a crypto payment sent on the wrong network or after the window closes is not recoverable by support.

1. **Pick an in-stock product.** Go to the store, choose a KVM slice, and confirm the price and configuration on the order form. Out-of-stock plans do not show a working order button.
2. **Register with a real name and residential address.** BuyVM's terms require the registration details to match the payment method. New accounts can sit in manual fraud review for up to 24 hours.
3. **Choose the crypto option at checkout.** Under payment details, select either the BTCPay Server line for BTC, LTC and DOGE, or the Cryptomus line for XMR, SHIB, ETH and others.
4. **Pick the coin and the network shown on the invoice.** Pay on that network only. BTC on the Bitcoin network, LTC on Litecoin, and so on. Sending on a different chain can lose the funds outright.
5. **Send the exact amount from a wallet you control.** The invoice converts your total into crypto at a rate that holds only for the payment window displayed on the page. Send less and the order will not clear; send from an exchange that batches withdrawals and the timing gets unpredictable.
6. **Keep the transaction ID.** If the invoice does not flip to paid, that hash is what support needs to trace it.

Skip the VPN when you order. BuyVM's terms treat ordering through a proxy or VPN as grounds for account removal, and the fraud check is exactly where that gets noticed.

## Where crypto buyers get stuck

**The plan you wanted is out of stock.** Slice availability rotates. Paying in crypto makes this worse, because you may have already moved funds for a plan that vanished between the store page and checkout. Confirm stock first, then generate the invoice.

**You sent the wrong amount.** Underpaying by a few thousand satoshis is the most common failure. Use the "copy amount" button on the invoice rather than typing a rounded figure.

**You paid after the window closed.** The invoice shows its own expiry; there is no blanket rule you can rely on across gateways. If the timer has run out, do not send anyway. Let it expire and generate a fresh invoice at the current rate.

**You want a refund.** Crypto and Alipay payments are non-refundable. Card and verified PayPal orders carry a 3-day refund window. If you are buying your first slice and are not certain the plan fits, pay by card or PayPal, test it for a day, and only move to Bitcoin once you know you are keeping it.

That refund asymmetry is the single most useful thing to know before choosing a payment method here. 👉 [Start with a card-eligible order if you want the 3-day window](https://my.frantech.ca/aff.php?aff=7343)

**You assumed the licence covers everything.** The bundled DirectAdmin licence only works on BuyVM IP addresses. Migrating the licence elsewhere is not permitted.

## What a BuyVM slice really costs

The headline numbers are honest, but the base price is not the whole bill once add-ons enter the picture.

- **Slice 512 on annual billing:** $24 for year one, $24 for year two. At $2/month equivalent, this is the cheapest way to get a real KVM slice with its own IPv4.
- **Slice 1024 on monthly billing:** $3.50/month, or $42 over a year. Annual billing is not the cheaper route here, so monthly gives you an exit every 30 days.
- **Slice 1024 with backups and a block storage slab:** $3.50 + $0.50 + $1.25 = $5.25/month. The add-ons add 50% to the plan price. If you only need the storage, buy the slab and skip the backup.
- **Slice 2048 with DDoS filtering:** $7.00 + $3.00 = $10/month per protected IP. Filtering is per IP, so a second protected IP doubles that line.

Two things to weigh before treating the 512 MB slice as free money. It runs 512 MB of RAM, which rules out most modern control panels and comfortable Docker use. And the annual commitment means the refund path is closed if you pay in crypto, so the effective risk on a $24 purchase is the full $24.

## When BuyVM is the wrong choice

BuyVM slices are unmanaged. You get a KVM container, an OS template, and a control panel for start/stop/reboot, IP management and usage graphs. Nobody is going to debug your stack for you. If you want a host that administers the server, this is the wrong product regardless of how you pay.

Other cases where you should close the tab:

- **You need USDT or USDC.** Not supported.
- **You need guaranteed same-hour provisioning from a fresh account.** The 24-hour fraud review can apply.
- **You need a plan that is definitely in stock today.** Availability moves.
- **You want a refund after paying in Bitcoin.** You will not get one.
- **You plan to order from a VPN or proxy.** That is a terms violation.

For a private, cheap, self-managed box paid in Bitcoin, Litecoin, Monero or Dogecoin, it does the job at a price few hosts match.

## FAQ

**Does BuyVM accept Bitcoin?**
Yes, through BTCPay Server at checkout, alongside Litecoin and Dogecoin.

**Does BuyVM accept Monero?**
Monero falls under the Cryptomus checkout option labelled "XMR, SHIB, ETH, etc". Confirm the coin list on the Cryptomus invoice before sending, because that module's full list is not printed on the BuyVM order page.

**Is there a discount for paying with crypto?**
No crypto discount is documented anywhere in BuyVM's public materials. The listed prices are the prices.

**Which network should I use for BTC?**
The Bitcoin network. Pay only on the network shown against the coin you select on the invoice. Cross-chain sends are unrecoverable.

**Can I pay with a card instead and switch later?**
Yes, and for a first order it is the safer sequence. Card and verified PayPal orders carry a 3-day refund; crypto orders do not.

## Choosing, and what to confirm before you send coins

Match the plan to the job rather than to the price list:

- Personal VPN, static site, monitoring node, jump host → **Slice 512, $24/year**.
- Docker, a small database, a mail server, a handful of low-traffic sites → **Slice 1024, $3.50/month**, billed monthly so you keep the exit.
- Multiple services plus headroom, or a storage VPS with a slab attached → **Slice 2048, $7.00/month**, and add the $1.25 block storage slab only if you actually need the space.

Before you hit the crypto checkout, confirm four things: the plan shows in stock, your account name and address match reality, the invoice amount is the exact figure on the page, and you are on the network the invoice names. Get those right and the payment clears without a support ticket.

👉 [Open the BuyVM store and pick a slice](https://my.frantech.ca/aff.php?aff=7343)
