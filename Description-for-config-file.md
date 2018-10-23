Welcome to the SimpleImapFilter wiki!<br>
<br>
<br>
<i>Description for config file (which is the first parameter of jar file):</i><br>
<br>
#Description of available options<br>
#SERVERNAME = defined name for server which also needed to be activated unter activeServers<br>
#RULENO = Consecutive number for sequence of server rules (some kind of integer id)<br>
<br>
#activeServers = SERVERNAME  (more than one servers should be comma separated)<br>
<br>
#SERVERNAME.active = true / false<br>
#SERVERNAME.host = DNS hostname ot ip address of IMAP server<br>
#SERVERNAME.port = port of IMAP server  (mostly 143 or 993, first SSL will be tried and then TLS and then unencrypted)<br>
#SERVERNAME.username = IMAP USERNAME<br>
#SERVERNAME.password = IMAP PASSWORD<br>
<br>
#SERVERNAME.rule.RULENO.active = true / false<br>
#SERVERNAME.rule.RULENO.action = Move / Delete<br>
#SERVERNAME.rule.RULENO.name = Speaking name for this rule<br>
#SERVERNAME.rule.RULENO.searchField = Subject / From / To<br>
#SERVERNAME.rule.RULENO.searchText = Text which should be contained by searchField<br>
#SERVERNAME.rule.RULENO.destFolder = Destination folder if message should be moved (for deletion not needed)<br>
