# Netwerk website v0

Static site with no build step and no server. Upload the whole folder as is.

## Files
- `index.html`: landing page
- `ecosystem.html`: drill-down (Ecosystem → 2W EV → Battery pack → BMS knowledge graph) and Impact analysis (`ecosystem.html#impact`)
- `city.html`: Energy city
- `explorer.html`: 3D battery value-chain explorer
- `vendor/`: bundled three.js r128 for the 3D explorer

## Deploy on Cloudflare Pages (free)
1. Create a GitHub repository and upload these files to it, keeping the `vendor/` folder.
2. In Cloudflare: Workers & Pages → Create → Pages → Connect to Git. Pick the repository.
   Framework preset: None. Build command: leave empty. Output directory: `/`.
3. Deploy, then test on the temporary `*.pages.dev` address.
4. Custom domains → add `netwerk.co.in` and `www.netwerk.co.in`. Add the DNS records Cloudflare shows at your registrar.
   Keep the existing MX records so contact@netwerk.co.in keeps working.

## Before going public
- The request-access form opens the visitor's email app. Swap it for Tally or Formspree to collect sign-ups in one place.
- Add a privacy policy and terms of use.
- Company names come from public sources and are tagged by confidence. Review every node before launch.
- Impact scores mix sourced facts with Netwerk estimates, labelled on every factor. Replace estimates with verified data as you collect it.

## Editing data
- Knowledge graph nodes: the `E` array near the top of the script in `ecosystem.html`.
- Impact inputs: the `I` (exposure) and `O` (opportunity) objects in the impact section.
- Sources: the `U` object.
