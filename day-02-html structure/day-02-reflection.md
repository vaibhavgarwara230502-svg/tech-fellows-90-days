# Day 02 Learning Reflection

## What is the difference between an HTML tag, element, and attribute?

An HTML tag is a markup used to create the structure of a webpage, such as `<p>` or `<h1>`. An HTML element includes the opening tag, content, and closing tag. An attribute provides additional information about an HTML element, such as `href` in a link or `src` in an image.

## When should you use an ordered list instead of an unordered list?

An ordered list should be used when the order of the items is important, such as steps or ranked goals. An unordered list should be used when the items do not need to follow a particular order, such as a list of skills.

## Why does an informative image need alt text?

An informative image needs alt text so that its meaning or purpose can be understood by people who cannot see the image. It also provides useful information if the image cannot load.

## What did you observe when you broke and then fixed an internal link?

I temporarily changed the `id` of the About Me section from `about` to `about-me` without changing the corresponding link. The About Me navigation link no longer jumped to the correct section because the `href` and `id` did not match. After changing the section id back to `about`, the link worked correctly again.

## One issue, its cause, and the fix

**Issue:** The About Me internal navigation link stopped working.

**Cause:** The section id was changed from `about` to `about-me`, but the navigation link still used `href="#about"`.

**Fix:** I restored the section id to `about` so that it matched the navigation link.

## What I learned today

Today I learned how to structure a webpage using semantic HTML sections, create internal and external links, add an image with meaningful alt text, and debug an internal navigation link.

## GitHub Repository

I will upload my Day 02 work to my Tech Fellows GitHub repository with a meaningful commit message.