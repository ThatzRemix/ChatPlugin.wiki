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

### Lookup method
There are two types of IP lookup request methods: `REMOTE` and `LOCAL`. The first requests the lookup from MaxMind's GeoLite2 online web services which provide an easy way to get always updated information with just a HTTP(S) request. The second one, instead, makes use of a local database downloaded from MaxMind's website so that requests are handled locally. They both have pros and cons, here's a table that compares them:

-|Remote|Local
-|-|-
Average response time|300-400ms|0ms
Max requests per day|1000|unlimited
Max requests per second|2/3|~500
Anti ban evading system|not supported|supported
Memory usage|N/A|very low
Disk usage|0 MB|~70 MB
Data age*|real time|depends

As you can see a local setup works better in most cases, but if you don't need extremely fast response times it's okay to use the remote one. Just make sure your server doesn't request more than 1000 lookups per day: in that case errors would occur and the plugin would crash. If you want more than 1k requests per day with the remote mode you can also consider upgrading your MaxMind account to a paid plan.

When using the local mode you can change the databases' folder and file names by editing the `ip-lookup.database` section in config.yml.

### Load on join option
