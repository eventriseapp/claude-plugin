---
name: websites
description: Build and run an organizer's website on Eventrise, from a ready-made start through pages, design and images to publishing and a custom domain. Use for "build a website for my event", a landing page, "update my site", adding or changing a page, previewing or publishing a site, or connecting a custom domain.
---

# Websites

Follow `eventrise-basics` for the organization, paging and confirmations. A website is public: work in drafts, show the person a preview, and publish only on a clear yes.

## Permissions and roles

Each step needs its own permission on the connection:

- `sites:read`: sites, pages, content, images and domains
- `sites:write`: creating and changing sites and pages, drafts, undoing changes, images, domains and the preview link
- `sites:publish`: putting drafts in front of visitors
- `sites:delete`: deleting a site, page or image, and removing a domain

An `insufficient_scope` error names the missing one. Ask the person to reconnect Eventrise and grant it. Never look for another way.

Owners and admins can do everything. Event managers and event editors work on sites tied to events assigned to them. Analysts only read. Deleting a site, changing its address after it exists, and custom domains need an owner or admin. A `forbidden` error is about the role, so reconnecting won't help.

An `unavailable` error means websites, or the part that edits content, can't be reached right now. Tell the person and stop; don't loop. One that says "nothing changed. Try again in a moment." was only busy: send that call once more.

A `rate_limited` error means too many calls of one kind in a short time. Wait the `retry_after_seconds` it gives before the next one; never retry in a loop.

## What visitors see, and when

- **Waits for publish:** page content, the design (colors, fonts, header, menu links, footer) and a page's `status`, draft or published.
- **Applies at once, on a live site too:** the site's name, address and settings, page titles, slugs, order, menu and search settings, which page is the home page, and the main domain. Confirm before you change these on a live site. A new address or slug breaks links to the old one.
- **Publish a page before you make it the home page.** A home page that was never published shows visitors "Coming soon". On a site whose home page is live, that change also needs `sites:publish`.
- **Applies at once and can't be undone:** deleting a site, page or image (`organization_delete_site`, `organization_delete_site_page`). To take a page down but keep it, set its `status` to `draft` with `organization_update_site_page` and publish that page.

## Build a site

1. Check `organization_list_sites` first: they may already have one.
2. Show the ready-made sites from `organization_list_site_starters` that fit, and let the person pick. One with `needs_event` needs an `event_id`.
3. `organization_create_site` with a `name` and the `starter`. Visitors see nothing yet.
4. Replace the example words. Ready-made pages and sections can carry made-up dates, places, figures and quotes. Read every page, put in the organizer's own facts and ask for what's missing. Never invent a quote, sponsor or number, and never leave an example one in.
5. More pages: `organization_create_site_page`, blank or from a ready-made page. A page you add or copy (`organization_duplicate_site_page`) starts as a draft, so set its `status` to `published` before you publish it. `organization_reorder_site_pages` sets the menu order.
6. A second site like one they have: `organization_duplicate_site` copies its settings, design, pages and images. The copy is unpublished, with "copy" in its name and address and no custom domains, so rename it, change what differs and publish it like a new site.

Ticket and event sections show the event's own data. To change a ticket, price or date, change the event (see `event-setup`), not the site.

## Change a page or the design

- To add to a page, prefer `organization_add_site_page_section` with a ready-made section. The rest of the page stays as it is. If the answer has `stored: false`, the section is in and still saving: don't send it again.
- To change what's there, read with `organization_get_site_page_content`, change only what's needed, and send the whole document back with `organization_update_site_page_content`. Keep the ids. Anything you leave out is deleted.
- The design works the same way: `organization_get_site_design`, then `organization_update_site_design`.
- Someone may have the page or design open in the browser, and replacing the draft swaps it in front of them. Always send the `draft_version` from your read. If the draft changed since, the call answers `stale_draft` and nothing changes: read again, make your change on what you get, and retry. Never leave `draft_version` out to get past it.
- For site and page settings, send the `lock_version` from your last read. `stale_draft` means someone saved since: read again, then retry.
- Change one page with one call at a time. Two changes sent together for the same page end as one stored and one `stale_draft`.
- If an `unavailable` error says a change or section couldn't be confirmed, it may have gone in. Read the content before you send anything again.
- The answer is the stored draft. Compare it with what you sent: blocks and settings Eventrise doesn't know, and blocks nested too deep, are left out without an error.

## Images

Reuse one from `organization_list_site_images`, or add one with `organization_create_site_image` (a public https link or base64; JPG, PNG, WebP or GIF, at most 10 MB by link and about 3 MB as base64, so prefer a link), then put its `url` in the page. Use only images the organizer has the right to use. Before `organization_delete_site_image`, take the image off every page: nothing checks whether it is in use.

## Preview and publish

1. Find what is waiting: `has_unpublished_changes` on the `design` in `organization_get_site` and on each page in `organization_list_site_pages`.
2. Offer a preview with `organization_create_site_preview_link`. It shows unpublished drafts to anyone who has it, for one hour, and nobody can turn it off early. Give it only to the person you're talking to. Never put it in an email, campaign, page or note.
3. List the pages that go live, any that come down, and whether the design changes. Wait for a yes.
4. `organization_publish_site` with those `page_ids`, and `design: true` when the design changed. For a first publish, include the design and the home page. If one item can't go live, nothing does: explain `data.issues`, fix them and ask again.
5. Share the site's `url`. If `meta.flushed` is `false`, say that edits typed in the last moments may be missing.

`organization_undo_site_changes` puts the live version back as the draft. Everyone's unpublished edits to those pages or the design are lost for good, so confirm first.

## Custom domains

1. If `custom_domains.available` is `false` on the site, or `organization_add_site_domain` answers that custom domains aren't open to the organization yet, say so plainly and don't retry. The site keeps its Eventrise address.
2. Add only a domain the organizer owns. Give the person the DNS `records` from the answer, to set at their DNS provider.
3. Then check with `organization_verify_site_domain` (ids from `organization_list_site_domains`). While it is `pending`, `problem` and `records` say what's missing. DNS can take hours and Eventrise keeps checking by itself, so don't keep calling.
4. Once it is `active`, `organization_update_site_domain` with `primary: true` makes it the main address, and every other address of the site redirects to it. Confirm first.
5. `organization_remove_site_domain` stops the domain at once, and links to it break. Confirm first.
