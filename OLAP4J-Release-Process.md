# Release Process (VERY ROUGH)

## How to release

This page documents the OLAP4J release process.

### Steps

#### Tidy up outstanding issues

Push off all open issues to the next release; any critical or blocker issues should be resolved on mailing list. Discuss any issues that you are unsure of on the mailing list.
Make sure you have your PGP key entered into :
Your KEYS will then be present in: 
Update CHANGES.txt to reflect release date

#### Verify license compliance (Not yet possible but we should do it)

Verify RAT license checks
    mvn -Paudit package
if all well from preceding step then move onto next step, else let folks know and file JIRA issues; fix them

#### Run Tests

Test out the code and make sure tests pass
    <command to test>

if all well from preceding step, run <command to build release>, else file JIRA issues against <version> in JIRA and let folks known on dev list; fix them

#### Tag and distribute

Tag git with release tag

Create a staged repository at http://**** for maven artifacts. Check the staged repository and if all looks well, close the repository, but don't release it yet).

Upload the artifacts to an agreed site to host RC's
Add CHANGES.txt and KEYS file.

Sign the stuff
Use and run https://github.com/chrismattmann/apachestuff/blob/master/apache_sign_bin_src

Send an email like the following (with subject line: VOTE OLAP4J <version> release) to olap4j-devel@lists.sourceforge.net:

Hi Folks,

I have posted a [Nth] release candidate for the OLAP4J <version> release. The
source code is at:

<place for hosting>

For more detailed information, see the included CHANGES.txt file for details on
release contents and latest changes. The release was made using the OLAP4J 
release process, documented on the Wiki here:

<this wiki url>

The release was made from the OLAP4J <version> tag (<number>) at:

<link to OLAP4J tag>

A staged Maven repository is available at:

<paste link to repository here>

Please vote on releasing these packages as OLAP4J <version>. The vote is
open for at least the next 72 hours.

Only votes from OLAP4J committers are binding, but folks are welcome to check the
release candidate and voice their approval or disapproval. The vote passes
if at least three binding +1 votes are cast.

[ ] +1 Release the packages as OLAP4J <version>

[ ] -1 Do not release the packages because...

Thanks!

<Signed Release Manager>

P.S. Here is my +1.

If VOTE passes with 3+ OLAP4J committer votes, move onto next step. If VOTE does not pass, repeat steps 3-on until it does.
Create a maintenance branch version. This should be created from the VOTEd on tag.

#### Publish to Maven Central

#### Publish release to hosting site


#### Once release hits send announcement email to mailing list. 