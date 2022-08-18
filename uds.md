# Overview

A Unix domain socket aka UDS or IPC socket is a data communications endpoint for exchanging data between processes executing on the same host operating system. 

It is also referred to by its address family AF_UNIX. 

* SOCK_STREAM (compare to [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)) – for a stream-oriented socket
* SOCK_DGRAM (compare to [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol)) – for a datagram-oriented socket that preserves message boundaries (as on most UNIX implementations, UNIX domain datagram sockets are always reliable and don't reorder datagrams)
* SOCK_SEQPACKET (compare to [SCTP](https://en.wikipedia.org/wiki/SCTP)) – for a sequenced-packet socket that is connection-oriented, preserves message boundaries, and delivers messages in the order that they were sent

The Unix domain socket facility is a standard component of [POSIX](https://en.wikipedia.org/wiki/POSIX) [operating systems](https://en.wikipedia.org/wiki/Operating_system).

The [API](https://en.wikipedia.org/wiki/API) for Unix domain sockets is similar to that of an [Internet socket](https://en.wikipedia.org/wiki/Internet_socket), but rather than using an underlying network protocol, all communication occurs entirely within the operating system [kernel](https://en.wikipedia.org/wiki/Kernel_(operating_system)). 

Unix domain sockets may use the file system as their address [name space](https://en.wikipedia.org/wiki/Name_space). 

(Some operating systems, like [Linux](https://en.wikipedia.org/wiki/Linux), offer additional namespaces.) Processes reference Unix domain sockets as file system [inodes](https://en.wikipedia.org/wiki/Inode), so two processes can communicate by opening the same socket.

In addition to sending data, processes may send [file descriptors](https://en.wikipedia.org/wiki/File_descriptor) across a Unix domain socket connection using the sendmsg() and recvmsg() system calls. 

This allows the sending processes to grant the receiving process access to a file descriptor for which the receiving process otherwise does not have access.[[2]](https://en.wikipedia.org/wiki/Unix_domain_socket#cite_note-neohapsis-2)[[3]](https://en.wikipedia.org/wiki/Unix_domain_socket#cite_note-linux-cmsg-man-page-3) 

This can be used to implement a rudimentary form of [capability-based security](https://en.wikipedia.org/wiki/Capability-based_security).[[4]](https://en.wikipedia.org/wiki/Unix_domain_socket#cite_note-wheeler-secure-linux-howto-4) 

For example, this allows the [Clam AntiVirus](https://en.wikipedia.org/wiki/Clam_AntiVirus) scanner to run as an [unprivileged](https://en.wikipedia.org/wiki/Privilege_(computing)#Unix) [daemon](https://en.wikipedia.org/wiki/Daemon_(computing)) on Linux and [BSD](https://en.wikipedia.org/wiki/Berkeley_Software_Distribution), yet still read any file sent to the daemon's Unix domain socket.


Like network sockets, Unix domain sockets support both stream and datagram socket types. However, unlike network sockets that take an IP address and a port as the address, a Unix domain socket address takes the form of a pathname. 

Unlike network sockets, I/O across Unix domain sockets do not involve operations on the underlying device (which makes Unix domain sockets a lot faster compared to network sockets for performing IPC on the same host).

Binding a name to a Unix domain socket with bind(2) creates a socket file named pathname in the filesystem. However, this file is different from any normal file you might create.

# Reference
* https://copyconstruct.medium.com/file-descriptor-transfer-over-unix-domain-sockets-dcbbf5b3b6ec
