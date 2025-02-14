# Google Summer of Code (GSoC) 2025 Project Ideas

Welcome to the **Google Summer of Code (GSoC) Project Ideas** wiki! Here you will find a list of ideas for potential projects that you can work on as part of your participation in GSoC. These ideas range from enhancing existing features, implementing new functionality, improving performance, and expanding the reach of the project.

Feel free to explore the ideas, ask questions, and contribute your own ideas!

## Table of Contents
- [Introduction](#introduction)
- [Project Ideas](#project-ideas)
  - [Idea 1: Send Real-Time Encoder Updates to the DOM](#idea-1-send-real-time-encoder-updates-to-the-dom)
  - [Idea 2: Real-Time Audio Playback Visualizer](#idea-2-real-time-audio-playback-visualizer)
- [How to Apply](#how-to-apply)
- [Resources](#resources)

---

## Project Ideas

### Idea 1: Send Real-Time Encoder Updates to the DOM
**Objective**: Enhance the current speech and note encoder to provide live progress updates to the DOM. The encoder will process audio files in the background using Web Workers and send real-time updates to the UI.

**Description**:
- Currently PN logs progress updates on the console . It does not send progress updates back to the DOM .
The issue is about sending real-time updates from the encoder and `processAudioData` to the DOM, so that users can see live information as the audio data is being processed. This could include visual updates such as displaying waveform data, showing progress bars, or other relevant information while audio is being encoded or processed.

- Use Web Workers or `setInterval/requestAnimationFrame` to periodically send updates from the audio encoder and `processAudioData` to the DOM.
- Implement a mechanism to update the DOM (e.g., updating a progress bar or visualizing the waveform) based on real-time data from the audio processing pipeline..
- Use `Web Audio` API (if needed) or custom functions to generate audio data and send updates to the UI as the audio data is processed..

**Issues**: [Send Real-Time Updates to the DOM](https://github.com/PlayNoise/PlayNoise.js/issues/18)

**Skills Required**: JavaScript, HTML5, Web Audio API, CSS  
**Size**: Large  
**Time**: 350 hours  

**Potential Mentors**: @forchapeatl - forchapearl1@gmail.com, @TildaDares - mathildaudufo@gmail.com  

---

### Idea 2: Real-Time Audio Playback Visualizer
**Objective**: Build a real-time audio playback visualizer to display the audio waveform or frequency spectrum.

**Description**:
- Create an audio visualizer that dynamically updates in real-time as the audio plays.
- Use the **AnalyserNode** from the Web Audio API to extract frequency and time-domain data from the audio source.
- Implement different visualization modes such as waveform, frequency bars, or a circular display.
- The visualizer should be able to work seamlessly with both live audio streams and pre-recorded audio.

**Skills Required**: JavaScript, Web Audio API, Canvas API, CSS  
**Issues**: [Creating a Visualizer](https://github.com/PlayNoise/PlayNoise.js/issues/11)  

**Size**: Large  
**Time**: 350 hours  

**Potential Mentors**: @forchapeatl - forchapearl1@gmail.com, @TildaDares - mathildaudufo@gmail.com  

---

## How to Apply
Please read GSoC intructions:

- [GSoC FAQ](https://developers.google.com/open-source/gsoc/faq) 
- [Google's instructions for participating](https://summerofcode.withgoogle.com/). 
- [PlayNoise Instructions for contributors](https://github.com/PlayNoise/gsoc/blob/main/contributor-guidance.md)

Interested in working on one of the above project ideas? Here's how to apply:
1. **Fork** the repository and explore the code.
2. **Choose a project** idea from the list and provide a detailed proposal on how you plan to work on it.
3. Make sure to include:
   - Your experience and skills.
   - A timeline for your project.
   - Any challenges you anticipate and how you plan to overcome them.
4. Submit your application via the **Google Summer of Code portal**.
5. Here is an [example proposal](https://publiclab.org/notes/forcha/04-05-2022/gsoc-proposal-full-screen-ui-and-video-upload)

We look forward to seeing your ideas!

---

## Resources

Here are some helpful resources to get started with your GSoC application and contribute to our project:
- [Google Summer of Code Official Website](https://summerofcode.withgoogle.com/)
- [Web Audio API Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
- [MDN JavaScript Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [Canvas API Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)

---

We hope you find an exciting project idea to work on and contribute to the community. Good luck with your Google Summer of Code application!