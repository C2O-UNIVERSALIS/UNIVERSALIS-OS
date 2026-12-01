# UNIVERSALIS system connection adapter · 0.1.0-dev

This local fixture client tests the UNIVERSALIS-App loopback connection interface. It provides compatibility negotiation and an authorized preview-status read. It provides no operating-system services.

Use the Node.js runtime from the matching Windows x64 application preview:

    Get-Content -Raw path-to-private-grant.json | node connect-peer.mjs http://127.0.0.1:8789 system-adapter UNIVERSALIS-OS

Authorize this peer under Human Control in the application. Keep the grant JSON private.

C2O-UNIVERSALIS project · Original project author Kyle Alexander Steen. Development preview documentation adapted from the local ICROP preview instructions. Licensed under CC BY 4.0. https://creativecommons.org/licenses/by/4.0/
