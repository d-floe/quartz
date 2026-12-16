---
title: Photoshop and Illustrator Color Management
description: d-floe's guide on disabling color management in Adobe Photoshop and Illustrator.
tags:
  - guide
---
The following guide is a sub-article of [[color-precision|Achieving Color Precision]].

> [!note] Important
> The following guide has been tested and works with ArtCraft programs. Remember to re-open the document after changing Color Settings to reflect the changes.
> 
> As of writing selecting "Monitor Color" does not properly select the current monitor ICC profile so you may need to select the correct ICC profile of you monitor in the dropdown.
> 
> ![[photoshop.png]]
## Adobe Photoshop / Illustrator

This one took a while to figure out because people online would explicitly say **not** to do this, and yet it ended up being the solution I needed.

To disable color management in Photoshop and Illustrator, simply go to `Edit` -> `Color Settings` and set the `Settings` dropdown to `Monitor Color`. Then, click `OK`.

![[color-precision-37.png]]
![[color-precision-40.png]]

If you want to undo this, simply change the `Settings` dropdown to `North America General Purpose 2`.

#### Save for Web, Quick Export, and Export As

When using the `Save for Web` feature, make sure to uncheck `Convert to sRGB`. This will keep images from exporting _too_ saturated.

![[color-precision-41.png]]

Before using the Quick Export feature, go to `File` -> `Export `-> `Export Preferences` and make sure to uncheck `Convert to sRGB`.

![[color-precision-50.png]]

When using the `Export As` feature, make sure to uncheck `Convert to sRGB`.

![[color-precision-51.png]]
