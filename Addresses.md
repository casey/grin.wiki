In a MimbleWimble-based cryptocurrency, transactions are constructed interactively.

To make a payment a payee must supply a payer with an "address" containing enough information for their wallets to connect and exchange multiple rounds of communication to construct the desired transaction.

Currently, a payee supplies their IP address and port, and the payer's wallet connects to that address and initiate the transaction. This is vulnerable to man-in-the-middle attacks, so a secure scheme will be needed for long-term use.

- Payee's firewall must be open
- IP address reveals network location 
- can regenerate ids as needed, possibly with new hidden service per payment
- Wallets must have open ports


#### IP Address, Port, and Pubkey Hash

Bob gives Alice his wallet's IP address, port, and his pubkey hash. Alice connects to his wallet using the IP address and port, and authenticates and encrypts the connection using the pubkey hash.

The actual string that Bob sends Alice might look like:
`PUBKEY_HASH@IP_ADDRESS:PORT`

Advantages:
- Simple
- No additional configuration

Disadvantages:
- IP addresses may be dynamic, so payee strings may not be valid indefinitely


#### Domain, Port, and Pubkey Hash

Bob gives Alice his wallet's domain name, port, and pubkey hash. Alice queries the DNS for Bob's wallet's IP address, initiates the connection, and authenticates the connection using the pubkey hash.

The actual string that Bob sends Alice might look like:
`PUBKEY_HASH@DOMAIN:PORT`

Advantages:
- Simple

Disadvantages:
- Payment recipients must register a domain name and ensure the relevant entry is kept up to date
- Domain name registration often requires users to supply personally identifiable information


#### Domain and TLS

Bob gives Alice a domain name only. Alice queries the DNS for Bob's IP address, initiates the connection, and authenticates the connection using TLS.

Advantages:
- Simple
- Payment strings are just domains, so are short and readable

Disadvantages:
- Certificate authorities are central points of failure that can be corrupt or compromised
- Payment recipients must register a domain name and ensure the relevant DNS entry is kept up to date
- Domain name registration often requires users to supply personally identifiable information
- Obtaining an certificate from a certificate authority can involve additional costs and more involved configuration


#### Tor hidden services

Bob gives Alice a Tor hidden service address (something like af94md0r0p49rr0a.onion). Alice looks up the hidden services onion service descriptor in onion service directory, a distributed hash table. The descriptor enables Alice to establish a circuit to Bob's node. The connection is authenticated as a Tor hidden service address is a pubkey hash. (Although it is currently an insecure one, see notes below.)

Advantages:
- Bob and Alice can transact without knowing each other's network location, which increases privacy as well as reduces exploitable attack surface
- Handles NAT traversal, so no firewall configuration is necessary
- A new address can be generated for every incoming payment
- Less "fork surface". Entire cryptocurrencies exist that are just "cryptocurrency X + Tor". Integrating Tor would thus seem to be a nice marketing point, and would prevent such a fork from diluting mindshare

Disadvantages:
- Tor hidden service addresses are a base 32 encoded SHA-1 hash, truncated to 80 bits. SHA-1 is vulnerable to collisions, and even so, 80 bits is not a lot. Fortunately, these issues are fixed in [the next generation of Onion services](https://blog.torproject.org/tors-fall-harvest-next-generation-onion-services).
- Requires a local Tor node

Notes on Tor as a dependency:

- Tor is written in C, and depends on OpenSSL, zlib, and libevent. It uses the standard configure / make / make install. It can be built statically. Static prebuilts are available for Windows, but not unices.
- Tor has limited support for using it as a library. Using it as a library is pretty immature, and we would still want to fork into a separate process, since it might mess up logging / exit the process on failure. The Tor project is happy to accept patches that improve this situation however.
- Tor doesn't require any special privileges. Grin could create a tempdir with the configuration files that Tor requires and then launch it, using command line options to point it to its configuration.
- The payee would run a Tor hidden service. This is accomplished by launching a Tor instance, an configuring it to forward incoming requests to a local port.
- The payer would make requests to the payee's hidden service. This is accomplished by launching a Tor instance and making requests to a local SOCKS proxy it serves.
- As far as I can tell, we could configure the local Tor instance entirely using configuration files. The wallet would just launch an instance, watch the PID, and kill / restart it as necessary.
- Since we would be consuming resources in the Tor network, we can be good citizens by given resources back by running Tor nodes ourselves. If we do this, to fully offset our usage of the network, we should contribute 6x the bandwidth we consume, since our bandwidth will be going over a 6 hop circuit.


#### Custom Distributed Hash Table

Grin could create a Grin-specific distributed hash table that all nodes would participate in.

Bob gives Alice a pubkey hash. Alice looks up Bob's IP address and port in the DHT and initiates the connection,  authenticated with the supplied pubkey hash.

Advantages:
- Avoids external dependencies

Disadvantages:
- Nontrivial to implement
