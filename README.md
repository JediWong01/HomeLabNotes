# HomeLabNotes
Notes of mine while doing various HomeLab projects
### Project List:
* [Jellyfin Media Server](#jellyfin-media-server-setup)
* [Test Project](#test-project)


## JellyFin Media Server Setup (10/27/26 - 12/3/26)

Link to the tutorial used for this project: https://budgethomelab.com/guides/jellyfin-setup-guide/

## Software Used
* Kali (Virtual Machine)
* Jellyfin
* Docker/ Docker Compose
* Tailscale

### Summary
This was a project started simultaneously with two other people in order to get familiar with "homelabbing", Linux commands, and how to setup a virtual machine. Every week we would meet up and follow the tutorial, only stopping to navigate any issues we encountered or to look up what particular Linux commands meant. While doing this we created a joint Discord sever to record meeting notes on what we accomplished each meeting and a "dictionary" where we would write down any unknown Linux commands we came across from the tutorial for future use. To cap off this project we also created our own Git repositories to make a "journal" of the journey making this project and future homelab projects.

### Key Takeaways
* Setting up a Virtual Machine (Kali) was relatively easy and had no issues creating the initial directories needed for the Jellyfin server
* Docker Compose commands require `sudo`
* Need to log more frequently in this README journal when issues arise so that I can screenshot and catalog them
* Creating a Jellyfin Media Server was a good starting project as it does not require a lot of steps to get up and running and it has lots of room to expand upon

### Challenges
* Getting used to Linux commands was challenging as I was required to look up almost every command needed when setting up the Media Server
* I experienced the most issues when it came to configuring the Docker Compose to work with Jellyfin
* When the tutorial would skip "in-between" steps, due to my inexperience these skips would prove difficult to figure out how to progress past
  * I resolved these issues by consulting a mix of the internet and AI and then would document in the Discord server's dictionary what command was used
* Adding videos onto the Jellyfin server was confusing as I'm currently not used to adding content via filepaths (instead of copying and pasting through Windows Explorer)
![How I resolved adding content via filepath provided through AI](<img width="2000" height="510" alt="image" src="https://github.com/user-attachments/assets/a21e02da-4fab-4243-bc9d-8c782e6afe50" />)


[Screenshot of Jellyfin]

### Future Plans
For this project, I barely scratched the surface of Docker and what it does exactly as I was more focused on figuring out the Linux commands the tutorial required. Redoing this project at a later date when I've gotten comfortable with Linux will be beneficial so that I can focus more on the Docker aspects and see how much I've improved since starting the first time.


## Test Project
