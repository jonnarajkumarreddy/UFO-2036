# U.F.O. 2036

Unified Forecast Operator is Team UFO’s disaster-response prototype for Build 2036. The browser demo models how an operator could review reports, forecast hazards, coordinate a fleet and send emergency instructions when communities lose road and communications access.

## Run the demo

Download `index.html` and open it in a browser with WebGL support. The standalone file contains the website and its assets. To work on the source, extract `UFO_Rescue_Source.zip` and serve its `dist/` directory with a static HTTP server.

1. Open **Mission Control**, choose **Flood**, select **Fleet ×3**, and click **Run drill**.
2. Compare the forecast horizons and wait for an operator decision. Approve or reject the proposed dispatch.
3. Choose **తెలుగు**, select the shelter instruction, and click **Update aircraft ring**.
4. Open **Airframe** to inspect the model, cycle the cargo states, or download the GLB.

The dashboard uses a deterministic simulation. The 3D aircraft and cargo system are concept models. Live aircraft, sensor feeds and AI inference are planned. Speech playback depends on available browser voices.
