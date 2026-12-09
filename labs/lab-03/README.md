# Lab 03 – Manufacturing Network Security Using ACLs

## Objective
Implement and evaluate extended Access Control Lists
to restrict Office-to-Production network communication
while preserving legitimate administrative access.

## Video Demonstration
https://youtu.be/uhf_fUHODt4

## Experimental Results

| Communication Path | Before ACL | After ACL |
|---|---|---|
| Office to Production | Allowed | Blocked |
| Office to Admin | Allowed | Allowed |
| Admin to Production | Allowed | Allowed |

## Research Environment
Cisco Packet Tracer – simulated manufacturing network.

## Limitations
Results validate the tested ICMP communication paths
within a simulated environment.
