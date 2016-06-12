Aerostack is a multipurpose software framework for autonomous quadrotor multi-robot systems. It can be used by system designers as a template when developing their own systems. Aerostack is general enough to be used in a wide range of applications. Aerostack allows developers to have a flight proven multi-aerial system ready to use so that they can test their algorithms even in an early stage of the project. 

The current distribution supports the usage of mutiple aerial platforms, including, but not limited to:

- Parrot AR Drone 1.0 & 2.0
- Asctec Pelican
- Mikrokopter Oktokopter
- Pixhawk 
- Bebop

The advantages of using Aerostack are threefold [Sanchez-Lopez et al., 2015; Sanchez-Lopez et al., 2016]: 

- First, it allows the designers to quickly design an autonomous robotic aerial system for any application, simplifying the systems engineering stage. 

- Second, the Aerostack allows the user to consider all the modules needed for the correct operation of the system, avoiding design errors due to some modules not being taken into account. 

- Third, Aerostack allows the developers to easily focus on the working of one or several modules without ambiguity because the modules' utility is clear enough.

###1. Features

The main features of Aerostack are the following:

- *Modularity*, to allow code reuse and for different solutions. For this reason, the Robot Operating System [ROS](http://ros.org/ "Robot Operating System") is used as middleware between modules and across computers. 

- *Compatibility* with various quadrotor platforms through the usage of a well specified interface.

- *Multirobot swarming possibilities*. Capability of realizing multi-aerial-robot missions. The robots would be connected through WLAN, and they would communicate under the ROS middleware.

- *Flight proven* and capability of running simulations on big parts of the developed architectures.

- *Full Autonomous System*. Thanks to the big amount of packages included in the CVG quadrotor stack, a fully autonomous vision-based aerial system can be set up in very few minutes.

- *Reusable libraries*. The stack uses ROS as the middleware, but we divided all the functionalities into non-ROS libraries and ROS-nodes. That means, all the functionalities and algorithm cores are coded without ROS, in a pure C++ or Python style.

[[images/BlocksDiagram.png]]

The key characteristic of Aerostack is modularity. This allows to create independent modules with specific functionalities which can be exploited once connected to the rest of the architecture. This modularity allows the individual testing of modules, easing the project progress. Also, understanding the modules as input-output systems permits to test in simulation the compatibility of their interfaces with the full system instance at hand.

The framework uses the Robot Operating System (ROS), a worldwide used API that eases the management of communication between the software modules of our system. The framework is fully compatible with the last ROS version (ROS Indigo) and its new building tool Catkin. The framework modules were programmed in C++ and Python. 

In general, the ROS communication interface has been separated from the main functionality of the modules by means of wrappers. The compatibility with various quadrotor platforms is achieved thanks to the modularity requirement. Since each module is defined by its interface, different platforms can be used with the only requirement of respecting the specified interface. However, if a platform is heterogeneous with respect to every supported platform (i.e. it uses different sensors), the developer can leverage from the modularity requirement to minimize the required work of interfacing it with the rest of the architecture. To achieve this goal, the interface between modules has been specified and each robot agent uses its own configuration files. Each module can be executed in an on-board computer or in ground computers. However, all the computers have to be connected in a local area network (LAN) or in a wireless local area network (WLAN). 

###2. Experience of Use

Aerostack is fully operative, validated by simulations and real flight tests for four different types of hardware platforms. Aerostack has been validated to operate with a single drone or with swarms (up to five drones).

Aerostack has been used from its first pre-release, in the development of different projects (e.g., infrastructure inspection, air quality analysis, etc.) and UAS competitions such as IMAV 2013, and IARC 2014, with successful results. 

In addition, Aerostack has been employed in shows and exhibitions for both general and specialized public, highlighting the European Night of the Researchers which was attended by more than 400 people.

Aerostack has been also used as the main framework for other research works such as:
 
- Using computer vision to track any object with an autonomous UAS.

- Using a coordinator to accomplish high-level missions requested by the user with an autonomous swarm of UAS.

- Experimenting with Natural User Interfaces for Human-Drone Interaction using hand gestures, speech, body movements and visual cues.

###3. Examples of Applications

Developers can use Aerostack to fly UAV platforms in the following way:

- Perform tele-operated flights controlled by user commands using the Human Machine Interface. Examples of user commands are: take off, move forward, move backward, turn, move up, move down, land, etc. The user operates with the keyboard and the mouse of the ground station computer to control the flight of the UAV.

- Tracking a selected object by visual contact. The user can select the object to track by selecting camera images using the Human Machine Interface.

- Following a specific mission plan, defined by the user as a set of waypoints or a set of tasks to be performed in a specific spatial area, with certain limits defined by the user.

- Use a specific physical configuration that modifies significantly the size or weight of the UAV. Our flight controllers can be adapted by the user to the new configuration (in a XML file).

Developers who are familiar with software programming (e.g., C++ language) can use Aerostack to fly new UAV platforms with the following characteristics:

- A UAV with new specific types of sensors. The developer can reuse Aerostack but she/he needs to program and integrate new software modules to process the information from the new sensors.

- A UAV with different physical platform. The developer can reuse Aerostack for different UAV platforms, but she/he needs to program the interfaces between our architecture and the actuators of the new physical platform.

- A UAV with one or several software components that substitutes an existing software component (for example, a new localization and mapping). The developer can reuse Aerostack but she/he might need to substitute the core algorithm used by the previous component within the package of optional processes.

- A UAV with new functionalities that needs additional software components. The developer can reuse Aerostack but she/he needs to program and integrate the new software modules for the new functionalities.

- Developers can also reuse specific algorithms (e.g., perception algorithms or certain controllers) that are encapsulated in their corresponding C++ classes in Aerostack. Developers can reuse these C++ classes with their algorithms to be part of their own development.

###4. Contributors

The main kernel of Aerostack was initially created and pre-released in 2013 by Vision4UAV (Technical University of Madrid - Spain) based on the experience of this group in aerial robotics and computer vision during more than 20 years. It was firstly introduced and demonstrated during the participation of Vision4UAV in the 2013 International Micro Air Vehicle Indoor Flight Competition [IMAV2013](http://www.imav2013.org/ "2013 International Micro Air Vehicle Indoor Flight Competition") (Toulouse, France). In 2015, with the contribution of other members of the Technical University of Madrid from the Department of Artificial Intelligence, the software was redesigned and extended to create the present version with the name of Aerostack. The first release of Aerostack was in June 2016.

Currently, a team from the Technical University of Madrid provides support for Aerostack. You can contact the team support at the following address:

- aerostack.vision4uav@gmail.com

The following list includes Aerostack contributors in alphabetical order (authors of the international publications related to Aerostack):

- Hriday Bavle 

- Pascual Campoy 

- Adrian Carrio

- Jean-François Collumeau

- Adrian Diaz-Moreno

- Sergio Dominguez

- Jorge Martin 

- Martin Molina

- David Palacios

- Jesus Pestana Puerta 

- Paloma de la Puente 

- Alejandro Rodríguez Ramos

- Carlos Sampedro 

- Jose Luis Sanchez-Lopez 

- Ramon Suarez 

In addition to that, the software framework was also built with the help software programmers at Technical University of Madrid:

- Marcos Bernal

- Laura Garcia

- Oscar Fernandez

- Angel Luis Gonzalez

- Yolanda de la Hoz

- Adrian Navarro

- Enrique Ortiz

- German Quintero

###5. Funding Support

The development of Aerostack has been partially supported by the Spanish Ministry of Economy and Competitiveness through the
project VA4UAV (Visual autonomy for UAV in Dynamic Environments) reference DPI2014-60139-R.