This page is used as a meeting agenda for the weekly TigerOS contributor meeting. Every week, this wiki page is updated with weekly announcements or discussion topics for the next meeting. The template always stays the same, but the content changes based on what we're doing during the week. You can find past revisions / versions of this page [here](https://github.com/RITlug/TigerOS/wiki/Next-meeting-agenda/_history "TigerOS meeting agenda history").

TigerOS contributors are encouraged to add any announcements or tickets they'd like to discuss to the agenda _before the meeting_.


***
The remainder of the semester will be devoted to preparing for ImagineRIT. After ImagineRIT, we will focus on retrospective.

***


# Agenda

| Topic                           | Time          |
|---------------------------------|---------------|
| Arrival / welcome               | 5 min.        |
| Announcements                   | 5 min.        |
| Action items from last meeting  | 10-20 min.    |
| Tickets                         | 30 min.       |
| Open floor                      | Any time left |

# Meeting 10/3 - special agenda; ignore everything from "Announcement" on

* We're almost ready for the beta release
  * Targeting f29
    * @Tjzabel is working on the upgrade
* Most of scripts work has been done
  * @jibby0 will work on continuing this
* CI Updates
  * ISO can now be built from Docker/CI (@ct-martin needs to test on the builder)
  * KGCOE GitLab didn't work out, so using GitLab.com based on ^ working
  * Code and issues will still be maintained on GitHub for easy accessibility to new users
  * @ct-martin will handle getting GitLab.com set up for CI & setting the builder & mirror set up for CI
    * Waiting for another eboard password for GitLab.com <-> GitHub
  * @Tjzabel will help with the build code
* Look at having the default background with a more muted tone
  * @Tjzabel has created a dark background alternative that has been approved as an alternative background choice but on some screens has too much black so default itself
  * @gen1e will take charge of working on a new default with a muted background
  * @gen1e has photos from @ct-martin to work on campus photo backgrounds
* Cleaned up issues
* @ct-martin's Hacktoberfest goal is the website (inc. docs location)
* **We are meeting 3-4pm on Wednesdays, recurring location TBD**


# Announcements

Announcements are anything the rest of the team should know about, but doesn't need discussion. These should be read off by the meeting chair or project lead at the beginning of the meeting and should take about five minutes. Anything that needs to be discussed deeper should wait for tickets.


* We need to plan for ImagineRIT
* 
* 


# Action Items

During a meeting, action items might be assigned to team members for the next week. Anything that needs follow up from a previous meeting should be discussed here. Depending on how many previous action items there are, this could take 10-20 minutes.

**@axk4545**
  * Compartmentalize build machine?
  * Set up Builder with Jenkins and Ansible (may not happen, but documenting)

**@ct-martin**
  * (Unimportant) Work on personal dev instance of TigerOS CI, move from LAN to DMZ

**@Tjzabel**
* Create rpm for Logisim (CSCI250 Version, not upstream)
* Continue adding to TigerOS UI Tweaks
* Check for any packages that need to be turned into RPMs
* 12H time format probably needs to be RPM'ed

**@gen1e**
* Working on survey questions and how to distribute it


# Tickets

Tickets are where most of the meeting time is devoted to. This is when we discuss things that are easier with everyone in the same room. This takes around 30 minutes. Items can be ticket numbers or they can have some details.

**[See all meeting tickets here](https://github.com/RITlug/TigerOS/labels/meeting)**


# Open floor

Anything that doesn't belong anywhere else fits into open floor.

* [First Release Milestone](https://github.com/RITlug/TigerOS/milestone/1); What constitutes a first, working release?
  * This will be a [beta release](https://github.com/RITlug/TigerOS/milestone/4) since we're not as far as we'd like
    * F27, GNOME (done)
    * Scripts broken up
      * What already exists working, more not _needed_
    * Valid RPMs
    * Nothing blatantly broken
    * GTK GUI nice, but not required
  * Formal first release
    * GTK GUI needs to work
    * Proper UX analysis done
      * Changes made as needed based on analysis
    * All metapackages and repackaging that we want are done
* How has the package movement gone? _Have repos, otherwise slow_
* Do we want to remove RPMfusion? Do we still need it? _move to non-foss section of manager_
  * Call this 3rd party tools (similar to Ubuntu and others)?
* where do we want external contributors to focus their efforts? make a list or use labelling. did this get resolved? _defer until first release-ish_
* Maybe move Wiki to TigerOS website to host more content? _discuss when doing beta release_