## Docker
You can install the latest version of Readarr by pulling the [official image](https://hub.docker.com/r/hotio/readarr):

`docker run --rm --name readarr -p 8787:8787 -v /<host_folder_config>:/config hotio/readarr`

### Tags
* **latest**: Same as `stable`.
* **stable**: Stable version (not yet available).
* **unstable**: Unstable version.