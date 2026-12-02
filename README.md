# Lab 09 – MySQL Service Version Detection
## Overview

This lab focuses on identifying the MySQL database service exposed by a Metasploitable 2 virtual machine using the Metasploit Framework.

During Lab 02 – Network Reconnaissance and Service Enumeration, TCP port 3306 was reported as open on the target. Lab 09 builds on that observation by attempting to identify the MySQL server version through its initial service communication.

The Metasploit auxiliary module `auxiliary/scanner/mysql/mysql_version` was selected and configured for the target.

The target responded successfully to ICMP requests, and Metasploit's PostgreSQL database connection was active. However, the MySQL scanner returned a connection timeout when attempting to connect to TCP port 3306.

The scanner completed its execution cycle against one target, but no MySQL banner or version information was obtained.

The exercise therefore documents an unsuccessful version-identification attempt and the difference between ICMP reachability and TCP service connectivity.

## Lab Environment

| Component | Details |
|---|---|
| Attacker environment | Ubuntu 24.04 under WSL |
| Target | Metasploitable 2 |
| Target IP | 192.168.174.129 |
| Target network interface | eth0 |
| Framework | Metasploit Framework |
| Metasploit version | 6.5.12-dev- |
| Metasploit database | PostgreSQL connected |
| Auxiliary module | auxiliary/scanner/mysql/mysql_version |
| Target service | MySQL |
| Target port | TCP 3306 |

## Objectives

- Understand the purpose of MySQL as a relational database management system.
- Identify the significance of TCP port 3306.
- Understand MySQL server version detection.
- Use Metasploit's MySQL version enumeration module.
- Configure the target and database service port.
- Execute a MySQL version detection attempt.
- Interpret connection timeouts and unsuccessful enumeration.
- Distinguish ICMP reachability from TCP service availability.
- Document findings without assuming a database version or vulnerability.

## Activities Performed

1. Verified network connectivity from Ubuntu WSL using `ping`.
2. Launched Metasploit Framework.
3. Checked PostgreSQL connectivity using `db_status`.
4. Selected `auxiliary/scanner/mysql/mysql_version`.
5. Reviewed module information using `info`.
6. Examined available options using `show options`.
7. Configured `RHOSTS` with the target IP.
8. Configured `RPORT` as 3306.
9. Set the scanning thread count to 1.
10. Reviewed the final configuration.
11. Executed the MySQL version scanner.
12. Examined the returned connection timeout.
13. Documented the unsuccessful version-identification attempt.

## Module Configuration

| Option | Configured value |
|---|---|
| RHOSTS | 192.168.174.129 |
| RPORT | 3306 |
| THREADS | 1 |

No explicit MySQL username or password was supplied.

## Execution Result

The scanner was executed using:

`run`

The actual output was:

```text
[-] 192.168.174.129:3306 - The connection to 192.168.174.129:3306 timed out
[*] 192.168.174.129:3306 - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

## Key Findings

| Finding | Result |
|---|---|
| Target connectivity through ICMP | Successful |
| Metasploit startup | Successful |
| PostgreSQL connection | Successful |
| Module selection | Successful |
| Target configuration | Successful |
| MySQL TCP connection attempt | Timed out |
| MySQL banner | Not obtained |
| MySQL version | Not identified |
| Scanner execution cycle | Completed |

## Analysis

The target responded successfully to all four ICMP echo requests, confirming basic network reachability.

Metasploit also started successfully, and its PostgreSQL database connection was active.

The MySQL version scanner was configured for `192.168.174.129:3306`, but the connection attempt timed out.

This is important because ICMP connectivity and TCP service connectivity are separate tests. A successful ping does not establish that a MySQL service is currently reachable over TCP port 3306.

Lab 02 previously reported TCP port 3306 as open. The timeout observed in Lab 09 therefore represents a difference that requires further investigation.

The available output does not establish whether the cause was service availability, filtering, network behavior, or another connection-related issue.

No MySQL version information was returned.

## Scope and Limitations

This lab was restricted to MySQL service version detection.

The following activities were not performed:

- MySQL authentication.
- Password guessing or brute-force attacks.
- Credential testing.
- Database enumeration.
- SQL queries.
- Database dumping.
- Table or record access.
- File access or modification.
- Exploitation.
- Payload execution.
- Session creation.
- Post-exploitation.

The assessment did not establish whether a MySQL server was accepting TCP connections during this scan.

## Conclusion

The Metasploit MySQL Server Version Enumeration module was successfully selected and configured for the Metasploitable 2 target at `192.168.174.129:3306`.

However, the connection attempt timed out, and no MySQL banner or version information was returned.

Although ICMP connectivity was successful, TCP connectivity to the configured database port was not established by the scanner.

The exercise demonstrates the importance of separating network reachability, TCP service availability, and successful service identification.

Further investigation is required to understand the difference between the earlier Lab 02 port-scan result and the timeout observed in this lab.

## Tools Used

- Metasploit Framework
- Ubuntu 24.04 under WSL
- Metasploitable 2
- VMware Workstation
- PostgreSQL database

## Key Learning

A successful ping does not guarantee that a TCP service is reachable. MySQL version detection requires the scanner to establish communication with the database service before it can retrieve version information. A timeout must be recorded as an unsuccessful connection attempt, not as proof that the database does not exist.
