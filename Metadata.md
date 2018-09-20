# Metadata

Over all the quality of the metadata is highly variable and depends on the type of a given dataset.
However, a number of metadata fields are mandatory (see for example the [metadata requirements for occurrence datasets](https://www.gbif.org/data-quality-requirements-occurrences)).
In the next few paragraphs, we will focus mostly on the detail of the "description" field.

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
Perhaps, some tools could help generating reliable metadata from the data content.

### Guidelines and metrics

Publishers do not always have the time or resource to provide rich and complete metadata. That is why we need to provide them with guidelines and quality metrics. Here are the proposed quality requirements (subject to change). For each of these categories, I suggest a labelling/scoring system as well.

The visual representation of this scoring system can be found [for BID datasets](https://github.com/gbif/data-products/blob/master/metadata/baseline_metrics_metadata_BID_datasets.ipynb) and [for a more random sample of datasets](https://github.com/gbif/data-products/blob/master/metadata/baseline_metrics_metadata_all_dataset_NO_plazi_geotag_pangea.ipynb) in this repository.

#### 1) Who? - Contact information

Who can answer questions about this datasets? Who can modify this dataset?
Contact(s) are already in the [data quality requirements](https://www.gbif.org/data-quality-requirements-occurrences#emlContact).

We suggest that at least one contact with a valide email address be in the metadata:
* **Incomplete** : no administrative nor technical contact
* **ok** : administrative or technical contact
* **good** : administrative or technical contact with email

#### 2) What?
##### 2.a) Title and Description

The title must be both concise and explanatory, completed by a descriptive paragraph.

* **Incomplete** : title or description missing
* **ok** : title and description present
* **good** : description present and title has more than three words

##### 2.b) Taxonomic coverage

Ideally, the taxonomic coverage would be directly extracted from the data if available (occurrence datasets, checklists and sampling events). Perhaps the lowest taxon covering the dataset in each kingdom?
Right now, the way this part of the metadata is filled varies a lot between datasets. Sometimes nothing is provided, sometimes, every single species name available in the dataset is provided.

* **Incomplete** : no taxonomic coverage
* **good** : at least one taxon name provided

#### 3) Why?

Currently, there is no clearly defined category to answer the question "why these data were gathered?".
So far, I can see three existing possibilities:
* a paragraph in the Basic Metadata "description" category
* a paragraph in the Project Data category
* the "purpose" paragraph in the Additional metadata category (although it might have to be made more visible).

Right now I chose the following:
* **Incomplete** : no purpose paragraph
* **good** : purpose paragraph

#### 4) When? - Temporal coverage

This category could also be inferred from the data content.

This category should be mandatory for occurrence and sampling events. However, checklists and metadata datasets might not have any temporal coverage. It would really depend on the scope of the datasets so a scoring system wouldn't apply here.

So for occurrence and sampling-event datasets:
* **Incomplete** : no time coverage
* **good** : one date

#### 5) Where? - Geographic Coverage

As for the temporal coverage, this category could be partly inferred from the data content and could not be made mandatory for checklist and metadata datasets.

The format currently allows to create a bounding box to display the geographic coverage. In addition to that, a geographic description field is also available. There is no guideline available on the type of content for this field: should it contain locality names? Topological and environmental information? Both types of information would be valuable.

* **Incomplete** : no geographic coverage
* **ok** : bounding box or description
* **good** : bounding box and description

#### 6) How? - Method

The current schema supports several categories: sampling, study extent, quality control and method step.
The first field, "sampling", can be extracted from the data content (provided that the publisher filled a "sampling protocol" field). The fields "study extent" and "quality control" are extremely relevant as they give the dataset a broader context. For example, writing "no quality control was applied", is very valuable.
Therefore, I propose the following scoring system:
* **Incomplete** : no method section
* **ok** : some method
* **good** : one paragraph for each category: sampling, study extent, quality control

## References

* [GBIF Data quality requirements](https://www.gbif.org/data-quality-requirements)
* [GEOlabel](http://www.geolabel.info)
* Mark D. Wilkinson, Susanna-Assunta Sansone, Erik Schultes, Peter Doorn, Luiz Olavo Bonino Da Silva Santos, & Michel Dumontier. (2018). *A design framework and exemplar metrics for FAIRness.* Scientific Data, 5, 180118. [see website](http://fairmetrics.org)
* Recknagel, F., & Michener, William K. (2018). *Ecological informatics, data management and knowledge discovery* (3.rd ed.). Cham: Springer.
* Li, B. (2014). *Sustainable Value and Generativity in the Ecological Metadata Language (EML) Platform: Toward New Knowledge and Investigations.* System Sciences (HICSS), 2014 47th Hawaii International Conference on, 3533-3542.