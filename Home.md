Welcome to the kafka-net-core wiki!

How to run locally:

1. Go to the path of this project in Windows Explorer
2. Type in the Windows Explorer address bar
`cmd`
3. Type
`docker-compose up -d`
.. To make sure the services Zookeeper and Kafka are working,
4. Go to Visual Studio Code.
5. Open Folder, select this project.
6. Make sure Docker has been installed in your Visual Studio Code.
7. Click Docker.
8. Make sure Zookeeper is running (green)
9. Make sure Kafka is running (green)
10. Right-click on Zookeeper and Show Logs
11. Make sure there are no errors showing up in the output.
10. Right-click on Kafka and Show Logs
11. Make sure there are no errors showing up in the output.
12. Go to the path of the KafkaProducer.
13. Type in the Windows Explorer address bar
`cmd`
14. Type
`dotnet build -c Release`
15. Type
`dotnet bin/Release/netcoreapp2.2/KafkaProducer.dll`
16. Type any message you would like to see in the consumer. (as many as you want)
17. Go to the path of the KafkaConsumer.
18. Type in the Windows Explorer address bar
`cmd`
19. Type
`dotnet build -c Release`
20. Type
`dotnet bin/Release/netcoreapp2.2/KafkaConsumer.dll`

