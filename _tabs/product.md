---
icon: fas fa-comments
order: 1
title: Product
description: Ask about millions of properties in plain language, and know how far to trust the answer.
---

> **In development.** This page describes what Lixel is building.
{: .prompt-info }

## A conversation with the world, at scale, that you can trust

Maps record what someone decided to record. Imagery holds far more: what's being built, what's been abandoned, what's recovering, what's about to change. Almost none of it has ever been written down.

Lixel is building a way to ask. You describe what you want to understand about a property, in plain language, and get the answer for one property or for millions of them.

The questions we care about are the ones no database holds, because someone has to look and judge:

- Which buildings have been abandoned?
- Where has construction started, and then stalled?
- Which neighborhoods are rebuilding after a fire, and which aren't?

## From one property to a country

It starts with one building, in Louisville, Kentucky, photographed from the air in five directions.

Nobody drew the walls you see here. Software starts with the building's outline from a public map, then works out the height of the ground and the roof by finding where the photographs agree. That gives a simple 3D shape. Because the camera's position and angle are known for every photograph, the software can project the roof and each wall into all five, so the same wall is known as the same wall wherever it appears. Five separate pictures become one building.

<style>
  .property-views { display: grid; grid-template-columns: repeat(3, 1fr); gap: 0.5rem; margin: 1.25rem 0 0.5rem; }
  .property-views img { width: 100%; height: auto; margin: 0; border-radius: 4px; }
  .property-views a { display: block; margin: 0 !important; }
  .property-note { font-size: 0.85rem; color: var(--text-muted-color); }
  .content .ask { width: fit-content; max-width: 85%; margin: 1.5rem 0 0.75rem auto; padding: 0.5rem 1rem; border: 1px solid #ffce1d; border-radius: 1rem 1rem 0.2rem 1rem; }
  .content .answer { max-width: 85%; margin: 0 0 1.25rem; padding-left: 1rem; border-left: 3px solid var(--text-muted-color); }
  .content img.wide-view { border-radius: 4px; }
  @media (max-width: 575px) { .property-views { grid-template-columns: repeat(2, 1fr); } }
</style>

<div class="property-views">
  <img src="/assets/img/example/north.webp" width="485" height="485" alt="A one-story building with a small copper-colored dome at its corner and a covered drive-through, seen from the air at an angle, looking north">
  <img src="/assets/img/example/north-parts.webp" width="485" height="485" alt="The same view with the roof shaded red and each wall shaded by the direction it faces">
  <img src="/assets/img/example/east-parts.webp" width="486" height="486" alt="The building looking east, roof and walls shaded">
  <img src="/assets/img/example/south-parts.webp" width="471" height="471" alt="The building looking south, roof and walls shaded">
  <img src="/assets/img/example/west-parts.webp" width="579" height="579" alt="The building looking west, roof and walls shaded">
  <img src="/assets/img/example/above-tree.webp" width="521" height="521" alt="The building from straight above, with one tree crown outlined in green where it reaches over the edge of the roof">
</div><p class="property-note">Red is the roof, and each other color is a direction a wall faces. In the last view, green outlines a tree that reaches over the roof.</p>

<p class="ask">Is this a bank? If so, how big is it?</p>
<p class="answer">Most likely, yes. It has a formal entrance, with white columns under a copper-colored dome, a glass front, and a covered drive-through with drive-up lanes. Together, those point to a bank branch. It covers about 3,400 square feet, and the roof is about 16 feet above the ground. I measured that from the photographs, and a separate lidar survey agrees.</p>
<p class="ask">Is it in a flood zone?</p>
<p class="answer">FEMA's map puts it in zone X, an area of minimal flood hazard.</p>
<p class="ask">Are there any trees over the roof?</p>
<p class="answer">At least one. It reaches over the edge by the entrance and covers a little under 2% of the roof.</p>
<p class="ask">What about the rest of the neighborhood?</p>
<p class="answer">About three in ten buildings have trees over the roof. They're lit in gold. There are roughly 750 buildings here, counting garages and sheds.</p>

<img class="wide-view" src="/assets/img/example/neighborhood.webp" width="1680" height="1120" alt="The whole neighborhood from above, darkened to navy, with a few hundred buildings lit in gold among the streets and trees">

<p class="ask">And the whole country?</p>
<p class="answer">The same question, asked of more than 100 million buildings. That's the scale this is being built for.</p>

<img class="wide-view" src="/assets/img/example/country.webp" width="1680" height="1120" alt="A relief map of the lower 48 states in dark navy, with small gold lights scattered where people live, thickest around the big cities">

<p class="property-note">Imagery: KyFromAbove, Kentucky Division of Geographic Information; USDA NAIP. Lidar: KyFromAbove. Building outlines: © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors, with the drive-through's position, size and height corrected using lidar. Flood zone: FEMA. US map: U.S. Census Bureau, Natural Earth; its gold lights are an illustration, scattered by population.</p>

## Understand

You shouldn't need a list of ready-made attributes to choose from. Describe something new, and the system learns to recognize it in imagery. It brings in the maps and other spatial data around a property too, so an answer comes with its context.

It's a conversation because it goes both ways. You ask, it answers, you correct it, and it gets better.

## Scale

**The next frontier for AI isn't only what models can do. It's what we can afford to ask them.**

Frontier vision models can already look at a picture of a property and reason about it. Running them on every property in a country is another matter: it would take too long and cost far too much.

So we use them as teachers. What they know branches into many small, fast experts that, together, can go everywhere. That brings much of the power of a frontier model to millions of properties, at a small fraction of the cost and time.

## Trust

You don't understand something until you know how well you know it. So measurement isn't a last step here; everything else rests on it.

Results are checked against ground truth across different kinds of places, because a method that works in a dense suburb can fail in a forest or on a steep hillside. You see where an answer holds up, and where it doesn't.

Underneath is a remote sensing pipeline built with the same care, drawing on more than 20 years of work with imagery, LiDAR and vector data at national scale.

## Who it's for

Organizations that need to understand a great many properties, and can't visit them one by one:

- **Real estate:** where is construction starting, stalling, or finished?
- **Insurance:** what condition are the properties we cover in, and what surrounds them?
- **Disaster preparation and response:** what's exposed, what was damaged, and what's being rebuilt?
- **Geospatial analytics:** how do we create data that doesn't exist yet, and know what it's worth?

## How it grows

Lixel is being built as one software product that every customer uses to ask their own questions. A new question teaches the system something new, and what it learns can run anywhere there's imagery to look at. Going from one property to a million takes more computing, not more people.

It isn't a catalog of data to buy. It's the ability to create the data you need.

## Talk to us

If there's something you wish you could ask about a few million properties, we'd like to hear it: [david@lixel.io](mailto:david@lixel.io).
