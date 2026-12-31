<h1 align="center">Floor Plan Tour</h1>
<h3 align="center">Send a floor plan. Walk through the home.</h3>
<p align="center">A flat drawing becomes a home you can walk through in a web browser, before anything is built.</p>

> **This is a showcase.** The source code is private. Every home here is a **sample**: nobody lives in them and none is for sale.

<p align="center"><img src="screenshots/tower.jpg" alt="A white 15 floor tower with curved, lit balconies at dusk, two pools in front and the city behind" width="900"></p>

<p align="center"><img src="screenshots/lake-villa.jpg" alt="A six level villa with its lights on, across a lake at dusk with snowy mountains behind it" width="900"></p>

## Watch the tower

[![Watch the tower film](screenshots/tower-floor.jpg)](https://github.com/Nolven-Khushal/Floor-Plan-Tour-Showcase/raw/HEAD/video/Tower-Tour.mp4)

**[The tower, 1 min 11 s](https://github.com/Nolven-Khushal/Floor-Plan-Tour-Showcase/raw/HEAD/video/Tower-Tour.mp4)**: fly in, pick a floor, see which flats are free, walk into one. 120 frames a second. The link downloads the file (80 MB).

## Watch the homes

[![Watch the tour](screenshots/opened.jpg)](https://github.com/Nolven-Khushal/Floor-Plan-Tour-Showcase/raw/HEAD/video/Floor-Plan-Tour.mp4)

**[Full tour, 1 min 42 s](https://github.com/Nolven-Khushal/Floor-Plan-Tour-Showcase/raw/HEAD/video/Floor-Plan-Tour.mp4)**: from a drawing to a room, a two bedroom home and a six level lake villa.

It runs at **120 frames a second**. The link downloads the file (87 MB).

## In motion

**Pick a floor and it slides out**

![A floor sliding out of the tower and showing its four flats](gifs/tower-floor.gif)

| The walls rise where the plan puts them | One click changes the whole interior |
|---|---|
| ![A floor plan turning into a furnished room](gifs/plan-to-room.gif) | ![A living room changing between three interiors](gifs/styles.gif) |

**Morning to night**

![Daylight moving through a living room until the lamps come on](gifs/day-to-night.gif)

## What you can do in a home

| | |
|---|---|
| Walk | Move through every room and up every stair with the keyboard, mouse or touch |
| Change the style | Modern, Scandinavian or warm luxury: furniture, floors, walls and lamps together |
| Move the day | A slider from morning to night. The sun crosses the rooms and the lamps come on |
| Lift the roof off | See the whole home from above like a doll's house, and jump into any room |
| Take the tour | One button and the camera shows you around, with each room's name and size |

## Pick a flat in the tower

| | |
|---|---|
| Pick a floor | From the list or on the tower itself. Drag to turn the building |
| See the flats | The floor slides out with its four flats marked free, on hold or sold |
| Filter | Show only 3 BHK or only 2 BHK |
| Walk inside | The flat opens in the same page, with everything in the list above |
| Ask | The enquiry already carries the flat number, type, floor and size |

<table>
<tr><td width="50%"><b>3 BHK living room</b><br><img src="screenshots/flat-living.jpg"></td><td width="50%"><b>Master bedroom</b><br><img src="screenshots/flat-master.jpg"></td></tr>
<tr><td><b>Kitchen</b><br><img src="screenshots/flat-kitchen.jpg"></td><td><b>Balcony over the city</b><br><img src="screenshots/flat-balcony.jpg"></td></tr>
</table>

## The four samples

| Home | What it shows |
|---|---|
| One room | A 582 sq ft living room, from a single drawing |
| Two bedroom home | Kitchen, pooja room, bedrooms and bath in a 27 by 21 foot plan |
| Lake villa | Six levels and 10,168 sq ft, designed by Nolven. It opens with a film across the lake. Pick a floor and the levels above lift away |
| The Terraces | A 15 floor tower with 60 flats, designed by Nolven. A 1,507 sq ft 3 BHK and a 1,184 sq ft 2 BHK are fully built inside |

## Inside the lake villa

<table>
<tr><td width="50%"><b>Hero workshop, in the basement</b><br><img src="screenshots/workshop.jpg"></td><td width="50%"><b>Gaming cafe and comic library</b><br><img src="screenshots/cafe.jpg"></td></tr>
<tr><td><b>Living room, two floors high</b><br><img src="screenshots/living.jpg"></td><td><b>Master bedroom over the lake</b><br><img src="screenshots/master.jpg"></td></tr>
<tr><td><b>Sky lounge</b><br><img src="screenshots/lounge.jpg"></td><td><b>Roof terrace</b><br><img src="screenshots/roof.jpg"></td></tr>
</table>

The suits, comics and games are original designs made for this sample.

## How it is made

```mermaid
flowchart LR
    P[Floor plan] --> M[Walls, doors and windows<br>at the drawn sizes]
    M --> F[Furniture and<br>three interiors]
    F --> L[Light worked out<br>for the whole day]
    L --> H[One web page file<br>opens in a browser]
    H --> C[Script checks sizes,<br>walking and the tour]
```

## Facts

| | |
|---|---|
| What | A service: a floor plan in, a walkable home out |
| Runs on | A web browser, one file per home. No app and no account |
| Built with | Blender, Three.js, JavaScript, Python |
| Checked in the flats | 20 room sizes against the drawings, every room reached on foot, in all three styles |
| Checked in the villa | 31 sizes against its drawing, 46 walking checks and 46 room jumps, in all three styles |
| Status | Four finished samples. Not yet used for a client |
| Not checked yet | A real phone or a low-powered laptop |
| The film | The rooms are filmed from the same homes you walk in. The lake and tower shots are rendered separately from the same models |
| Made up | Which flats are free or sold, and the city around the tower. Two of the four flats on a floor are mirror images; the walk inside shows the unmirrored one |
| Does not | Replace an architect's drawings, or show exact products unless they are supplied |
| Source | Private |

---

Copyright © 2026 Khushal. All rights reserved.
