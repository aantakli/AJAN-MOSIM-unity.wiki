![](https://github.com/aantakli/AJAN-MOSIM-unity/blob/main/images/Sync-AJAN.png)

To simplify the creation of a SPARQL-BT for MOSIM this component can be used. This component synchronizes all MSceneObjects contained in the Unity scene with an AJAN repository. So that said data can be read and synchronized with a repository, the following information is required from this script:

**MMISettings:** MMISettings is needed to read out the said information.

**Repository:** The address of the RDF Triplestore repository to be used is defined in this field. By default, the following URL is used by AJAN-editor: `http://localhost:8090/rdf4j/repositories/dummy_knowledge`

This gives you the possibility to select a MSceneObject needed for the execution of a MMU directly in the UI without knowing the ID of the MSceneObject via a dropdown menu (see red frame in the following picture).

![](https://github.com/aantakli/AJAN-MOSIM-unity/blob/main/images/MSceneObjects-Dropdown.png)

By default, the **dummy_knowledge** repository is used in AJAN. To customize the UI in AJAN-editor to display said data as a dropdown, we refer to the [SPARQL dropdown](https://github.com/aantakli/AJAN-editor/wiki/Templates) section. To read the data for the dropdown the following SPARQL 1.1 SELECT query is used. To create a dropdown using a SELECT query, the SELECT variables `?label`, `?dataValue` and `?dataType` are required. ?label is the name that is displayed in the dropdown and ?dataValue is the value that is inserted into the target query by the dropdown:

```rdf
PREFIX mosim: <http://www.dfki.de/mosim-ns#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?label ?dataValue ?dataType
WHERE {
	?target rdf:type mosim:MSceneObject .
        ?target rdfs:label ?label .
        ?target rdfs:label ?dataValue .
	VALUES ?dataType { "http://www.w3.org/2001/XMLSchema#string" }
}

```
