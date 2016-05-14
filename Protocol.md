There is much thought about protocol's that can and should be used.
The following should be possible:
1. One implementation for alle communication between all microservices
1. Management and control
1. * Read and change configuration of the Koios cluster
1. * Read status of components
* Trigger data sync and rebalancing
1. Data communication per record
1. Data communication for total recordset (bulk)
1. Security
* Handshake channel security
* Communication isolation
* Authentication and authorization with low footprint
1. Stateless layer 3, but statefull sessions with longer duration

There are three main thoughts about implementation:
* REST/json
* The SQLwire protocol of postgres
* a custom protocol

First implementation will be aiming at REST and see from there what issues might arise.
First issues are:
* we need a good REST implementation for C (given that basic coding will be done in C).
* REST is optimized for stateless, where koios might not be.

However, lets just start from there.