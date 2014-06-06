Table of Contents |
----|
[ProtoRINA Version 1.0](#Section0) | 
[RINA Overview](#SectionRINAOverview) |
[ProtoRINA Overview](#SectionOverview) | 
[Publications](#SectionPublications)  |
[Guide on Using ProtoRINA](#SectionGuide) | 
[Download](#SectionDownload)  |
[People](#SectionContact)  |
[Contact](#SectionContact) | 

<a name="Section0"/>
## ProtoRINA Version 1.0
ProtoRINA is a Boston University's prototype of the Recursive InterNetworking Architecture (RINA). ProtoRINA (version 1.0) was released in Oct 2013. 

<a name="SectionRINAOverview"/>
## RINA Overview
RINA is a clean-slate internet architecture that builds on a very basic premise, yet fresh perspective that networking is not a layered set of different functions but rather a single layer of distributed Inter-Process Communication (IPC) that repeats over different scopes---i.e., same functions / mechanisms but policies are tuned to operate over different ranges of the performance space (e.g., capacity, delay, loss). Specifically, a scope defines a Distributed IPC Facility (DIF) comprised of the set of IPC processes, running on different machines, that collaboratively provide a set of well-defined flow services to upper application processes. Application (user) processes can themselves be IPC processes of an upper DIF that is providing services over a wider scope. See [RINA website](http://csr.bu.edu/rina/) for more details.

<a name="SectionOverview"/>
## ProtoRINA Overview
 ProtoRINA enables the design and development of new protocols and applications, and also serves as a teaching tool for networking and distributed system graduate and undergraduate classes. ProtoRINA is tested on our Boston University campus network, and we have done some preliminary cross-debugging with two other RINA prototypes ([TRIA](http://www.trianetworksystems.com/triawww/TRIANetworkSystems.html) and [IRATI](http://irati.eu/)). Also ProtoRINA is tested over the [GENI](http://www.geni.net/) testbed. Next we will run ProtoRINA over the GENI testbed, to enable researchers and educators to opt-in and benefit from the RINA architecture. More components are continually being added. 

<a name="SectionPublications"/>
## Publications 

* Yuefeng Wang, Ibrahim Matta, Flavio Esposito and John Day. “Introducing ProtoRINA: A Prototype for Programming Recursive-Networking Policies.”. Editorial Note at ACM SIGCOMM Computer Communication Review (July 2014 Issue of CCR). (to appear)
   
* Yuefeng Wang, Ibrahim Matta and Nabeel Akhtar. “Experimenting with Routing Policies using ProtoRINA over GENI”. The Third GENI Research and Educational Experiment Workshop (GREE 2014), Atlanta, GA, March 2014. <a href="http://csr.bu.edu/rina/papers/GREE2014.pdf">[PDF]</a>

* Yuefeng Wang, Flavio Esposito, and Ibrahim Matta. “Demonstrating RINA using the GENI  Testbed”. The Second GENI Research and Educational Experiment Workshop (GREE 2013), Salt Lake City, UT, March 2013. <a href="http://csr.bu.edu/rina/papers/GREE2013.pdf">[PDF]</a>

* Flavio Esposito, Yuefeng Wang, Ibrahim Matta, and John Day. “Dynamic Layer Instantiation as a Service”. Demo at the 10th USENIX Symposium on Networked Systems Design and Implementation (NSDI 2013). Lombard, IL, April 2013. <a href="http://csr.bu.edu/rina/papers/NSDI2013.pdf">[PDF]</a> 

* Yuefeng Wang, Flavio Esposito, Ibrahim Matta and John Day. "Recursive InterNetworking Architecture (RINA) Boston University Prototype Programming Manual". Technical Report BUCS-TR-2013-013, Boston University, 2013. <a href="http://csr.bu.edu/rina/papers/BUCS-TR-2013-013.pdf">[PDF]</a>

<a name="SectionGuide"/>
## Guide on Using ProtoRINA 
The ProtoRINA manual can be found [here](http://csr.bu.edu/rina/papers/BUCS-TR-2013-013.pdf).

<a name="SectionDownload"/>
## Download 
The ProtoRINA code can be found [here](http://csr.bu.edu/rina/protorina/download.html).


<a name="SectionPeople"/>
## People 
* <a href="http://cs-people.bu.edu/wyf/">Yuefeng Wang</a>
* <a href="http://www.cs.bu.edu/fac/matta/">Ibrahim Matta</a>
* <a href="http://cs-people.bu.edu/flavio/">Flavio Esposito</a>
* <a href="http://en.wikipedia.org/wiki/John_Day_(computer_scientist)">John Day</a> 

<a name="SectionContact"/>
## Contact

* For support and general questions about ProtoRINA, please contact the ProtoRINA team at protorina-developers@cs.bu.edu. 

* You are welcome to subscribe to [ProtoRINA users mailing list](http://cs-mailman.bu.edu/mailman/listinfo/protorina-users). Ideas and experiences can be shared and discussed here.  Announcements and news of ProtoRINA will also be sent to this mailing list.