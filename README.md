# Sentinel Teardown

An interactive 3D parts explorer for vehicles. Rotate the truck, explode it into its parts, light up a system (drivetrain, brakes, cooling, electrical and more), and click any part to see what it does, what it depends on, what depends on it, what happens when it fails, and where to search for it.

**Live:** https://jameskeithharwood.com/sentinel-teardown/

## Current vehicle

2001 Chevrolet Silverado 2500HD: crew cab, 6.5′ bed, 8.1L Vortec V8 (L18), Allison 1000 5-speed, 2WD.

- 139 modeled parts across 16 systems
- Explode / assemble with a spread slider
- System highlighting with per-system part lists
- Part cards with a dependency graph ("Depends on" / "Needed by")
- Search, X-ray body, paint colors, works on phones

## Notes

- The geometry is schematic: shapes and positions are approximate, built to show how the parts relate.
- Part numbers are search links for now. Always confirm against your VIN and the RPO codes on the Service Parts label in the glovebox (L18 = 8.1L, M74 = Allison 1000).

## Roadmap

1. ~~Phase 1: one truck, full systems, exploded view, part cards~~
2. Phase 2: real glTF geometry, year/make/model selection via the NHTSA vPIC API, platform archetypes
3. Phase 3: bring-your-own-key AI part-number lookup, then licensed catalog data

## Tech

A single `index.html` file using [three.js](https://threejs.org/) 0.170 from a CDN. No build step.

Built by James Keith Harwood II with Claude.
