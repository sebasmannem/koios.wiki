Given that 
* the only developer currently working on Koios feels happy about C and Python, 
* Koios aimes at performance
* Koios aimes at support from the postgres community

For now Koios will start out with C as it's primary language and Python for extensions.
This means that all the primary microservices (the ones that impact performance greatly anyway) will be coded in C.
Next to that some functions will be ported to Python so that python can be used to prototype some new fucntionality and extend some functionality that not primarilly impact performance.