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

[err-elem-cit-journal-2-1] Each <element-citation> of type 'journal' must contain one and only one <person-group> element. Reference '' has <person-group> elements.

[err-elem-cit-journal-2-2] Each <element-citation> of type 'journal' must contain one <person-group> with the attribute person-group-type 'author'. Reference '' has a <person-group> type of ''.

[err-elem-cit-journal-3-1] Each <element-citation> of type 'journal' must contain one and only one <article-title> element. Reference '' has <article-title> elements.

[err-elem-cit-journal-4-1] Each <element-citation> of type 'journal' must contain one and only one <source> element. Reference '' has <source> elements.

[err-elem-cit-journal-4-2-2] A <source> element within a <element-citation> of type 'journal' may not contain child elements. Reference '' has disallowed child elements.

[err-elem-cit-journal-5-1-3] There may be no more than one <volume> element within a <element-citation> of type 'journal'. Reference '' has <volume> elements.

[err-elem-cit-journal-6-5-1] <lpage> is only allowed if <fpage> is present. Reference '' has <lpage> but no <fpage>.

[err-elem-cit-journal-6-5-2] <lpage> must be larger than <fpage>, if present. Reference '' has first page <fpage> = '' but last page <lpage> = ''.

[err-elem-cit-journal-6-7] The following elements may not occur more than once in an <element-citation>: <fpage>, <lpage>, <elocation-id>, and <comment>In press</comment>. Reference '' has <fpage>, <lpage>, <elocation-id>, and <comment> elements.

[err-elem-cit-journal-12] The only elements allowed as children of <element-citation> with the publication-type="journal" are: <person-group>, <year>, <article-title>, <source>, <volume>, <fpage>, <lpage>, <elocation-id>, <comment>, and <pub-id>. Reference '' has other elements.

[err-elem-cit-journal-3-2] An <article-title> element in a reference may contain characters and <italic>, <sub>, and <sup>. No other elements are allowed. Reference '' does not meet this requirement.

[err-elem-cit-journal-5-1-2] A <volume> element within a <element-citation> of type 'journal' must contain at least one character and may not contain child elements. Reference '' has too few characters and/or child elements.

[err-elem-cit-journal-6-2] If <fpage> is present, neither <elocation-id> nor <comment>In press</comment> may be present. Reference '' has <fpage> and one of those elements.

[err-elem-cit-journal-6-6] If the content of <fpage> begins with a letter, then the content of <lpage> must begin with the same letter. Reference '' does not.

[err-elem-cit-journal-6-3] If <elocation-id> is present, neither <fpage> nor <comment>In press</comment> may be present. Reference '' has <elocation-id> and one of those elements.

[err-elem-cit-journal-6-4] If <comment>In press</comment> is present, neither <fpage> nor <elocation-id> may be present. Reference '' has one of those elements.

[err-elem-cit-journal-13] Comment elements with content other than 'In press' are not allowed. Reference '' has such a <comment> element.

[err-elem-cit-journal-10] If <pub-id pub-id-type="pmid"> is present, the content must be all numeric. The content of <pub-id pub-id-type="pmid"> in Reference '' is .

[err-elem-cit-journal-9-1] Each <pub-id>, if present in a journal reference, must have a @pub-id-type of either "doi" or "pmid". The pub-id-type attribute on <pub-id> in Reference '' is .

ref references an organism - 'B. subtilis' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Bacillus subtilis' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'D. melanogaster' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Drosophila melanogaster' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'E. coli' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Escherichia coli' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'S. pombe' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Schizosaccharomyces pombe' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'S. cerevisiae' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Saccharomyces cerevisiae' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'C. elegans' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Caenorhabditis elegans' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'A. thaliana' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Arabidopsis thaliana' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'M. thermophila' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Myceliophthora thermophila' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Dictyostelium' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'P. falciparum' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Plasmodium falciparum' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'S. enterica' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Salmonella enterica' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'S. pyogenes' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Streptococcus pyogenes' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'P. dumerilii' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Platynereis dumerilii' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'P. cynocephalus' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Papio cynocephalus' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'O. fasciatus' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Oncopeltus fasciatus' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'N. crassa' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Neurospora crassa' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'C. intestinalis' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Ciona intestinalis' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'E. cuniculi' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Encephalitozoon cuniculi' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'H. salinarum' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Halobacterium salinarum' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'S. solfataricus' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Sulfolobus solfataricus' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'S. mediterranea' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Schmidtea mediterranea' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'S. rosetta' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Salpingoeca rosetta' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'N. vectensis' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Nematostella vectensis' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'S. aureus' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Staphylococcus aureus' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'V. cholerae' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Vibrio cholerae' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'T. thermophila' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Tetrahymena thermophila' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'C. reinhardtii' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Chlamydomonas reinhardtii' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'N. attenuata' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Nicotiana attenuata' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'E. carotovora' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Erwinia carotovora' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'E. faecalis' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'H. sapiens' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Homo sapiens' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'C. trachomatis' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Chlamydia trachomatis' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Enterococcus faecalis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'X. laevis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Xenopus laevis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'X. tropicalis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Xenopus tropicalis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'M. musculus' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Mus musculus' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'D. immigrans' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Drosophila immigrans' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'D. subobscura' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Drosophila subobscura' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'D. affinis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Drosophila affinis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'D. obscura' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Drosophila obscura' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'F. tularensis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Francisella tularensis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'P. plantaginis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Podosphaera plantaginis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'P. lanceolata' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Plantago lanceolata' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'M. trossulus' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Mytilus trossulus' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'M. edulis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Mytilus edulis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'M. chilensis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Mytilus chilensis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'U. maydis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Ustilago maydis' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'P. knowlesi' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Plasmodium knowlesi' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'P. aeruginosa' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Pseudomonas aeruginosa' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'D. rerio' - but there is no italic element with that correct capitalisation or spacing.

contains an organism - 'Danio rerio' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Drosophila' - but there is no italic element with that correct capitalisation or spacing.

ref references an organism - 'Xenopus' - but there is no italic element with that correct capitalisation or spacing.

ref '' contains . 'PLOS' should be upper-case.

ref '' contains . 'PLOS ONE' should be upper-case.

ref '' has the doi for 'PNAS' but the title is , which is incorrect.

ref '' contains . 'RNA' should be upper-case.

ref '' contains . 'BMJ' should be upper-case.

ref '' has the doi for 'G3' but the title is - it should be either 'G3: Genes|Genomes|Genetics' or 'G3: Genes, Genomes, Genetics'.

ref '' appears to contain the text 'amp', is this a broken ampersand?

ref '' has a source title '' which must be incorrect.

Journal ref '' has a source title '' which must be incorrect. It should be a data or software type reference.

element contains the replacement character '�' which is unallowed -

ref '' has a source title which contains the text 'official journal' - ''. Is this necessary?

ref '' has an article-title with a full stop. Is this correct, or has the journal/source title been included? Or perhaps the full stop should be a colon ':'?

ref '' has an article-title which ends with a full stop, which cannot be correct -

ref '' has an article-title which ends with some full stops - is this correct? -

ref '' has an article-title which begins with 'Correction', 'Retraction' or 'Erratum'. Is this a reference to the notice or the original article?

ref '' has an article-title which contains the text ' journal '. Is a journal title (source) erroneously included in the title? - ''

ref '' has an article-title with one child element, and no text. This is almost certainly incorrect. -

element contains the replacement character '�' which is unallowed -

ref '' is a journal, but it doesn't have a page range or e-location. Is this right?

ref '' has a source , but it is captured as a journal not a preprint.

ref '' is an article, but it has no doi in the format 10.7554/eLife.00000, which must be incorrect.

Journal ref '' has the journal title . Should it be a conference type reference instead?

Journal ref '' has a journal title containing a year - . Should it be a conference type reference instead? Or should the year be removed from the journal title?

is a article, but has a page number, which is incorrect.

is a journal ref without a doi. Should it have one?


## Further reading and links
* https://www.ncbi.nlm.nih.gov/pubmed
* https://search.crossref.org/?q=