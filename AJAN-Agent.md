In order to control a MOSIM avatar via an AJAN agent, the following scripts or components are required:

* [AJANAgent.cs](https://github.com/aantakli/AJAN-MOSIM-unity/blob/main/AJANAgent.cs) 
* [AJANAgentEditor.cs](https://github.com/aantakli/AJAN-MOSIM-unity/blob/main/AJANAgentEditor.cs)

How this component is represented in Unity is shown below:

![](https://github.com/aantakli/AJAN-MOSIM-unity/blob/main/images/AJAN-Agent.png)

**MMISettings:** In order for the individual AJAN agent to receive information about the **CoSimulator**, **Scene Access**, **Register Service** as well as the **Skeleton Access**, the Unity Component must be given the MMISettings. 

**AJANServer:** Since AJAN itself is a service, this field must be used to specify the host address of AJAN. If AJAN is run locally, it is accordingly 127.0.0.1. The specification of "localhost" is not permitted in this case.

**AJANPort:** AJANPort again specifies the port used by AJAN for Thrift requests. By default, this is **8081**.

**AgentCLPort:** By default, an agent uses three ports in MOSIM to receive events from the **CoSimulator**. Accordingly, a start port must be specified for each agent. AJAN itself takes this and creates three ports. If the AgentCLPort starts with e.g. 8083, 8083, 8084 and 8085 are blocked by AJAN for communication with the CoSimulator.

**Repository:** The AJAN service needs the URL of the RDF triplestore to be used in which agent templates are stored in order to create an agent. The name of this repository is "Agents" by default. The URL for a locally running AJAN system would be: "http://localhost:8090/rdf4j/repositories/agents".

**Report:** The Report field is required if debug information of the individual agent is to be displayed in the [**AJAN-editor**](https://github.com/aantakli/AJAN-editor). However, the AJAN-editor and the [reportService.js](https://github.com/aantakli/AJAN-editor/blob/master/reportService.js) belonging to the editor must be running for this. This debug information can be viewed in the AJAN-editor as shown below:

![](https://github.com/aantakli/AJAN-MOSIM-unity/blob/main/images/Agent-Instance.png)

**Docker:** If AJAN is run via Docker, this parameter must be selected so that the appropriate host addresses (in case of locally used addresses) are adapted for Docker.

**AgentTemplate:** If the AJAN-service is executed with its RDF Triplestore, the "Get Available Agent Templates" button can be used to read out all available agent templates (see chapter [Agent Template](https://github.com/aantakli/AJAN-service/wiki/AJAN-Agent-Template)) or types and select them via the **AgentTemplate** dropdown menu.

**Capability:** The capability to be specified is agent template specific and only possible after successfully selecting an agent template. Here, the capability must be specified with which the general or desired behavior of the agent is to be executed. The capability to be used can be found out in the AJAN-editor as shown below. The Execute Capability is implemented accordingly by the Execute Endpoint.

![Capability name of AJAN Endpoint](https://github.com/aantakli/AJAN-MOSIM-unity/blob/main/images/Agent-Capability.png)

**TaskList Editor:** If the AJAN agent is to query the HLTE for task lists in order to be able to process them, this is the case with the MOSIMAgent, for example, this check mark must be set. Accordingly, however, the appropriate HLTE component must be available in the scene graph.