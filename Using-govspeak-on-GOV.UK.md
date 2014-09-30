##What is govspeak?

Govspeak is a simplified 'markup' language based on [Markdown](http://daringfireball.net/projects/markdown/syntax). It's designed to be as easy-to-read and easy-to-write as possible, using simple punctuation instead of complicated tags and code.

Govspeak was developed by the [Government Digital Service](digital.cabinetoffice.gov.uk) with some extra features that we use to format content on [GOV.UK.](https://www.gov.uk)

##Headings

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

##Line breaks

To add a line break (a 'soft return', but not a new paragraph), put 2 spaces at the end of a piece of text.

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

We only use numbered lists for describing steps as part of a process. Do this by adding:

    s1. Add numbers.
    s2. Check numbers.
    s3. Love numbers.

This looks like:

<ol>
    <li>Add numbers.</li>
    <li>Check numbers.</li>
    <li>Love numbers.</li>
</ol>

Steps need an extra line break after the final step (ie 2 full blank lines). If you don't do this, other markdown directly after them won't work. If you have a subheading after numbered steps, add a line break after this.

##Tables

Create tables by separating headings with a '|' character. Add a row of hyphens for each column separated by '|' character below this. Then use the '|' character to separate items in each row:

    Test type | Weekday | Evening, weekend and bank holiday
    -|-
    Theory test | £31 | £31
    Abridged theory | £24 | £24
    Practical test | £62 | £75

This is what that table looks like on GOV.UK:

![Govspeak table](https://lh3.googleusercontent.com/nIoQuct82LmCfnYO9YQ6XsKX76_m6WWZmBgypmOfmuPmFKhT8kZWTJRqJuqJVB5OUyL9qRT_em0zJQIeWaVNz0MZXp98gOhtbzfTtUDgDCO24ceTW9NZnpWrBw)

##Links

###Internal links

The end of the URL path (so without https://www.gov.uk) comes straight after this in brackets, with no spaces in between:

    [Income Tax rates](/income-tax-rates)

This looks like:

[Income Tax rates](/income-tax-rates)

###External links

For external links, you need to include the full URL with http:// or www:

    [London Mural Preservation Society](http://londonmuralpreservationsociety.com/)

This looks like:

![London Mural Preservation Society](https://raw.github.com/LambethCouncil/govspeak-drupal/master/example_images/external_link.png)

###Download links

Use '$D' to place download links in a box that shows users they're going to download a file. Always include the file type and size in brackets as part of the link text and title. 

    $D
    [Download 'Jobcentre Plus form for employment' (PDF, 43KB)](http://example.com/example.pdf)
    $D

This is what download links look like:

<img src="https://raw.github.com/LambethCouncil/govspeak-drupal/master/example_images/download.png"/>

When linking to PDFs, don't put the trailing slash '/' at the end, as the link won't work.

This is only used for external download files. If the file is hosted on Inside Government, it should link to the splash page as an internal link.

###Email links

    <address@example.com>

This looks like:

<address@example.com>

##Callouts

To draw attention to content, you can use a variety of callouts. For example, you can put some text in an 'information callout' to indicate that it's something related that's worth knowing.

### Information callouts

    ^This is an information callout.^
    
This looks like:

<img src="https://raw.github.com/alphagov/govspeak/9912e3e1f37439926a1b2bbbd028ae70b7e10547/assets/information_callout.png"/>

### Warning callouts

    %This is a warning callout.%

This looks like:

<img src="https://raw.github.com/alphagov/govspeak/9912e3e1f37439926a1b2bbbd028ae70b7e10547/assets/warning_callout.png"/>

### Example callout

    $E
    **Example**: Open the pod bay doors.
    $E

This looks like:

<img src="https://raw.github.com/alphagov/govspeak/9912e3e1f37439926a1b2bbbd028ae70b7e10547/assets/example.png"/>

##Answer summaries

Use these to sum up content in the 'quick answer' format in 1 or 2 sentences at the top of the page by adding '$!' to the start and end of the text. Don't use this anywhere else, or in any other formats.

$! This is an answer summary. $!

There's an example of what this looks like in the quick answer on [Child Benefit rates](https://www.gov.uk/child-benefit-rates).

##Acronyms

List these in the following format at the end of the document and all occurrences will be marked up as acronyms:

    *[FCO]: Foreign and Commonwealth Office

This means the full text will appear when users hover of the acronym wherever it occurs on the page.

###Example of acronym use

Example: PCSO and PCSOs are both in a piece of content.

Always put the longer one first - otherwise PCSOs will pick up the singular only 'Police Community Support Officer'.

    *[PCSOs]: Police Community Support Officers  
    *[PCSO]: Police Community Support Officer

##Contacts

    $C
    **Student Finance England**
    Telephone: 0845 300 50 90
    Minicom: 0845 604 44 34
    Monday to Friday, 9am to 5pm
    [Find out about call charges](/call-charges)
    $C

Remember to add a call charges link when there are telephone numbers. 

This creates a contact box, which looks like this:

<img src="https://raw.github.com/alphagov/govspeak/9912e3e1f37439926a1b2bbbd028ae70b7e10547/assets/contact_details.png"/>

##Addresses

    $A
    Hercules House
    Hercules Road
    London SE1 7DU
    $A

This creates an address box, which looks like this:

<img src="https://raw.github.com/LambethCouncil/govspeak-drupal/master/example_images/address.png"/>