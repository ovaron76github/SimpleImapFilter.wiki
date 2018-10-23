Welcome to the SimpleImapFilter wiki!


Description for config file (which is the first parameter of jar file):

`#Description of available options`

`#SERVERNAME = defined name for server which also needed to be activated unter activeServers`

`#RULENO = Consecutive number for sequence of server rules (some kind of integer id)`


`#activeServers = SERVERNAME  (more than one servers should be comma separated)`


`#SERVERNAME.active = true / false`

`#SERVERNAME.host = DNS hostname ot ip address of IMAP server`

`#SERVERNAME.port = port of IMAP server  (mostly 143 or 993, first SSL will be tried and then TLS and then unencrypted)`

`#SERVERNAME.username = IMAP USERNAME`

`#SERVERNAME.password = IMAP PASSWORD`


`#SERVERNAME.rule.RULENO.active = true / false`

`#SERVERNAME.rule.RULENO.action = Move / Delete`

`#SERVERNAME.rule.RULENO.name = Speaking name for this rule`

`#SERVERNAME.rule.RULENO.searchField = Subject / From / To`

`#SERVERNAME.rule.RULENO.searchText = Text which should be contained by searchField`

`#SERVERNAME.rule.RULENO.destFolder = Destination folder if message should be moved (for deletion not needed)`

