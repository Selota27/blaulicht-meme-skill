---
name: meme
description: Automates creating Blaulicht Finance memes in Canva. Takes one or more Instagram post URLs with meme texts, scrapes videos via Apify, uploads them to Canva, and updates pages with videos as smartly cropped backgrounds plus custom text overlays. Supports batch mode with multiple memes at once. Use this skill when the user says /meme or wants to add memes to the Blaulicht Finance Canva design from Instagram posts.
---

# Blaulicht Finance Meme Creator

Creates meme pages in the Blaulicht Finance Canva design from Instagram video posts.

## Usage

**Single meme:**
```
/meme <instagram_url> <meme text>
```

**Multiple memes (batch mode):** Separate each meme with `---`
```
/meme <instagram_url_1> <meme text 1>
---
<instagram_url_2> <meme text 2>
---
<instagram_url_3> <meme text 3>
```

Examples:
```
/meme https://instagram.com/p/ABC123 POV: wenn der Chef fragt wo du warst
```
```
/meme https://instagram.com/p/ABC123 POV: wenn der Chef fragt wo du warst
---
https://instagram.com/p/DEF456 POV: Montag morgen um 5 Uhr aufstehen
---
https://instagram.com/p/GHI789 Der Moment wenn die Schicht endlich vorbei ist
```

## Arguments

Parse the arguments to extract one or more meme entries:
1. Split the input by `---` to get individual meme entries
2. For each entry, extract:
   - **Instagram URL** - the URL containing instagram.com
   - **Meme Text** - everything after the URL

## Constants

- **Canva Design ID:** `DAHEhS3HIfA`
- **Canva Design URL:** `https://www.canva.com/design/DAHEhS3HIfA/yPfea67ztvRej4Hx7qt15g/edit`
- **Logo Asset ID:** `MAFa1PuX82Q` (Blaulicht Finance logo, already on template pages)
- **Local Download Path:** `/Users/selota27/Documents/Claude Marketing/Blaulichtfinance/`
- **Canva Page Size:** 1080 x 1350 pixels

## Workflow

For each meme entry, execute these steps. When in batch mode, process all memes and use a single editing transaction for all Canva changes. Report status after each major step.

### Step 1: Scrape Video(s) from Instagram

Use Apify's Instagram Post Scraper to get video URLs. In batch mode, you can scrape all URLs in one Apify call.

1. Call `mcp__Apify__call-actor` with:
   - **actor:** `apify/instagram-post-scraper`
   - **input:**
     ```json
     {
       "username": ["<instagram_url_1>", "<instagram_url_2>", ...],
       "resultsLimit": 1,
       "dataDetailLevel": "detailedData"
     }
     ```
2. Extract from each result:
   - `videoUrl` - the video download URL
   - `dimensionsWidth` and `dimensionsHeight` - the original video dimensions (e.g. 1080x1920)

If a post has no video (only an image), skip it and inform the user.

### Step 2: Download Video(s) Locally

Instagram CDN URLs are temporary. Download each video:

```bash
curl -L -o "/Users/selota27/Documents/Claude Marketing/Blaulichtfinance/meme_<sanitized_name>.mp4" "<videoUrl>"
```

Sanitize the filename from the Instagram post caption or username (lowercase, underscores, no special chars).
Verify each file downloaded successfully (check file size > 0).

### Step 3: Upload to Temporary Public Hosting

Canva needs publicly accessible URLs. Upload each video to tmpfiles.org:

```bash
curl -F "file=@<local_path>" https://tmpfiles.org/api/v1/upload
```

The response JSON contains a URL like `https://tmpfiles.org/12345/filename.mp4`.
Convert it to a direct download URL by inserting `/dl/` after the domain:
`https://tmpfiles.org/dl/12345/filename.mp4`

### Step 4: Upload Asset(s) to Canva

For each video, call `mcp__c7f99506-fbdd-4df5-bbb6-f81965ce9cce__upload-asset-from-url` with:
- **design_id:** `DAHEhS3HIfA`
- **url:** the tmpfiles.org direct download URL
- **title:** a descriptive name like "Meme_<topic>"

Save each returned `asset_id`.

### Step 5: Smart Video Cropping Calculation

For each video, calculate the optimal crop position to:
1. **Fill the page width** (1080px) while maintaining aspect ratio
2. **Crop out the original Instagram text** which is typically in the top ~20-25% of the video

**Calculation method:**

Given original video dimensions `videoWidth` x `videoHeight`:

```
# Scale video to fill the page width
scaleFactor = 1080 / videoWidth
scaledWidth = 1080
scaledHeight = videoHeight * scaleFactor

# The Instagram text overlay is typically in the top 20-25% of the video.
# We crop it out by shifting the video up (negative top value).
# The amount to crop from top = ~22% of the scaled video height.
cropFromTop = scaledHeight * 0.22

# Position: shift up to hide the text area at top
top = -cropFromTop
left = 0

# The video keeps its scaled dimensions
width = scaledWidth
height = scaledHeight
```

**Example for a 1080x1920 video:**
- scaleFactor = 1080/1080 = 1.0
- scaledHeight = 1920
- cropFromTop = 1920 * 0.22 = 422
- Result: top=-422, left=0, width=1080, height=1920

**Example for a 720x1280 video:**
- scaleFactor = 1080/720 = 1.5
- scaledHeight = 1280 * 1.5 = 1920
- cropFromTop = 1920 * 0.22 = 422
- Result: top=-422, left=0, width=1080, height=1920

This ensures:
- The video content (people, action, scenery) fills the visible page area
- The original Instagram POV text at the top is cropped away
- The Blaulicht Finance custom text overlay replaces it

### Step 6: Update Pages in Canva

1. Call `mcp__c7f99506-fbdd-4df5-bbb6-f81965ce9cce__start-editing-transaction` with design_id `DAHEhS3HIfA`
   - Save the `transaction_id`

2. Find the target page(s) to update. Look at the existing pages from the transaction response:
   - If the text on a page already matches the meme text, update that page
   - Otherwise, find a page with an existing video fill element that can be updated

3. For each meme, use `mcp__c7f99506-fbdd-4df5-bbb6-f81965ce9cce__perform-editing-operations` with operations:

**Replace the video fill** with the new asset using the calculated smart crop values:
```json
{
  "type": "update_fill",
  "element_id": "<fill_element_id>",
  "asset_type": "video",
  "asset_id": "<uploaded_asset_id>",
  "alt_text": "<meme description>"
}
```

**Reposition the video** to crop out original text:
```json
{
  "type": "position_element",
  "element_id": "<fill_element_id>",
  "top": <calculated_top>,
  "left": <calculated_left>
}
```

**Resize the video** to fill the page:
```json
{
  "type": "resize_element",
  "element_id": "<fill_element_id>",
  "width": <calculated_width>,
  "height": <calculated_height>,
  "preserve_aspect_ratio": false
}
```

**Update the text** with the meme text:
```json
{
  "type": "replace_text",
  "element_id": "<text_element_id>",
  "text": "<meme_text>"
}
```

In batch mode, combine all operations across pages into as few `perform-editing-operations` calls as possible.

### Step 7: Commit and Report

1. Show the thumbnail preview(s) to the user
2. Ask user to confirm before committing
3. Call `mcp__c7f99506-fbdd-4df5-bbb6-f81965ce9cce__commit-editing-transaction` with the transaction_id

4. Report success:
   - Confirm which pages were updated
   - Provide the Canva link: https://www.canva.com/design/DAHEhS3HIfA/yPfea67ztvRej4Hx7qt15g/edit
   - In batch mode, list all created/updated pages

## Error Handling

- If Apify fails or times out: inform the user, suggest checking the Instagram URL
- If a post has no video: skip it, inform the user, continue with remaining memes
- If tmpfiles.org upload fails: try file.io as fallback (`curl -F "file=@<path>" https://file.io`)
- If Canva operations fail: cancel the transaction and inform the user
- Always clean up: if a transaction was started but something fails, cancel it with `cancel-editing-transaction`
- In batch mode: if one meme fails, continue with the others and report which ones failed

## Notes

- The smart crop calculation assumes Instagram text overlays are in the top ~22% of the video. If text is still visible after cropping, increase the crop percentage slightly (e.g., 0.25 or 0.28).
- The Blaulicht Finance logo is already on template pages, so it is preserved automatically.
- tmpfiles.org URLs expire after ~60 minutes, but that's fine since we only need them long enough to upload to Canva.
- In batch mode, all Canva edits happen in ONE transaction for efficiency.
