# Katana Slice Manager
## What is Katana
Katana is a slice manager component developed for the 5GENESIS project
## Architecture
![SliceManager](uploads/74a49a7e0bc247076527d42a6f84568f/SliceManager.png)

Through the North Bound Interface (NBI), the Slice Manager interacts with a coordination layer. It receives the Network Slice Template (NST) for creating network slices and provides the API for managing and monitoring them. Through the South Bound Interface (SBI), it talks to the components of the Management and Orchestration Layer (MANO), namely the NFV Orchestrator (NFVO), the Element Management System (EMS) and the WAN Infrastructure Management (WIM), in order to manage the functions in the network. 

An example of the workflow for the instantiation and the configuration of a network slice is the following: 

The network operator requests the creation of a new slice using Slice Manager’s NBI, selecting a particular slice profile, in order to deploy his Communication Service (i.e. comprising of a number of NS plus, not mandatory, a 5G NC system). 

* The NST is created and parsed by the Slice Manager. 
* Slice Manager runs the Placement process to determine where to instantiate each Network Service and creates the Network Graph for the slice. 
* Following the placement decisions, the Slice Manager communicates with the VIM, WIM and EMS in order to provision resources (Sub-Network Slices). 
* VIM creates a new tenant for the slice. 
* WIM creates virtual links or/and flows on SDN switches with specific resource-QoS requirements, as declared in the NST, in order to activate appropriate traffic steering. 
* EMS provides the required resources and configurations (e.g. associate traffic or user ids to APNs, spectrum frequency allocation, bandwidth, etc.). 
* Slice Manager communicates with the NFVO in order to make the deployment and instantiation of the Network Services included in the Communication Service. 
* Slice Manager returns a slice id to the operator, for further management and monitoring purposes. 

The network slice is defined using the NST, a descriptor where the network slice characteristics are described, such as the list of NFV components (Network Services) that need to be instantiated, WAN configuration, QoS, monitoring level, Life-Cycle stages, etc. The NST must be written in a human/machine readable language, such as TOSCA or YAML. Based on the on-boarded NST, Slice Manager has to make the mapping between the available data plane resources and the described slice requirements. This is where Machine Learning can play a significant role on the Slice Manager. On this stage, Slice Manager must make calculations and take important decisions about the placement of each Network Service, based on numerous parameters, such as slice requirements, available resources, geographic location, duration of the slice, network policies, network congestion prediction, mobility patterns, user profiles, etc
## Sequence Diagram
[Katana-Seq_Diagram](uploads/6a31a43615913a7497c206b29a84c71e/Katana-Seq_Diagram)
