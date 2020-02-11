There's many ways to skin this cat, i guess.... But there's one online service i've grown to like, that seems to satisfy a lot of my requirements in this problem-space, and that is Imgur.com.  You can upload as many pix as you want, super-fast, group them in titled posts (shared or not to the community) with or without captions, change post titles/ image captions/ rearrange photos any time, super easy... And then you can link these posts and images easily in many different ways/ formats.

Here for example is a direct link to a "Huge Thumbnail" size image =usually works fine for my usual purposes, but you can get it smaller or larger up to original size:

![Back Garden Prep](https://i.imgur.com/7ELWAZCh.jpg "Prepping My Garden")

Now let's see if i can show a small thumbnail on this page, and then get it to pop the larger image above on mouseover -and back down to small thumbnail on mouseout:

<img src="https://i.imgur.com/7ELWAZCt.jpg" onmouseover="this.src='https://i.imgur.com/7ELWAZCh.jpg'" onmouseout="this.src='https://i.imgur.com/7ELWAZCt.jpg'" />

Huh: that didn't quite work as expected; the rollover effect does not work.

Now let's try to embed a post widget in this page:

<blockquote class="imgur-embed-pub" lang="en" data-id="a/jK08leX"><a href="//imgur.com/a/jK08leX">Pocket Garden Redesign/ Reboot</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

Huh: that didn't work either... I think because Github doesn't allow embedded scripts in these pages, IIRC. But it work on my blog, as [displayed on this page](https://www.refarmer.net/post/to-chip-or-not-to-chip/).

Test of all image sizes:
- ![small thumbnail](https://i.imgur.com/S0WxWvUs.jpg "almond flowers, small thumb")
- 