**Important**: On a 32 bit system, MongoDB limits you to 2 Giga of data. So that's what we're doing on this sample app on a dev linode VPS.

getconf LONG_BIT will show you the number of bits in a LONG, which typically matches the architecture type of the OS (i.e. 32 bits for a 32 bit OS and 64 bits for a 64 bit OS):

    # getconf LONG_BIT
    32

### Installation of CouchDB
See my blog post on the subject: [Setting up Cloud App Server with CouchDB, Node.js and Express on Ubuntu 10.04 LTS Part I](http://awebfactory.com.ar/node/467).

### Installation of MongoDB
On 