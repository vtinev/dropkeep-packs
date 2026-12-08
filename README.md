# Dropkeep Source Packs

Community-maintained source packs for [Dropkeep](https://github.com/vtinev/dropkeep). Pick any pack below to add stores to your Dropkeep installation, or contribute your own.

## Available packs

| Pack | Country | File | Description |
| --- | --- | --- | --- |
| **Bulgaria** | BG | [`packs/bulgaria.dropkeep.json`](packs/bulgaria.dropkeep.json) | Bulgarian retailers, secondhand marketplaces, store promotions, and property listings. Works over plain HTTP; the Facebook sources need your own session cookie. Tested 2026-12-08. |

## How to install a pack

**From a link (recommended).** In Dropkeep, open **Sources**, click **Add from link** and paste this repository's address:

```
https://github.com/vtinev/dropkeep-packs
```

Pick the pack, review the stores and confirm. Packs added this way show where they came from and get a **Refresh** button: Dropkeep checks the link once a day and shows **Update available** when the pack changes. Refreshing updates the stores you installed, adds stores that are new to the pack switched off, and keeps any store the pack drops. **Restore previous rules** undoes a refresh. You can also paste a link straight to one pack file.

**From a file.** Open the pack file from the table above, click **Download raw file**, then in **Sources** click **Import file** (or drop the `.dropkeep.json` file onto the page). Packs imported from a file do not refresh.

All stores start switched off, so you can enable only the ones you want.

Adding from a link needs a Dropkeep release newer than 0.2.0.

## Contributing a pack

Contributions for new countries, retailers, and fixes to existing packs are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the file format, guidelines, and pull request checklist.

## Responsible use

Store names belong to their respective owners. Dropkeep and these community packs are independent of those stores. Follow each site's terms and applicable local law.

## License

MIT - see [LICENSE](LICENSE).
