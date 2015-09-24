# Introduction
One of the topics that the [original GitFlow article](http://nvie.com/posts/a-successful-git-branching-model/) doesn’t address at all is what scheme to adopt for your software’s version numbers.

But we believe that life is easier for everyone if version numbers mean the same thing to everyone who is working on a piece of software.

# Semantic Versioning

[Semantic versioning](http://semver.org/) is a very simple scheme built around the `X.Y.Z.buildNo-buildQualifier` concept (for example `0.1.0.11-alpha`):

 - Increment **Z** when you fix something
 - Increment **Y** when you add a new feature
 - Increment **X** when you break backwards-compatibility or add major features
 - Increment **buildNo** automatically every time the project is built (this is done by Travis-ci automatically)
 - Use the **buildQualifier** to differentiate different builds off the same branch, and to differentiate between development (alpha), test (beta) and production builds.

# Version Numbers And GitFlow Branches

## Here’s what to build from which branch.

 - Feature branches and the develop branch should always build alpha versions (e.g. `0.1.0.11-alpha`).
 - Release, hotfix and support branches should always build beta versions (e.g. `0.1.0.14-beta`).
 - The master branch should always build unqualified versions - versions without build numbers or build qualifiers (e.g. `0.1.0`).

### Please remember:

When you create a new branch, you need to **manually update** the version number and build qualifier. The provided tools cannot do this for you. There are tools to aid this though, you'll find the following commands may make it easier to manage the builds

 - `gradle bumpPatch`  
 - `gradle bumpMinor`  
 - `gradle bumpMajor`  

# What You Should Install Where

As a rule of thumb

 - **Alpha versions** should only be installed on **dev boxes** and **integration environments**.
 - **Beta versions** should be installed in **dedicated test environments**. In an emergency, a release candidate can be installed into the production environment if it addresses a major issue, but in this case the production release should be hot on the tails of any hotfix. 
 - **Releases** can be installed anywhere - and they are the only kind of build that should be installed into a **live environment**.

# When to bump version numbers

## **Do** bump version numbers when:

 - Finish a release
 - Start a hotfix

## **Do not** bump version numbers when:

 - Start a new feature
 - Finish a feature
 - Start a release
 - Finish a hotfix


## The branches that should have their versions bumped are:

 - develop should have its major version bumped after a release from develop
 - support should have its minor version bumped after a release from support
 - hotfix should have its minor version bumped when started 