---
description: >-
  This document tracks all notable changes to Planet 4 project, introduced on
  each release
---

# Changelog

{% hint style="info" %}
Items with a 🔑 icon are not enabled by default, but instead they are released with an admin option (feature flag) to opt-in.
{% endhint %}

## 26.24.1 - 2026-12-09

### Bug Fixes

- [PLANET-8402](https://greenpeace-planet4.atlassian.net//browse/PLANET-8402) - Accordion block: Add item button doesn't work
- [PLANET-8401](https://greenpeace-planet4.atlassian.net//browse/PLANET-8401) - Table of Contents block picks up Accordion, Posts List and Actions List headings

### Infrastructure

- [PLANET-8403](https://greenpeace-planet4.atlassian.net//browse/PLANET-8403) - Upgrade Redis to v7.2.5

## 26.24.1 - 2026-12-09

### Bug Fixes

- [PLANET-8402](https://greenpeace-planet4.atlassian.net//browse/PLANET-8402) - Accordion block: "Add item" button doesn't work
- [PLANET-8401](https://greenpeace-planet4.atlassian.net//browse/PLANET-8401) - Table of Contents block picks up Accordion, Posts List and Actions List headings

### Infrastructure

- [PLANET-8403](https://greenpeace-planet4.atlassian.net//browse/PLANET-8403) - Upgrade Redis to v7.2.5

## 26.24.1 - 2026-12-09

### Bug Fixes

- [PLANET-8402](https://greenpeace-planet4.atlassian.net//browse/PLANET-8402) - Accordion block: "Add item" button doesn't work
- [PLANET-8401](https://greenpeace-planet4.atlassian.net//browse/PLANET-8401) - Table of Contents block picks up Accordion, Posts List and Actions List headings

### Infrastructure

- [PLANET-8403](https://greenpeace-planet4.atlassian.net//browse/PLANET-8403) - Upgrade Redis to v7.2.5

## 26.24.0 - 2026-12-07

### Features

- [PLANET-8375](https://greenpeace-planet4.atlassian.net//browse/PLANET-8375) - Listing pages: add static placeholder for lazy-loading Posts
- [PLANET-8355](https://greenpeace-planet4.atlassian.net//browse/PLANET-8355) - Open Graph: add suggested character limit indicators
- [PLANET-8336](https://greenpeace-planet4.atlassian.net//browse/PLANET-8336) - Open Graph: Bluesky/X should not use the excerpt when sharing
- [PLANET-8335](https://greenpeace-planet4.atlassian.net//browse/PLANET-8335) - Add a SERP snippet preview in SEO sidebar
- [PLANET-8285](https://greenpeace-planet4.atlassian.net//browse/PLANET-8285) - Retain minimal native styling for the Details Block
- [PLANET-8266](https://greenpeace-planet4.atlassian.net//browse/PLANET-8266) - Accordion block: phase out P4 block in favor of WP built-in version
- [PLANET-8242](https://greenpeace-planet4.atlassian.net//browse/PLANET-8242) - Footer accessibility: Identify the selected country in the footer menu

## 26.23.0 - 2026-12-01

### Features

- [PLANET-8369](https://greenpeace-planet4.atlassian.net//browse/PLANET-8369) - Cover block: Restore gradient overlay option
- [PLANET-8364](https://greenpeace-planet4.atlassian.net//browse/PLANET-8364) - Search page: refactor filters to work even without ElasticSearch
- [PLANET-8356](https://greenpeace-planet4.atlassian.net//browse/PLANET-8356) - Revamp structured data json-ld schema
- [PLANET-8354](https://greenpeace-planet4.atlassian.net//browse/PLANET-8354) - Enable Table of Contents on Posts
- [PLANET-8240](https://greenpeace-planet4.atlassian.net//browse/PLANET-8240) - Actions List accessibility: resolve the nested structure for carousel cards

## 26.22.1 - 2026-11-18

### Bug Fixes

- [PLANET-8378](https://greenpeace-planet4.atlassian.net//browse/PLANET-8378) - Happy Point block: background image broken on frontend

## 26.22.0 - 2026-11-16

### Features

- [PLANET-8340](https://greenpeace-planet4.atlassian.net//browse/PLANET-8340) - Petitions global counter: adjust email hashing to strict mode
- [PLANET-8181](https://greenpeace-planet4.atlassian.net//browse/PLANET-8181) - News & Stories: dynamically reload Posts on filters selection

### Bug Fixes

- [PLANET-8371](https://greenpeace-planet4.atlassian.net//browse/PLANET-8371) - Missing space between categories in listing pages
- [PLANET-8329](https://greenpeace-planet4.atlassian.net//browse/PLANET-8329) - Actions list block: fails to fetch content in the backend

## 26.21.0 - 2026-10-27

### Features

- [PLANET-8332](https://greenpeace-planet4.atlassian.net//browse/PLANET-8332) - Media Replacer: add nonce, capability authorization and enforce filetype
- [PLANET-8307](https://greenpeace-planet4.atlassian.net//browse/PLANET-8307) - Carousel Header: disable lazy-loading on first slide image
- [PLANET-8298](https://greenpeace-planet4.atlassian.net//browse/PLANET-8298) - Disable Heading block level 1 in the editor
- [PLANET-8276](https://greenpeace-planet4.atlassian.net//browse/PLANET-8276) - Upgrade to WordPress 7.1.x

### Bug Fixes

- [PLANET-8333](https://greenpeace-planet4.atlassian.net//browse/PLANET-8333) - Credit is shown in the editor even when we force no caption
- [PLANET-8322](https://greenpeace-planet4.atlassian.net//browse/PLANET-8322) - Gallery block grid style doesn't display images in the frontend

## 26.20.0 - 2026-10-13

### Features

- [PLANET-8301](https://greenpeace-planet4.atlassian.net//browse/PLANET-8301) - Add data attributes to Preferred News Source button
- [PLANET-8255](https://greenpeace-planet4.atlassian.net//browse/PLANET-8255) - Timeline Block: add support for Youtube videos
- [PLANET-8243](https://greenpeace-planet4.atlassian.net//browse/PLANET-8243) - Footer accessibility: Give more context to the language selection links

### Bug Fixes

- [PLANET-8319](https://greenpeace-planet4.atlassian.net//browse/PLANET-8319) - Cut off text in Carousel Header in RTL sites
- [PLANET-8308](https://greenpeace-planet4.atlassian.net//browse/PLANET-8308) - RTL header: Donate button and Search icon incorrectly aligned on tablet screen size
- [PLANET-7947](https://greenpeace-planet4.atlassian.net//browse/PLANET-7947) - Posts List: long taxonomy names break UI

## 26.19.0 - 2026-09-29

### Features

- [PLANET-8264](https://greenpeace-planet4.atlassian.net//browse/PLANET-8264) - Add sidebar options for customizing meta tags
- [PLANET-8251](https://greenpeace-planet4.atlassian.net//browse/PLANET-8251) - Upgrade Gravity Forms to 3.x
- [PLANET-8241](https://greenpeace-planet4.atlassian.net//browse/PLANET-8241) - Action List block accessibility: fix screen reader announcement for categories
- [PLANET-8210](https://greenpeace-planet4.atlassian.net//browse/PLANET-8210) - News & Stories page: Show the Featured section only when no filter is selected

### Bug Fixes

- [PLANET-8309](https://greenpeace-planet4.atlassian.net//browse/PLANET-8309) - RTL sites: when using English capital letters appear lowercase
- [PLANET-8296](https://greenpeace-planet4.atlassian.net//browse/PLANET-8296) - Secondary navigation block: flickering when a Timeline block on the page
- [PLANET-8290](https://greenpeace-planet4.atlassian.net//browse/PLANET-8290) - Quote Block UI  looks off in the editor
- [PLANET-8196](https://greenpeace-planet4.atlassian.net//browse/PLANET-8196) - Fix inlined headings in the frontend
- [PLANET-8076](https://greenpeace-planet4.atlassian.net//browse/PLANET-8076) - Block scrolling in background when search filters modal is open
- [PLANET-7870](https://greenpeace-planet4.atlassian.net//browse/PLANET-7870) - Fix layout and image height issues in the Featured section

## 26.18.0 - 2026-09-17

### Features

- [PLANET-8249](https://greenpeace-planet4.atlassian.net//browse/PLANET-8249) - News & stories page accessibility: Screen Reader Heading for Featured section
- [PLANET-8206](https://greenpeace-planet4.atlassian.net//browse/PLANET-8206) - New Timeline block: scroll to the right year on load based on URL

### Bug Fixes

- [PLANET-8282](https://greenpeace-planet4.atlassian.net//browse/PLANET-8282) - Timeline block: formatting of lists not aligned with design system
- [PLANET-8268](https://greenpeace-planet4.atlassian.net//browse/PLANET-8268) - Main navigation items cannot be accessed when the secondary navigation is visible

## 26.17.0 - 2026-09-09

### Features

- [PLANET-8261](https://greenpeace-planet4.atlassian.net//browse/PLANET-8261) - Analytics: add data attributes to new Timeline block
- [PLANET-8250](https://greenpeace-planet4.atlassian.net//browse/PLANET-8250) - Footer accessibility: Give context to social media buttons
- [PLANET-8238](https://greenpeace-planet4.atlassian.net//browse/PLANET-8238) - Main navigation accessibility: update names for all mobile submenus to use contextual labels
- [PLANET-8235](https://greenpeace-planet4.atlassian.net//browse/PLANET-8235) - Homepage accessibility: add a visually hidden <h1> heading
- [PLANET-8205](https://greenpeace-planet4.atlassian.net//browse/PLANET-8205) - Carrousel Header: occupy part of the image with a white background, just like Page Headers
- [PLANET-8180](https://greenpeace-planet4.atlassian.net//browse/PLANET-8180) - Add preferred Google news source buttons to Posts
- [PLANET-8023](https://greenpeace-planet4.atlassian.net//browse/PLANET-8023) - Optimize Database Queries: Single Posts
- [PLANET-7830](https://greenpeace-planet4.atlassian.net//browse/PLANET-7830) - Limit blocks to be used within Quote block to just paragraph

## 26.16.0 - 2026-08-18

### Features

- [PLANET-8246](https://greenpeace-planet4.atlassian.net//browse/PLANET-8246) - Timeline Block: add support for videos
- [PLANET-8237](https://greenpeace-planet4.atlassian.net//browse/PLANET-8237) - Main nav: State for main navigation dropdown buttons
- [PLANET-8151](https://greenpeace-planet4.atlassian.net//browse/PLANET-8151) - Adjust CSP headers to a more strict configuration

### Bug Fixes

- [PLANET-8254](https://greenpeace-planet4.atlassian.net//browse/PLANET-8254) - Donate button on mobile is very close to the logo on RTL sites

## 26.15.0 - 2026-08-06

### Features

- [PLANET-8212](https://greenpeace-planet4.atlassian.net//browse/PLANET-8212) - Mobile Enhancements: Display Donate Button on Mobile
- [PLANET-8181](https://greenpeace-planet4.atlassian.net//browse/PLANET-8181) - News & Stories: dynamically reload Posts on filters selection
- [PLANET-7774](https://greenpeace-planet4.atlassian.net//browse/PLANET-7774) - Implement the new Timeline block 

### Bug Fixes

- [PLANET-8192](https://greenpeace-planet4.atlassian.net//browse/PLANET-8192) - Fix patterns skipping the block editor validations

## 26.14.0 - 2026-07-22

### Features

- [PLANET-8182](https://greenpeace-planet4.atlassian.net//browse/PLANET-8182) - Upgrade to Wordpress 7.0.2
- [PLANET-8046](https://greenpeace-planet4.atlassian.net//browse/PLANET-8046) - Forms accessibility: on submission focus should not move at the top of the page
- [PLANET-7915](https://greenpeace-planet4.atlassian.net//browse/PLANET-7915) - Planet 4 Columns: enable image upload directly from Greenpeace Media

## 26.13.1 - 2026-07-15

### Features

- [PLANET-8226](https://greenpeace-planet4.atlassian.net//browse/PLANET-8226) - Take Action Boxout: add option for opening Actions in a new tab
- [PLANET-8189](https://greenpeace-planet4.atlassian.net//browse/PLANET-8189) - Actions: implement automation for importing external landing pages with redirection

## 26.13.0 - 2026-07-06

### Features

- [PLANET-8024](https://greenpeace-planet4.atlassian.net//browse/PLANET-8024) - Optimize Database Queries: News & Stories

### Bug Fixes

- [PLANET-8213](https://greenpeace-planet4.atlassian.net//browse/PLANET-8213) - Footer menu showing the wrong language

## 26.12.1 - 2026-07-01

### Features

- [PLANET-8195](https://greenpeace-planet4.atlassian.net//browse/PLANET-8195) - Greenpeace Media: Allow Authors to import new media files
- [PLANET-8173](https://greenpeace-planet4.atlassian.net//browse/PLANET-8173) - Carousel header accessibility: Fix off-Screen Focus on mobile

## 26.12.0 - 2026-06-29

### Features

- [PLANET-8165](https://greenpeace-planet4.atlassian.net//browse/PLANET-8165) - Serve Hubspot pages under P4 domain and path
- [PLANET-8025](https://greenpeace-planet4.atlassian.net//browse/PLANET-8025) - Optimize Database Queries: Navigation menus
- [PLANET-8005](https://greenpeace-planet4.atlassian.net//browse/PLANET-8005) - Carousel header accessibility: On mobile prevent the current slide announcements on auto-play

### Bug Fixes

- [PLANET-7630](https://greenpeace-planet4.atlassian.net//browse/PLANET-7630) - Shared links and meta tags dont show all special characters properly

## 26.11.1 - 2026-06-17

### Features

- [PLANET-8145](https://greenpeace-planet4.atlassian.net//browse/PLANET-8145) - Enforce image size in carousel header
- [PLANET-8129](https://greenpeace-planet4.atlassian.net//browse/PLANET-8129) - Meta block: refactor embed integration and fix broken use cases

### Bug Fixes

- [PLANET-8191](https://greenpeace-planet4.atlassian.net//browse/PLANET-8191) - Page Publish Validation Errors Prevent Creating and Editing Custom Templates
- [PLANET-8186](https://greenpeace-planet4.atlassian.net//browse/PLANET-8186) - Creating or editing patterns fails because of Featured image being mandatory

## 26.11.0 - 2026-06-09

### Bug Fixes

- [PLANET-8190](https://greenpeace-planet4.atlassian.net//browse/PLANET-8190) - Google Profile Avatars: Author images not appearing
- [PLANET-8187](https://greenpeace-planet4.atlassian.net//browse/PLANET-8187) - Gallery Block: Images slider not sliding

## 26.10.0 - 2026-06-02

### Features

- [PLANET-8154](https://greenpeace-planet4.atlassian.net//browse/PLANET-8154) - GP Media alt-text accessibility adjustments
- [PLANET-7940](https://greenpeace-planet4.atlassian.net//browse/PLANET-7940) - Actions List block: UX fixes and adjustments

### Bug Fixes

- [PLANET-8166](https://greenpeace-planet4.atlassian.net//browse/PLANET-8166) - Carousel Header UI adjustments

## 26.9.0 - 2026-05-18

### Features

- [PLANET-8045](https://greenpeace-planet4.atlassian.net//browse/PLANET-8045) - Forms accessibility: enable validation errors summary
- [PLANET-8003](https://greenpeace-planet4.atlassian.net//browse/PLANET-8003) - Carousel header accessibility: move focus into active slide when slide button is selected
- [PLANET-7974](https://greenpeace-planet4.atlassian.net//browse/PLANET-7974) - Actions List accessibility: Add live region and clear slide context for screen readers

### Bug Fixes

- [PLANET-8147](https://greenpeace-planet4.atlassian.net//browse/PLANET-8147) - Carousel Header: automatically scrolls page up on slide change

## 26.8.0 - 2026-05-05

### Features

- [PLANET-8139](https://greenpeace-planet4.atlassian.net//browse/PLANET-8139) - Add data attributes to Posts List block 
- [PLANET-8138](https://greenpeace-planet4.atlassian.net//browse/PLANET-8138) - Add data attributes to Actions List block and TAB blocks
- [PLANET-8078](https://greenpeace-planet4.atlassian.net//browse/PLANET-8078) - Make the Language selector operable via keyboard
- [PLANET-8068](https://greenpeace-planet4.atlassian.net//browse/PLANET-8068) - Patterns accessibility: fix skipped heading levels across blocks
- [PLANET-8020](https://greenpeace-planet4.atlassian.net//browse/PLANET-8020) - Main navigation  menu accessibility: Improve dropdown trigger label to reference its parent and state
- [PLANET-8016](https://greenpeace-planet4.atlassian.net//browse/PLANET-8016) - News & Stories accessibility: make Prev non-focusable when disabled
- [PLANET-8013](https://greenpeace-planet4.atlassian.net//browse/PLANET-8013) - News & Stories accessibility: add an h2 heading (screen-reader only) before the filters
- [PLANET-7975](https://greenpeace-planet4.atlassian.net//browse/PLANET-7975) - Actions List carousel accessibility: navigation arrows in a labeled nav region

### Bug Fixes

- [PLANET-8159](https://greenpeace-planet4.atlassian.net//browse/PLANET-8159) - Resistance Hub: Actions List card layout UI looks off
- [PLANET-8156](https://greenpeace-planet4.atlassian.net//browse/PLANET-8156) - Posts list block shows todays date for all posts
- [PLANET-8134](https://greenpeace-planet4.atlassian.net//browse/PLANET-8134) - Image captions are displaying breaking html

## 26.6.1 - 2026-04-08

### Features

- [PLANET-8009](https://greenpeace-planet4.atlassian.net//browse/PLANET-8009) - Carousel header accessibility: place the auto-play control earlier in the reading order
- [PLANET-7976](https://greenpeace-planet4.atlassian.net//browse/PLANET-7976) - Actions List accessibility: remove unnecessary links (featured image, category)

### Bug Fixes

- [PLANET-8150](https://greenpeace-planet4.atlassian.net//browse/PLANET-8150) - Take Action Boxout doesn't work with new IA if Take Action page is not set
- [PLANET-8149](https://greenpeace-planet4.atlassian.net//browse/PLANET-8149) - Posts show wrong publish date in certain timezones

## 26.6.0 - 2026-03-31

### Features

- [PLANET-8019](https://greenpeace-planet4.atlassian.net//browse/PLANET-8019) - Main navigation  menu accessibility: Enter and Space do not open dropdown
- [PLANET-8002](https://greenpeace-planet4.atlassian.net//browse/PLANET-8002) - Carousel header accessibility: group left/right arrows in a labeled navigation region
- [PLANET-7998](https://greenpeace-planet4.atlassian.net//browse/PLANET-7998) - Search Results page accessibility: remove duplicate labels on checkboxes
- [PLANET-7977](https://greenpeace-planet4.atlassian.net//browse/PLANET-7977) - Actions List carousel accessibility: unexpected Back to list announcement after carousel items

### Bug Fixes

- [PLANET-8144](https://greenpeace-planet4.atlassian.net//browse/PLANET-8144) - Fix the first element of the mobile navigation from being cut off 
- [PLANET-8127](https://greenpeace-planet4.atlassian.net//browse/PLANET-8127) - Exporting Posts returns Internal Server Error (500)

## 26.5.0 - 2026-03-17

### Features

- [PLANET-8128](https://greenpeace-planet4.atlassian.net//browse/PLANET-8128) - Add Permissions-Policy header and a hook to override them
- [PLANET-8114](https://greenpeace-planet4.atlassian.net//browse/PLANET-8114) - Upgrade to PHP 8.3
- [PLANET-8030](https://greenpeace-planet4.atlassian.net//browse/PLANET-8030) - Search field accessibilty: make the text input the first focusable element (before the icon)
- [PLANET-8026](https://greenpeace-planet4.atlassian.net//browse/PLANET-8026) - Main navigation menu accessibility: move focus into the expanded menu on mobile and trap it until closed
- [PLANET-8001](https://greenpeace-planet4.atlassian.net//browse/PLANET-8001) - Carousel header accessibility: wrap entire carousel in a labeled landmark
- [PLANET-7978](https://greenpeace-planet4.atlassian.net//browse/PLANET-7978) - Cookie notice accessibility: ensure focus is moved correctly for keyboard and screen reader users

### Bug Fixes

- [PLANET-8142](https://greenpeace-planet4.atlassian.net//browse/PLANET-8142) - Hydration errors in the Gallery block

## 26.4.0 - 2026-03-02

### Features

- [PLANET-8014](https://greenpeace-planet4.atlassian.net//browse/PLANET-8014) - News & Stories page accessibility: move Featured News block and H1 heading into <main>

### Bug Fixes

- [PLANET-8123](https://greenpeace-planet4.atlassian.net//browse/PLANET-8123) - Unable to remove certain blocks in the editor

## 26.3.0 - 2026-02-25

### Features

- [PLANET-8112](https://greenpeace-planet4.atlassian.net//browse/PLANET-8112) - Add option for allowing external domains to CSP headers
- [PLANET-8091](https://greenpeace-planet4.atlassian.net//browse/PLANET-8091) - Footer block accessibility: Focus is trapped on a hidden close button after opening and closing the drop-down on mobile.
- [PLANET-8049](https://greenpeace-planet4.atlassian.net//browse/PLANET-8049) - Phase out username/password login form
- [PLANET-8017](https://greenpeace-planet4.atlassian.net//browse/PLANET-8017) - News & Stories page accessibility: Add screen-reader-only H2 Filtered results before the filtered posts
- [PLANET-8015](https://greenpeace-planet4.atlassian.net//browse/PLANET-8015) - News & Stories page accessibility: Change Apply button text to Apply filters
- [PLANET-8007](https://greenpeace-planet4.atlassian.net//browse/PLANET-8007) - Carousel header accessibility: treat slide images as decorative
- [PLANET-8004](https://greenpeace-planet4.atlassian.net//browse/PLANET-8004) - Carousel header accessibility: Add a consistent label of the pause/play button
- [PLANET-7999](https://greenpeace-planet4.atlassian.net//browse/PLANET-7999) - Search Results page accessibility: Fix focus trap inside the filter modal
- [PLANET-7994](https://greenpeace-planet4.atlassian.net//browse/PLANET-7994) - Search page accessibility: fix Apply filter focus so users land in results, not lost outside the modal
- [PLANET-7993](https://greenpeace-planet4.atlassian.net//browse/PLANET-7993) - Search page accessibility: announce Load more results and move focus to first new item
- [PLANET-7990](https://greenpeace-planet4.atlassian.net//browse/PLANET-7990) - Fix skip links on mobile so they move keyboard focus correctly when activated

### Bug Fixes

- [PLANET-8127](https://greenpeace-planet4.atlassian.net//browse/PLANET-8127) - Exporting Posts returns Internal Server Error (500)
- [PLANET-8124](https://greenpeace-planet4.atlassian.net//browse/PLANET-8124) - Admin not able to update other users role
- [PLANET-8121](https://greenpeace-planet4.atlassian.net//browse/PLANET-8121) - Carousel Header design breaks if content is too long
- [PLANET-8111](https://greenpeace-planet4.atlassian.net//browse/PLANET-8111) - Burger menu sub items are using the wrong font family
- [PLANET-8060](https://greenpeace-planet4.atlassian.net//browse/PLANET-8060) - Take Action Boxout: Takes too much time to populate Actions

## 26.2.1 - 2026-02-09

### Features

- [PLANET-8100](https://greenpeace-planet4.atlassian.net//browse/PLANET-8100) - Remove the obsolete list of Analytics Global Projects
- [PLANET-8087](https://greenpeace-planet4.atlassian.net//browse/PLANET-8087) - Remove country selector text P4 setting
- [PLANET-8071](https://greenpeace-planet4.atlassian.net//browse/PLANET-8071) - Listing pages: add feature flag to allow search engines indexing
- [PLANET-8031](https://greenpeace-planet4.atlassian.net//browse/PLANET-8031) - Search accessibility: Use a simple and clear name for the submit icon

## 26.2.0 - 2026-02-03

### Features

- [PLANET-8061](https://greenpeace-planet4.atlassian.net//browse/PLANET-8061) - Upgrade to Wordpress 6.9
- [PLANET-7995](https://greenpeace-planet4.atlassian.net//browse/PLANET-7995) - Search page accessibility: Add accessible label to the close button in the filter modal 
- [PLANET-7989](https://greenpeace-planet4.atlassian.net//browse/PLANET-7989) - Search page accessibility: ensure h1 with result count is announced on page load (desktop + mobile)
- [PLANET-7988](https://greenpeace-planet4.atlassian.net//browse/PLANET-7988) - Search page accessibility: announce result title first, before image, tag, or metadata
- [PLANET-7986](https://greenpeace-planet4.atlassian.net//browse/PLANET-7986) - Search page accessibility: move Skip to search results before refine-by form
- [PLANET-7985](https://greenpeace-planet4.atlassian.net//browse/PLANET-7985) - Search page accessibility: make each result title a heading
- [PLANET-7980](https://greenpeace-planet4.atlassian.net//browse/PLANET-7980) - Global landing page accessibility: improve alphabetical headings with screen reader text
- [PLANET-7684](https://greenpeace-planet4.atlassian.net//browse/PLANET-7684) - Merge master-theme translations into one text domain

### Bug Fixes

- [PLANET-8096](https://greenpeace-planet4.atlassian.net//browse/PLANET-8096) - Category page: & shows as &amp;
- [PLANET-8083](https://greenpeace-planet4.atlassian.net//browse/PLANET-8083) - Post list block grid layout fix image height for portrait image

## 26.1.0 - 2026-01-20

### Features

* [PLANET-8086](https://greenpeace-planet4.atlassian.net/browse/PLANET-8086) - Display P4 announcements in the Admin dashboard
* [PLANET-8042](https://greenpeace-planet4.atlassian.net/browse/PLANET-8042) - Footer block accessibility: On mobile, name the opened panel: Worldwide site list
* [PLANET-8029](https://greenpeace-planet4.atlassian.net/browse/PLANET-8029) - Main navigation menu accessibility: add a clear accessible name to thelandmark
* [PLANET-7983](https://greenpeace-planet4.atlassian.net/browse/PLANET-7983) - Header logo: Use specific - Greenpeace \[site name] home - screen reader label across all sites

### Bug Fixes

* [PLANET-8077](https://greenpeace-planet4.atlassian.net/browse/PLANET-8077) - Error: Class CF\Integration\DefaultConfig not found
* [PLANET-8067](https://greenpeace-planet4.atlassian.net/browse/PLANET-8067) - Small design issues with the Actions List block
