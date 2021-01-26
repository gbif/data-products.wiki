# Metadata

Over all the quality of the metadata is highly variable and depends on the type of a given dataset.
However, a number of metadata fields are mandatory (see for example the [metadata requirements for occurrence datasets](https://www.gbif.org/data-quality-requirements-occurrences)).
In the next few paragraphs, we will focus mostly on the detail of the "description" field.

For more detail on the metadata terms and content, see our wiki page: [GBIF Metadata Profile – How-to Guide](https://github.com/gbif/ipt/wiki/GMPHowToGuide)

## Dataset Description

The main purpose of this field would be to answer the questions:
* Who?
* What?
* Why?
* When?
* Where?
* How?

All these questions can be partially answers by the content of the dataset itself.
For example, see the [metrics page](https://www.gbif.org/dataset/a6058a01-5880-41f5-9dbf-3eef8591f714/metrics) for the dataset titled "Asteroids, ophiuroids and holothurians from the South-Eastern Weddell Sea (Southern Ocean)". One can argue that these metrics answer two questions: what? (Echinodermata) and when? (from 1983 to 1985). In addition to that, [its main page](https://www.gbif.org/dataset/a6058a01-5880-41f5-9dbf-3eef8591f714) displays a map of the geolocated records, thereby answering the question: where?

However, since the metadata must remain discoverable even in the absence of data (see FAIR F3), this information should be integrated in the metadata as well.
Perhaps, some tools could help generating reliable metadata from the data content and fill potential gaps. The metadata might also be able to help the data quality control. In both cases, the metadata entered by the author should take precedence over whatever can be inferred from the data content.

### Guidelines and metrics

Publishers do not always have the time or resource to provide rich and complete metadata. That is why we need to provide them with guidelines and quality metrics. Here are the proposed quality requirements (subject to change). For each of these categories, I suggest a labelling/scoring system as well.

The visual representation of this scoring system can be found [for BID datasets](https://github.com/gbif/data-products/blob/master/metadata/baseline_metrics_metadata_BID_datasets.ipynb) and [for a more random sample of datasets](https://github.com/gbif/data-products/blob/master/metadata/baseline_metrics_metadata_all_dataset_NO_plazi_geotag_pangea.ipynb) in this repository.
[Here](https://github.com/gbif/data-products/blob/master/metadata/metadata_quality_dataset_no_password.ipynb) is the script used to generate some Node metrics.
Right now, all of the categories are represented. Later on, one might choose to display only "mandatory" or "filled" categories. For example, one might not need to document why a herbarium dataset was created.

#### 1) Who? - Contact information

Who can answer questions about this datasets? Who can modify this dataset?
Contact(s) are already in the [data quality requirements](https://www.gbif.org/data-quality-requirements-occurrences#emlContact).

We suggest that at least one contact with a valide email address be in the metadata:
* **Empty** : contacts are missing (no administrative nor technical contact)
* **ok** : at least one contact is associated with the resource (administrative or technical contact)
* **good** : at least one of the contact associated with the resource has an email address (administrative or technical contact)

#### 2) What?

Here I decided to put the "general" description and the taxonomic coverage in the same category. For the scoring system, I added points but they are not necessarily building on top of each other. This will probably be changed later on. Feel free to comment.

##### 2.a) Title and Description

The title must be both concise and explanatory, completed by a descriptive paragraph.

* **Empty** : either the title or the description is missing
* **+1** : both the title and the description are present
* **+1** : the title has more than three words

##### 2.b) Taxonomic coverage

Ideally, the taxonomic coverage would be directly extracted from the data if available (occurrence datasets, checklists and sampling events). Perhaps the lowest taxon covering the dataset in each kingdom?
Right now, the way this part of the metadata is filled varies a lot between datasets. Sometimes nothing is provided, sometimes, every single species name available in the dataset is provided.

* **+0** : no taxonomic coverage
* **+1** : at least one taxon name provided

#### 3) Why?

Currently, there is no clearly defined category to answer the question "why these data were gathered?".
So far, I can see three existing possibilities:
* a paragraph in the Basic Metadata "description" category
* a paragraph in the Project Data category
* the "purpose" paragraph in the Additional metadata category (although it might have to be made more visible).

Right now I chose the following:
* **Empty** : there no purpose paragraph
* **good** : there is a purpose paragraph

Perhaps, the scoring system should take into account the "Project Data" if the "purpose" paragraph is absent.

#### 4) When? - Temporal coverage

This category could also be inferred from the data content.

This category should be mandatory for occurrence and sampling events. However, checklists and metadata datasets might not have any temporal coverage. It would really depend on the scope of the datasets so a scoring system wouldn't apply here.

So for occurrence and sampling-event datasets:
* **Empty** : missing time coverage
* **good** : at least one date is provided

#### 5) Where? - Geographic Coverage

As for the temporal coverage, this category could be partly inferred from the data content and could not be made mandatory for checklist and metadata datasets.

The format currently allows to create a bounding box to display the geographic coverage. In addition to that, a geographic description field is also available. There is no guideline available on the type of content for this field: should it contain locality names? Topological and environmental information? Both types of information would be valuable.

* **Empty** : no geographic coverage is provided
* **ok** : a bounding box or a description is provided
* **good** : both a bounding box and a description are provided

#### 6) How? - Method

The current schema supports several categories: sampling, study extent, quality control and method step.
The first field, "sampling", can be extracted from the data content (provided that the publisher filled a "sampling protocol" field). The fields "study extent" and "quality control" are extremely relevant as they give the dataset a broader context. For example, writing "no quality control was applied", is very valuable.
Therefore, I propose the following scoring system:
* **Empty** : no method section is provided (empty method section)
* **ok** : some content is provided in the method section
* **good** : one paragraph is provided for each of the following category: sampling, study extent, quality control

## References

* [GBIF Data quality requirements](https://www.gbif.org/data-quality-requirements)
* [GEOlabel](http://www.geolabel.info)
* Mark D. Wilkinson, Susanna-Assunta Sansone, Erik Schultes, Peter Doorn, Luiz Olavo Bonino Da Silva Santos, & Michel Dumontier. (2018). *A design framework and exemplar metrics for FAIRness.* Scientific Data, 5, 180118. [see website](http://fairmetrics.org)
* Recknagel, F., & Michener, William K. (2018). *Ecological informatics, data management and knowledge discovery* (3.rd ed.). Cham: Springer.
* Li, B. (2014). *Sustainable Value and Generativity in the Ecological Metadata Language (EML) Platform: Toward New Knowledge and Investigations.* System Sciences (HICSS), 2014 47th Hawaii International Conference on, 3533-3542.