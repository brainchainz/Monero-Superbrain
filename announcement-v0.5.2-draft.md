# Monero SuperAtomic v0.5.2: Update Announcement (DRAFT)

**SuperAtomic v0.5.2 is now live.** This release upgrades the swap engine to Eigen ASB 5.0.5 and brings several reliability fixes for makers and takers.

## What's new

- **Swap engine updated to Eigen ASB 5.0.5** (from 5.0.2), including our SuperAtomic patches (1% developer tip, raised-minimum indicator).
- **Monero connection fix:** the engine no longer stalls when a Monero node closes an idle connection.
- **Bitcoin block height fix:** block height no longer stops advancing when the first Electrum server reports an old chain tip. Confirmations and timelocks are now based on the highest tip reported by the Electrum servers.
- **Cleaner quotes for takers:** the engine now quotes only amounts it can actually set up, so takers no longer hit "anti-spam deposit too small" errors. If the quoted minimum is above your configured minimum, the Current Offer card shows it was raised by the engine so refunds stay affordable.
- **Rendezvous reliability:** registrations renew with an enforced 2-hour minimum TTL.
- **Apollo-compatible:** fully compatible with takers using the new on-chain swap backup ("Backup data on chain"), which becomes default-on for takers on new swaps. Makers don't need to do anything.

## Backup before you update: important

**Back up your wallet from the dashboard before updating.** After this update the swap database cannot be opened by older versions, so **downgrading is not possible**. Backups taken before the update restore into this version; backups taken after the update cannot be restored into older versions.

## How to update

Update from the community app store (Umbrel: App Store > your installed store > Monero SuperAtomic > Update), or add the store with:

```
https://github.com/brainchainz/Monero-Superbrain
```

## Notes

- The 1% developer tip setting is unchanged.
- After updating, verify the dashboard shows the new engine version and that your maker is serving quotes. If the Current Offer doesn't appear shortly after the update, restarting the app once resolves it.
