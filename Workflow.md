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
