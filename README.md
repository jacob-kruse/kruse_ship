# kruse_ship
This repository contains the docker setup for a Jellyfin media server using xTeVe as an M3U proxy. 

## Background
The initial setup was based on the tutorial video found at this link:<br>
[xTeVe + Jellyfin YouTube Tutorial Video](https://www.youtube.com/watch?v=n86O6GrfpBQ&t=631s)

The docker compose file was inspired by the one at the following GitHub link:<br>
[Docker Compose Reference GitHub](https://github.com/Tech-Byte-Tips/Reference-Guides/tree/main/Synology%20NAS/Installing%20xTeVe%20(as%20a%20container)%20in%20a%20Synology%20NAS) 

The electronic program guide (EPG) XMLTV file was found at the following link:<br>
[EPG XMLTV Links](https://epg.pw/xmltv.html?lang=en)

Much of the IPTV/M3U channels were found at the following link:<br>
[iptv-org GitHub](https://github.com/iptv-org/iptv )

## Instructions
First, clone this repo and go to the cloned location.

    git clone 
    cd /path/to/kruse_ship

This repository utilizes Docker containers, so install Docker on the machine/server if it does not already exist. Instructions for Windows or Debian can be found at the following links, respectively:<br>
[Docker Desktop for Windows](https://docs.docker.com/get-docker/desktop/#download-and-install)<br>
[Installation Methods for Debian](https://docs.docker.com/engine/install/debian/#installation-methods)

With Docker installed, start the docker containers with the `docker-compose.yml` file.

    docker compose up -d

The docker images may need to be fetched and downloaded the first time this command is executed.

This repo contains the full setup for the Jellyfin container, so it is ready to go after starting the containers. However, some work needs to be done for xTeVe because it generates a very large `.xml` file that needs to be updated with the current guide data and cannot be stored on GitHub. Once the containers are running, go to the web user interface (UI) of xTeVe by entering the following in a browser.

    localhost:34400/web

Once the web UI loads, follow the prompts and add the following values.

    Number of Tuners: 1
    EPG Source: XEPG
    M3U Playlist: /m3u/main.m3u
    XMLTV File: https://epg.pw/xmltv/epg_US.xml

After this, xTeVe will spin for sometime to generate an `.m3u` file based on the playlist from `/m3u/main.m3u` and an `.xml` file based on the EPG XMLTV file at "https://epg.pw/xmltv/epg_US.xml". When this is finished, instead of manually matching the IPTV channels with the guide data, simply modify the proper `.json` files to reference the newly generated `.m3u` and `.xml` files. More specifically:

1) Replace the generated `/root/data/urls.json` with the preexisting `/root/data/_urls.json` and modify all `playlistID` parameters to match the generated `.m3u` file.
2) Replace the generated `/root/data/epg.json` with the preexisting `/root/data/_epg.json` and modify all `_file.m3u.id` and `_file.m3u.path` parameters to match the generated `.m3u` file and all `x-xmltv-file` parameters to match the generated `.xml` file.
3) In the generated `/root/data/settings.json`, modify the `buffer` parameter to be `xteve`.

Once the above changes have been made, restart the containers.

    docker compose restart

If everything was done correctly, all channels on the "Mapping" tab of the xTeVe web UI should be green on the left-hand side, indicating that all the IPTV channels are matched with an XMLTV channel. 

Jellyfin can now be used to watch live TV. Go to Jellyfin by typing the following in a browser:

    localhost:8096

After signing in, go to Live TV > Guide. If everything was setup correctly, the guide should be populated. Now choose a channel and click on a it to watch live TV! 
