---
title: "Core Web Vitals for Startup Websites: Fix LCP, CLS, INP"
h1: "Core Web Vitals for startup websites: how to fix LCP, CLS and INP in the right order"
description: "Good Core Web Vitals mean LCP under 2.5s, INP under 200ms and CLS under 0.1. Here is how to diagnose and fix each on a Next.js startup site."
summary: "To pass Core Web Vitals, a page needs LCP within 2.5 seconds, INP of 200 milliseconds or less and CLS of 0.1 or less, measured at the 75th percentile of real page loads. On most startup marketing sites the fixes are the same: a prioritised hero image, sized media and fonts, and fewer third-party scripts."
keywords: "core web vitals startup website, fix LCP, fix CLS, fix INP, core web vitals nextjs"
date: "2026-12-28"
image: ""
faq:
  - q: "What are good Core Web Vitals scores?"
    a: "Google's web.dev guidance sets three targets: Largest Contentful Paint within 2.5 seconds, Interaction to Next Paint of 200 milliseconds or less, and Cumulative Layout Shift of 0.1 or less. A page passes when it meets all three at the 75th percentile of real page loads, across mobile and desktop."
  - q: "Why does my site pass Lighthouse but fail Core Web Vitals?"
    a: "Lighthouse runs one simulated test on one device. Core Web Vitals reports in Search Console and PageSpeed Insights use field data from real visitors on real phones and networks. A fast office laptop on fibre hides problems that a mid-range phone on mobile data shows straight away."
  - q: "Which Core Web Vital should a startup fix first?"
    a: "Start with LCP, because on marketing sites it is usually one hero image or heading that loads late. Then fix CLS, which is mostly missing image sizes and late-loading fonts or banners. Fix INP last, since it usually comes from heavy JavaScript and third-party scripts."
  - q: "Do I need a rebuild to pass Core Web Vitals?"
    a: "Usually not. Most failing startup sites need a handful of targeted fixes: prioritise the hero image, set sizes on media, load third-party scripts later and trim unused JavaScript. A rebuild makes sense only when the page weight comes from the platform itself and cannot be reduced."
---

A page passes Core Web Vitals when its Largest Contentful Paint is within 2.5 seconds, its Interaction to Next Paint is 200 milliseconds or less, and its Cumulative Layout Shift is 0.1 or less. Google's web.dev guidance says to judge this at the 75th percentile of real page loads. On a startup marketing site, three fixes cover most failures: prioritise the hero image, give everything a size, and stop loading scripts you do not need on first paint.

This guide gives you the order we work in, what to check, and what to leave alone.

## What do LCP, CLS and INP actually measure?

They measure how fast the main content appears, how much the page jumps around, and how quickly it reacts to a tap or click. Each one maps to something a visitor feels.

| Metric | What the visitor feels | Good target (web.dev) | Usual cause on a startup site |
|---|---|---|---|
| LCP, Largest Contentful Paint | "Is the page loading?" | Within 2.5 seconds | A hero image or heading that arrives late |
| CLS, Cumulative Layout Shift | "Did the button just move?" | 0.1 or less | Images without sizes, late fonts, banners |
| INP, Interaction to Next Paint | "Did my tap do anything?" | 200 ms or less | Too much JavaScript, third-party scripts |

The percentile matters. A page that is fast for you and slow for one visitor in four still fails. That is why founders on a fast laptop are often the last to know.

## Where should you check your scores first?

Check field data first, then lab data. Field data is what real visitors experienced. Lab data is one simulated test that helps you find the cause.

1. Open the Core Web Vitals report in Google Search Console. It groups URLs by status for mobile and desktop.
2. Run your key pages through PageSpeed Insights. The top section shows field data when your site has enough traffic. The lower section is the lab test.
3. Use Lighthouse in Chrome to find the specific element behind a slow LCP or a shift.
4. Test on a mid-range Android phone, not only a new iPhone. Many of your visitors in Bengaluru, Mumbai and Singapore will be on mid-range phones and mobile data.

A new site may have no field data yet. In that case, treat lab results as a guide and recheck in Search Console after a few weeks of traffic.

Check these pages, not just the home page: the home page, your top service or pricing page, and your best-performing blog post. Templates matter more than individual URLs. Fix the template and every page using it improves.

## How do you fix a slow LCP?

Make the largest visible element discoverable in the HTML and load it first. On most marketing pages that element is the hero image or the main heading.

web.dev's guidance on the most effective ways to improve Core Web Vitals puts this first for LCP. It reports that 73% of mobile pages have an image as their LCP element, and that 35% of those images had a source URL that could not be found in the initial HTML. It also says only 15% of eligible pages used the `fetchpriority` attribute. The page recommends adding `fetchpriority="high"` to the LCP image, or preloading it.

In practice on a Next.js site:

- Find the LCP element in Lighthouse or PageSpeed Insights. Do not guess.
- Mark that one image as high priority. In the Next.js image component, that is the priority option. Check your version's docs for the exact prop name.
- Never lazy-load the hero image. Lazy loading is for images below the fold.
- Serve the image at the size it displays. A 4,000-pixel photo in a 600-pixel slot is wasted bytes.
- Keep the hero image in the HTML, not injected by a slider script or a client-only component.
- If the LCP element is a heading, check that the font loads fast (see the CLS section) and that the text is in server-rendered HTML.
- Check server response time. web.dev also recommends a CDN to improve time to first byte. Hosting on a platform with a global edge network helps visitors in Dubai and Singapore as much as those in Bengaluru.

One hero image, one priority flag, one correctly sized file. That fix alone often moves a failing page to passing.

## How do you fix layout shift (CLS)?

Reserve space for everything before it loads. A layout shift happens when something arrives late and pushes the content a visitor is already reading or about to tap.

web.dev reports that 66% of pages have at least one unsized image. That is the first thing to check.

Work through this list:

1. Set width and height (or an aspect ratio) on every image and video. The Next.js image component requires dimensions for this reason.
2. Reserve space for embeds: maps, video players, booking widgets.
3. Load fonts through `next/font`. It self-hosts the font files and adjusts the fallback font to reduce the jump when the real font arrives.
4. Do not insert banners, cookie notices or chat bubbles above existing content. Overlay them or reserve their space.
5. Animate `transform` and `opacity`, not `margin`, `width` or `top`. web.dev reports that pages animating margin or border widths have poor CLS at almost twice the rate of others.
6. Check the mobile layout specifically. Many shifts only appear at narrow widths.

CLS is the metric where design and code meet. A designer who specifies image ratios and a developer who enforces them stop most shifts before they exist. It is one more reason we keep design and build in one team; see how that works on a [brand, website and app project](/blog/brand-website-app-consistency).

## How do you fix a poor INP?

Do less work on the main thread. INP measures the delay between a tap, click or keypress and the next visual update. When JavaScript is busy, the page cannot respond.

web.dev's advice has three parts: break up long tasks (any task over 50 milliseconds counts as long), avoid unnecessary JavaScript, and avoid large rendering updates by keeping the DOM small.

For a startup marketing site, that translates to:

- **Audit third-party scripts first.** Analytics, tag managers, ad pixels, heatmaps, chat widgets and A/B testing tools all run on the main thread. List them, ask what decision each one supports, and remove any nobody uses.
- **Load what remains later.** In Next.js, the Script component lets you choose when a script loads. Chat widgets and heatmaps rarely need to load before the page is interactive.
- **Keep client components small.** Use server components for content. Use client components only for menus, forms and interactive parts, so less JavaScript ships.
- **Check heavy interactions.** Open menus, filters, carousels and form validation are the usual slow spots. Test them on a mid-range phone.
- **Look at bundle size.** The Next.js bundle analyzer shows which libraries are heavy. A date library or animation package imported for one small effect is a common cause.

Tracking is the awkward one. Marketing needs the pixels, and the pixels cost speed. Agree a list of what stays, load it after the page is usable, and review it every quarter.

## What order should a startup fix things in?

Fix the template that serves the most traffic, and fix LCP, then CLS, then INP. This is the order we use because each step is cheap and the earlier ones show the biggest visible gain.

1. **Measure.** Pull field data from Search Console and note which template fails which metric.
2. **LCP.** Prioritise the hero image, size it properly and keep it in the HTML.
3. **CLS.** Add dimensions, move fonts to `next/font`, reserve space for late content.
4. **INP.** Audit third-party scripts, defer what you can and trim unused JavaScript.
5. **Retest.** Re-run PageSpeed Insights, then watch Search Console. Field data updates slowly, so give it a few weeks.
6. **Protect it.** Add a performance check to your release process so a new plugin or script does not undo the work.

## Do Core Web Vitals affect rankings and conversions?

Treat them as a measure of page experience, not a ranking trick. We can't give you a number for any ranking effect, because we have no source for one. What we can say is this: a page that loads late and jumps around loses visitors before they read your pitch. For a startup site that exists to get enquiries, that is the cost to care about.

Treat the metrics as a floor. Passing them does not make a weak page rank. A page with clear content, a sound structure and passing vitals is the combination that works. For the rest of the technical work, use our [technical SEO checklist for a Next.js website](/blog/technical-seo-checklist-nextjs).

## When is a rebuild the right answer?

Only when the weight comes from the platform and you cannot remove it. If a theme or page builder ships a large amount of JavaScript on every page and you cannot trim it, fixes will only go so far. In that case, compare options in our guide to [Next.js vs WordPress for a startup website](/blog/nextjs-vs-wordpress-startup-website).

If your current site is fixable, fix it. A rebuild is slower and more expensive than five targeted changes.

## Want a second pair of eyes on your site?

We build marketing sites and web apps in Next.js, with performance checks in the build rather than after launch. See [web and app development in Bengaluru](/bengaluru-web-app-development), or [send us your URL](/contact) and tell us which page worries you.

Sources: [web.dev, The most effective ways to improve Core Web Vitals](https://web.dev/articles/top-cwv) and [web.dev, Web Vitals](https://web.dev/articles/vitals).
