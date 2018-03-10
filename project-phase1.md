# DAW Project #

## Goal ##

Create an system for managing _checklists_, with support for _checklist templates_.

## Domain and functionality ##

* A *checklist item* represents a task to be performed. It has a name, an optional description and can be in one of two states: `uncompleted`, `completed`. Examples are: `enrol students in Thoth`, `ensure groups are completed`, `create GitHub repos`.

* A *checklist* is a sequence of *checklist items*, with the following characteristics: a name and a completion date. An example is the checklist `Prepare s1718v DAW logistics`, comprised by the three items in the previous point, and due to completion on `2018-03-17T20:00:00+00:00`

* A *checklist template* defines a way to easily create a *checklist* with a predefined sequence of items, useful for recurrent tasks. An example is the *checklist template* `Prepare course logistics` that could be used to create the `Prepare s1718v DAW logistics` and the `Prepare s1718v LS logistics` *checklists*.

## Phase 1 requirements ##

* Checklist management functionality should be exposed via an HTTP API.

* Storage should use a relational database management system, preferably PostgreSQL.

* Authentication should use the [HTTP Basic scheme](https://tools.ietf.org/html/rfc7617). Better authentication mechanisms will be introduced in future releases.

* Error information should use the format described in the [Problem Details for HTTP APIs](https://tools.ietf.org/html/rfc7807) specification, whenever possible.

* The release 1 delivery must also include all the API documentation required to use it. Namely, it should be possible to create an API client just by using this documentation or the external documents referenced by it (e.g. media type formats). However, the documentation should not hinder the API evolution.

## Evaluation and Delivery

* The evaluation focus will be on the HTTP API documentation and implementation.
 
* Release 1 must be delivery until April 7 , via the creation of a 0.1.0 tag on the GitHub repository.
 