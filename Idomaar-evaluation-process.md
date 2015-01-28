Idomaar allows evaluating recommendation tasks via a three-phase process: 
* [**data splitting**](#data-splitting)
* [**data streaming**](#data-streaming)
* [**result evaluation**](#result-evaluation)

# Data splitting
Data splitting creates the data required to run the experiment. An input dataset is processed by the [evaluator](Idomaar-architecture#the-evaluator) and split into two main sets: batch training data and on-line streaming data.

**Batch training data** is the set of entities and relations used to bootstrap the [computing environment](Idomaar-architecture#the-computing-environment). It basically consists of all the data available to the [computing environment](Idomaar-architecture#the-computing-environment) for the initial training of the recommendation algorithm.

**On-line streaming data** consists of a set of additional entities and relations, together with a list of recommendation requests to be tested. 
In fact, entities and relations can be provided later to the [computing environment](Idomaar-architecture#the-computing-environment) (as they become available, e.g., the injection of new items). 
Furthermore, a set of recommendation requests is created. Each request consists of the message to be sent to the [computing environment](Idomaar-architecture#the-computing-environment) (to request a recommendation) and the expected output (i.e., the groundtruth).

At the end of this phase, the [orchestrator](Idomaar-architecture#the-orchestrator) starts the computing enviroment and waits for its acknoledge (though the control channel, '_ready_' message) notifying that the enviroment has been set up.

# Data streaming
The data streaming consists of two main sequential tasks: [computing environment](Idomaar-architecture#the-computing-environment) bootstrapping and on-line evaluation.

![Data streaming - sequence diagram](https://raw.githubusercontent.com/crowdrec/idomaar/master/documentation/idomaar-sequence.png)

In the fist task - **computing environment bootstrapping** - the [orchestrator](Idomaar-architecture#the-orchestrator) notifies the [computing environment](Idomaar-architecture#the-computing-environment) (through the control channel, '_TRAIN_' message) that bootstrapping phase is starting. 
Therefore, the [orchestrator](Idomaar-architecture#the-orchestrator) reads the batch training data and sends it to the [computing environment](Idomaar-architecture#the-computing-environment) (through the data streaming channel, Kafka '_data_' topic). 
The [computing environment](Idomaar-architecture#the-computing-environment) notifies the [orchestrator](Idomaar-architecture#the-orchestrator) ('_OK_' message) as soon as it is ready to provide recommendation, the [computing environment](Idomaar-architecture#the-computing-environment) can be aware that data is finished as soon as it receive from the queue the 'EOF' message. At this point the bootstrapping/train step is finished. 

The task **on-line evaluation** starts immediately after bootstrapping is completed. 
The [orchestrator](Idomaar-architecture#the-orchestrator) notifies the [computing environment](Idomaar-architecture#the-computing-environment) (though the control channel, '_TEST_' message) to be ready to serve recommendation requests.
The [orchestrator](Idomaar-architecture#the-orchestrator) reads the additional entities and relations and streams them (through the data streaming channel, kafka '_data_' topic) to the [computing environment](Idomaar-architecture#the-computing-environment) that has the opportunity to incremental update (if it has the right capabilities) the recommendation algorithms. In accordance to the recommendation requests created by the splitting module (during the phase _data splitting_) and the streaming strategy, the [orchestrator](Idomaar-architecture#the-orchestrator) sends the recommendation requests to the [computing environment](Idomaar-architecture#the-computing-environment) (through the control channel, message 'RECOMMEND'); the recommendation requests are served by the recommendation algorithm whose output is sent back to the [orchestrator](Idomaar-architecture#the-orchestrator) (through the control channel) and stored in accordance with the format described in [Data format](https://github.com/crowdrec/idomaar/wiki/DATA-FORMAT#output-format).

The recommendation output contains all the information required later by the evaluator to compute both quality and performance metrics.

The [computing environment](Idomaar-architecture#the-computing-environment) terminates when it reads the end of stream message (through the data streaming channel, '_EOF_' message). At this point, the [computing environment](Idomaar-architecture#the-computing-environment) notifies the [orchestrator](Idomaar-architecture#the-orchestrator) (through the control channel, '_OK_' message) that it has completed processing all received data.

At the end of this phase, the [computing environment](Idomaar-architecture#the-computing-environment) can be shut down.

# Result evaluation
The last phase consists in evaluating the output of the [computing environment](Idomaar-architecture#the-computing-environment), both in terms of quality metrics (e.g., precision/recall, RMSE, etc.) and performance metrics (e.g., response time). This phase processes the output of the [computing environment](Idomaar-architecture#the-computing-environment) stored by the [orchestrator](Idomaar-architecture#the-orchestrator) and generates a set experiment results. This tasks is performed by the [evaluator](Idomaar-architecture#the-evaluator).