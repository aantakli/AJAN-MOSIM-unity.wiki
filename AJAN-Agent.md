In order to control a MOSIM avatar via an AJAN agent, the following scripts or components are required:

* [AJANAgent.cs](https://github.com/aantakli/AJAN-MOSIM-unity/blob/main/AJANAgent.cs) 
* [AJANAgentEditor.cs](https://github.com/aantakli/AJAN-MOSIM-unity/blob/main/AJANAgentEditor.cs)

How this component is represented in Unity is shown below:

![](https://github.com/aantakli/AJAN-MOSIM-unity/blob/main/images/AJAN-Agent.png)

**MMISettings:** In order for the individual AJAN agent to receive information about the **CoSimulator**, **Scene Access**, **Register Service** as well as the **Skeleton Access**, the Unity Component must be given the MMISettings. 

**AJANServer:** Since AJAN itself is a service, this field must be used to specify the host address of AJAN. If AJAN is run locally, it is accordingly 127.0.0.1. The specification of "localhost" is not permitted in this case.

**AJANPort:** AJANPort again specifies the port used by AJAN for Thrift requests. By default, this is **8081**.

**AgentCLPort:** By default, an agent uses three ports in MOSIM to receive events from the **CoSimulator**. Accordingly, a start port must be specified for each agent. AJAN itself takes this and creates three ports. If the AgentCLPort starts with e.g. 8083, 8083, 8084 and 8085 are blocked by AJAN for communication with the CoSimulator.