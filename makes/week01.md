---
layout: page
title: "Make 1: Reverse-Engineering a DH/AI Project"
---

<p class="make-meta">Reverse Engineering</p>

**Project:** [Photogrammar](https://photogrammar.org/), Yale University and the University of Richmond

## 1. What Is Being Made?
The output of this project is a searchable, interactive website and map of around 170,000 photographs taken for the U.S government from 1935 to 1945, during the Great Depression and WWII. The photos came from the Farm Security Administration and the Office of War Information.

There is a U.S map showing where these photos were taken, a timeline of which photographers worked when, and a tree map of different photo themes.

This project creates a unique experience for the viewer. Instead of typing into one search box, you browse the entire collection at the same time. You can click on any state on an interactive map, and that will narrow it down to exactly what you are looking for. This project shows how big and varied the collection is and allows you to wander wherever you want.

## 2. What Is the Project Made From? (Data)
The photos themselves count as the data. Their meta data is the photographers, the month and year, and the location. These come from the Library of Congress, which holds the Farm Security Administration and the Office of War collection. The government made these photos, so you can view them for free.

What is missing is that not every photo had a caption, and many of them are short and vague. Many photos also lack an exact location because they were poorly documented.

Also, the people who are in the photos did not get to choose how these images were presented, which we need to consider when browsing.

## 3. Tools, Algorithms, or Systems
The first version from 2014 used a MySQL database, web map tiles, and JavaScript. It was redesigned in 2020, which was built in React, with a simple interactive map. Data analysis and the code is open source.

It seems as if there was AI used in a few different places. Each photo was run through a neural network that finds visually similar images. That powers the “similar images” feature that this project has.

The similarity suggestions, place-name extraction, and gap-filling are all automated. Choosing the metadata fields, locations, and designing the map and timeline were all decided by humans.

## 4. Human Labor & Decisions
The Farm Security Administration and the Office of War Collection photographers are the data collectors. Some names are Dorothea Lange, Walker Evans, Gordon Parks, and Marion Post Wolcott. They were sent by the government and told what to shoot. After them, the Library of Congress archivists cataloged the collection, and Paul Vanderbilt classified it.

Yale scholars Lauren Tilton, Taylor Arnold, and Laura Wexler cleaned and interpreted this project. The redesign was done by a team at University of Richmond’s Digital Scholarship Lab. Funding came from ACLS and the NEH.

I saw human judgement being shown in the messy metadata and the placing of photos on the map. That was described as the project’s core work. **  
**

## 5. Design as Argument
Putting the photos on a map argues that place matters. The Depression looked very different depending on the region. The linked panels argue that you need to see who, when, where, and what together to understand the archive.

What makes it easy to see is that the archive is bigger than its famous images. People expect to see a lot of Dust Bowl and Southern poverty pictures, but the map highlights many photos from the Northeast and Midwest, plus cities, factories and working conditions.

What makes it hard is that the map dots don’t show how the subjects were chosen, staged, or framed. There is a lot of uncertainty looking at photos from a long time ago, as we may portray them differently than they were meant to be portrayed. Because the map was built by government photographers, archivists, and the projects team, the history could possibly look more neutral than it was.

## Reflection
In Photogrammar, the making happens in layers. First, the government photographers made the images, choosing what to shoot and how they wanted to frame it. Then archivists made order out of the collection by adding captions and sorting the photos into different categories. Finally, the Yale team made a new way to experience the archive. They cleaned up messy data, and placed the photos on a map, letting the users explore it by place, photographer, time and theme. Making here isn’t creating something from scratch, it's organizing, connecting and presenting what already exists so that hidden patterns become visible.

Machines change the scale and the kind of seeing. A neural network compares all 170,000 photos and suggests visual connections that no single person could find. Software pulls names from captions and guesses missing photographers from nearby frames. This lets users move past the famous images and find overlooked ones. But machines also add hidden decisions. A guessed location looks just as certain as a confirmed one, and similar images are judged by patterns that the computer has learned over time, without meaning. Machines speed up the making, but humans still decide what the machine is asked to do, and they are the ones that are responsible for what it gets wrong.

## Attribution & AI Use

- **Project studied:** [Photogrammar](https://photogrammar.org/) (Yale University and the University of Richmond)
- **AI help:** Claude researched articles about how Photogrammar was built and helped with my answers to the five questions. I rewrote the answers and the reflection in my own words.
- **What I checked:** that the facts about the data, tools and team matched the sources below.
- **Sources:** Arnold, Ayers, Madron, Nelson & Tilton, "Visualizing a Large Spatiotemporal Collection of Historic Photography with a Generous Interface" (arXiv, 2020); Yale DH Lab, "Photogrammar" project page; Tilton, Arnold & Leonard, "Photogrammar: Organizing Visual Culture through Geography, Text Mining, and Statistical Analysis" (DH2014 abstract).

- **License:** All Photogrammar photographs come from the Library of Congress FSA/OWI collection and are in the public domain (U.S. government work). My answers and reflection are my own writing.

[← Back to all makes]({{ site.baseurl }}/)
