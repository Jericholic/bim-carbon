# BIM Carbon

**Model-driven embodied carbon for early building design. Prototype by Shivam Aks, work in progress.**

**Live demo:** https://shivamaks.github.io/bim-carbon/

BIM Carbon reads an IFC building model directly in the browser and calculates the whole-building life cycle assessment according to EN 15978. Nothing is uploaded; all calculations run locally.

## What it does

- **IFC import (IFC2X3 and IFC4):** reads elements, layer sets, materials and quantities from the model and shows the building in 3D.
- **Whole-building LCA per EN 15978 / EN 15804+A2:** product stage (A1 to A3), transport (A4), construction (A5), end of life (C1 to C4) and the reuse and recycling credit (module D).
- **Pre-demolition audit per DIN SPEC 91484:** records the components and materials of an existing building and assesses their reuse potential.
- **Operational energy** following DIN V 18599, and cost groups per DIN 276.
- **Data provenance:** every figure shows whether it was measured from the geometry, taken from the assembly library, or is still an assumption.
- **Parametric sketch (LOD 100):** enter storey heights and room sizes to assess a building before a model exists.
- **ÖKOBAUDAT import:** replaces the built-in indicative factors with official ÖKOBAUDAT data.

## Try it

Open the live demo and click **Demo building**. The bundled model has 37 elements and 11 rooms and is deliberately imperfect (missing materials, a layer set that disagrees with its geometry, one wrong quantity) to show how the tool flags data quality problems.

## Status

Prototype. The built-in emission factors are indicative and are not taken from ÖKOBAUDAT unless you import it. Results are meant for early design comparisons, not for certification.

## Built with

HTML, CSS and JavaScript; [web-ifc](https://github.com/ThatOpen/engine_web-ifc) for IFC parsing; [three.js](https://threejs.org) for the 3D view.

## Contact

Shivam Aks | aksshivam109@gmail.com | [linkedin.com/in/shivamaks](https://www.linkedin.com/in/shivamaks)
