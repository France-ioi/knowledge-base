# Algorea

The Algorea platform: the learning application and the systems that host it.

## Language

**Instance**:
One customer deployment of Algorea, with its own public hosts.
_Avoid_: environment

**Environment**:
The dev or prod stage that hosts one or more instances.
_Avoid_: instance, account

**Version**:
A tagged revision of an app, cut as a major, minor, or patch.
_Avoid_: release, deploy

**Deploy**:
A version published for one instance and ready to be made live.
_Avoid_: release

**Release**:
The one version of an app that is serving one instance.
_Avoid_: deploy, version

**Migration**:
A database schema change applied to one instance's backend database.
_Avoid_: release
