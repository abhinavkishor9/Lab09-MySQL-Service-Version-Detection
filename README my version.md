# Lab09-MySQL-Service-Version-Detection
## Overview
### 1. Introduction to MySQL

MySQL is a relational database management system (RDBMS).

It stores and organizes information in databases, which contain tables made up of rows and columns.

Applications commonly use MySQL to store information such as:

- User account details.
- Product and inventory information.
- Website content.
- Transaction records.
- Application configuration data.

A web application may communicate with a MySQL server to retrieve, insert, update, or delete database records.

### 2. MySQL Network Communication

MySQL commonly uses TCP port 3306 for client-server communication.

A MySQL client establishes a TCP connection to the database server before exchanging database protocol messages.

The server normally begins communication by sending an initial handshake packet.

This handshake can contain information such as:

- Server version string.
- Connection-related information.
- Protocol capabilities.
- Authentication-related information.

For this lab, we are interested in identifying version information during initial service communication.

### 3. What Is MySQL Service Version Detection?

MySQL service version detection is the process of identifying the database software and version information disclosed by a MySQL server.

A scanner attempts to connect to the database service and examine the information returned during the initial protocol communication.

This information can help a security analyst understand which database service is exposed.

### 4. Why Is MySQL Version Detection Important?

Database services may store sensitive application information.

Identifying the software version helps security analysts determine whether additional vulnerability research or configuration assessment is necessary.

Version detection can help identify:

- Database software implementation.
- Server version information.
- Potentially outdated installations.
- Exposed database services.
- Information useful for vulnerability research.

However, a version string alone does not establish that the database is vulnerable or that unauthorized access is possible.

### 5. Metasploit MySQL Version Enumeration Module

Metasploit provides an auxiliary scanner for identifying MySQL server versions:

`auxiliary/scanner/mysql/mysql_version`

The module is named:

`MySQL Server Version Enumeration`

Its purpose is to enumerate the version of MySQL servers.

The module attempts to communicate with the target's MySQL service and obtain version information.

It is a service-identification module, not a database exploitation module.

### 6. Important Module Options

| Option | Purpose |
|---|---|
| RHOSTS | Specifies the target IP address or addresses |
| RPORT | Specifies the MySQL service port |
| THREADS | Controls the number of concurrent scanning threads |
| SESSION | Specifies an existing session when using session-based operation |

The commonly used MySQL port is:

`3306`

The actual module options should always be reviewed using:

`show options`

### 7. Understanding MySQL Scanner Results

#### Successful version detection

When the scanner establishes communication with the MySQL service, it may retrieve a server version string.

This information can be documented as a service-identification observation.

#### Connection timeout

A timeout means that the scanner did not establish the required connection within the configured timeout period.

Possible areas for investigation may include:

- Service availability.
- Network connectivity to the specific TCP port.
- Firewall or filtering behavior.
- Service response behavior.
- Connection-related issues.

The exact cause must be established through additional evidence.

#### Scanner completion

A scanner may report that it has completed processing a target even when the connection attempt fails.

Execution completion is not equivalent to successful version identification.

### 8. Difference Between ICMP and TCP Connectivity

ICMP and TCP are separate network communication mechanisms.

#### ICMP connectivity

A successful ping indicates that the target responded to an ICMP echo request.

#### TCP connectivity

A successful TCP connection requires the target service to accept the connection on the specified port.

For example, a system may respond to ping while TCP port 3306 is unavailable or not responding.

Therefore, successful ICMP connectivity does not prove that a MySQL service is reachable.

### 9. Application to This Lab

During Lab 02, the Metasploit TCP port scanner reported TCP port 3306 as open on the Metasploitable 2 target.

Lab 09 used the following module:

`auxiliary/scanner/mysql/mysql_version`

The target was:

`192.168.174.129`

The configured service port was:

`3306`

The scanner attempted to connect but returned:

`The connection to 192.168.174.129:3306 timed out`

No MySQL banner or version information was obtained.

This result demonstrates the difference between basic network reachability and successful database service communication.

### 10. Conclusion

MySQL service version detection is a reconnaissance activity used to identify database software information exposed by a remote service.

Metasploit's MySQL version enumeration module provides a method for collecting this information.

The important analytical principle is that version identification requires successful communication with the database service.

A successful ping does not establish TCP connectivity, and a scanner completion message does not prove that version information was obtained.

All findings must be documented according to the actual scanner response.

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

## Lab Objectives

### Primary Objective

To examine an exposed MySQL database service and attempt to identify its server version using Metasploit's auxiliary scanning capabilities.

### Technical Objectives

1. Understand the purpose of MySQL as a relational database management system.
2. Identify the significance of TCP port 3306.
3. Understand the initial communication process between a MySQL client and server.
4. Understand how database version information can be disclosed through a service handshake.
5. Navigate Metasploit's MySQL Server Version Enumeration module.
6. Examine the module's configuration options.
7. Configure the target IP address and database service port.
8. Execute a MySQL version detection attempt.
9. Interpret successful version identification or connection errors.
10. Understand the distinction between Metasploit's database and the target's MySQL service.

### Analytical Objectives

- Distinguish ICMP reachability from TCP service connectivity.
- Understand why a connection timeout prevents version identification.
- Recognize the difference between scanner execution and successful information retrieval.
- Compare current scanner observations with earlier reconnaissance results.
- Preserve exact connection errors as investigation evidence.
- Avoid assuming a specific MySQL version when no banner is returned.
- Identify possible areas for further troubleshooting without inventing a cause.
- Separate service identification from database authentication and access.

### Investigation Outcome

Perform a controlled MySQL version detection attempt against the designated Metasploitable 2 target.

Evaluate whether the target accepts a TCP connection on port 3306 and returns database version information.

If the connection fails, document the exact error and distinguish it from the successful or unsuccessful ICMP connectivity test.

The assessment must remain limited to service identification. Authentication attacks, database enumeration, SQL queries, database dumping, exploitation, and post-exploitation are outside the scope of this lab.

## Lab Scenario

### Background

During an earlier network reconnaissance exercise, a Metasploitable 2 virtual machine was reported to expose TCP port 3306.

This port is commonly associated with MySQL database communication. However, identifying an open port does not independently establish which database software is running or what version information the service discloses.

Further service identification is required to examine the database service.

### Investigation Scenario

As part of a controlled security assessment, a security analyst is tasked with identifying the database service exposed by the Metasploitable 2 target.

The analyst uses Ubuntu WSL to communicate with the target virtual machine hosted in VMware.

After verifying ICMP connectivity and checking Metasploit's database status, the analyst selects the MySQL Server Version Enumeration auxiliary module.

The module is configured for the target IP address and TCP port 3306.

The scanner is then executed to determine whether the database service responds and discloses its version information.

### Investigation Tasks

The analyst will:

- Verify the target IP address.
- Confirm basic network reachability from Ubuntu WSL.
- Review the MySQL version enumeration module.
- Examine the available configuration options.
- Configure the target IP address and database port.
- Execute the version detection scan.
- Examine any returned MySQL banner or connection error.
- Compare the result with the earlier Lab 02 port-scan observation.
- Document confirmed findings and remaining uncertainties.

### Assessment Boundaries

The exercise is restricted to MySQL service identification and version detection.

No database authentication, password guessing, credential attacks, SQL queries, database enumeration, database dumping, file access, exploitation, or post-exploitation will be performed.

The analyst must distinguish between ICMP reachability, TCP connection availability, scanner execution, and successful version identification.

If the scanner times out, the analyst must preserve the exact error and avoid assuming that the target has no MySQL installation.

### Expected Outcome

The analyst is expected to produce an investigation record containing the scanner configuration, the actual response from the target, and an evidence-based assessment of whether MySQL version information was obtained.

Where a connection timeout occurs, the investigation should explain the difference between successful ping responses and unsuccessful TCP service communication.

The final assessment must identify what was confirmed, what was not established, and which questions require further investigation.

This exercise provides practical experience in database service reconnaissance and network-level troubleshooting.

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

