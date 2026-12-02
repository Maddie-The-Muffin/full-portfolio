---
title: "Ad Astra Consulting"
summary: "A website built for indie game PR company Ad Astra Consulting."
tags: ["Astro", "Tailwind CSS", "Claude Code"]
year: 2026
order: 3
image: "../../assets/adastra.png"
imageAlt: "An image showing the website for Ad Astra Consulting."
liveUrl: "https://adastragamespr.com"
testimonial:
  quote: "The website and logos turned out fantastic, and I'm so happy with how everything came together."
  name: "Matthew Kwiatkowski, Founder"
---
## Background

This is a website built for the indie games PR company Ad Astra Consulting, with the goal of marketing its services to potential clients. At the start of the project, I sat down with the client and we went over what features he wanted the website to have. I scaffolded the basics and showed him the rough draft of the site structure. After reworking the structure with him, I used Claude Code to add Tailwind styling to the site, based on the space/astronomy theme the client wished for. Certain details such as the constellations and the "Book with Calendly" link we iterated many times until he deemed it perfect.

## Challenges and solutions

The constellations were the most difficult thing to get right. It started off as just one constellation in the background that had a line connect the stars as the user scrolled. We went from that to a curved constellation, back to the sharp-angled constellation, to two constellations on opposite corners, and finally the three constellations you see now. The solution with something like this is always iteration and constant communication with the client.

## What went right

Creating the Astro components I needed (including the project cards and services fold-outs) before proceeding with the restyling made that process much easier. It also helped me get a rough structure up sooner for the client's review.

## What went wrong

I did not know that text objects in Inkscape SVGs only show the chosen font if the viewer has the font installed on their device; otherwise, it displays a fallback font. Because I had the custom fonts for the logo on my computer, this issue went unnoticed until deployment. As soon as I noticed the issue on another device, I converted the text objects in the logo SVGs to paths so they would display the same across all devices.