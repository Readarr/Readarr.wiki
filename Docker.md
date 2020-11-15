## Docker
You can install the latest version of Readarr by pulling the [official image](https://hub.docker.com/r/hotio/readarr):

`docker run --rm --name readarr -p 8787:8787 -v /<host_folder_config>:/config hotio/readarr:nightly`

Docker Compose

    version: '3'  
      services:  
        readarr:  
        image: hotio/readarr:nightly
        container_name: readarr  
        restart: unless-stopped  
        ports:  
          - 8787:8787  
        volumes:  
          - /path/to/your/config:/config  
          - /path/to/your/books:/books  
          - /path/to/your/audiobooks:/audiobooks  
          - /download/folder:/data/downloads/Seeding/Books  
          - /etc/localtime:/etc/localtime:ro  
        environment:  
          - PUID=1000  
          - PGID=1000  
          - TZ=America/New_York(Or your time zone)  

### Tags
* **latest**: same as `release`.
* **release**: not yet available.
* **testing**: not yet available.
* **nightly**: nightly builds.