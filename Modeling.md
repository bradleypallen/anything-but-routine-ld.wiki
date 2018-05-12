I'm using [BIBFRAME 2.0](http://www.loc.gov/bibframe/docs/index.html) primarily, with a few classes and modeling recommendations taken from the rapidly evolving [Art and Rare Materials Ontologies](https://github.com/LD4P/arm).

The experience so far has been natural, with the work/instance distinction implicit in ABR easily made explicit in the model. Most of the information in instances can be easily captured using a handful of attributes, specifically:

- bf:contributor
- bf:copyrightDate
- bf:identifiedBy
- bf:instanceOf
- bf:note
- bf:provisionActivity
- bf:title

To start with, I'm using string literals to express the basic information in the associated instantiations of bf:Agent, bf:Identifier, bf:Note, and bf:provisionActivity. In the long run, my plan is to work on using various entity resolution resources to augment the labels with URI references linking out to other resources such as Wikidata, DBPedia and/or Library of Congress linked data. For relators in the bf:role of a bf:Agent, I've been trying to keep to the term recommendations in the [LC MARC Code List for Relators.](http://www.loc.gov/marc/relators/relaterm.html)

There are a number of unresolved modeling issues that I plan to chip away at. These include:

- _Preserving the ordering of notes_: one of the long-standing and less-charming aspects of RDF is its lack of respect for preserving order in data elements. This causes trouble when generating a version of ABR directly from the RDF graph. There are hacks to address this but they will add complexity to what is currently a pretty straightforward representation. [Dan Brickley has recently begun to grapple with this issue](https://github.com/schemaorg/schemaorg/issues/1910) in the context of schema.org and the evolution of JSON-LD, so maybe in the future we can solve this by moving from Turtle to JSON-LD as our choice of serialization.
- _Representing uncertainty about publication agents, dates and places_: ABR makes liberal use of cataloger's conventions for encoding uncertainty into strings using square brackets and question marks. I'd like to address this by using arm:InaccuracyNote in conjunction with bf:provisionActivity.
- _Representing citations within notes_: ABR frequently adds citations to specific notes that make reference to other bibliographies or catalogs. I'd like to understand how to augment a bf:Note with that information.
- _Converting document forward references into links_: Notes also make reference to other items in the bibliography, for example when expressing the relationship between a book and earlier appearances of material in article form.
- _Allocating descriptive information between works and instances_: My first cut at the work/instance partitioning of ABR skews heavily towards instances, with little data expressed at the bf:Work level other than the title and links to the various instances of the work. This does not reflect Schottlaender's practice where he often combines a work and instance together into a single record with a single identifier (e.g., A9). In this first pass, I've expediently ignored this nuance, and as a result, have coined identifiers that don't exist in ABR (e.g., A9a). That in itself is a bug that I'll have to address at some point. In addition, however, there are choices to be made across all of the works on which pieces of descriptive information are hung on those works, and implicitly inherited down to their instances, and which have their scope restricted to specific instances. I'm optimistic that these choices can be automated by being cleverer about exploiting the structure in the ABR text.

Besides these issues, there's undoubtedly a bunch more. Once things are in .ttl files, it will be easy to load them into RDF graphs and then into pandas DataFrames to do the exploratory analysis to determine how best to squeeze more structured data out of the notes and the related items.
