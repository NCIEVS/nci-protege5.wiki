Modelers publish new versions of the terminology on a monthly or sometimes weekly cycle. As `EVS` history and concept history are captured, there is no reason to keep change histories between cycles, so for performance reasons it's good to `squash` the change history into a new snapshot for clients to download and edit against.

## Client Server issues

There are three issues, all relating to the client server:

 * creating a new snapshot that incorporates the history file, produce the concept history, and archive files from the publication step

 * clients need to know that the snapshot they have locally is out of date and a new one is to be downloaded.

 * synchronizing any changes to project ids with [pellet](https://github.com/NCIEVS/nci-protege5/issues/234)

Ideally this entire process can be automated in the revision diff panel. The current download and history buttons could be replaced by a single `publish` button