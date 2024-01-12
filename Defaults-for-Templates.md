# PORTS

| Port  | Config |
| ------------- | ------------- |
| 3306  | `<Config Name="MYSQL_TCP_PORT" Target="3306" Default="3306" Mode="tcp" Description="MYSQL_TCP_PORT" Type="Port" Display="always" Required="true" Mask="false"/>`  |
| 80  | `<Config Name="MYSQL_TCP_PORT" Target="3306" Default="3306" Mode="tcp" Description="MYSQL_TCP_PORT" Type="Port" Display="always" Required="true" Mask="false"/>`  |
| 443  | `<Config Name="MYSQL_TCP_PORT" Target="3306" Default="3306" Mode="tcp" Description="MYSQL_TCP_PORT" Type="Port" Display="always" Required="true" Mask="false"/>`  |



# VARIABLES

| Variable | Config |
| ------------- | ------------- |
| MYSQL_DATABASE  | `<Config Name="Database Name" Target="MYSQL_DATABASE" Default="MYSQL_DATABASE" Mode="" Description="This variable is optional and allows you to specify the name of a database to be created on image startup. If a user/password was supplied (see below) then that user will be granted superuser access (corresponding to GRANT ALL) to this database." Type="Variable" Display="always" Required="true" Mask="false"/>`  |
| MYSQL_USER  | `<Config Name="Database User" Target="MYSQL_USER" Default="MYSQL_USER" Mode="" Description="These variables are optional, used in conjunction to create a new user and to set that user's password. This user will be granted superuser permissions (see above) for the database specified by the MYSQL_DATABASE variable. Both variables are required for a user to be created.&#13;&#10;&#13;&#10;Do note that there is no need to use this mechanism to create the root superuser, that user gets created by default with the password specified by the MYSQL_ROOT_PASSWORD variable." Type="Variable" Display="always" Required="true" Mask="false"/> ` |
| MYSQL_PASSWORD  | `<Config Name="Database Password" Target="MYSQL_PASSWORD" Default="MYSQL_PASSWORD" Mode="" Description="These variables are optional, used in conjunction to create a new user and to set that user's password. This user will be granted superuser permissions (see above) for the database specified by the MYSQL_DATABASE variable. Both variables are required for a user to be created.&#13;&#10;&#13;&#10;Do note that there is no need to use this mechanism to create the root superuser, that user gets created by default with the password specified by the MYSQL_ROOT_PASSWORD variable." Type="Variable" Display="always" Required="true" Mask="true"/> ` |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |



# PATHS

| Path  | Config |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |