[Home](https://github.com/SAT-Techlauncher/SAT-Track)

## Goals
Our final goal of the project in this semester is that delivering a deployable minimal viable product. In our product, the user inputs a satellite name or id and the system will get some metadata from external systems and control our aerial device pointing to the corresponding satellite. Then the device will receive and return data signals from the satellite and the system will store those data in the database and show them to users. 

After our client meeting and group meeting, we designed the first version system architecture as follow:


* System: There are three subsystems of our system: (1) hardware controlling system, (2) data receiver system and (3) data storage system.

* Subsystem: (1) Hardware controlling system is a software to control aerial locating satellites accurately, receive data from satellites and send them back to the data receiver system. (2) Then the data receiver system gets data from hardware, does some logic process and sends them to the data storage system. It's a host-slave computer relationship between the former two subsystems. (3) Finally, the data storage system will store satellite data and information into the database and show them to our user-interface. It's a server-client structure as we usually see on the Internet.

* Programming Language: (1) Since raspberry pi is very powerful in mechanic and robot fields, we will choose it as our microcontroller to control the aerial. Our client will provide the implementation of the hardware part so that we only need to develop software to control it. Thus, we develop it with Python as raspberry pi requires. (2) As to the data receiver system and data storage system, we will also use Python since it is not only efficient for developing because of its open-source community but also a perfect language to calculate high accuracy data, which is suitable for this project. (3) As to user-interface, our clients do not require too much about it so we will use jquery to implement it efficiently.

* Deployment Plan: We plan to use Linux server such as ubuntu or centos as our server system since Linux shows better performance than windows in web security and distributive server if further development requires.

Above is what we talked about this week. For more specific technical details, we will discuss and design in the next weeks.