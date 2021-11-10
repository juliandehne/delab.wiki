## v0.0.1:

- implemented download of user data like location and downloading the user timelines

- improved runtime dramatically. Instead of several days the runtime is now down to a couple of minutes for easy requests. This is due to improving the algorithms, database structure but also to downloading less data per query. 

- removed (!) sentiment analysis as part of the download pipeline (it makes more sense to run it on a GPU-enabled computer with a ssh-bridge to the server db). 

- added topic analysis as part of analytics pipeline. 