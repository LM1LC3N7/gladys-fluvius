# Third-party notices

This integration is licensed under the Apache License 2.0 (see `LICENSE`). It
contains logic ported from the project below, distributed under its own
license.

## sander110419/Fluvius-home-assistant

<https://github.com/sander110419/Fluvius-home-assistant>, by sander110419
(Sander Hilven).

Ported to JavaScript in `src/fluvius/auth.js`, `src/fluvius/api.js` and
`src/fluvius/model.js`: the Mijn Fluvius sign-in over HTTP (MSAL settings,
Azure AD B2C authorize page and its `SETTINGS` / `SA_FIELDS` objects,
SelfAsserted, confirmation redirects, PKCE code exchange), the endpoints and
parameters of the readings (`meter-measurement-history`,
`meter-measurement-spikes`, granularity codes, `asServiceProvider`,
`meterSerialNumber`), the meaning of a reading (direction, tariff register,
kWh and m³ units), the quarter-hour and hourly periods, and the monthly peaks.

Its license, reproduced as it appears in the repository (commit 183700a). The
copyright line is the one of the template the project started from; the
author of the ported code is sander110419.

```
MIT License

Copyright (c) 2019 HACS

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Fluvius and its logo are trademarks of Fluvius System Operator CV. This integration is unofficial and is not affiliated with, endorsed or sponsored by Fluvius System Operator CV.
