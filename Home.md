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

Each instrument has 4 buttons :
- The volume envelope
- The pitch envelope
- The arpeggio envelope
- The duty cycle, four possible settings (only useful for the Square channel).

If an instrument has no envelope for a particular type, it will appear dimmed.

### Adding/remove songs and instruments
You can add a song or instrument by pressing the "+" sign, and you can delete a song or instrument by right-clicking on it. Deleting an instrument will delete all notes used by that instrument. Note that there always needs to be at least one song in a project.

### Editing song/instrument attributes
Double-clicking on a song or instrument will allow you to change its name, color and other attributes. Names must be unique.

### Replacing an instrument by another
Clicking on an instrument name and _dragging_ it over another instrument will allow you to replace all notes of the first instrument by the second. This is useful prior to deleting an instrument.

### Editing instrument envelopes
Clicking on an envelope button will start editing it in the piano roll. The duty cycle button will cycle between the 4 possible settings: 12.5%, 25%, 50% and inverted 25% since FamiTone2 does not support duty cycle envelopes. For more info on how to edit or delete envelopes, please refer to the piano roll section. 

### Copying instrument envelopes
Clicking on an envelope and dragging it on another instrument will copy that envelope from the first to the second. Note that unlike FamiTracker, envelopes are not explicitly shared between instruments. Identical envelopes will be combined when exporting to FamiTone2, but it is your responsibility to optimize the content and ensure that you limit the number of unique envelopes. 

## Sequencer

## Piano Roll
