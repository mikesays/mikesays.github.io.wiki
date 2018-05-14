## Filename

Under `_posts/`, copy an existing Post, naming is something like `YYYY-MM-DD-some-hilarious-saying.markdown`, where `YYYY-MM-DD` is the date of the post, and `some-hilarious-saying` is the lowercase, spaces-converted-to-dashes name of the post, and `.markdown` is, well, the format of the file (it should stay `.markdown`).

## Structure

Keep the special section at the top that looks like this:

```
---
layout: sharable_post
title:  "Some hilarious saying"
date:   2018-01-32 22:50:00 -0400
categories: expletives
---
```

Keep the keys, but replace the values as described here:

|key|description|
|---|---|
|layout|Keep this as `sharable_post` unless you don't want to be able to share the post...|
|title|This should be unique. This is probably the thing Mike says.|
|date|Follow the format above. This needs to be a timestamp, including the UTC offset. **Must match the date used in the filename of the Post.**|
|categories| Despite the name being plural, choose only **one** category for the post.|

After the above, posts are formatted into the following sections:

* Quote (though this section has no title)
* Meaning
* Etymology
* Example

Fill in each section as you see appropriate. The intention is not to mock Mike; we are just cataloging his various sayings so they can be enjoyed by the world.

## Formatting Rules

As with other important figures, we emphasize direct quotations from Mike by _italicizing_ them. In markdown, this is done by wrapping quotes in either `_` (underscore) or a single `*` (asterisk).

## How do I get my Post to Show Up?

[Fork](https://help.github.com/articles/fork-a-repo/) the [repo](https://github.com/mikesays/mikesays.github.io), make your changes, then submit a [pull request](https://help.github.com/articles/about-pull-requests).

## I don't know Markdown or Jekyll!

RTFM on [Jekyll](https://jekyllrb.com/), [Github pages](https://pages.github.com/), and [Github-flavored Markdown](https://guides.github.com/features/mastering-markdown/).