# DCSS Servers and Infrastructure

## Playable servers

These are servers that players can play DCSS on.

Deployment scheme: these servers have a jury-rigged set of scripts
(https://github.com/crawl/dgamelaunch and
https://github.com/crawl/dgamelaunch-config) to maintain a local clone of the
main crawl repository, pulling periodically via cron-job. Each server builds
crawl binaries separately, copying them into a chroot in which the webtiles
server is deployed. The webtiles server itself is partially updated whenever
trunk updates are installed from the master branch, but the webserver itself
is rarely restarted, and so changes do not come into effect without manual
restarts.

Name | Distribution | GCC Version | HTTPS | Notes
-----|--------------|-------------|-------|------
CPO | ubuntu 16.04 xenial LTS | gcc 9.2 | ✔ YES | No SSH, no chroot
CAO | debian 7 wheezy |  gcc 4.7.2 | NO | 
CDO | debian 8 jessie |  gcc 4.9.2 | N/A | No webtiles
CKO | debian 9 stretch |  gcc 6.3.0 | ✔ YES | 
CUE | unknown |  gcc 6.3.0 | ✔ YES | 
CBRO | ubuntu 12.04 precise LTS |  gcc 4.7.3 | NO | 
LLD | ubuntu 16.04 xenial LTS |  gcc 5.5.0 | NO | 
CWZ | ubuntu 14.04 trusty LTS |  gcc 5.4.1 | NO |
CXC | debian (unknown) | gcc 6.3.0 | ✔ YES |
CNC | [ubuntu 24.04 noble LTS](https://hub.docker.com/_/ubuntu) | gcc 13.2.0 | ✔ YES | No chroot, Containerized

## Scoring servers

All of these servers poll milestones/wins/deaths from all of the playable
servers listed above.

### Sequell

*Sequell* is the IRC bot for querying stats and games on ##crawl.

Repository: https://github.com/crawl/sequell.

Deployment: manually deployed by greensnark.

### Scoring

*Scoring* maintains the pages at http://crawl.akrasiac.org/scoring/. As well as
polling all playable servers, the scoring server also maintains a DB to avoid
reprocessing all milestones (there are a lot).

Repository: https://github.com/crawl/scoring/.

Deployment: manually deployed on CAO.

### Tourney

*Tourney* maintains the pages at https://crawl.develz.org/tournament/
every tournament. The tourney server is only run during each tournament.
Afterwards, the HTML files it builds are kept, but the server itself and
its databases are turned down; scores of past tournaments are kept only
in the HTML files.

Repository: https://github.com/crawl/dcss_tourney.

Deployment: manually deployed on CDO for the last two tournaments.

### CSDC scoring

The *Crawl Sudden Death Challenges* are periodic competitions where players get
one chance to win each challenge; more information available at
https://csclub.uwaterloo.ca/~ebering/crawl/csdc/.

Repository: https://github.com/ebering/csdc-scoreboard.

Deployment: manually deployed by ebering.

## Tavern

*Tavern* is a phpBB instance hosted at https://crawl.develz.org/tavern/.
It shares login credentials with Mantis.

Deployment: manually deployed on CDO.

## Mantis

*Mantis* is an instance of the Mantis issue tracker, hosted at
https://crawl.develz.org/mantis/.

Deployment: manually deployed on CDO.

Version: 1.1.8
