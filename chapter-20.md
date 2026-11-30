# 20. Bonus: Java network programming

**Historical coverage:** 5th → 6th. This independent review extends the current curriculum with historical and still-useful concepts.

## Blocking socket interfaces

Java Socket exposes an ordered byte stream; ServerSocket accepts connections. DatagramSocket sends and receives discrete datagrams. A blocking read waits for input, EOF, or an error/timeout. Application framing remains necessary regardless of language.

**Why:** A portable standard-library API lets application developers use networking without writing platform-specific system calls.

**When:** Java is appropriate for JVM applications, backend services and systems using its ecosystem. Python is often simpler for short teaching labs.

## Concurrency choices

Thread-per-connection is easy to understand but traditional platform threads consume resources. Java NIO provides nonblocking channels and selectors; virtual threads can make blocking-style code scale more conveniently in suitable workloads. Neither approach removes the need for timeouts, bounded work and application framing.

**Trade-off:** NIO exposes more state-machine complexity; blocking APIs are simple but must manage concurrency.

## Executable example

```java
// Save as EchoDemo.java; run with java EchoDemo.java (Java 11+).
import java.net.*;
import java.io.*;
public class EchoDemo {
  public static void main(String[] args) throws Exception {
    try (var server = new ServerSocket(0, 1, InetAddress.getLoopbackAddress());
         var client = new Socket(InetAddress.getLoopbackAddress(), server.getLocalPort());
         var peer = server.accept()) {
      client.getOutputStream().write(42);
      if (peer.getInputStream().read() != 42) throw new AssertionError();
      System.out.println("received 42");
    }
  }
}
```

## Exam practice

Does Java Socket preserve write boundaries? **Answer:** no. When is a datagram socket useful? **Answer:** when datagram semantics or application-controlled recovery are desired.

## Edition history: why it was removed, and what replaced it

Java socket-programming material was retired in the sixth edition. Python became the teaching vehicle for socket examples; this is a pedagogical change, not a replacement of Java networking in production. Java networking, NIO and virtual threads remain supported. See [Java Socket API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/Socket.html).

**Edition evidence:** [Authors' retired material list](https://gaia.cs.umass.edu/kurose_ross/retired.php). The stated general editorial motivation is to keep the book current and manageable. Technology comparisons above are independent engineering context, not claims about the authors' private motivations.
