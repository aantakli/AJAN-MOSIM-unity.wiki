![](https://github.com/aantakli/AJAN-MOSIM-unity/blob/main/images/MMISceneObject-RDF.png)

This component can be used to attach additional RDF information to an MSceneObject for AJAN based behavior execution. This RDF information is read by the **[MOSIM Get Scene](https://github.com/aantakli/AJAN-service/wiki/MOSIM-Plugin)** Node when an AJAN agent is executed and stored in the respective agent knowledge as described in the [**MSceneObject RDF**](https://github.com/aantakli/AJAN-service/wiki/MSceneObject-RDF) chapter. In addition to RDF parameters, a SPARQL-BT can also be assigned to an MSceneObject, so that if the AJAN Agent is to interact with this MSceneObject, it can use this SPARQL-BT for this purpose. The SPARQL-BT to be used can be created with the AJAN-editor and then exported.

This component requires the following information, each of which is optional:

**Select A Breakdown:** This button opens a dialog to select a SPARQL-BT to be attached to this MSceneObject. IMPORTANT: The SPARQL-BT to be used must be exported with the AJAN-editor.

**Property:** The Property field (which represents a RDF predicate) can be used to define a string that represents a property of an MSceneObject. The said string is translated at the end as URL or prefixed with `http://www.dfki.de/mosim-ns#`. Example: Property = `angle`; URL = `http://www.dfki.de/mosim-ns#angle`.

**Value:** The Value field (which represents a RDF literal) can be used to specify the value of a previously defined property. This is represented as a string in the RDF record.

**Add RDF Property:** The Add RDF Property button translates a **Property-Value** pair as an RDF triple and adds it to this component. As mentioned, a Property represents an RDF Predicate and the Value represents an RDF Literal. To create an RDF triple the subject is `http://www.dfki.de/mosim-ns#This` which is replaced by the Get Scene Node with the URL of this MScneObject.

**Clear Properties:** The Clear Properties button removes all the properties added to these components.

MSceneObject example with added SPARQL-BT and Properties is shown below:

#### MSceneObject resource example stored in the Agent Knowledge

```rdf
@prefix mosim: <http://www.ajan.de/mosim-ns#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:abce # MSceneObject Instance URI
	rdf:type mosim:MSceneObject ;
	mosim:id "12" ;
	rdfs:label "Wrench" ;
	mosim:object "asfninlnbafubbu324lbljnfoipn8824eo1oiri801..." ;
	rdf:type <http://www.dfki.de/mosim-ns#Tool> ;
	mosim:initialLocation <tcp://localhost:9009/14> ;
	mosim:finalLocation <tcp://localhost:9009/15> ;
	mosim:hasChild <tcp://localhost:9009/13> ;
	mosim:transfrom [
		rdf:type mosim:MTransform ;
		mosim:id "1" ;
		mosim:object "asfafasffe4bl33333jnfoipn8824eo1oiri8035351..." ] ;
	mosim:constraint [
		rdf:type mosim:MConstraint ;
		mosim:id "1" ;
		mosim:object "lllll2342e4bl33333jnfoip556454577jfgh446hj4..." ] ;
	# --------------------------------------------------------
	# Additional RDF based on RDF MSceneObject.Property["RDF"] 
	# --------------------------------------------------------
	mosim:angle "60" ;
	mosim:repetitions "5" ;
	bt:behavior <http://localhost:8090/rdf4j/repositories/behaviors#BT_78195248-6206-4669-9611-5532da39a055> .

# ---------------------------------------------------------------------------------------------
# Behavior Definition based on the file C:Users/Andre_Antakli/Downloads/TurnBehavior_bt (4).ttl
# ---------------------------------------------------------------------------------------------

<http://localhost:8090/rdf4j/repositories/behaviors#BT_78195248-6206-4669-9611-5532da39a055> rdf:type bt:Root ;
	# additional information ...

```

