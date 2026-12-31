## Purpose

Say what an omniGate release contains, how a client installs it, upgrades it and returns to
an earlier version, where the client's values come from, and what the installer refuses.

The **install rules** are the text that the [design](../../design.md#context) names, at its
recorded revision. These words have a fixed meaning here:

- **Client:** a company that runs its own omniGate. Opensoft is one of them.
- **Install:** one copy of omniGate on one machine of a client.
- **Install folder:** the folder of one install in the client's private `omniGate-Install` repository.
- **Release:** one version of omniGate with everything needed to install it.
- **Release record:** the file of a release that names its version, its kind, its commit and the digest of every other file.
- **Digest of a release:** the digest of its release record.
- **Numbered release:** a release that the owner has cut.
- **Development build:** a release that anyone made from a checkout. Its version carries `dev`.
- **Test install:** an install whose folder says that it is for tests.
- **Install root:** the folder on the machine that the installer writes to.
- **Version in use:** the version that the install root points to.
- **Install check:** the check that a version has to pass on the machine before it is used.

## ADDED Requirements

### Requirement: The install rules come first

The installer SHALL follow the install rules at their recorded revision. When a rule here and
an install rule disagree, the install rule SHALL apply, and the difference SHALL be recorded in
the design for the owner. The [design](../../design.md#where-this-differs-from-the-install-rules)
lists three differences. The owner approves them by ratifying this change, and they SHALL hold
only while no version of the service keeps records outside a test.

While the install rules are not ratified, only a test install SHALL be made. The guide SHALL
say so. At this stage the installer enforces it by itself: every build that holds the service
is a development build, and only a test install takes one.

#### Scenario: The install rules are still a draft
- **WHEN** an install folder that is not a test install names a build that holds the service
- **THEN** the installer refuses it, because that build is a development build
- **AND** the guide says that only test installs are allowed until the install rules are ratified

### Requirement: A release names everything it contains

A release SHALL consist of the package, the locked list of what the package depends on, and
one release record. The package SHALL contain the installer and the templates, so that a
release and its installer cannot differ.

The release record SHALL name the version, the kind of release, the commit, the platforms that
the release supports, the version of the settings format, and the digest of every other file
of the release. The record of a numbered release SHALL also name the receipts of its sandbox
and integration tests.

The installer SHALL refuse a release with a file that its record does not name, with a named
file that is missing, or with a numbered record that names no receipts.

#### Scenario: A file is not in the record
- **WHEN** a release holds a file that its release record does not name
- **THEN** the installer refuses the release, names the file and changes nothing

#### Scenario: A numbered release has no receipts
- **WHEN** a release record says that the release is numbered and names no receipts
- **THEN** the installer refuses the release and says that a numbered release carries its receipts

### Requirement: Only the exact release that the client recorded is installed

The installer SHALL install only the version, commit and digest that the install folder names.
It SHALL compute the digest of the release record and of every file that the record names, and
SHALL compare them before it writes anything to the install root. It SHALL check every package
that omniGate depends on against the locked list, whether it comes from a folder or from the
package index.

The installer SHALL accept a development build only for a test install. The version of a
development build SHALL carry `dev`.

#### Scenario: A release does not match its digest
- **WHEN** the release that the installer was given does not match the digest in the install folder
- **THEN** the installer stops and changes nothing
- **AND** it names both digests

#### Scenario: Another version is offered
- **WHEN** the install folder names one version and the release is another
- **THEN** the installer refuses and names both versions

#### Scenario: A dependency was changed
- **WHEN** a package in the folder of dependencies does not match the locked list
- **THEN** the installer refuses it, names the package and leaves the version in use as it was

#### Scenario: A development build for a real install
- **WHEN** a development build is offered and the install folder does not say that it is a test install
- **THEN** the installer refuses and says that only a test install takes a development build

### Requirement: A client's values come from its own install folder

The installer SHALL take every value of a client from one install folder, which the client
gives as a path. The installer SHALL have no value of a client built in, and SHALL NOT fill in
a value that is missing. It SHALL NOT fetch or write a client's repository.

The folder SHALL be in a git checkout, with no uncommitted change in the folder. The installer
SHALL record the commit of that checkout with the run. When the client names the commit that it
expects, the installer SHALL refuse any other.

The installer SHALL NOT read, ask for or store a key. An install folder names each key and
where the client keeps it. The installer SHALL refuse a folder in which a value or the name of
a setting looks like a key. The message SHALL name the file and the setting and SHALL NOT
repeat the value.

#### Scenario: Two clients install the same release
- **WHEN** two made-up clients install the same release from their own install folders
- **THEN** each install has its own client's settings
- **AND** nothing of one client is in the other's install root or in a public repository

#### Scenario: The folder has a change that is not committed
- **WHEN** a file in the install folder differs from its commit
- **THEN** the installer refuses and names the file

#### Scenario: Another commit than the expected one
- **WHEN** the client names the commit that it expects, and the checkout is at another
- **THEN** the installer refuses and names both commits

#### Scenario: Someone put a key in the folder
- **WHEN** a file in the install folder holds a token or a private key
- **THEN** the installer refuses, names the file and does not repeat the key

### Requirement: Settings are checked before anything changes

The installer SHALL check the install folder before it changes the version in use. It SHALL
refuse a missing setting, an unknown setting and a setting of the wrong kind, and SHALL name
each one.

The installer SHALL check the service's settings with the check of the version that is to be
installed. A setting SHALL NOT allow more than a shared rule allows. The installer SHALL keep
no copy of its own of the shared rules.

#### Scenario: A setting is unknown
- **WHEN** the install folder holds a setting that the version to be installed does not know
- **THEN** the installer refuses, names the setting and leaves the version in use as it was

#### Scenario: A limit allows more than a shared rule
- **WHEN** a limit in the install folder is higher than a shared rule allows
- **THEN** the installer refuses with the message of the service's own check, which names the limit and the most that is allowed

### Requirement: A clean install puts one checked version in use

For an empty install root the installer SHALL build the version in a folder of its own, run
its install check and only then make it the version in use. The install check SHALL show that
the installed package reports the expected version, that its files match the release record
and that the ring rules pass their own examples.

When any step fails, the installer SHALL leave no version in use and SHALL say which step
failed. It SHALL refuse an install root that holds files which an installer did not write. It
SHALL check that the programs which the version needs are present, SHALL name each missing
one, and SHALL install no system package.

#### Scenario: A clean install passes
- **WHEN** a client installs a release into an empty install root with a correct install folder
- **THEN** that version is in use
- **AND** the record names the version, the digest of the release, the commit of the install folder and the result of the install check

#### Scenario: The install check fails
- **WHEN** the install check of a clean install fails
- **THEN** no version is in use, and the installer names the step that failed

#### Scenario: The install root is not empty
- **WHEN** the install root holds files that an installer did not write
- **THEN** the installer refuses and changes nothing there

#### Scenario: A needed program is missing
- **WHEN** the machine lacks a program that the version needs
- **THEN** the installer names the program and its required version, and installs nothing

### Requirement: An upgrade shows its plan and keeps the client's settings

Before an upgrade changes anything, the installer SHALL show its plan: the version in use, the
new version, and each setting that is new, gone or different. It SHALL go on only with the
client's approval of that exact plan.

The version in use SHALL stay in use until the new version has passed its install check. The
change to the new version SHALL be one step, so that an interrupted run leaves either the old
version or the new one in use. An upgrade SHALL NOT overwrite or change a setting of the
client, in the install folder or in the install root. When the new version needs a setting
that the folder does not have, the installer SHALL name the setting and stop.

An upgrade SHALL go to a newer version only. The installer SHALL keep the version that was in
use before, with the settings that passed with it.

#### Scenario: An upgrade passes
- **WHEN** a client approves the plan of an upgrade and the new version passes its install check
- **THEN** the new version is in use
- **AND** the version from before and its settings are still in the install root

#### Scenario: The plan is not approved
- **WHEN** the installer has shown the plan and the client does not approve it
- **THEN** nothing in the install root has changed

#### Scenario: The plan changed after the approval
- **WHEN** an approval names one plan and the installer would now do another
- **THEN** the installer refuses and shows the new plan

#### Scenario: An upgrade needs a new setting
- **WHEN** the new version needs a setting that the install folder does not have
- **THEN** the installer names the setting and waits for the client's value
- **AND** the version in use stays in use

#### Scenario: An upgrade fails its check
- **WHEN** the new version does not pass its install check
- **THEN** the version from before is still in use, with its settings unchanged

#### Scenario: A run is interrupted
- **WHEN** the installer is stopped at any step of an upgrade
- **THEN** either the old version or the new one is in use, complete
- **AND** the next run says that a run was interrupted and removes what it left

#### Scenario: An upgrade to an older version
- **WHEN** the install folder names a version that is older than the version in use
- **THEN** the installer refuses the upgrade and says that going back is a rollback

### Requirement: A rollback returns to the version and settings from before

A rollback SHALL make the version that was in use before the last change the version in use
again, with the settings that passed with it. It SHALL need no download and no access to the
client's repository. It SHALL run the install check of that version before it changes the
version in use, and the change SHALL be one step.

The installer SHALL refuse a rollback when the install root holds no version from before. It
SHALL NOT go back to a version that failed its install check.

#### Scenario: A rollback passes
- **WHEN** a client rolls back after an upgrade
- **THEN** the version from before is in use with the settings that passed with it
- **AND** the installer used no connection for it

#### Scenario: Nothing to return to
- **WHEN** a client rolls back an install that had one version only
- **THEN** the installer refuses and the version in use stays in use

#### Scenario: The earlier version no longer passes
- **WHEN** the install check of the version from before fails during a rollback
- **THEN** the installer refuses and the version in use stays in use

### Requirement: One run at a time, and every run leaves a record

The installer SHALL allow one run at a time for an install root, and SHALL refuse a second
one while the first is under way. Every run that reached the install root SHALL leave a
record: the time, what was asked, the versions before and after, the digest of the release,
the commit of the install folder, each check with its result, and the outcome. A record SHALL
NOT hold a key.

The installer SHALL say on request which version is in use, which install folder commit it
came from, and whether both match the install folder that it is given.

The installer SHALL refuse an install root whose records were written by a format that it
does not know.

#### Scenario: Two runs at once
- **WHEN** a second run starts for an install root while a run is under way
- **THEN** the second run is refused and changes nothing

#### Scenario: The folder and the machine differ after a rollback
- **WHEN** a client asks for the state after a rollback, and its install folder still names the newer version
- **THEN** the installer shows the version in use, the version that the folder names and that they differ

#### Scenario: The records are from a newer installer
- **WHEN** the records in an install root have a format that the installer does not know
- **THEN** the installer refuses and names the format

### Requirement: The installer starts no work and refuses what this version does not offer

The service of this version starts for a standalone test only. The installer SHALL NOT start a
standing service, create or change a database, enroll a machine or use a key. When an install
folder or a request asks for one of these, the installer SHALL refuse before it changes
anything and SHALL name what is not supported.

The installer SHALL refuse a platform that the release record does not name, and SHALL name
the platform.

#### Scenario: An install asks for a running service
- **WHEN** an install folder asks the installer to keep the service running
- **THEN** the installer refuses and says that this version starts for a standalone test only

#### Scenario: Another platform
- **WHEN** the installer runs on a platform that the release record does not name
- **THEN** it refuses, names the platform and changes nothing

### Requirement: Public install material holds made-up values only

The installer, its templates, its tests and its guides SHALL live in omniGate-code and SHALL
be released with omniGate. They SHALL use only values reserved for examples. They SHALL NOT
hold a real machine name, address, account, limit, connection, key or key location of any
client, Opensoft included.

A person with no access to Opensoft SHALL be able to follow the guide from a fresh public
checkout.

#### Scenario: Someone outside Opensoft installs omniGate
- **WHEN** a person with no access to Opensoft follows the guide from a fresh checkout
- **THEN** they can make their own install folder from the template and install a development build into a test install

#### Scenario: The template is checked
- **WHEN** the tests read every template and example of the install material
- **THEN** every name and address in them is one that is reserved for examples

### Requirement: The three passes are tested alone, by tests that can fail

A clean install, an upgrade and a rollback SHALL each pass from one public checkout, with
development builds that the tests make, with no key and with no connection outside the test
environment. The same tests SHALL pass with made-up install folders for three different kinds
of factory.

A required test that is skipped or does not finish SHALL count as failed. Each group of tests
SHALL have a deliberately broken installer that a named test catches. Every requirement and
every scenario here SHALL have a test. The results SHALL be able to map to the QA Framework's
shared receipt format.

The installer and its tests SHALL NOT change the code of the service or the test kit.

#### Scenario: The three passes
- **WHEN** the tests run from a fresh public checkout with no connection
- **THEN** a clean install, an upgrade and a rollback each pass

#### Scenario: Three kinds of factory
- **WHEN** the same tests run with the install folders of three made-up factories
- **THEN** all pass with no change to the installer's code

#### Scenario: A broken installer
- **WHEN** the tests run with an installer that skips the digest check
- **THEN** the test that it names fails

#### Scenario: A test did not run
- **WHEN** a required install test is skipped
- **THEN** the whole run fails
