I’ve created in the wiki repo a `subfolder` sub-folder and a `subpage.md` sub-page:

    /subfolder/subpage.md

I’ll be listing the correct way to link the page.

Aslo – for the sake of experimentation – I’ll be documenting different combinations of failed ways to link to it, and the results they yeld. I’m interested in seeing how GitHub treats them…

------------------------------------------------------------------------

The Right Way to Link
=====================

The correct way to link to it is:

    * [subpage](subpage)

-   [subpage](subpage)

------------------------------------------------------------------------

Wrong But Working Linking
=========================

This link will open in the browser the raw markdown source of the page:

    * [subfolder/subpage.md](subfolder/subpage.md)

-   [subfolder/subpage.md](subfolder/subpage.md)

The link is automatically converted to a GitHub raw link:

    https://raw.githubusercontent.com/wiki/tajmone/github-tests/subfolder/subpage.md

It can actually be a handy way to show markdown sources.

------------------------------------------------------------------------

This link will open the “create new page” page for a page named `subpage.md`:

    * [subpage.md](subpage.md)

-   [subpage.md](subpage.md)

------------------------------------------------------------------------

Wrong Linking
=============

These produce 404 error pages:

    * [subfolder/subpage](subfolder/subpage)
    * [/subfolder/subpage.md](/subfolder/subpage.md) 
    * [/subfolder/subpage](/subfolder/subpage)

-   [subfolder/subpage](subfolder/subpage)
-   [/subfolder/subpage.md](/subfolder/subpage.md)
-   [/subfolder/subpage](/subfolder/subpage)

The first one produces a 404 on `raw.githubusercontent.com`. The last two produces a 404 on `github.com`.

Absolutely Wrong Linking
========================

Links starting with double slash are totally broken, and beyond the GitHub.com domain:

    * [//subfolder/subpage](//subfolder/subpage)
    * [//subfolder/subpage.md](//subfolder/subpage.md)

-   [//subfolder/subpage](//subfolder/subpage)
-   [//subfolder/subpage.md](//subfolder/subpage.md)

they open up:

    https://subfolder/subpage
    https://subfolder/subpage.md

------------------------------------------------------------------------

And with these we’ve exhausted all the possible (and stupid) ways to link to a GH Wiki page inside a subfolder.

Looks stupid? Well, at least it spares the curious type from having to prove himself stupid by trying it out himself.
