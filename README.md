# APS Lab

**[Open the interactive lab](https://isaacdennislee.github.io/APS-Lab/)** · [Download for offline use](https://github.com/IsaacDennisLee/APS-Lab/releases/latest) · [繁體中文](繁體中文.md) · [简体中文](简体中文.md)

How much water stays in soil after a storm? Change rainfall, root uptake or drainage, then follow water through the soil profile hour by hour. APS Lab runs five experiments in your browser and lets you explore selected results from SWAP 4.3.0.

![APS Lab showing rainfall, roots and soil layers in the animated profile](media/lab.png)

[Explore the animated profiles](https://isaacdennislee.github.io/APS-Lab/#scenarios). Press **Play** below the soil column or drag the timeline. With the default rainfall, go from hour 24 to 25 to see what continues after the rain stops. Select a flow arrow or use the menu below the controls to see its hourly rate and explanation. The arrows show direction. Use the numbers to compare rates.

## Try a two-minute experiment

1. Open **APS scenarios → Vegetated soil**. Keep total rain at **45 mm** and set rain duration to **24 h**.
2. Select **Run model**. Choose **Runoff** under **Hourly response** and move the slider to the end of the simulation. Save the CSV.
3. Shorten the storm to **3 h**, leaving the total and all other inputs unchanged. Run again and compare runoff and bottom-layer water content.

With the other inputs at their defaults, the vegetated column produces **26.28 mm** of runoff for the 24-hour storm and **42.66 mm** for the 3-hour storm. Check both values at hour 168. Each run also includes a bare-soil reference. Compare the same vegetation treatment across your two CSV files to isolate the effect of storm duration.

## Choose a model

| Experiment | Change | Inspect |
|---|---|---|
| Vegetated soil | Leaf area and deep water uptake | Transpiration and soil water storage |
| Slope bypass | Fraction of water routed past the surface layer | Wetting at the crest, midslope and toe |
| Landfill cover | Lateral diversion | Drainage and storage in the cover |
| Salinity | Initial salt concentration and uptake stress | Water uptake and salt redistribution |
| Richards infiltration | Pressure head and soil profile settings | Movement of the wetting front |

The first four experiments span seven days. Richards infiltration follows a 60 cm column for 24 hours. You can switch between English, 繁體中文 and 简体中文 in the sidebar.

## Why can less rain lead to more transpiration?

In **Results**, select Hupselbrook or Ruurlo and compare 80% of daily rainfall with the original forcing. The simulated totals move in opposite directions.

| SWAP example | Original rainfall | 80% rainfall | Change in actual transpiration |
|---|---:|---:|---:|
| Hupselbrook, 2002–2004 | 910.39 mm | 922.13 mm | +11.74 mm |
| Ruurlo, 1980–1984 | 1,381.89 mm | 1,354.29 mm | −27.60 mm |

Hupselbrook received an extra 20 mm of scheduled irrigation in the reduced-rainfall simulation. Ruurlo had no irrigation and experienced greater drought stress. Compare the potential transpiration and stress terms before attributing the difference to any single process.

![Simulated actual transpiration under two rainfall settings at Hupselbrook](media/rain.png)

## Take the lab offline

| Platform | [Release downloads](https://github.com/IsaacDennisLee/APS-Lab/releases/latest) |
|---|---|
| macOS 13 or later | Open the DMG and drag the app to Applications. The public build is locally signed and has no Apple notarization. |
| Windows | Extract the Windows ZIP and run `Install.cmd`. |
| Debian or Ubuntu | Install the DEB using your system package manager. |
| Any modern browser | Extract the Web ZIP and open `index.html`. |

## Keep your workspace up to date

Install 5.5.0 or later once. Select **Check for updates** in the sidebar or the APS Lab menu on Mac. Save your work, then choose **Update and reload**. The app checks the release signature and the downloaded workspace before applying it. Open the same menu to restore the bundled version.

Updates include the interface, charts, teaching models and animations. Native components and SWAP require a separate installation. The public desktop edition stores updates in local browser storage. Keep using the same browser and installation location. The website updates when you refresh it.

## What runs on your device?

The five teaching models run in the browser. **Results** includes six saved cases. **Experiments** compares rainfall and macropore treatments, while **AI baseline** shows a prediction benchmark. **Run history** stores the latest 40 calculations and drafts in this browser. Use **Save** to keep a project file.

To run the full Fortran model, start a compatible local APS Lab engine on the same computer, choose **Run SWAP**, then review and run the inputs in the local workspace. The public downloads include the same interactive lab and work offline. They do not bundle the WUR executable or its input datasets.

These simulations illustrate mechanisms. They have no field calibration or slope-stability validation. See [model assumptions and units](Models.md) before interpreting changes in water content, suction or flux.

APS Lab is an independent project maintained by [@IsaacDennisLee](https://github.com/IsaacDennisLee). [SWAP](https://www.swap.alterra.nl/) is developed at Wageningen University & Research. [Report an issue](https://github.com/IsaacDennisLee/APS-Lab/issues) with your scenario, inputs, browser and expected result.
