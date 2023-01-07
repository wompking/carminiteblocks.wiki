[[Reappearing Blocks|Reappearing Block]] and [[Reappearing Controllers|Reappearing Controller]] are versatile tools which can be used from everything from doors to mob farms.

When a Controller, activated by redstone, is next to a Reappearing Block, that Reappearing Block transitions to the "on pulse" state. This pulse propagates through any face-connected group of Reappearing Blocks every 0.25 seconds (5 ticks), and turns them all transparent.

<img src="https://github.com/wompking/carminiteblocks/blob/master/wiki_images/reappearing_on_pulse.png?raw=true" width="300" title="A Reappearing Controller creating an on pulse">

_A Reappearing Controller creating an on pulse_


Similarly, a Controller that is not redstone active will turn transparent Reappearing Blocks back into their solid variant via an "off pulse" state.

<img src="https://github.com/wompking/carminiteblocks/blob/master/wiki_images/reappearing_off_pulse.png?raw=true" width="300" title="A Reappearing Controller creating an off pulse">

_A Reappearing Controller creating an off pulse_


Remember that Controllers only produce pulses which propagate; they have no concept of the wider world, so to speak. This means that two Controllers connected to the same group of Reappearing Blocks will vy for control; if they have the same state, nothing will happen, but if they have different states, the group of Reappearing Blocks will pulse back and forth between the transparent and solid states.


<img src="https://github.com/wompking/carminiteblocks/blob/master/wiki_images/controller_fight_0.png?raw=true" width="300" title="Two Reappearing Controllers fighting for control over a group of Reappearing Blocks. The right Controller is winning.">

_They fight one way..._

<img src="https://github.com/wompking/carminiteblocks/blob/master/wiki_images/controller_fight_1.png?raw=true" width="300" title="The same two Reappearing Controllers fighting for control over a group of Reappearing Blocks. The left Controller is winning.">

_...and the other._


Since pulses act independently of the Controllers they came from, pulses can be trapped in a loop.

<img src="https://github.com/wompking/carminiteblocks/blob/master/wiki_images/reappearing_loop.png?raw=true" width="300" title="An on and an off pulse, trapped in a loop of Reappearing Blocks.">

_["Ready?" "Ready."](https://xkcd.com/537)_

Blocks that are pushed into transparent Reappearing Blocks get broken.

<img src="https://github.com/wompking/carminiteblocks/blob/master/wiki_images/reappearing_block_break_1.png?raw=true" width="300" title="A transparent Reappearing Block, next to a piston ready to push an Oak Wood block into it.">

_To show you the power of Flex Seal,_

<img src="https://github.com/wompking/carminiteblocks/blob/master/wiki_images/reappearing_block_break_2.png?raw=true" width="300" title="The same setup, but the Oak Wood block is broken.">

_I cut this Oak Wood in half!_