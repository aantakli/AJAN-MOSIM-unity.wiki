![](https://github.com/aantakli/AJAN-MOSIM-unity/blob/main/images/MMISceneObject-RDF.png)

This component can be used to attach additional RDF information to an MSceneObject for AJAN based behavior execution. This RDF information is read by the **[MOSIM Get Scene](https://github.com/aantakli/AJAN-service/wiki/MOSIM-Plugin)** Node when an AJAN agent is executed and stored in the respective agent knowledge as described in the [**MSceneObject RDF**](https://github.com/aantakli/AJAN-service/wiki/MSceneObject-RDF) chapter.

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

