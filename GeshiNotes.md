---
title: GeshiNotes
permalink: /GeshiNotes/
---

Usage
-----

You need to use the **Advanced Tag Format:** &lt;code \['language'|list\] \[n\] &gt;source code here&lt;/code&gt;

**Tag Examples**

*- advanced code tag*
&lt;code php&gt; echo "Hello World"; &lt;/code&gt;

<code php> function ReadLanguages() {

`       global $languages, $languagesPath;`
`       $dirHandle = opendir($languagesPath) `
`                       or die("ERROR: Invalid directory path - [$languagesPath], Modify the value of \$languagesPath'");`
`       $pattern = "^(.*)\.php$";`
`       while ($file = readdir($dirHandle))     `
`       {       `
`               if( eregi($pattern, $file) )                            `
`                       $languages[] = eregi_replace($pattern, "\\1", $file); `
`       }`
`       closedir($dirHandle);`

} </code>

*- advanced code tag with line numbers*
&lt;code php n&gt; echo "Hello World"; &lt;/code&gt;

*- default code tag*
&lt;code&gt; echo "Hello World"; &lt;/code&gt;

*- display a list of supported languages*
&lt;code list&gt;&lt;/code&gt;

*- if invalid language argument, return the language list*
&lt;code invalid&gt; echo "Hello World"; &lt;/code&gt;