I’ve created in the wiki repo multilevel subfolders and sub-pages:

    /subfolder/subpage.md
    /subfolder/subsubfolder/subsubpage.md

Both pages can be viewed corretly, and they are listed in the __Pages__ dropdown menu.

* Their physical path doesn't affect their logical path -- only the page name counts and shows up in the Wiki.
* Because of the above: page names must be unique or they will conflict (can't have pages with same name in different folders)
* Pages in subfolders will display in the Sidebar the contents of the `_Sidebar.*` present in their folder (or its parent folder if none is found, and so on)


I’ll be listing the correct way to link pages in subfolders.

Aslo – for the sake of experimentation – I’ll be documenting different combinations of failed ways to link to it, and the results they yeld. I’m interested in seeing how GitHub treats them.

------------------------------------------------------------------------

# The Right Way to Link

The correct way to link to it is:

    * [subpage](subpage)
    * [subsubpage](subsubpage)

-   [subpage](subpage)
-   [subsubpage](subsubpage)


------------------------------------------------------------------------

# Wrong Ways to Link

## Wrong But Working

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

## Wrong And Broken

These produce 404 error pages:

    * [subfolder/subpage](subfolder/subpage)
    * [/subfolder/subpage.md](/subfolder/subpage.md) 
    * [/subfolder/subpage](/subfolder/subpage)

-   [subfolder/subpage](subfolder/subpage)
-   [/subfolder/subpage.md](/subfolder/subpage.md)
-   [/subfolder/subpage](/subfolder/subpage)

The first one produces a 404 on `raw.githubusercontent.com`. The last two produces a 404 on `github.com`.


## Absolutely Broken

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
