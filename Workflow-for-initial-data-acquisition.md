The workflow, as it is currently implemented, is shown below:

![Converting Anything But Routine v4.0 into linked data](https://github.com/bradleypallen/anything-but-routine-ld/blob/master/workflow.png)

In the next few sections we describe the various steps in this workflow. (NOTE: the current implementation has only addressed the ABR A list. Work remains to generalize that into code that processes the entire set of data extracted from ABR, but in the following we'll talk as if that's already done.)

#### 1. Generating .csv files from the ABR .pdf

I'm using the [PyPDF2 python library](http://mstamy2.github.io/PyPDF2/) to convert the .pdf file into text. It works, but not very well, on the ABR .pdf file; in the notes, a lot of quotations and other challenging characters get dropped. But it's sufficient to allow me to pattern match against the identifiers and split the text into chunks, each containing the relevant text for that specific instance. I load that into a pandas DataFrame, and do some simple regexp-based extraction of publications, titles and dates from the instance text, saving all of the converted text for an instance to a notes column, then save the DataFrame to .csv files, one per ABR work category. _([generate-csv-from-pdf.ipynb](https://github.com/bradleypallen/anything-but-routine-ld/blob/master/generate-csv-from-pdf.ipynb))_


#### 2. Manual cleansing of the .csv files

Because the notes are poorly handled in the .pdf conversion process, I load the .csv file for each category into a spreadsheet application, and then, row by instance row, make corrections to the text in the notes column, with a fair amount of cutting-and-pasting from the original document. Thank God that works.

#### 3. Generating .ttl files from the .csv files

From the cleansed .csv files, I load them into a pandas DataFrame, do some additional information extraction (using both simple regexps and tooling from the [NLTK natural language processing library](http://www.nltk.org/index.html)), and then iterate through the instances to generate triples which are added to an RDF graph build using the [rdflib Python library](http://rdflib.readthedocs.io/en/stable/). Each instance is serialized out to a .ttl file (which choice of serialization seems to be standard within BIBFRAME and ARM circles). We then generate a .ttl file for each work, adding the links to their coorresponding instances.
_([generate-ttl-from-csv.ipynb](https://github.com/bradleypallen/anything-but-routine-ld/blob/master/generate-ttl-from-csv.ipynb))_

#### 4. Manual cleansing of the .ttl files

The out-of-the-box NLTK sentence tokenization, while useful, doesn't do a great job when confronted with abbreviations and such. In a similar vein, using NLTK's entity chunking to generate values for bf:contributor generates a certain amount of noise in addition to the convenience factor. So I examine and correct each generated .ttl file as needed, comparing it to the entry in the original document, mostly editing notes and agents.

#### 5. Generating an .md document from the .ttl files

The data captured in .ttl files is parsed into an rdflib.Graph. From there, the instance data is loaded into a pandas.DataFrame and then iterated through to generate Markdown summaries of the bibliographical metadata per instance. These are written out to the /docs directory. Integration with [Travis-CI](https://travis-ci.org) is set up so that any updated to the Github repository (e.g. by updates to a work or instance .ttl file) triggers an automated build and push of updated bibliography .md files from /docs to a gh-pages branch of the repository, and from there served up by [Github Pages](https://pages.github.com). The end result is at [http://bradleypallen.org/anything-but-routine-ld/](http://bradleypallen.org/anything-but-routine-ld/). _([main.py](https://github.com/bradleypallen/anything-but-routine-ld/blob/master/main.py))_
