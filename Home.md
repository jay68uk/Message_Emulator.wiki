Welcome to the Message Emulator wiki!

The idea behind this project is to deliver a message emulator that sends messages to a queue with a configurable payload n times at t intervals. This can be used for testing message consumers with a predefined number selection of message payloads.

The configuration, selection and initialisation for messages to be sent will be handled by a Blazor front end.

Each message sent will have data generated for it's payload, initially this will be random based on the data type, eventually this random generation will be constrainable by implementing rules.

The payload configuration is stored in a Json format and compromise of a payload name and properties array, an array item consists of property name, property data type and an array of data generation rules.

There is a message queue configuration that has a title, queue name, an array of message payload objects to use, the number of each payload to send and the frequency with which each one should be sent. There is also an option to group x number of messages by a session Id and send them in parallel when testing how a consumer can handle messages that are out of sequence i.e. receive a message to update a record before the message to create the record has been received.