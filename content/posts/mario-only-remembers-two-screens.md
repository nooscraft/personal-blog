+++
title = "Mario only remembers two screens"
date = 2026-12-16
description = "Why the original Super Mario Bros. never lets you walk back left: the level lives in a 416-byte, two-screen buffer. Plus my childhood speedrunning, which was mostly holding B."
draft = false
[taxonomies]
tags = ["games", "nes", "super-mario-bros", "retro"]
categories = ["Personal"]
+++

In Super Mario Bros., Mario never walks back left: the game only remembers two screens of the level, 416 bytes. I never wondered why.

The NES has [2 KB of internal RAM](https://www.nesdev.org/w/index.php?title=CPU_memory_map&oldid=24447). The level map, decoded one column at a time ahead of Mario, lives in two block buffers, 208 bytes each. After column 31 the counter wraps to 0, the newest column overwriting the oldest: a ring buffer, a fixed-size buffer where writing past the end wraps around to the start. 32 columns.

Grepped from [doppelganger's Super Mario Bros. disassembly](https://gist.github.com/1wErt3r/4048722/59e88c0028a58c6d7b9156749230ccac647bc7d4), machine code made readable, with comments:

```text
$ grep -n -E 'Block_Buffer_. +=|0-1f\)|left movement,|nullify horiz|RightXSpdData:|\$28, \$18, \$10' SMBDIS.ASM
452:Block_Buffer_1        = $0500
453:Block_Buffer_2        = $05d0
3071:           and #%00011111           ;mask out all but 5 LSB (0-1f)
5392:            bmi InitScrlAmt           ;negative for left movement, branch
5449:              sta Player_X_Speed          ;otherwise nullify horizontal speed of player
6029:MaxRightXSpdData:
6030:      .db $28, $18, $10
```

First come the buffer addresses, then the mask wrapping the counter at 31. Scrolling is skipped unless Mario moves right, and the left edge zeroes his speed: the invisible wall. As far as I can read it, nothing else remembers hit blocks, so going back would refill the Starman block.

The last lines are the speed table: `$28` running, `$18` walking. In sixteenths of a pixel per frame, roughly 60 a second, that is 2.5 pixels against 1.5. Holding B was my childhood speedrun. Mario accelerates, I reach the pits sooner. Full speed makes bad decisions final.

Have fun running right.
