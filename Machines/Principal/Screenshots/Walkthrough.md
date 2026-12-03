bypass → initial access → svc-deploy pivot → root):

Nmap command.png — initial scan launched
Nmap result -1 .png — scan results part 1
Nmap result - 2.png — scan results part 2
Nmap result- final.png — final/complete scan results
htpp-ip_8080-login.png — web app login page on port 8080
api-auth-jwks.png — discovering the JWKS/auth API endpoint
JWT repeater.png — sending JWT to repeater for tampering
correction in payload.png — fixing/adjusting the JWT payload
No space between bearer and payload.png — fixing the Bearer header format issue
Exploit worked.png — JWT exploit succeeds
Session storage.png — checking session storage (token placement)
Initial access to dashboard.png — authenticated into the app dashboard
SSH password .png — SSH password found/obtained
SSH User access compromised.png — low-priv SSH access achieved (user flag likely follows/precedes this)

— user flag here —

first look db with ss -lntp then ps -ef --forest to find java process.png — enumerating listening ports/processes to find the Java service
Find Java process running folder opt-principal.png — locating the Java app's working directory
Enumerate svc-deploy phase first find running ports and process.png — enumerating toward svc-deploy user
Enumeration of svc-deploy-user.png — identifying svc-deploy user details
Open dataseeder file from opt-prinicial app src since it has passwords.png — finding the DataSeeder file with creds
application.properties after finding passwords in appseeder from src-main-resources folder.png — confirming credentials in application.properties
SSH password was found in settings page in website.png — (alt/cross-reference) password also found via the website settings page
SSH on svc-deploy user access.png — SSH access gained as svc-deploy
SSH -t Generate key.png — generating SSH key (pty/key-based step for next pivot or persistence)
SSH Keygen -s.png — signing the key (likely for a CA-signed SSH cert privesc vector)
Rootaccess flag.png — root access obtained
Root flag.png — root flag captured
Final Exploit python code.png — final exploit script documented/saved
