<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/banner-dark.png">
  <img src="media/banner-light.png" alt="RVGL Importer. Your own game disc in, RVGL cars and tracks out. Cars from 30 games, tracks from 24 games, for Windows, Linux and macOS." width="100%">
</picture>

<p><b>RVGL Importer v0.500</b> · free, for Windows, Linux and macOS<br>
The cars and the race tracks of your own PlayStation and PlayStation 2 games, exported to RVGL.</p>

<p>
  <a href="https://github.com/6up3r/rvgl-importer-releases/releases/latest/download/rvgl-importer-win-x64.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="media/dl-windows-dark.png"><img src="media/dl-windows-light.png" alt="Download for Windows, 64-bit (.exe)" width="236"></picture></a>
  <a href="https://github.com/6up3r/rvgl-importer-releases/releases/latest/download/rvgl-importer-linux-x64.AppImage"><picture><source media="(prefers-color-scheme: dark)" srcset="media/dl-linux-dark.png"><img src="media/dl-linux-light.png" alt="Download for Linux, x64 (AppImage)" width="236"></picture></a>
  <a href="https://github.com/6up3r/rvgl-importer-releases/releases/latest/download/rvgl-importer-osx-arm64.zip"><picture><source media="(prefers-color-scheme: dark)" srcset="media/dl-macos-dark.png"><img src="media/dl-macos-light.png" alt="Download for macOS, Apple Silicon (.zip)" width="236"></picture></a>
</p>

<p>
  <a href="https://github.com/6up3r/rvgl-importer-releases/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/github/v/release/6up3r/rvgl-importer-releases?label=release&style=for-the-badge&labelColor=1E2229&color=FF8A1F"><img src="https://img.shields.io/github/v/release/6up3r/rvgl-importer-releases?label=release&style=for-the-badge&labelColor=161A21&color=C2540A" alt="Latest release"></picture></a>
  <a href="https://github.com/6up3r/rvgl-importer-releases/releases"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/github/downloads/6up3r/rvgl-importer-releases/total?label=downloads&style=for-the-badge&labelColor=1E2229&color=5B9BFF"><img src="https://img.shields.io/github/downloads/6up3r/rvgl-importer-releases/total?label=downloads&style=for-the-badge&labelColor=161A21&color=1F5FD6" alt="Downloads"></picture></a>
</p>

<sub>Also for <a href="https://github.com/6up3r/rvgl-importer-releases/releases/latest/download/rvgl-importer-win-x86.exe">Windows 32-bit</a>, <a href="https://github.com/6up3r/rvgl-importer-releases/releases/latest/download/rvgl-importer-win-arm64.exe">Windows on ARM</a> and <a href="https://github.com/6up3r/rvgl-importer-releases/releases/latest/download/rvgl-importer-osx-x64.zip">macOS on Intel</a> · <a href="#download">which file is mine?</a></sub>

<p>
  <a href="#start"><b>How it works</b></a> ·
  <a href="#old"><b>From the old apps</b></a> ·
  <a href="#games"><b>Games</b></a> ·
  <a href="#window"><b>The window</b></a> ·
  <a href="#download"><b>Download</b></a> ·
  <a href="#faq"><b>Questions</b></a>
</p>

</div>

<table>
  <tr>
    <td width="50%"><img src="media/cars/hero.gif" alt="Thirty cars turning a full circle each, as the app draws them for RVGL, one from each supported game: Gran Turismo 2's Honda NSX, Gran Turismo's Toyota Supra RZ, Colin McRae Rally's Subaru Impreza WRC, Colin McRae Rally 2.0's Ford Focus 1999, The Need for Speed's Ferrari 512TR, Need for Speed II's McLaren F1, Need for Speed III: Hot Pursuit's Ferrari 550 Maranello, RC Revenge's F1, RC Revenge Pro's Badd RC Pro, Need for Speed: V-Rally's Subaru Impreza WRC, Need for Speed: V-Rally 2's Lancia Stratos HF, Rollcage's Tony's car, Rollcage Stage II's SubSonic Taipan, Need for Speed: High Stakes's Lamborghini Diablo SV, Need for Speed: Porsche Unleashed's Porsche 959 Coupe, Destruction Derby's Psygnosis Rookie, Destruction Derby 2's Rookie, TOCA Touring Car Championship's Honda Accord, Destruction Derby Raw's Stinger, Driver's Miami 1, TOCA 2 Touring Cars' Honda Accord, Ridge Racer's F/A Racing, Ridge Racer High Spec Ver.'s F/A Racing, Ridge Racer Revolution's F/A Racing, Driver 2's Chicago 1, R4: Ridge Racer Type 4's Age Solo Prophetie DRT S1, TOCA World Touring Cars' Honda Accord, Test Drive 6's Dodge Viper GTS, F1 2000's Ferrari F1-2000 and NASCAR Rumble's Stock Car Elite" width="100%"></td>
    <td width="50%"><img src="media/tracks/hero.gif" alt="One second of each of the 24 games' converted tracks raced in RVGL, oldest game first: Ridge Racer, Destruction Derby, Ridge Racer Revolution, The Need for Speed, Destruction Derby 2, Need for Speed II, TOCA Touring Car Championship, Gran Turismo, Need for Speed III: Hot Pursuit, R4: Ridge Racer Type 4, Ridge Racer High Spec Ver., TOCA 2 Touring Cars, Rollcage, Need for Speed: High Stakes, Test Drive 6, Gran Turismo 2, NASCAR Rumble, Rollcage Stage II, Need for Speed: Porsche Unleashed, Destruction Derby Raw, TOCA World Touring Cars, RC Revenge, RC Revenge Pro, F1 2000 - Championship Edition" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Cars</b> · one of each of the 30 games, drawn as RVGL will draw it</sub></td>
    <td align="center"><sub><b>Tracks</b> · a second of each of the 24 games, raced in RVGL</sub></td>
  </tr>
</table>

<a name="start"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/h-start-dark.png">
  <img src="media/h-start-light.png" alt="How it works" width="100%">
</picture>

<table>
  <tr>
    <td width="33%" valign="top"><h3>1 · Open your disc</h3><p>A disc image (<code>.cue</code>/<code>.bin</code>, <code>.iso</code>, <code>.img</code>), the CD in the drive or a folder of the disc's files. The app ships no game data: it reads your own copy.</p></td>
    <td width="33%" valign="top"><h3>2 · Pick a card</h3><p>The disc opens once. Its cars are in the <b>Cars</b> tab, its race tracks in the <b>Tracks</b> tab, a card with a picture for each. Choose one and the preview shows it as RVGL will draw it.</p></td>
    <td width="33%" valign="top"><h3>3 · Export to RVGL</h3><p>A car with its colours, wheels, handling, engine sound, horn and box in RVGL's car selection. A track with its walls, a start grid for 16 cars, the race data the CPU cars drive by, pickups, replay cameras, sky and pictures.</p></td>
  </tr>
</table>

<a name="old"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/h-old-dark.png">
  <img src="media/h-old-light.png" alt="Coming from the old apps" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/merge-dark.png">
  <img src="media/merge-light.png" alt="RVGL Car Importer, cars from 30 games, up to v0.450, and RVGL Track Importer, tracks from 24 games, up to v0.150, join into RVGL Importer from v0.500: one disc, opened once, with a Cars tab and a Tracks tab." width="100%">
</picture>

RVGL Car Importer and RVGL Track Importer are now one app, and every car and track converts as the old apps converted it. RVGL Importer is a download of its own: [get it here](#download), then delete the old app.

- **The old apps point you here.** RVGL Car Importer 0.450 and RVGL Track Importer 0.150 were the last versions that convert. Each app has one more update, 0.451 and 0.151, that only shows a notice at start: the app is now RVGL Importer, with a **Download RVGL Importer** button that opens the latest release here. Then it closes.
- **Your settings come along.** At its first start RVGL Importer reads the old apps' settings: the language and the theme, the car sheet's units and rows, the tracks' sky and size, the last disc opened. The old settings folders are left as they are; the guided tour starts over, for the new window.
- **Your exports stay yours.** A car or a track the old apps exported counts as the app's own: the car shows as exported and can be deleted from the app, the track's signature still tells whether it was changed since. What you export from now on names RVGL Importer as its converter.

<a name="games"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/h-games-dark.png">
  <img src="media/h-games-light.png" alt="The games" width="100%">
</picture>

**Thirty games** of the PlayStation and the PlayStation 2. Every one gives its cars: **over 1,350 cars in over 2,400 versions**. Twenty-four give their race tracks too: **367 tracks, 351 of them raced both ways**, at the same scale as the cars, so a game's cars and its tracks belong together in RVGL. Six games give their cars alone: the two Colin McRae Rally, the two V-Rally and the two Driver games.

Each card names the discs the app reads, by serial.

### 🟧 Cars · 30 games

Five cars of each game, turning as the app draws them for RVGL.

<table>
  <tr>
    <td width="33%" valign="top"><img src="media/cars/gt1.gif" alt="Five cars of Gran Turismo turning a full circle each, as the app draws them for RVGL: Toyota Supra RZ, Nissan R33 Skyline GT-R, Dodge Viper GTS-R, Chevrolet Corvette'67 and Mitsubishi Lancer Evo IV GSR" width="100%"><h3>Gran Turismo</h3><sub>PlayStation · Europe SCES-00984, Japan SCPS-10045, USA SCUS-94194 v1.0, v1.1</sub><br><br>
      <b>178 cars</b> and <b>159 Racing Modifications</b>: <b>337 versions</b> on the PAL and USA discs, 333 on the Japanese.
      <ul>
        <li>every dealer colour as a skin, named after the game's own colour</li>
        <li>each car as the game shows it in a race: its model and paint, the pop-up lamps closed</li>
        <li>the game's own engine at rest, and the dealer's sheet: drivetrain, power, torque, weight, size, wheelbase and price</li>
        <li>top speed and acceleration from the real car</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/gt2.gif" alt="Five cars of Gran Turismo 2 turning a full circle each, as the app draws them for RVGL: Honda NSX, Subaru Impreza Rally Car, Toyota GT-ONE Race Car '98, Dodge Viper GTS-R Team and Suzuki Escudo Pikes Peak" width="100%"><h3>Gran Turismo 2</h3><sub>PlayStation · disc 2 · Europe SCES-12380, Japan SCPS-10117, USA SCUS-94488 v1.0, v1.1, v1.2</sub><br><br>
      <b>617 cars</b> in <b>1,043 versions</b> over its five discs (608 and 1,022 on the PAL disc): road cars, racing modifications, JGTC GT500, Le Mans and rally cars.
      <ul>
        <li>every colour, with its name from the disc</li>
        <li><b>top speed and acceleration from the game</b>: each car's own run in Gran Turismo 2, laid over RVGL's own cars; handling as Gran Turismo's cars', the engine the game's own at rest</li>
        <li><b>checked against the game</b>: 1,010 of the 1,043 versions are marked <b>Verified</b>; the other 33 stay <b>Under study</b>, with small differences from the game</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/nfs1.gif" alt="Five cars of The Need for Speed turning a full circle each, as the app draws them for RVGL: Ferrari 512TR, Lamborghini Diablo VT, Dodge Viper RT/10, Porsche 911 Carrera and Mazda RX-7" width="100%"><h3>The Need for Speed</h3><sub>PlayStation · Europe SLES-00223, USA SLUS-00204</sub><br><br>
      <b>9 drivable cars</b>, the bonus Warrior among them, each with <b>both its liveries</b> as skins.
      <ul>
        <li>each car as the game draws it, the thin parts and the wheels included</li>
        <li>the game's own engine at rest and <b>its own horn</b></li>
        <li>the game's Road &amp; Track sheet</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/cars/nfs2.gif" alt="Five cars of Need for Speed II turning a full circle each, as the app draws them for RVGL: McLaren F1, Ferrari F50, Ford GT90, Jaguar XJ220 and Lotus GT1" width="100%"><h3>Need for Speed II</h3><sub>PlayStation · Europe SLES-00658, USA SLUS-00276</sub><br><br>
      <b>9 cars</b>: the eight of the car selection in <b>all 15 colours</b> of the game's menu, and the bonus Ford Indigo.
      <ul>
        <li>each car as the game draws it, the wheels inside their arches and the tail lamps as the game lights them</li>
        <li>the game's own engine at rest and <b>its own horn</b></li>
        <li>the game's sheet</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/nfs3.gif" alt="Five cars of Need for Speed III: Hot Pursuit turning a full circle each, as the app draws them for RVGL: Ferrari 550 Maranello, Lamborghini Diablo SV, Mercedes CLK-GTR, Chevrolet Corvette and Lamborghini Countach" width="100%"><h3>Need for Speed III: Hot Pursuit</h3><sub>PlayStation · Europe SLES-01154, USA SLUS-00620</sub><br><br>
      <b>9 cars</b>: the eight real cars and the bonus El Niño, <b>every colour</b> of the car selection as a skin.
      <ul>
        <li>each car as the game's car selection shows it, the lamps whole and the pop-up headlamps closed</li>
        <li>the game's own engine at rest and <b>its own horn</b></li>
        <li>the game's sheet</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/nfs4.gif" alt="Five cars of Need for Speed: High Stakes turning a full circle each, as the app draws them for RVGL: Lamborghini Diablo SV, Ferrari F50, McLaren F1 GTR, Aston Martin DB7 and Chevrolet Camaro Z28" width="100%"><h3>Need for Speed: High Stakes</h3><sub>PlayStation · USA SLUS-00826, Europe (Road Challenge) SLES-01788, SLES-01789</sub><br><br>
      All <b>30 cars</b>: the 16 the player buys and wins and the 14 police cars of Hot Pursuit.
      <ul>
        <li>a skin for every colour of the car selection</li>
        <li>the game's own engine and <b>its own horn</b></li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/cars/nfs5.gif" alt="Five cars of Need for Speed: Porsche Unleashed turning a full circle each, as the app draws them for RVGL: Porsche 959 Coupe, Porsche 356 1100 Coupe, Porsche 911 Carrera RS Coupe, Porsche 911 Turbo 3.3 (930) Coupe and Porsche 911 Carrera RS 3.8 (964) Coupe" width="100%"><h3>Need for Speed: Porsche Unleashed</h3><sub>PlayStation · USA SLUS-01104, Europe (Porsche 2000) SLES-02689, SLES-02700</sub><br><br>
      <b>74 cars</b> in <b>222 versions</b>: every Porsche of the game, each body at every stage of its Evolution, its hood-up twin in the same family.
      <ul>
        <li>the game's 16 paints as skins</li>
        <li>the game's own engine and <b>its own horn</b></li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/rr.gif" alt="Five cars of Ridge Racer turning a full circle each, as the app draws them for RVGL: F/A Racing, RT Blue Solvalou, Galaga RT Plid's, RT Nebulasray and 13th Racing" width="100%"><h3>Ridge Racer</h3><sub>PlayStation · Europe SCES-00001, Japan SLPS-00001, USA SCUS-94300</sub><br><br>
      All <b>13 cars</b>.
      <ul>
        <li>every car as the game draws it: the faces the console drops, the decals in the game's order</li>
        <li>the game's own engine at rest</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/rrr.gif" alt="Five cars of Ridge Racer Revolution turning a full circle each, as the app draws them for RVGL: F/A Racing, RT Pink Mappy, Galaga RT Carrot, RT Xevious Red and White Angel" width="100%"><h3>Ridge Racer Revolution</h3><sub>PlayStation · Europe SCES-00242, Japan SLPS-00150, USA SLUS-00214</sub><br><br>
      All <b>15 cars</b>: the 12, the 13&Prime; Racing, the 13&Prime; Racing Kid and White Angel.
      <ul>
        <li>every car as the game draws it</li>
        <li>the game's own engine at rest</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/cars/r4.gif" alt="Five cars of R4: Ridge Racer Type 4 turning a full circle each, as the app draws them for RVGL: Assoluto Promessa PRC S1, Lizard Nightmare MMM S4, Terrazi Wildboar RTS S3, Age Solo Supernova DRT S4 and the Pac-Man car" width="100%"><h3>R4: Ridge Racer Type 4</h3><sub>PlayStation · Japan SLPS-01800, Europe SCES-01706, USA SLUS-00797</sub><br><br>
      <b>45 cars</b> in 321 versions: the Grand Prix's 44 models in every team's livery and the Pac-Man car.
      <ul>
        <li>the race's body with the wheels where the game draws them</li>
        <li><b>each maker's own engine</b></li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/rrhs.gif" alt="Five cars of Ridge Racer High Spec Ver. turning a full circle each, as the app draws them for RVGL: F/A Racing, RT Blue Solvalou, Galaga RT Plid's, RT Xevious Red and White Angel" width="100%"><h3>Ridge Racer High Spec Ver.</h3><sub>PlayStation · Japan SLPS-01801 (R4's bonus disc)</sub><br><br>
      All <b>14 cars</b>: the 13 redrawn and White Angel.
      <ul>
        <li>the tints as bright as the console makes them</li>
        <li>the game's own engine at rest</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/dd.gif" alt="Three cars of Destruction Derby turning a full circle each, as the app draws them for RVGL: Psygnosis (Rookie), Grim Reaper (Amateur) and Smoothie (Pro)" width="100%"><h3>Destruction Derby</h3><sub>PlayStation · Europe SCES-00008, USA SCUS-94302</sub><br><br>
      All <b>3 player cars</b>: Rookie, Amateur and Pro.
      <ul>
        <li>the game's one mesh with each car's livery</li>
        <li>the wheels the game paints on the body made round tyres in the arches</li>
        <li>the game's own engine at rest</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/cars/dd2.gif" alt="Three cars of Destruction Derby 2 turning a full circle each, as the app draws them for RVGL: Rookie, Amateur and Pro" width="100%"><h3>Destruction Derby 2</h3><sub>PlayStation · Europe SLES-00299, USA SCUS-94350</sub><br><br>
      All <b>3 player cars</b>: Rookie, Amateur and Pro.
      <ul>
        <li>the race's body in each car's livery, the wheels where the race draws them</li>
        <li>the game's own engine at rest</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/ddraw.gif" alt="Five cars of Destruction Derby Raw turning a full circle each, as the app draws them for RVGL: Stinger, Cheetah, Supernova, Monsterwheel and Razorback, each in another of the car selection's paints" width="100%"><h3>Destruction Derby Raw</h3><sub>PlayStation · Europe SCES-02060, USA SLUS-00912</sub><br><br>
      All <b>36 cars</b>: the 18 models in both of their records.
      <ul>
        <li>the race's body with its number and <b>the car selection's 16 paints</b> as skins</li>
        <li>the wheels where the race places them</li>
        <li>the game's own engine at rest</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/toca.gif" alt="Five cars of TOCA Touring Car Championship turning a full circle each, as the app draws them for RVGL: Honda Accord, Vauxhall Vectra, Ford Mondeo, Renault Laguna and Team Flex Flexmobile" width="100%"><h3>TOCA Touring Car Championship</h3><sub>PlayStation · Europe SLES-00376; TOCA Championship Racing, USA SLUS-00611</sub><br><br>
      <b>10 cars</b>: the eight touring cars of the 1997 British championship and the two secret vehicles, the Tank and the Flexmobile.
      <ul>
        <li>both drivers' liveries as skins</li>
        <li>the race's model, the wheels where the game places them</li>
        <li>the game's own engine at rest and <b>its two-tone horn</b></li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/cars/toca2.gif" alt="Five cars of TOCA 2 Touring Cars turning a full circle each, as the app draws them for RVGL: Honda Accord, Ford Mondeo, Renault Laguna, Lister Storm and Jaguar XJ220" width="100%"><h3>TOCA 2 Touring Cars</h3><sub>PlayStation · Europe SLES-01542; TOCA 2 Touring Car Challenge, USA SLUS-00996</sub><br><br>
      All <b>15 cars</b>: the eight touring cars of the 1998 British championship and seven support cars, from the Formula Ford to the Jaguar XJ220.
      <ul>
        <li>their colours as skins</li>
        <li>the windows half and half as the game blends them</li>
        <li>the wheels where the game places them, the game's own engine at rest</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/wtc.gif" alt="Five cars of TOCA World Touring Cars turning a full circle each, as the app draws them for RVGL: Alfa Romeo 156, Audi A4 Quattro, Ford Mustang GT, Dodge Viper and Renault Laguna" width="100%"><h3>TOCA World Touring Cars</h3><sub>PlayStation · Europe SLES-02572</sub><br><br>
      All <b>41 cars</b>: the touring cars of its championships and the spot cars.
      <ul>
        <li>the teams' liveries as skins</li>
        <li>the windows half and half as the game blends them</li>
        <li>the wheels where the game places them, the game's own engine at rest</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/cmr.gif" alt="Five cars of Colin McRae Rally turning a full circle each, as the app draws them for RVGL: Subaru Impreza WRC, Ford Escort WRC, Audi Quattro, Lancia Delta Integrale and Ford RS200" width="100%"><h3>Colin McRae Rally</h3><sub>PlayStation · Europe SLES-00477, USA SCUS-94474 · cars only</sub><br><br>
      <b>13 cars</b> over both discs: 12 on the European one, 11 on the American one, which has no Maxi Mégane and the Impreza WRC in place of the 22B; from the Escort WRC to the Impreza.
      <ul>
        <li>each car's model, textures and rims, its glass and tyres checked against the game's dry stages</li>
        <li>both engine loops as the game sounds them at rest</li>
        <li>the frontend's sheet: power, wheelbase, drivetrain</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/cars/cmr2.gif" alt="Five cars of Colin McRae Rally 2.0 turning a full circle each, as the app draws them for RVGL: Ford Focus 1999, Mitsubishi Lancer, Lancia Stratos, Peugeot 205 Turbo 16 and Mini Cooper S" width="100%"><h3>Colin McRae Rally 2.0</h3><sub>PlayStation · Europe SLES-02605, USA SLUS-01222 · cars only</sub><br><br>
      <b>14 cars</b>; the alternate liveries of the Focus 1999, the Lancer and the Integrale are skins of their car.
      <ul>
        <li>each car as the game draws it at rest: clean windows, half-transparent glass in opaque frames, the brake lamps off, the plates and decals over the body</li>
        <li>the game's own engine at rest</li>
        <li>the car selection's sheet: drivetrain and the power and weight bars</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/vrally.gif" alt="Five cars of Need for Speed: V-Rally turning a full circle each, as the app draws them for RVGL: Subaru Impreza WRC, Peugeot 306 Maxi, Mitsubishi Lancer Ev4, Renault Maxi Megane and Citroen Saxo Kit Car" width="100%"><h3>Need for Speed: V-Rally</h3><sub>PlayStation · USA SLUS-00590 · cars only</sub><br><br>
      All <b>11 cars</b>: the six kit cars and the five WRC and Maxi cars.
      <ul>
        <li>each car as the game draws it, the wheels where the game draws them in its Championship</li>
        <li>the game's own engine at rest</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/vrally2.gif" alt="Five cars of Need for Speed: V-Rally 2 turning a full circle each, as the app draws them for RVGL: Lancia Stratos HF, Mitsubishi Lancer Evolution, Peugeot 206 WRC, Ford Focus WRC and Peugeot 205 Turbo 16" width="100%"><h3>Need for Speed: V-Rally 2</h3><sub>PlayStation · USA SLUS-01003 · cars only</sub><br><br>
      All <b>26 cars</b>: eight WRC, five Kit Cars, three 1.6 L and ten Classics, from the Lancer Evolution to the Stratos HF.
      <ul>
        <li>each car as the game draws it</li>
        <li>the game's own engine at rest</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/cars/driver.gif" alt="Five cars of Driver turning a full circle each, as the app draws them for RVGL: Driver Miami 1, Driver Frisco 1, Driver LA 1, Driver New York 1 and Driver New York 5" width="100%"><h3>Driver</h3><sub>PlayStation · Europe SLES-01816 · cars only</sub><br><br>
      The <b>17 cars</b> its missions hand the player.
      <ul>
        <li>the city's model of each with its paint</li>
        <li>the game's own engine and <b>its horn</b>, the police cars' siren</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/driver2.gif" alt="Five cars of Driver 2 turning a full circle each, as the app draws them for RVGL: Driver 2 Chicago 1, Driver 2 Havana 2, Driver 2 Vegas 1, Driver 2 Vegas 10 and Driver 2 Rio 10" width="100%"><h3>Driver 2</h3><sub>PlayStation · USA v1.1 SLUS-01161, SLUS-01318, Europe SLES-02993, SLES-12993 (both discs of each) · cars only</sub><br><br>
      The <b>39 cars</b> of its «Take a Ride» selection in Chicago, Havana, Las Vegas and Rio, the police cars among them.
      <ul>
        <li>the city's model of each with its paint</li>
        <li><b>each car's own engine and horn</b></li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/rcr.gif" alt="Five cars of RC Revenge turning a full circle each, as the app draws them for RVGL: F1, Badd RC, Phat Trucker, Griffin and UFO" width="100%"><h3>RC Revenge</h3><sub>PlayStation · USA SLUS-01168</sub><br><br>
      All <b>15 cars</b>, from Badd RC to the UFO, as the game draws them.
      <ul>
        <li><b>the game's own handling</b>: the physics is read from the game and brought to RVGL, so each car drives as it does in RC Revenge</li>
        <li>each car's own engine sound and horn, and the RC antenna where the game mounts it</li>
        <li>the UFO flies as Re-Volt's Probe UFO</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/cars/rcrpro.gif" alt="Five cars of RC Revenge Pro turning a full circle each, as the app draws them for RVGL: Badd RC Pro, Big Rock Pro, F1 Pro, Canary XL Pro and Dark Avenger Pro" width="100%"><h3>RC Revenge Pro</h3><sub>PlayStation 2 · USA SLUS-20153</sub><br><br>
      All <b>19 cars</b> in both their liveries: <b>38 versions</b>, from Badd RC Pro to Zany Zoomer Pro 2.
      <ul>
        <li><b>the game's own physics</b>, read from the game and brought to RVGL</li>
        <li>each car's own engine sound and horn, at the console's own rate</li>
        <li>the RC antenna, the see-through glass and Big Rock's dump bed</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/rollcage.gif" alt="Five cars of Rollcage turning a full circle each, as the app draws them for RVGL: Tony's car, Ria's car, Lothar's car, Jet's car and Yuri's car" width="100%"><h3>Rollcage</h3><sub>PlayStation · USA SLUS-00800</sub><br><br>
      All <b>7 cars</b>, one per driver.
      <ul>
        <li>the race's tail lights and exhaust glow as they burn at rest</li>
        <li>at RVGL's size, <b>driving on their roof as on their wheels</b>, as in the game</li>
        <li>the game's own engine at rest and <b>each driver's own horn</b></li>
        <li>top speed and acceleration from each car's own runs in the game</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/rollcage2.gif" alt="Five cars of Rollcage Stage II turning a full circle each, as the app draws them for RVGL: SubSonic Taipan, Vostok Python, Richter Viking, Unity Panther and SubSonic Cutter" width="100%"><h3>Rollcage Stage II</h3><sub>PlayStation · USA SLUS-00867</sub><br><br>
      All <b>20 cars</b> with their Type I, II and III liveries as skins, and Knight Type I and Claw Fist Type III as cars of their own: <b>22 versions</b>.
      <ul>
        <li>the race's tail lights and flares as they burn at rest</li>
        <li>at RVGL's size, <b>driving on their roof as on their wheels</b></li>
        <li>each car's own engine at rest</li>
        <li>top speed and acceleration from each car's own runs in the game</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/cars/td6.gif" alt="Five cars of Test Drive 6 turning a full circle each, as the app draws them for RVGL: Dodge Viper GTS, Ford GT40, Shelby Cobra, Jaguar XJ220 and Saleen Mustang S351 Police" width="100%"><h3>Test Drive 6</h3><sub>PlayStation · USA SLUS-00839</sub><br><br>
      All <b>40 cars</b>: the 36 road cars the garage sells and the four police cars.
      <ul>
        <li><b>the three paints of the car selection</b> as skins</li>
        <li>each car's own engine at rest and <b>the game's horn</b></li>
        <li>top speed and acceleration from the real car</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/f12000.gif" alt="Five cars of F1 2000 - Championship Edition turning a full circle each, as the app draws them for RVGL: Michael Schumacher's Ferrari, Mika Hakkinen's McLaren, Heinz-Harald Frentzen's Jordan, Eddie Irvine's Jaguar and Giancarlo Fisichella's Benetton" width="100%"><h3>F1 2000 - Championship Edition</h3><sub>PlayStation 2 · USA SLUS-20103</sub><br><br>
      <b>11 cars</b> in <b>22 versions</b>: the cars of the 2000 season's eleven teams, one version per driver.
      <ul>
        <li>the race's body with <b>the driver at the wheel</b>, his helmet and his sponsors, each team's own rims</li>
        <li>the game's own engine at rest</li>
        <li>the real car's top speed, the team's pace in the game at Monza</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/cars/nrumble.gif" alt="Five cars of NASCAR Rumble turning a full circle each, as the app draws them for RVGL: Stock Car Elite, Truck Pro, Hot Rod Elite, Chicken Truck Rookie and Sprint Elite" width="100%"><h3>NASCAR Rumble</h3><sub>PlayStation · USA SLUS-01068</sub><br><br>
      <b>12 vehicles</b> in <b>36 versions</b>: the Rookie, Pro and Elite class of each, from the stock car to the golf cart.
      <ul>
        <li>the stock car's <b>34 liveries</b>, the truck's 6 and the legend's 7 as skins</li>
        <li>the game's own engines and <b>horns</b></li>
        <li>top speed and acceleration from the game</li>
      </ul></td>
  </tr>
</table>

### 🟦 Tracks · 24 games

A track of each game, converted and raced in RVGL.

<table>
  <tr>
    <td width="33%" valign="top"><img src="media/tracks/gt1.gif" alt="Gran Turismo's High Speed Ring in RVGL: a red car and its rivals leave the chequered start line between sponsor boards and grandstands" width="100%"><h3>Gran Turismo</h3>
      All <b>11 circuits</b>: the ten courses and the Test Course. From the European and the USA v1.0 disc; the Japanese disc and USA v1.1 give cars alone.
      <ul>
        <li><b>the game's own «II»</b> as the Reversed mode of each of the ten courses</li>
        <li>the trees and the billboards as the game draws them</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/gt2.gif" alt="Gran Turismo 2's Rome Short Course in RVGL: a red car on the street circuit past trees, sponsor boards and the Colosseum" width="100%"><h3>Gran Turismo 2</h3>
      <b>28 courses</b>: the 27 closed courses and Pikes Peak Hill Climb.
      <ul>
        <li><b>the game's own Reverse</b> on 25 courses</li>
        <li>Pikes Peak as an <b>RVGL sprint track</b>, the Downhill as its Reversed mode</li>
        <li>the road split finely enough for RVGL's pickup lights</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/nfs1.gif" alt="The Need for Speed's Rusty Springs in RVGL: a car starts with the pack and drives under the gantry onto a desert road with red cliffs and cacti" width="100%"><h3>The Need for Speed</h3>
      <b>15 tracks</b>: the circuits Rusty Springs, Autumn Valley, Vertigo Ridge and Lost Vegas, the hidden Lunar Springs and Oasis Springs, and City, Coastal and Alpine in three segments each.
      <ul>
        <li>the open-road segments as <b>RVGL sprint tracks</b>, one run from end to end</li>
        <li>the waterfalls run, the flags wave, the neon signs flash</li>
        <li>every track raced the other way too</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/tracks/nfs2.gif" alt="Need for Speed II's Monolithic Studios in RVGL: a black car leaves a studio tunnel past a blue ring of planets, towards a film set of green and red towers" width="100%"><h3>Need for Speed II</h3>
      All <b>7 circuits</b>: Proving Grounds, Outback, North Country, Pacific Spirit, Mediterraneo, Mystic Peaks and Monolithic Studios.
      <ul>
        <li>its trains, boats, windmills, shuttles and flying cars move</li>
        <li>every circuit raced the other way too, which the game never does</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/nfs3.gif" alt="Need for Speed III's Atlantica in RVGL: a yellow car races through a white seaside city, between palm trees and the water" width="100%"><h3>Need for Speed III: Hot Pursuit</h3>
      All <b>14 tracks</b>: the nine of the game, from Hometown to Empire City, and the five bonus tracks, from The Room to Scorpio-7.
      <ul>
        <li>Atlantica's airship and monorails, Empire City's trains and helicopters, The Summit's cable cars move</li>
        <li>every track raced the other way too</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/nfs4.gif" alt="High Stakes' Kindiak Park in RVGL: the race starts beside a steam train that runs along the forest road" width="100%"><h3>Need for Speed: High Stakes</h3>
      All <b>10 circuits</b>: Landstrasse, Route Adonf, Kindiak Park, Durham Road, Celtic Ruins, Dolphin Cove, Snowy Ridge and the three Raceways.
      <ul>
        <li>Kindiak Park's trains, Route Adonf's balloons and Snowy Ridge's cable cars move</li>
        <li>the normal version of each, not its weather or night one</li>
        <li>every circuit raced the other way too</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/tracks/nfs5.gif" alt="Porsche Unleashed's Riviera in RVGL: an orange car in traffic on a harbour road between the sea and ochre buildings" width="100%"><h3>Need for Speed: Porsche Unleashed</h3>
      <b>53 tracks</b>: the 20 of its five areas and the three circuits, in the Modern era and in their Golden and Classic versions.
      <ul>
        <li>every track raced the other way too</li>
        <li>the road signs single-sided as the game models them, so they do not flicker</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/rr.gif" alt="Ridge Racer's Beginner / Mid-Level course in RVGL: a red car starts from the ramp beside the packed grandstand and races down between the skyscrapers" width="100%"><h3>Ridge Racer</h3>
      The course in its <b>2 layouts</b>: the short one of Beginner and Mid-Level and the long one of High-Level and T.T.
      <ul>
        <li>the hotel, the skyscrapers, the lighthouse, the billboards and the flyovers where the game places them</li>
        <li>started on the ramp, as in the game</li>
        <li><b>the game's own reverse</b>, its extra races run from the beach</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/rrr.gif" alt="Ridge Racer Revolution's Novice course in RVGL: a red car leaves the lit tunnel for the seaside road, between palm trees and beach huts" width="100%"><h3>Ridge Racer Revolution</h3>
      All <b>5 courses</b>: Novice, Intermediate, Expert and the two extra courses.
      <ul>
        <li><b>the game's own reverse race</b> on each</li>
        <li>the buildings, gantries and signs along the road, each direction its own</li>
        <li>the grandstands of the start straight with their crowd</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/tracks/r4.gif" alt="R4's Wonderhill in RVGL: a yellow car starts at dusk side by side with two rivals and reaches the cable-stayed bridge" width="100%"><h3>R4: Ridge Racer Type 4</h3>
      All <b>8 courses</b>, from Helter Skelter to Shooting Hoops.
      <ul>
        <li>each course at the scale of the game's cars</li>
        <li>every course raced the other way too, which the game never does</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/rrhs.gif" alt="Ridge Racer High Spec Ver.'s Beginner / Mid-Level course in RVGL: a red-and-green car runs along green cliffs and over the cable-stayed bridge" width="100%"><h3>Ridge Racer High Spec Ver.</h3>
      Ridge Racer's course redrawn, in the same <b>2 layouts</b>.
      <ul>
        <li>started on the ramp, as in the game, with <b>the game's own reverse</b></li>
        <li>without the game's own sky: choose one of RVGL's five</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/dd.gif" alt="Destruction Derby's Speedway I in RVGL: a blue-and-white car follows the pack between red-and-white walls, past the crowded grandstands" width="100%"><h3>Destruction Derby</h3>
      <b>11 tracks</b>: both layouts of Speedway, Crossover, Ocean Drive, Cactus Creek and City Heat, and Ruined Monastery.
      <ul>
        <li>the layouts laid out by the game's own setup code</li>
        <li><b>the game's own reverse</b> on ten of them</li>
        <li>the night of Crossover, Cactus Creek and City Heat; the two arenas are left out</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/tracks/dd2.gif" alt="Destruction Derby 2's Pine Hills Raceway in RVGL: a white car takes a banked turn and runs under the Wild Bill's gantry" width="100%"><h3>Destruction Derby 2</h3>
      All <b>7 race circuits</b>, from Pine Hills Raceway to S.C.A. Motorplex.
      <ul>
        <li>the pit lanes open to drive, a lap through them still counted</li>
        <li>trees and spectators turned towards the camera as the game turns them</li>
        <li>every circuit raced the other way too; the bowls are left out</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/ddraw.gif" alt="Destruction Derby Raw's Karsutra in RVGL: cars bunch through a dockyard past a ship's hull, cranes and yellow-black kerbs" width="100%"><h3>Destruction Derby Raw</h3>
      All <b>25 race courses</b>, the short and the long layouts as the game lists them.
      <ul>
        <li>seventeen of them the other way too; eight have a step or a jump that only goes one way</li>
        <li>the arenas are left out</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/toca.gif" alt="TOCA Touring Car Championship's Donington GP in RVGL: a red-and-white car starts in the pack on the straight with blue-and-white kerbs" width="100%"><h3>TOCA Touring Car Championship</h3>
      All <b>10 circuits</b>: the nine of the 1997 British championship and the secret Lavaland.
      <ul>
        <li>the pit lanes open to drive, a lap through them still counted</li>
        <li>the game's sky dome and its light, measured circuit by circuit</li>
        <li>every circuit raced the other way too</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/tracks/toca2.gif" alt="TOCA 2's Thruxton in RVGL: a car passes the pack in the first corner and leads through open green fields" width="100%"><h3>TOCA 2 Touring Cars</h3>
      All <b>15 circuits</b>: the eleven layouts of the 1998 British championship, Oulton Park's Island among them, and the four bonus circuits.
      <ul>
        <li>the pit lanes open to drive, a lap through them still counted</li>
        <li>every circuit raced the other way too</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/wtc.gif" alt="TOCA World Touring Cars' Suzuka in RVGL: a red-and-white car through curves edged by sand traps and red kerbs" width="100%"><h3>TOCA World Touring Cars</h3>
      All <b>23 circuits</b>, from Silverstone to Catalunya by way of Bathurst, Suzuka and Laguna Seca.
      <ul>
        <li>the pit lanes open to drive, a lap through them still counted</li>
        <li>every circuit raced the other way too</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/rcr.gif" alt="RC Revenge's Trials from the Crypt in RVGL: an RC buggy races through a haunted graveyard of twisted trees and tombs" width="100%"><h3>RC Revenge</h3>
      All <b>15 land tracks</b>.
      <ul>
        <li><b>the game's own reverse</b> on each</li>
        <li>the game's glows, lava and light cones added to the picture as the game adds them</li>
        <li>the boat races are left out</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/tracks/rcrpro.gif" alt="RC Revenge Pro's Cut-Throttle Island in RVGL: an RC buggy crosses a sandy beach among wooden pirate structures at dusk" width="100%"><h3>RC Revenge Pro</h3>
      All <b>17 car tracks</b>: the 14 land tracks and three amphibious ones on their land route.
      <ul>
        <li><b>the game's own reverse</b> on each</li>
        <li>the boat races are left out</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/rollcage.gif" alt="Rollcage's G-Force in RVGL: a green car races through a blue, icy rock tunnel" width="100%"><h3>Rollcage</h3>
      <b>15 tracks</b>: fourteen of the game's race tracks and a circuit no menu lists.
      <ul>
        <li>raced on the floor of the game's tubes</li>
        <li>eleven of them the other way too; four have a jump that only goes one way</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/rollcage2.gif" alt="Rollcage Stage II's Full Force in RVGL: a yellow car and its rivals cross a red canyon under a crimson sky" width="100%"><h3>Rollcage Stage II</h3>
      <b>19 race courses</b> of the game's twenty.
      <ul>
        <li>raced on the floor of the game's tubes</li>
        <li>fifteen of them the other way too; four have a drop or a jump that only goes one way</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/tracks/td6.gif" alt="Test Drive 6's Paris in RVGL: a blue Viper with white stripes turns with the pack and drives under the Eiffel Tower" width="100%"><h3>Test Drive 6</h3>
      All <b>17 courses</b>: Paris, New York, Rome, Hong Kong and London, and twelve circuits, from Pelton Raceway to the Caribbean.
      <ul>
        <li>the five cities as <b>RVGL sprint tracks</b>, with their side streets raced</li>
        <li><b>the game's own backward race</b> on each, with its own light, sky and textures</li>
        <li>the traffic, the police and what cars knock over are left out</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/f12000.gif" alt="F1 2000's Monaco in RVGL: a red and a yellow Formula 1 car side by side past the palaces and the grandstand full of spectators" width="100%"><h3>F1 2000 - Championship Edition</h3>
      All <b>17 circuits</b> of the 2000 championship, from Albert Park to Sepang.
      <ul>
        <li>the spectators in the stands</li>
        <li>the pit lanes open to drive, a lap through them still counted</li>
        <li>every circuit raced the other way too, which the game never does</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/tracks/nrumble.gif" alt="NASCAR Rumble's Copper Canyon in RVGL: a yellow stock car runs between red rocks and pines into a green-tiled tunnel" width="100%"><h3>NASCAR Rumble</h3>
      All <b>21 tracks</b>: three in each of the six regions and the three Bonus ones.
      <ul>
        <li>the shortcuts open to drive</li>
        <li>its objects turn and its water runs</li>
        <li>every track raced the other way too, which the game never does</li>
        <li>the power-ups and what cars break through are left out</li>
      </ul></td>
  </tr>
</table>

<a name="window"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/h-window-dark.png">
  <img src="media/h-window-light.png" alt="The window" width="100%">
</picture>

One window for both, drawn anew. The disc reads like a shop window: a card for every car or track on the left, the preview and the export on the right. It follows your system's light or dark theme; the Cars tab wears orange, the Tracks tab blue.

<p align="center"><img src="media/win-themes.png" alt="The Tracks tab of the window, its left half in the light theme and its right half in the dark one: the track cards on the left; the preview with its view buttons and layer chips, the track's sheet with the size slider, and the export panel on the right. Pictured with the app's test data." width="100%"><br><sub>The Tracks tab, light and dark, pictured with the app's test data</sub></p>

<table>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="media/win-layers-dark.png"><img src="media/win-layers-light.png" alt="The track preview with its view buttons (Orbit, Along the track, Immersive view, Lighting, Wireframe) and its layer chips (AI nodes, POS nodes, Zones, Triggers, Pickups, Start grid, Cameras, Collision), the start grid drawn on the circuit" width="100%"></picture><h3>Check the race before you race</h3><p>The AI nodes, position nodes, zones, triggers, pickups, start grid, replay cameras and collision, each a chip over the preview. Orbit the track, ride along it at road level or fly through it in the immersive view.</p></td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="media/win-listen-dark.png"><img src="media/win-listen-light.png" alt="The car's export panel: destination, colour (all colours or the selected one), engine sound (from the disc or RVGL's standard) with its Listen button beside it, handling, More options, and the Export and Delete buttons" width="100%"></picture><h3>Hear the engine first</h3><p><b>Listen</b> plays the engine you chose as RVGL will play it: at rest, revving up to the car's top speed and back. The sound from the disc or RVGL's standard one, before you export.</p></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="media/win-tour-dark.png"><img src="media/win-tour-light.png" alt="A step of the guided tour, «The tracks on the disc», 4 of 8, with Skip, Back and Next" width="100%"></picture><h3>A guided tour, in 13 languages</h3><p>At the first start the app walks you through its window, in your system's language; the menu brings the tour back at any time.</p></td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="media/win-compatible-dark.png"><img src="media/win-compatible-light.png" alt="The Compatible games table: each disc's game, region, disc, version and serial, and whether the app reads its cars and its tracks" width="100%"></picture><h3>Every disc it reads, in one table</h3><p><b>Compatible games</b> lists each disc with its serial and what it gives, cars, tracks or both. A disc the app does not read opens this table.</p></td>
  </tr>
</table>

- **One menu** (<kbd>⋯</kbd>, or <kbd>F10</kbd>) holds the rest: Settings, Check for updates, Compatible games, Guided tour, What's new, Licenses.
- **The keyboard reaches everything**: <kbd>Ctrl</kbd>+<kbd>O</kbd> opens a disc, the arrow keys move through the cards.
- **The cards' pictures** are drawn the first time a disc opens, the cards on screen first, and kept for the next time.

<a name="download"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/h-download-dark.png">
  <img src="media/h-download-light.png" alt="Download" width="100%">
</picture>

No installer: download the one file for your system and run it. Every file is in the [latest release](https://github.com/6up3r/rvgl-importer-releases/releases/latest).

| Your system | Download | First start |
| --- | --- | --- |
| **Windows 11**, or Windows 10 LTSC/Enterprise, 64-bit | [**win-x64.exe**](https://github.com/6up3r/rvgl-importer-releases/releases/latest/download/rvgl-importer-win-x64.exe) | If SmartScreen shows «Windows protected your PC», click **More info**, then **Run anyway** |
| **Windows 10 LTSC/Enterprise**, 32-bit | [**win-x86.exe**](https://github.com/6up3r/rvgl-importer-releases/releases/latest/download/rvgl-importer-win-x86.exe) | The same |
| **Windows 11 on ARM** | [**win-arm64.exe**](https://github.com/6up3r/rvgl-importer-releases/releases/latest/download/rvgl-importer-win-arm64.exe) | The same |
| **Linux**, x64 | [**linux-x64.AppImage**](https://github.com/6up3r/rvgl-importer-releases/releases/latest/download/rvgl-importer-linux-x64.AppImage) | Make it executable (`chmod +x`), then run it |
| **macOS 14+**, Apple Silicon | [**osx-arm64.zip**](https://github.com/6up3r/rvgl-importer-releases/releases/latest/download/rvgl-importer-osx-arm64.zip) | Unzip and open `RVGL Importer.app`. The app is not notarized, so macOS blocks it once: go to System Settings > Privacy & Security and click **Open Anyway** |
| **macOS 14+**, Intel | [**osx-x64.zip**](https://github.com/6up3r/rvgl-importer-releases/releases/latest/download/rvgl-importer-osx-x64.zip) | The same |

- **Which Windows file?** Settings > System > About, «System type». «64-bit operating system, x64-based processor» takes `win-x64`, «32-bit operating system» `win-x86`, «ARM-based processor» `win-arm64`.
- **Which macOS file?** Apple menu > About This Mac. «Chip: Apple M…» takes `osx-arm64`, «Processor: Intel» takes `osx-x64`.
- **What Linux needs.** The libraries .NET lists for self-contained apps, which desktop distributions usually have already: `libc6`, `libgcc-s1`, `libstdc++6`, `libssl3`, `ca-certificates`, `tzdata`, `zlib1g`, `libgssapi-krb5-2`. Then X11 for the window and FUSE to mount the AppImage. Without FUSE, start it with `--appimage-extract-and-run`.

> [!TIP]
> The app looks for a newer release here at start, and from **⋯ > Check for updates...**; it installs one if you say so, and after an update it shows once what is new. It installs a file only if its SHA-256 is listed in the release's `release.json`, signed with the authors' key (`release.json.sig`).

<a name="faq"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/h-faq-dark.png">
  <img src="media/h-faq-light.png" alt="Questions" width="100%">
</picture>

<details>
<summary><b>Does the app contain any game data?</b></summary>

No. It reads your own copy of the disc, an image or the CD in the drive, and converts the cars and the tracks on your computer.

</details>

<details>
<summary><b>Which discs does it read?</b></summary>

The discs of the thirty [games](#games) above, each named by its serial on its card; the menu's **Compatible games** lists them too, and a disc the app does not read is refused with that list. It reads a `.cue` with its `.bin`, a `.bin`, an `.iso` or an `.img`; a `.chd`, `.pbp`, `.ecm`, `.mdf`, `.mds`, `.nrg`, `.cso`, `.zip`, `.7z` or `.rar` has to be converted to `.cue`/`.bin` first.

</details>

<details>
<summary><b>Where do the exported cars and tracks go?</b></summary>

Into the destination you choose in each tab's export panel, usually your RVGL: a car into its `cars` folder, a track into its `levels` folder, with the track's picture for RVGL's track selection in the `gfx` folder beside it. Exporting a car or a track again replaces it, after asking; **Delete** removes only a car this app, or the old Car Importer, exported.

</details>

<details>
<summary><b>How do the converted cars drive?</b></summary>

Each car's top speed and acceleration in RVGL are laid over RVGL's own cars of its class, so its rating in RVGL's box follows the car. Where they come from:

- **the real car's** published top speed and 0-100 km/h: Gran Turismo, the Colin McRae Rally games, the V-Rally games, the Need for Speed games and Test Drive 6;
- **the car's own runs in the game**: Gran Turismo 2, the Rollcage games, NASCAR Rumble and the Destruction Derby, TOCA, Ridge Racer and Driver games (on a few TOCA 2 cars, the real car's);
- **the real car's top speed and the team's pace in the game**: F1 2000;
- **the game's own handling**: the RC Revenge games.

You can also give a car the handling of any of RVGL's original cars found in your RVGL; it keeps its own body and wheels.

</details>

<details>
<summary><b>What do «Under study» and «Verified» mean?</b></summary>

The mark beside a car's version tells how far along it is. **Verified** means the car was checked against the game; **Under study** means it works in RVGL but is not yet checked in full. Every car of every game is Verified but 33 of Gran Turismo 2's 1,043 versions, which keep small differences from the game.

</details>

<details>
<summary><b>How big are the tracks?</b></summary>

Scaled to RVGL's cars. Each circuit is brought to the size at which a car of RVGL sits on its road as a real car sits on the real one, the same scale the app gives the cars of these games, so no track is needlessly huge to race. The tracks of the two RC Revenge games are one and a half times that size. Want them larger? The track size slider goes up to the most RVGL takes for that track, and the length beside it is the one RVGL will show. **Export all** gives every track the size chosen, or its own largest where that is less.

</details>

<details>
<summary><b>How do I race a track the other way?</b></summary>

With RVGL's own **Reversed** mode in its track selection. 351 of the 367 tracks race both ways, and each track's card says how:

- **«Official reverse»**: 104 tracks carry the game's own reverse course, with its own mesh, walls and start grid where the game changes them;
- **«Generated reverse»**: the others are the same track the other way, with a start grid, CPU lines, turn arrows and pickups made for that direction;
- **no mark**: sixteen tracks have a step, a drop or a jump no car can take backwards and race one way only.

</details>

<details>
<summary><b>Can the CPU cars race these tracks?</b></summary>

Yes. Every track comes with a start grid for RVGL's 16 cars, the lines the CPU cars follow, lap counting, turn arrows, the boxes that put a car that left the track back on it, replay cameras, and pickups if you ask for them.

</details>

<details>
<summary><b>What does it leave out?</b></summary>

Arenas, boat races and open-road chase zones: the games' race circuits are converted, and each game's card says what is left out. Disc images in compressed or proprietary formats have to be converted to `.cue`/`.bin` first. The Windows executables are not code-signed and the macOS app is not notarized: each system asks once before it starts them (see [Download](#download)).

</details>

<details>
<summary><b>What is the signature in a track's <code>.inf</code>?</b></summary>

The list of the track's files with their SHA-256, signed by the app. When the destination already holds the track, the app can tell whether it is as it was exported or was changed since. It guards against a casual edit, not against a determined forger: the key is in the app.

</details>

<details>
<summary><b>Where does the app keep its settings?</b></summary>

In `settings.txt` of your application data folder: `%APPDATA%\rvgl-importer` on Windows, `~/.config/rvgl-importer` on Linux, `~/Library/Application Support/rvgl-importer` on macOS. A crash report, if the app ever closes unexpectedly, is written in its `crash` folder.

</details>

<br>

<div align="center">

<sub>RVGL is the community's continuation of Re-Volt (Acclaim Studios London, 1999). The games named here belong to their developers and publishers, and the car names are trademarks of their owners. This is an unofficial fan tool, not affiliated with or endorsed by any of them. The app ships no game data: it reads your own disc.</sub>

<sub>The pictures on this page are set in Sofia Sans and Sofia Sans Condensed by The Sofia Sans Project Authors, under the SIL Open Font License 1.1, the typeface of the app.</sub>

<sub>© 2026 6Up3r · Made by <b>6Up3r</b></sub>

</div>
