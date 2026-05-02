
# Unraid Nginx Container

Sign in to Unraid admin UI. 

If NginxProxyManager is not in the list of Docker containers, search for it and install it from the Apps page.

On the Docker page, note the `<nginx-lan-ip>`, e.g. `192.168.68.3`. Open the container settings by clicking its name.

**Container settings**:

```text
Network type: Custom : br0      # Note the custom network's name `br0`
HTTP Port ~~1880~~              # Ignore this if using custom network
    Container Port: 8080        # Note the HTTP port
HTTPS Port: ~~18443~~           # Ignore this if using custom network
    Container Port: 4443        # Note the HTTPS port
```

# Router Settings

Set port forwarding rules to forward external http web traffic (port 80) and https web traffic (port 443) to Nginx.

Using a Deco router:

- Open the mobile app.  
- Navigate to More > Advanced > NAT Forwarding > Port Forwarding.
- Add or configure both port forwarding rules.

```text
# Rule 1
Service Type: HTTP
Service Name: Nginx http
Internal IP: <nginx-lan-ip>
Internal Port: 8080             # Matches the Container's HTTP port.
External Port: 80               # Standard default for web http traffic.

#
Rule 2
Service Type: CUSTOM
Service Name: Nginx https
Internal IP: <nginx-lan-ip>
Internal Port: 4443             # Matches the Container's HTTPS port.
External Port: 443               # Standard default for web https traffic.
```

# App Container Settings

Choose an Unraid app you want to make accessible online. E.g. **mealiev1**.

From the Unraid docker page, note the `<app-lan-ip>` e.g., `<app-lan-ip>`. Click the app's name to open its settings. Change the network type to match the custom network used by Nginx: `custom: br0` in this example.

Note the app's Port. You may need to ignore the configurable port field and instead read the text underneath it now that the container is using a custom network. E.g., `Container Port: 9000`.

# Reverse Proxy Setup

From Unraid's docker page, left click the icon for Nginx and select WebUI. 

> **INFO**  
> This (admin) WebUI is also accessible by browsing to the <nginx-lan-ip> on port 8181.  
> You can confirm Nginx is setup and running by navigating to port 8080 of the <nginx-lan-ip>.

Select the Hosts page. Add or configure a reverse proxy host:

```text
Domain Names: 75.143.33.108     # Matches your public IP. Must omit protocol prefix. Terminal `curl ifconfig.me` to see public IP.
Scheme: http
Forward Hostname / IP: <app-lan-ip>
Forward Port: 9000                      # Matches the docker container port for the container/service we're exposing.
Publicly Accessible
Block Common Exploits [True]
```

For proper HTTPS without browser warnings, use a domain name or DDNS hostname instead of a raw public IP.

# Fixed IP Strategy

- **Pin Nginx's LAN IP.** In UnraidOS > Docker, open NginxProxyManager settings. Fill in the `Fixed IP address` field with a static, desired `<nginx-lan-ip>` like `192.168.68.3`.
** Pin Mealie's LAN IP.** Likewise, open Mealie settings and set a Fixed IP like `192.168.68.2`.
- (Optional) **Confirm Router DHCP Pool doesn't overlap.** E.g. in Deco mobile app, go to More > Advanced > DHCP Server. The chosen `<nginx-lan-ip>` should be outside the Start and End range.


# Notes

- When a container uses Custom: br0, the router should forward to the container's LAN IP and its container service ports.
- Do not forward the Nginx Proxy Manager admin UI port (8181) to the internet.
- The backend app usually only needs HTTP internally. Nginx Proxy Manager can terminate HTTPS for the public side.
- HTTPS with a trusted certificate generally requires a domain name or DDNS hostname. A bare public IP will usually not work with Let's Encrypt.