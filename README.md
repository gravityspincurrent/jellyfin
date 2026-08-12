# Jellyfin Server

The broader setup:
- Media lives on a NAS, mounted at paths like `/mnt/media/nas/media/movies` and `/mnt/media/nas/media/tv`
- A Jellyfin server runs on a separate machine (Intel NUC) via the `docker-compose.yml` in this repo


`docker-compose.yml` defines the Jellyfin container:
- Image: `jellyfin/jellyfin`
- Media volumes: NAS movie and TV paths mounted read-only
- Port: `8096`
- Hardware transcoding: `/dev/dri` passed through for Intel UHD 630 (QSV/VAAPI)
- User: uid `999`, gid `982`

To start the server:
```bash
docker compose up -d
```
