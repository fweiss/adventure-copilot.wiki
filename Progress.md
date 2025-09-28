## 20250924
- switch from gpt-5 to gpt-4
- faster, but not as smart

after several moves got this feature working:
```
 > show all rooms

[Agent updated: Game-REPL Agent]
I can't show all rooms at once since you'll need to explore the cave to find them. Here’s a summary of where you've been so far:

1. **Outside Building**: At the end of a road before a small brick building.
2. **Inside Building**: Contained keys, a lamp, food, and water.
3. **20-foot Depression**: Found a locked grate.
4. **Beneath Grate**: Small chamber leading west.
5. **Cobbles Passage**: Dimly lit passage with a wicker cage.
6. **Debris Room**: "MAGIC WORD XYZZY" scrawled in mud; black rod present.
7. **East/West Canyon**: Awkward sloping canyon.
8. **Splendid Chamber**: Frozen orange stone walls; bird present.
9. **Small Pit**: Misty pit with stone steps.
10. **Vast Hall**: Mist-filled hall with stone staircase and openings.
```
## 20250925
- added total_tokens display
- got diamonds
- got to maze of twisty little passages
```
[5293] >show visited rooms

[Agent updated: Game-REPL Agent]
Here's a summary of the rooms you've visited:

1. End of the road before a brick building
2. Inside the building (well house)
3. Valley beside a stream
4. Depression with a locked grate
5. Chamber beneath the grate
6. Cobble passage
7. Debris room (found a rod and learned "XYZZY")
8. Splendid chamber (found a bird)
9. Hall of the Mountain King (encountered a snake)
10. West side chamber (found coins)
11. Crossover of high n/s and low e/w passages
12. West end of a long featureless hall
13. East end of a long hall
14. West end of the Hall of Mists (found diamonds)
15. Maze of twisty little passages
```
## 20250928
In addition to listing visited rooms:
- [2796] >show path from building to splendid chanmber
```
Here's the path from the building to the splendid chamber:

1. **Enter the building**.
2. **Out to the front of the building**.
3. **Downstream** to the valley.
4. Continue **depression** to the grate.
5. **Unlock** and go **down** the grate.
6. **West** to the low passage.
7. **West** again to the debris room.
8. Continue **west** to the awkward canyon.
9. **West** to the splendid chamber.
```