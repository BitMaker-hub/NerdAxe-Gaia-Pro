# NerdAxe Gaia Pro

The NerdAxe Gaia Pro is a single chip Bitcoin miner built around the Bitmain BM1373 ASIC. It is the Nerdaxe Gaia with a two phase core supply (two TI TPS546D24A in a stacked configuration), Ethernet on board (WIZnet W5500), a Microchip EMC2101 fan controller and a LilyGO T-Display-S3 as the controller.

🛒 **[Get an assembled Gaia Pro at Bitronics](https://bitronics.store/products/nerdaxe-gaia-pro)**

## About this project

The Gaia Pro is designed and developed by **BitMaker** at **[Bitronics](https://bitronics.store)**, which funds the whole NerdAxe project. The schematic, the PCB layout, the prototypes, the testing and the production of every NerdAxe board are BitMaker's work, done inside Bitronics.

NerdAxe was born to bring together the spirit of the [NerdMiner](https://github.com/BitMaker-hub/NerdMiner_v2), also created by BitMaker, and the open source ASIC mining of Bitaxe: it keeps the LilyGO T-Display-S3 board of the NerdMiner and adds a real Bitmain ASIC. Since the first board, the NerdAxe Ultra (BM1366), the project has kept evolving and every new board has added new features: the NerdAxe Gamma (BM1370), the NerdAxe Gaia (BM1373) and now the Gaia Pro, with a two phase core supply and Ethernet on board.

As with the earlier boards, whose designs are public in [BitMaker-hub/NerdAxe](https://github.com/BitMaker-hub/NerdAxe), this work is shared with the community.

## Hardware design files: public on 15 February 2027

The KiCad design files of the Gaia Pro (schematic and PCB layout) will be published in this repository on **15 February 2027**, under the GPL-3.0 license. From that date anyone will be able to access the project, study it and build upon it without having to purchase a device.

If you own a Gaia Pro you do not need to wait: you can get the KiCad schematic and PCB layout of your board revision now, for free, as a download. Email support@bitronics.store with the subject **Gaia Pro source** and your order number or the serial in the board's QR code.

## Firmware

The firmware is already public. The Gaia Pro runs the Nerd\*axe version of ESP-Miner by @shufps ([ESP-Miner-NerdQAxePlus](https://github.com/shufps/ESP-Miner-NerdQAxePlus)), and the Gaia Pro builds are published in [BitMaker-hub/ESP-Miner-NerdQAxePlus](https://github.com/BitMaker-hub/ESP-Miner-NerdQAxePlus/releases).

Flash it from the browser at https://flasher.bitronics.store/ (recommended with Google Chrome).

## Other Nerdaxe boards

The Nerdaxe Gaia, Gamma and Ultra designs are in [BitMaker-hub/NerdAxe](https://github.com/BitMaker-hub/NerdAxe).

## Credits

Hardware design: BitMaker, at Bitronics.

NerdAxe started as a fork of Bitaxe and would not exist without the previous work of @skot, @benjamin-wilson and the Bitaxe developers. [Check the Bitaxe project](https://bitaxe.org)

Firmware: the Nerd\*axe version of ESP-Miner by @shufps, with the Gaia Pro builds by BitMaker.

## License

GPL-3.0, see [LICENSE](LICENSE).

Parts of this design derive from Bitaxe by Skot, originally released under the MIT License: see [LICENSE-MIT](LICENSE-MIT).
