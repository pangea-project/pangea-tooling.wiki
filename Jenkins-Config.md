# Jenkins Scripting Setup

- Admin knowledge about Jenkins required.
- Get API token from Jenkins somehow. The API token is available in your personal configuration page. Click your name on the top right corner on every page, then click "Configure" to see your API token. (The URL $root/me/configure is a good shortcut.) You can also change your API token from here.
- ~/.config/pangea-jenkins.json      
```json
{
    "username": "USERNAME",
    "password": "API_TOKEN",
    "server_ip": "FQDN_OR_IP",
    "server_port": "HOST_PORT"
}
```
- Run random jenkins scripts