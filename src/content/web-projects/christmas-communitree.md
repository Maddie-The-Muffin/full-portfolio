---
title: "Christmas Communitree"
summary: "A web app built with Vite where anyone around the world can decorate an ornament and add it to a digital Christmas tree."
tags: ["React", "Vite", "Supabase"]
year: 2026
order: 2
image: "../../assets/communitree.png"
imageAlt: "A Christmas tree decorated with handmade ornaments on a snowy background"
liveUrl: "https://christmas-communitree.vercel.app"
repoUrl: "https://github.com/Maddie-The-Muffin/ornament-tree"
---
## Background

A few apps about interacting with strangers have crossed my feed lately, including the viral TwoStrangers website. Those apps provided the soil for the seed of this idea, which germinated when I was running on the treadmill and thinking about something to do for the holidays. I thought, "well, it's almost Christmastime, what about making a digital Christmas tree that anyone around the world can decorate?" I ran back to my computer as soon as my workout finished, started jotting my ideas down, and got right to work.

## Challenges and solutions

I wanted to style a fun, snow-themed footer using SVG, but before this I had only very sparingly written SVG code. Thankfully, I knew of Josh W. Comeau's wonderful SVG guide and kept it handy in a browser window while I wrote the footer SVG. I tried out both ellipses and Bezier curves and found that I preferred the look of the ellipses over the curves. I think it adds a cute touch to the site (and it shows it's okay to use a guide when you've never done something before!)

## What went right

The ornament canvas - which I expected to be the most difficult part of the project - turned out to be surprisingly easy. Granted, the canvas element and getCtx() do much of the heavy lifting, but even so, writing the handlers for pen movement, undo, and even canvas clearing were a piece of cake.

## What went wrong

The app was scaffolded in pure JavaScript, when I had gotten used to writing in TypeScript for my past projects. This meant I had to be very careful writing code as JavaScript is a lot more forgiving than TypeScript when it comes to flagging errors in the code editor. It was good practice, but nonetheless it would have been better to use TypeScript. Next time I will make sure to scaffold projects using TypeScript where feasible.