# Refactoring Protege OWL for Scalability
(proposal for next major phase of NCI Thesaurus use of protege)

## Executive Summary

The next phase of the [2024/2025][1] work involves major changes to the protege software NCI is using to maintain NCI Thesaurus. This work essentially will move away from haing the entire ontology in memory on the clients, using a database running behind the protege server. The protege server today provides the concurrent editing control that enables the recording of changesets, maintains various histories of edits, and provides snapshots of the ontology for clients to load on their local machines.

The main goal of this work is to make the client much thinner by using a centralized database for the ontology and only fetching data as needed to support the editing workflows the modelers perform. The protege server will continue to act as a third middle tier that will coordinate between the modelers and capture histories for downstream processing.

This will provide the next level of scalability, and support the estimated rate of future growth of the terminology.

Two very critical requirements of this work are:

 * The user interface will remain exactly the same, other than minor changes stemming from the simplified approach, .eg. how login and/or syncing of updates occurs. It's imperative to not affect any current workflows.
 * The OWL input/output format will remain the same, to ensure no impact on downstream processes

The only thing modelers should notice is that the application is snappier, there should be no waiting when opening a project and logging in. Saves should be more immediate.

Another secondary but important long term goal is make the internal components more maintainable and understandable.

## Introduction

The purpose of this next phase of work is a major refactoring of the protege components and the plugins in use by NCI in order to make the application a thinner client that does not keep the entire ontology in memory. This is motivated by the size of NCI Thesaurus, which is now over 3.5 million axioms or so. Protege was designed to edit and manage multiple ontologies at the same time. At NCI, we have only one, a very large one, and generally might manage others but these are treated as separate project. We only ever edit one at a time.
Protege was also designed with a powerful and flexible plugin facility, which allows the development of features that extend the core ontology editing funtions.

All of these plugins and the protege components make use of the OWL API, and it's this component that will need to change to move away from an in memory model. We begin with an overview of the overall architecture, and how NCI makes use of it today. We'll then enumerate the many components in the system, specifying how they will change to support the new model.

## Overview

## Protege core

## Protege OWL

## Client/Server

## EditTab

## Lucene Query

## EVS History

## Revision History

## Sparql Query

## Curator
 
 ----
[1]: https://github.com/NCIEVS/nci-protege5/wiki/2024-2025-roadmap
[2]: https://github.com/NCIEVS/nci-protege5/wiki/scalability#issues

