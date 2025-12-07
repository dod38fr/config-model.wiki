# Config-Model and `cme`

Config-Model is a tool that assists users in understanding and maintaining the configuration files for a variety of computer software and services. This is done by removing the need to understand the file's syntax (how the information is stored) so the focus can be on working with the information inside it. By creating a simple, intuitive and consistent design for presenting software settings, casual and non-technical users are able to examine/modify their software's configuration and access its full potential without the hassle of ensuring that everything gets recorded in the expected format.

This project has been in development since 2005 and is implemented chiefly in Perl (plus some Tcl/Tk and a few other languages here and there, for flavor) with a highly modular architecture. Those choices were made for several reasons to benefit multiple audiences:
* For end users: So that they only need to install the components required for the interface(s) and specific app/system configurations they're interested in, keeping the on-system footprint small. Once they're in place, the application can be launched at will from the native application launcher or terminal.
* For developers: To make it easy to create extensions that allow the tool to work with their own projects without having to create something from scratch or rely on us to have sufficient resources to do so ourselves.

## Table of Contents

1. [Basic structure](https://github.com/dod38fr/config-model/wiki/Home#basic-structure)
   1. [`cme`](https://github.com/dod38fr/config-model/wiki/Home#cme)
   1. [Config-Model](https://github.com/dod38fr/config-model/wiki/Home#config-model)
1. [Installation](https://github.com/dod38fr/config-model/wiki/Home#installation)
   1. [Directly from CPAN (on any OS)](https://github.com/dod38fr/config-model/wiki/Home#directly-from-cpan-on-any-os)
   1. [GNU/Linux](https://github.com/dod38fr/config-model/wiki/Home#gnulinux)
      1. [DEB-based (Debian / PureOS / Trisquel / Ubuntu)](https://github.com/dod38fr/config-model/wiki/Home#deb-based-debian--pureos--trisquel--ubuntu)
      1. [RPM-based (Fedora / Mageia)](https://github.com/dod38fr/config-model/wiki/Home#rpm-based-fedora--mageia)
1. [Project objectives](https://github.com/dod38fr/config-model/wiki/Home#project-objectives)
1. [Documentation index](https://github.com/dod38fr/config-model/wiki/Home#documentation-index)
1. [Glossary](https://github.com/dod38fr/config-model/wiki/Home#glossary)
1. [Points of Contact](https://github.com/dod38fr/config-model/wiki/Home#points-of-contact)

## Basic structure

Several core elements are common to most installations, chief among them:

### `cme`

This is the main entry point (command) used to launch Config-Model from the terminal, provided by the [App-Cme](https://metacpan.org/dist/App-Cme) module on [CPAN](#Glossary) ([official documentation](https://metacpan.org/dist/App-Cme/view/bin/cme)); additional guidance is available in this wiki on the [Using cme](Using cme) page.

### [Config-Model](https://metacpan.org/pod/Config::Model)

A Perl module containing the core framework, responsible for connecting the extension modules that targets specific applications or systems with one of the available Config-Model interfaces.

## Installation
### Directly from CPAN (on any OS)

[![CPAN package](https://repology.org/badge/version-for-repo/cpan/perl%3Aconfig-model.svg)](https://repology.org/project/perl%3Aconfig-model/versions)
 **<sup>●</sup>** [![MetaCPAN package page](https://repology.org/badge/version-for-repo/metacpan/perl%3Aconfig-model.svg)](https://metacpan.org/dist/Config-Model)
> [!NOTE]
> _Elevated privileges may be required on some systems, i.e. `sudo` on GNU/Linux, Administrator (Admin) rights on Windows, etc._

The project can be installed on almost any system that has a working Perl interpreter installed by way of any of the popular tools for installing Perl modules directly from CPAN, Perl's native module repository, namely:

- [**CPAN**](https://metacpan.org/pod/CPAN) (the default installer)

   `perl -MCPAN -e 'install App::Cme'`
- [**cpanminus**](https://metacpan.org/pod/App::cpanminus) (a simpler alternative)

   `cpanm -v App::Cme`

    _This tool consists of a single Perl script capable of installing/updating/removing most CPAN modules using only Perl itself and the `tar` compression utility.<br />  If you already have both of those (and `curl`) installed and want to use cpanminus, adding it to your system is as simple as executing this terminal one-liner: `curl -L https://cpanmin.us | perl - --sudo App::cpanminus`_
- [**CPANPLUS**](https://metacpan.org/pod/CPANPLUS) (an older, more powerful option)

   `cpanp -i --verbose App::Cme`

### GNU/Linux

#### DEB-based (Debian / PureOS / Trisquel / Ubuntu)

[![Debian 11 ("Bullseye" / "oldoldstable") package](https://repology.org/badge/version-for-repo/debian_11/perl%3Aconfig-model.svg?header=Debian%2011)](https://packages.debian.org/bullseye/libconfig-model-perl "Debian 11 (&quot;Bullseye&quot; / &quot;oldoldstable&quot;) package")
 **<sup>●</sup>** [![Debian 12 ("Bookworm" / "oldstable") package](https://repology.org/badge/version-for-repo/debian_12/perl%3Aconfig-model.svg?header=Debian%2012)](https://packages.debian.org/bookworm/libconfig-model-perl "Debian 12 (&quot;Bookworm&quot; / &quot;oldstable&quot;) package")
 **<sup>●</sup>** [![Debian 13 ("Trixie" / "stable") package](https://repology.org/badge/version-for-repo/debian_13/perl%3Aconfig-model.svg?header=Debian%2013)](https://packages.debian.org/trixie/libconfig-model-perl "Debian 13 (&quot;Trixie&quot; / &quot;stable&quot;) package")
 **<sup>●</sup>** [![Debian 14 ("Forky" / "testing") package](https://repology.org/badge/version-for-repo/debian_14/perl%3Aconfig-model.svg?header=Debian%2014)](https://packages.debian.org/forky/libconfig-model-perl "Debian 14 (&quot;Forky&quot; / &quot;testing&quot;) package")

[![PureOS "Amber" package](https://repology.org/badge/version-for-repo/pureos_amber/perl%3Aconfig-model.svg?header=PureOS%20Amber)](https://software.pureos.net/package/bin/pureos/amber/libconfig-model-perl "PureOS &quot;Amber&quot; package")
 **<sup>●</sup>** [![PureOS "Byzantium" package](https://repology.org/badge/version-for-repo/pureos_byzantium/perl%3Aconfig-model.svg?header=PureOS%20Byzantium)](https://software.pureos.net/package/bin/pureos/byzantium/libconfig-model-perl "PureOS &quot;Byzantium&quot; package")
 **<sup>●</sup>** [![PureOS "Landing" package](https://repology.org/badge/version-for-repo/pureos_landing/perl%3Aconfig-model.svg?header=PureOS%20Landing)](https://software.pureos.net/package/bin/pureos/landing/libconfig-model-perl "PureOS &quot;Landing&quot; package")
 **<sup>●</sup>** [![Trisquel 10.0 "Nabia" package](https://repology.org/badge/version-for-repo/trisquel_10_0/perl%3Aconfig-model.svg?header=Trisquel%2010.0)](https://packages.trisquel.org/nabia/libconfig-model-perl "Trisquel 10.0 &quot;Nabia&quot; package")
 **<sup>●</sup>** [![Trisquel 11.0 "Aramo" package](https://repology.org/badge/version-for-repo/trisquel_11_0/perl%3Aconfig-model.svg?header=Trisquel%2011.0)](https://packages.trisquel.org/aramo/libconfig-model-perl "Trisquel 11.0 &quot;Aramo&quot; package")

[![Ubuntu 14.04 LTS "The Trusty Tahr" package](https://repology.org/badge/version-for-repo/ubuntu_14_04/perl%3Aconfig-model.svg?header=Ubuntu%2014.04%20LTS)](https://launchpad.net/ubuntu/+source/libconfig-model-perl "Ubuntu 14.04 LTS &quot;The Trusty Tahr&quot; package")
 **<sup>●</sup>** [![Ubuntu 16.04 LTS "The Xenial Xerus" package](https://repology.org/badge/version-for-repo/ubuntu_16_04/perl%3Aconfig-model.svg?header=Ubuntu%2016.04%20LTS)](https://launchpad.net/ubuntu/+source/libconfig-model-perl "Ubuntu 16.04 LTS &quot;The Xenial Xerus&quot; package")
 **<sup>●</sup>** [![Ubuntu 18.04 LTS "The Bionic Beaver" package](https://repology.org/badge/version-for-repo/ubuntu_18_04/perl%3Aconfig-model.svg?header=Ubuntu%2018.04%20LTS)](https://launchpad.net/ubuntu/+source/libconfig-model-perl "Ubuntu 18.04 LTS &quot;The Bionic Beaver&quot; package")
 **<sup>●</sup>** [![Ubuntu 20.04 LTS "The Focal Fossa" package](https://repology.org/badge/version-for-repo/ubuntu_20_04/perl%3Aconfig-model.svg?header=Ubuntu%2020.04%20LTS)](https://launchpad.net/ubuntu/+source/libconfig-model-perl "Ubuntu 20.04 LTS &quot;The Focal Fossa&quot; package")
 **<sup>●</sup>** [![Ubuntu 22.04 LTS "The Jammy Jellyfish" package](https://repology.org/badge/version-for-repo/ubuntu_22_04/perl%3Aconfig-model.svg?header=Ubuntu%2022.04%20LTS)](https://packages.ubuntu.com/jammy/libconfig-model-perl "Ubuntu 22.04 LTS &quot;The Jammy Jellyfish&quot; package")
 **<sup>●</sup>** [![Ubuntu 24.04 LTS "The Noble Numbat" package](https://repology.org/badge/version-for-repo/ubuntu_24_04/perl%3Aconfig-model.svg?header=Ubuntu%2024.04%20LTS)](https://packages.ubuntu.com/noble/libconfig-model-perl "Ubuntu 24.04 LTS &quot;The Noble Numbat&quot; package")
 **<sup>●</sup>** [![Ubuntu 25.04 "The Plucky Puffin" package](https://repology.org/badge/version-for-repo/ubuntu_25_04/perl%3Aconfig-model.svg?header=Ubuntu%2025.04)](https://packages.ubuntu.com/plucky/libconfig-model-perl "Ubuntu 25.04 &quot;The Plucky Pangolin&quot; package")
 **<sup>●</sup>** [![Ubuntu 25.10 "The Questing Quokka" package](https://repology.org/badge/version-for-repo/ubuntu_25_10/perl%3Aconfig-model.svg?header=Ubuntu%2025.10)](https://packages.ubuntu.com/questing/libconfig-model-perl "Ubuntu 25.10 &quot;The Questing Quokka&quot; package")
 **<sup>●</sup>** [![Ubuntu 26.04 LTS "The Resolute Raccoon" package](https://repology.org/badge/version-for-repo/ubuntu_26_04/perl%3Aconfig-model.svg?header=Ubuntu%2026.04%20LTS)](https://packages.ubuntu.com/resolute/libconfig-model-perl "Ubuntu 26.04 LTS &quot;The Resolute Raccoon&quot; package")

The core functionality of Config-Model can be installed on these operating systems with just the `cme` packages, which declares dependencies on the other core packages and will install them as well if not already present. The names of other packages related to Config-Model in the Debian/Ubuntu package archives with the most reported installations are:<br /> `libconfig-model-approx-perl`, `libconfig-model-cursesui-perl`, `libconfig-model-dpkg-perl`, `libconfig-model-lcdproc-perl`, `libconfig-model-openssh-perl`, `libconfig-model-perl`, `libconfig-model-systemd-perl` and `libconfig-model-tkui-perl`

- Using APT: `[sudo] apt -y install cme`

   _See also:_ Other Config-Model extension packages [packaged for Debian](http://packages.debian.org/search?keywords=libconfig-model&searchon=names&suite=all&section=all), [packaged for Trisquel](https://packages.trisquel.org/search?keywords=libconfig-model&searchon=names&suite=all&section=all) and [packaged for Ubuntu](https://packages.ubuntu.com/search?keywords=libconfig-model&searchon=names&suite=all&section=all)

#### RPM-based (Fedora / Mageia)

[![Fedora 37 package](https://repology.org/badge/version-for-repo/fedora_37/perl%3Aconfig-model.svg?header=Fedora%2037)](https://koji.fedoraproject.org/koji/buildinfo?buildID=2043750 "Fedora 37 package")
 **<sup>●</sup>** [![Fedora 38 package](https://repology.org/badge/version-for-repo/fedora_38/perl%3Aconfig-model.svg?header=Fedora%2038)](https://koji.fedoraproject.org/koji/buildinfo?buildID=2123373 "Fedora 38 package")
 **<sup>●</sup>** [![Fedora 39 package](https://repology.org/badge/version-for-repo/fedora_39/perl%3Aconfig-model.svg?header=Fedora%2039)](https://koji.fedoraproject.org/koji/buildinfo?buildID=2263404 "Fedora 39 package")
 **<sup>●</sup>** [![Fedora 40 package](https://repology.org/badge/version-for-repo/fedora_40/perl%3Aconfig-model.svg?header=Fedora%2040)](https://koji.fedoraproject.org/koji/buildinfo?buildID=2378646 "Fedora 40 package")
 **<sup>●</sup>** [![Fedora 41 package](https://repology.org/badge/version-for-repo/fedora_41/perl%3Aconfig-model.svg?header=Fedora%2041)](https://koji.fedoraproject.org/koji/buildinfo?buildID=2546583 "Fedora 41 package")
 **<sup>●</sup>** [![Fedora 42 package](https://repology.org/badge/version-for-repo/fedora_42/perl%3Aconfig-model.svg?header=Fedora%2042)](https://koji.fedoraproject.org/koji/buildinfo?buildID=2592589 "Fedora 42 package")
 **<sup>●</sup>** [![Fedora 43 package](https://repology.org/badge/version-for-repo/fedora_43/perl%3Aconfig-model.svg?header=Fedora%2043)](https://koji.fedoraproject.org/koji/buildinfo?buildID=2764183 "Fedora 43 package")

[![Mageia 8 package](https://repology.org/badge/version-for-repo/mageia_8/perl%3Aconfig-model.svg?header=Mageia%208)](https://madb.mageialinux-online.org/rpmshow?rpm=perl-Config-Model&repo=8-SRPMS-core-release&distribution=8&architecture=x86_64&graphical=0 "Mageia 8 package")
 **<sup>●</sup>** [![Mageia 9 package](https://repology.org/badge/version-for-repo/mageia_9/perl%3Aconfig-model.svg?header=Mageia%209)](https://madb.mageialinux-online.org/rpmshow?rpm=perl-Config-Model&repo=9-SRPMS-core-release&distribution=9&architecture=x86_64&graphical=0 "Mageia 9 package")
 **<sup>●</sup>** [![Mageia "Cauldron" package](https://repology.org/badge/version-for-repo/mageia_cauldron/perl%3Aconfig-model.svg?header=Mageia%20%22Cauldron%22)](https://repology.org/project/perl%3Aconfig-model/versions "Mageia &quot;Cauldron&quot; package")

- Using DNF: `dnf install perl-Config-Model`
- Using YUM: `yum install perl-Config-Model`

## Project objectives

 _Main page:_ [Objectives and Properties](https://github.com/dod38fr/config-model/wiki/Objectives-and-properties-of-config-model)

- Provide non-technical users an easy way to learn and manage the configuration of their application with less confusion and potential for mistakes.
- Provide an automated way for users to quickly migrate their existing configurations after upgrades or when file formats change.
- Create a user-friendly tool with sufficient flexibility to be used to manage other kinds of structured data that can be stored as plain text and is valuable to users (i.e. unrelated to software settings), without requiring them to use a text editor.
- Provide developers a framework to record the full range of configurable options and their acceptable values in a way that helps users to understand them and minimize the work required to do so. This can be done to enrich existing documentation or in lieu of it, when Config-Model is integrated as the project's configuration interface. This is done with the hope that it will prompt developers to carefully consider how they implement and structure their configuration systems, especially when changes are made in regard to file formats and/or locations.

## Documentation index

- Applications supported by Config-Model (`cme`):
  - [Debian packaging files](https://github.com/dod38fr/config-model/wiki/Managing-Debian-packages-with-cme) (`debian/control`, `debian/copyright`, etc.)
    - [`debian/copyright`](https://github.com/dod38fr/config-model/wiki/Updating-debian-copyright-file-with-cme)
  - [LCDproc](https://github.com/dod38fr/config-model/wiki/Managing-Lcdproc-configuration-with-cme)
  - [OpenSSH](https://github.com/dod38fr/config-model/wiki/Managing-OpenSsh-configuration-with-cme)
  - [systemd](https://github.com/dod38fr/config-model/wiki/Managing-systemd-configuration-with-cme)
- Getting started:
  - [Downloading Config-Model](https://github.com/dod38fr/config-model/wiki/Download)
  - [Using `cme` to view or edit configuration files](https://github.com/dod38fr/config-model/wiki/Using-cme)
  - [Creating models: Add full support for new configuration files](https://github.com/dod38fr/config-model/wiki/Creating-models)
    - [Introduction to model creation](https://metacpan.org/dist/Config-Model/view/lib/Config/Model/Manual/ModelCreationIntroduction.pod)
    - [Creating a configuration model from application documentation](https://metacpan.org/dist/Config-Model/view/lib/Config/Model/Cookbook/CreateModelFromDoc.pod)
    - [Creating a model with advanced features](https://metacpan.org/dist/Config-Model/view/lib/Config/Model/Manual/ModelCreationAdvanced.pod)
  - [Real world examples of Config-Model in use](https://github.com/dod38fr/config-model/wiki/Real-life-examples)
  - [Créer un éditeur graphique de configuration avec Perl (1ère partie)](https://connect.ed-diamond.com/GNU-Linux-Magazine/glmf-117/configmodel-creer-un-editeur-graphique-de-configuration-avec-perl-1ere-partie) _"Creating a graphical configuration editor using Perl's Config::Model module, Part 1" – printed in GNU/Linux Magazine No. 117, June 2009 (in French)_
  - [Créer un éditeur graphique de configuration avec Perl (2e partie)](https://connect.ed-diamond.com/GNU-Linux-Magazine/glmf-120/configmodel-creer-un-editeur-graphique-de-configuration-avec-perl-2e-partie) _"Creating a graphical configuration editor using Perl's Config::Model module, Part 2" – printed in GNU/Linux Magazine No. 120, October 2009 (in French)_
- Maintenance
  - [How to add a new parameter to an existing model](https://github.com/dod38fr/config-model/wiki/How-to-add-a-new-parameter-to-an-existing-model)
  - [How to test configuration models](https://ddumont.wordpress.com/2011/10/30/configmodel-how-to-test-configuration-models/)
- Advanced usage
  - [Configuration documentation generation with Config::Model](https://ddumont.wordpress.com/2011/04/08/configuration-doc-generation-with-configmodel/)
  - [Generate an editor from a configuration template file with Perl](https://ddumont.wordpress.com/2011/07/03/generate-a-configuration-editor-from-a-config-template-file-with-perl-lcdproc-example/) _Example using LCDproc_
  - [Upgrading configuration files during package upgrade: A proposal](https://wiki.debian.org/PackageConfigUpgrade)
- Project details:
  - [Objectives and properties of Config-Model](https://github.com/dod38fr/config-model/wiki/Objectives-and-properties-of-config-model)
- Reference documents:
  - [Available models and backends](https://github.com/dod38fr/config-model/wiki/Available-models-and-backends)
  - [Config-Model design](https://github.com/dod38fr/config-model/wiki/Config-model-design)
  - [Config::Model documentation on CPAN](https://metacpan.org/search?size=50&q=Config-Model)
  - [Other Config::Model modules and extensions on CPAN](https://metacpan.org/author/DDUMONT)
- FOSDEM 2011 talks about Config-Model by the developer
  - [Sharing package description &lsqb;and translations&rsqb; between distributions](https://www.youtube.com/watch?v=t4xS4F779fg) _([slides](https://config-model.sourceforge.net/config-mode-en-fosdem2011.pdf))_
  - [Configuration data upgrade during package upgrade](https://www.youtube.com/watch?v=OXWQQawLWUc) _([slides](https://config-model.sourceforge.net/packaging-with-config-model-fosdem2011.pdf))_

## Glossary

- **CPAN**

    The [**Comprehensive Perl Archive Network**](https://www.cpan.org/), a repository that freely distributes all 225,054 published Perl modules (count as of December 2025); see also their [Getting started](https://www.cpan.org/modules/INSTALL.html) page.

## Points of Contact

- Author: **Dominique Dumont** ([ddumont＠cpan.org](mailto:ddumont@cpan.org), [domi.dumont＠free.fr](mailto:domi.dumont@free.fr) or [dod＠debian.org](mailto:dod@debian.org))
- Source Code Repository: [**dod38fr / config-model**](https://github.com/dod38fr/config-model), publicly available on GitHub
