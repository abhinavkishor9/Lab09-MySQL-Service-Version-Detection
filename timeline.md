
# Timeline – Lab 09: MySQL Service Version Detection

## Investigation Timeline

| Sequence | Activity | Result |
|---|---|---|
| 1 | Used the established Metasploitable 2 target address | Target IP `192.168.174.129` |
| 2 | Executed `ping -c 4 192.168.174.129` from Ubuntu WSL | Four responses received; 0% packet loss |
| 3 | Launched `msfconsole` | Metasploit console started |
| 4 | Checked database using `db_status` | PostgreSQL connection confirmed |
| 5 | Selected `auxiliary/scanner/mysql/mysql_version` | MySQL Server Version Enumeration module loaded |
| 6 | Reviewed module information using `info` | Module purpose examined |
| 7 | Reviewed module settings using `show options` | Available configuration examined |
| 8 | Configured `RHOSTS` | Target set to `192.168.174.129` |
| 9 | Configured `RPORT` | MySQL port set to 3306 |
| 10 | Configured `THREADS` | Thread count set to 1 |
| 11 | Reviewed final options | Target and port configuration verified |
| 12 | Executed `run` | MySQL version scan attempted |
| 13 | Reviewed scanner output | TCP connection timed out |
| 14 | Reviewed completion message | One of one hosts processed |
| 15 | Evaluated results | No MySQL banner or version obtained |
| 16 | Compared with Lab 02 | Earlier open-port observation identified for follow-up |
| 17 | Documented findings | Timeout and investigation limitations recorded |

## Key Observations

- The target responded to all four ICMP requests.
- Metasploit started despite non-blocking Ruby gem warnings.
- PostgreSQL database connectivity was confirmed.
- The MySQL version detection module loaded successfully.
- RHOSTS was configured as `192.168.174.129`.
- RPORT was configured as `3306`.
- THREADS was set to `1`.
- The TCP connection attempt timed out.
- No MySQL banner or version information was returned.
- The scanner completed its execution cycle against one target.
- Lab 02 had previously reported TCP port 3306 as open.
- The cause of the difference between the two observations remains unknown.

## Final Status

**Lab status:** Execution completed; version identification unsuccessful

**Assessment type:** MySQL service version detection

**Module:** auxiliary/scanner/mysql/mysql_version

**Target:** 192.168.174.129

**Target port:** TCP 3306

**Connection result:** Timed out

**MySQL banner:** Not obtained

**MySQL version:** Not identified

**Database authentication performed:** No

**Database queries performed:** No

**Exploitation performed:** No

**Post-exploitation performed:** No

**Conclusion:** The MySQL version scanner attempted to connect to the target but timed out. ICMP connectivity was successful, but TCP service connectivity was not established. The reason for the timeout remains unresolved.
