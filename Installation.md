```
version: "3.5"

services:
  readarr:
    image: hotio/readarr:unstable
    container_name: readarr
    environment:
      - PUID=1001
      - PGID=1001
      - TZ=Europe/London
      - UMASK=002
    volumes:
      - <path-to-config>:/config
    ports:
      - 8787:8787
    restart: unless-stopped
```