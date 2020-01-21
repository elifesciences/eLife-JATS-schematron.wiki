This is a page about entries for journals in the [reference list](https://github.com/elifesciences/eLife-JATS-schematron/wiki/References). If you want to know about how to cite references in the text, please go _here_.

## Description
Within the reference list, Journal references capture articles published in academic journals, usually consisting of an author list, a year of publication, an article title, a journal name, a volume and a page-range or eLocation ID.

## Structure

### Mandatory elements

* ` <ref id="bib50">` [reference container with ID used to cite the reference]
* `<element-citation publication-type="journal">` [element citation tag, indicating this is a structure reference, with reference type attribute]
* `<person-group person-group-type="author">` [author list container]
  * `<name>` [individual author name container]
    * `<surname>` [author surname]
    * `<given-names>` [author initials]
  * AND/OR `<collab>` [group author name]
* `<year>` [publication year; requires attribute iso-8601-date equal to contents of date]
* `<article-title>` [article title]
* `<source>` [journal name]

### Optional elements

* `<volume>` [volume]
* `<fpage>` and `<lpage>` OR `<elocation-id>` [page range OR elocation ID for the article]
* `<pub-id pub-id-type="doi">` [DOI for the article, if one exists]
* `<pub-id pub-id-type="pmid">` [PubMed ID for the article, if one exists]

## Examples
### Journal reference with page range.
XML:
```
    <ref id="bib1">
        <element-citation publication-type="journal">
            <person-group person-group-type="author">
                <name><surname>Aivazian</surname><given-names>D</given-names></name>
                <name><surname>Serrano</surname><given-names>RL</given-names></name>
                <name><surname>Pfeffer</surname><given-names>S</given-names></name>
            </person-group>
            <year iso-8601-date="2006">2006</year>
            <article-title>TIP47 is a key effector for Rab9 localization</article-title>
            <source>The Journal of Cell Biology</source>
            <volume>173</volume>
            <fpage>917</fpage>
            <lpage>926</lpage>
            <pub-id pub-id-type="doi">10.1083/jcb.200510010</pub-id>
            <pub-id pub-id-type="pmid">16769818</pub-id>
        </element-citation>
```
Display:
***
Aivazian D, Serrano RL, Pfeffer S. 2006. TIP47 is a key effector for Rab9 localization. _The Journal of Cell Biology_ **173**:917–926. DOI:[10.1083/jcb.200510010](https://doi.org/10.1083/jcb.200510010) PMID:[16769818](https://www.ncbi.nlm.nih.gov/pubmed/16769818)
***
### Journal reference with eLocation ID.
XML:
```
    <ref id="bib5">
        <element-citation publication-type="journal">
            <person-group person-group-type="author">
                <name><surname>Llorca</surname><given-names>A</given-names></name>
                <name><surname>Ciceri</surname><given-names>G</given-names></name>
                <name><surname>Beattie</surname><given-names>R</given-names></name>
                <name><surname>Wong</surname><given-names>FK</given-names></name>
                <name><surname>Diana</surname><given-names>G</given-names></name>
                <name><surname>Serafeimidou-Pouliou</surname><given-names>E</given-names></name>
                <name><surname>Fern&#x00E1;ndez-Otero</surname><given-names>M</given-names></name>
                <name><surname>Streicher</surname><given-names>C</given-names></name>
                <name><surname>Arnold</surname><given-names>SJ</given-names></name>
                <name><surname>Meyer</surname><given-names>M</given-names></name>
                <name><surname>Hippenmeyer</surname><given-names>S</given-names></name>
                <name><surname>Maravall</surname><given-names>M</given-names></name>
                <name><surname>Marin</surname><given-names>O</given-names></name>
            </person-group>
            <year iso-8601-date="2019">2019</year>
            <article-title>A stochastic framework of neurogenesis underlies the assembly of neocortical
               cytoarchitecture</article-title>
            <source>eLife</source>
            <volume>8</volume>
            <elocation-id>e51381</elocation-id>
            <pub-id pub-id-type="doi">10.7554/eLife.51381</pub-id>
            <pub-id pub-id-type="pmid">31736464</pub-id>
        </element-citation>
    </ref>
```
Display:
***
Llorca A, Ciceri G, Beattie R, Wong FK, Diana G, Serafeimidou-Pouliou E, Fern&#x00E1;ndez-Otero M, Streicher C, Arnold SJ, Meyer M, Hippenmeyer S, Maravall M, Marin O. 2019. A stochastic framework of neurogenesis underlies the assembly of neocortical cytoarchitecture. _eLife_ **8**:e51381. DOI:[10.7554/eLife.51381](https://doi.org/10.7554/eLife.51381) PMID:[31736464](https://www.ncbi.nlm.nih.gov/pubmed/31736464)
***

## Troubleshooting
List of errors and warnings that can occur, with guidance on how to solve each problem or on when it is OK to let the warning go by and not change anything. Plus cases like spotting unexpanded journal names, title and source running together, problems with group authors etc.

### element-citation-journal-tests
The only elements allowed as children of &lt;element-citation&gt; with the publication-type="journal" are: &lt;person-group&gt;, &lt;year&gt;, &lt;article-title&gt;, &lt;source&gt;, &lt;volume&gt;, &lt;fpage&gt;, &lt;lpage&gt;, &lt;elocation-id&gt;, &lt;comment&gt;, and &lt;pub-id&gt;. Reference '<value-of select="ancestor::ref/@id"/>' has other elements.

## Further reading and links
* https://www.ncbi.nlm.nih.gov/pubmed
* https://search.crossref.org/?q=