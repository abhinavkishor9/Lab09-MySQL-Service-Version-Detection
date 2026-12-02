
# Troubleshooting Notes – Lab 09: MySQL Service Version Detection

## 1. Overview

This document records the environment checks, startup warnings, database connection status, module configuration, and connection timeout encountered during MySQL version detection against Metasploitable 2.

The lab was performed using Ubuntu WSL, VMware Workstation, Metasploitable 2, and Metasploit Framework.

## 2. Target Network Verification

### Observation

The target was tested from Ubuntu WSL using:

`ping -c 4 192.168.174.129`

### Result

- Four packets transmitted.
- Four packets received.
- Zero percent packet loss.
- Average response time: 1.096 ms.

### Conclusion

The target was reachable through ICMP.

However, this test did not establish TCP connectivity to port 3306.

## 3. Metasploit Startup Warnings

### Observation

When `msfconsole` was launched, Ruby displayed warnings involving unresolved or ambiguous gem specifications.

The affected gems were:

- `base64`
- `logger`

Multiple installed versions were listed.

### Result

Despite the warnings:

- Metasploit started successfully.
- The console displayed version `6.5.12-dev-`.
- The existing database was found during startup.
- PostgreSQL connectivity was confirmed.
- The MySQL version detection module loaded.
- The scanner executed against the configured target.

### Conclusion

The Ruby warnings were non-blocking during this lab.

No gem cleanup, package modification, or Ruby environment changes were required.

**Troubleshooting lesson:** Do not modify installed gems merely because a warning appears. First determine whether it causes an actual operational problem.

## 4. PostgreSQL Database Connectivity

### Observation

During Metasploit startup, the following message appeared:

`Existing database found, attempting to start it`

### Validation

The database connection was checked using:

`db_status`

### Result

`Connected to msf. Connection type: postgresql.`

### Conclusion

PostgreSQL was connected to Metasploit during the session.

This database is Metasploit's own database and is separate from the target's MySQL service.

## 5. MySQL Version Detection Module

### Observation

The following module was selected:

`auxiliary/scanner/mysql/mysql_version`

Module information was reviewed using:

`info`

The module description indicated that it enumerates MySQL server versions.

### Result

The module loaded successfully.

The available settings were displayed using:

`show options`

### Conclusion

No module-loading failure occurred.

## 6. Module Configuration

### Observation

The initial module options showed:

- RHOSTS was empty.
- RPORT was 3306.
- THREADS was 1.

### Actions

The target was configured:

`set RHOSTS 192.168.174.129`

The MySQL port was configured:

`set RPORT 3306`

The thread count was configured:

`set THREADS 1`

### Validation

The options were reviewed again using:

`show options`

### Result

| Option | Final value |
|---|---|
| RHOSTS | 192.168.174.129 |
| RPORT | 3306 |
| THREADS | 1 |

### Conclusion

The module configuration matched the intended target and MySQL service port.

No explicit database credentials were configured.

## 7. MySQL Connection Timeout

### Observation

When the module was executed using:

`run`

The scanner returned:

`The connection to 192.168.174.129:3306 timed out`

It subsequently reported:

`Scanned 1 of 1 hosts (100% complete)`

### Interpretation

The scanner attempted to establish a connection with the target's MySQL service but did not receive a response within the configured timeout period.

The execution-completion message does not establish that the MySQL service was contacted successfully.

### Conclusion

The MySQL version enumeration attempt was unsuccessful.

No version or server banner was collected.

## 8. Difference Between Ping and TCP Service Connectivity

### Observation

The ping test succeeded:

- Four packets received.
- Zero percent packet loss.

However, the MySQL scanner timed out when attempting TCP port 3306.

### Interpretation

ICMP echo requests and TCP connection attempts use different network mechanisms.

A target can respond to ping while a particular TCP port is unavailable, filtered, or otherwise failing to respond.

### Troubleshooting lesson

Do not use successful ping responses as proof that a database service is accepting TCP connections.

## 9. Comparison with Lab 02

### Previous Observation

During Lab 02, the TCP port scanner reported TCP port 3306 as open on:

`192.168.174.129`

### Current Observation

During Lab 09, the MySQL version scanner timed out while connecting to the same target and port.

### Interpretation

The results differ and should be investigated.

The timeout does not establish whether the database service stopped, whether network filtering changed, or whether another connection-related issue occurred.

### Possible Follow-Up Checks

The following checks were not performed as part of the recorded scan:

- Check whether MySQL is currently running on Metasploitable 2.
- Examine whether TCP port 3306 is listening on the target.
- Test TCP connectivity independently from Ubuntu WSL.
- Review whether the service is bound to the target's network interface.
- Examine whether any network filtering affects the connection.
- Repeat the version scan after confirming TCP service availability.

These are possible diagnostic steps, not confirmed findings or explanations for the timeout.

## 10. Issues That Did Not Occur

The following problems were not encountered:

- Target ICMP connectivity failure.
- Metasploit startup failure.
- PostgreSQL connection failure.
- MySQL module loading failure.
- Missing target IP configuration.
- Scanner process termination.

The actual problem occurred during the TCP connection attempt to the target's MySQL service.

## 11. Final Status

| Component | Status |
|---|---|
| Metasploitable VM | Running |
| Target IP | 192.168.174.129 |
| WSL-to-target ICMP connectivity | Successful |
| Metasploit startup | Successful |
| PostgreSQL connection | Successful |
| MySQL module selection | Successful |
| Target configuration | Successful |
| TCP connection to port 3306 | Timed out |
| MySQL banner collection | Unsuccessful |
| Version identification | Unsuccessful |
| Scanner execution | Completed with timeout |

## 12. Key Takeaway

The MySQL version scan did not retrieve a server banner because its TCP connection attempt timed out.

The target remained reachable through ICMP, and Metasploit's own PostgreSQL database was connected.

The difference between the earlier Lab 02 open-port result and the current timeout remains unresolved.

Troubleshooting should therefore focus on TCP service availability and the target's MySQL service state before attempting to interpret or validate any database version.
