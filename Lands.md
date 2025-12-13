There are nine types of lands in the game.
Each land has its own alignment and unique unit types associated with it. These units can be recruited if [Barracks](Buildings#Barracks) are constructed on that land.
## Gold Production
Every land produces gold for its owner.
* The base gold value of each land is randomly determined at the start of the game.
* Each land type has its own predefined gold production range.
## Alignment Bonuses
* Lawful players:
  * Receive 1.3× gold from any lawful land under their control.
  * Receive only 0.8× gold from chaotic lands.
* Chaotic players:
  * Receive 2.0× gold from all chaotic lands.
  * Receive only 0.5× gold from lawful lands.

## Additional Income Mechanics
* **Stronghold Control Area**: Only lands within 1 hex distance of a player's stronghold generate income.
* **Chaotic Player Penalty**: Chaotic players receive only 0.8× income from lands that don't have a stronghold built on them.
## Land Types
<table>
  <!-- Alignment header for first row -->
  <tr>
    <td colspan="2"><b>⚖️ Lawful Alignment</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/mountains.png" width="200" alt="Mountains"/>
    </td>
    <td>
      <h3>Mountains</h3>
Stone giants forged in ancient upheaval; their frozen peaks guard secrets older than kingdoms.<br><br>
      <b>Produce:</b> wardhands, dwarfs, ballista, catapult, ⭐Hammerlord<br>
      <b>Income:</b> 900-1150
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/greenforest.png" width="200" alt="Green Forest"/>
    </td>
    <td>
      <h3>Green Forest</h3>
Sunlit woods where gentle spirits linger, guiding hunters, wanderers, and the lost.<br><br>
      <b>Produce:</b> wardhands, elfs, ballista, catapult, ⭐Ranger<br>
      <b>Income:</b> 800-950
    </td>
  </tr>
  <!-- Alignment header for second row -->
  <tr>
    <td colspan="2"><b>⚪ Neutral Alignment</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/plains.png" width="200" alt="Plains"/>
    </td>
    <td>
      <h3>Plains</h3>
Wide open fields where wind carries old war songs, and wanderers vanish beneath endless sky.<br><br>
      <b>Produce:</b> wardhands, warriors, ballista, catapult, ⭐Fighter<br>
      <b>Income:</b> 650-1000
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/hills.png" width="200" alt="Hills"/>
    </td>
    <td>
      <h3>Hills</h3>
Rolling highlands shaped by time and storms, favored by scouts who read stories in every ridge.<br><br>
      <b>Produce:</b> wardhands, halflings, ballista, catapult, ⭐Fighter<br>
      <b>Income:</b> 500-700
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/desert.png" width="200" alt="Desert"/>
    </td>
    <td>
      <h3>Desert</h3>
Endless dunes scorched by merciless suns, hiding relics swallowed by empires long fallen.<br><br>
      <b>Produce:</b> wardhands, ballista, catapult, ⭐Fighter, ⭐Ogr, ⭐Hammerlord, ⭐Ranger<br>
      <b>Income:</b> 150-270
    </td>
  </tr>
  <!-- Alignment header for third row -->
  <tr>
    <td colspan="2"><b>☠️ Chaotic Alignment</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/darkforest.png" width="200" alt="Dark Forest"/>
    </td>
    <td>
      <h3>Dark Forest</h3>
A brooding woodland where moonlight falters, and unseen things watch from between twisted boughs.<br><br>
      <b>Produce:</b> wardhands, dark elfs, ballista, catapult, ⭐Shadow Blade<br>
      <b>Income:</b> 800-950
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/swamp.png" width="200" alt="Swamp"/>
    </td>
    <td>
      <h3>Swamp</h3>
Murk and moss entwine here, where each step sinks into whispers of forgotten, half-drowned tales.<br><br>
      <b>Produce:</b> wardhands, orcs, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> 350-550
    </td>
  </tr>
  <tr>
    <td colspan="2"><b>Special Lands</b></td>
  </tr>
  <tr>
    <td colspan="2"><b>🔴 Red Mana</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/volcano.png" width="200" alt="Volcano"/>
    </td>
    <td>
      <h3>Volcano</h3>
A furious mountain whose molten heart roars beneath the world, hungry for offerings of stone.<br><br>
      <b>Alignment:</b> Chaotic<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, orcs, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> 1000
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/lava.png" width="200" alt="Lava"/>
    </td>
    <td>
      <h3>Lava</h3>
A seething river of fire where earth’s skin tears open, leaving only heat, ruin, and trembling air.<br><br>
      <b>Alignment:</b> Chaotic<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, orcs, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> 500-600
    </td>
  </tr>
  <tr>
    <td colspan="2"><b>⚪ White Mana – Order, Light, Purity</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/sunspire-peaks.png" width="200" alt="Sunspire Peaks"/>
    </td>
    <td>
      <h3>Sunspire Peaks</h3>
Radiant heights bathed in celestial fire, said to echo with the hymns of the first dawn.<br><br>
      <b>Alignment:</b> Lawful<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, dwarfs, ballista, catapult, ⭐Hammerlord<br>
      <b>Income:</b> 1000
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/golden-plains.png" width="200" alt="Golden Plains"/>
    </td>
    <td>
      <h3>Golden Plains</h3>
Grasses shimmer like sun-forged metal, nurturing harvests blessed by the land’s ancient warmth.<br><br>
      <b>Alignment:</b> Lawful<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, dwarfs, warriors, ballista, catapult, ⭐Fighter<br>
      <b>Income:</b> 500-600
    </td>
  </tr>
  <tr>
    <td colspan="2"><b>🔵 Blue Mana – Knowledge, Illusion, Stillness</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/crystal-basin.png" width="200" alt="Crystal Basin"/>
    </td>
    <td>
      <h3>Crystal Basin</h3>
A hollow of shimmering crystal veins that catch stray moonlight, bending it into spectral hues.<br><br>
      <b>Alignment:</b> Neutral<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, warriors, ballista, catapult, ⭐Fighter<br>
      <b>Income:</b> 1000
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/misty-glades.png" width="200" alt="Misty Glades"/>
    </td>
    <td>
      <h3>Misty Glades</h3>
Cool lowlands veiled in drifting blue mist, where sound softens and time feels strangely thin.<br><br>
      <b>Alignment:</b> Neutral<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, warriors, ballista, catapult, ⭐Fighter<br>
      <b>Income:</b> 500-600
    </td>
  </tr>
  <tr>
    <td colspan="2"><b>🟢 Green Mana – Growth, Life, Wild Nature</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/heartwood-grove.png" width="200" alt="Heartwood Grove"/>
    </td>
    <td>
      <h3>Heartwood Grove</h3>
The cradle of living forests, where colossal trees whisper the pulse of Orrivane itself.<br><br>
      <b>Alignment:</b> Lawful<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, elfs, ballista, catapult, ⭐Ranger<br>
      <b>Income:</b> 1000
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/verdant-glade.png" width="200" alt="Verdant Glade"/>
    </td>
    <td>
      <h3>Verdant Glade</h3>
A lush sanctuary bursting with wild growth, where nature unfurls in joyous, untamed abundance.<br><br>
      <b>Alignment:</b> Lawful<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, elfs, ballista, catapult, ⭐Ranger<br>
      <b>Income:</b> 500-600
    </td>
  </tr>
  <tr>
    <td colspan="2"><b>⚫ Black Mana – Death, Decay, Shadow</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/shadow-mire.png" width="200" alt="Shadow Mire"/>
    </td>
    <td>
      <h3>Shadow Mire</h3>
A stagnant bog where shadows cling to the water, feeding on fear as readily as decay.<br><br>
      <b>Alignment:</b> Chaotic<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, orcs, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> 1000
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/blighted-fen.png" width="200" alt="Blighted Fen"/>
    </td>
    <td>
      <h3>Blighted Fen</h3>
Rot-soaked marshland cursed by old sorcery, where every root and reed seems to wither in despair.<br><br>
      <b>Alignment:</b> Chaotic<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, orcs, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> 500-600
    </td>
  </tr>
  <tr>
    <td colspan="2"><b>Corrupted by Dark Magic Lands</b></td>
  </tr>
  <tr>
    <td colspan="2">These lands could appear only when Dark Magic is cast by NECROMANCER.<br>
    Only Regular non-chaotic lands could be affected by this spell: Mounteins, Green-Forest, Hills, Plains<br>
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/green-forest-corrupted.png" width="200" alt="Green Forest Corrupted"/>
    </td>
    <td>
      <h3>Green Forest Corrupted</h3>
        The forest still lives, but it no longer remembers mercy. Twisted roots drink deeply of corruption, leaves block the sun, and every path bends toward despair.
      <b>Alignment:</b> Chaotic<br>
      <b>Speciality:</b>It takes additional turn to recruit any units<br>
      <b>Produce:</b> darf-elf, ballista, catapult, ⭐Shadow Blade<br>
      <b>Income:</b> If player cast on owned territory, income is maximized and minimized otherwise
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/mountains-corrupted.png" width="200" alt="Mountains Corrupted"/>
    </td>
    <td>
      <h3>Mountains Corrupted</h3>
        Once towering and proud, these peaks now bleed shadow. The stone groans at night, veins of black crystal pulse beneath the rock, and no echo returns unchanged.
      <b>Alignment:</b> Chaotic<br>
      <b>Speciality:</b>It takes additional turn to recruit any units<br>
      <b>Produce:</b> orc, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> If player cast on owned territory, income is maximized and minimized otherwise
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/plains-corrupted.png" width="200" alt="Plains Corrupted"/>
    </td>
    <td>
      <h3>Plains Corrupted</h3>
        The grass lies gray and brittle beneath an ashen sky. Wind carries whispers of forgotten battles, and nothing born here grows without hunger or malice.
      <b>Alignment:</b> Chaotic<br>
      <b>Speciality:</b>It takes additional turn to recruit any units<br>
      <b>Produce:</b> orc, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> If player cast on owned territory, income is maximized and minimized otherwise
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/hills-corrupted.png" width="200" alt="Hills Corrupted"/>
    </td>
    <td>
      <h3>Hills Corrupted</h3>
        Soft slopes have hardened into watchful mounds. The earth feels restless, as if something buried stirs below, reshaping the land with slow, patient cruelty.
      <b>Alignment:</b> Chaotic<br>
      <b>Speciality:</b>It takes additional turn to recruit any units<br>
      <b>Produce:</b> orc, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> If player cast on owned territory, income is maximized and minimized otherwise
    </td>
  </tr>
</table>
