## High level tasks from S14-141-mod 8 Section F.2.j

 * treatment of vocabularies individually, i.e. "by project" rather than by namespace.
 * improved release process, leveraging persistence per instance of protege (preferences)
 * local history deltas (git fetch), indexing of changesets doesn't happen on duplicates (changeset from yesterday not indexed today)
 * [[concept history consolidation]] 
 * squashing / publication -- archive, checksum, sync with clients [Client/Server](https://github.com/NCIEVS/nci-protege5/wiki/client-server)
 * O&M: tech stack, bug fixes of existing functions, and minor feature requests -- ongoing
 * rework, enhancements based additional feedback from the modelers - ongoing
 * host set of plugins & certification e.g. v1 is good -- autoupdate, host our own maven repos
 * converting other P5 components (search tab, export) into plugins
 * refactor categories of tabs & access/visibility roles
 * push client further into the core
 * performance improvement, lazy loading, weak pointers, caching, e.g. not to do visitor pattern
 * ability to run multiple instances side-by-side, both hitting the same vocabulary
 * tooling for support of batch loads/edits
 * improved string searching (full strings)
 * [[pellet/explanation server]] 




