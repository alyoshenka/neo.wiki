# Project Neo

So, what exactly is going on here? What are our goals?


## Project Proposals
Below is the (most recent) project proposal document, for easy reference.
### Alexi's Component
![CapstoneProposal_v2-1](https://user-images.githubusercontent.com/38815390/230367191-434c2bc7-72f9-45be-b2c8-c6b1537aeb48.jpg)
![CapstoneProposal_v2-2](https://user-images.githubusercontent.com/38815390/230367215-48f36c8d-9014-43a2-b3fc-f713cd06eed2.jpg)
![CapstoneProposal_v2-3](https://user-images.githubusercontent.com/38815390/230367231-1848cba2-e0e1-47a6-a25b-640e708e9ab9.jpg)
![CapstoneProposal_v2-4](https://user-images.githubusercontent.com/38815390/230367253-1178c205-fcb6-4066-a056-396821852a05.jpg)
![CapstoneProposal_v2-5](https://user-images.githubusercontent.com/38815390/230367281-403bf10e-8b52-41cd-b8e5-db2be6318acd.jpg)
### Other Teammate's Components
tbd

## Repository Structure

This project is composed of three separate repositories that work together. This implementation allows for code separation, even though they are all interrelated.

### Repositories
- [Neo](https://github.com/alyoshenka/neo): Manages local device AWS connection listener; ideally runs on local IoT device (Pi, or laptop)
- [Neopolitan](https://github.com/alyoshenka/neopolitan): Library for displaying text on an LED board. Also includes a graphical display for use on a laptop
- [Dibiasky](https://github.com/alyoshenka/dibiasky): Frontend for interfacing with IoT devices

### Making new Issues
add to correct repo
tags?

## Requirement Organization
### Development Log and Time Tracking
The requirement for this project is 275 hours per person. A (rough) hourly breakdown is located in the [Developer Log](https://github.com/alyoshenka/neo/wiki/Developer-Log). This allows an easy way to view hours spent on the project, a helpful way to see where you last left off, and a way for teammates to quickly see others' work. I am tracking hour by hour because it's easiest for me, and you can see in the navigation how I summed my hours for given time periods, but feel free to do it however you want, if at all.

### Project Board Organization
Project board columns and their intended usage (totally up for debate):
- Backlog: Created issues that are not planned for the near future.
- ToDo: "Up next" issues. At present there is no real timeline for these, they're more just "this needs to happen next" or "I'll work on these when I finish something else". This could be changed to a weekly plan so we have a better idea of timeline, but personally I don't feel like it needs to be.
- In Progress: Currently working on (in some capacity). Some of these I'm more passively working on, ie I'll start working on them then leave them here while I work on something else for a bit. 
- Review: Issues that are finished but haven't been added to the weekly report. This makes it easier for me to see exactly what issues I've worked on that week and in combination with my hour log is what I'll use for my weekly check-ins.
- Done: It's finished, covered in my weekly check-in, and reviewed by all team members if necessary.
- No Status: This is where all new issues/PRs get put by default. Ideally we never have things here and use it as a staging area for new issues only right after they are created. When there are 6 columns I have to scroll horizontally to see the whole board and I hate that. lol.

## First Steps