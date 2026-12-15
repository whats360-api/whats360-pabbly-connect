# Whats360 Order Alerts — Pabbly Connect app

A Pabbly Connect app that sends WhatsApp messages from a Whats360 device, and starts a
workflow whenever a new WhatsApp message arrives on that device.

- App page (Pabbly developer portal): https://connect.pabbly.com/v2/dev/apps/IjU3NjUwNTZiMDYzNjA0MzM1MjZlIg_3D_3D_pc
- - Pabbly account: `info@whats360.live`
  - - Status: **Private**. The app is not listed in the Pabbly marketplace yet. Submission for
    -   public review is in progress.
    -   - Whats360 API docs: https://github.com/whats360-api/whats360-api-docs
     
        - ## Authentication
     
        - The app authenticates with **Parameters**: one parameter, `token`.
     
        - | Parameter | Label | Rules | Description shown in Pabbly |
        - | --- | --- | --- | --- |
        - | `token` | Token | Required, visible (not hidden) | Enter your Whats360 API token. Open your Whats360 dashboard, go to Developers (API) and copy the token. |
     
        - Pabbly stores the token on the connection and sends it with every action request. The token
        - is never part of this repository.
     
        - ## Trigger: New Incoming Message
     
        - Starts the wo
