# Intelligent-Robotic-Pick-and-Place-Pipeline
Real-time robotic pick-and-place system using YOLOv5 for biscuit detection and a regression model to map camera coordinates to XArm robot positions. Integrates live video processing, object localization, and automated gripping to perform accurate pick-and-place operations for industrial automation.

📌 Overview

This project uses a webcam and a custom-trained YOLOv5 model to detect biscuits in real time. The center of each bounding box is passed to a regression model that converts image coordinates into XArm robot coordinates. The robot then performs a full pick-and-place sequence automatically.

🚀 Features

Real-time biscuit detection using YOLOv5

Regression-based pixel → robot coordinate mapping

Automated pick, lift, move, and place routine

Smooth X/Y/Z motion control with XArm API

Gripper automation for object handling

Live webcam feed with detection overlays

🛠 Technologies Used

Python

PyTorch (YOLOv5)

OpenCV

scikit-learn (Regression model)

XArm API

Webcam (Real-time video)

📂 Project Workflow

Capture frames from webcam

Detect biscuits using YOLOv5

Find bounding box center → (cx, cy)

Predict robot coordinates using regression model

Execute pick-and-place using XArm

Display webcam feed with bounding boxes

🔧 Setup

Install dependencies

Add best.pt (YOLO model)

Add regression_model.pkl

Connect XArm to your network

Run:

python main.py

📦 Folder Structure
project/
│── best.pt
│── regression_model.pkl
│── main.py
│── README.md

📘 Applications

Industrial sorting

Vision-guided robotics

Automation research

Manufacturing systems
