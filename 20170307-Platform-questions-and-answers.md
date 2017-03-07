# RES Platform - Q&A - 2017-03-07

## Data Architect Q&A

### 1.  Should we have cached RDF data in 4store for every resource ingested by RES?

> Why is a full copy of the original data displayed on a resource page ( acropolis proxy URI )?
> I'm accessing the following Creative Work directly: http://acropolis.org.uk/4f6d855f88a54f0c9340d0b67a3d01ef#id
> and part of the RDF that comes back (under .ttl representation of URI) is the source Creative Work with ALL its
> properties.
>
> Does that imply we cache every resource that get indexed (and so given a proxy URI) by RES? 

The quad-store caches data from every graph that we fetch and process, but it should only be caching those triples whose predicates which are named in the rulebase (the `spindle-strip` Twine module performs this task, which is used as part of the `correlate` workflow).

There was a bug in the past where `spindle-strip` was always 'failing-safe' and simply not removing the triples that it was supposed to; it's entirely likely that there are old graphs in the store to which this happened: they'll be replaced next time the crawler refreshes their contents.

It's important to remember that Research & Education Space is not a cache of Linked Open Data: it's an index which has a (large) cache in order to properly process data — which includes traversing relationships between entities which are in distinct graphs (from distinct authorities) that are ingested and processed at different times.

### 2. Rulebase - Future direction 

> How can we architect the platform so that we can ingest anything from anywhere? 
> Our rulebase (in its current form) probably can't cope with this. 
> Do we need per-domain transformers to enable us to get data from widely-varying RDF structures? 
> Do we get publishers to publish data specifically designed for RES to harvest, either in parallel with their
> main dataset or as a subset of their main dataset?
> Or do we ask publishers to reformat their data in a RES-compatible way?

Noting the principle above, it's crucial to downstream applications that there is not a huge variety of data publication approaches in sources of data that we ingest: indeed, the long-term ideal is that the running RES platform doesn't need to exist because catalogue publishers all link to each other by default!

Per-domain transformers violate these core principles of the platform. The remainder are all potential options, depending upon their feasibility in context.

However, there is scope to extend the capabilities of the rule-base, see [spindle#96](https://github.com/bbcarchdev/spindle/issues/96)

### 3. Document description formats VS webpages (as Digital Assets)

> At the moment, all of the formats of description resources are mixed with useful web pages (as the formats can
> also be web pages). But a RES user won't be interested in the description resources and their formats:
> they want the web pages which represent standalone players, articles, ebooks as web pages etc. 
>
> How can we make "valuable" resources in RES more visible? 
> How can they distinguish them from each other?

We can employ (and improve) the scoring mechanism in the rulebase. See also [spindle#15](https://github.com/bbcarchdev/spindle/issues/15) and [spindle#18](https://github.com/bbcarchdev/spindle/issues/18).

### 4. Modelling pure text as Digital Asset

> Pure text is not considered to be one of the Digital Assets we index for RES (Audio/Video/image/Webpage) 

It ought to be! It's a `Document` of type `text/plain`, surely? We don't really care if something's a webpage or a PDF or a plain text document or an Excel Spreadsheet, really — they're all 'documents'.

## SoftwareDev Q&A

### 1.  What is the distinction between 4store, Postgres, S3 in our architecture? 

> This is a simplistic view based on SOC (separation of concern):
> 
> 4store = cache layer for resources ingested into RES
> 
> Postgres = proxy generator, ensures processing of all spindle related functions and stores all RES specific data
> (membership, isDescribedBy etc)
>
> S3 = storage layer for data under RES proxy URIs  
>
> A more concrete question would be:
> When I click on a proxy URI, how do the above work together to provide data to the Quilt page?


Quilt can be configured to work with nearly any combination of these, however in a production setup it uses S3 to obtain pre-rendered N-Quads relating to the entity, and then Postgres for further detail and query responses (e.g., handling "related media" queries).

To get the data here, two separate stacks of Twine are employed, one running `spindle-correlate` and the other running `spindle-generate`. The former reads from the *Anansi* queue to process resources as they're validated as meeting our requirements and the data stored in Anansi's S3 bucket. It then maps co-references of the URIs contained within that LOD to UUIDs (and as a consequence our "proxy" URIs), strips the triples we don't use for processing (`spindle-strip`), and then pushes the stripped graph into 4store.

The correlation to our proxy URI marks that proxy as dirty and needing to be (re-)created by the `spindle-generate` indexes: this fetches data from 4store from all of the graphs containing any data about the the set of URIs related to that topic, then indexes it (in the PostgreSQL database that Quilt connects to) and generates *our* view of that topic: the resulting RDF (including the source data) is then stored in the S3 bucket that Quilt uses.