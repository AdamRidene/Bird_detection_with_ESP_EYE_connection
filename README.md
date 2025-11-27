# Bird_detection_with_ESP_EYE_connection

![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg) ![Python](https://img.shields.io/badge/Python-3.x-blue) ![Platform](https://img.shields.io/badge/Platform-ESP32%20%7C%20Raspberry%20Pi-green)

This project implements a smart bird detection system. It streams video from an **ESP-EYE** module to a local server (e.g., Raspberry Pi or PC), where a **YOLOv8** model processes the feed in real-time. When a bird is detected, the system crops the image and automatically uploads it to **Supabase Storage**.

## Features

* **Video Streaming:** Low-latency MJPEG streaming via ESP-EYE over WiFi.
* **Real-Time Detection:** Uses YOLOv8n (optimized with [NCNN](https://docs.ultralytics.com/fr/integrations/ncnn/#installation)) to detect birds in the video feed.
* **Smart Capture:** Automatically crops detected birds from the video frame.
* **Cloud Storage:** Uploads captured images to a Supabase bucket in the background without freezing the video stream.
* **Custom Model:** Includes a Jupyter Notebook for training a YOLOv8 model on specific bird species (Blackbird, Blue Tit, Goldfinch, Great Tit, Greenfinch, Robin, Sparrow).

## 🛠️ Hardware Requirements

* **ESP-EYE** 
* **Computer/Raspberry Pi** (to run the Python inference script)

##  Project Structure

* **`ESP_EYE_connection.ino`**: Arduino firmware for the ESP-EYE. Handles WiFi connection, mDNS (`espeye.local`), and the web server for video streaming.
* **`inference_after_getting_video_stream.py`**: The main Python client. Connects to the ESP stream, runs YOLO inference, crops images, and handles Supabase uploads.
* **`Yolo_bird_detection.ipynb`**: Jupyter Notebook used to train the model using Roboflow and Ultralytics.
* **`best.pt`**: (Requires generation) The trained YOLO model weights.

##  Installation & Setup

### 1. ESP-EYE Firmware

1.  Open `ESP_EYE_connection.ino` in the Arduino IDE.
2.  Install the **ESP32 Board Manager** and necessary libraries (`esp_camera`, `WiFi`, `ESPmDNS`).
3.  Modify the credentials at the top of the file:
    ```cpp
    const char *ssid = "YOUR_WIFI_SSID";
    const char *password = "YOUR_WIFI_PASSWORD";
    ```
4.  Upload the code to your ESP-EYE.
5.  Open the Serial Monitor to confirm it connects and outputs: `Camera Ready! Use 'http://espeye.local:81/stream'`.

### 2. Supabase Setup

1.  Create a project on [Supabase](https://supabase.com/).
2.  Create a Storage Bucket named **`birds`**.
3.  In `inference_after_getting_video_stream.py`, fill in your project credentials:
    ```python
    url = "YOUR_SUPABASE_PROJECT_URL"
    key = "YOUR_SUPABASE_API_KEY"
    ```

### 3. Python Environment

Install the required Python libraries on your inference machine:

```bash
pip install ultralytics opencv-python supabase numba
```
### 4. Connection

All you need to do is connect the ESP-EYE with the Raspberry Pi (eg, 4/5 ) or the computer via a USB port and make sure all the devices are connected to the same WiFi

**PS**: This project was tested on both Raspberry Pi 5 (4GB RAM) and a computer.
