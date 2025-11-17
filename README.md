# Object Detection on Street Videos using YOLOv8

This project demonstrates how to detect objects (such as cars, pedestrians, and other street elements) in a video using **YOLOv8** (You Only Look Once) from the Ultralytics library and **OpenCV**.

## 📌 Overview

This tool processes a video file frame by frame and uses the YOLOv8 model to detect and annotate objects in real-time. The annotated video can be displayed live and optionally saved to disk.

## 🚀 Features

* Real-time object detection
* Uses pre-trained YOLOv8 model
* Video output saved with detected annotations
* Easy to customize detection confidence

## 📂 Requirements

Install dependencies using pip:

```bash
pip install ultralytics opencv-python
```

## ⚙️ Usage

1. Place your video file (e.g., `city.mp4`) in the project directory.
2. Run the script below.
3. Press `q` to exit the video display.


## 📝 Output

* Live detection window
* Saved video: `tracker_output_city.avi`

## 📄 License

This project is open-source and available under the MIT License.

## 🙌 Credits

* [Ultralytics YOLO](https://github.com/ultralytics/ultralytics)
* [OpenCV](https://opencv.org/)
