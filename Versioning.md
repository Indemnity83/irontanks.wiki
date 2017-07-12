# Versioning Scheme

Iron Tank's versioning scheme maintains the following convention: mcversion-paradigm.minor.patch.build. Minor mod releases are released infrequently (roughly following major releases of BuildCraft), while patch releases may be released as often as every week. Patch releases should never contain breaking changes.

When referencing the Iron Tanks mod in your modpack, always use a version constraint such as 1.1.*, since minor releases of Iron Tanks do include breaking changes. However, we strive to always ensure you may update to a new minor release in one day or less.

Paradigm shifting releases are separated by many years and represent fundamental shifts in the mods architecture and conventions. Currently, there is no paradigm shifting release under development.

**Why Doesn't Laravel Use Semantic Versioning or the versioning recommended by Forge?**

The primary reason for not using Semantic Versioning is because semantic versioning is a "reductionist" way of determining if two pieces of code are compatible. Even when using semantic versioning, you still must install the upgraded package and test it in your modpack to know if anything is actually incompatible with your code base.

The versioning scheme recommended by Forge is targeted for large mods, which have API's and potentially have sub-mods that rely on those APIs. Iron Tanks doesn't have anything like this, it's a simple add-on itself.

So, instead, the Iron Tanks mod uses a versioning scheme that is more communicative of the actual scope of the release. Furthermore, since patch releases never contain intentional breaking changes, you should never receive a breaking change as long as your version constraints follow the  paradigm.minor.* convention.

# What You Should Install Where

As a rule of thumb

 - **Alpha versions** should only be installed on **dev boxes** and **integration environments**.
 - **Beta versions** should be installed in **dedicated test environments**. In an emergency, a release candidate can be installed into the production environment if it addresses a major issue, but in this case the production release should be hot on the tails of any hotfix.
 - **Releases** can be installed anywhere - and they are the only kind of build that should be installed into a **live environment**.

# Automatic Versioning

Iron Tanks makes use of automatic versioning in the build scripts (logic borrowed from Iron Tanks). paradigm.minor releases are tagged in the github repo (must be an annotated tag, not a lightweight tag). All commits after that tag are counted, which becomes the patch number.

It is possible, likely even, that some patch numbers may be skipped, if commits fail to build, or are intentionally skipped (using the [skip ci] tag in the commit message). It is OK to skip patch numbers, the important part is that they increment and never break backward compatibility.  

When working locally, the build will be set to the short hash of the current commit; for official releases the build number is taken straight from the Travis-CI build tool.

# Release Strategy

Changes should never be directly committed to master. Instead, all changes and proposals should be done as a pull request against the Minecraft branch for the version the change applies to. Once accepted, the PR will be squashed into a single commit and rebased into the appropriate branch(es) (no merge commits).  

Every commit to a release branch will trigger an automatic build on Travis-ci. If that build succeeds, the built jar will be uploaded to CurseForge automatically as a beta.

> Note, curse forces alpha, beta and release as designations; even though the files are automatically marked 'beta' these aren't really beta, they're more like 'latest'. A file marked 'release' on Curse is the generally accepted stable version. 

> Truly beta versions will be marked as such (e.g. irontank-1.11.2-2.0.0-**beta**.jar)

If the build is stable; the file will be edited on Curse and changed it to stable. We'll try to do this right away so there's no confusion.
