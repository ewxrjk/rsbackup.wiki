On the [visualization branch](https://github.com/ewxrjk/rsbackup/tree/visualization) (and very soon on master) I have been working on a new rsbackup feature to provide graphical representation of backup history.

If you want to try it out, check out the branch and build it in the normal way, then try out the new `rsbackup-graph` command.  You will need, at least:
> apt-get install libpangomm-1.4-dev libcairomm-1.0-dev

At the moment the only user documentation is the `--help` output.

Please note that it is branched from (roughly) 3.0 which hasn't been released yet.  So if you install this then you would be upgrading to an unreleased version (although 3.0 will hopefully be released quite soon).

I welcome feedback, using [sgo-software-discuss](http://www.chiark.greenend.org.uk/mailman/listinfo/sgo-software-discuss).

## Missing Functionality

There's a lot of functionality yet to do:
* Automatic selection of colors (underway)
* User configuration of colors
* User configuration of padding and dimensions
* User configuration of font
* User configuration of layout (e.g. hosts on the left, volumes on the right)
* Integrate the output into the HTML report, as an option

## Technical Work

There's some technical work that might need to be done to. These may be considered, to some extent, open questions:
* Maybe refactor `Command` class to support more than one executable.
* Built librsbackup as a shared library, so the the code isn't all duplicated.
  * This would be a 'private' shared library between `rsbackup` and `rsbackup-graph` - not something with a published API (at least without strong demand).
* Split into two `.deb` files.  `rsbackup.deb` would be much as it is now, `rsbackup-visualize.deb` would contain the visualization tool(s).
  * The reason for the split would be to avoid a backup program depending on a huge rendering stack for vector graphics and fonts.

## Example Output

![prototype output](http://www.greenend.org.uk/rjk/junk/rsbackup.png)