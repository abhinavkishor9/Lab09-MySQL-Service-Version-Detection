# Timeline 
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

