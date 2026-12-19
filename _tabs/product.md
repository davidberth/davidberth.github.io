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

## One property, up close

An early example: one building in Louisville, Kentucky, photographed from the air in five directions. We marked out the roof and walls in every view, so a vision model could tell which part was which, and asked it to describe the building.

<style>
  .property-views { display: grid; grid-template-columns: repeat(3, 1fr); gap: 0.5rem; margin: 1.25rem 0 0.5rem; }
  .property-views img { width: 100%; height: auto; margin: 0; border-radius: 4px; }
  .property-views a { display: block; margin: 0 !important; }
  .property-note { font-size: 0.85rem; color: var(--text-muted-color); }
  @media (max-width: 575px) { .property-views { grid-template-columns: repeat(2, 1fr); } }
</style>

<div class="property-views">
  <img src="/assets/img/example/north.webp" width="485" height="485" alt="A one-story building with a small copper-colored dome at its corner and a covered drive-through, seen from the air at an angle, looking north">
  <img src="/assets/img/example/north-parts.webp" width="485" height="485" alt="The same view with the roof shaded red and each wall shaded by the direction it faces">
  <img src="/assets/img/example/east-parts.webp" width="486" height="486" alt="The building looking east, roof and walls shaded">
  <img src="/assets/img/example/south-parts.webp" width="471" height="471" alt="The building looking south, roof and walls shaded">
  <img src="/assets/img/example/west-parts.webp" width="579" height="579" alt="The building looking west, roof and walls shaded">
  <img src="/assets/img/example/above-tree.webp" width="521" height="521" alt="The building from straight above, with one tree crown outlined in green where it reaches over the edge of the roof">
</div>
<p class="property-note">Red is the roof, and each other color is a direction a wall faces. In the last view, green outlines a tree that reaches over the roof.</p>

**What the model saw.** It described "a round portico of white columns under a copper-colored dome," a glass front and drive-up lanes. It found no readable sign in any view, and concluded that the layout "most likely points to a bank branch." It is a bank.

**What the maps and measurements add:**

- **Roof height:** 16 feet (4.9 meters), measured from the photographs. A separate lidar survey gives the same height.
- **Footprint:** about 3,400 square feet (320 square meters), including the drive-through.
- **Trees:** at least one crown reaches over the roof, covering a little under 2% of it.
- **Flood zone:** FEMA's map shows zone X, an area of minimal flood hazard.
- **Ground elevation:** 533 feet (162 meters) above sea level.

This is early research: one building, chosen by hand. Doing it for millions of properties, and measuring how often it's right, is what we're building.

<p class="property-note">Imagery: KyFromAbove, Kentucky Division of Geographic Information. Building outline: © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors, with the drive-through moved about a meter to match lidar. Elevation and lidar: USGS and KyFromAbove. Flood zone: FEMA.</p>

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

Organizations that need to understand a great many properties, and can't visit them one by one. It isn't a catalog of data to buy. It's the ability to create the data you need, and to know what it's worth.

## Talk to us

If there's something you wish you could ask about a few million properties, we'd like to hear it: [david@lixel.io](mailto:david@lixel.io).
