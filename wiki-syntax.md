Formatting Syntax
=================

<a href="http://www.dokuwiki.org/DokuWiki" class="interwiki iw_doku" title="http://www.dokuwiki.org/DokuWiki">DokuWiki</a> supports some simple markup language, which tries to make the datafiles to be as readable as possible. This page contains all possible syntax you may use when editing the pages. Simply have a look at the source of this page by pressing “Edit this page”. If you want to try something, just use the <a href="./playground-playground" class="wikilink1" title="playground:playground">playground</a> page. The simpler markup is easily accessible via <a href="http://www.dokuwiki.org/toolbar" class="interwiki iw_doku" title="http://www.dokuwiki.org/toolbar">quickbuttons</a>, too.

Basic Text Formatting
---------------------

DokuWiki supports **bold**, *italic*, *underlined* and `monospaced` texts. Of course you can ****`combine`**** all these.

``` code
DokuWiki supports **bold**, //italic//, __underlined__ and ''monospaced'' texts.
Of course you can **__//''combine''//__** all these.
```

You can use <sub>subscript</sub> and <sup>superscript</sup>, too.

``` code
You can use <sub>subscript</sub> and <sup>superscript</sup>, too.
```

You can mark something as ~~deleted~~ as well.

``` code
You can mark something as <del>deleted</del> as well.
```

**Paragraphs** are created from blank lines. If you want to **force a newline** without a paragraph, you can use two backslashes followed by a whitespace or the end of line.

This is some text with some linebreaks
Note that the two backslashes are only recognized at the end of a line
or followed by
a whitespace \\\\this happens without it.

``` code
This is some text with some linebreaks\\ Note that the
two backslashes are only recognized at the end of a line\\
or followed by\\ a whitespace \\this happens without it.
```

You should use forced newlines only if really needed.

Links
-----

DokuWiki supports multiple ways of creating links.

### External

External links are recognized automagically: <a href="http://www.google.com" class="uri" class="urlextern" title="http://www.google.com">http://www.google.com</a> or simply <a href="http://www.google.com" class="urlextern" title="http://www.google.com">www.google.com</a> - You can set the link text as well: <a href="http://www.google.com" class="urlextern" title="http://www.google.com">This Link points to google</a>. Email addresses like this one: <a href="mailto:andi@splitbrain.org" class="mail">andi@splitbrain.org</a> are recognized, too.

``` code
DokuWiki supports multiple ways of creating links. External links are recognized
automagically: http://www.google.com or simply www.google.com - You can set
link text as well: [[http://www.google.com|This Link points to google]]. Email
addresses like this one: <andi@splitbrain.org> are recognized, too.
```

### Internal

Internal links are created by using square brackets. You can either just give a <a href="./wiki:pagename" class="wikilink2" title="wiki:pagename">pagename</a> or use an additional <a href="./wiki:pagename" class="wikilink2" title="wiki:pagename">link text</a>.

``` code
Internal links are created by using square brackets. You can either just give
a [[pagename]] or use an additional [[pagename|link text]].
```

<a href="http://www.dokuwiki.org/pagename" class="interwiki iw_doku" title="http://www.dokuwiki.org/pagename">Wiki pagenames</a> are converted to lowercase automatically, special characters are not allowed.

You can use <a href="./some:namespaces" class="wikilink2" title="some:namespaces">namespaces</a> by using a colon in the pagename.

``` code
You can use [[some:namespaces]] by using a colon in the pagename.
```

For details about namespaces see <a href="http://www.dokuwiki.org/namespaces" class="interwiki iw_doku" title="http://www.dokuwiki.org/namespaces">namespaces</a>.

Linking to a specific section is possible, too. Just add the section name behind a hash character as known from HTML. This links to <a href="./wiki-syntax#internal" class="wikilink1" title="wiki:syntax">this Section</a>.

``` code
This links to [[syntax#internal|this Section]].
```

Notes:

-   Links to <a href="./wiki-syntax" class="wikilink1" title="wiki:syntax">existing pages</a> are shown in a different style from <a href="./wiki:nonexisting" class="wikilink2" title="wiki:nonexisting">nonexisting</a> ones.

-   DokuWiki does not use <a href="http://en.wikipedia.org/wiki/CamelCase" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/CamelCase">CamelCase</a> to automatically create links by default, but this behavior can be enabled in the <a href="http://www.dokuwiki.org/config" class="interwiki iw_doku" title="http://www.dokuwiki.org/config">config</a> file. Hint: If DokuWiki is a link, then it's enabled.

-   When a section's heading is changed, its bookmark changes, too. So don't rely on section linking too much.

### Interwiki

DokuWiki supports <a href="http://www.dokuwiki.org/Interwiki" class="interwiki iw_doku" title="http://www.dokuwiki.org/Interwiki">Interwiki</a> links. These are quick links to other Wikis. For example this is a link to Wikipedia's page about Wikis: <a href="http://en.wikipedia.org/wiki/Wiki" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/Wiki">Wiki</a>.

``` code
DokuWiki supports [[doku>Interwiki]] links. These are quick links to other Wikis.
For example this is a link to Wikipedia's page about Wikis: [[wp>Wiki]].
```

### Windows Shares

Windows shares like <a href="file://///server/share" class="windows" title="\\server\share">this</a> are recognized, too. Please note that these only make sense in a homogeneous user group like a corporate <a href="http://en.wikipedia.org/wiki/Intranet" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/Intranet">Intranet</a>.

``` code
Windows Shares like [[\\server\share|this]] are recognized, too.
```

Notes:

-   For security reasons direct browsing of windows shares only works in Microsoft Internet Explorer per default (and only in the “local zone”).

-   For Mozilla and Firefox it can be enabled through different workaround mentioned in the <a href="http://kb.mozillazine.org/Links_to_local_pages_do_not_work" class="urlextern" title="http://kb.mozillazine.org/Links_to_local_pages_do_not_work">Mozilla Knowledge Base</a>. However, there will still be a JavaScript warning about trying to open a Windows Share. To remove this warning (for all users), put the following line in `conf/userscript.js`:

``` code
LANG.nosmblinks = '';
```

### Image Links

You can also use an image to link to another internal or external page by combining the syntax for links and <a href="./#images_and_other_files" class="wikilink1" title="wiki:syntax ↵">images</a> (see below) like this:

``` code
[[http://www.php.net|{{wiki:dokuwiki-128.png}}]]
```

<a href="http://www.php.net" class="media" title="http://www.php.net"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="media" /></a>

Please note: The image formatting is the only formatting syntax accepted in link names.

The whole <a href="./#images_and_other_files" class="wikilink1" title="wiki:syntax ↵">image</a> and <a href="./#links" class="wikilink1" title="wiki:syntax ↵">link</a> syntax is supported (including image resizing, internal and external images and URLs and interwiki links).

Footnotes
---------

You can add footnotes <sup><a href="./#fn__2" id="fnt__2" class="fn_top">2)</a></sup> by using double parentheses.

``` code
You can add footnotes ((This is a footnote)) by using double parentheses.
```

Sectioning
----------

You can use up to five different levels of headlines to structure your content. If you have more than three headlines, a table of contents is generated automatically – this can be disabled by including the string `~~NOTOC~~` in the document.

### Headline Level 3

#### Headline Level 4

##### Headline Level 5

``` code
==== Headline Level 3 ====
=== Headline Level 4 ===
== Headline Level 5 ==
```

By using four or more dashes, you can make a horizontal line:

------------------------------------------------------------------------

Images and Other Files
----------------------

You can include external and internal <a href="http://www.dokuwiki.org/images" class="interwiki iw_doku" title="http://www.dokuwiki.org/images">images</a> with curly brackets. Optionally you can specify the size of them.

Real size: <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="media" title="wiki:dokuwiki-128.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="media" /></a>

Resize to given width: <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="media" title="wiki:dokuwiki-128.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="media" width="50" /></a>

Resize to given width and height<sup><a href="./#fn__3" id="fnt__3" class="fn_top">3)</a></sup>: <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="media" title="wiki:dokuwiki-128.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="media" width="200" height="50" /></a>

Resized external image: <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/http///de3.php.net/images/php.gif" class="media" title="http://de3.php.net/images/php.gif"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/http///de3.php.net/images/php.gif" class="media" width="200" height="50" /></a>

``` code
Real size:                        {{wiki:dokuwiki-128.png}}
Resize to given width:            {{wiki:dokuwiki-128.png?50}}
Resize to given width and height: {{wiki:dokuwiki-128.png?200x50}}
Resized external image:           {{http://de3.php.net/images/php.gif?200x50}}
```

By using left or right whitespaces you can choose the alignment.

<a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="media" title="wiki:dokuwiki-128.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="mediaright" /></a>

<a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="media" title="wiki:dokuwiki-128.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="medialeft" /></a>

<a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="media" title="wiki:dokuwiki-128.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="mediacenter" /></a>

``` code
{{ wiki:dokuwiki-128.png}}
{{wiki:dokuwiki-128.png }}
{{ wiki:dokuwiki-128.png }}
```

Of course, you can add a title (displayed as a tooltip by most browsers), too.

<a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" class="media" title="wiki:dokuwiki-128.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/wiki/dokuwiki-128.png" title="This is the caption" alt="This is the caption" class="mediacenter" /></a>

``` code
{{ wiki:dokuwiki-128.png |This is the caption}}
```

If you specify a filename (external or internal) that is not an image (`gif, jpeg, png`), then it will be displayed as a link instead.

For linking an image to another page see <a href="./#image_links" class="wikilink1" title="wiki:syntax ↵">Image Links</a> above.

Lists
-----

Dokuwiki supports ordered and unordered lists. To create a list item, indent your text by two spaces and use a `*` for unordered lists or a `-` for ordered ones.

-   This is a list

-   The second item

    -   You may have different levels

-   Another item

1.  The same list but ordered

2.  Another item

    1.  Just use indention for deeper levels

3.  That's it

``` code
  * This is a list
  * The second item
    * You may have different levels
  * Another item

  - The same list but ordered
  - Another item
    - Just use indention for deeper levels
  - That's it
```

Also take a look at the <a href="http://www.dokuwiki.org/faq%3Alists" class="interwiki iw_doku" title="http://www.dokuwiki.org/faq%3Alists">FAQ on list items</a>.

Text Conversions
----------------

DokuWiki can convert certain pre-defined characters or strings into images or other text or HTML.

The text to image conversion is mainly done for smileys. And the text to HTML conversion is used for typography replacements, but can be configured to use other HTML as well.

### Text to Image Conversions

DokuWiki converts commonly used <a href="http://en.wikipedia.org/wiki/emoticon" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/emoticon">emoticon</a>s to their graphical equivalents. Those <a href="http://www.dokuwiki.org/Smileys" class="interwiki iw_doku" title="http://www.dokuwiki.org/Smileys">Smileys</a> and other images can be configured and extended. Here is an overview of Smileys included in DokuWiki:

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt="8-)" class="icon" /> 8-)

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt="8-O" class="icon" /> 8-O

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=":-(" class="icon" /> :-(

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=":-)" class="icon" /> :-)

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt="=)" class="icon" /> =)

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=":-/" class="icon" /> :-/

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=":-\" class="icon" /> :-\\

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=":-?" class="icon" /> :-?

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=":-D" class="icon" /> :-D

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=":-P" class="icon" /> :-P

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=":-O" class="icon" /> :-O

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=":-X" class="icon" /> :-X

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=":-|" class="icon" /> :-|

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=";-)" class="icon" /> ;-)

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt="^_^" class="icon" /> ^\_^

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=":?:" class="icon" /> :?:

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt=":!:" class="icon" /> :!:

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt="LOL" class="icon" /> LOL

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt="FIXME" class="icon" /> FIXME

-   <img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/" alt="DELETEME" class="icon" /> DELETEME

### Text to HTML Conversions

Typography: <a href="./wiki-dokuwiki" class="wikilink1" title="wiki:dokuwiki">DokuWiki</a> can convert simple text characters to their typographically correct entities. Here is an example of recognized characters.

→ ← ↔ ⇒ ⇐ ⇔ » « – — 640×480 © ™ ® “He thought 'It's a man's world'…”

``` code
-> <- <-> => <= <=> >> << -- --- 640x480 (c) (tm) (r)
"He thought 'It's a man's world'..."
```

The same can be done to produce any kind of HTML, it just needs to be added to the <a href="http://www.dokuwiki.org/entities" class="interwiki iw_doku" title="http://www.dokuwiki.org/entities">pattern file</a>.

There are three exceptions which do not come from that pattern file: multiplication entity (640×480), 'single' and “double quotes”. They can be turned off through a <a href="http://www.dokuwiki.org/config%3Atypography" class="interwiki iw_doku" title="http://www.dokuwiki.org/config%3Atypography">config option</a>.

Quoting
-------

Some times you want to mark some text to show it's a reply or comment. You can use the following syntax:

``` code
I think we should do it

> No we shouldn't

>> Well, I say we should

> Really?

>> Yes!

>>> Then lets do it!
```

I think we should do it

> No we shouldn't

> > Well, I say we should
>
> Really?

> > Yes!
>
> > > Then lets do it!
> >
Tables
------

DokuWiki supports a simple syntax to create tables.

Heading 1
Heading 2
Heading 3
Row 1 Col 1
Row 1 Col 2
Row 1 Col 3
Row 2 Col 1
some colspan (note the double pipe)
Row 3 Col 1
Row 3 Col 2
Row 3 Col 3

Table rows have to start and end with a `|` for normal rows or a `^` for headers.

``` code
^ Heading 1      ^ Heading 2       ^ Heading 3          ^
| Row 1 Col 1    | Row 1 Col 2     | Row 1 Col 3        |
| Row 2 Col 1    | some colspan (note the double pipe) ||
| Row 3 Col 1    | Row 3 Col 2     | Row 3 Col 3        |
```

To connect cells horizontally, just make the next cell completely empty as shown above. Be sure to have always the same amount of cell separators!

Vertical tableheaders are possible, too.

|           |                      |             |
|-----------|----------------------|-------------|
|           | Heading 1            | Heading 2   |
| Heading 3 | Row 1 Col 2          | Row 1 Col 3 |
| Heading 4 | no colspan this time |             |
| Heading 5 | Row 2 Col 2          | Row 2 Col 3 |

As you can see, it's the cell separator before a cell which decides about the formatting:

``` code
|              ^ Heading 1            ^ Heading 2          ^
^ Heading 3    | Row 1 Col 2          | Row 1 Col 3        |
^ Heading 4    | no colspan this time |                    |
^ Heading 5    | Row 2 Col 2          | Row 2 Col 3        |
```

You can have rowspans (vertically connected cells) by adding `:::` into the cells below the one to which they should connect.

Heading 1
Heading 2
Heading 3
Row 1 Col 1
this cell spans vertically
Row 1 Col 3
Row 2 Col 1
Row 2 Col 3
Row 3 Col 1
Row 2 Col 3

Apart from the rowspan syntax those cells should not contain anything else.

``` code
^ Heading 1      ^ Heading 2                  ^ Heading 3          ^
| Row 1 Col 1    | this cell spans vertically | Row 1 Col 3        |
| Row 2 Col 1    | :::                        | Row 2 Col 3        |
| Row 3 Col 1    | :::                        | Row 2 Col 3        |
```

You can align the table contents, too. Just add at least two whitespaces at the opposite end of your text: Add two spaces on the left to align right, two spaces on the right to align left and two spaces at least at both ends for centered text.

Table with alignment
right
center
left
left
right
center
xxxxxxxxxxxx
xxxxxxxxxxxx
xxxxxxxxxxxx

This is how it looks in the source:

``` code
^           Table with alignment           ^^^
|         right|    center    |left          |
|left          |         right|    center    |
| xxxxxxxxxxxx | xxxxxxxxxxxx | xxxxxxxxxxxx |
```

Note: Vertical alignment is not supported.

No Formatting
-------------

If you need to display text exactly like it is typed (without any formatting), enclose the area either with `<nowiki>` tags or even simpler, with double percent signs `%%`.

This is some text which contains addresses like this: http://www.splitbrain.org and \*\*formatting\*\*, but nothing is done with it. The same is true for //\_\_this\_\_ text// with a smiley ;-).

``` code
<nowiki>
This is some text which contains addresses like this: http://www.splitbrain.org and **formatting**, but nothing is done with it.
</nowiki>
The same is true for %%//__this__ text// with a smiley ;-)%%.
```

Code Blocks
-----------

You can include code blocks into your documents by either indenting them by at least two spaces (like used for the previous examples) or by using the tags `<code>` or `<file>`.

``` code
This is text is indented by two spaces.
```

``` code
This is preformatted code all spaces are preserved: like              <-this
```

``` file
This is pretty much the same, but you could use it to show that you quoted a file.
```

Those blocks were created by this source:

``` code
  This is text is indented by two spaces.
```

``` code
<code>
This is preformatted code all spaces are preserved: like              <-this
</code>
```

``` code
<file>
This is pretty much the same, but you could use it to show that you quoted a file.
</file>
```

### Syntax Highlighting

<a href="./wiki-dokuwiki" class="wikilink1" title="wiki:dokuwiki">DokuWiki</a> can highlight sourcecode, which makes it easier to read. It uses the <a href="http://qbnz.com/highlighter/" class="urlextern" title="http://qbnz.com/highlighter/">GeSHi</a> Generic Syntax Highlighter – so any language supported by GeSHi is supported. The syntax uses the same code and file blocks described in the previous section, but this time the name of the language syntax to be highlighted is included inside the tag, e.g. `<code java>` or `<file java>`.

``` code
/**
 * The HelloWorldApp class implements an application that
 * simply displays "Hello World!" to the standard output.
 */
class HelloWorldApp {
    public static void main(String[] args) {
        System.out.println("Hello World!"); //Display the string.
    }
}
```

The following language strings are currently recognized: *4cs, 6502acme, 6502kickass, 6502tasm, 68000devpac, abap, actionscript-french, actionscript, actionscript3, ada, algol68, apache, applescript, asm, asp, autoconf, autohotkey, autoit, avisynth, awk, bascomavr, bash, basic4gl, bf, bibtex, blitzbasic, bnf, boo, c, c\_loadrunner, c\_mac, caddcl, cadlisp, cfdg, cfm, chaiscript, cil, clojure, cmake, cobol, coffeescript, cpp, cpp-qt, csharp, css, cuesheet, d, dcs, delphi, diff, div, dos, dot, e, epc, ecmascript, eiffel, email, erlang, euphoria, f1, falcon, fo, fortran, freebasic, fsharp, gambas, genero, genie, gdb, glsl, gml, gnuplot, go, groovy, gettext, gwbasic, haskell, hicest, hq9plus, html, html5, icon, idl, ini, inno, intercal, io, j, java5, java, javascript, jquery, kixtart, klonec, klonecpp, latex, lb, lisp, llvm, locobasic, logtalk, lolcode, lotusformulas, lotusscript, lscript, lsl2, lua, m68k, magiksf, make, mapbasic, matlab, mirc, modula2, modula3, mmix, mpasm, mxml, mysql, newlisp, nsis, oberon2, objc, objeck, ocaml-brief, ocaml, oobas, oracle8, oracle11, oxygene, oz, pascal, pcre, perl, perl6, per, pf, php-brief, php, pike, pic16, pixelbender, pli, plsql, postgresql, povray, powerbuilder, powershell, proftpd, progress, prolog, properties, providex, purebasic, pycon, python, q, qbasic, rails, rebol, reg, robots, rpmspec, rsplus, ruby, sas, scala, scheme, scilab, sdlbasic, smalltalk, smarty, sql, systemverilog, tcl, teraterm, text, thinbasic, tsql, typoscript, unicon, uscript, vala, vbnet, vb, verilog, vhdl, vim, visualfoxpro, visualprolog, whitespace, winbatch, whois, xbasic, xml, xorg\_conf, xpp, yaml, z80, zxbasic*

### Downloadable Code Blocks

When you use the `<code>` or `<file>` syntax as above, you might want to make the shown code available for download as well. You can do this by specifying a file name after language code like this:

``` code
<file php myexample.php>
<?php echo "hello world!"; ?>
</file>
```

<a href="./wiki-syntax" class="mediafile mf_php" title="Descargar trozo de código fuente">myexample.php</a>  
``` code
<?php echo "hello world!"; ?>
```

If you don't want any highlighting but want a downloadable file, specify a dash (`-`) as the language code: `<code - myfile.foo>`.

Embedding HTML and PHP
----------------------

You can embed raw HTML or PHP code into your documents by using the `<html>` or `<php>` tags. (Use uppercase tags if you need to enclose block level elements.)

HTML example:

``` code
<html>
This is some <span style="color:red;font-size:150%;">inline HTML</span>
</html>
<HTML>
<p style="border:2px dashed red;">And this is some block HTML</p>
</HTML>
```

This is some <span style="color:red;font-size:150%;">inline HTML</span>

And this is some block HTML

PHP example:

``` code
<php>
echo 'A logo generated by PHP:';
echo '<img src="' . $_SERVER['PHP_SELF'] . '?=' . php_logo_guid() . '" alt="PHP Logo !" />';
echo '(generated inline HTML)';
</php>
<PHP>
echo '<table class="inline"><tr><td>The same, but inside a block level element:</td>';
echo '<td><img src="' . $_SERVER['PHP_SELF'] . '?=' . php_logo_guid() . '" alt="PHP Logo !" /></td>';
echo '</tr></table>';
</PHP>
```

`echo 'A logo generated by PHP:'; echo '<img src="' . $_SERVER['PHP_SELF'] . '?=' . php_logo_guid() . '" alt="PHP Logo !" />'; echo '(inline HTML)';`

``` code
echo '<table class="inline"><tr><td>The same, but inside a block level element:</td>';
echo '<td><img src="' . $_SERVER['PHP_SELF'] . '?=' . php_logo_guid() . '" alt="PHP Logo !" /></td>';
echo '</tr></table>';
```

**Please Note**: HTML and PHP embedding is disabled by default in the configuration. If disabled, the code is displayed instead of executed.

RSS/ATOM Feed Aggregation
-------------------------

<a href="./wiki-dokuwiki" class="wikilink1" title="wiki:dokuwiki">DokuWiki</a> can integrate data from external XML feeds. For parsing the XML feeds, <a href="http://simplepie.org/" class="urlextern" title="http://simplepie.org/">SimplePie</a> is used. All formats understood by SimplePie can be used in DokuWiki as well. You can influence the rendering by multiple additional space separated parameters:

| Parameter   | Description                                                                                                                                                                                              |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| any number  | will be used as maximum number items to show, defaults to 8                                                                                                                                              |
| reverse     | display the last items in the feed first                                                                                                                                                                 |
| author      | show item authors names                                                                                                                                                                                  |
| date        | show item dates                                                                                                                                                                                          |
| description | show the item description. If <a href="http://www.dokuwiki.org/config%3Ahtmlok" class="interwiki iw_doku" title="http://www.dokuwiki.org/config%3Ahtmlok">HTML</a> is disabled all tags will be stripped |
| *n*\[dhm\]  | refresh period, where d=days, h=hours, m=minutes. (e.g. 12h = 12 hours).                                                                                                                                 |

The refresh period defaults to 4 hours. Any value below 10 minutes will be treated as 10 minutes. <a href="./wiki-dokuwiki" class="wikilink1" title="wiki:dokuwiki">DokuWiki</a> will generally try to supply a cached version of a page, obviously this is inappropriate when the page contains dynamic external content. The parameter tells <a href="./wiki-dokuwiki" class="wikilink1" title="wiki:dokuwiki">DokuWiki</a> to re-render the page if it is more than *refresh period* since the page was last rendered.

**Example:**

``` code
{{rss>http://slashdot.org/index.rss 5 author date 1h }}
```

-   <a href="http://rss.slashdot.org/~r/Slashdot/slashdot/~3/suQsLzDqqw0/star-trek-discovery-gets-delayed-after-losing-showrunner-bryan-fuller" class="urlextern" title="http://rss.slashdot.org/~r/Slashdot/slashdot/~3/suQsLzDqqw0/star-trek-discovery-gets-delayed-after-losing-showrunner-bryan-fuller">Star Trek Discovery Gets Delayed After Losing Showrunner Bryan Fuller</a> por BeauHD (2016/10/28 09:00)

-   <a href="http://rss.slashdot.org/~r/Slashdot/slashdot/~3/NmBUrGdeRyc/climate-change-rate-to-turn-southern-spain-to-desert-by-2100-report-warns" class="urlextern" title="http://rss.slashdot.org/~r/Slashdot/slashdot/~3/NmBUrGdeRyc/climate-change-rate-to-turn-southern-spain-to-desert-by-2100-report-warns">Climate Change Rate To Turn Southern Spain To Desert By 2100, Report Warns</a> por BeauHD (2016/10/28 05:30)

-   <a href="http://rss.slashdot.org/~r/Slashdot/slashdot/~3/QSa-rui5Rtc/feds-charge-61-people-in-indian-based-irs-phone-scam-case" class="urlextern" title="http://rss.slashdot.org/~r/Slashdot/slashdot/~3/QSa-rui5Rtc/feds-charge-61-people-in-indian-based-irs-phone-scam-case">Feds Charge 61 People In Indian-Based IRS Phone Scam Case</a> por BeauHD (2016/10/28 03:40)

-   <a href="http://rss.slashdot.org/~r/Slashdot/slashdot/~3/75lXc0FOrEA/apples-new-macbook-pro-requires-a-25-dongle-to-charge-your-ios-device" class="urlextern" title="http://rss.slashdot.org/~r/Slashdot/slashdot/~3/75lXc0FOrEA/apples-new-macbook-pro-requires-a-25-dongle-to-charge-your-ios-device">Apple's New MacBook Pro Requires a $25 Dongle To Charge Your iOS Device</a> por BeauHD (2016/10/28 03:00)

-   <a href="http://rss.slashdot.org/~r/Slashdot/slashdot/~3/Ank5bWwtcz4/lawsuit-seeks-to-block-new-york-ban-on-ballot-selfies" class="urlextern" title="http://rss.slashdot.org/~r/Slashdot/slashdot/~3/Ank5bWwtcz4/lawsuit-seeks-to-block-new-york-ban-on-ballot-selfies">Lawsuit Seeks To Block New York Ban On 'Ballot Selfies'</a> por BeauHD (2016/10/28 02:20)

Control Macros
--------------

Some syntax influences how DokuWiki renders a page without creating any output it self. The following control macros are availble:

| Macro       | Description                                                                                                                                                                                       |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ~~NOTOC~~   | If this macro is found on the page, no table of contents will be created                                                                                                                          |
| ~~NOCACHE~~ | DokuWiki caches all output by default. Sometimes this might not be wanted (eg. when the &lt;php&gt; syntax above is used), adding this macro will force DokuWiki to rerender a page on every call |

Syntax Plugins
--------------

DokuWiki's syntax can be extended by <a href="http://www.dokuwiki.org/plugins" class="interwiki iw_doku" title="http://www.dokuwiki.org/plugins">Plugins</a>. How the installed plugins are used is described on their appropriate description pages. The following syntax plugins are available in this particular DokuWiki installation:

-   <a href="http://dokuwiki.org/plugin:info" class="urlextern" title="http://dokuwiki.org/plugin:info">Info Plugin</a> *2013-02-16* por <a href="mailto:andi@splitbrain.org" class="mail">Andreas Gohr</a>
    Displays information about various DokuWiki internals

-   <a href="http://www.dokuwiki.org/plugin:vshare" class="urlextern" title="http://www.dokuwiki.org/plugin:vshare">Video Sharing Site Plugin</a> *2013-04-23* por <a href="mailto:andi@splitbrain.org" class="mail">Andreas Gohr</a>
    Easily embed videos from various Video Sharing sites. Example: {{youtube&gt;XXXXXX}}

-   <a href="https://www.dokuwiki.org/plugin:wrap" class="urlextern" title="https://www.dokuwiki.org/plugin:wrap">Wrap Plugin</a> *2014-02-04* por <a href="mailto:anika@selfthinker.org" class="mail">Anika Henke</a>
    Universal plugin which combines functionalities of many other plugins. Wrap wiki text inside containers (divs or spans) and give them a class (choose from a variety of preset classes), a width and/or a language with its associated text direction.

-   <a href="http://www.dokuwiki.org/plugin:gallery" class="urlextern" title="http://www.dokuwiki.org/plugin:gallery">Gallery Plugin</a> *2013-02-16* por <a href="mailto:andi@splitbrain.org" class="mail">Andreas Gohr</a>
    Creates a gallery of images from a namespace or RSS/ATOM feed

-   <a href="http://www.dokuwiki.org/plugin:odt" class="urlextern" title="http://www.dokuwiki.org/plugin:odt">Open Document Plugin</a> *2010-10-30* por <a href="mailto:andi@splitbrain.org,%20aurelien@bompard.org" class="mail">Andreas Gohr, Aurelien Bompard</a>
    Export the current Wiki page to a OpenOffice ODT file

-   <a href="https://www.dokuwiki.org/plugin:bookcreator" class="urlextern" title="https://www.dokuwiki.org/plugin:bookcreator">Bookcreator Plugin</a> *2010-04-19* por <a href="mailto:l.micco@tiscali.it" class="mail">Luigi micco</a>
    Allow to make a book (PDF or text) from selected pages

-   <a href="http://www.dokuwiki.org/plugin:translation" class="urlextern" title="http://www.dokuwiki.org/plugin:translation">Translation Plugin</a> *2013-09-25* por <a href="mailto:andi@splitbrain.org" class="mail">Andreas Gohr</a>
    Supports the easy setup of a multi-language wiki.

-   <a href="http://dokuwiki.org/plugin:include" class="urlextern" title="http://dokuwiki.org/plugin:include">include plugin</a> *2013-11-25* por <a href="mailto:michael@content-space.de" class="mail">Michael Hamann, Gina Häussge, Christopher Smith, Michael Klier, Esther Brunner</a>
    Functions to include another page in a wiki page

<sup><a href="./#fnt__2" id="fn__2" class="fn_bot">2)</a></sup> This is a footnote

<sup><a href="./#fnt__3" id="fn__3" class="fn_bot">3)</a></sup> when the aspect ratio of the given width and height doesn't match that of the image, it will be cropped to the new ratio before resizing


