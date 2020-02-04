This is a page about country names. If you want to know about affiliations instead, please go [here]().

# Description
Country names are used in a number of ways in an article including affiliations, references and author bios. It is important to check these are spelled correctly with the appropriate capitalisation. 


# Structure
What is allowed for each part/element in this item. Crosscheck against the protocol documents in [this folder](https://drive.google.com/drive/folders/0B2wDI5EMHiJ-UzctZnVBdWFwbzA).

| Component     | Contains    |  XML  | Required? |
| ------------- |-------------|-------|:---------:|
| What is it? | What goes in it? | `<xml-tagging>` | Yes/No |

# Examples

## Variant 1
Display:
***
Show what it reads as.
***
XML:
```
<show>tagging</show>
```

## Variant 2 (if applicable)
Display:
***
Show alternative case.
***
XML:
```
<show>tagging</show>
```


# Guidance
This section should highlight anything that a user needs to be aware of when working with this item. Add sub-sections where needed, but be a succinct as possible.

## General troubleshooting
This section should list any general issues that can be spotted without the need to run Schematron tests such as low figure quality, broken paragraphs, badly formatted tables etc.

## Schematron
List of errors and warnings that can occur, with guidance on how to solve each problem or on when it is OK to let the warning go by and not change anything.

### united-states-test-1
**Rule:** 'United States of America' is not allowed it. This should be 'United States'.

**Action:** Change the spelling to United States.


### united-states-test-2
**Rule:** 'USA' is not allowed it. This should be 'United States'.

**Action:** Change the spelling to United States.

### united-kingdom-test-2
**Rule:** '' is not allowed it. This should be 'United Kingdom'

**Action:** Change the spelling to United Kingdom.

### gen-country-test
**Rule:** affiliation contains a country which is not in the allowed list - ''. For a list of allowed countries, refer to https://github.com/elifesciences/eLife-JATS-schematron/blob/master/src/countries.xml.

**Action:** Check the list and change as appropriate. If required, query this change with the author.

# Further reading and links

For the full list of country names - [https://github.com/elifesciences/eLife-JATS-schematron/blob/master/src/countries.xml](). 