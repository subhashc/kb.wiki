
##Project Atomic 
RedHat is to create a lightweight OS began for Docker container project 
* http://www.projectatomic.io/ 
 Concept 
Provides solutions to quickly deploy a container of application. 
Currently the use possible, RHEL and fedora  CentOS version
 
###Docker 

*https://Www.Docker.Io/ 
Docker is an open platform for developers and sysadmins to build, ship, and run distributed applications, whether on laptops, data center VMs, or the cloud

###Fedora Atomic (Cloud Image )

* https://fedoraproject.org/wiki/Changes/Atomic_Cloud_Image
Fedora product: Fedora Atomic (Cloud Image) - Docker host ready to go in the cloud. This is the "host" component of the Project Atomic

### Init alternative Linux system 
systemd is a suite of basic building blocks for a Linux system. It provides a system and service manager that runs as PID 1 and starts the rest of the system. systemd provides aggressive parallelization capabilities, uses socket and D-Bus activation for starting service
 http://freedesktop.org/wiki/Software/systemd/

### Geard 
* http://Openshift.Github.Io/geard/ 
Geard itself, using the Docker and systemd, bridging presence that connects the multi-host environment 
Geard is, those made to the core component of the next openshift. 
Use the cgroup of Linux, by namespace and SELinux  have access to secure. 

Useful ref: https://github.com/openshift/geard/blob/master/docs/linking.md
 

###Cockpit 
* http://Cockpit-project.Org/ 
Cockpit is a server manager that makes it easy to administer your GNU/Linux servers via a web browser.
Cockpit, (such as create, start, stop, and delete) container management, in addition to user management, multi-server management also possible.


###Container Cluster Management
* http://kubernetes.io/
__"Manage a cluster of Linux containers as a single system to accelerate Dev and simplify Ops with Kubernetes by Google"__

Docker containers are great for development. But managing an environment crawling with containers can present its difficulties. It requires special attention to matching containers with their resources and scheduling within a cluster for handling failures. Since Kubernetes was announced as an open source project at Dockercon 2014, it has been one of the most talked about projects within the Docker community. Kubernetes promises to give users the capability to automate the management of their containers.


