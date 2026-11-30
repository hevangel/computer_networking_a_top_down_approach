# 11. Bonus: FTP and the evolution of file transfer

**Historical coverage:** 6th → 7th. This independent review extends the current curriculum with historical and still-useful concepts.

## Separate control and data

FTP maintains a TCP control connection, conventionally port 21, for commands and responses; a separate TCP data connection carries a listing or file. In active mode the server connects toward the client; in passive mode the client connects to a server-selected port. The control state includes authentication and current directory.

**Why:** Separating control messages from bulk data simplifies certain transfer operations and supports multiple transfers within a session.

**When:** Existing FTP-only systems on controlled networks may require compatibility. Prefer secure file transfer for new applications.

## Operational trade-offs

Plain FTP sends credentials and data without inherent encryption. Active FTP is awkward behind inbound firewalls and NAT; passive mode needs a permitted data-port range. FTPS adds TLS to FTP; SFTP is a distinct protocol over SSH. HTTPS can deliver objects with range requests, caching and authentication.

## Executable example

```python
# Local demonstration of separate command/data channels.
# This is not an FTP server or client.
from socket import socketpair
with socketpair()[0] as control_tx:
    pass
a,b=socketpair()
c,d=socketpair()
with a,b,c,d:
    a.sendall(b"GET report")
    c.sendall(b"file bytes")
    assert b.recv(32)==b"GET report"
    assert d.recv(32)==b"file bytes"
```

## Exam practice

Why might passive FTP work better behind client NAT? **Answer:** the client initiates both connections. Is SFTP FTP with TLS? **Answer:** no, it is an SSH-based file transfer protocol.

## Edition history: why it was removed, and what replaced it

FTP was removed in the seventh edition. The editorial trend was toward modern Internet applications; the exact cause is not stated on the retired-material list. HTTPS, SFTP, FTPS and object-storage APIs address overlapping file-transfer needs, but FTP persists in legacy installations. See [RFC 959](https://www.rfc-editor.org/rfc/rfc959) and [RFC 4217](https://www.rfc-editor.org/rfc/rfc4217).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
