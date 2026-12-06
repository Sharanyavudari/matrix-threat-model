Matrix glossary and concept questions

GLOSSARY

| Term | Definition | Where it appears |
|---|---|---| 
| Homeserver | The server a client connects to. It stores user accounts and the history of every room its users are in, including copies of rooms shared with other servers. | Client to homeserver API; homeserver to database |
| Room | A virtual space where a group communicates. Its full history is replicated on every homeserver that has a member in it, so no single server owns it. | Replicated across homeservers |
| Event | The unit of data in Matrix. Every action in a room, such as a message or a membership change, is an event. | Inside every client request and server transaction |
| Federation | Communication between homeservers over HTTPS, using signed requests and signed events. | Server to server |
| User ID | A unique identifier for a user, written @name:server. | Login request; the sender field of every event |
| Device | One login session of a user on one client, with its own device ID and encryption keys. | Created at login; listed in device management |
| Access token | Returned when a user logs in, tied to one device, and sent with every client request. A refresh token may accompany it so a new one can be obtained when it expires. | Client to homeserver, every request |
| Olm | A pairwise encrypted channel between two devices. It also delivers Megolm session keys. | Device to device, via to-device messages |
| Megolm | Group message encryption. The sender's session key is delivered to each recipient device over Olm. | Inside encrypted room events |
| Cross-signing | A user verifies their own devices once using their cross-signing keys, and others who trust the user then trust those devices. | Key verification between users and devices |
| Appservice | A program registered with a homeserver that claims a namespace of users and aliases, receives matching events, and can act as users in that namespace. | Homeserver to appservice |
| Bridge | An appservice that connects Matrix to another chat network. It is a trust point, because messages crossing it are generally unencrypted there. | Between Matrix and an external network |
| Media repository | The homeserver's store for uploaded files, addressed by mxc:// URIs. In encrypted rooms, the client encrypts files before upload. | Client to homeserver upload and download |
| Identity server | An optional service that maps email addresses and phone numbers to Matrix IDs. | Invites by email (out of scope) |

QUESTION 1: How does a message get from Alice on server A to Bob on server B?

1. Alice's client encrypts the message with a Megolm session (if the room is encrypted) and sends the event to her homeserver, server A, over HTTPS, with her access token to identify her device.
2. Server A checks that the token is valid and that the event is allowed in the room, signs the event with its own server key, adds it to the room's event graph, and stores it.
3. Server A works out which remote servers have members in the room and sends the event to server B in a signed federation transaction over HTTPS.
4. Server B checks that the request really came from server A (using A's published signing key), then checks the event: its signature, its hash, and the room's authorization rules against the room state. If a check fails, the event is not accepted.
5. Server B stores the event and delivers it to Bob's client when the client syncs, using Bob's own access token.
6. In an encrypted room, the servers only ever handle ciphertext. Alice's device earlier sent the Megolm session key to Bob's devices inside Olm-encrypted to-device messages, which the servers relayed without being able to read them. Bob's device uses that key to decrypt the message.

QUESTION 2: What can a homeserver admin see, and not see, in an end-to-end encrypted room?

| Can see | Cannot see |
|---|---|
| Who sent each event, in which room, when, and its size | The message text |
| Room membership and unencrypted room state, such as the name and topic | The contents of files sent in the room |
| Which devices each user has and their public keys | The private keys held on users' devices |
| The ciphertext itself, and connection details such as IP addresses | |

Even without reading messages, an admin who controls the server knows who talks to whom and when. A malicious admin could also try to add a device to a user's account or serve a false device list to receive keys, and cross-signing is how users detect this.

QUESTION 3: Which component is most dangerous to get wrong?

Appservices and bridges. An appservice can act as every user in its namespace, and a bridge is a trust point where messages from another network pass through unencrypted. They protect the confidentiality and integrity of what users send. The worst realistic failure is a compromised or malicious bridge operator reading all bridged messages and acting as many users, and where a bridge handles keys to support encryption, exposing those too. The exposure is hard to notice, because the bridge is expected to see plaintext and nothing in the room shows it being read, and misuse of user capabilities is only detectable if actions are logged and monitored.
