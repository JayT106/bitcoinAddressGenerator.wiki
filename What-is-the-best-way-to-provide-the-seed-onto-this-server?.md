Theoretically, the seed(or the private key) should not be exposed to the internet. The hacker is able to transcript the network packets when you send the data to the server with insecure network protocol like plain HTTP (or HTTPS with old SSL/TLS specs). Therefore, using the HTTPS protocol with TLS 1.3 might be the current best way to secure the data transfer between the client and the server. But it requires the client to install the certificate published by the server.

This project demonstrated how to send sensitive data with insecure HTTP protocol. We generated ECDSA-keys on both side and exchanged the public key through the APIs(especially the public key of the server). Still, it cannot prevent the middle-man attack due to lacking the trusted third party to verify the correctness of the key.

The best solution (we don't need a server to achieve the project goal) will be using the offline toolings provided by the foundation (or been audited) to generate the bitcoin wallet given the seed without touch the internet.



