
TCP is a reliable byte stream delivery service that guarantees that all bytes received will be identical and in the same order as those sent. Since packet transfer by many networks is not reliable, TCP achieves this using a technique known as **positive acknowledgment with re-transmission**. This requires the receiver to respond with an **acknowledgment** message as it receives the data. The sender keeps a record of each packet it sends and maintains a timer from when the packet was sent. **The sender re-transmits a packet if the timer expires before receiving the acknowledgment**. The timer is needed in case a packet gets lost or corrupted.

Transmission Control Protocol accepts data from a data stream, divides it into chunks, and adds a TCP header creating a TCP segment. The TCP segment is then encapsulated into an Internet Protocol (IP) datagram, and exchanged with peers.

Processes transmit data by calling on the TCP and passing buffers of data as arguments. The TCP packages the data from these buffers into segments and calls on the internet module [e.g. IP] to transmit each segment to the destination TCP.

![image](https://github.com/user-attachments/assets/36d6645c-381f-46c7-b36c-adac605a3886)
