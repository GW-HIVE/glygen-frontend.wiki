### 1. Dot(.) in the url - nginx.conf issue.
    If your url/parameter contains Dot(.) and you are getting 404 error, then you will either need to comment or modify below code from
    nginx.conf file.

        location ~ ^.+\..+$ {
             try_files $uri =404;
        }