Currently `EVS` [[history records]] are written by the server after editing and all complex operations. Concept history is a separate file, a subset of history since the last publication, that is produced as part of a weekly or monthly publication step.

In the existing system (`v1.0`), concept history is generated from `EVS` history using the entire file without taking into account the last publication date. Concept history is essentially a copy of `EVS history where if a concept is edited multiple times only the last is recorded.

One proposed solution is:

 * produce concept history as part of the publication step as we do now

 * archive the `EVS` history after publication, along with the change history and snapshot files

 * start with a new `EVS` history file for the next round of development

This has the advantage that the workflow managers can do this now, albeit manually, while the software is changed to automate this.  
