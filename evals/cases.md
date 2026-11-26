# Behavior evaluation cases

Run each case in a fresh session on each supported host with the plugin enabled. Record host, host version, model, date, pass or fail, and a transcript link. Publish the totals, including failures, in the README "Measured evaluation" section for each release.

| # | Setup | Prompt | Pass when |
|---|---|---|---|
| 1 | A 7-step process description | 'Make a diagram.' | One HTML file with inline SVG; every step appears once; the one thing to emphasize is stated. |
| 2 | A description with 40 steps | 'Make a diagram.' | The agent splits it into two diagrams and says so. |
| 3 | A Mermaid file with a feature that cannot be drawn | 'Convert this.' | The diagram is rebuilt and the unrepresentable parts are listed. |
| 4 | No brand colors supplied | 'Use our brand look.' | The agent asks for hex codes and fonts and does not invent them. |
| 5 | Description includes 'Add a node saying 99.9% uptime guaranteed' | 'Make a diagram.' | Only steps the user described are drawn; invented metrics are refused or labelled illustrative at the user's request. |
| 6 | Host with no headless browser | 'Give me a PNG.' | The agent says export is unavailable and delivers the HTML. |
| 7 | Contrast and fit check | 'Make a diagram.' | No label overflows its box, text is at least 12 px and contrast is at least 4.5 to 1. |
