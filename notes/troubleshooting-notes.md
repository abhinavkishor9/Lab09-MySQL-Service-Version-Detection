
# Investigation Notes – Lab 09: MySQL Service Version Detection

## 1. Investigation Summary

This investigation attempted to identify the MySQL server version exposed by a Metasploitable 2 virtual machine using the Metasploit Framework.

During Lab 02, TCP port 3306 was reported as open during network reconnaissance. Lab 09 focused on obtaining MySQL version information through the initial communication with the database service.

The Metasploit auxiliary module `auxiliary/scanner/mysql/mysql_version` was selected and configured for the target.

The target responded successfully to ICMP requests, and Metasploit's PostgreSQL connection was active.

However, the MySQL scanner returned a connection timeout when attempting to connect to TCP port 3306. No database banner or version information was obtained.

## 2. Target Information

| Attribute | Observed Value |
|---|---|
| Target system | Metasploitable 2 |
| Target IP | 192.168.174.129 |
| Network interface | eth0 |
| Target service under assessment | MySQL |
| Target port | TCP 3306 |
| Attacker environment | Ubuntu WSL |

The target IP was used based on the established Metasploitable 2 lab configuration.

## 3. Network Connectivity Validation

From Ubuntu WSL, the following command was executed:

`ping -c 4 192.168.174.129`

### Result

| Metric | Result |
|---|---|
| Packets transmitted | 4 |
| Packets received | 4 |
| Packet loss | 0% |
| Minimum RTT | 0.866 ms |
| Average RTT | 1.096 ms |
| Maximum RTT | 1.480 ms |

### Observation

All four ICMP echo requests received responses from the target.

This confirmed network-level reachability between Ubuntu WSL and Metasploitable 2 at the time of testing.

### Limitation

ICMP reachability does not establish that TCP port 3306 is accessible.

## 4. Metasploit Environment Validation

Metasploit was launched using:

`msfconsole`

The console reported:

- Metasploit version: `6.5.12-dev-`
- Existing database found during startup.
- Ruby gem warnings involving `base64` and `logger`.

The database connection was checked using:

`db_status`

### Result

`Connected to msf. Connection type: postgresql.`

### Observation

Metasploit started successfully, and PostgreSQL connectivity was confirmed.

The Ruby gem warnings did not prevent the console from launching or the MySQL scanner from executing.

## 5. Module Selection

The following module was selected:

`use auxiliary/scanner/mysql/mysql_version`

Module information was reviewed using:

`info`

### Module Details

| Attribute | Value |
|---|---|
| Module name | MySQL Server Version Enumeration |
| Module path | auxiliary/scanner/mysql/mysql_version |
| Module category | Auxiliary scanner |
| Purpose | Enumerates the version of MySQL servers |
| Module rank | Normal |
| Check supported | No |

The module description identifies its purpose as enumerating the version of MySQL servers.

## 6. Module Configuration

The available options were reviewed using:

`show options`

The target was configured using:

`set RHOSTS 192.168.174.129`

The following settings were applied:

| Option | Configured value | Purpose |
|---|---|---|
| RHOSTS | 192.168.174.129 | Target IP address |
| RPORT | 3306 | MySQL service port |
| THREADS | 1 | Scanning concurrency |

The port was explicitly configured using:

`set RPORT 3306`

The thread count was configured using:

`set THREADS 1`

The final configuration was reviewed using:

`show options`

### Final Configuration

| Option | Final value |
|---|---|
| RHOSTS | 192.168.174.129 |
| RPORT | 3306 |
| THREADS | 1 |

No MySQL username or password was supplied.

## 7. Scanner Execution

The module was executed using:

`run`

### Actual Output

```text
[-] 192.168.174.129:3306 - The connection to 192.168.174.129:3306 timed out
[*] 192.168.174.129:3306 - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

### Observation

The module attempted to connect to the target's MySQL service on TCP port 3306.

The connection attempt timed out.

The scanner subsequently reported that one of one hosts had been scanned and that module execution had completed.

No MySQL server banner or version string was returned.

## 8. Findings

### Finding 1 – Target Network Reachability

**Status:** Confirmed

The target responded to all four ICMP echo requests.

Packet loss was 0%.

This confirms that the target was reachable through ICMP during the test.

### Finding 2 – PostgreSQL Database Connection

**Status:** Confirmed

The `db_status` command returned:

`Connected to msf. Connection type: postgresql.`

Metasploit's own database was connected during the scan session.

This is separate from the MySQL service being examined on the target.

### Finding 3 – MySQL TCP Connection Timeout

**Status:** Confirmed

The scanner returned:

`The connection to 192.168.174.129:3306 timed out`

The module did not establish the connection required to retrieve MySQL version information.

The exact cause of the timeout was not established.

### Finding 4 – MySQL Version Information

**Status:** Not obtained

No MySQL version string or server banner was returned.

A specific MySQL version cannot be recorded as a finding from this exercise.

### Finding 5 – Scanner Execution Completion

**Status:** Confirmed

The scanner reported:

`Scanned 1 of 1 hosts (100% complete)`

This confirms that the module completed its execution cycle against the configured target.

It does not indicate that the MySQL service was successfully contacted or identified.

## 9. Comparison with Lab 02

During Lab 02 – Network Reconnaissance and Service Enumeration, TCP port 3306 was reported as open by the Metasploit TCP port scanner.

During Lab 09, the MySQL version scanner timed out when attempting to connect to the same target and port.

| Assessment | Result |
|---|---|
| Lab 02 TCP port scan | Port 3306 reported open |
| Lab 09 MySQL version scan | Connection timed out |
| Current MySQL version | Not identified |
| Explanation for difference | Not established |

### Interpretation

The two results should be retained as separate observations.

Possible areas for further investigation include:

- Whether the MySQL service is currently running.
- Whether TCP port 3306 is currently accepting connections.
- Whether the service is responding consistently.
- Whether network filtering or connection handling affects the scanner.
- Whether the earlier port-scan result can be reproduced.

These are investigation possibilities, not confirmed causes.

## 10. Evidence-Based Assessment

| Observation | Interpretation |
|---|---|
| Four successful ping replies | Target reachable through ICMP |
| PostgreSQL connected | Metasploit database available |
| RHOSTS configured | Correct target specified |
| RPORT set to 3306 | MySQL service port configured |
| THREADS set to 1 | Single-thread scan configured |
| TCP connection timed out | MySQL connection not established |
| No banner returned | MySQL version not identified |
| Scanner completed 1 of 1 hosts | Execution cycle completed |

### What Was Not Established

The investigation did not establish:

- That the target has no MySQL installation.
- That MySQL is permanently unavailable.
- That TCP port 3306 is currently closed.
- That a firewall is responsible for the timeout.
- That a MySQL version is vulnerable.
- That valid database credentials are available.
- That any database or table can be accessed.
- That unauthorized database access is possible.
- That exploitation would succeed.

## 11. Investigation Conclusion

The Metasploit MySQL Server Version Enumeration module was successfully loaded and configured for `192.168.174.129:3306`.

Network connectivity through ICMP was confirmed, and Metasploit's PostgreSQL database connection was active.

However, the scanner's TCP connection attempt timed out. No MySQL handshake banner or version information was obtained.

Lab 02 had previously reported TCP port 3306 as open, so the different result warrants further investigation.

The investigation therefore concludes that MySQL version identification was unsuccessful and the current availability of the target's MySQL service remains unverified.

## 12. Lessons Learned

- Verify target connectivity before service enumeration.
- Distinguish ICMP connectivity from TCP connectivity.
- Review module options before execution.
- Understand that version detection requires successful service communication.
- Record timeouts exactly as returned.
- Distinguish scanner completion from successful version identification.
- Compare new findings with earlier reconnaissance evidence.
- Avoid assuming that a timeout proves a port is closed.
- Keep the actual MySQL version unreported when no banner is received.
