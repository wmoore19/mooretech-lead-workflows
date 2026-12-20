# Find web design leads in a local business list

A blank website field is worth investigating. A business may already have a site under a different name. This small n8n workflow separates blank fields, social profiles and directory links so you can decide what to check first.

**[Try the free CSV preview](https://mooretechsolutionsllc.com/website-gap-finder?utm_source=github&utm_medium=referral&utm_campaign=website_gaps#demo)** · [Watch the 20-second example](https://mooretechsolutionsllc.com/find-web-design-leads?utm_source=github&utm_medium=referral&utm_campaign=website_gaps)

## Run the example

1. Download [website-gap-n8n.json](./website-gap-n8n.json) using GitHub’s Download raw file control.
2. In a new n8n workflow, choose **Import from File**. Review the manual trigger and two JavaScript nodes.
3. Execute the workflow. Look for four output rows, three with `review` set to true.

The workflow uses fictional listings and requires no credentials or external calls. The [sample CSV](./website-gap-finder.csv) contains the same inputs for the browser preview.

| Sample | Reason to check | Next step |
| --- | --- | --- |
| Moss Cafe | Blank website | Search the name and address together. |
| Juniper Bikes | Instagram profile | Look for a domain in the profile. |
| Bay Plumbing | Directory link | Check the company’s listing for a website. |
| Elm Studio | Other domain | Set aside for this review. |

## Use a list you control

Replace the fictional node with a source that supplies one item per business with Business and Website fields. Keep customer data and credentials out of public issues. Your n8n instance handles any data you supply.

The example checks a limited set of patterns. It does not visit sites, verify ownership, send messages or determine consent. Check every flagged business independently.

## Working with completed Apify datasets?

[Website Gap Finder on Apify](https://apify.com/mooretechsolutionsllc/mooretech-website-gap-finder?utm_source=github&utm_medium=referral&utm_campaign=website_gaps) supports a preview before exporting. Review the estimate and set a result limit. Platform usage may apply.

Published by [MooreTech Solutions LLC](https://mooretechsolutionsllc.com/).
