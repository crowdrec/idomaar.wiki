The orchestrator is in charge of initiating the virtual machine, providing the training data (both model and recommendation) at the right time, requesting the recommendations, and eventually collecting the results to compute the evaluation metrics.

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