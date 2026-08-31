# INTRODUCTION

When working with HTML, some characters have a special meaning. Characters such as <, >, and & are part of HTML syntax, so directly writing them in certain situations can cause the browser to interpret them as markup.

HTML entities, more precisely called character references, provide a way to represent these characters safely in HTML. They can also be used for characters that are difficult to type directly from a keyboard.

**What Are HTML Entities?**

An [HTML entity](https://www.tpointtech.com/html-entities) is a character reference that represents a specific character in HTML.

A character reference generally starts with an ampersand (&) and ends with a semicolon (;).

For example:

&lt;

is displayed by the browser as:

<

Character references are especially useful when the character itself has a special meaning in HTML.

**Syntax of HTML Entities**

There are three main forms of HTML character references:

Named Entity
&entity_name;

Example:

&copy;

Output:

©
Decimal Numeric Reference
&#entity_number;

Example:

&#60;

Output:

<
Hexadecimal Numeric Reference
&#xhex_number;

Example:

&#x3C;

Output:

<

HTML supports named, decimal, and hexadecimal character references.

**Common HTML Entities**

Some commonly used HTML entities include:

&lt;      <
&gt;      >
&amp;     &
&quot;    "
&apos;    '
&nbsp;    non-breaking space
&copy;    ©
&reg;     ®
&trade;   ™
&euro;    €

These references allow developers to display special characters without confusing them with HTML markup.

**Reserved Characters in HTML**

Some characters are reserved because HTML uses them as part of its syntax.

For example, < is used to start an HTML tag.

If you want to display it as normal text, use:

&lt;

Similarly:

&gt;

displays >.

The ampersand can be represented using:

&amp;

This is particularly important when displaying HTML code as text on a webpage.

Example of HTML Entities

Consider this HTML:

<p>5 &lt; 10</p>
<p>10 &gt; 5</p>
<p>Tom &amp; Jerry</p>

The browser displays:

5 < 10
10 > 5
Tom & Jerry

The browser interprets the character references and renders the corresponding characters.

**HTML Entities for Quotes**

Quotes can also be represented using character references.

For example:

<p>&quot;Hello World&quot;</p>

Output:

"Hello World"

An apostrophe can be represented using:

&apos;

or:

&#39;
Non-Breaking Space

The &nbsp; entity represents a non-breaking space.

Unlike a normal space, a non-breaking space prevents the browser from breaking the text at that particular position.

Example:

<p>New&nbsp;York</p>

The browser treats New and York as connected by a non-breaking space.

This can be useful when two pieces of text should remain together on the same line.

HTML Entities for Copyright and Trademark Symbols

HTML entities can also represent common symbols.

<p>&copy; 2026 My Website</p>
<p>&reg; My Brand</p>
<p>&trade; My Product</p>

Output:

© 2026 My Website
® My Brand
™ My Product
HTML Currency Entities

Currency symbols can be represented using named or numeric character references.

For example:

<p>&euro; 100</p>
<p>&pound; 100</p>
<p>&#8377; 1000</p>

These display:

€ 100
£ 100
₹ 1000

Numeric references can be useful for characters that do not have a convenient named reference.

HTML Entities for Mathematical Symbols

HTML character references can also represent mathematical symbols.

Examples include:

&forall;
&part;
&exist;
&empty;
&sum;

They can be used when mathematical notation needs to be included in HTML content.

**Emoji Character References**

Unicode characters, including many emojis, can also be represented using numeric character references.

For example:

<p>&#128512;</p>
<p>&#128077;</p>
<p>&#10084;&#65039;</p>

These can render as:

😀
👍
❤️

This provides another way to include Unicode characters in HTML.

**HTML Entities Example**

Here is a complete example:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Entities Example</title>
</head>
<body>

    <h1>HTML Entities</h1>

    <p>Less than: &lt;</p>
    <p>Greater than: &gt;</p>
    <p>Ampersand: &amp;</p>
    <p>Copyright: &copy;</p>
    <p>Trademark: &trade;</p>
    <p>Euro: &euro;</p>
    <p>Non-breaking space: Hello&nbsp;World</p>

</body>
</html>

This example demonstrates several commonly used character references.

**HTML Entities vs Direct Characters**

Modern HTML documents normally use UTF-8, which supports a very large range of characters. Therefore, developers do not need an entity for every special symbol.

Character references are most useful when:

A character has a special meaning in HTML.
A character is difficult to type.
You need a non-breaking space.
You want to represent a character using its Unicode code point.
You are displaying HTML syntax as visible text.

Modern browsers can generally display Unicode characters directly when the document uses an appropriate character encoding such as UTF-8.

Why Are HTML Entities Important?

HTML entities help developers control how special characters are interpreted and displayed.

They are particularly important when creating:

Documentation websites
Coding tutorials
Technical blogs
Online HTML editors
Educational webpages
Pages containing mathematical or currency symbols

For example, a tutorial explaining the <p> tag needs to display <p> as text rather than have the browser interpret it as an actual paragraph element.

&lt;p&gt;

is therefore useful for displaying the tag itself.


**Conclusion**

HTML entities, commonly referred to as character references, provide a reliable way to represent special and reserved characters in HTML.

Developers should understand commonly used references such as &lt;, &gt;, &amp;, &quot;, &copy;, and &nbsp;. Numeric decimal and hexadecimal references also provide a flexible way to represent Unicode characters.

Whether you are building a website, writing technical documentation, or displaying HTML code on a webpage, understanding character references is an important part of working effectively with HTML.

