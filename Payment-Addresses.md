In a MimbleWimble-based cryptocurrency, transactions are constructed interactively. Practically, this means that instead of a payer constructing a transaction using an address supplied by the payee, the payer and payee's wallets must connect and construct the transaction interactively.

In Grin as currently implemented, a payee will supply their IP address and port, and the payer will connect to that address and initiate the transaction. This is vulnerable to man-in-the-middle attacks, so a secure scheme or schemes will be needed for long-term use.

Some possibilities are follow, described using examples where Alice sends Bob a transaction.

#### IP Address, Port, and Pubkey Hash

Bob gives Alice his wallet's IP address, port, and his pubkey hash. Alice connects to his wallet using the IP address and port, and authenticates the connection using the pubkey hash.

The address, port, and pubkey hash can be supplied as a string in a standard format, for example `PUBKEY_HASH@IP_ADDRESS:PORT`.

Advantages:
- Extremely simple
- Minimal configuration

Disadvantages:
- Node IP addresses may change or be dynamic, so payee strings may not be valid indefinitely
- Wallets must have open ports

#### Domain, Port, and Pubkey Hash

Bob gives Alice his wallet's domain name, port, and pubkey hash. Alice queries the DNS for Bob's wallet's IP address, initiates the connection, and authenticates the connection using the pubkey hash.

Advantages:
- Payment strings can be kept valid indefinitely

Disadvantages:
- Payment recipients must register a domain name and ensure the relevant DNS entry is kept up to date
- Domain name registration often requires users to supply personally identifiable information
- Re-using the same domain for multiple payments leaks information
- Wallets must have open ports

#### Domain and TLS

Bob gives Alice a domain name only. Alice queries the DNS for Bob's IP address, initiates the connection, and authenticates the connection using TLS.

Advantages:
- Payment strings can be kept valid indefinitely
- Payment strings are just domains, so are short and readable

Disadvantages:
- Certificate authorities are central points of failure that can be corrupt or compromised
- Payment recipients must register a domain name and ensure the relevant DNS entry is kept up to date
- Domain name registration often requires users to supply personally identifiable information
- Re-using the same domain for multiple payments leaks information
- Obtaining an certificate from a certificate authority can involve additional costs and involves more involved configuration
- Wallets must have open ports


#### Tor hidden services

Bob gives Alice a Tor hidden service address (something like af94md0r0p49rr0a.onion). Alice looks up the hidden services onion service descriptor in onion service directory, a distributed hash table. The descriptor enables Alice to establish a circuit to Bob's node. The connection is authenticated as a Tor hidden service address is a pubkey hash. (Although it is currently an insecure one, see notes below.)

Advantages:
- Bob and Alice can transact without knowing each other's IP addresses
- Handles NAT traversal and does not require an open port

Disadvantages:
- Tor hidden service addresses are a base 32 encoded SHA-1 hash, truncated to 80 bits. SHA-1 is vulnerable to collisions, and even so, 80 bits is not a lot. Fortunately, these issues are fixed in [the next generation of Onion services](https://blog.torproject.org/tors-fall-harvest-next-generation-onion-services).
- Requires a local Tor node


#### Custom Distributed Hash Table

Grin could create a Grin-specific distributed hash table, that all nodes would participate in.

Bob gives Alice a pubkey hash. Alice looks up Bob's IP address and port in the DHT and initiates the connection,  authenticated with the supplied pubkey hash.

Advantages:
- Avoids external dependencies

Disadvantages:
- Have to actually implement it
- Must deal with NAT traversal or open ports