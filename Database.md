# Database

## Forum-data

### Description

Forum data consists of Posts, Topics and Users. Each topic has one or more posts and a user, each post was posted by a user. User is not linked to anything.

Even though tables have IDs such as User ID and Post ID, they are not linked in the database level. You can use the IDs to connect objects together manually though.

INT can be converted to boolean in following cases by formula 0 --> false, 1 --> true

##### Topic
* isQuestion
* isSolved

##### Post
* edited (even though it is a string)

Timestamps (not UNIX) are the following columns

##### Topic
* timestamp
* lastposttime

##### Post
* timestamp

##### User 
* lastonline

Index-column in Post-table can be used to determine the position of the Post in the Topic-chain. Indexing starts from 0.


### Diagram

![yay again](https://s32.postimg.org/iy225wm6t/Forum.png)

### Origin and extraction tools

Data from Qt's forum (forum.qt.io) is downloaded via the forum's API. The class `ParseTopics` is used to download the data and save it in the database. Use the method `ParseTopics.fetch_and_save_newest_topics(n)` from Rails console to save forum data to the database. The heroku site has ~1000 topics worth of data in the database.

## Git-data

### Description

Git-data consists of Repositories, Authors and Commits. Each commit is linked to an Author and a Repository, each Author and Repository are linked to 0 or more commits. This is also done in the ActiveRecord database level.

Commits have a column timestamp which is an UNIX stamp.

Commits of authors with same e-mail address or name were linked to a single author. Authors with no commits were then deleted. This means that if a user had several e-mails data might have e-mail that was used long time ago. This also causes data to be inconsistent if there were many authors with the same name or email and the actual person using the Github profile was different.

### Diagram

![Yay](https://s31.postimg.org/qcdo8aywb/Git_1.png)

### Origin and extraction tools

Git-data was loaded using `ParseGitStats`-class. Method `load_git_repos` gets 100 repositories from QT-project Github profile and clones them, removing all files listable with bash command `ls`. Method `iterate_over_qt_projects` was used with parameter `db` to extract the data to the database. Afterwards method `link_similar_authors_and_their_commits` was run.

To do the same, you need to create `qt-projects` directory to the root of the software. After that you may run

1. ParseGitStats.load_git_repos
1. ParseGitStats.iterate_over_qt_projects "db"
1. ParseGitStats.link_similar_authors_and_their_commits

Git data was derived from the following repositories of [QT-project](https://github.com/qtproject) using GitStats generator of TomGi <https://github.com/tomgi/git_stats>.
  
* education-course-materials
* installer-framework
* learning-guides
* ministro
* mt-cross-tools
* playground-alignedtimer
* playground-mimetypes
* playground-qt-creator-plugin-gammaray
* playground-qt-creator-plugin-scripting
* playground-qtaudio3d
* playground-qtjsonstream
* playground-qtmirserver
* playground-qtmock-ng
* playground-qtprocessmanager
* playground-qtqmlandroid
* playground-qtremoteobjects
* playground-qtsystemtest
* playground-scenegraph
* playground-uihelpers
* pyside-apiextractor
* pyside-generatorrunner
* pyside-pyside
* pyside-pyside-setup
* pyside-pyside-tools
* pyside-shiboken
* qlalr
* qt
* qt-apps-gammaray-plugin-qtivi
* qt-apps-neptune-appstore
* qt-apps-neptune-ui
* qt-apps-qmllive
* qt-apps-snowshoe
* qt-creator
* qt-labs-cinematic3d
* qt-labs-gimp-qmlexporter
* qt-labs-jira2gv
* qt-labs-jom
* qt-labs-messagingframework
* qt-labs-photoshop-qmlexporter
* qt-labs-qbs
* qt-labs-qml-presentation-system
* qt-labs-qsettings-refactor
* qt-labs-qt3d-editor
* qt-labs-qt5-everywhere-demo
* qt-labs-qtaddonmimetype
* qt-labs-qtd3d12window
* qt-labs-qtest-qml
* qt-labs-qtquickcl
* qt-labs-qtscriptgenerator
* qt-labs-qtsensehat
* qt-labs-talk-schedule
* qt-labs-umlquick
* qt-labs-vstools
* qt-labs-weather-app
* qt-mobility
* qt-solutions
* qt3d
* qt5
* qtactiveqt
* qtandroidextras
* qtapplicationmanager
* qtbase
* qtcanvas3d
* qtcharts
* qtchooser
* qtconnectivity
* qtdatavis3d
* qtdeclarative
* qtdeclarative-render2d
* qtdeclarative-testsuites
* qtdoc
* qtdocgallery
* qtenginio
* qtfeedback
* qtftp
* qtgamepad
* qtgraphicaleffects
* qthttp
* qtimageformats
* qtivi
* qtjsbackend
* qtjsondb
* qtlocation
* qtmacextras
* qtmodeling
* qtmultimedia
* qtopcua
* qtpim
* qtproject-github-mirror-script
* qtpurchasing
* qtqa
* qtqa-gerrit
* qtqa-gerrit-plugin-replication
* qtqa-release-testing
* qtqa-sysadmin
* qtqa-testconfig
* qtquick1
* qtquickcontrols
* qtquickcontrols-tizen
* qtquickcontrols2

## Gerrit-data

### Description

Gerrit-data consists of Owner, Change, Code Review, Sanity Review and Message models. Each of these are parsed from JSON presentation of a single change. 

Change, code review, sanity review and message have a single, unique owner linked to them. Detailed presentation in the database diagram.

### Origin and extraction tools

Gerrit-data is downloaded from Gerrit service hosted on https://codereview.qt-project.org/

To download and save `n` Gerrit changes and related data open rails console and run

`ParseGerritData.fetch_and_save_changes_data(n)`

To do the same to changes with status `MERGED` use

`ParseGerritData.fetch_and_save_merged_changes(n)`

Source for ParseGerritData is [here](https://github.com/tintintti/qt-software-project/blob/master/lib/parse_gerrit_data.rb)

##Database diagram
![Database diagram](https://github.com/tintintti/qt-software-project/blob/master/doc/models_complete.png)