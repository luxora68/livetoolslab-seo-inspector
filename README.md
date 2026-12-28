# LiveToolsLab SEO Inspector

A lightweight browser extension that helps marketers, developers, and site owners inspect the on-page SEO of the active tab. All analysis is performed locally.

**Official website:** [LiveToolsLab](https://livetoolslab.com/)

## Features
- Page title and meta description, with character counts.
- Canonical URL and robots meta directives.
- Heading structure and skipped heading levels.
- Missing and empty image ALT attributes.
- Same-origin, external and nofollow link counts.
- Copy a structured JSON report and open the website's robots.txt.

## Packages

| Browser | Package |
| --- | --- |
| Microsoft Edge | [Edge v1.0.0 ZIP](LiveToolsLab_SEO_Inspector_Edge_v1.0.0.zip) |
| Firefox 142+ | [Firefox v1.0.0 ZIP](LiveToolsLab_SEO_Inspector_Firefox_v1.0.0.zip) |

Both ZIP files include readable source (JavaScript, HTML, CSS, manifest and icons); no compilation or third-party dependencies are required. The Firefox package has passed Mozilla's automated validation and has been submitted for publication. The Edge package has not yet been submitted.

## Developer testing

**Edge:** Extract the Edge ZIP, open `edge://extensions`, enable Developer mode, choose **Load unpacked**, and select the extracted directory containing manifest.json.

**Firefox:** Extract the Firefox ZIP, open `about:debugging#/runtime/this-firefox`, select **Load Temporary Add-on**, and choose manifest.json. Temporary add-ons are removed when Firefox restarts; a signed package is required for ordinary installation.

Open a normal HTTP(S) webpage and click the extension icon. Expand each report section, rerun the scan and copy the report. The scanner was tested against populated and empty DOM fixtures; full installed-browser testing is pending.

## Limitations and privacy

The report reflects the rendered page only and cannot prove Google indexing, crawlability, HTTP X-Robots-Tag values or the availability of linked destinations. Empty image ALT text may be intentional for decorative images.

The extension requests activeTab and scripting permissions. It does not collect analytics, transmit webpage contents, or persist reports. Copying a report writes it to the clipboard only when requested. Opening the website or robots.txt creates a normal browser navigation.

## Rights

Copyright 2026 LiveToolsLab. All rights reserved. The source is provided for inspection; no open-source license is granted.

For support, visit the [official LiveToolsLab website](https://livetoolslab.com/).
