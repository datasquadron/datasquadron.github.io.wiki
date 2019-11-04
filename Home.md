Please, see **[reference post](https://github.com/datasquadron/datasquadron.github.io/wiki/Reference-Post)** for post metadata example

For Hero anatomy and pinned posts info, please see [Pinned Posts](https://github.com/datasquadron/datasquadron.github.io/wiki/Pinned-Posts).

***

`layout: post`

**Required.** What blog post should look like. With time, we could have more then one type (say, post, white paper, videopost, etc). 

***

`title: "Introduction to Tableau Prep Pointers"`

**Required.** Blog post title.

***
 
`date: 2019-11-01`

**Required.** Publication date in UTC Format: `2019-11-01T19:20+01:00`. For us it is enough to only have the year-month-date part, but if we need, we can also use hours (24h), minutes and explicitly set post's publication time zone.

*** 

`youtube: k_inzoG7jbo`

**Optional.** In development. At the time of writing, does nothing, whether it's empty, has youtube video id, or doesn't exist at all.  

***

`cover: images/cover.png`

**Optional.** Even though it's optional to set post cover, it is highly encouraged to do so. Posts without a cover look sad and lonely on the home page.

***

`excerpt: "As Tableau already includes powerful features for combining data from different sources and shaping for your visualizations, you may be wondering why you need Tableau Prep at all?"`

**Optional.** Highly encouraged.

***

`pin_to_hero: true`

**Optional.** To pin a post to a hero area of the home page, just set this option to true. Please note, that if there's more than one post has this set to true, only the latest of them will be featured in hero area of the home page. 