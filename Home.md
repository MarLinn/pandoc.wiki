Priority Features
=================

* Paragraphs
* Headers
* Lists
* Basic styling (bold, ital, etc.)
* Footnotes
* Citations
* Links (internal/external)

The above should be considered the minimum-viable product.

Then:

* [Blockquotes](#block-quotes-and-code-blocks) (depending on how complicated it is)
    * This should not be complicated to implement, but requires careful consideration which styles are to be interpreted as describing blockquotes. Suggestion: defining blockquotes as paragraphs whose style name matches `.*[qQ]uote.*`, and those whose indentation is even sligtly larger than the maximum indentation of all default styles.
* Tables (simple, no header)
* Others as time permits / after first version released

I'm curious about track changes and versions. How would those convert from ODT to another format like Markdown? 
 * I changed the [respective section](#versioning) to include some more information and thoughts about this. (M)


Possible Features
=================

The features on this list are a selection of what could be implemented
in the odt reader. Some more features and some more intelligent handling
of features on this list could be implemented by extending other parts
of Pandoc and/or its writers. I did not include these options when I saw
them, as I am not yet sure how hard they would be to implement and how
open the community would be to such suggestions.

Appart from that, I tried to make this list as complete as possible,
incorporating all features that at least one of odt, markdown and Pandoc
offers.

The terms used for the assessments are chosen to be compatible with the
"internal" side of a SWAT analysis, to be complemented by "external"
influences for a full prioritization.

Paragraphs
==========

###### Risks:

None

###### Chances:

Paragraphs should be extremely easy to implement

Headers
=======

###### Risks:

None

###### Chances:

Headers should be extremely easy to implement

Lists
=====

###### Risks:

There are several types of lists on both ends, which have to be matched
to each other. This is a very small issue though.

###### Chances:

Lists should be extremely easy to implement

Basic styling
=============

This includes:

-   Emphasis
-   Small caps
-   Strikeout
-   Superscript
-   Subscript

###### Risks:

Contrary to intuition, these features are among the more complex ones to
implement. The reason is that a whole hierarchy of several overlapping
styling rules has to be taken into consideration.

###### Chances:

This should be a feature where large parts of the docx reader can be
adapted, because docx seems to rely on styles to define structure even
more than odt does. Also, some of the other features require
interpretation of styles, so they would rely on the same base.

Tables
======

###### Risks:

Odt supports table headers, but at least some applications (namely Open
Office) do not use this feature. Accordingly, to implement table
headers, styles would have to be interpreted. The same is true for
relative sizing and alignment.

###### Chances:

Tables in general should be very easy to implement. Table headers should
be very easy to implement once styles are interpreted correctly.

###### Notes:

Odt supports table cells spanning multiple rows and/or columns. This
feature is neither supported by Pandoc nor by Markdown. It would have to
be addressed though, either by leaving cells blank or by duplication of
content. The first of these options is of course simpler.

I would suggest to go this route unless the other option fits a certain
use case better.

Definition lists
================

###### Risks:

Odt does not offer the option to define definition lists natively. If
these are to be implemented, some interpretation of styles is necessary.

###### Chances:

The docx reader has its own version of this, which could possibly be
adapted.

###### Notes:

If definition lists are to be implemented, discussion of preferences for
the styling rules that should be used is of course neccessary.

Block quotes and code blocks
============================

###### Risks:

Odt does not offer the option to define code blocks natively. If these
are to be implemented, some interpretation is necessary.

###### Chances:

None

###### Notes:

As with definition lists, if this feature is to be implemented, the
styling to use would have to be discussed first.

Possible options for blockquotes: Interpret paragraphs as blockquotes ...
 * ... if their style follows a certain naming pattern, eg. `Blockquote` or `.*quote`
 * ... if their style has certain properties, eg. indentation or italics (indentation is defined in terms of padding, so a threshold would have to be guessed)
 * ... which are surrounded by quotation marks
 * Combine these approaches

External links
==============

###### Risks:

None

###### Chances:

External links should be extremely easy to implement

Footnotes
=========

###### Risks:

None

###### Chances:

Footnotes should be very easy to implement.

Citations
=========

###### Risks:

None

###### Chances:

Citations should be relatively easy to implement.

Other internal references
=========================

###### Risks:

None

###### Chances:

Internal references should be moderately easy to implement.

Images
======

###### Risks:

Pandoc seems to treat images as external content which can be replaced
by a link for practical purposes. Odt however can also include images
inside of the document package. Currently there seems to be no handling
mechanism in Pandoc that allows the consistent copying of such images.
As the same is true for docx, the docx reader currently treats images as
a link to the inside of the source document.

###### Chances:

None

###### Notes:

Odt does not force images to be included in the document package but can
also use external ressources. For many practical purposes, this should
suffice if users can be trained.

Math formulas
=============

###### Chances:

Both odt and Pandoc support a latex-inspired sytnax for formulas.

###### Risks:

The required effort depends largely on the exact differences between
both formula languages. I have only looked superficially into those
differences yet.

Variables
=========

Odt files can define variables and places that use those variables.
Applications can later use those to change or compute content.

Pandoc has only very little support for this, while odt relies on
applications to be able to do these computations. Accordingly, a basic
implementation might be neccessary.

There are two different stages of complexity to consider:

Static values
-------------

Static values are mostly meta data that is used in the textual content.
Examples include page numbers, the authors, and the title of a document.

###### Risks:

Pandoc has fewer concepts than odt. For example, there are no "pages".
As a result, some values would necessarily have nonsesensical values.

###### Chances:

None

###### Notes:

Pandoc can handle some of these values, and use them differently in
different output formats (eg. a "title" would be used as the page title
if exporting to html). Others would simply be inserted in the text.

Computed values
---------------

Some values are meant to be computed by applications based on static
values and user defined variables. The resulting values are used for

-   Simple computed values that are just included in the text
-   Computed sequences, which are basically several computed values
    whose expressions also involve their relative position to each
    other. One use case is the numbering of images, tables, etc.
-   Conditional/hidden text whose apperance can depend on the result of
    a computation.

All these features require the evaluation of an expression. These
expressions use a domain specific language that would have to be
(partly) implemented.

###### Risks:

The underlying language is quite large. In fact, it is the same used for
formulas in ods spreadsheets, and as such has a lot of predefined
functions that one might want to have mapped to follow the
specification. As a first number, the most basic "canonical"
implementation contains 17 operators and 110 functions.

###### Chances:

-   Many of these 110 functions are specific to spreadsheets or
    databases
-   The specification explicitly allows the exclusion of functions
-   The specification defines every function precisely.
-   Implementing domain specific languages is one of the areas Haskell
    excels in

###### Notes:

Often, applications store computed values in the file, but these may be
out of date if a user did not click on "refresh all" or a similarly
named option before saving.

If required, I would suggest the following approach:

-   Specifying a default for hidden text, possibly changeable via a
    command line argument
-   Implementation of parts of the language
-   Relying on future contributors to fill the gaps

Indexes
=======

Pandoc does not natively support any indexes other than a table of
contents yet. Odt files, however, can contain several different types of
indexes. For each of those, a choice between implementation and
non-implementation is possible.

These are the types of indexes odt offers:

-   Illustration indexes
-   Table indexes
-   User defined indexes
-   Alphabetical indexes
-   Tables of content <br/> These are a special case, as Pandoc has the
    ability to automatically generate such a table. But the position of
    this table is currently only determined by the writer and the
    template it uses. As a result, the declaration of a table of
    contents in an odt file can not be retained without changing Pandoc.
    As a result, I list it here together with the other indexes.

###### Risks:

To update indexes the document must be traversed more often, reducing
performance.

###### Chances:

All of these indexes could be implemented using some common base. That
means after implementing the first type of index, the other ones become
much simpler to add. Parts of that base may later be reused by other
readers and writers as well.

###### Notes:

Applications can store temporary data for each index in the odt file.
This data could be used instead of computing up-to-date indexes, but it
may also be outdated if a user forgot to hit the "refresh references"
button before saving.

General support for a general-index-feature in Pandoc has recently been
requested on Pandocs issue tracker. It has not been thoroughly discussed
yet though.

Versioning
==========

Odt files offer two ways to track versions of a file:

Tracked changes
---------------

Odt files can track changes of text, for example for reviews. The open
office family of applications offers tools to track, review, accept, and
reject such changes.

###### Risks:

Pandoc is not built for this kind of feature, so some restrictions will apply (see the notes).

###### Chances:

Pandoc already has support for the aequivalent feature in docx,
including the command line option `--track-changes=accept|reject|all` (See the [reader options section](http://johnmacfarlane.net/pandoc/README.html#reader-options) in the user guide).

###### Notes:

The existing command line option shows what is possible : Basically, the reader selects or computes one version, assumes it to be the "right" one, and reports it to the rest of Pandoc. The odt reader could do the same or expand this method in two ways:

- Finer grained handling (eg. selecting a version based on author and editing time)
- Including all versions, but applying custom styling (eg. strike-out for deleted elements). This option is limited by the restricted styling offered by Pandoc, so a change containing already styled elements can easily create ambiguity.

Versions
--------

Odt files can contain other documents, including other odt files. This
feature is exploited by some applications (namely the open office
family) to store older versions of the same document, among other use
cases. This feature is kept completly separate from the *tracked
changes* feature. An implementation of this feature would allow a roll
back to an earlier version with a command line argument.

###### Risks:

This behaviour is not standardized.

###### Chances:

The open office family is to be expected to be quite compatible to each
other

###### Notes:

The options are even more restricted than in the case of tracked changes.

Notes on both methods:
----------------------

Looking at this from a larger perspective, there might be a better way in general. You're already using a versioning system, so it seems redundant to use a second or even a third one. Yet the ones integrated in odt could be seen as more user friendly, as the applications offer a nice user interface, automatic styling etc. (I personally think this to be true for tracked changes, but not for versions, but then I'm not your users.)

My suggestion, then, if your users want to use odt versioning, would be this:

We could use big parts of the yet-to-be odt reader code outside of Pandoc to extract a list of versions (of one or both kinds). This list could be used in your scripts to call Pandoc several times with different parameters to extract all versions, commiting each version individually. For each version, Pandoc could also create a "canonical" odt file of the original, containing only the data of this version. This would not be the most performant option, but it seems fairly achievable.


Encryption
==========

Odt files and parts of them can be encrypted. This feature would consist
of one or several decryption methods and a command line argument to
provide the password.

###### Risks:

There is one main encryption method, but others are supported as well. I
have neither researched yet which algorithms are actually used by
applications nor which algorithms are already implemented as Haskell
libaries in a useable way.

###### Chances:

None

Signatures
==========

Odt files can be digitally signed, both before and after encryption.
This signature could be checked to verify the author(s).

###### Risks:

I have neither researched yet which algorithms are actually used by
applications nor which algorithms are already implemented as Haskell
libaries in a useable way

###### Chances:

None
