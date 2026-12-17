# Photon Fusion on Arbitrium

![Add Edgegap dedicated game servers to Photon Fusion's Tanknarok sample in Unity.](docs/images/card.jpg)

This guide will help you create a headless server on Edgegap for a Unity project using [Photon Fusion]( https://doc.photonengine.com/en-us/fusion/current/getting-started/fusion-intro) as its networking solution.

In this guide, we will be using the sample project [`Tanknarok` from Photon Fusion]( https://doc.photonengine.com/en-us/fusion/current/game-samples/fusion-tanknarok) as an example.

## Tutorial

You can see the [full documentation here](https://docs.edgegap.com/docs/sample-projects/photon-fusion-on-edgegap)

## Quick start

1. Open the project with Unity 2021.3 (Linux Build Support installed) and import the Photon Fusion 1 SDK if `Assets/Photon` is empty.
2. Create a Fusion app in the Photon dashboard with **Plugin Version "Fusion 1.1"** (a Fusion 2 App ID is refused with `Incompatible Configuration`) and put its App ID in `Assets/Photon/Fusion/Resources/PhotonAppSettings.asset`.
3. Create an Edgegap API token (dashboard: **User Settings > Tokens**) and fill `AppName`, `Version` and `ApiToken` in `Assets/ScriptableObjects/EdgegapConfig.asset`. Keep the token out of git.
4. Build for Linux with the **Server** build target into `Builds/EdgegapServer`, then `docker build --platform linux/amd64 -t tanknarok:local .`
5. Run `scripts/edgegap-setup.sh` (or `.ps1`) to push the image and create the app version (see below).

### Set up with the API

`scripts/edgegap-setup.sh` (or `scripts/edgegap-setup.ps1` on PowerShell) creates your container registry, pushes the image with a short-lived credential, and creates the application `TanknorakExample` and a version named after the UTC tag (one UDP port `5050` named `gameport`, port check off, 512 CPU units, 512 MB). It reads your API token from the environment, can be run again safely, and deletes the credential when it finishes:

```bash
export EDGEGAP_API_TOKEN="token <your API token>"
scripts/edgegap-setup.sh --image tanknarok:local      # PowerShell: scripts/edgegap-setup.ps1 -Image tanknarok:local
```

It prints the version name: put it in `Version` of `EdgegapConfig.asset`. `--app` and `--tag` change the app and tag. The `.sh` version needs `curl` and `jq`.

The same steps with curl:

```bash
AUTH="Authorization: $EDGEGAP_API_TOKEN"
# 1. Your registry (the same one every time)
curl -s -X POST https://api.edgegap.com/v3/container-registry -H "$AUTH"                    # -> registry_host, project
# 2. A short-lived credential (valid 24 h)
curl -s -X POST https://api.edgegap.com/v3/container-registry/short-lived-credentials \
  -H "$AUTH" -H 'content-type: application/json' -d '{"label":"tanknarok"}'                  # -> id, username, secret
echo "<secret>" | docker login registry.edgegap.com --username "<username>" --password-stdin
docker tag tanknarok:local registry.edgegap.com/<project>/tanknarok:<tag>
docker push registry.edgegap.com/<project>/tanknarok:<tag>
curl -s -X DELETE https://api.edgegap.com/v3/container-registry/short-lived-credentials/<id> -H "$AUTH"
# 3. Application and version
curl -s -X POST https://api.edgegap.com/v1/app -H "$AUTH" -H 'content-type: application/json' \
  -d '{"name":"TanknorakExample","is_active":true,"image":"<base64 icon>"}'
curl -s -X POST https://api.edgegap.com/v1/app/TanknorakExample/version -H "$AUTH" -H 'content-type: application/json' -d '{
  "name":"<tag>","is_active":true,"docker_repository":"registry.edgegap.com","registry_profile":"Edgegap",
  "docker_image":"<project>/tanknarok","docker_tag":"<tag>","req_cpu":512,"req_memory":512,"req_video":0,"max_duration":60,
  "ports":[{"port":5050,"protocol":"UDP","to_check":false,"tls_upgrade":false,"name":"gameport"}]}'
# 4. Start a server (the sample's host client does this for you)
curl -s -X POST https://api.edgegap.com/v1/deploy -H "$AUTH" -H 'content-type: application/json' \
  -d '{"app_name":"TanknorakExample","version_name":"<tag>","ip_list":["<a player IP>"]}'
```

Prefer the dashboard? Create the application and version there with the same image, tag and port, and use the Container Registry credentials it shows for `docker login`.

The server reads the `room_code` and `player_count` environment variables that the host client sends when it deploys. The full walkthrough is in the [documentation](https://docs.edgegap.com/docs/sample-projects/photon-fusion-on-edgegap).
