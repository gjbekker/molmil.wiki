#### Currently supported formats
- Gromacs' TRR format (.trr)
- Gromacs' XTC format (.xtc)
- MyPresto's trajectory format (.cor)
- Multiple models in the PDB/mmCIF/PDBML files (not recommended due to size)

#### How to load
1. Open <a target="_blank" href="http://gjbekker.github.io/molmil/">Molmil</a>
2. Drag-and-drop the structure file (e.g. PDB or GRO) from your drive into the Molmil canvas
3. Drag and drop the trajectory file (see above) from your drive into the Molmil canvas (note that the topology of the structure file and the trajectory file should be the same)
4. From Molmil's main menu (top left corner) select `Animation`
5. Use the play controls in the `Animation controls` panel to control the animation.
6. Optional: to make movies, download and start <a target="_blank" href="https://github.com/gjbekker/molmil/blob/master/video_server/video_server.py">video_server.py</a> and select `Save` --> `MP4 video` from Molmil's main menu. Then click on `Play & Record` to start the animation and recording. Note that a folder called "output" should exist in the folder you start video_server.py from (that's were the video will be saved to) and the `MP4 video` option in the menu will not work unless video_server.py is running and can be detected.

