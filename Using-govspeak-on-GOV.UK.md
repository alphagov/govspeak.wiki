##What is govspeak?

Govspeak is a simplified 'markup' language based on [Markdown](http://daringfireball.net/projects/markdown/syntax "Markdown syntax"). It's designed to be as easy-to-read and easy-to-write as possible, using simple punctuation instead of complicated tags and code.

Govspeak was developed by the [Government Digital Service](digital.cabinetoffice.gov.uk) with some extra features that we use to format content on [GOV.UK](https://www.gov.uk). 

###Headings

You can create heading levels using the hash character (#). The number of hashes shows the heading level.

The top-level headings on a page are automatically formatted as H1, so you don't need to use this.

    ##This is an H2 subheading
    ###This is an H3 subheading
    ####This is an H4 subheading 

This is what they look like:

##This is an H2 subheading
###This is an H3 subheading
####This is an H4 subheading 

Don't skip heading levels - eg an H2 to an H4 (missing out H3). Don't insert an H1 anywhere.

##Bold and italic

   **round some text** will turn it bold
   *round some text* will italicise

This is what they look like:

**some bold**
*some italics*

##Bulleted lists

Create bulleted lists using asterisks, hyphens or plus signs at the start of each line:

    * asterisk 1
    * asterisk 2
    * asterisk 3

    - a hyphen
    - another hyphen

    + plus signs
    + more plus signs

This is what they look like:

* item 1
* item 2
* item 3

##Lists of steps

We only use numbered lists for describing steps as part of a process:

    s1. numbers
    s2. to the start
    s3. of your list

which looks like

<img src="https://raw.github.com/LambethCouncil/govspeak-drupal/master/example_images/steps.png"/>

Steps need an extra line break after the final step (ie 2 full blank lines). If you don't do this, other markdown directly after them won't work. If you have a subheading after numbered steps, add a line break after this.

To add a line break, put two returns at the end of a piece of text.

To get content on a new line without a line space, ie a 'soft return', put 2 spaces at the end of the first line using the space bar. You won't see anything on the editing view, but when published or previewed you'll see the line break.

##Tables

Create tables by separating headings with a '|' character. Add a row of hyphens for each column separated by '|' character below this. Also use the '|' character to separate items in each row:

    Fruit | Colour
    -|-
    apple | green
    banana | yellow

This is what a table looks like on GOV.UK:

![Govspeak table](https://docs.google.com/a/digital.cabinet-office.gov.uk/file/d/0B-1L6yOTMVLnbFdMZGdKcW9Tb1k/image?pagenumber=1&w=720)

##Links

###Internal links

    [Income tax rates](/income-tax-rates "Find out more about income tax rates")

This looks like:

[Income tax rates](/income-tax-rates "Find out more about income tax rates")

###External links

For external links, add the external link tag to the end:

    [London Mural Preservation Society](http://londonmuralpreservationsociety.com/){:rel="external"}

This looks like:

<img src="https://raw.github.com/LambethCouncil/govspeak-drupal/master/example_images/external_link.png"/>

Always add a title for your link. This is vital for accessibility.

###Download links

    $D[link text (PDF, 100KB)](http://example.com "link text goes here"){:rel="external"}$D

When linking to PDFs, don't put the trailing slash '/' at the end, as this 404s the link.

###Email links

<address@example.com>

##Callouts

To draw attention to content, you can use a variety of callouts. For example, you can put some text in an 'information callout' to indicate that it's something related that's worth knowing.

^Your text here^ - creates a callout with an info (i) icon.
%Your text here% - creates a callout with a warning or alert (!) icon
@Your text here@ - highlights the enclosed text in yellow

$!...$! - answer summary
Pink summary box

{::highlight-answer}...{:/highlight-answer} - creates a large pink highlight box with optional preamble text and giant text denoted with **.

Example

{::highlight-answer}
The VAT rate is *20%*
{:/highlight-answer}

Acronyms:
*[GDS]: Government Digital Service
Note: Put this at the end of the document and all occurrences will be marked up as acronyms.
Example of acronym usage

Example: PCSO and PCSOs are both in an answer.

Always put the longer one first - otherwise PCSOs will pick up the singular only 'Police Community Support Officer'.

*[PCSOs]: Police Community Support Officers
*[PCSO]: Police Community Support Officer
Composite places

The above things can be combined to create other kinds of information boxes:

$P
$I
$A
Hercules House
Hercules Road
London SE1 7DU
$A

$AI
There is access to the building from the street via a ramp.
$AI
$I
$P
Devolved content sections
:england:content goes here:england:
:scotland:content goes here:scotland:
:london:content goes here:london:
:wales:content goes here:wales:
:northern-ireland:content goes here:northern-ireland:
:england-wales:content goes here:england-wales:
Contacts

There are 3 different types of contacts and addresses. If you want to use contact details, eg emails, telephone numbers, use the 'contact' markdown.
If there are multiple numbers (as below), you should prefix the contact details with 'telephone', textphone' etc (but not 'email'). Put the name of the organisation/department at the top. 
You can add a line break by using a double space at the end of a line.

Simple

$C 
**Benefit Enquiry Line**
020 8692 4730  
$C 

More detailed

$C 
**Benefit Enquiry Line**
<benefit@hmrc.gov.uk>  
**Telephone:** 020 8692 4730  
**Textphone:** 0800 243 355  
Monday to Friday 8am to 8:30pm  
Sunday 10am to 4pm
$C

Addresses

If you're directing people to a postal address that they need to write to, use the 'address' markdown. This creates a visual indication that it's an offline, postal step.

Addresses

$A
A postal address format
Lambeth's Vale
London SE1 7DU
$A

Examples

It's helpful to attempt to demonstrate how some of the more complex benefits are worked out - or they can seem arbitrary. To draw this out from the text, and make it vaguely desirable to read, use the 'example' format. You can see how this would work.

$E
**Example**  

If you look at this page, you'll see all the govspeak commands - in ONE place. Not all over the place, as is traditional.
$E

Note: Style is: add **Example:** to start of your text in the example box