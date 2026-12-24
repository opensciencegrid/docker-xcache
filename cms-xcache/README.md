CMS XCache Docker Image ![Build XCache images from OSG Yum repositories](https://github.com/opensciencegrid/docker-xcache/workflows/Build%20XCache%20images%20from%20OSG%20Yum%20repositories/badge.svg)
=======================

XCache provides a caching service for data federations that serve one or more Virtual Organizations (VOs) based on the
[XRootD](http://xrootd.org/) software.
This image, based on the [OSG XCache image](https://hub.docker.com/r/opensciencegrid/xcache), implements XCache for the
[CMS](https://github.com/opensciencegrid/topology/blob/master/virtual-organizations/CMS.yaml) data federation.

This document covers how to configure and start an CMS XCache container.

Configuration
-------------

Before starting the container, write a file containing the following required environment variables and values for your
XCache:

- `XC_RESOURCENAME`: The server name used for monitoring and reporting
- `XC_SPACE_HIGH_WM`: High watermark for disk usage;
  when usage goes above the high watermark, the cache deletes until it hits the low watermark
- `XC_SPACE_LOW_WM`: Low watermark for disk usage;
  when usage goes above the high watermark, the cache deletes until it hits the low watermark
- `XC_PORT`: TCP port that XCache listens on
- `XC_RAMSIZE`: Amount of memory to use for blocks in flight
- `XC_BLOCKSIZE`: The size of the blocks in the cache
- `XC_PREFETCH`: Number of blocks to prefetch from a file at once
- `XC_USETOKEN`: When set (to any value) configures the cache to use Scitokens to read data in. See the **Accessing CMS Data** section below for more info.

### Accessing CMS Data ###

The CMS XCache is configured by default to read data from AAA via FNAL's Redirector. For the cache to be allowed to 
read CMS data it has to either:
- have its host certificate created with a **TLS Web Client Authentication** extension and registered in the CMS VOMS (https://voms2.cern.ch:8443/voms/cms/) **(DEPRECATED)** OR
- be properly configured to use tokens(*) and have an IAM **client_id** and **password** with scope **storage.read:/** inside
  **/etc/grid-security/fetch_scitoken_secret** following the format: [CLIENT_ID]:[PASSWD] For example:

```
2a2f6338-4c90-4138-8596-f739acda4fa6:ABVXz-DbBBgUwvmPdfX87rZB2TNElhkkmFgfSodGyYwqpXuoZKI6zOgdggjIuf9U1FF2A_BGX_zlAQ
```
**The above values are fake an only used to exemplify throughout this documentation, do NOT use them.**

#### Configuring the IAM client ####

There is a USCMS client, shared by many different production caches, available, if you wish to use his one contact Diego Davila (UCSD). If
you prefer to register your own client follow the steps below.

Login into cms-auth.cern.ch and look for **My Clients** -> **+New Client**. 
- Provide a sensible Name and Description. The default options are normally ok. 
- On the tab **Credentials** select **Client secret over HTTP basic authentication**.
- On the tab **Scopes** select only **storage.read:/** and **wlcg**
- On the tab **Grants** pick only **client_credentials**
- Save the client and write down the password (cannot be retrieved later).

In order to verify your IAM Client, set USER and PASS with your client_id and the password obtained above and execute the following command
to fetch and decode the Scitoken.

```
USER=2a2f6338-4c90-4138-8596-f739acda4fa6
PASS=ABVXz-DbBBgUwvmPdfX87rZB2TNElhkkmFgfSodGyYwqpXuoZKI6zOgdggjIuf9U1FF2A_BGX_zlAQ
curl -s --user $USER:$PASS -d grant_type=client_credentials -d scope="storage.read:/" https://cms-auth.cern.ch/token | jq -r '.access_token' | cut -d. -f2  | base64 -d

```
Make sure your output looks like the one below. Specially that the part that reads **"scope":"storage.read:/"**.
```
{"wlcg.ver":"1.0","sub":"2a0sdsf-4a91-42128-a434-f7e80fcaabcfa6","aud":"https://wlcg.cern.ch/jwt/v1/any","nbf":1798070592,"scope":"storage.read:/","iss":"https://cms-auth.cern.ch/","exp":1798502652,"iat":1798070652,"jti":"e0eefsd7-f1213-dffc-awee8-a71b234fs9a0ec","client_id":"2a2f6338-4c90-4138-8596-f739acda4fa6"} 
```

Even when the registration process of your IAM client seems ok, you might need to get someone from CMS to give your client permission to 
obtain the scope: **storage.read:/**

(*) OSG cms-xcache images created after <INSERT> are "properly configured" to use tokens. Which means, they:
- have a cronjob that fetches a scitoken periodically, provided that a client_id and password is provided (see above)
- Set the envvar **BEARER_TOKEN_FILE=/tmp/jwt_xrdcache** which points to the token location
- Set the envvar **XrdSecPROTOCOL="ztn"** which allows the cache to use tokens securely AND
- Allows to unset the envvar **X509_USER_PROXY** which forces the cache to use an x509 proxy.

If you are not using OS containers to deploy your cache you will need to provide the above manually.


### Use a local redirector (optional) ###

To configure your cache in clustered mode to make use of a local cache redirector, set the `XC_LOCAL_REDIRECTORS` in the
same file as above to a comma-delimited list of redirectors specified by `<FQDN>:<PORT>`.
For example:

```
XC_LOCAL_REDIRECTORS=redir1.example.edu:1094,redir2.example.edu:1094
```

### Disabling OSG monitoring (optional) ###

By default, XCache reports to the OSG so that OSG staff can monitor the health of data federations.
If you would like to report monitoring information to another destination, you can disable the OSG monitoring by setting
the following in your environment variable configuration:

```
DISABLE_OSG_MONITORING = true
```

Running a Container
-------------------

To run the container, use `docker run` with the following options, replacing the text within angle brackets with your
own values:


```
$ docker run --env-file=<PATH TO ENV FILE> \
             --volume <PATH TO HOST CERT>:/etc/grid-security/hostcert.pem \
             --volume <PATH TO HOST KEY>:/etc/grid-security/hostkey.pem \
             --volume <HOST PATH TO CACHE DISK 1>:<CONTAINER MOUNT POINT 1> \
             ...
             --volume <HOST PATH TO CACHE DISK N>:<CONTAINER MOUNT POINT N> \
             --publish <HOST PORT>:<XC_PORT> \
             --hostname <XCACHE HOSTNAME> \
             opensciencegrid/cms-xcache:stable
```
