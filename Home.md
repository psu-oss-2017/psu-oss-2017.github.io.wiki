# PSU CS 461/561
Open Source Software Development  
Summer 2016  (20 June&mdash;12 August)  MW 1300-1520 UH 1145-1405  
Lab: FAB 88-10 (CS Linux Lab)

Welcome.  This Wiki is dedicated to our project course in
open source software development for the UNIX environment.

If you are a student, please begin by registering on this
Wiki by clicking the Edit button at the top of this page.
Use the passcode given to you by email.  A Wiki is a
collaborative web site: once you're registered, you can (and
should) help maintain these pages, and use the site as a
work area.

The course email list (for registered users only) is at
<oss2016@svcs.cs.pdx.edu>
(to sign up, click
[here](http://svcs.cs.pdx.edu/mailman/listinfo/oss2016)).
On the rare occasion that someone is hanging on IRC, they'll
be at
[irc://irc.cat.pdx.edu:6667/osdl](irc://irc.cat.pdx.edu:6667/osdl).

Much information is available at the pages of the
[2015](http://wiki.cs.pdx.edu/oss2015)
offering of this course.

Other offerings that are still available:
[2014](http://wiki.cs.pdx.edu/oss2014),
[2013](http://wiki.cs.pdx.edu/oss2013),
[2012](http://wiki.cs.pdx.edu/oss2012),
[2011](http://wiki.cs.pdx.edu/oss2011),
[2010](http://wiki.cs.pdx.edu/oss2010),
[2009](http://wiki.cs.pdx.edu/oss2009),
[2008](http://wiki.cs.pdx.edu/oss2008),
[2007](http://wiki.cs.pdx.edu/oss2007).

## Contact Info

   * <bart@cs.pdx.edu> -- Bart Massey, your instructor.
   * [support@cat.pdx.edu](mailto:support@cat.pdx.edu) -- For help with systems and software
   * [oss2016@svcs.cs.pdx.edu](mailto:oss2016@svcs.cs.pdx.edu) -- Course e-mail list
   * [irc://irc.cat.pdx.edu](irc://irc.cat.pdx.edu/osdl) --  Course IRC channel

## User and Project Pages

Once we are up and running, every developer/team should put
a link in the [[course_projects|projects]] area.  The pages
of individual users also often have links to project
pages. There's a [[list|project-reqs]] of things that should be on the project page.  You will need to pick a day
and time for your [[final_presentation|presentations]].

   * [[Projects|projects]]


## Web Resources

   * [http://oss.cs.pdx.edu](http://oss.cs.pdx.edu) -- PSU OSS projects.
   * [http://www.cat.pdx.edu](http://www.cat.pdx.edu) -- The PSU Computer Action Team.
   * [/. article](http://slashdot.org/comments.pl?sid=35668&cid=3851076) -- OSS HOWTO (is this the original source?)
   * [On Naming an Open Source Project](http://www.advogato.org/article/67.html)
   * [Ikiwiki Formatting](http://ikiwiki.info/ikiwiki/formatting/) -- Basic formatting for this Wiki engine.
   * [Git User's Manual](http://www.kernel.org/pub/software/scm/git/docs/user-manual.html) -- Git Manual
   * [Official Git Tutorial](http://www.kernel.org/pub/software/scm/git/docs/gittutorial.html) -- Official Git Tutorial
   * [GIT troubleshooting guide- helps resolve ssh issues](http://github.com/guides/addressing-authentication-problems-with-ssh)
   * [apply-license](http://wiki.cs.pdx.edu/forge/apply-license.html) -- Bart's shell script for inserting license info into source code files.  Thanks Bart!
   * [Open Source Licensing: Software Freedom and Intellectual Property Law](http://www.rosenlaw.com/oslbook.htm) by Lawrence Rosen
   * [The Case Against Patents](http://www.tinaja.com/glib/casagpat.pdf)
      * [Bounty Hunters](http://www.greglondon.com/bountyhunters/bountyhunters.htm) A fun metaphorical look at the evolution of patents
   * [Gitosis for git hosting](http://scie.nti.st/2007/11/14/hosting-git-repositories-the-easy-and-secure-way) A great way to host your own remote git repo
   * [A Little bit of OSS humor](http://xkcd.com/225/)
   * [Really good hints for Vim from Bram](http://www.moolenaar.net/habits.html)

### Free Project Hosting

   * [GitHub](http://www.github.com/) - [Git](http://www.git-scm.com/)-based
   * [BitBucket](http://www.bitbucket.org/) - [Mercurial](http://mercurial.selenic.com/)-based
   * [Launchpad](http://launchpad.net/) - [Bazaar](http://bazaar.canonical.com/en/)-based
   * [SourceForge](http://sourceforge.net/) - [Subversion](http://subversion.apache.org/), Git, Mercurial, Bazaar, or [CVS](http://www.nongnu.org/cvs/)-based depending on configuration
   * [Google Code](http://code.google.com/) - Subversion or Mercurial-based depending on configuration

### Entrepreneurship

   * [SCORE](http://www.scorepdx.org/) - Service Corps of Retired Executives: Great for general small-business advice, free.
   * [OTBC](http://otbc.org/) - Oregon Technology Business Center: Business startup incubator, great resources, cheap.
   * [PSBA](http://www.psba.pdx.edu/) - Portland State Business Accelerator: Don't know too much about their current status.
   * [Startup Weekend](http://portland.startupweekend.org/): Good way to get started in a friendly environment.
   * [Calagator](http://calagator.org/): Go network.


## Schedule

<table>
<tr><th>W</th><th>Date</th><th>Topic</th></tr>
<tr><td align="right">1</td><td align="right">20-21 June</td><td><a href="lectures/intro">Introduction, Projects</a></td></tr>
<tr><td align="right">1</td><td align="right">22-23 June</td><td>Open Source Bridge Day</tr>
<tr><td align="right">2</td><td align="right">27-28 June</td><td><a href="lectures/setup.html">Project Setup</a></td></tr>
<tr><td align="right">2</td><td align="right">29-30 June</td><td><a href="lectures/scms.html">Source Code Management; GIT</a></td></tr>
<tr><td align="right">3</td><td align="right">4
July</td><td><b>Independence Day:</b> <em>no class meeting</em></td></tr>
<tr><td align="right">3</td><td align="right">5
July</td><td>Work Day</td></tr>
<tr><td align="right">3</td><td align="right">6-7 July</td><td><a href="lectures/legal1.html">Legal 1</a></td></tr>
<tr><td align="right">4</td><td align="right">11-12 July</td><td><a href="lectures/tools.html">Scripting and Tools</a></td></tr>
<tr><td align="right">4</td><td align="right">13-14 July</td><td><a href="lectures/debugging.html">Debugging</a></td></tr>
<tr><td align="right">5</td><td align="right">18-19
July</td><td><a href="lectures/workflow.html">Workflow</a></td></tr>
<tr><td align="right">5</td><td align="right">20-21 July</td><td>Work Day</td></tr>
<tr><td align="right">6</td><td align="right">25-26 July</td><td><em>Legal/Ethical</em></td></tr>
<tr><td align="right">6</td><td align="right">27-28 July</td><td>Work Day</td></tr>
<tr><td align="right">7</td><td align="right">1-2 Aug </td><td><a href="lectures/deployment.html">Project Deployment</a></tr>
<tr><td align="right">7</td><td align="right">3-4 Aug </td><td><a href="lectures/business.html">Business and Jobs</a></td></tr>
<tr><td align="right">8</td><td align="right">8-9 Aug </td><td>Project Presentations</td></tr>
<tr><td align="right">8</td><td align="right">10-11 Aug </td><td>Project Presentations</td></tr>
</table>

## Final project requirements

Final project due: Friday, August 12th at 5:00 PM

There is a checklist of
[[project_requirements|project-reqs]].
A deduction of between a half-grade and a full
letter grade will generally be the result of failing
to meet these requirements (especially the copyright/license
requirement), so please use this checklist carefully.

There are also [[guidelines|presentation-guide]] for your final presentation.

---

A note on plagiarism: You are expected to follow the PSU
student conduct code.  Plagiarism is using other people's
intellectual work (code, writing, ideas) without proper
attribution.  Open source is all about sharing code and
ideas, but if you take them without saying where you got
them you are a plagiarist; if I catch you I will be
unimaginably unhappy.
