# Transfer metadata from the DIAS catalog

Each DIAS maintains a catalog of the Level 1 and Level 2 CARD data sets available in the S3 store. Even with the use of standard catalog APIs (e.g. OpenSearch), the actual metadata served by the catalog may contain different, or differently named, attributes. Thus, in order to minimize portability issues, we implement a metadata transfer step, which makes metadata available in a single, consistent, database table __dias_catalogue__ across the various DIAS instances.

As is the case for the later parcel extraction stage, metadata transfers can be done in (1) burst mode, e.g. for a long time series of processed CARD data for a new area on interest or (2) in update mode, for newly generated CARD data set, e.g. on a daily basis. Since database transfers are not particularly demanding on compute resources, there is no need for parallelization and both modes can run on a single VM. "Burst mode" can be run interactively from the command line interface (terminal) or as a notebook, while "update mode" can run as a scheduled python task in cron.

## OpenSearch compliant catalogs (CREODIAS, MUNDI)

Both CREODIAS and MUNDI provide online catalogs that implement the [OpenSearch](https://github.com/dewitt/opensearch) standard. This is the same standard as implemented by the [Copernicus Open Access Hub](https://scihub.copernicus.eu/). In short, this standard ensures that the catalog can be queried via so-called REST requests, typically with standard request parameters to define the area of interest and search period, product type and some other parameters (e.g. platform, sensor, etc.). The response is usually in a well-known parseable format, such as JSON or XML. It is relatively straightforward to build graphical user interfaces (GUI) to capture the request parameters interactively and display the response results (e.g. [CREODIAS FINDER](https://finder.creodias.eu/), [MUNDI Web Services](https://mundiwebservices.com/geodata/)). More importantly, though, the OpenSearch standard allows to capture search results in scripts as well, so that catalog updates can be automatically processed.

The transfer of metadata consists of the following steps:
* Build up the OpenSearch query for the area of interest, the search start and end date and the product type;
* Fire off the query to the catalog server
* Check whether the response type is as expected (XML in our case) and if so
* Parse the relevant attributes from the XML response and reformat to __dias_catalogue__ compatible table fields (e.g. the gml geometry for the CARD image footprint needs to become a WKT polygon)
* Insert each record into the __dias_catalogue__ table (duplicate records will fail to insert)

Batch processing is then simply scheduled to run overnight for a fixed incremental period (e.g. yesterday to today).

## Database catalog (SOBLOO)

SOBLOO maintains a dedicated database for processed CARD data, on a project-by-project basis. While this is a second-best solution, it is relatively straightforward to use, as we only need to transfer records between databases. All metadata is stored in a single table __datas__, so all relevant CARD metadata records can be transferred, for the area of interest, with a single spatial query. 

The transfer is modified as follows:
* Determine the database connection details for the SOBLOO __datas__ table (provided with the SOBLOO account)
* Build a spatial query for the area of interest, the search start and end date
* Fire off the query to the SOBLOO database
* Parse the relevant attributes in the query response and reformat to __dias_catalogue__ compatible table fields
* (Note that the geometries in the __datas__ table have their lon, lat coordinates flipped. We use the postgis function __ST_FlipCoordinates()__ to correct this).
* Insert each record into the __dias_catalogue__ table (duplicate records will fail to insert)

## No catalog (ONDA)

ONDA has no catalog at all. You have to scrape together the metadata by listing the ENS store holdings, go through each metadata record, etc. Since ENS is not working properly either, this is a nightmare. Forget about ONDA.