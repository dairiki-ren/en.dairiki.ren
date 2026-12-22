---
title: Welcome back...
date: 2026-12-22 12:15:21 +0100
categories: [Meta, Blog]
tags: [meta, blog, wordpress, github-pages, jekyll, migration, selfhost]
---

Hello there, thanks for stopping by and stumbling upon this blog!

I would've greeted you and welcomed you on the beginning of a new blogging
journey, but the story behind this blog actually started in 2024. Back then, I
published articles under the name "Crunchy Studio". I've done way too many
experiments though, and the result is that the blog has been migrated (and
broken 😛) many, many times...

It started as a WordPress instance, [self-hosted on a small home server]({%
post_url 2024-07-14-cant-contain-my-words-wordpress-site-containerized %})
running at home. You can check the Wayback Machine to see how [the site used to
look like](https://web.archive.org/web/20250610/crunchystudio.cc). A few
problems bothered me, though. It was a lot of maintenance work taking care of
security and performance, and uptime was terrible, as I constantly did stuff
with the server and restarted/stopped services from time to time. An urge has
developed in my subconscious that I should seek better solutions, but I did like
the interactivity and ease-of-use of WordPress. So for the time being, I did my
best to keep the blog up and running, but it became more and more of an
exhausting baggage I couldn't drop. I never received direct feedback from
readers, but I always imagined that someone out there would find one of my
solution articles by chance and save an afternoon of debugging headache - which
is the thought that led me to write in the first place, and the thought that
stopped me from dropping the blog altogether. 😛

Things flipped a bit at the beginning of this year. I got myself a super cool
domain for personal use, and I wanted to drop the old Crunchy Studio domain to
avoid paying twice for domains. This was also an opportunity to finally
restructure my current setup, so I took the plunge and decided to migrate the
content of Crunchy Studio to a GitHub Pages site on my personal domain. I was
not really writing anything at the time the GitHub Pages migrations took place,
though, so as lazy as I was, the migration was done half-heartedly at best. The
migration tool I used, which scrapes a WordPress site and downloads all uploaded
content, was also sort of buggy and didn't catch everything. The posts made it
over, some images did not - and lazy me didn't run a check either. Broken post
links were all over the place. Then I wiped the server WordPress used to run on
to use it for something else. And as I thought the migration tool had done its
job, I didn't backup the WordPress webroot. Switching domains was bad enough for
a handful of reasons, and now I've just actively made things worse...

Meanwhile, I started a new blog in Chinese, [dairiki.ren](https://dairiki.ren).
The goal hasn't changed - tinker, and keep track of what I did, while the old
English blog sat on my personal domain, sad and unmaintained, for the largest
part of 2026, until recently, when I've decided to return my personal domain to
personal use - and use [dairiki.ren](https://dairiki.ren) for whatever things
I'd want to publish on the internet. And I remembered I still had the English
blog. And here we are. 😛

The solution I had in mind was using a subdomain for the English blog, which is
a quite different content pool and style than my Chinese blog (which is now the
main blog). Content transfer was easier this time, since the English blog on the
personal domain was already a Jekyll project. I actually took the time to fix
links and images... or more appropriately, VSCode's Copilot did that for me. All
posts could be preserved, the previously missing images could (luckily!) be
fetched from the Internet Archive except one - a screenshot of Flatseal in the
[Fedora post-installation guide]({% post_url
2024-06-14-you-need-this-ultimate-guide-to-fedora-post-installation %}). I just
captured a new screenshot from my remote Linux machine. And wrote down that I
should do better backups next time. 😝

And about the future content on this blog - I'm not too sure. This blog is
mainly created so the old, maybe somewhat valuable content is made public again.
There is already a lot of excellent content on the English-speaking internet, so
my plan now is to focus on [dairiki.ren](https://dairiki.ren). If I do
occasionally manage to figure out niche stuff that would be interesting for
everyone, I will make sure the post is translated and mirrored here for the
broader audience. But feel free to check both of my blogs from time to time! 😛
The plan is always subject to change.

That's about it. Thanks for sticking along this far! Let the journey re-re-rebegin...
