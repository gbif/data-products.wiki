In case a dataset seems to be stuck in "NOT_MODIFIED" mode please consider clearing it out of the queue and re-crawling using this cli command:

#prodcrawler1-vh ~/util#

`./crawl-cleanup --clean --recrawl the_dataset_UUID`

This will even work on BIOCASE_XML_ARCHIVE type datasets.
