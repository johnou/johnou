# Johno Crawford

I'm a Senior Software Architect at Sulake, where I help build and run Habbo. I specialise in Java, distributed systems, performance optimisation and application security.

I particularly enjoy tracking down difficult bugs, whether they're in our own code or somewhere deep in a dependency.

## Open source

Some well-known projects I've contributed to include [Netty](https://github.com/netty/netty/pulls?q=is%3Apr+author%3Ajohnou), [Redisson](https://github.com/redisson/redisson/pulls?q=is%3Apr+author%3Ajohnou), [Hibernate](https://github.com/hibernate/hibernate-orm/pulls?q=is%3Apr+author%3Ajohnou), [Spring Data MongoDB](https://github.com/spring-projects/spring-data-mongodb/pulls?q=is%3Apr+author%3Ajohnou), [Atomix](https://github.com/atomix/atomix/pulls?q=is%3Apr+author%3Ajohnou) and [Orbit](https://github.com/orbit/orbit/pulls?q=is%3Apr+author%3Ajohnou).

[Browse my upstream pull requests](https://github.com/search?q=is%3Apr+author%3Ajohnou+-user%3Ajohnou&type=pullrequests)

### Security reports

- Reported a packet validation flaw in Netty's `SslHandler` that could crash applications using a native SSL engine. [Netty advisory](https://github.com/netty/netty/security/advisories/GHSA-4g8c-wm8x-jfhw)
- Reported and patched a denial-of-service flaw in Apache Struts request parameter handling. [Struts advisory](https://cwiki.apache.org/confluence/spaces/WW/pages/30146794/S2-011)

### Selected patches

| Project | Contribution |
| --- | --- |
| [MySQL Connector/J](https://github.com/mysql/mysql-connector-j/pulls?q=is%3Apr+author%3Ajohnou) | Reduced garbage collection pressure by eliminating a string allocation on every server-side prepared statement cache lookup. [Pull request](https://github.com/mysql/mysql-connector-j/pull/25) · [Release notes](https://dev.mysql.com/blog-archive/mysql-connectorj-5-1-45-has-been-released/) |
| [Open Vulnerability CLI](https://github.com/jeremylong/open-vulnerability-cli/pulls?q=is%3Apr+author%3Ajohnou) | Reduced memory use during NVD mirror updates by streaming cached CVE records from disk. [Pull request](https://github.com/jeremylong/open-vulnerability-cli/pull/409) |
| [Apache Commons DBCP](https://github.com/apache/commons-dbcp/pulls?q=is%3Apr+author%3Ajohnou) | Let applications specify which SQL states are nonfatal so the pool keeps healthy connections. [Pull request](https://github.com/apache/commons-dbcp/pull/421) |
| [HikariCP](https://github.com/brettwooldridge/HikariCP/pulls?q=is%3Apr+author%3Ajohnou) | Fixed how the pool reads SQL states and error codes from chained exceptions when deciding whether to evict a connection. [Pull request](https://github.com/brettwooldridge/HikariCP/pull/724) |
| [OGNL](https://github.com/orphan-oss/ognl/pulls?q=is%3Apr+author%3Ajohnou) | Fixed a race in method lookup that could return `null` for a method that exists. [Release notes](https://github.com/orphan-oss/ognl/blob/main/docs/VersionNotes.md#release-notes---version-306) |
| [Apache Log4j](https://github.com/search?q=repo%3Aapache%2Flogging-log4j2+author%3Ajohnou&type=commits) | Fixed a `NoClassDefFoundError` that could occur during shutdown. [Commit](https://github.com/apache/logging-log4j2/commit/bdac7f223b41dfbbf204ca924d08e6ed86c76769) |

### Jenkins

In [Jenkins core](https://github.com/jenkinsci/jenkins/pulls?q=is%3Apr+author%3Ajohnou), I fixed SCM polling threads that could keep the JVM alive during shutdown. [Pull request](https://github.com/jenkinsci/jenkins/pull/4805)

| Plugin | Merged contribution |
| --- | --- |
| [GitHub](https://github.com/jenkinsci/github-plugin/pulls?q=is%3Apr+author%3Ajohnou) | Made the server URL configurable so jobs could connect to GitHub Enterprise. [Pull request](https://github.com/jenkinsci/github-plugin/pull/22) |
| [Jira](https://github.com/jenkinsci/jira-plugin/pulls?q=is%3Apr+author%3Ajohnou) | Let each job choose the issue type, priority and workflow action to take after a successful build. [Pull request](https://github.com/jenkinsci/jira-plugin/pull/112) |
| [Subversion](https://github.com/jenkinsci/subversion-plugin/pulls?q=is%3Apr+author%3Ajohnou) | Added an option to clean up working copies left locked after an interrupted operation. [Pull request](https://github.com/jenkinsci/subversion-plugin/pull/350) |
| [PagerDuty](https://github.com/jenkinsci/pagerduty-plugin/pulls?q=is%3Apr+author%3Ajohnou) | Fixed a thread leak that could exhaust Jenkins memory after repeated notifications. [Pull request](https://github.com/jenkinsci/pagerduty-plugin/pull/24) |

## Embedded systems

I enjoy tinkering with embedded systems and have contributed to [Anduril](https://github.com/ToyKeeper/anduril/commit/a0e30ffa692740a8f3a1df66904597fa7c8d6431), open source firmware for flashlights.

I've also written a [dynamic DNS client for the ESP32](https://github.com/johnou/ddns-client-esp32) and maintained a [custom Linux kernel build for the Netgear Stora NAS](https://github.com/johnou/debian_stora_kernel).
