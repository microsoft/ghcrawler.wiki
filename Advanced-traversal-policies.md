A request's policy is composed of a _traversal policy_ and a _visitor map_.  At a high level, the traversal policy talks about what/how to fetch resources and whether or not to process them.  The visitor map talks about which resources to visit after the current resource. So, for example, a policy of 

```
  originStorage+match and { owner: self }
```
applied to a GitHub org entity would try to fetch the org from the origin (GitHub) but only if the crawler's cached copy is different from the current GitHub copy. That's the `originStorage` part.  It would then process the resource only if it the current content does NOT match the crawler has previously seen. That's the `match` part. Finally, if the org is processed, it would queue up the org `owner` for further processing but only not traverse any of the owner's referenced resources (the  `{owner: self}` part).

Let's break that down into more detail
#### Traversal policy
The traversal policy defines the _fetch_ and _freshness_ behaviors.

* **fetch** -- Defines where to get the resource for processing as follows:
  * `storageOnly` -- Only use stored content.  Skip this resource if we don't already have it
  * `originStorage` -- Origin rules. Consider storage first and use it if it matches origin. Otherwise, get content from origin
  * `storageOriginIfMissing` -- Storage rules.  Only if content is missing from storage, get content from origin
  * `mutables` -- Use originStorage if the resource is deemed mutable, storageOriginIfMissing if immutable
  * `originOnly` -- Always get content from original source

* **Freshness** -- Defines how the age of the resource, relative what we have seen/done before, factors into whether or not to process the resource.
  * `always` -- process the resource no matter what
  * `match` -- process the resource if origin and stored docs do NOT match
  * `version` -- process the resource if the current stored doc's processing version is behind current
  * `matchOrVersion` -- process the resource if stored and origin do not match or the stored processed version is out of date



takes the general form:
policyName>[:mapSpec]
  mapSpec :: [scenario/]mapName[@p/a/t/h]
where
  * policyName identifies one of the well-known, canonical policies
  * mapSpec optionally identifies the traversal map to use. If omitted, the request.type-based map from the
    default traversal scenario is used
  * if supplied, the mapSpec identifies the map (within an optional scenario) and a path-based starting point in the map.

This arrangement allows one to apply an overall policy (e.g., freshness and fetching) to a traversal of the object graph.
The traversal is driven by the scenario such as Initialization, or Update where the graph is cut differently to suit the need.

1. Scenario
1. 

