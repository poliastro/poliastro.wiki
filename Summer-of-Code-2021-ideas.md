# Draft

1. Expand event detection
2. Make czml3 support JupyterLab https://github.com/poliastro/czml3/issues/61
3. Generate czml3 code using JSON Schema https://github.com/poliastro/czml3/issues/81
4. Animations with Plotly

## poliastro: Make czml3 support JupyterLab

**Aim**: czml3 is a Python library to export CZML, a subset of JSON that Cesium.js uses to visualize orbital information. Apart from the actual CZML export, czml3 also includes a `CesiumWidget` that can be used to quickly visualize a CZML document. However, it does not support JupyterLab (https://github.com/poliastro/czml3/issues/61).

[A widget prototype exists](https://github.com/petrushy/CesiumWidget3/tree/c137_version) that uses [C137.js, a webpack version of Cesium.js](https://www.npmjs.com/package/c137.js). However, [its build process is proprietary](https://github.com/poliastro/czml3/issues/61#issuecomment-776187226).

**Skills/Knowledge required**:

 - JavaScript or TypeScript
 - webpack
 - Python

**Expected results**: A Jupyter widget compatible with JupyterLab >= 3 that displays a Cesium globe with some CZML document specified by the user.

Additional functionality might include: customization of terrain providers, customization of point of view, customization of planet.

**Potential mentor(s)**: @astrojuanlu

**Related repositories**: https://github.com/poliastro/czml3/