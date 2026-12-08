# Third-party notices

## Corrently GrünstromIndex data

The forecasts this integration reads come from the official Corrently API
(`api.corrently.io/v2.0/gsi/prediction`), © STROMDAO GmbH, licensed under
**CC BY-NC-SA 4.0** (<https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.en>), as the API
states in each answer. The module adapts it (index rounded, levels low / medium / high computed from
it); a commercial use needs a licence from Corrently. No data is shipped with the image; the test fixture
(`test/fixtures/prediction-10115.json`) is one recorded answer, signatures removed, kept for the
tests under the same licence.

## ioBroker.corrently (reference only)

The endpoint and the field names were checked against ioBroker.corrently
(<https://github.com/ioBroker/ioBroker.corrently>, MIT License, Copyright (c) 2019-2026 bluefox).
No code was copied or ported from it.

MIT License text: Permission is hereby granted, free of charge, to any person obtaining a copy of this
software and associated documentation files (the "Software"), to deal in the Software without
restriction, including without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software
is furnished to do so, subject to the following conditions: The above copyright notice and this
permission notice shall be included in all copies or substantial portions of the Software. THE
SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED.

## @gladysassistant/integration-sdk

Apache-2.0, the Gladys Assistant SDK (npm dependency).

Corrently and its logo are trademarks of their respective owner. This integration is unofficial and is not affiliated with, endorsed or sponsored by their respective owner.
