Testing if Gollum special tags work in GitHub Wikis.

-   [Gollum Wiki: TAGS](https://github.com/gollum/gollum/wiki#tags)

Table-of-contents (TOC) tag
---------------------------

-   [Gollum Wiki: TAGS](https://github.com/gollum/gollum/wiki#table-of-contents-toc-tag)

Gollum provides a special tag to embed table of contents into a page:

    [[_TOC_]]

Let’s test it:

\[\[*TOC*\]\]

TEST FAILED – GH Wiki treats it as a MediaWiki link, and show up in red text because it links to a non-existent page.
