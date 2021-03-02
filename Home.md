# Issues

- Collisions and deadlocks.
- Not enough time to turn error.
- Lanes being appended to road.lanes on the wrong side.
- If the preferred lane is closed, the car insists on switching to that lane (for example when turning left/right).
- Apparently changing lane direction sometimes causes cars that are turning in an intersection to halt completely and permanently. This seems to happen if the curve they generated targets the changed lane and/or (not sure) the road to which the lane changes to (this might be caused by the wrong side append bug).