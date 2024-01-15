# PORTS

| Port  | Config |
| ------------- | ------------- |
| 3306  | `<Config Name="MYSQL_TCP_PORT" Target="3306" Default="3306" Mode="tcp" Description="MYSQL_TCP_PORT" Type="Port" Display="always" Required="true" Mask="false"/>`  |
| 25  | `<Config Name="SMTP_TCP_PORT" Target="25" Default="25" Mode="tcp" Description="25: SMTP - The default port for the Simple Mail Transfer Protocol, used to transfer email messages from source to destination between mail servers and used by end users to send email to a mail system." Type="Port" Display="always" Required="true" Mask="false"/>`  |
| 143  | `<Config Name="IMAP_STARTTLS_TCP_PORT" Target="143" Default="143" Mode="tcp" Description="143: IMAP STARTTLS - The default port for the Internet Message Access Protocol using STARTTLS connection, which is used to retrieve email messages from the server without the need to download them to the client; if STARTTLS connection is not available an insecure connection will be used." Type="Port" Display="always" Required="true" Mask="false"/>`  |
| 587  | `<Config Name="SMTP_STARTTLS_TCP_PORT" Target="587" Default="587" Mode="tcp" Description="587: SMTP STARTTLS - The default port for the Simple Mail Transfer Protocol Secure, used to transfer email messages from source to destination between the mail servers and used by end users to send email to a mail system via secure connection using TLS." Type="Port" Display="always" Required="true" Mask="false"/>`  |
| 80  | `<Config Name="HTTP_TCP_PORT" Target="80" Default="8069" Mode="tcp" Description="Hypertext Transfer Protocol (HTTP) uses TCP in versions 1.x and 2" Type="Port" Display="always" Required="true" Mask="false"/>`  |
| 443  | `<Config Name="HTTPS_TCP_PORT" Target="443" Default="44369" Mode="tcp" Description="Hypertext Transfer Protocol Secure (HTTPS) uses TCP in versions 1.x and 2" Type="Port" Display="always" Required="true" Mask="false"/>`  |



# VARIABLES

| Variable | Config |
| ------------- | ------------- |
| MYSQL_DATABASE  | `<Config Name="Database Name" Target="MYSQL_DATABASE" Default="MYSQL_DATABASE" Mode="" Description="" Type="Variable" Display="always" Required="true" Mask="false"/>`  |
| MYSQL_USER  | `<Config Name="Database User" Target="MYSQL_USER" Default="MYSQL_USER" Mode="" Description="" Type="Variable" Display="always" Required="true" Mask="false"/> ` |
| MYSQL_PASSWORD  | `<Config Name="Database Password" Target="MYSQL_PASSWORD" Default="MYSQL_PASSWORD" Mode="" Description="" Type="Variable" Display="always" Required="true" Mask="true"/> ` |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |



# PATHS

| Path  | Config |
| ------------- | ------------- |
| Data  | `<Config Name="Data" Target="/var/lib/mysql" Default="/mnt/user/appdata/mysql-official/data" Mode="rw" Description="Recommened: For better performance replace /mnt/user against /mnt/cache. Note: This requires appdata share caching set to Prefer or Only!" Type="Path" Display="always" Required="true" Mask="false"/>`  |
| Logs  | `<Config Name="Logs" Target="/var/log/mysql" Default="/mnt/user/appdata/mysql-official/logs" Mode="rw" Description="" Type="Path" Display="always" Required="true" Mask="false"/>`  |
| Database  | `<Config Name="Database" Target="/var/lib/postgresql" Default="/mnt/user/appdata/onlyoffice-official/onlyoffice-documentserver-server-official/database" Mode="rw" Description="" Type="Path" Display="always" Required="true" Mask="false"/>`  |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |