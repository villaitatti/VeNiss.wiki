###  Thu 17 Nov 2022
In order to show the full path for every archival unit, we opted for the following query.

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
SELECT DISTINCT ?subject (CONCAT(?path, ", ", ?subject_label) AS ?full_path) WHERE {
  BIND(<https://archipelago.itatti.harvard.edu/resource/archival_entity/be671488-393e-4a73-a1fc-061a172694ee> AS ?subject)
  ?subject rdfs:label ?subject_label.
  {
    SELECT ?subject (GROUP_CONCAT(DISTINCT ?parent_label; SEPARATOR = ", ") AS ?path) WHERE {
      {
        SELECT ?subject ?subject_label ?parent_label ?depth WHERE {
          ?subject (crm:P46i_forms_part_of+) ?node;
            rdfs:label ?subject_label.
          ?node rdfs:label ?parent_label.
          {
            {
              SELECT ?node ?label (COUNT(?parent) AS ?depth) WHERE {
                ?node crm:P71i_is_listed_in <http://www.researchspace.org/resource/vocab/archives>;
                  rdfs:label ?label;
                  (crm:P46i_forms_part_of+) ?parent.
              }
              GROUP BY ?node ?label
            }
            UNION
            {
              SELECT ?node ?label ?depth WHERE {
                ?node crm:P71i_is_listed_in <http://www.researchspace.org/resource/vocab/archives>;
                  rdfs:label ?label.
                BIND(0  AS ?depth)
                MINUS { ?node crm:P46i_forms_part_of ?parent. }
              }
            }
          }
        }
        ORDER BY (?depth)
      }
    }
    GROUP BY ?subject ?subject_label
  }
}
```
We still need to show this when selecting the right archival unit from the frame.

### Fri 18 Nov 2022
I tried to add a custom parameter `query-item-label="arconto:has_full_path"` to fire a new query and show the result as the label when an element is selected in the **semantic-form-tree-picker-input**. It does not create the element.

Now I'm trying to change the label to be visualized from the system UI and force the normal label behavior in the **authority manager**.

This is working! But the triple `?item aconto:has_full_path ?path` needs to be added before doing the query.

Now we need to complete the following steps: 
* Add acronym to archives 
* Change the visualization style
* Save the full path when creating the archival unit

