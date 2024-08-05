# Reconciling taxonomic names in OpenRefine via Global Names
_Version 0.2_ | 2023-09-01

Contributors: @amandawhitmire, @dimus

Reconciliation endpoint: https://verifier.globalnames.org/api/v1/reconcile

Video tutorial: http://opendata.globalnames.org/video/gnverifier-openrefine.mp4

CSV file from the video tutorial 
[paleo-names-for-demo-20231102.csv](https://github.com/gnames/gnverifier/files/15262368/paleo-names-for-demo-20231102.csv). You can use this file to follow along.

Project file from the video tutorial (use `Import Project` in OpenRefine)
[paleo-names-for-demo-20231102-csv.openrefine.tar.gz](https://github.com/gnames/gnverifier/files/14487913/paleo-names-for-demo-20231102-csv.openrefine.tar.gz)

## Existing OpenRefine Documentation
* [OpenRefine user manual](https://openrefine.org/docs)
* OpenRefine documentation on [reconciliation](https://openrefine.org/docs/manual/reconciling)
* [OpenRefine Reconciliation Service](https://www.w3.org/community/reports/reconciliation/CG-FINAL-specs-0.2-20230410/)
* [OpenRefine Services Registry](https://reconciliation-api.github.io/testbench/#/)
* GBIF documentation about loading data and basic OpenRefine functionality (faceting, editing, etc.): [Use of OpenRefine](https://docs.gbif.org/course-data-mobilization/course-docs/OpenRefine-Exercise3c-EN.pdf)

## Taxonomic Reconciliation Instructions

### Initial steps

This documentation starts at the step where you have already created an OpenRefine project and have a column of scientific names (e.g., “Verbatim Name” below). If needed, see the documentation linked above to get started with installing OpenRefine and creating a project. Note that `scientific names` with authorship (for example **_Icteranthidium ferrugineum_ (Fabricius, 1787)** vs **_Icteranthidium ferrugineum_**) usually provide more precise reconciliation when using GlobalNames endpoint.


![OR_GNV_11 26 38](https://github.com/gnames/gnverifier/assets/9805391/a1341603-5079-481d-b4ec-ddc3022eb9eb)

### Creating a separate `reconciliation` column

You want to avoid writing over your original data, so you need to create a new column with a copy of the existing names. Use the drop-down arrow at the column with species names to access the `menu > Edit column > Add column based on this column …`

![OR_GNV_11 26 50](https://github.com/gnames/gnverifier/assets/9805391/f5df1e5e-b638-45f1-aea5-24740a8125ec)

Give the new column a name, keep GREL as the Language (the default), and leave `‘value’` in the Expression field (the default). A preview of the result will be shown below the Expression box, in the right column. Click `‘OK’`.

![OR_GNV_11 27 14](https://github.com/gnames/gnverifier/assets/9805391/ea7d6ca5-5b20-46bb-b1bf-a59580f84633)

### Preparing reconciliation

Once the new column is created, you can start reconciling. Access the `menu > Reconcile > Start reconciling … `

![OR_GNV_11 27 47](https://github.com/gnames/gnverifier/assets/9805391/e5141216-bbdf-4d68-99e7-9331879ff86e)

Click on `‘Add standard service …’`, paste in the URL to the Global Names Verifier reconciliation service (https://verifier.globalnames.org/api/v1/reconcile), and click `‘Add service’`. 

![OR_GNV_11 31 03](https://github.com/gnames/gnverifier/assets/9805391/dab1c673-2575-4f3c-a2af-830fab6075ff)

You can leave all the settings in the default for now (additional filtering features are described in the next section). `‘Auto-match candidates with high confidence’` should be selected, and you can choose to limit the number of possible matches. Click `‘Start reconciling …’`. 

![OR_GNV_11 31 52](https://github.com/gnames/gnverifier/assets/9805391/831f28f0-8057-4a4a-84d8-4bb5005b0956)

### Filters to remove false positive matches

Optionally you can use `higher_taxon` and `data_source_ids` settings to restrict matches to names whose classification contains a desired
higher taxon name, or names from particular [data-sources](https://verifier.globalnames.org/data_sources). To make it work add
columns to your data where every entry contains desired settings.

![image](https://github.com/gnames/gnverifier/assets/12124/b56c7931-8599-4226-b82e-2368b95ba53f)
![image](https://github.com/gnames/gnverifier/assets/12124/baae88e0-b38b-4d31-a1cf-eacfae0f8fd5)
![image](https://github.com/gnames/gnverifier/assets/12124/ab3b7d8a-81d0-4b24-aa15-3f10dcffb324)


When columns are created add filters at the reconciliation settings window

![image](https://github.com/gnames/gnverifier/assets/12124/a211cd20-fc8a-411f-bd9c-f8fcfd788de3)


### Start reconciliation

![OR_GNV_11 32 00](https://github.com/gnames/gnverifier/assets/9805391/586fc5c4-c954-4fde-bfad-5fe08d8535fa)

You will see the reconciliation tool make progress. Depending on how many records you have, this may take some time. It took way less than one minute to reconcile 459 rows.

### Processing reconciliation results

After the reconciliation process is complete, high-quality match candidates have automatically matched. In the example below, 439 of 459 rows have matched automatically. Reviewing all matches is recommended. You can undo a match by clicking on `‘Choose new match’` for any of the results. 

![OR_GNV_11 32 32 crop](https://github.com/gnames/gnverifier/assets/9805391/9320f343-917b-4746-8761-5bb5580dc1ab)

Cases where there are manual match options (multiple names and/or lower-confidence scores) will show up in the Facet/Filter reconciliation judgment `‘none’`. Click on `‘none’` to show only the scientific names that need to be matched manually. 

![OR_GNV_11 33 01](https://github.com/gnames/gnverifier/assets/9805391/18f70870-650b-4098-aa98-d9662769ff74)

If you hover your cursor over a potential match, you will see information about the verification source and the match. To select a match, click on the check mark. If you have the same scientific name in multiple rows of your dataset, clicking the double check will make the match for all rows with the same name.

There may be a few cases where your data was not reconciled, and these will be judged as ‘(unreconciled)’. Click `‘(unreconciled)’` to isolate your view to those rows. NOTE: If you leave these unreconciled values in the column, they will be exported as though they were reconciled values. You do not want this! 

![OR_GNV_11 44 05](https://github.com/gnames/gnverifier/assets/9805391/2e117cda-f372-4c53-ae3e-7e5f45acc587)

To remove the unreconciled values, access the `menu > Edit cells > Common transforms > To null`. This will convert the values to nulls, or blanks.

![OR_GNV_11 44 23](https://github.com/gnames/gnverifier/assets/9805391/a7f041f2-62bd-491d-9bf7-7e3c55280fd5)

You can now export the dataset as a spreadsheet in the format of your choice under the ‘Export’ menu at the top right of the OpenRefine window. 

### `Best candidate's score` filter

It is very beneficial to understand the `Best Candidate's Score` filter that should appear on the left when reconciliation finishes.
Its graph shows the matching score distribution. Best score to the right, worst score to the left. The score would be clustered into seven groups (`canonical form` here means a name without authorship) :

1. Canonical form of a name matched exactly, authorship matched well, data came from sources that are known to have some curation (these names normally match automatically).
2. Canonical form of a name matched exactly, authorship matched well, but the source is of an unknown quality.
3. Canonical form matched, but not authorship.
4. Canonical form matched imperfectly (fuzzy matching).
5. Canonical form only matched at the level of species (for infraspecies).
6. Canonical form matched at the level of species imperfectly (fuzzy matching).
7. Canonical form matched only at the level of genus.

Sliders on the graph allow to isolate a particular group of results by score, do manual reconciliation or assign a bulk decision to the whole group (discard it or set it as matched).

![Score Graph ORefine](https://github.com/gnames/gnverifier/assets/12124/e6319bab-c3f5-4a42-9fd9-6926884a0e75)

### Add more data for reconciled names

It is possible to get additional information for matched results. Add new columns from the column of resolved results:

![image](https://github.com/gnames/gnverifier/assets/12124/5832c7e1-2327-4009-86e9-80d21633773b)

Select additional data from the list of available properties.

![image](https://github.com/gnames/gnverifier/assets/12124/109c1237-cf01-4651-ace4-42ee863b7d49)


## Processing names using `gnparser` for Wikidata reconciliation

Wikidata endpoint: `https://wikidata.reconci.link/en/api`

In case if reconciliation via Wikidata endpoint is desirable, we have to use a canonical form of a name (without authorship).
When such a scientific name contains authorship, it is possible to transform such names using `gnparser` API.
The `gnparser` understands inner structure of scientific names and separates their components into separate fields.

First create a new column using `Add column by fetching URL...`

![image](https://github.com/gnames/gnverifier/assets/12124/160bbc77-27fd-454b-9470-f8e5fedc008d)

Change expression to the following line: `"https://parser.globalnames.org/api/v1/" + escape(value, "url")`.
Also change `Throttle delay` from `500` to `5`.

![image](https://github.com/gnames/gnverifier/assets/12124/91a51713-6aa6-441b-a655-a3da11e66266)

At the end of the column creation, it will be filled with JSON-encoded data that looks like this:

```json
[{"parsed":true,"quality":2,"qualityWarnings":[{"quality":2,"warning":"Ex authors are not required (ICZN only)"}],"verbatim":"Bulimus canarius Philippi, in Pfeiffer, 1867","normalized":"Bulimus canarius Philippi ex Pfeiffer 1867","canonical":{"stemmed":"Bulimus canar","simple":"Bulimus canarius","full":"Bulimus canarius"},"cardinality":2,"authorship":{"verbatim":"Philippi, in Pfeiffer, 1867","normalized":"Philippi ex Pfeiffer 1867","year":"1867","authors":["Philippi","Pfeiffer"]},"id":"eb69fa41-52ca-5d6b-9d16-d76d97a6dddc","parserVersion":"v1.7.4"}]
```
Now we need to extract `canonical form` from the parsed JSON-encoded data. Use "Edit cells->Transform" menu.

![image](https://github.com/gnames/gnverifier/assets/12124/982c9820-8fc8-43c2-af28-b72122773577)

In the Expression field put `parseJson(value)[0]["canonical"]["simple"]`

![image](https://github.com/gnames/gnverifier/assets/12124/6bbe950d-17f8-4d37-997f-99a7690017f0)

This new column will now have canonical form of names and can be used for reconciliation via Wikidata.

![image](https://github.com/gnames/gnverifier/assets/12124/dd7c70f1-673a-45c3-8317-384058ec3f60)
