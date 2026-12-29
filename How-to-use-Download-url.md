## Configure download URL

**Introduction**

Available under **Settings -> General -> Interface**, the `Download url` field lets you specify a base URL where your episode files are served. When configured, a **Download** column is added to the episode list on show pages with a direct download link built from `Download url` + show folder + episode path.  
For example, if `Download url` is set to `http://shows.domain.tld/`, an episode link might look like:  
`http://shows.domain.tld/Firefly/Season%2001/Firefly%20-%201x01%20-%20The%20Train%20Job.mp4`

You need a separate web server (such as Apache or nginx) configured to serve your shows folder.

### Apache

Example configuration assuming your shows are stored in `/path/to/shows`:

```apache
<VirtualHost "shows.domain.tld:80">
  DocumentRoot /path/to/shows
  ServerName shows.domain.tld
  CustomLog /var/log/apache2/shows_access.log combined

  <Directory "/path/to/shows">
    Order deny,allow
    Allow from all
  </Directory>
</VirtualHost>
```

### nginx

Example configuration for nginx:

```nginx
server {
  listen 80;
  server_name shows.domain.tld;

  access_log /var/log/nginx/shows.access_log;
  error_log  /var/log/nginx/shows.error_log;

  root /path/to/shows;
  location / {
    autoindex on;
  }
}
```

**TODO**

- Make subtitles available for download too
- Allow setting a different download URL for each show root directory
