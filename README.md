<h1 align="center">Family Event Management</h1>

<p align="center"><strong>A shared space for families to plan events, chat and keep their memories together.</strong></p>

<p align="center">Angular · TypeScript · C# / ASP.NET Web API</p>

<p align="center"><a href="https://github.com/hadasaGoralnik/familyServer">Server repository</a></p>

<br>

### Overview

Family Event Management is a full stack web application for families and close groups.
Members join a family group, see upcoming events on a shared calendar, plan each event
together, chat with the group and collect photos from every event in one place.

This repository contains the **Angular frontend**. The REST API lives in
[familyServer](https://github.com/hadasaGoralnik/familyServer).

<br>

### Screenshots

<!-- Real application screenshots go in docs/screenshots/. Do not replace these with generated images. -->

<table>
  <tr>
    <td width="50%" valign="top"><p align="center"><em>Screenshot coming soon: Shared calendar</em></p></td>
    <td width="50%" valign="top"><p align="center"><em>Screenshot coming soon: Family chat</em></p></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><p align="center"><em>Screenshot coming soon: Event photo album</em></p></td>
    <td width="50%" valign="top"><p align="center"><em>Screenshot coming soon: Event menu</em></p></td>
  </tr>
</table>

<br>

### Features

**Shared family calendar**
All of a group's events in calendar view. Each event has a type chosen from a
predefined list of event kinds.

**Family chat**
A group chat for each family, showing each member's avatar and message times.

**Event photo albums**
Members upload photos to an event and browse them in a gallery.

**Event menu planning**
Plan the food for an event by course (appetizer, second dish, side dish, main dish, dessert).
Each dish has a quantity and cost, and shows the family member responsible for it and its total cost.

**Family groups**
Create groups, add or remove members and leave a group. New members receive an email
letting them know they were added.

**User accounts**
Sign in, and view and update a personal profile.

<br>

### Tech Stack

**Frontend** &nbsp; Angular 9 · TypeScript · Angular Material · Bootstrap / ng-bootstrap · HTML/CSS

**Calendar and media** &nbsp; angular-calendar · flatpickr · image gallery and carousel components

**Backend** &nbsp; C# · ASP.NET Web API · Entity Framework · SQL Server ([familyServer](https://github.com/hadasaGoralnik/familyServer))

<br>

### Architecture

```
Angular client (this repository)
  ├── calendar, events, menu, chat, groups, users   feature components
  ├── services                                      HTTP calls to the REST API
  └── DTO                                           shared models and request types
              │
              ▼  REST (JSON)
ASP.NET Web API (familyServer)
  └── Ui (controllers) → Bl (services) → Dal (Entity Framework) → SQL Server
```

<br>

### Getting Started

**Requirements:** Node.js, npm and the Angular CLI. The [familyServer](https://github.com/hadasaGoralnik/familyServer) API must be running.

```bash
npm install
npm start
```

Open `http://localhost:4200`. The client expects the API at `https://localhost:44328`.
