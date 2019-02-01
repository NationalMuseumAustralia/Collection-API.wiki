During the ETL process, the input XML data passes through a [filtering step](https://github.com/NationalMuseumAustralia/Collection-API-ETL/blob/master/filter.xsl) implemented in the stylesheet `filter.xsl`, which removes certain records, or parts of records, according to the rules listed below. The `filter.xsl` step operates in two modes; an `internal` mode which generates the data for the `internal` API, and a `public` mode which generates the data for the `public` API. 

# API Status

The EMu object records include an **API Status** field which controls which records are published by the API.

This field may have various different values, but the EMu data export script only exports those records which have one of the following values: `Public`, `Public Restricted`, `Internal`, or `Removed`.

In the `public` mode, the `filter.xsl` step includes only records which have the status `Public`, `Public Restricted`, or `Removed`.