_work in progress_ 

# Target audience

This document is for people that are in a situation similar to where I was a few years ago: 
- You are a developer in a fairly large enterprise.
- You provide services and frameworks to other developers working for the same enterprise.
- You document your services and frameworks because you want your users to understand and like your offers.
- You try to keep the support effort for your services at a minimum.
- You have very limited time for documentation tasks and your main occupation is not to be a technical writer.

**Disclaimer** This is what *I believe* helps writing understandable technical documentation. 

# Language

A friendly voice and simple, clear sentences with easy-to-understand wording help the reader understanding the text a bit better. Many times, both writers and readers are not native English speakers.

Keep the following in mind:
- Make every word count.
- Let active voice dominate. Use imperative voice for procedures and tasks.
- The action should be in the verb. Avoid weak verbs (like have, be, make, do).
- Use 'that' and 'who'.
- Use optional punctuation.
- Avoid jargon, non-English words (ad-hoc), abbreviations (i.e., e.g.).
- For numbers, use 1, 2, 3, ten, fifty, and 1 million. Spell out ordinal numbers, for example eighty-first.
- For dates, use June 12, 2014.
- To refer to other parts of the text, use _earlier_ and _later_ rather than _below_ and _above_. For code and graphics, use _following_.

# Text structure

It is essential to keep the text scannable. The reader is impatient and has a limited attention span. The reader will look at the first parts of the page and then probably try out the code samples.

To keep the text scannable, consider the following:
- Put conclusions first.
- Keep paragraphs short.
- Use headings, lists, tables, code samples, and diagrams.
- Be consistent in style, structure, voice. Do similar things in a similar way.

## Headings

Headings help finding the parts of the text which are relevant. For longer documents, _Table of Contents_ are beneficial, especially if they are accessible at all times. An example for a table of content which is always accessible is the [Twitter Bootstrap documentation](http://getbootstrap.com/getting-started/).

Keep the following in mind:
- For capitalisation, use sentence-style (the first word starts with an uppercase letter, the following don't).
- Use single form. Good: Load a file. Not so good: Loading files.
- In the first sentence after the heading, do not assume the reader has read the heading.

## Lists

Rather than writing a long paragraph, consider using a list. Here are some notes:
- Items in a list should be similar (parallel) to each other.
- Sentences should end with a period.
- Single-word items should not end with a comma.

## Code samples

Code samples help to get the reader active. Here are some notes:
- Before placing the code block, describe the purpose of the code and where the action takes place (file name or folder name).
 - Good: The following code sample shows how to ... .
 - Bad: Here is a code snippet:

## Diagrams

Diagrams can help transporting information much quicker than text. Here are some notes:
- Introduce the diagram in the text before it is shown.
- Be careful with colors because some people have difficulties differentiating them. 
- Use friendly, non-aggressive colors.
- Align the boxes and the lines to avoid confusion.

The following diagram is an example which is easy to understand:

![](https://github.com/shaehnel/lifesaver/blob/master/diagram_good.png)

The following diagram is an example which is irritating and confusing because the boxes have different sizes, are not aligned, and have different colors (for no apparent reason):

![](https://github.com/shaehnel/lifesaver/blob/master/diagram_notsogood.png)

# Style

Choosing the right fonts, colors and sizes for the text is essential for its acceptance and for the willingness of a reader to look at it.

When working with a enterprise wiki (Confluence, Github, ...), styling has already been done for you. 
If you are writing your own style sheets, consider the following:
- Try to copy the style from wikis or other documents that you like.
- Use a sans-serif font for normal text. Use a monospaced font for code.
- Leave a lot of white space between paragraphs and headlines.
- Use your company's style guide.

Use the available styles in a consistent way.

## Examples

The following code sample shows how to use some parts of Bootstrap in your Javascript application.

    $('.btn.danger').button('toggle').addClass('fat')

Here comes a bit `inline code`. I also like to use that for filenames, for example `/usr/local/maven`.

Here is something about a menu item. To use it, go to **File** and then click **Open**. 

A cross reference should be part of the sentence, for example the link to the [Twitter Bootstrap documentation](http://getbootstrap.com/getting-started/).

# Further readings

Much more detailed information is available in books such as:
- [Microsoft Manual of Style](http://www.amazon.com/Microsoft-Manual-Style-4th-Edition/dp/0735648719/)