# Additional Identities Plugin for Jenkins

[![Build Status](https://ci.jenkins.io/buildStatus/icon?job=Plugins%2Fadditional-identities-plugin%2Fmain)](https://ci.jenkins.io/job/Plugins/job/additional-identities-plugin/job/main)
[![Coverage](https://ci.jenkins.io/buildStatus/icon?job=Plugins%2Fadditional-identities-plugin%2Fmain&subject=coverage&status=%24%7BinstructionCoverage%7D&color=%24%7BcolorInstructionCoverage%7D)](https://ci.jenkins.io/job/Plugins/job/additional-identities-plugin/job/main/coverage)
[![Version](https://img.shields.io/jenkins/plugin/v/additional-identities-plugin.svg)](https://plugins.jenkins.io/additional-identities-plugin)
[![Changelog](https://img.shields.io/github/release/jenkinsci/additional-identities-plugin.svg?label=changelog)](https://github.com/jenkinsci/additional-identities-plugin/releases/latest)
[![Installs](https://img.shields.io/jenkins/plugin/i/additional-identities-plugin.svg?color=blue)](https://plugins.jenkins.io/additional-identities-plugin)

This plugin allows user to configure additional identities in jenkins
user database for external services, typically SCM repositories.

## Introduction

As SCM plugin parse changelog, they have to map SCM committers IDs with
jenkins user database. This results in many cases in user duplication,
until you exactly have the same ID in jenkins and SCM.

Jenkins 1.480 introduces an extension point to resolve jenkins user
"canonical" ID when searching for user in Database by id or full name.
This plugin uses this extension point to let user configure external
identities as user properties.

## Use Cases

The Additional Identities Plugin is useful in environments where Jenkins
needs to associate multiple external identities with a single Jenkins user.

Common use cases include:

- Jenkins instances integrated with multiple SCM systems (e.g. Git, SVN),
  where commit authors may use different usernames or email addresses.
- Organizations migrating repositories or SCM providers while preserving
  historical attribution of commits and build contributions.
- Environments where users authenticate to Jenkins with one identity
  but commit to repositories using another (e.g. corporate SSO vs. SCM accounts).
- Improving traceability and auditability by correctly mapping external
  contributor identities to Jenkins users.

From a security and governance perspective, this helps avoid user duplication
and ensures that actions and contributions are consistently attributed
to the correct Jenkins account.


## Usage

On my Jenkins instance, I'm authenticated as "nicolas". As I want to use
the same identity for commits on repositories, I can setup an additional
identity for my account on googlecode :
![Configuration page](docs/images/Capture_d’écran_2012-08-21_à_15.03.47.png)

With this additional identity set, Jenkins will be able to match the
committer id in svn "<nicolas.deloof@gmail.com>" with the jenkins user
"nicolas", and link the builds I contributed to in my user view :

![Matched user](docs/images/Capture_d’écran_2012-08-21_à_15.08.01.png)

## Realms

A realm limits an identity to user lookups that come from a matching
source, typically an SCM host. If it is left empty, the identity applies
to every lookup.

The realm is only checked when the plugin that looks up the user passes
one, as the
[REALM](https://javadoc.jenkins.io/hudson/model/User.CanonicalIdResolver.html#REALM)
context attribute. The identity then matches only if the passed realm
contains the configured value, so `github.com` matches any realm that
includes it. When no realm is passed, the configured realm is ignored and
the identity matches.

The Git plugin looks up changelog authors with an empty context
([GitChangeSet](https://github.com/jenkinsci/git-plugin/blob/e7667cf9cc5817f9ec51ef8d26f6b99e55736525/src/main/java/hudson/plugins/git/GitChangeSet.java#L417-L419)),
and the Mercurial and Subversion plugins use `User.get(String)`, which
passes no realm either. For their changelogs the realm has no effect.

## Tips

git plugin uses user name, as set in git commit, as committer ID, so you
don't need an additional identity, just ensure your git client is
configured with correct user name set :

``` syntaxhighlighter-pre
git config --global user.name "Your Full Name Comes Here"
```

## Changelog

See GitHub [Releases](https://github.com/jenkinsci/additional-identities-plugin/releases) for newer changes.

### 1.1 (Oct 20 2015)

- [JENKINS-28181](https://issues.jenkins-ci.org/browse/JENKINS-28181)
    NPE thrown in certain cases.
- Internal class rename.
- Missing descriptor error.

### 1.0

- initial release
