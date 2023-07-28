# Reconciling taxonomic names in OpenRefine via Global Names
_Version 0.1_ | 2023-06-26

Reconciliation endpoint: https://verifier.globalnames.org/api/v1/reconcile

Link to this documentation: [Reconciling taxonomic names in OpenRefine ](https://docs.google.com/document/d/1IIXT6fqecJg84OywTQrFBK0K-XYqA4XdjfH3UvQIbyQ/edit?usp=sharing)

## Existing OpenRefine Documentation
* [OpenRefine user manual](https://openrefine.org/docs)
* GBIF documentation about loading data and basic OpenRefine functionality (faceting, editing, etc.): [Use of OpenRefine](https://docs.gbif.org/course-data-mobilization/course-docs/OpenRefine-Exercise3c-EN.pdf)

## Taxonomic Reconciliation Instructions
This documentation starts at the step where you have already created an OpenRefine project and have a column of scientific names (e.g., “Verbatim Name” below). If needed, see the documentation linked above to get started with installing OpenRefine and creating a project.

[img]

You want to avoid writing over your original data, so you need to create a new column with a copy of the existing names. Use the drop-down arrow at the column with species names to access the `menu > Edit column > Add column based on this column …`

[img]

Give the new column a name, keep GREL as the Language (the default), and leave `‘value’` in the Expression field (the default). A preview of the result will be shown below the Expression box, in the right column. Click `‘OK’`.

[img]

Once the new column is created, you can start reconciling. Access the `menu > Reconcile > Start reconciling … `

[img]

Click on `‘Add standard service …’`, paste in the URL to the Global Names Verifier reconciliation service (https://verifier.globalnames.org/api/v1/reconcile), and click `‘Add service’`. 

[img]

You can leave all the settings in the default for now (as below), but more features are coming soon. `‘Auto-match candidates with high confidence’` should be selected, and you can choose to limit the number of possible matches. Click `‘Start reconciling …’`. 

[img]

You will see the reconciliation tool make progress. Depending on how many records you have, this may take some time. It took way less than one minute to reconcile 459 rows.

[img]

After the reconciliation process is complete, high-quality match candidates have automatically matched. In the example below, 439 of 459 rows have matched automatically. Reviewing all matches is recommended. You can undo a match by clicking on `‘Choose new match’` for any of the results. 

[img]

Cases where there are manual match options (multiple names and/or lower-confidence scores) will show up in the Facet/Filter reconciliation judgment `‘none’`. Click on `‘none’` to show only the scientific names that need to be matched manually. 

[img]

If you hover your cursor over a potential match, you will see information about the verification source and the match. To select a match, click on the check mark. If you have the same scientific name in multiple rows of your dataset, clicking the double check will make the match for all rows with the same name.

There may be a few cases where your data was not reconciled, and these will be judged as ‘(unreconciled)’. Click `‘(unreconciled)’` to isolate your view to those rows. NOTE: If you leave these unreconciled values in the column, they will be exported as though they were reconciled values. You do not want this! 

[img]

To remove the unreconciled values, access the `menu > Edit cells > Common transforms > To null`. This will convert the values to nulls, or blanks.

[img]

You can now export the dataset as a spreadsheet in the format of your choice under the ‘Export’ menu at the top right of the OpenRefine window. 

-end- 
