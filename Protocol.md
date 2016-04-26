There is much thought about protocol's that can and should be used.
There are three main thoughts:
* REST/json
* The SQLwire protocol of postgres
* a custom protocol

First implementation will be aiming at REST and see from there what issues might arise.
First issues are:
* we need a good REST implementation for C (given that basic coding will be done in C).
* REST is optimized for stateless, where koios might not be.

However, lets just start from there.