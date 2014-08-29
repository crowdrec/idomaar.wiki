# Interaction protocol for managing the virtual machine computing the recommendations

The reference framework supports different approaches for providing data for the recommendation process. Static approaches (shared folders) as well as dynamic ("stream-based") approaches will be supported.

The recommender process is started in a virtual machine (e.g., virtual box). Well-defined interfaces describe the provisioning of the datasets (used by the recommender server) and the exchange of log-data (used by the evaluator for calculating the recommendation service performance).

## Shared folders.
Shared folders are used for exchanging data and control commands. There are three different shared folders.
* The folder `MESSAGING_DIR` is used by the orchestrator for controlling the recommender service. The different stages of the evaluation process can be controlled, e.g. loading the components, starting the training data, etc.
* The folder `SHARED_DATA` contains the datasets (training, test).
* The folder `ALGO_DIR` contains the algorithms which should be evaluated.

## socket-based communication.
For simulating streams, data for the recommendation server can also be provided in a stream.
Supported methods are zeromq (http://zeromq.org/) and http.

## Mixtures
Since the transfer of huge dataset using sockets in inefficient, the initial (typically large) dataset can be provided by using shared folders.
In order to simulate incremental updates or requests, the socket-based communication can be used. This avoids polling-based interaction protocols.

# Communication interfaces
## Scope and Abbreviations
In this page we descripe the messages that can be sent by the orchestrator (ORC) to the computing environment (CPE) and vice versa in the different stages of the evaluation process.
## Messages
### CPE booting
*CPE => ORC:* The CPE notifies the ORC once the boot completes. The following message is send (e.g. stored in `cmd_out.msg`):

`READY`

### ORC shutdown
*ORC => CPE:* The ORC commands the CPE to shutdown

`STOP`

### Read input data
*ORC => CPE*: The ORC sends the data set to the CPE
`READ_INPUT dataInput_path1 dataInput_path2 ... dataInput_pathN`

`dataInput_pathX` is  the name of the filenames containing the data (entities and relations)

*CPE => ORC:* The CPE replies either with `OK` (success) or `KO` (unsuccessful).

`OK` (`KO`) 

### Train recommender algorithm
*ORC => CPE:* The ORC commands the CPE to train the recommendation algorithm

`TRAIN`

*CPE => ORC:* The CPE replies either with `OK` (success) or `KO` (unsuccessful).

`OK` (`KO`)

### Request for recommendation
*ORC => CPE:* The ORC requests recommendation for some entities
`RECOMMEND #RECOMLEN ENTITY1 ENTITY2 ENTITY3...`

*CPE -> ORC:* The CPE replies with a `OK` (or `KO`) followed (in the case of success) by with an array of messages, each one containing the recommendation output 

`OK RECOMM_OUTPUT_ENTITY1 RECOMM_OUTPUT_ENTITY2`
