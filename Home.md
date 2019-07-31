# FamiStudio Wiki

## Concepts

A FamiStudio project contains:
- A list of _Songs_
- A list of _Instruments_
- A list of _DPCM samples_

Songs are made of _Patterns_, which are on one of the 5 _Channels_ supported by the NES. _Patterns_ contain _Notes_ which are played by an _Instrument_ (DPCM samples do not require an instrument). _Instruments_ may have some of their attributes (pitch, volume) modulated by _Envelopes_. 

Most of the operations are performed with the mouse. In general:
- The left mouse button _adds_ stuff
- The right mouse buttons _removes_ stuff.
- The middle mouse buttons (and wheel) pans and zoom

If you are working on a trackpad, all actions requiring the middle mouse buttons can be done with Alt+Left click. 

## Main Window

The UI was designed to be a simple as possible, there are almost no context menus. 

The main window has 4 main components:
- The _Toolbar_ (on top)
- The _Project Explorer_ (on the right) is where you add/remove/edit songs and instruments.
- The _Sequencer_ (below the toolbar) is where you schedule your patterns on one of the 5 channels. It gives a high-level view of the song.
- The _Piano Roll_ (below the sequencer) is where you edit your patterns.

At any given moment there is always:
- A selected channel, in bold in the sequencer
- A selected song, in bold in the project explorer song list
- A selected intrument, in bold in the project explorer instrument list.

The sequencer and piano roll will display the information for the currently selected song. The piano roll will play notes for the currently selected instrument, and output it on the currently selected channel.

## Project Explorer

The project explorer displays the list of songs and instruments in the current project. 

### Adding/remove songs and instruments
You can add a song or instrument by pressing the "+" sign, and you can delete a song or instrument by right-clicking on it. Deleting an instrument will delete all notes used by that instrument. Note that there always needs to be at least one song in a project.

### Editing song/instrument attributes
Double-clicking on a song or instrument will allow you to change its name, color and other attributes. Names must be unique.

### Replacing an instrument by another
Clicking on an instrument name and _dragging_ it over another instrument will allow you to replace all notes of the first instrument by the second. This is useful prior to deleting an instrument.

### Editing instrument envelopes


### Copying instrument envlelopes

## Sequencer

## Piano Roll
