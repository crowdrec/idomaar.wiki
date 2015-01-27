Idomaar architecture
Idomaar framework consists of four main components: 
* the [**orchestrator**](#the-orchestrator)
* the [**evaluator**](#the-evaluator)
* the [**data container**](#the-data-container)
* the [**computing enviroment**](#the-computing-environment)

# The computing environment
The computing environment consists of the code able to serve recommendation requests. The computing enviroments implements the recommendation algorithm to be experimented. Practically, the computing enviroment consists of a virtual machine that implements the code to serve recommendations. The computing environment communicates with the orchestrtor through two different publish-subscribe channels:
* A **data streaming channel** - consisting in an Apache **Kafka** connector (subscribed to the topic '_data_') - It is dedicated to receive the entities and relations forming the available knowledge (e.g., used to train the recommendation algorithm). It is a unidirectional channel, where data are streamed from the orchestrator to the computing environment.
* A **control channel** - consisting in a **ZeroMQ** connector or, alternatively, a **HTTP** connector - dedicated to the exchange of control messages such as: the orchestrator sends a recommendation request, the computing environment notifies it is ready to serve recommendations, the computing environment replies to a recommendation request. Differently from the data streaming channel, the control channel is bidirectional.

### The computing environment in practice
Experimenting with Idomaar essentially means **defining a computing environment** that deploys a recommendation algorithm. The computing environment must be able to communicate with the orchestrator through the _data streaming channel_ (i.e., it has to implement an Apache Kafka consumer that is subscribed to the topic '_data_') and the _control channel_ (i.e., it has to implement either a ZeroMQ or a HTTP interface).

The computing enviroment is defined in terms of **Vagrant/Puppet configurations**, so that it can be automatically provisioned. 
Idomaar uses the specified settings to start a virtual machine with the configured components (e.g., the libraries required by the software implementing the recommendation algorithms). 

Examples of configurations can be found in **!!TBD!!**.

# The orchestrator 
Th orchestrator is in charge of controlling the stream of data sent to the computing environment in order to handle: batch bootstrapping, on-line data streaming, on-line recommendation request, and collection of the recommendation output.

### === << === TO BE UPDATED === >> === START ==>

An example of workflow is:
* the CE is booting (e.g., the OR started the virtual machine)
* once booting is completed the CE notifies the OR and goes to ready status
* the OR notifies the CE that a model training set is available and the CE starts retrieving the data
* when data have been read, the CE notifies the OR and starts training the recommendation algorithm
* when the CE has finished the training, it notifies the OR and goes again to ready status
the OR requests the CE to compute a recommendation and provide the related recommendation training set. The CE starts reading such data.
* Once the recommendation training set has been retrieved, the CE notifies the OR and starts serving the OR requests (e.g., it generates recommendations for the specified user or users)
* When all OR requests have been served, the CE notifies the OR and returns to ready status.

According to such protocol, the communication between the CE and the OR consists of a set of notifications (e.g., task completed or new data are ready) and data to transfer (e.g., the training set). 
Data to transfer will be directly managed through files, i.e., a new file with the data to transfer will be made available in a shared path stored in the CE file system (so that the OR has permissions to access it). 

As for the notification mechanism, the possible implementations are:
* File. A notification simply consists of a file that it is added to a path (previously agreed between the CE and the OR). The components that is notifying has to write the file, the component that is notified has to regularly check the path for the new file. As an example, when the OR notifies the CE that the model training data is available, it writes a file F in a previously agreed directory D; the file F contains the path P where the training data have been stored. The CE periodically monitors the directory D and when it finds the new file F it starts retrieving the training data from P.
The implementation through files is straightforward and just requires simple file system’s commands.
* Publish/subscribe messaging paradigm. The communication according to the publish/subscribe pattern consists of a publisher that sends messages (not to specific receivers) and a subscriber that expresses its interest to certain categories/classes of messages, that we refer to as channels. Thus, the CE will be subscribed to a certain “channel C”, and the OR will be subscribed to a certain “channel O”. When the CE wants to notify the OR, it publishes a message into channel O; the OR will be listening to such channel and will receive the message. Similarly, when the OR wants to notify the CE, it publishes a message into channel C, that is listened by the CE.
The implementation through the publish/subscribe paradigm is slightly less simple than the one through files. Many tools are available - such as Redis Pub/Sub and Apache ActiveMQ - with clients already implemented for most platforms.

### === << === TO BE UPDATED === >> <== END ===

# The evaluator
The **Evaluator** is the component that contains the logic required to evaluate the recommendation algorithms. In particular, the evaluator is able to (i) split the dataset according to a certain evaluation strategy and (ii) compute the quality metrics on the results returned by the recommendation algorithm.

Additional details about the evaluation logic are described in [recommender evaluation](Recommender-evaluation).

The evaluator consists of two modules: 
* the *splitting module* separates the data into training and test sets.
* the *evaluation module* computes quality and performance metrics over the experiment output.

The role of each module within the evaluation process is described in [evaluation process](Idomaar-evaluation-process).

# Data container
The data container contains the dataset in accordance to the data model described in [Data format](https://github.com/crowdrec/idomaar/wiki/DATA-FORMAT#data-model).

In addition the data container can optionally store the split data prepared by the evaluator and the experiment output generated by the computing environment to be tested.