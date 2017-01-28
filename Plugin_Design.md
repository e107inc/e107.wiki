---
title: Plugin Design
permalink: /Plugin_Design/
---

Introduction to Plugin Design
-----------------------------

This article aims to lead the plugin writing beginner through the basics of writing a simple plugin for e107. It will not go in to detail on every aspect of plugin writing.

Certain assumptions are made, specifically that you are familiar with the basics of:

-   e107
-   what a plugin is
-   PHP programming language
-   MySQL Database usage
-   HTML/XHTML
-   XML
-   Cascading Stylesheets (CSS)

Beginners start here [w3schools.com](http://www.w3schools.com/)

The example plugin in this article is called **myplugin**. It will have an admin page where some preferences can be set by the site administrator, a main page and a menu.

Directory Structure
-------------------

All plugins reside in their own folder within the e107_plugins folder.

Actually, within your plugins folder there are only a few rules as to what goes where. After that, you are free to create whatever directory structure suits your plugin best.

For this example, we will use a fairly common structure within your plugins folder. Here's the basic layout we will be using:

`e107_plugins (dir)`
`|`
`+--myplugin (dir)`
`   |`
`   +--`[`handlers`](/#handlers "wikilink")` (dir) `
`   |  +-- myplugin_class.php  `
`   |`
`   +--`[`images`](/#images "wikilink")` (dir)`
`   |  +-- icon_16.png`
`   |  +-- icon_32.png`
`   |`
`   +--`[`languages`](/#languages "wikilink")` (dir)`
`   |  +--English (dir)`
`   |     +-- myplugin.php`
`   |     +-- admin_myplugin.php`
`   |`
`   +--`[`templates`](/#templates "wikilink")` (dir) `
`   |  +--`[`myplugin_template.php`](/#myplugin_template.php "wikilink")` (dir)`
`   |`
`   +--`[`e_url`](/#e_url "wikilink")` (dir) (opt)`
`   |  +--`[`apache_mod_rewrite`](/#apache_mod_rewrite "wikilink")` (dir)`
`   |  +-- main.php`
`   | `
`   |  -- Required Files ------------------------    `
`   +--`[`admin_myplugin.php`](/#admin_myplugin.php "wikilink")
`   +--`[`myplugin.php`](/#myplugin.php "wikilink")
`   +--`[`myplugin_setup.php`](/#myplugin_setup.php "wikilink")
`   +--`[`myplugin_shortcodes.php`](/#myplugin_shortcodes.php "wikilink")
`   +--`[`myplugin_sql.php`](/#myplugin_sql.php "wikilink")
`   +--`[`plugin.xml`](/#plugin.xml "wikilink")` ! replaces plugin.php - Deprecated - Do not use!`
`   +--index.html - (simply an empty file for security) `
`   |`
`   |  -- Optional Files ------------------------`
`   +--`[`myplugin_css.php`](/#myplugin_css.php "wikilink")
`   +--`[`myplugin.js`](/#myplugin.js "wikilink")
`   +--`[`myplugin.sc`](/#myplugin.sc "wikilink")
`   |`
`   |  -- Optional References -------------------`
`   +--`[`e_event.php`](/#e_event.php "wikilink")
`   +--`[`e_header.php`](/#e_header.php "wikilink")
`   +--`[`e_bb.php`](/#e_bb.php "wikilink")
`   +--`[`e_cron.php`](/#e_cron.php "wikilink")
`   +--`[`e_frontpage.php`](/#e_frontpage.php "wikilink")
`   +--`[`e_help.php`](/#e_help.php "wikilink")
`   +--`[`e_list.php`](/#e_list.php "wikilink")
`   +--`[`e_mailout.php`](/#e_mailout.php "wikilink")
`   +--`[`e_meta.php`](/#e_meta.php "wikilink")
`   +--`[`e_module.php`](/#e_module.php "wikilink")
`   +--`[`e_notify.php`](/#e_notify.php "wikilink")
`   +--`[`e_rss.php`](/#e_rss.php "wikilink")
`   +--`[`e_search.php`](/#e_search.php "wikilink")
`   +--`[`e_sitelink.php`](/#e_sitelink.php "wikilink")
`   +--`[`e_tagwords.php`](/#e_tagwords.php "wikilink")
`   |`
`   | ---------------------------------------- (Checking needed here)`
`    ? +--`[`admin_menu.php`](/#admin_menu.php "wikilink")` ???`
`    ? +--`[`admin_readme.php`](/#admin_readme.php "wikilink")` ???`
`    ? +--`[`myplugin_menu.php`](/#myplugin_menu.php "wikilink")` ???`
`    ? +--`[`myplugin_setup.php`](/#myplugin_setup.php "wikilink")` ???`

plugin.php
----------

blank_setup.php
----------------

[Category:Development](/Category:Development "wikilink") [Category:Plugin Writing](/Category:Plugin_Writing "wikilink")