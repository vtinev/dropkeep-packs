# Contributing to PriceWatch Source Packs

Thank you for sharing your store configurations with the PriceWatch community.

## How to add or update a pack

1. **Build and test in PriceWatch**
   - Go to **Sources → Add a source** in your PriceWatch instance.
   - Use **Preview products** to verify that product titles, links, and prices parse cleanly.
   - Export the store(s) as a `.pricewatch.json` file.

2. **Place the file under `packs/`**
   - Name the file `packs/<pack-id>.pricewatch.json` (lowercase letters, digits, and hyphens).
   - Keep `id` values stable when updating an existing pack so users who re-import it update their stores instead of creating duplicates.

3. **Update the README**
   - Add or update your pack's row in the **Available packs** table in `README.md`.

4. **Check privacy and licensing**
   - Do not include personal cookies, API keys, tokens, or account-specific URLs.
   - Set `"license"` in the pack JSON (MIT is preferred).

5. **Open a pull request**
   - Fill out the pull request template, including the date you last tested the pack against the live site(s).
