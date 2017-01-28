---
title: Theme create your own
permalink: /Theme_create_your_own/
---

**Creating your own theme**

*theme.xml*

Instead of using the theme.php, version 0.8+ now uses the theme.xml to set all information of the theme. The theme.php is now only used to define the different template styles (like CUSTOMHEADER and -FOOTER in the past).

You can use the theme.xml of the theme called "blank". The current xml has been pasted here for references.

Todo: display all attributes of the theme xml file. Notes: don't use the & in description; use `&` instead.

<code xml>

<?xml version="1.0" encoding="utf-8"?>
<e107Theme name="blank" version="0.1" date="2008-12-01" compatibility="0.8">

`   `<author name ="Desislav Yosifov [SonicE]" email="support@free-source.net" url="http://free-source.net" />
`   `<description>`Blank e107 admin theme`</description>
`   `<compliance xhtml="1.1" css="2.1" />
`   `<plugins>
`       `<plugin name='chatbox_menu' url='core' />
`   `</plugins>
`   `<layouts>
`       `<layout name='default' title='3 Columns' preview='preview.jpg' previewFull='preview_full.png' default='true' >
`       `<menuPresets>
`               `<area id='1' >
`                   `

<menu name='login' />
<menu name='compliance' />
`               `</area>
`               `<area id='2'>
`                   `

<menu name='online' perm='admin' />
<menu name='powered_by' />
<menu name='sitebutton' />
`               `</area>
`           `</menuPresets>
`       `</layout>
`       `<layout name='alternate' title='2 Columns' preview='preview.jpg' previewFull='preview_full.png' >
`       `<custompages>`usersettings.php`</custompages>
`       `</layout>
`   `</layouts>

</e107Theme> </code>