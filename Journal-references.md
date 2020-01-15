This is a page about entries for journals in the reference list. If you want to know about how to cite references in the text, please go _here_.

## Description
Journal references capture articles published in academic journals, usually consisting of an author list, a year of publication, an article title, a journal name, a volume and a page-range or eLocation ID.

## Mandatory and optional elements

### Container elements
* ` <ref id="bib50">`
* `<element-citation publication-type="journal">`

### Required elements

* `<person-group person-group-type="author">` [author list container]
  * `<name>` [individual author name container]
    * `<surname>` [author surname]
    * `<given-names>` [author initials]
  * `<collab>` [group author name]
* `<year>` [publication year; requires attribute iso-8601-date equal to contents of date]
* `<article-title>` [article title]
* `<source>` [journal name]

### Optional elements

* `<volume>` [volume]
* `<fpage>` and `<lpage>` OR `<elocation-id>` [page range for the article OR elocation ID for the article]
* `<pub-id pub-id-type="doi">` [DOI for the article, if one exists]
* `<pub-id pub-id-type="pmid">` [PubMed ID for the article, if one exists]

## Examples
XML for standard references of this style (several variants) and the corresponding display

```
    <ref id="bib5">
        <element-citation publication-type="journal">
            <person-group person-group-type="author">
                <name><surname>Brettar</surname><given-names>I</given-names></name>
                <name><surname>Christen</surname><given-names>R</given-names></name>
                <name><surname>Hofle</surname><given-names>M</given-names></name>
            </person-group>
            <year iso-8601-date="2004">2004a</year>
            <article-title>Aquiflexum balticum gen. nov., sp nov., a novel marine bacterium of the
            Cytophaga-Flavobacterium-Bacteroides group isolated from surface water of the central Baltic Sea</article-title>
            <source>International Journal of Systematic and Evolutionary Microbiology</source>
            <volume>54</volume>
            <fpage>2335</fpage>
            <lpage>2341</lpage>
            <pub-id pub-id-type="doi">10.1099/ijs.0.63255-0</pub-id>
            <pub-id pub-id-type="pmid">15545480</pub-id>
        </element-citation>
    </ref>
```

## Troubleshooting
List of errors and warnings that can occur, with guidance on how to solve each problem or on when it is OK to let the warning go by and not change anything. Plus cases like spotting unexpanded journal names, title and source running together, problems with group authors etc.

## Further reading
Links to related pages that might be useful (internal wiki pages and external resources e.g. crossref, pubmed etc.)