---
layout: default
title: Electroencephalography (EEG)
parent: Methods
nav_order: 2
---


Electroencephalography (EEG) is a method for measuring electrical activity of the brain using electrodes placed on the scalp. EEG provides high temporal resolution and is widely used to study neural responses to sensory, cognitive, and motor processes.

## What is EEG used for?

EEG can be used to measure:

- Event-related potentials (ERPs)
- Oscillatory brain activity
- Neural responses to sensory stimulation
- Brain activity during cognitive tasks

In this department, EEG is commonly combined with:

- Behavioral tasks
- Eye tracking
- Stimulation techniques or other psychophysiological measures (e.g. skin conductance)

Please note that **not all labs support all combinations of EEG with other measurement techniques**.

## EEG facilities

The Experimental Psychology department uses **TMSi EEG systems**, available in the following labs:

- **H-184** (Heymans Building, basement) – see important note about switching set-ups
- **H-186** (Heymans Building, basement)

## Switching set-ups in H-184

H-184 houses two distinct set-ups, which differ in the computer that is used to run the experiment software. (Both set-ups use the same EyeLink and acquisition computers.) 

- Default system: A PC running Windows, located in the experimenter area (outside of the cubicle).
- RIFT system: A PC running Ubuntu, located in the participant cubicle. The main advantage of this system is that it can use a very high refresh rate, as needed for RIFT studies.

__Important:__ After using the RIFT system, switch the set-up back to the default system.

To switch from the default system to the RIFT system, do the following:

- EyeLink PC: disconnect the blue ethernet cable that goes to the default system, and connect the blue ethernet cable that goes to the RIFT system (through the hole in the wall)
- Participant monitor: switch input to Display Port
- Participant keyboard and mouse: disconnect from RIFT system and connect to USB inputs on the participant monitor
- TMSi amplifier: disconnect event-exchanger cable (the big flat cable at the back of the amplifier) that goes to the default system, and reconnect the event-exchanger that goes to the RIFT system

To switch from the RIFT system to the default system, do the following:

- EyeLink PC: disconnect the blue ethernet cable that goes to the RIFT system (through the hole in the wall), and connect the blue ethernet cable that goes to the default system 
- Participant monitor: switch input to HMDI-2
- Participant keyboard and mouse: disconnect from USB inputs on the participant monitor and reconnect to RIFT system
- TMSi amplifier: disconnect event-exchanger cable (the big flat cable at the back of the amplifier) that goes to the RIFT system, and reconnect the event-exchanger that goes to the default system

## Typical workflow for an EEG study

1. Build the experiment using OpenSesame.
2. Test the experiment locally without EEG to verify logic and timing.
3. Run and test the experiment on the experiment computer with the EEG system connected.
4. Verify that output files are generated correctly.
5. If everything works as expected, start data collection.
6. Prepare the participant and apply the EEG cap.
7. Collect data and verify the output files after each session.

## Participant preparation

EEG preparation involves placing an EEG cap on the participant’s head and filling electrodes with conductive gel.

Typical preparation steps:

- Ask the participant to remove earrings, necklaces, and chewing gum.
- Clean electrode locations on the scalp and around the eyes.
- Apply the EEG cap.
- Fill electrodes with electrode gel.
- Check electrode impedance.
- Ensure signal quality before starting the experiment.

<div style="display: flex; gap: 20px; justify-content: center;flex-wrap: wrap;">

  <div style="text-align: center;">
    <a href="https://drive.google.com/file/d/1hCbbiar9sEniK9ulTCyAg8CghtfnS6gD/view?usp=sharing">
      <img src="../../assets/images/eeg-vid1.png" width="300">
    </a>
    <p><em>Video 1: Preparation</em></p>
  </div>

  <div style="text-align: center;">
    <a href="https://drive.google.com/file/d/1ECben2KBfM5KZZS77cdvqOSLFBzf-Ct1/view?usp=sharing">
      <img src="../../assets/images/eeg-vid2.png" width="300">
    </a>
    <p><em>Video 2: Setting up the cap</em></p>
  </div>

  <div style="text-align: center;">
    <a href="https://drive.google.com/file/d/1x5xV-yuJ58NrXG9J0dTg8uQAklT7xpRv/view?usp=sharing">
      <img src="../../assets/images/eeg-vid3.png" width="300">
    </a>
    <p><em>Video 3: Electrodes and gel</em></p>
  </div>

  <div style="text-align: center;">
    <a href="https://drive.google.com/file/d/1--3yifbslJwa8ODQMw6aWBKO_GPQbzI2/view?usp=sharing">
      <img src="../../assets/images/eeg-vid4.png" width="300">
    </a>
    <p><em>Video 4: Running the experiment</em></p>
  </div>
</div>



## After the session

After completing the experiment:

- Remove the EEG cap.
- Clean the electrodes and cap thoroughly.
- Store equipment properly.
- Back up the recorded data.

<div style="text-align: center;">
          <a href="https://drive.google.com/file/d/1I8GeQHG256ofCFjfNwjlbIMGNb40OYIG/view?usp=sharing">
            <img src="../../assets/images/eeg-vid5.png" width="300">
          </a>
          <p><em>Video 5: Cleaning up</em></p>
        </div>

## Data handling

After each session:

- Verify that EEG data files were recorded correctly.
- Copy the data to the appropriate project folder.
- Back up the data to a secure storage location.

<div style="display: flex; gap: 20px; justify-content: center;flex-wrap: flex;">

  <div style="text-align: center;">
    <a href="https://drive.google.com/file/d/1Vu4atj2H7Z3XVcLrkOyab6phA7nSFoVw/view?usp=sharing">
      <img src="../../assets/images/eeg-artifacts-vid1.png" width="300">
    </a>
    <p><em>Video 6: Artifacts: eye movements</em></p>
  </div>

  <div style="text-align: center;">
    <a href="https://drive.google.com/file/d/1I8GeQHG256ofCFjfNwjlbIMGNb40OYIG/view?usp=sharing">
      <img src="../../assets/images/eeg-artifacts-vid2.png" width="300">
    </a>
    <p><em>Video 7: Artifacts: muscle activity</em></p>
  </div>
</div>

## Important notes

- Always test experiments before running participants.
- Ensure impedance levels are acceptable before starting recordings.
- Keep lighting and electrical noise sources minimal during EEG recordings.
