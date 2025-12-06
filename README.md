# Driver Drowsiness Detection using OpenCV, Haarcascade and Audio Alert System

This project detects driver drowsiness in real time using OpenCV and Haarcascade. The system continuously monitors the driver's eyes through the webcam and triggers an alert (MP3 sound) when drowsiness or prolonged eye closure is detected, helping to prevent road accidents caused by fatigue.

## Features
- Real-time drowsiness monitoring using webcam
- Eye tracking using Haarcascade classifier
- Automatic alarm sound (MP3 alert) on drowsiness
- Works on laptops, PCs and embedded systems with camera
- Lightweight, fast and accurate eye-blink detection

## Technologies Used
- Python
- OpenCV
- Haarcascade XML (eye + face detection)
- Playsound / Pygame for MP3 alert

Run the program:  
python main.py  

The webcam will start automatically. If the driver closes their eyes for a certain number of consecutive frames, the system plays an alert sound to wake them up.

## Output
If the driver is awake → Normal monitoring without sound  
If eyes remain closed → System triggers MP3 alert until eyes re-open

## Applications
- Driver safety alert system
- Anti-sleep detection for long-distance driving
- Transport and logistics safety
- Car and truck monitoring systems

## Citation (BibTeX)
If you use this project in research, academics or publications, please cite the following:

@article{dinesh2025crop,
  title={Sustainable Crop Yield Forecasting Using Advanced Machine Learning Techniques Based on Comprehensive Analysis of Soil Health Parameters and Environmental Factors},
  author={Dinesh, T and Siva Balan, A},
  journal={International Journal of Advanced Engineering and Management},
  volume={1},
  number={1},
  pages={13},
  year={2025},
  doi={10.65379/tpsn2013/ijaemsv01i01p4}
}

DOI Link: https://doi.org/10.65379/tpsn2013/ijaemsv01i01p4

If this project helped you, please star the repository to support the work.
