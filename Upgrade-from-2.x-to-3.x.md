# Upgrading from md_news_author 2.x to md_news_author 3.x

With version 3.0.0 of ``ext:md_news_author`` we have introduced the possibility to add more than one author to a news record. Therefor the update is not done by just upgrading the extension, but some further steps are required.

If you upgrade ``ext:md_news_author`` from version 2.x or below, please follow the instructions below:

## Update extension
1. Update the extension through the extension manager

## Database update
1. Please backup your database
2. Goto install tool, run the Database analyzer and update database if needed
3. Goto the ``extension manager``, find the extension ``md_news_author`` and run the update script. (Behind the extkey you will see a button called ``Execute the update script``. Push this button.)

## Update the templates
Since there is now the possibility to have more than one author attached to a news entry, you have to iterate through the author entries in the templates of ``ext:news``:

Example:

    <f:for each="{newsItem.newsAuthor}" as="author">
        {md:ShowAuthorName(author:'{author}')}
        {author.phone}
        {author. ...}
    </f:for>

**You are done. Check your website and have fun!**

If you find a bug, it would be nice if you add an issue [here](https://github.com/cdaecke/md_news_author/issues).