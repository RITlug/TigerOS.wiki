This page is used as a meeting agenda for the weekly TigerOS contributor meeting. Every week, this wiki page is updated with weekly announcements or discussion topics for the next meeting. The template always stays the same, but the content changes based on what we're doing during the week.

TigerOS contributors are encouraged to add any announcements or tickets they'd like to discuss to the agenda _before the meeting_.


# Agenda

| Topic                           | Time          |
|---------------------------------|---------------|
| Arrival / welcome               | 5 min.        |
| Announcements                   | 5 min.        |
| Action items from last meeting  | 10-20 min.    |
| Tickets                         | 30 min.       |
| Open floor                      | Any time left |


# Announcements

Announcements are anything the rest of the team should know about, but doesn't need discussion. These should be read off by the meeting chair or project lead at the beginning of the meeting and should take about five minutes. Anything that needs to be discussed deeper should wait for tickets.

* [Example] New software added to package collection (**@jflory7**)
* UEFI installs currently broken, investigating
* No new builds this week


# Action items from last meeting

During a meeting, action items might be assigned to team members for the next week. Anything that needs follow up from a previous meeting should be discussed here. Depending on how many previous action items there are, this could take 10-20 minutes.

* **@jflory7**: Example action item (_due_: 2024-01-01)
* **@axk4545**: fix/cleanup dash to dock
* **@ctmartin**: investigate options to be distro agnostic (_due_: 2017-10-27), rerun build (_due_: 2017-10-20, 4PM)
* **@Tjzabel**: dark theme, test UEFI build, lockscreen, clock
* **@axk4545**: MakerFaire stuff (demo machine, maybe Ubuntu too?) 
* **@josh1147582**: wifi setup tutorial 


# Tickets

Tickets are where most of the meeting time is devoted to. This is when we discuss things that are easier with everyone in the same room. This takes around 30 minutes. Items can be ticket numbers or they can have some details.

* #58 still under investigation, may be mock related comparing working with respins and Korora devs
* #45 would someone like to take on creating a lockscreen? should this be added to our UI package?
* #46 this would be in the GDM conf. Can we action this to be added to our UI package?
* #35 is now an issue again as we will be including the GNOME wallpaper package. cation item to investigate how this works


# Open floor

Anything that doesn't belong anywhere else fits into open floor.

* Do we want a general UI tweaks package? What should it have?
* Can someone reach out to/check in with 3rd party upstreams about their plans for packaging?
* Move to being distro (and possibly DE) agnostic
    * Bundle out scripts in several different package formats. (deb, rpm, bash...).
    * Probably wouldn't require as much maintenance as it seems: software for departments doesn't change very often.
    * Would either need to be self-hosted, or spread across different hosts (COPR, Launchpad, etc.).
* **@Tjzabel** suggested a "bridge" of some sort for the CS department's *try* software. 
    * Some software won't be available for repackaging, either due to licencing, or by design. The creation of "bridges" is worth discussing.
* **@jflory7**: How we store meeting minutes / notes
    * Take 5-10 minutes after every meeting to update ticket comments / metadata?