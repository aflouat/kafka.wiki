Welcome to the kafka wiki!
le but de ce wiki est de nous apprendre 2 choses 👍 
1- on peut facilement monter une instance Apache kafka sur sa machine et commencer à produire des messages que l'on peut consommer à la volée.attention les outils utiliser pour cette démo c'est que la cmd windows pas très joly hein!
2-on peut mettre en place facilement une petite appli spring boot avec un formulaire que l'on utilise pour publier les messages sur kafka.
thanks to @java_in_use
Bon apprentissage!

On peut utiliser ce controlleur pour produire des messages sur le serveur.
Pour cela, il faut d'abord creer un apache kafka zookeeper + un serveur Kafka



Getting Starting with Apache Kafka
Apache Kafka is an open-source stream processing platform developed by the Apache Software Foundation written in Scala and Java. The project aims to provide a unified, high-throughput, low-latency platform for handling real-time data feeds.

 

Got to the Apache Kafka downloads page and download the https://kafka.apache.org/download the Scala 2.12 kafka_2.12-0.10.2.1.tgz

We will now start Apache Kafka-
•	This Kafka installation comes with an inbuilt zookeeper. Zookeeper is mainly used to track status of nodes present in Kafka cluster and also to keep track of Kafka topics, messages, etc.
Open a command prompt and start the Zookeeper- 
•	D:\Source\kafka_2.12-0.10.2.1>.\bin\windows\zookeeper-server-start.bat .\config\zookeeper.properties

 
•	Open a new command prompt and start the Apache Kafka- 
•	D:\Source\kafka_2.12-0.10.2.1>.\bin\windows\kafka-server-start.bat .\config\server.properties

 
•	Open a new command prompt and create a topic with name javainuse-topic, that has only one partition & one replica. 
•	D:\Source\kafka_2.12-0.10.2.1>.\bin\windows\kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic javainuse-topic

 
•	Next Open a new command prompt and create a producer to send message to the above created javainuse-topic and send a message - Hello World Javainuse to it- 
•	D:\Source \kafka_2.12-0.10.2.1>.\bin\windows\kafka-console-producer.bat --broker-list localhost:9092 --topic javainuse-topic Hello World Javainuse

 
•	Finally Open a new command prompt and start the consumer which listens to the topic javainuse-topic we just created above. We will get the message we had sent using the producer 
•	D:\Source\kafka_2.12-0.10.2.1>.\bin\windows\kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic javainuse-topic --from-beginning

une fois OK, démarrer l'application Spring boot pour remplacer le producteur crée précedemment par la commande D:\Source \kafka_2.12-0.10.2.1>.\bin\windows\kafka-console-producer.bat --broker-list localhost:9092 --topic javainuse-topic Hello World Javainuse

 


 


