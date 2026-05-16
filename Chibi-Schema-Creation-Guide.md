# Chibi Schema Creation Guide

## What is a Chibi Schema?

A chibi schema allows you to create unique shapes of chibi figures from a player's skin. You decide what shape your chibi will be and which parts of the skin it will be composed of.

## How It Works

The system uses two images:
1. `common_skin.png` — reference image. Colors on this image represent pixels from the original Minecraft skin (64x64).It's not a skin, each colored pixel need unique color Each unique color = one position on the skin.

![common_skin](https://cdn.modrinth.com/data/iGOtLfAh/images/ed4b88883763c388bca63a51ee4285d6977ceba6.png)

2. `chibi_schema.png` — chibi layout. Uses the same colors from common_skin.png, but arranged in the desired shape.
When the mod loads the schema, it matches identical colors between the two files and creates a mapping: "pixel at position X in skin → pixel at position Y in chibi". Image below only example you can make it any form

![chibi_schema](https://cdn.modrinth.com/data/iGOtLfAh/images/54d0621fbb8cbd256dd49d1049c9f75ecad918c7.png)

IMPORTANT - both files must have the same colors

## Preparation

Where to Create Files

Create the bongocube folder in the game directory:
`.minecraft/bongocube/`
This folder should contain:
- chibi_schema.png
- common_skin.png