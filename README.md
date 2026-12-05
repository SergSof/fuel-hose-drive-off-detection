# Fuel Hose Drive-Off Detection

**English** | [Русский](README.ru.md)

## The problem

If a driver pulls away before returning the fuel nozzle to its holder, the vehicle can damage the hose or dispenser. I built a system that raises an alert as the vehicle starts moving.

## How it works

1. **Nozzle status.** The software receives a reed-switch signal through the dispenser system indicating whether the nozzle is in its holder.
2. **Vehicle movement.** A pretrained YOLO model detects the vehicle in the video stream. A shift in its bounding box triggers a second check.
3. **Confirmation using the license plate.** A fine-tuned YOLO model locates the plate. The system measures the movement of its bounding box without reading the characters.

The alert only triggers when the nozzle is out of its holder and vehicle movement is confirmed.

## Status

The system is undergoing field testing at a fuel station. This repository presents the approach and a demonstration, not a formal performance report.

## Fuel Station Footage

https://github.com/user-attachments/assets/7d012e59-b04d-402c-8b3c-28ad394635cc

[Original recording on Google Drive](https://drive.google.com/file/d/1gLvZyJlmP-qda9sM7vhvhWyPoG49JObs/view?usp=drivesdk)

Sergei Kondratov
