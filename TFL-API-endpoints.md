This page descibes the tfl api endpoints that are used in the project.

### Order sequence of line stops
The ordered stop sequences for inbound and outbound routes can be requested from the following URL's
- https://api.tfl.gov.uk/Line/<line id>/route/sequence/inbound
  - example - https://api.tfl.gov.uk/line/jubilee/route/sequence/inbound
- https://api.tfl.gov.uk/Line/<line id>/route/sequence/outbound
  - example - https://api.tfl.gov.uk/line/jubilee/route/sequence/outbound

These endpoints return a JSON object where the ordered list of stations for the line can be got from the array property _stopPointSequences_.