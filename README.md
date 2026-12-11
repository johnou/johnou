# Johno Crawford

As a Senior Software Architect with over 15 years of experience at Sulake, I collaborate with teams to design, develop, and optimise robust software solutions. With a strong foundation in Java and security, my work focuses on creating scalable and secure systems to drive organisational success.

Passionate about tackling complex challenges, I strive to deliver innovative solutions and enhance system performance. My contributions support Sulake's goals in building reliable, efficient, and secure technology infrastructure.

## OPEN SOURCE

Contributed to [Netty](https://github.com/netty/netty/pulls?q=is%3Apr+author%3Ajohnou), [Redisson](https://github.com/redisson/redisson/pulls?q=is%3Apr+author%3Ajohnou), [Hibernate](https://github.com/hibernate/hibernate-orm/pulls?q=is%3Apr+author%3Ajohnou) and [Spring Data MongoDB](https://github.com/spring-projects/spring-data-mongodb/pulls?q=is%3Apr+author%3Ajohnou).

[Browse my upstream pull requests](https://github.com/search?q=is%3Apr+author%3Ajohnou+-user%3Ajohnou&type=pullrequests)

### Selected patches

| Project | Contribution |
| --- | --- |
| [Open Vulnerability CLI](https://github.com/jeremylong/open-vulnerability-cli/pulls?q=is%3Apr+author%3Ajohnou) | NVD mirror updates used excessive memory. I changed the updater to stream records from disk, and it completed a test with 120,000 synthetic CVE records. [PR #409](https://github.com/jeremylong/open-vulnerability-cli/pull/409) |
| [Apache Commons DBCP](https://github.com/apache/commons-dbcp/pulls?q=is%3Apr+author%3Ajohnou) | Let applications specify which SQL states are nonfatal so the pool keeps healthy connections. [PR #421](https://github.com/apache/commons-dbcp/pull/421) |
| [HikariCP](https://github.com/brettwooldridge/HikariCP/pulls?q=is%3Apr+author%3Ajohnou) | Fixed how the pool reads SQL states and error codes from chained exceptions when deciding whether to evict a connection. [PR #724](https://github.com/brettwooldridge/HikariCP/pull/724) |
| [OGNL](https://github.com/orphan-oss/ognl/pulls?q=is%3Apr+author%3Ajohnou) | Fixed a race in method lookup that could return `null` for a method that exists. [3.0.6 release notes](https://github.com/orphan-oss/ognl/blob/main/docs/VersionNotes.md#release-notes---version-306) |
| [Apache Log4j](https://github.com/search?q=repo%3Aapache%2Flogging-log4j2+author%3Ajohnou&type=commits) | Fixed a `NoClassDefFoundError` that could occur during shutdown. [LOG4J2-1642](https://github.com/apache/logging-log4j2/commit/bdac7f223b41dfbbf204ca924d08e6ed86c76769) |

### Jenkins

In [Jenkins core](https://github.com/jenkinsci/jenkins/pulls?q=is%3Apr+author%3Ajohnou), I fixed SCM polling threads that could keep the JVM alive during shutdown. [PR #4805](https://github.com/jenkinsci/jenkins/pull/4805)

| Plugin | Merged contribution |
| --- | --- |
| [GitHub](https://github.com/jenkinsci/github-plugin/pulls?q=is%3Apr+author%3Ajohnou) | Made the server URL configurable so jobs could connect to GitHub Enterprise. [PR #22](https://github.com/jenkinsci/github-plugin/pull/22) |
| [Jira](https://github.com/jenkinsci/jira-plugin/pulls?q=is%3Apr+author%3Ajohnou) | Let each job choose the issue type, priority and workflow action to take after a successful build. [PR #112](https://github.com/jenkinsci/jira-plugin/pull/112) |
| [Subversion](https://github.com/jenkinsci/subversion-plugin/pulls?q=is%3Apr+author%3Ajohnou) | Added an option to clean up working copies left locked after an interrupted operation. [PR #350](https://github.com/jenkinsci/subversion-plugin/pull/350) |
| [PagerDuty](https://github.com/jenkinsci/pagerduty-plugin/pulls?q=is%3Apr+author%3Ajohnou) | Fixed a thread leak that could exhaust Jenkins memory after repeated notifications. [PR #24](https://github.com/jenkinsci/pagerduty-plugin/pull/24) |

### Security reports

- Reported a packet validation flaw in Netty's `SslHandler` that could crash applications using a native SSL engine. [CVE-2025-24970](https://github.com/netty/netty/security/advisories/GHSA-4g8c-wm8x-jfhw)
- Reported and patched a denial-of-service flaw in Apache Struts request parameter handling. [CVE-2012-4387](https://cwiki.apache.org/confluence/spaces/WW/pages/30146794/S2-011)

### Embedded systems

I like tinkering with embedded systems. I wrote a [dynamic DNS client for the ESP32](https://github.com/johnou/ddns-client-esp32) and fixed a build error in [Anduril](https://github.com/ToyKeeper/anduril/pulls?q=is%3Apr+author%3Ajohnou) flashlight firmware when Simple UI was disabled. [Anduril commit](https://github.com/ToyKeeper/anduril/commit/a0e30ffa692740a8f3a1df66904597fa7c8d6431)
