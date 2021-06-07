ChatPlugin includes an IP lookup module which is based on [MaxMind's GeoLite2 services](https://www.maxmind.com/en/geoip2-services-and-databases). If you are using a multiple server setup (with BungeeCord) you have to enable it only in the proxy; requests from Spigot instances under the network will be handled by the BungeeCord server.

To enable the module, follow these steps:
- sign up for a free account from [MaxMind's website](https://www.maxmind.com/en/geolite2/signup) and fill the form with your information and data, then agree to their EULA
- confirm your account by clicking the link they sent to your email address, set up a password and login into your new account
- find "Manage license keys" in the sidebar and click on "Generate new license key"
- click "No" in the dialogue which asks about GeoIP Update compatibility and click "Confirm"
- copy the new key in a safe place as you will not be able to view it in full again
- insert the user ID and the key into your server's ChatPlugin's config.yml at `ip-lookup.maxmind-account`
- save the file and reload the plugin using /chatplugin reload or /chatpluginbungee reload
- test it everything works typing /iplookup &lt;your IP> and continue reading to improve the module's setup

### d