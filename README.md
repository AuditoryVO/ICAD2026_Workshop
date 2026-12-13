# ICAD 2026 SoniAladin Workshop
Exploring Aladin Sky Atlas through sound with SoniAladin.

SoniAladin is an application developed in the context of the Open Science initiative of the Spanish Virtual Observatory (SVO). It allows the transformation of Aladin’s virtual sky into audible representations.

Try the SoniAladin Interactive Gallery reel: https://auditoryvo.github.io/ICAD2026_Workshop/

This research has made use of the Spanish Virtual Observatory (https://svo.cab.inta-csic.es) project funded by MCIN/AEI/10.13039/501100011033 through grant PID2023-146210NB-I00.
![](UI.jpg)

This research has also made use of "Aladin sky atlas" developed at CDS, Strasbourg Observatory, France.
[2000A&AS..143...33B](https://ui.adsabs.harvard.edu/abs/2000A%26AS..143...33B/abstract) (Aladin Desktop), [2014ASPC..485..277B](https://ui.adsabs.harvard.edu/abs/2014ASPC..485..277B/abstract) (Aladin Lite v2), and [2022ASPC..532....7B](https://ui.adsabs.harvard.edu/abs/2022ASPC..532....7B/abstract) (Aladin Lite v3).

---------------------------------------------------------
ONLY FOR PYTHON-BASED SONIALADIN INSTALLATION:

Please explore the Documentation folder and read carefully the "SoniAladin-Installation_guidelines" file. Quick Installation guidelines can also be found both for Mac and Windows. You can find additional information in the ICAD'26 reference paper "Exploring Aladin Sky Atlas through sound".   

Three alternative versions of SoniAladin are provided:
- SoniAladin.py and SoniAladin.ipynb: Initial prototype used for ICAD'26 workshop and concert. Requires a DAW or virtual synthesizer to generate sound.
- SoniAladin-Synth.py: Includes TinySoundFont library to generate sound without additional software and configuration.
- SoniAladin_VO.py: Provides direct links to Simbad and Vizier information of the objects searched in Aladin when the sonification finishes.

<img width="1196" height="855" alt="UI" src="https://github.com/user-attachments/assets/b9398f28-5b09-47bf-adf2-774f3ebb3b83" />

---------------------------------------------------------

ALTERNATIVE INSTALLATION (clone or download this repo):

The voice recognition module requires the local model vosk-model-small-en-us-0.15.

	1- Download and unzip it from: https://alphacephei.com/vosk/models
	
	2- Copy the unzipped vosk-model-small-en-us-0.15 folder in the SoniAladin folder.
	
US English model for mobile Vosk applications.
Copyright 2020 Alpha Cephei Inc.
Accuracy: 10.38 (tedlium test) 9.85 (librispeech test-clean).
Speed: 0.11xRT (desktop).
Latency: 0.15s (right context).

	3- On mac, open GarageBand an load a virtual instrument, for instance a 'Classic Electric Piano'.
	   You'll also need to activate the IAC driver in MIDI System preferences.
	   On Windows, SoniAladin uses GM directly so you don't need an additional sound engine.  

	4- Run SoniAladin.py from the TerminaL
	
	5- Say 'music' or press 'right arrow' to start the sonification. 
	   Say 'stop' or press 'left arrow' to stop the sonification. 
	   Say 'exit' or press'Esc' to finish.
