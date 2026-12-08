# Bartop 2 Players with Raspberry Pi

Plans, sources and notes of my bartop arcade: an arcade cabinet small enough to sit on a table, yet large enough to house the monitor and a 2-player control panel (no coin box).

![Preview](/photos/bartop_2_players_with_raspberry_pi.jpg?raw=true "Preview")

## Features

* Wood cabinet (14 mm poplar plywood)
* 17" LCD monitor
* Stereo speakers
* LED-backlit marquee
* Control panel for 2 players
* Powered by Raspberry Pi with RetroPie

## Photos

The construction steps and the finished bartop. Click a photo for the full-size version.

| | | |
|---|---|---|
| <a href="photos/build/01-cutting-the-wood-parts.jpg"><img src="photos/build/thumbs/01-cutting-the-wood-parts.jpg" width="260" alt="Cutting the wood parts"></a><br>1. Cutting the wood parts | <a href="photos/build/02-preparing-the-parts-for-assembly.jpg"><img src="photos/build/thumbs/02-preparing-the-parts-for-assembly.jpg" width="260" alt="Preparing the parts for assembly"></a><br>2. Preparing the parts for assembly | <a href="photos/build/03-first-assembly-started.jpg"><img src="photos/build/thumbs/03-first-assembly-started.jpg" width="260" alt="First assembly of the wood parts"></a><br>3. First assembly of the wood parts |
| <a href="photos/build/04-first-assembly-completed.jpg"><img src="photos/build/thumbs/04-first-assembly-completed.jpg" width="260" alt="First assembly completed"></a><br>4. First assembly completed | <a href="photos/build/05-wood-finishing-1.jpg"><img src="photos/build/thumbs/05-wood-finishing-1.jpg" width="260" alt="Wood finishing"></a><br>5. Wood finishing | <a href="photos/build/06-wood-finishing-2.jpg"><img src="photos/build/thumbs/06-wood-finishing-2.jpg" width="260" alt="Wood finishing"></a><br>6. Wood finishing |
| <a href="photos/build/07-wood-finishing-3.jpg"><img src="photos/build/thumbs/07-wood-finishing-3.jpg" width="260" alt="Wood finishing"></a><br>7. Wood finishing | <a href="photos/build/08-rear-door-open.jpg"><img src="photos/build/thumbs/08-rear-door-open.jpg" width="260" alt="Rear door open"></a><br>8. Rear door open | <a href="photos/build/09-rear-door-closed.jpg"><img src="photos/build/thumbs/09-rear-door-closed.jpg" width="260" alt="Rear door closed, held by a magnet"></a><br>9. Rear door closed, held by a magnet |
| <a href="photos/build/10-control-panel-open-wiring.jpg"><img src="photos/build/thumbs/10-control-panel-open-wiring.jpg" width="260" alt="Control panel open, with the wiring"></a><br>10. Control panel open, with the wiring | <a href="photos/build/11-finished-bartop-1.jpg"><img src="photos/build/thumbs/11-finished-bartop-1.jpg" width="260" alt="The finished bartop"></a><br>11. The finished bartop | <a href="photos/build/12-control-panel.jpg"><img src="photos/build/thumbs/12-control-panel.jpg" width="260" alt="Control panel"></a><br>12. Control panel |
| <a href="photos/build/13-finished-bartop-2.jpg"><img src="photos/build/thumbs/13-finished-bartop-2.jpg" width="260" alt="The finished bartop"></a><br>13. The finished bartop | | |

## Cabinet

I designed the cabinet with SketchUp, learning it along the way and taking into account all the issues of cutting and measuring the wood. I'm neither a DIY expert nor a woodworker, so I did a lot of feasibility checks: my dad was a great help, and we cut the wood at home.

![Cabinet](/photos/cabinet.png?raw=true "Cabinet")

* The cabinet is 50 cm wide. This is the only measurement not shown in the plans, and it depends on the size of your monitor.
* All the other measurements are in the [cabinet PDF](/src/cabinet.pdf?raw=true) or can be derived from it.
* The control panel (A and B) can be opened for maintenance, and so can the rear door (between D and E).

## Control panel

The control panel hosts 2 joysticks and 12 buttons in the top part, leaving room for 4 buttons (Player 1, Coin 1, Player 2, Coin 2) in the bottom part. I designed it with Adobe Illustrator, because I already knew it and it works well with millimeters as the unit of measure.

![Control Panel](/photos/control_panel.png?raw=true "Control Panel")

* The panel is 50 cm x 22 cm x 14 mm.
* The [control panel PDF](/src/control_panel.pdf?raw=true) has the position and size of every hole for buttons and joysticks.

## Shopping list

Prices are what I paid in 2016.

| Qty | Part | Notes | Price |
|---|---|---|---|
| 1 | Raspberry Pi 3 | | 42 € |
| 1 | Ultimarc I-PAC 2 | USB keyboard encoder for the controls | 53 € |
| 2 | Seimitsu LS-32 Arcade Joystick | Cherry D44X switches (4.8 mm), screws included | 35 € |
| 2 | Seimitsu LS-32 Shaft Extender | +15 mm, needed with a 14 mm panel | 5 € |
| 12 | Happ Competition Arcade Button | Cherry D44X switch (4.8 mm) | 40 € |
| 2 | Happ Concave Arcade Start Button | Cherry D44X switch (4.8 mm) | 8 € |
| 2 | Happ Standard Arcade Button | Cherry D44X switch (4.8 mm) | 6 € |
| 1 | LED strip, 100 cm | Marquee backlight | 12 € |
| 1 | Trust Leto 2.0 stereo speakers | | 10 € |
| 1 | HDMI to DVI adapter | For the monitor | 8 € |
| 1 | 17" LCD monitor | Used, I got it for free | 0 € |
| 2 | 14 mm poplar plywood panels | 80 x 80 cm and 150 x 50 cm | ~50 € |

The arcade parts were bought from Arcade World UK. The decal on the LED-backlit marquee was printed by Outsideprint: easy to use, fast and with great support.

### Why the I-PAC 2

The controls could be wired straight to the Raspberry Pi GPIO, but that goes against modularity, a must for me. The I-PAC 2 turns the control panel into a USB keyboard: every arcade button acts like a key. This way the Raspberry Pi and the controls can be replaced or extended independently, without headaches.

## FAQ

Collected from the questions readers asked about this build over the years.

**How do I print the plans at real size?**

Print the PDFs at 100% (1:1), without "fit to page". With a home printer the drawing is split across several A4 sheets that you put side by side, for example with a tool like Block Posters; otherwise go to a print shop. Then lay the printout on the wood and cut along it.

**Can I use a bigger monitor, like a 19"?**

Yes. Adapt the size of the bezel (the glass or plexiglass in front of the monitor) to your LCD, and if needed make the cabinet wider. One builder went for 58-60 cm, with a taller lower part to give the control panel more room.

**How are the bezel and the marquee held in place?**

They are the trickiest part of the cabinet.
* Bezel: a metal stop at the bottom holds the glass/plexiglass (photos [5](photos/build/05-wood-finishing-1.jpg) and [7](photos/build/07-wood-finishing-3.jpg)), and the top is screwed to piece G, the one holding the speakers. It can't move up or down (the stop), left or right (the side panels), or in and out (it rests on the LCD).
* Marquee: pieces G and F have grooves, so the glass/plexiglass slots in during assembly.

**How are pieces E and F joined?**

See [photo 3](photos/build/03-first-assembly-started.jpg) of the construction.

**Does the 14 mm panel shorten the joystick throw?**

Yes, that's why I added the Seimitsu shaft extenders (+15 mm). If you add a protective plexiglass layer on top, choose a thin one, or carve the wood a bit under the joysticks to gain a few millimeters.

**What does the I-PAC 2 do? Is it the same board that comes with arcade button kits?**

It's a keyboard encoder: you wire buttons and joysticks to the I-PAC 2 and plug it into the Raspberry Pi via USB, so every button press is seen as a key press. I didn't use a kit: I bought every part separately.

**The monitor doesn't turn on by itself when I power the bartop.**

Not every monitor turns back on automatically when power is restored. Look for a setting like "auto power on" in the monitor menu.

## Sources

* [Cabinet](/src/cabinet.layout?raw=true), made with SketchUp ([PDF](/src/cabinet.pdf?raw=true))
* [Control Panel](/src/control_panel.ai?raw=true), made with Adobe Illustrator ([PDF](/src/control_panel.pdf?raw=true))

## Thanks

Arcade Italia for showing me the right way, RetroPie for the great software shared with the community, and last but not least my dad.

Insert coin...

## Author

* **Daniele Simonin**, [melodycode.com](https://melodycode.com) ([GitHub](https://github.com/SnaKKo))

## License

This project is licensed under the terms of the [MIT license](LICENSE).
