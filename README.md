# real-time-juggle-tracker

A vision-based system that tracks and counts soccer juggling in real time using object detection, tracking, and event detection logic.

---

## Motivation

Soccer juggling is a common warm-up exercise, but tracking repetitions manually is tedious and error-prone. This project aims to automate juggle counting using computer vision, enabling a more consistent and hands-free training experience.

---

## Approach

The system consists of three main components:

1. **Object Detection**  
   Detect the soccer ball in each frame using YOLOv8.

2. **Tracking**  
   Track the ball across frames to maintain trajectory consistency.

3. **Event Detection**  
   Identify valid juggle events based on motion patterns (e.g., upward motion followed by controlled descent).

The system outputs a real-time juggle count from video input.

---

## Current Status

- [ ] Video input pipeline
- [ ] Ball detection using YOLOv8
- [ ] Ball tracking across frames
- [ ] Juggle event detection logic
- [ ] Real-time counter overlay

Work in progress.

---

## Tech Stack

- Python
- OpenCV
- YOLOv8 (Ultralytics)
- NumPy

---

## Planned Improvements

- Improve robustness under occlusion and motion blur  
- Add trajectory smoothing  
- Support different environments (indoor/outdoor)  
- Add performance analytics (e.g., streaks, consistency)

---

## Future Work

- Pose estimation for more accurate foot-ball interaction detection  
- Model fine-tuning for improved ball detection accuracy  
- Mobile or web-based interface for real-time feedback  

---

## Getting Started

*(To be added)*

---

## Demo

*(To be added)*

---

## License

*(To be added)*
