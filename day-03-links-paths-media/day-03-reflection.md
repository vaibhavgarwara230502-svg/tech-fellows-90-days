# Day 03 Learning Reflection

## Which file path was easiest to get wrong, and why?

The image file path was the easiest to get wrong because the image is stored inside the `images` folder. The path must include the correct folder name and exact image filename.

## How did you confirm that a link points to the right destination?

I clicked each navigation link and checked whether it opened the correct page or jumped to the correct section. I also tested the Projects link to confirm that it jumped directly to the section with `id="projects"`.

## What is the difference between a page link and a fragment link?

A page link opens another HTML page, such as `about.html`. A fragment link uses an `id` to jump to a specific section on the same page, such as `index.html#projects`.

## What would you improve before showing this mini-site to someone else?

Before showing the mini-site to someone else, I would improve the visual design with CSS, make the layout more responsive, and add more content and projects.

## Issue, Cause, and Fix

**Issue:** The profile image stopped displaying.

**Cause:** I temporarily changed the image path from `images/profile.jpg` to `images/profiel.jpg`, which was an incorrect filename.

**Fix:** I restored the correct relative path to `images/profile.jpg`. After refreshing the page, the image displayed correctly again.

## What I learned today

Today I learned how to connect multiple HTML pages, create fragment links to specific sections, use relative paths for local images, and test and fix broken links and image paths.

## GitHub Commit

I will upload the completed Day 03 folder to my Tech Fellows GitHub repository with the commit message:

`Day 03: add linked HTML mini-site`