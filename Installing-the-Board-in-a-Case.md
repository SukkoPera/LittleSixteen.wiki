The board can be installed in either a Breadbin or a C64C-style case.

If you don't have a spare case, [Retrofuzion is making new Breadbins in various colors](https://www.retrofuzion.com/products/breadbin-case-set), while [iComp has C64C-style ones available](https://icomp.de/shop-icomp/index.php/en/shop/product/c64c-case.html) (_Retro Black_ recommended, of course!).

(Note: The above are not sponsors, info is provided just for a practical matter.)

Whatever case you choose, there are a few details you should pay attention to.

## Both Cases
- Before soldering the power switch, put the board in the case and make sure it can move freely. You will probably have to solder the switch at a very slight angle in order to achieve this.
- The hex screws holding the metal plate to the plastic part of the joystick connectors must be removed and replaced with flat screws or some kind of glue:
  <img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/d11b6d26-57ef-4724-b3b9-e4aeac390113" />

## Breadbin
<img width="954" height="718" alt="image" src="https://github.com/user-attachments/assets/489d1f3f-7b06-429c-97ae-7832faf6b001" />

- The screw posts seem to be all a bit out of place. I don't know if this is an issue with an original C64 board too, but since all the screw holes line up extremely well with the posts on the iComp case, I think this is an issue with the Retrofuzion case. Anyway, it's easy to install the screws at angle and tighten them appropriately.
- When you tighten the rightmost screw holding the side bracket, take care not to knock off the ESD protection diodes:

   <img width="354" height="600" alt="image" src="https://github.com/user-attachments/assets/247cf0e7-11b6-42ec-a390-545814db925a" />

## C64C-Style
- If using metal keyboard mounts, apply some **thick** insulation tape to the part that will be contacting the board:

  <img width="541" height="718" alt="image" src="https://github.com/user-attachments/assets/ca4ebcae-0680-48b1-ab46-dda862cd031d" />

  Also take care not to tighten the corresponding screw too much, as the mount will be sitting on the ESD protection diode.

- You might need to add some thickness under the right mount, in order to make the board sit flush. I used a couple of spare washers from the Mechboard16 assembly:

  <img width="954" height="718" alt="image" src="https://github.com/user-attachments/assets/c62a3988-990d-47b1-b95e-75c6795deedb" />

- If using the original metallic keyboard frames, there is a significant risk of short-circuiting the unused surface mount pads for U93/U94/U95. Metallic frames are outright unusable if these are installed instead of the through-hole diodes for electrostatic discharge protection.

  In addition, U17 and U18 sit too high on the board if socketed and an original metal frame is used. RP2 also doesn't allow the metal frame to sit correctly.

  ![Image](https://github.com/user-attachments/assets/32826b3c-23c7-488d-9a91-a8be4bd67541)

  To work around this, install U17 and U18 directly to the board and modify the metallic frame, or modify the frame further to allow more clearance for socketed U17 and U18. Use electrical tape around the mount point to prevent shorting against the pads for U93-95. Alternately, a 3D-printed plastic frame for a C64C keyboard may avoid this entirely.

  ![Image](https://github.com/user-attachments/assets/7df495c0-3043-4c43-8371-b77c7b137714)

- The top right screw hole does not line up very well with the corresponding post. Sorry for that, this will be fixed at some point.

  <img width="900" height="900" alt="image" src="https://github.com/user-attachments/assets/3ff99b19-6508-4d04-a6d7-48926ca55997" />


(_Thanks to Commodorekevin, Great White Retro and manfred.moser._)