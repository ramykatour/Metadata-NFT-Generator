# NFT Metadata Generator (Single Image)

A single HTML page that writes the metadata JSON for an NFT collection where every token uses the same image. Fill in the form, click **Generate Metadata**, and download the whole set as a ZIP of numbered `.json` files.

No build step, no server, nothing installed. It runs entirely in the browser.

## Use it

1. Open `nft.html` in a browser (a connection is needed the first time, the ZIP helper scripts come from CDNs).
2. Fill in the form:
   - **Collection Name**: becomes the `name` of every token, as `<Collection Name> #<number>`.
   - **Base Description**: prefixed to the description of every token.
   - **Image URL**: used as the `image` of every token. The same value for all of them, which is the point of "single image".
   - **Number of NFTs to generate**: 1 to 10000.
   - **Trait Types**: comma separated, for example `Background,Type,Rarity`.
   - **Possible Values**: one group per trait type, comma separated, with `|` between the values of a group, for example `Red|Blue|Green,Standard|Rare,Common|Epic`.
3. Click **Generate Metadata**. Progress is shown on the page.
4. Click **Download All as ZIP** to get `nft_metadata.zip`, containing a `metadata/` folder with `1.json` to `<n>.json`.

## What a generated file looks like

```json
{
  "name": "FiraChain NFTs #1",
  "description": "Unique digital collectible on the FiraChain blockchain. Each NFT represents special access and rewards. This is NFT #1 in the collection.",
  "image": "https://yourdomain.com/images/nft-image.png",
  "attributes": [
    { "trait_type": "Background", "value": "Blue" },
    { "trait_type": "Type", "value": "Standard" },
    { "trait_type": "Rarity", "value": "Common" }
  ]
}
```

## Things worth knowing

- Attribute values are picked at random with `Math.random()` in the page, one per trait type, uniformly across the values you list. There is no weighting, so this does not give you controlled rarity, and two runs give different results.
- If a trait type has no matching values group, that trait is skipped for every token.
- The image URL is copied as typed. It is not checked, so make sure it resolves before you upload the metadata.
- Nothing is uploaded anywhere: the JSON is built in the page and the ZIP is assembled locally.
