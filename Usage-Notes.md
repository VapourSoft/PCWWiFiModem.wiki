# Connections

## Connection Types

* No telnet ( ATNET0  / dial prefix: - )
  * Data is sent between the server and the PCW without any modification

* Real telnet ( ATNET1 / dial prefix: = )
  * Telnet protocol commands are both sent and interpreted.  A null byte is added to outgoing CRs and stripped from incoming CRs

* Fake telnet ( ATNET2 / dial prefix: + )
  * Telnet protocol commands are both sent and interpreted.  

If during a connection you see double echoing of your keystrokes, it is likely that you are connected using either Real or Fake telnet to a server that does not support telnet commands.  In this case, try connecting with "No telnet"

## Remote login to PCW 
_How to log into your PCW using telnet from any machine_
<br>Coming soon ...